NAME
====

**pamusb-conf **- pam\_usb configuration tool

SYNOPSIS
========

    pamusb-conf [--help] [--verbose] [--config=path] [--add-user=name |
    --add-device=name]

DESCRIPTION
===========

**pamusb-conf** is a tool designed to help generating the pamusb.conf
configuration file.

OPTIONS
=======

****\--help**, **-h****

:   Show summary of options.

****\--verbose**, **-v****

:   Verbose output

****\--config**, **-c****

:   Use the given configuration file (defaults to /etc/pamusb.conf).

****\--add-device**, **-d****

:   Add a device

****\--add-user**, **-u****

:   Add a user

****\--yes**, **-y****

:   Assume \"yes\" as answer for every question

****\--device** (only in combination with \--add-device)**

:   Use the given device index (starting at 0)

****\--device** (only in combination with \--add-device)**

:   Use the given volume index (starting at 0)

BUGS
====

Please send bug reports to the pam\_usb mailing list.

AUTHOR
======

Andrea Luzzardi \<scox\@sig11.org\>
