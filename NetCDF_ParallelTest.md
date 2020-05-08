In `<TOP_DIR_JEDI_STACK>/pkg/netcdf-c-4.7.0/build/nc_test4/run_par_test.sh` change the following line,
```
mpiexec -n 16 ./tst_parallel3
```
to,
```
qsub -q express -l walltime=00:05:00,mem=192G,ncpus=48 -l wd -l storage=scratch/access+scratch/dp9+gdata/access+gdata/dp9+gdata/hh5 -V -- mpiexec -n 16 ./tst_parallel3
```

The script, `run_par_test.sh` will run as a batch job and also it will use OpenMPI that uses Gadi interconnect.

Then run `make ckeck`

See https://track.nci.org.au/servicedesk/customer/portal/5/HELP-169370 for further details. 