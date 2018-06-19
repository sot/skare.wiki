# Conda Ska3 process and interface (DRAFT)

Inspired by an initial implementation in https://github.com/jzuhone/ska-conda, this
document provides a desired interface and outlines the process for maintaining and
updating Ska3 packages.

This document is written from the perspective of installing a production Ska3
environment on Linux and assumes installation of a fresh
conda Python3 installation.  That means the Ska3 environment is the "base" env.
Installing as a new env in an existing conda installation is another
option and is perfectly good for analysis work on a standalone machine (Mac).
(Indeed this is more convenient in respects because one can change Python
env without fiddling with the PATH).

## Install location and accessibility for conda builds

The desired end product is a private channel (e.g. `ska3-conda`) that is served
on a CXC web server and could be accessed via a typical conda channel URL spec.
We prefer to not put these on a public resource like conda-forge because some
of the packages contain materials that might be sensitive.

If a web-accessible URL for a private channel is not technically feasible, the
next best alternative would be a web location that has all the necessary files
which could be rsynced or scp'd to a local machine.  For instance
in `http://asc.harvard.edu/mta/ASPECT/ska3-conda/`.

## Install process for a clean Ska3 environment

### Ska infrastructure files and directories

The conda packages part is easy and mostly defined, but what needs attention are
the root Ska files.  In other words, the Ska3 Python environment and packages
live in `$SKA_ARCH_OS = $SKA/arch/<OS_specific_tag`.  To really use Ska we also
need stuff in `$SKA/data` and currently stuff in `$SKA/bin`.  Somehow these things
need to get installed, details of which are TBD.  Currently it gets done via
the `skare/install.py` script, mostly in the `cfg/template.cfg` file.

### Ska3 Python and other stuff inside `$SKA_ARCH_OS`

Once the SKA root files and directories are in place

```

```
