# Using the test suite when forking
There is a Github action defined to auto-execute the "can-actually-be-used" test suite on a Debian based system.  It's not perfect, and doesn't test every thing possible - but, it's the best we have for now. It verifies the config tools are working and result in a working authentication as well as agent events are triggered. It's intended to be run on a VM you could throw away, not on your work system.

It uses four Github secrets as configuration values to provide host, port, user and password for executing. Your user should use a really good password, since we gonna allow it quite some passwordless sudo requests. The runner is expected to be Debian based, since the scripts rely on apt stuff.

The test suite can't be executed directly on Githubs runners because their kernel doesn't have `USB_GADGET` support which is required for dummy-hcd/faking removable media. That's why you need to provide your own environment having that kernel option.

The secrets you need to provide, either at personal or organization level (dont use repository, they are contained in forks!), are:
* TEST_RUNNER_HOST_NEW
* TEST_RUNNER_PORT_NEW
* TEST_RUNNER_USER_NEW
* TEST_RUNNER_PASS_2025

(Note that these may change with future commits in case my VM breaks again xD)

Additionally the environment used to run the testsuite should have a nopasswd sudoers config to allow the user used to execute the tests can do the required actions. I'm using this config, saved as `/etc/sudoers.d/somefilename`:

```
Defaults  env_keep += "DEBIAN_FRONTEND"

$username $hostname = (root) NOPASSWD: /usr/bin/apt
$username $hostname = (root) NOPASSWD: /usr/bin/pamusb-conf
$username $hostname = (root) NOPASSWD: /usr/bin/pamusb-check
$username $hostname = (root) NOPASSWD: /usr/sbin/modprobe
$username $hostname = (root) NOPASSWD: /usr/sbin/sfdisk
$username $hostname = (root) NOPASSWD: /usr/bin/mount
$username $hostname = (root) NOPASSWD: /usr/bin/umount
$username $hostname = (root) NOPASSWD: /usr/bin/chmod
$username $hostname = (root) NOPASSWD: /usr/bin/sed
$username $hostname = (root) NOPASSWD: /usr/bin/debconf-set-selections
$username $hostname = (root) NOPASSWD: /usr/sbin/pam-auth-update
$username $hostname = (root) NOPASSWD: /usr/bin/systemctl
$username $hostname = (root) NOPASSWD: /usr/bin/tail
$username $hostname = (root) NOPASSWD: /usr/bin/rm
$username $hostname = (root) NOPASSWD: /usr/sbin/mkfs.vfat
$username $hostname = (root) NOPASSWD: /usr/sbin/mkfs.fat
$username $hostname = (root) NOPASSWD: /usr/sbin/mkfs.ext4
$username $hostname = (root) NOPASSWD: /usr/sbin/mke2fs
$username $hostname = (root) NOPASSWD: /usr/sbin/mkfs.exfat
$username $hostname = (root) NOPASSWD: /usr/bin/udevadm
```

`$username` and `$hostname` are placeholders, adjust them to the VM/System you use for testing.

> **Note on `udevadm` path:** On Ubuntu 22.04+, `udevadm` lives at `/usr/bin/udevadm`, not `/usr/sbin/udevadm`. Using the wrong path means the NOPASSWD rule silently fails to match and sudo falls through to PAM authentication. Verify with `which udevadm` on your runner.



# Using the test suite locally

The test suite has two independent tiers with very different requirements:

| Tier | Command | Root required | USB emulation required | Typical duration |
|------|---------|:---:|:---:|---|
| Unit tests (C + Python) | `make test` | No | No | ~1 s |
| Integration tests | `tests/can-actually-be-used/run-tests.sh` | Yes | Yes | ~2–3 min |

Always run unit tests first — they catch most regressions without any special setup.

## Unit tests

From the repository root:

```
make test
```

This compiles and runs all C unit tests (via [cmocka](https://cmocka.org/)) and all Python unit tests (via pytest) in one shot. To run only one tier:

```
make test-c       # C unit tests only
make test-python  # Python unit tests only
```

**Prerequisites:**
- `gcc`, `make`, `pkg-config`
- `libcmocka-dev` (or distro equivalent)
- `libxml2-dev`
- `python3` and `pytest` (`python3-pytest` or `pip install pytest`)

No root, no hardware, no kernel modules needed.

## Integration tests

The integration tests exercise the full tool chain against a real (emulated) USB device. They require a dedicated user and a throwaway VM or spare machine — **do not run them on your daily workstation**.

**Prerequisites:**

* Kernel compiled with `CONFIG_USB_GADGET`. Verify with:
  ```
  grep USB_GADGET /boot/config-$(uname -r)
  ```
* `dkms` and kernel headers (to build the `dummy-hcd` module if not already in your kernel)
* `git` (for cloning the dummy-hcd source)
* `dosfstools` (`mkfs.vfat`, `mkfs.fat`)
* `e2fsprogs` (`mkfs.ext4`)
* `exfatprogs` (`mkfs.exfat`) — optional; the exFAT iteration is skipped automatically if the exfat kernel module is unavailable
* `systemd` (pamusb-agent is managed as a service during tests)
* The sudoers configuration from the [Using the test suite when forking](#using-the-test-suite-when-forking) section above, with `$username` and `$hostname` set to your test user and machine

**One-time setup:**

```
cd tests/can-actually-be-used
sudo bash setup-test-requirements.sh
```

This installs the `dummy-hcd` kernel module via DKMS, creates two 16 MB virtual USB images, and mounts them. If `dummy-hcd` is already built into your kernel you can skip the DKMS step and run `prepare-mounting.sh`, `create-image.sh`, and `mount-image.sh` directly instead.

**Running the tests:**

```
cd tests/can-actually-be-used
bash run-tests.sh
```

Each test prints `PASSED!` on success. The suite is stateful — tests run in a fixed order and each one builds on the configuration created by the previous step.

**Cleaning up between runs:**

Tests are intended to run in a clean environment. The GitHub Actions workflow handles cleanup automatically; when running locally you must do it yourself. Refer to the [action workflow](https://github.com/mcdope/pam_usb/blob/master/.github/workflows/build-and-test-on-own-server.yml) for the exact cleanup steps, or simply revert to a clean VM snapshot before each run.

# Preparing a new release
This is mainly a checklist for myself

## Prepare and create new release
- [ ] Create issue & PR to prepare release
- [ ] Check if Wiki needs update, if yes: do so. When done run `make update-other-docs`
- [ ] Check & Update Manpages, no need to gz them - release process does that
- [ ] Update AUTHORS
- [ ] Update CHANGELOG
- [ ] Update Debian changelog
- [ ] Update Fedora changelog
- [ ] Update Arch PKGBUILD versions
- [ ] Update version.h
- [ ] Update version in pamusb-conf
- [ ] Update SECURITY.md version numbers
- [ ] Add tag "major.minor.patch" after merging prep PR

## Update APT repository
- [ ] `make build-debian`
- [ ] `make deb-sign` (APT_SIGNING_KEY is defined in `~/.bashrc`)
- [ ] Copy the release files to local repo dir
- [ ] Run `update-repo.sh` after switching to repo dir