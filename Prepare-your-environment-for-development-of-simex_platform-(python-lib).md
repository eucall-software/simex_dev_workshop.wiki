# Follow these instructions before starting to develop in the python library part of simex_platform
## Get a github account
## Fork the simex_platform repository
While logged in on github, click the "Fork" button on the top right of [eucall-software/simex_platform](https://github.com/eucall-software/simex_platform#fork-destination-box).

## Clone your forked repository:
In your $HOME, do

   `$> git clone git@github.com:<your_github_username>/simex_platform`

## Check out the python3 branch:

   `$> cd simex_platform`

   `$> git checkout python3`

## Activate the simex environment:

   `$> module load simex`

## Modify your PYTHONPATH to load the SimEx library from your development repository

   `$> export PYTHONPATH=$HOME/simex_platform/Sources/python:$PYTHONPATH`

## Check that it works:

   `$> python -c "import SimEx; print(SimEx.__file__)"`

should return something like 

   `/home/<your_user_name>/simex_platform/Sources/python/SimEx/__init__.py`

