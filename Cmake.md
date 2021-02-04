```
#!/bin/bash

export SCREAM_SRC=${HOME}/v/repos/scream
export SCREAM_BUILD=${HOME}/v/build/scream

#
# Build
#

rm -rf ${SCREAM_BUILD}
mkdir -p ${SCREAM_BUILD}

cmake                                                                           \
        -D CMAKE_C_COMPILER=$(which icc)                                        \
        -D CMAKE_CXX_COMPILER=$(which mpicxx)                                   \
        -D CMAKE_BUILD_TYPE=Debug                                               \
        -D EKAT_DEFAULT_BFB=ON                                                  \
        -D SCREAM_DOUBLE_PRECISION=FALSE                                        \
        -C ${SCREAM_SRC}/components/scream/cmake/machine-files/quartz.cmake     \
        -S ${SCREAM_SRC}/components/scream                                      \
        -B ${SCREAM_BUILD}
```