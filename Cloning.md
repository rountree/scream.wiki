```
#!/bin/bash

# Takes just shy of 5 minutes to run on the vast filesystem on Quartz.

# Here's the plan.
# Clone the official scream repo, call it "upstream".
# Push to our existing fork that lives on my github account, called "blr".

# This script will populate the following directories.
# ANYTHING ALREADY IN THOSE DIRECTORIES WILL BE BLOWN AWAY.
#
#       ${SCREAM_ROOT}/repos/scream
#       ${SCREAM_ROOT}/build/scream
#       ${SCREAM_ROOT}/install/scream


# This script assumes github ssh keys are already set up.
export SCREAM_ROOT=${HOME}/v
export SCREAM_UPSTREAM=git@github.com:E3SM-Project/scream.git
export SCREAM_BLR=git@github.com:rountree/scream.git
export SCREAM_BRANCH=aarondonahue/p3_rapid_data_creation

# Shouldn't have to change anything below this point

# We'll be cloning scream into this directory
export SCREAM_REPO_DIR=${SCREAM_ROOT}/repos/scream
export SCREAM_BUILD_DIR=${SCREAM_ROOT}/build/scream
export SCREAM_INSTALL_DIR=${SCREAM_ROOT}/install/scream

# Cleanup and recreate the directories
rm -rf ${SCREAM_REPO_DIR} ${SCREAM_BUILD_DIR} ${SCREAM_INSTALL_DIR}
mkdir -p ${SCREAM_REPO_DIR} ${SCREAM_BUILD_DIR} ${SCREAM_INSTALL_DIR}

#
# Clone
#

# Begin by making a clone of scream on github.  This allows branches to be 
# backed up remotely without bothering the main repo.  After that...
git clone --origin upstream --recurse-submodules --jobs 10 --branch ${SCREAM_BRANCH} ${SCREAM_UPSTREAM} ${SCREAM_REPO_DIR}
git submodule sync --recursive
git submodule update --recursive

# Tell our repo where blr lives
cd ${SCREAM_REPO_DIR}
git fetch
git remote add blr ${SCREAM_BLR}
git push blr ${SCREAM_BRANCH} 
```