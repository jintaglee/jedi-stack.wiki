Hi Jin - It sounds like you are indeed making progress - all the things you are asking about are optional extras so I hope you have the base packages all set.

First, about ODC.  This is an ECMWF product and we do not have permission to distribute it.  When ECMWF issues a public release, then we can make our fork available as we have done with eckit, ecbuild, fckit, and atlas.  But, ECMWF has not yet issued a public release for ODC.  So, the academy accounts do not have access to it and that is not likely to change soon.

But, you should not need odc - currently this is an optional extension.  All the tests in, for example, ufo-bundle and fv3-bundle should pass without odc.  To my knowledge, the only tests that will fail are a few tests in the ioda-converters repository.

Regarding odyssey and odc_ROOT, I think you're correct that that is a typo in the tcl modules.  If you check the lua modules in the modulefiles directory, you'll see that they set odc_ROOT (lower case).  It looks like when I made the tcl modules for discover, I used upper case instead of lower case.  So, this is only a bug for discover - not in the develop branch.

However, as you have discovered, odyssey is a python interface to odc.  So, when you install odc, it does not build any python packages.  The python packages are installed by odyssey.

But there is a problem.  Building odyssey as a module can be useful on one's own laptop or workstation.  However, it is not well suited for HPC systems.  The reason is that these are python libraries.  With python's setup tool, you only have two options - either to install the python packages in system directories or to install the packages in user space.  On an HPC system, you don't have permission to install them in system space.  So, you have to install it in your user space.  But if you do this, then it is not available to other users - only to you.

So, for this reason (and also because it is not required for most bundles), odyssey is not installed as part of the JEDI stack on Discover.  That's why I never noticed the bug you mentioned.  I have not used odyssey on Discover - I don't know if anyone else has.  If they did, then they did so by installing it in their own user space.

We still do not have a good strategy for providing JEDI python dependencies.  The proper way to handle this would be to set up python virtual environments that can be ported to each user's python user space.  But we have not had time yet to implement this.

Thanks also for finding the bugs with Armadillo - that it is in the configuration but there is no build script for it.  This is a vestige from the first jedi docker and singularity containers, which were implemented before the jedi-stack repository existed.  They had armadillo.  But, to my knowledge, armadillo is not used at all by JEDI, so it is not a dependency.  I have never built it as part of the jedi-stack.   ecbuild may look for it and give you a warning if it can't find it, but you can ignore that warning.  It's no longer in the containers and it's not in any of the jedi stacks that I maintain.

So, in short, my recommendation for now is just not to install armadillo, odc, and odyssey.  Armadillo is not needed.  odc can wait until there is a public release.  And odyssey may best be installed by users in their own python user space.  If odc and odyssey become JEDI dependencies in the future, then we will provide instructions on how users can install odyssey themselves.

I hope this helps - please don't hesitate to ask if you have more questions.

Best wishes,
- Mark


On Wed, Mar 4, 2020 at 11:13 PM Jin Lee <jin.lee@bom.gov.au> wrote:
Hi Mark again,
 
I notice that a script that builds armadillo seems to be missing (libs/build_armadillo.sh). Do you have a copy of the script that I can use? Or if you can tell me what version was used I will build it manually.
 
One other thing: in "modulefiles/mpi/compilerName/compilerVersion/mpiName/mpiVersion/odyssey/odyssey.lua" there're following lines,
 
local odc_lib = pathJoin(os.getenv("odc_ROOT"), "lib")
local olib_pattern = pathJoin(base, "lib/python3*/site-packages")
local odyssey_lib = capture(string.format("echo %s", olib_pattern))
 
 
The environment variable $odc_ROOT doesn't exist and instead "odc" modulefile exports $ODC_ROOT. Is that a typo in "odyssey.lua"?
 
Another thing I don't quite understand is that ODC build doesn't seem to produce "lib/python3*/site-packages". Should ODC build produce a Python site-packages?
 
Thank you for your help.
 
 
 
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