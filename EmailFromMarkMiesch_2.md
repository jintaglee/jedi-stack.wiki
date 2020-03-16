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