# Building the JEDI software stack for NCI

To build and install JEDI software stack on Gadi I followed the README.md that is on https://github.com/JCSDA/jedi-stack closely.

## Step 1: Set up Basic Environment

1. Most of the software packages mentioned in README.md are already available on Gadi,
   * Some are available from /bin (e.g. wget, curl); others are available through modulefiles
   * I updated my `.bash_profile` to load those which are available natively
   * Note `setup_environment.sh` is only for a Linux machine with a bare minimum software stack and where you have the root privilege; so for Gadi this script was not used
   * **ToDo** I used Python3 - may need to ask JEDI team if this is OK
   * **ToDo** the NCI page of installed software shows ScaLAPACK is available but its modulefile doesn't show up - request sent to NCI
   * **ToDo** git-flow doesn't seem to be installed on Gadi; is this needed?
   * **ToDo** 2 pieces of software, Graphviz and Doxygen are missing from Gadi - request sent to NCI
   * **ToDo** only gdb (GNU debugger) is available on Gadi; others - kdbg and valgrind - are not; Yash advises we don't need them but there might be problems later (?)

2. Since I do not have root privilege I am installing modulefiles on `$HOME/opt/modules`
   * I put `export OPT=$HOME/opt/modules` in my .bash_profile

**ToDo:**
* Should I use hdf5/1.10.5 or should I use hdf5/1.10.5p?

## Step 2: Configure Build

1. Initially using GNU compiler and Intel MPI: for this I created a new configuration file, `buildscripts/config/config_nci_gnu8.2.1-openmpi4.0.2.sh`. But because of the GCC modulefile name on Gadi (gcc/system) `setup_modules.sh` is failing

2. Decided to use Intel compiler but again because of the way NCI names Intel compiler modulefile - intel-compiler/xxxx.y.zzz - `setup_modules.sh` fails

**ToDo.** While I'm at JEDI Academy tidy up the config files and scripts to allow the build on Gadi

## Step 3: Set Up Compiler, MPI, and Module System

...

## Step 4: Build JEDI Stack

...

## Building eckit

I tried to build eckit as a test. During the build there was a warning message, `The following OPTIONAL packages have not been found` in relation to BLAS, LAPACK, MKL, etc.

**ToDo:**
* When NCI replies about LAPACK modulefile eckit should be re-built and re-installed