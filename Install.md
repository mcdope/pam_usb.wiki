Install
=======
Installing from PPA
---------------------

to be done

Compiling from source
---------------------

Before proceeding, make sure all dependencies are installed: libxml2, pam, udisks and pmount are installed

    $ make
    # make install

Compiling and installing deb
---------------------
Like "Compiling from source", but instead of `make install` run `make deb`. Afterwards you will find the deb in the directory above your source directory.

This additionally requires debhelper and dh-systemd.