PyTower currently has the following dependencies: cargo, git, and pip.

Within Python, PyTower has a few dependencies that are automatically installed (such as requests, numpy, and scipy)

## Dependencies
 - Python 3.10+

## Quick Installation
1. Download the `install-pytower.py` script from latest release
2. Run the installer script from command line using Python. For example, `python install-pytower-v0.2.0.py`. 
    - Alternatively, (on Windows) you can drag the install script onto python.exe or otherwise open the install script with python.exe

## Recommended Installation Instructions
1. (On Windows) Install [GitHub Desktop](https://desktop.github.com/) or [Git Bash](https://git-scm.com/download/win). 
2. Clone the repository by either using the GitHub Desktop GUI or using `git clone https://github.com/rainbowphysics/PyTower.git`. 
    - If typing `git` into the command line does nothing, you may have to add git manually to your PATH environment variable (C:\Program Files\Git).
3. Run `install.bat` (on Windows) or `install.sh` (on Linux). 
    - Alternatively, directly run `pip install -e .`. (`-e` flag must be included, install will break without it!) 

## Installing From Source
If for some reason you want to build the suitebro parser from source (as opposed to using the lib), you can use the flag `--install-option="--src"`. 

Example: `pip install -e . --install-option="--src"`

Note that this requires the latest version of Rust be installed, along with Build Tools for Visual Studio (2017) and Git Bash on Windows.

Once you've done this, you also have to configure PyTower to use suitebro parser source with `pytower config set from_source true`.

## Potential Issues
#### Suitebro parser does not install correctly
- In this case, manually install tower-unite-suitebro by brecert: https://github.com/brecert/tower-unite-suitebro
