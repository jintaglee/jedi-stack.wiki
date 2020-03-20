Hi Jin - that's great news.  Well done - I know it's not easy to deal with all the quirks of different systems.

Some answers to your questions.

First, regarding atlas.  The answer is - it depends on what version of the code you are using.  If you are using the same source code we used for the academy (the feature/academy branches and forks) then the answer is no - you should not need atlas.  However, in the few weeks since the academy, we merged a fairly major code development.  So, if you are using the current develop branches of oops, saber, and the other repos then the answer is yes; atlas is now required to build saber, oops, and fv3-jedi.  And, because essentially all bundles use at least one of those three repos, then atlas is now required.  

There is a build script for atlas in jedi-stack but I recommend that you do not use it.  Instead, we have been building atlas as part of the bundles (see the latest develop versions of ufo-bundle and fv3-bundle for examples).  This is because we expect atlas to change as we adapt it to work with JEDI.  So, if you install it you'll have to repeatedly re-install it every time we change it.  Furthermore, atlas depends on fckit.  So, if you install atlas you'll have to also install fckit.  And, fckit changes occasionally too, so you'd have to re-install both.

Second question - do not worry about ESMF and Baselibs.  Neither are required for JEDI.  ESMF is there in jedi-stack only for running the version of FV3-GFS that does not use JEDI.  Baselibs is specific to NASA GMAO.  You don't even have the option - you will not be able to build it because you do not have access to the NASA/GMAO GitHub repos.

Regarding your py-jedi question - you are correct that running this will modify your local python user space and this will apply outside of JEDI as well.  But, take a look at the script - it's very simple - you can run each line manually from the command line if you wish (remove the $SUDOs).  All the first part does is to do a pip install of various packages that are required by repos like ioda-converters (not by ufo-bundle or fv3-bundle).  Some of these you may already have installed in your user space.  If that's the case then they may be updated but otherwise there is no change.  Other packages may be new.  But that should not break your existing environment.  If there is any package that you already have that you do not want to update then just skip it.

The second part installs the py-ncepbufr repo here:

https://github.com/JCSDA/py-ncepbufr

Honestly, I never use this.  But, if you are working with observations from NCEP, it could be useful.  So, it is not necessary.  You can wait to see if you need it.  Then, if you decide you want it, then you can install manually as well with a few simple commands (no need to use the jedi-stack build script):

git clone https://github.com/JCSDA/py-ncepbufr.git 
cd py-ncepbufr 

CC=gcc python3 setup.py build 
python3 setup.py install 

- Mark


On Mon, Mar 16, 2020 at 4:37 AM Jin Lee <jin.lee@bom.gov.au> wrote:
Hi Mark,
 
Hope you had a relaxing weekend without too much of a worry about COVID-19.
 
I finally managed to build jedi-stack and then I built and tested ufo-bundle and fv3-bundle. All the tests in both bundles passed except 1 test for ufo-bundle and 2 for fv3-bundle. I thought I'd worry about the failed tests later.
 
Going through the log output from the jedi-stack build with some care I found a few warning/error messages which I would like to ask you about,
 
* Do I need to build Atlas? At the moment my build configuration doesn't build Atlas
 
* ESMF fails to build. This package doesn't seem to affect ufo-bundle or fv3-bundle (unless the 3 failures are related to ESMF). Is ESMF required?
 
* baselibs failed to build as I don't seem to be able to access the repository, https://developer.nasa.gov/GMAO/ESMA-Baselibs.git. Is this package required?
 
* I'm unsure about pyjedi. As "libs/build_pyjedi.sh" installs the Python packages in my ".local/lib/python*/site-packages" I'm wondering if my Python environment that I normally use and which is outside of jedi will be affected (my ".local/lib/python*/site-packages" is a default Python search path, I think). On the HPC's you use are you able to run non-jedi Python without any conflict?
 
 
Thank you very much so far. Your help has been invaluable and I doubt I would have come this far without your guidance and advice.
 
 
 
Jin
 
 
From: Mark Miesch <miesch@ucar.edu> 
Sent: Saturday, 14 March 2020 9:35 AM
To: Jin Lee <jin.lee@bom.gov.au>
Subject: Re: building netcdf 4.7.0 using "--enable-pnetcdf" [SEC=UNCLASSIFIED]
 
 
HI Jin - You do not need to build PIO unless you plan to run the MPAS model.  That is the only bundle that needs it.
 
- Mark
 
On Fri, Mar 13, 2020 at 3:30 PM Jin Lee <jin.lee@bom.gov.au> wrote:
Hi Mark,
 
I disabled netcdf DAP remote testing and now all the tests pass through and the netcdf is now installed.
 
Since I don't use pnetcdf the ParallelIO (pio) CMake step fails. I notice that pio is described as an optional addition but is it used extensively in many jedi applications? If so, can I simply remove "-DPnetCDF_PATH=$PNETCDF" from the following line in "libs/build_pio.sh",
 
cmake -DNetCDF_C_PATH=$NETCDF -DNetCDF_Fortran_PATH=$NETCDF -DPnetCDF_PATH=$PNETCDF -DHDF5_PATH=$HDF5_ROOT -DCMAKE_INSTALL_PREFIX=$prefix -DPIO_USE_MALLOC=ON -DCMAKE_VERBOSE_MAKEFILE=1 -DPIO_ENABLE_TIMING=OFF ..
 
 
 
Jin
   
________________________________________
From: Mark Miesch <miesch@ucar.edu>
Sent: Saturday, 14 March 2020 1:09 AM
To: Jin Lee
Subject: Re: building netcdf 4.7.0 using "--enable-pnetcdf" [SEC=UNCLASSIFIED] 
 
 
If that's the only error I wouldn't worry about it.  It sounds like just a network issue.  I would just skip the tests (MAKE_CHECK=F).
 
- Mark
 
On Fri, Mar 13, 2020 at 6:45 AM Jin Lee <jin.lee@bom.gov.au> wrote:
Hi Mark,
 
I decided to go back and build a jedi-stack version of netcdf but this time without the pnetcdf parallel IO support which caused a grief (nc_test failure).
 
This time the test went further but I am hitting another problem. I sent a query to Unidata support but they are not very responsive. I'm wondering if you've come across a similar problem.
 
The compile-time environment is,
 
Currently Loaded Modulefiles:
 1) gcc/system      3) cmake/3.16.2   5) intel-mkl/2019.3.199   7) python3-as-python   9) jedi-openmpi/3.1.4  11) hdf5/1.10.5p
 2) openmpi/3.1.4   4) git/2.24.1     6) python3/3.7.4          8) jedi-gcc/system    10) szip/2.1.1          12) zlib/1.2.11
 
 
The test that fails is in test_remote.sh of dap4_test. I attach the log output ("test-suite.log"). I also attach stdout from the build ("out.txt").
 
It looks like the failure is happening with the ncdump command which tries to fetch a test netcdf file. When I try to execute the command manually I can reproduce the problem,
 
> ../../ncdump/ncdump [log][show=fetch][dap4]http://149.165.169.123:8080/d4ts/testfiles/test_atomic_array.nc
Log:fetch url=http://149.165.169.123:8080/d4ts/testfiles/test_atomic_array.nc.dap
Log:fetch complete: 1.329
Segmentation fault (core dumped)
 
 
Have you seen this type of problem when building netcdf?
 
 
 
Jin
 
 
________________________________________
From: Mark Miesch <miesch@ucar.edu>
Sent: Friday, 13 March 2020 2:26 PM
To: Jin Lee
Subject: Re: building netcdf 4.7.0 using "--enable-pnetcdf" [SEC=UNCLASSIFIED] 
 
 
I think it's probably looking for libnetcdff.so but it's finding these with the different installations _ompi...  _mpich...  
 
That's a very unusual installation - putting. all the different builds in the same directory.
 
Here is what a typical jedi-stack installation looks like - without all the extra baggage in the filenames:
 
[mmiesch@s4-submit lib]$ ls 
libh5bzip2.la     libnetcdf_c++4.la        libnetcdff.a     libnetcdff.so.6.1.1  libnetcdf.so.15
libh5bzip2.so     libnetcdf_c++4.so        libnetcdff.la    libnetcdf.la         libnetcdf.so.15.0.1
libnetcdf.a       libnetcdf_c++4.so.1      libnetcdff.so    libnetcdf.settings   pkgconfig
libnetcdf_c++4.a  libnetcdf_c++4.so.1.0.3  libnetcdff.so.6  libnetcdf.so
 
I'm not sure how to proceed - you could go back to trying to install the jedi-stack version or you could try to set up soft links with the proper library names.  Or, you could try setting the  NetCDF_<comp>_LIBRARIES CMake variables explicitly.  Or, you could edit ecbuild.  You can see from the FindNetCDF.cmake file that these are the names it expects:
 
## Library names for each component
set( NetCDF_C_LIBRARY_NAME          netcdf )
set( NetCDF_CXX_LIBRARY_NAME        netcdf_c++4 )
set( NetCDF_CXX_LEGACY_LIBRARY_NAME netcdf_c++ )
set( NetCDF_Fortran_LIBRARY_NAME    netcdff )
 
I think those _<mpi> extensions to all the library names are confusing CMake.
 
- Mark
 
 
 
On Thu, Mar 12, 2020 at 8:54 PM Jin Lee <jin.lee@bom.gov.au> wrote:
gadi-login-03:/g/data/dp9/jtl548/source/jedi/build/ufo-bundle> cd $NETCDF/lib
gadi-login-03:/apps/netcdf/4.7.1p/lib> ls
libh5bzip2_mpich.so@              libnetcdff_ompi2_Intel.so@        libnetcdf_ompi2.so@
libh5bzip2_ompi2.so@              libnetcdff_ompi2_Intel.so.7@      libnetcdf_ompi2.so.15@
libh5bzip2_ompi3.so@              libnetcdff_ompi2_Intel.so.7.0.0@  libnetcdf_ompi2.so.15.1.0@
libnetcdff_mpich_GNU.so@          libnetcdff_ompi3_GNU.so@          libnetcdf_ompi3.so@
libnetcdff_mpich_GNU.so.7@        libnetcdff_ompi3_GNU.so.7@        libnetcdf_ompi3.so.15@
libnetcdff_mpich_GNU.so.7.0.0@    libnetcdff_ompi3_GNU.so.7.0.0@    libnetcdf_ompi3.so.15.1.0@
libnetcdff_mpich_Intel.so@        libnetcdff_ompi3_Intel.so@        mpich/
libnetcdff_mpich_Intel.so.7@      libnetcdff_ompi3_Intel.so.7@      ompi2/
libnetcdff_mpich_Intel.so.7.0.0@  libnetcdff_ompi3_Intel.so.7.0.0@  ompi3/
libnetcdff_ompi2_GNU.so@          libnetcdf_mpich.so@               pkgconfig/
libnetcdff_ompi2_GNU.so.7@        libnetcdf_mpich.so.15@
libnetcdff_ompi2_GNU.so.7.0.0@    libnetcdf_mpich.so.15.1.0@
 
If I follow the symlinks,
 
gadi-login-03:/apps/netcdf/4.7.1p/lib> ls -l
total 16
lrwxrwxrwx 1 apps z30    19 Nov  5 04:53 libh5bzip2_mpich.so -> mpich/libh5bzip2.so*
lrwxrwxrwx 1 apps z30    19 Nov  5 04:53 libh5bzip2_ompi2.so -> ompi2/libh5bzip2.so*
lrwxrwxrwx 1 apps z30    19 Nov  5 04:53 libh5bzip2_ompi3.so -> ompi3/libh5bzip2.so*
lrwxrwxrwx 1 apps z30    23 Nov  5 04:53 libnetcdff_mpich_GNU.so -> mpich/GNU/libnetcdff.so*
lrwxrwxrwx 1 apps z30    23 Nov  5 04:53 libnetcdff_mpich_GNU.so.7 -> mpich/GNU/libnetcdff.so*
lrwxrwxrwx 1 apps z30    23 Nov  5 04:53 libnetcdff_mpich_GNU.so.7.0.0 -> mpich/GNU/libnetcdff.so*
lrwxrwxrwx 1 apps z30    25 Nov  5 04:53 libnetcdff_mpich_Intel.so -> mpich/Intel/libnetcdff.so*
lrwxrwxrwx 1 apps z30    25 Nov  5 04:53 libnetcdff_mpich_Intel.so.7 -> mpich/Intel/libnetcdff.so*
lrwxrwxrwx 1 apps z30    25 Nov  5 04:53 libnetcdff_mpich_Intel.so.7.0.0 -> mpich/Intel/libnetcdff.so*
lrwxrwxrwx 1 apps z30    23 Nov  5 04:53 libnetcdff_ompi2_GNU.so -> ompi2/GNU/libnetcdff.so*
lrwxrwxrwx 1 apps z30    23 Nov  5 04:53 libnetcdff_ompi2_GNU.so.7 -> ompi2/GNU/libnetcdff.so*
lrwxrwxrwx 1 apps z30    23 Nov  5 04:53 libnetcdff_ompi2_GNU.so.7.0.0 -> ompi2/GNU/libnetcdff.so*
lrwxrwxrwx 1 apps z30    25 Nov  5 04:53 libnetcdff_ompi2_Intel.so -> ompi2/Intel/libnetcdff.so*
lrwxrwxrwx 1 apps z30    25 Nov  5 04:53 libnetcdff_ompi2_Intel.so.7 -> ompi2/Intel/libnetcdff.so*
lrwxrwxrwx 1 apps z30    25 Nov  5 04:53 libnetcdff_ompi2_Intel.so.7.0.0 -> ompi2/Intel/libnetcdff.so*
…
…
 
So our netcdf libraries have *_GNU.so* or _Intel.so*
 
I think the way linking resolves which libraries to use is done through a wrapper – either a wrapper of ld or some other. Is this the problem?
 
 
 
Jin
 
From: Mark Miesch <miesch@ucar.edu> 
Sent: Friday, 13 March 2020 1:46 PM
To: Jin Lee <jin.lee@bom.gov.au>
Subject: Re: building netcdf 4.7.0 using "--enable-pnetcdf" [SEC=UNCLASSIFIED]
 
 
I had another thought - go to the $NETCDF/lib directory and show me an ls.
 
It's possible that either the netcfff library is missing.  Or, it's possible that they were built with static libraries instead of shared. FindNetcdf is known to have a problem finding static libraries.
 
- Mark
 
On Thu, Mar 12, 2020 at 8:27 PM Jin Lee <jin.lee@bom.gov.au> wrote:
Just had to attend a team meeting and tried a few things including adding those additional netcdf variables.
 
The error message from ecbuild is,
 
CMake Error at /apps/cmake/3.16.2/share/cmake-3.16/Modules/FindPackageHandleStandardArgs.cmake:146 (message):
  Could NOT find NetCDF (missing: NetCDF_LIBRARIES Fortran) (found version
  "4.7.1")
Call Stack (most recent call first):
  /apps/cmake/3.16.2/share/cmake-3.16/Modules/FindPackageHandleStandardArgs.cmake:393 (_FPHSA_FAILURE_MESSAGE)
  /g/data/dp9/jtl548/opt/modules/core/ecbuild/jcsda-3.1.0.jcsda2/share/ecbuild/cmake/FindNetCDF.cmake:168 (find_package_handle_standard_args)
  saber/CMakeLists.txt:63 (find_package)
 
 
So it looks like the error occurs with the following ecbuild macro (line 168),
 
/g/data/dp9/jtl548/opt/modules/core/ecbuild/jcsda-3.1.0.jcsda2/share/ecbuild/cmake/FindNetCDF.cmake
 
 
The lines 168 to 171 of the macro are,
 
find_package_handle_standard_args( ${CMAKE_FIND_PACKAGE_NAME}
  REQUIRED_VARS NetCDF_INCLUDE_DIRS NetCDF_LIBRARIES
  VERSION_VAR NetCDF_VERSION
  HANDLE_COMPONENTS )
 
 
But I know "NetCDF_LIBRARIES" is defined. Do you think the complaint is about "Fortran"?
 
 
 
Jin
 
From: Mark Miesch <miesch@ucar.edu> 
Sent: Friday, 13 March 2020 10:14 AM
To: Jin Lee <jin.lee@bom.gov.au>
Subject: Re: building netcdf 4.7.0 using "--enable-pnetcdf" [SEC=UNCLASSIFIED]
 
 
This is from ecbuild:
 
# The following paths will be searched in order if set in CMake (first priority) or environment (second priority)
#
#   - NETCDF_ROOT                 - root of NetCDF installation
#   - NETCDF_DIR                  - root of NetCDF installation
#   - NETCDF_PATH                 - root of NetCDF installation
#   - NETCDF4_DIR                 - root of NetCDF installation
#   - NetCDF_ROOT                 - root of NetCDF installation
#   - NetCDF_DIR                  - root of NetCDF installation
#   - NetCDF_PATH                 - root of NetCDF installation
#   - NetCDF4_DIR                 - root of NetCDF installation
#
 
- Mark
 
On Thu, Mar 12, 2020 at 5:12 PM Jin Lee <jin.lee@bom.gov.au> wrote:
Yes,
 
gadi-login-03:/g/data/dp9/jtl548/source/jedi/build/ufo-bundle> nc-config --all|grep fortran
  --has-fortran   -> yes
 
 
Jin
 
From: Mark Miesch <miesch@ucar.edu> 
Sent: Friday, 13 March 2020 10:06 AM
To: Jin Lee <jin.lee@bom.gov.au>
Subject: Re: building netcdf 4.7.0 using "--enable-pnetcdf" [SEC=UNCLASSIFIED]
 
 
Did you do a nc-config --all and make sure --has-fortran is set to yes?
 
- Mark
 
On Thu, Mar 12, 2020 at 5:01 PM Jin Lee <jin.lee@bom.gov.au> wrote:
Hi Mark,
 
Hope I'm not disturbing your sleep.
 
I did what you suggested and exported the extra netcdf-related environment variables which are not defined by our native netcdf modulefile. So my tcl modulefile has following extra lines:
 
setenv NETCDF_INCLUDES $env(NETCDF_BASE)/include
setenv NETCDF_LIBRARIES $env(NETCDF_BASE)/lib
setenv NetCDF_LIBRARIES $env(NETCDF_BASE)/lib
 
 
I made sure that those new environment variables are available before building ufo-bundle. So for the env variable, "NetCDF_LIBRARIES" ,
 
gadi-login-03:/g/data/dp9/jtl548/source/jedi/build/ufo-bundle> env|grep NetCDF_LIBRARIES
PNETCDF_LIBRARIES=/g/data/dp9/jtl548/opt/modules/gcc-system/openmpi-3.1.4/pnetcdf/1.11.2/lib
NetCDF_LIBRARIES=/apps/netcdf/4.7.1p/lib
NETCDF_LIBRARIES=/apps/netcdf/4.7.1p/lib
 
 
I then did a build of ufo-bunle,
 
ecbuild ../../ufo-bundle > out.txt 2>err.txt
 
 
In err.txt there are the following lines,
 
  /g/data/dp9/jtl548/opt/modules/core/ecbuild/jcsda-3.1.0.jcsda2/share/ecbuild/cmake/ecbuild_system.cmake:49 (include)
  saber/CMakeLists.txt:23 (include)
…
Call Stack (most recent call first):
  /g/data/dp9/jtl548/opt/modules/core/ecbuild/jcsda-3.1.0.jcsda2/share/ecbuild/cmake/ecbuild_system.cmake:49 (include)
  saber/CMakeLists.txt:23 (include)
…
Call Stack (most recent call first):
  /g/data/dp9/jtl548/opt/modules/core/ecbuild/jcsda-3.1.0.jcsda2/share/ecbuild/cmake/ecbuild_system.cmake:49 (include)
  saber/CMakeLists.txt:23 (include)
 
 
CMake Error at /apps/cmake/3.16.2/share/cmake-3.16/Modules/FindPackageHandleStandardArgs.cmake:146 (message):
  Could NOT find NetCDF (missing: NetCDF_LIBRARIES Fortran) (found version
  "4.7.1")
Call Stack (most recent call first):
  /apps/cmake/3.16.2/share/cmake-3.16/Modules/FindPackageHandleStandardArgs.cmake:393 (_FPHSA_FAILURE_MESSAGE)
  /g/data/dp9/jtl548/opt/modules/core/ecbuild/jcsda-3.1.0.jcsda2/share/ecbuild/cmake/FindNetCDF.cmake:168 (find_package_handle_standard_args)
  saber/CMakeLists.txt:63 (find_package)
…
CMake Error: CTEST_USE_LAUNCHERS is enabled, but the RULE_LAUNCH_COMPILE global property is not defined.
Did you forget to include(CTest) in the toplevel CMakeLists.txt ?
 
 
I'm wondering if the variable, "NetCDF_LIBRARIES" is some sort of internal CMake variable rather than a shell environment variable. Do you have any suggestion? I attach stdout ("out.txt") and stderr ("err.txt") from ecbuild and /g/data/dp9/jtl548/source/jedi/build/ufo-bundle/CMakeFiles/CMakeOutput.log  ("CMakeOutput.log").
 
 
 
Jin
 
From: Mark Miesch <miesch@ucar.edu> 
Sent: Friday, 13 March 2020 12:25 AM
To: Jin Lee <jin.lee@bom.gov.au>
Subject: Re: building netcdf 4.7.0 using "--enable-pnetcdf" [SEC=UNCLASSIFIED]
 
 
Oh sorry - disregard that last message - I just woke up - it's early here - I see now it's complaining about latex, not lapack!  latex is not required - just make sure you turn this off in the CMakeLists.txt (ufo-bundle has a similar line):
 
option(BUILD_FV3_BUNDLE_DOC "Build documentation" OFF)
 
- Mark
 
On Thu, Mar 12, 2020 at 7:22 AM Mark Miesch <miesch@ucar.edu> wrote:
 
Another problem is here:
 
-- Could NOT find package Latex required for feature DOCS -- Provide Latex location with -DLATEX_PATH=/...
 
Did you install Latex or load is as a module?  Unlike FFTW and CGAL, this is not optional - this is required.  You can use mkl instead if you wish (which we usually do for intel compilers) but either lapack or mkl is required.
 
- Mark
 
On Thu, Mar 12, 2020 at 7:19 AM Mark Miesch <miesch@ucar.edu> wrote:
 
HI JIn - ecbuild will complain about some things like FFTW, gridtools, CGAL...But these are just warnings.  You can ignore them.  They are not required by JEDI.
 
It looks like your problem is probably here:

CMake Error at /apps/cmake/3.16.2/share/cmake-3.16/Modules/FindPackageHandleStandardArgs.cmake:146 (message):
  Could NOT find NetCDF (missing: NetCDF_LIBRARIES Fortran) (found version
  "4.7.1")
 
It can't find the netcdf Fortran Libraries.  So, two possibilities
1) they're not there
2) they're there but ecbuild is not finding them
 
To check (1) run nc-config --all again and look for this:
  --has-fortran   -> yes
 
If it's (2) it may help to set some of the environment variables that ecbuild looks for.  See what directory the native netcdf is installed in by running
 
which nc-config
 
From that you can determine the base directory.  For example, on my Mac, that common returns:
 
/opt/modules/gnu-9.2.0/openmpi-4.0.1/netcdf/4.7.0/bin/nc-config
 
The base is likely the directory above bin.  So, for me it would be:
base=/opt/modules/gnu-9.2.0/openmpi-4.0.1/netcdf/4.7.0
 
The native module might also set an environment variable with this, like NETCDF.  Once you know the base, set these variables - this is a lua 
modulefile format but you get the idea.  In bash you export <variable>=base:
 
setenv("NETCDF", base)
setenv("NETCDF_ROOT", base)
setenv("NETCDF_INCLUDES", pathJoin(base,"include"))
setenv("NETCDF_LIBRARIES", pathJoin(base,"lib"))
setenv("NETCDF_VERSION", pkgVersion)
 
The jedi-stack modules set these variables to help ecbuild out but there is no guarantee that the native modules set these variables.
 
- Mark
 
 
On Thu, Mar 12, 2020 at 6:03 AM Jin Lee <jin.lee@bom.gov.au> wrote:
Hi Mark,
 
I now have the minimum jedi stack: some built and others native (e.g. native netcdf). I tried to build ufo-bundle but it appears the build didn't succeed. The stdout (attached file, "out.txt") from ecbuild shows missing library (?) - e.g. FFTW, gridtools_storage, CGAL. I also attach stderr (attached file, "err.txt") and CMake log (attached file, "
CMakeOutput.log"). If you can have a look and make any suggest I would appreciate it.
 
 
 
Jin
 
________________________________________
From: Mark Miesch <miesch@ucar.edu>
Sent: Thursday, 12 March 2020 1:22 PM
To: Jin Lee
Subject: Re: FW: building netcdf 4.7.0 using "--enable-pnetcdf" [SEC=UNCLASSIFIED] 
 
 
You might want to start with ufo-bundle.  It builds and runs faster so it is more convenient for debugging.  That’s usually what I start with when porting to a new system.
 
- Mark
 
On Wed, Mar 11, 2020 at 19:26 Jin Lee <jin.lee@bom.gov.au> wrote:
I'll have to go to a meeting shortly so I won't have the result ready. I'll report back tomorrow how I go with using our native netcdf.
 
 
Jin
 
From: Jin Lee 
Sent: Thursday, 12 March 2020 12:21 PM
To: 'Mark Miesch' <miesch@ucar.edu>
Subject: RE: building netcdf 4.7.0 using "--enable-pnetcdf" [SEC=UNCLASSIFIED]
 
Before deciding on building pnetcdf and netcdf I used the native netcdf (and native pnetcdf) and fv3-bundle was failing. I don’t have the log output with me. I'll run it again and let you know.
 
 
Jin
 
 
From: Mark Miesch <miesch@ucar.edu> 
Sent: Thursday, 12 March 2020 12:14 PM
To: Jin Lee <jin.lee@bom.gov.au>
Subject: Re: building netcdf 4.7.0 using "--enable-pnetcdf" [SEC=UNCLASSIFIED]
 
 
Yes, that's correct.  jedi-stack does include --enable-pnetcdf but if you were to leave that out, ufo-bundle, fv3-bundle, and I think all the other bundles (as far as I know) would still build and pass all the tests.  The functionality is there just in case users want to use it.  But, as far as I know, nobody does.
 
The situation is described here:
https://www.unidata.ucar.edu/software/netcdf/docs/getting_and_building_netcdf.html
 
The way we build it, netcdf will use hdf5 to access netcdf4 format files.  But, for earlier files, netcdf3 or netcdf2, it will attempt to speed up the reads and writes with pnetcdf.  But, if pnetcdf is not enabled, it will just read the file serially - not parallel.  This is fine - just a little slower.
 
So, pnetcdf is required if you use the jedi-stack build scripts as is.  But, modifying the scripts to disable it is ok too (or using a native module).
 
So, your native module should work.  What errors were you getting?
 
- Mark
 
 
 
On Wed, Mar 11, 2020 at 6:57 PM Jin Lee <jin.lee@bom.gov.au> wrote:
Hi Mark,
 
Nc-config shows,
 
  --has-hdf5      -> yes
  --has-parallel4 -> yes
  --has-parallel  -> yes
 
 
But "libs/build_netcdf.sh" has,
 
extra_conf="--enable-pnetcdf --enable-netcdf-4 --enable-parallel-tests"
 
 
which I presume means that netcdf build requires pnetcdf (?) Do you mean I don't need to build pnetcdf?
 
 
 
Jin
 
From: Mark Miesch <miesch@ucar.edu> 
Sent: Thursday, 12 March 2020 11:37 AM
To: Jin Lee <jin.lee@bom.gov.au>
Subject: Re: building netcdf 4.7.0 using "--enable-pnetcdf" [SEC=UNCLASSIFIED]
 
 
Hi Jin - I'm sorry you're having problems.  
 
Just to be clear, there are two different options for parallel output in netcdf:
1) pnetcdf
2) netcdf4, which used hdf5
 
the jedi-stack builds netcdf with both options **but only number 2 is required**.  pnetcdf is not strictly required but --enable-netcdf-4 is.   You can check this in the native module by running:
 
nc-config --all
 
And make sure these are set:
  --has-hdf5      -> yes
  --has-parallel4 -> yes
  --has-parallel  -> yes
 
If they are, then you should be good.  Often HPC centers will give these a different name.   For example, on Cheyenne, the modules with these enabled are called netcdf-mpi.  On Discover they're called parallel-netcdf.   So, you might want to check again.
 
Your error does not look familiar but I know I usually avoid gnu 8 if I can.  I tried this on my Mac some time ago and rand into problems.  I don't remember if this was with the stack or with jedi itself.  I usually use gnu 7.3 or 7.4 (with openmpi 3.1.2) or 9.2 (with openmpi 4.0.1).  I have had the most success with these.  Is that an option for you?
 
- Mark
 
 
 
On Wed, Mar 11, 2020 at 6:15 PM Jin Lee <jin.lee@bom.gov.au> wrote:
Hi Mark,
 
I was having trouble running fv3-bundle and it turns out our native netcdf library was not built with pnetcdf support. So I decided to build pnetcdf as well as netcdf. But I seem to have hit a problem.
 
After the build the Unidata build carries out a number of tests. In my build one of the tests fails with the following message (I attach the file, "netcdf.log"),
 
make[3]: Entering directory '/g/data/dp9/jtl548/source/jedi/jedi-stack/pkg/netcdf-c-4.7.0/build/nc_test'
PASS: t_nc
PASS: tst_small
../../test-driver: line 107:  3659 Segmentation fault      (core dumped) "$@" > $log_file 2>&1
FAIL: nc_test
…
…
# TOTAL: 29
# PASS:  28
# SKIP:  0
# XFAIL: 0
# FAIL:  1
…
See nc_test/test-suite.log
 
 
The log file referred to above, "nc_test/test-suite.log" (I attach the file, "test-suite.log") in turn has the following message,
 
FAIL: nc_test
=============
 
Testing 5 different netCDF formats.
 
 
Switching to netCDF classic format.
*** testing nc_strerror ... ok
*** testing nc_open ... [gadi-login-01:3659 :0:3659] Caught signal 11 (Segmentation fault: address not mapped to object at address 0x30)
==== backtrace (tid:   3659) ====
0 0x0000000000012d80 .annobin_sigaction.c()  sigaction.c:0
1 0x0000000000045921 opal_obj_run_destructors()  /home/900/z30_apps/builds/_UYaaG8i/0/nci/gadi-apps/openmpi/4.0.2/source/openmpi-4.0.2/gcc-opt/ompi/../../opal/class/opal_object.h:460
2 0x0000000000045921 ompi_file_close()  /home/900/z30_apps/builds/_UYaaG8i/0/nci/gadi-apps/openmpi/4.0.2/source/openmpi-4.0.2/gcc-opt/ompi/../../ompi/file/file.c:153
3 0x0000000000069086 PMPI_File_close()  /home/900/z30_apps/builds/_UYaaG8i/0/nci/gadi-apps/openmpi/4.0.2/source/openmpi-4.0.2/gcc-opt/ompi/mpi/c/profile/pfile_close.c:60
4 0x000000000005d32a closemagic()  dinfermodel.c:0
5 0x000000000005cebc check_file_type()  dinfermodel.c:0
6 0x000000000005ca1c NC_infermodel()  ???:0
7 0x00000000000486f7 NC_open()  ???:0
8 0x0000000000045f14 nc_open_par()  ???:0
9 0x000000000049a6f0 file_open()  ???:0
10 0x0000000000484aca test_nc_open()  ???:0
11 0x000000000040554e main()  ???:0
12 0x0000000000023813 __libc_start_main()  ???:0
13 0x000000000040511e _start()  ???:0
 
 
I am at a loss how to proceed from here. Did you see similar failure of "nc_test" during your build of jedi-stack?
 
BTW I'm using gnu compiler 8.2.1 and openmpi 3.1.4 (I also tried openmpi 4.0.2)
 
Thank you.
 
 
 
Regards,
 
Jin
 
Jin LEE | Satellite Data Assimilation Scientist
Earth System Modelling Program, Bureau of Meteorology R&D Branch
Tel: +61 3 9669 4279


 
-- 
Mark Miesch
Joint Center for Satellite Data Assimilation
UCAR Foothills Lab, Building 4
3300 Mitchell Lane
Boulder, CO 80301
miesch@ucar.edu : 303-497-8656


 
-- 
Mark Miesch
Joint Center for Satellite Data Assimilation
UCAR Foothills Lab, Building 4
3300 Mitchell Lane
Boulder, CO 80301
miesch@ucar.edu : 303-497-8656
-- 
Sent from my iPhone 


 
-- 
Mark Miesch
Joint Center for Satellite Data Assimilation
UCAR Foothills Lab, Building 4
3300 Mitchell Lane
Boulder, CO 80301
miesch@ucar.edu : 303-497-8656


 
-- 
Mark Miesch
Joint Center for Satellite Data Assimilation
UCAR Foothills Lab, Building 4
3300 Mitchell Lane
Boulder, CO 80301
miesch@ucar.edu : 303-497-8656


 
-- 
Mark Miesch
Joint Center for Satellite Data Assimilation
UCAR Foothills Lab, Building 4
3300 Mitchell Lane
Boulder, CO 80301
miesch@ucar.edu : 303-497-8656


 
-- 
Mark Miesch
Joint Center for Satellite Data Assimilation
UCAR Foothills Lab, Building 4
3300 Mitchell Lane
Boulder, CO 80301
miesch@ucar.edu : 303-497-8656


 
-- 
Mark Miesch
Joint Center for Satellite Data Assimilation
UCAR Foothills Lab, Building 4
3300 Mitchell Lane
Boulder, CO 80301
miesch@ucar.edu : 303-497-8656


 
-- 
Mark Miesch
Joint Center for Satellite Data Assimilation
UCAR Foothills Lab, Building 4
3300 Mitchell Lane
Boulder, CO 80301
miesch@ucar.edu : 303-497-8656


 
-- 
Mark Miesch
Joint Center for Satellite Data Assimilation
UCAR Foothills Lab, Building 4
3300 Mitchell Lane
Boulder, CO 80301
miesch@ucar.edu : 303-497-8656


 
-- 
Mark Miesch
Joint Center for Satellite Data Assimilation
UCAR Foothills Lab, Building 4
3300 Mitchell Lane
Boulder, CO 80301
miesch@ucar.edu : 303-497-8656


 
-- 
Mark Miesch
Joint Center for Satellite Data Assimilation
UCAR Foothills Lab, Building 4
3300 Mitchell Lane
Boulder, CO 80301
miesch@ucar.edu : 303-497-8656



-- 
Mark Miesch
Joint Center for Satellite Data Assimilation
UCAR Foothills Lab, Building 4
3300 Mitchell Lane
Boulder, CO 80301
miesch@ucar.edu : 303-497-8656
