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

The channel URL will be `http://cxc.cfa.harvard.edu/mta/ASPECT/ska3-conda`,
corresponding to a file directory of `/proj/sot/ska/www/ASPECT/ska3-conda`.

## Install process for a clean Ska3 environment

### Ska infrastructure files and directories

To fully use Ska for standalone analysis we may need static package files and data files 
in `$SKA/data`.  For a production
environment we also need files in `$SKA/bin` and `$SKA/share`.  The latter is deprecated
but will likely exist for some time.  At present there is also content in `$SKA/lib` 
(perl packages that should be conda-installed) and `$SKA/include` (could be deprecated
or moved).  

The current method for setting this up is via a `Makefile` (generated from `Makefile.in`)
in the `skare` git repo.  For now we will stay with this infrastructure.  
```
cd ~/git/skare
prefix=<ska_root_path>
./configure --prefix=$prefix
make anaconda64 basedirs
```

### Ska3 Python and Perl packages

First get into the Ska environment:
```
source $prefix/bin/ska_envs.sh
```

Next there is a one-time step to add the ska-conda channel:
```
conda config --add channels http://cxc.cfa.harvard.edu/mta/ASPECT/ska-conda
```

Then install with:
```
conda install ska-flight  # or ska-stable, ska-matlab
conda install ska-perl
```

