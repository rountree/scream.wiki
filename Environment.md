```
# #!/bin/bash NOPE

# Do not run this from the command like (e.g., ./scream.env)
# Rather, source the file (e.g., . ./scream.env)

# The former starts a new shell, makes the module modifications there, then exits 
# (wiping out the modifications which were local to that new shell instance).

# Note that order matters.  Intel and mvapich must come before netcdf and pnetcdf.

# Sourcing runs the commands in the current shell.
module --force purge
module load StdEnv cmake/3.14.5 mkl/2019.0 intel/19.0.4  mvapich2/2.3 netcdf-fortran/4.4.4 netcdf/4.4.1.1 pnetcdf/1.9.0
```