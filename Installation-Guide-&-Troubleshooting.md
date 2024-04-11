PyTower currently has the following dependencies: cargo, git, and pip.

Within Python, PyTower has a few dependencies that are automatically installed (such as requests, numpy, and scipy)

## Recommened Installation Instructions
1. (On Windows) Install Git Bash: https://git-scm.com/download/win. 
2. Clone the repository using `git clone https://github.com/rainbowphysics/PyTower.git`. If typing `git` into the command line does nothing, you may have to add git manually to your PATH environment variable.
3. Install Rust (latest stable build): https://www.rust-lang.org/tools/install
4. Ensure that Rust `cargo` is added to the PATH environment variable by running `cargo --version`.
5. Install Build Tools for Visual Studio (2017 or later) with Visual C++: https://visualstudio.microsoft.com/downloads/?q=build+tools#build-tools-for-visual-studio-2022
6. In the root repository directory, run `pip install -e .`. Note that the `-e` flag is important and the install will break without it

## Alternative Installation Instructions (without `git clone`)
1. Download release .zip or .tar.gz and extract in directory of choice
2. Install Rust (latest stable or nightly): https://www.rust-lang.org/tools/install
3. (On Windows) Download Git Bash: https://git-scm.com/download/win
4. Ensure that `git` and `cargo` are added to the PATH environment variable. You can test this by running `git --version` and `cargo --version` in command line.
5. (On Windows) Install Build Tools for Visual Studio (2017 or later with C++): https://visualstudio.microsoft.com/downloads/?q=build+tools#build-tools-for-visual-studio-2022
6. In the root repository directory, run `pip install -e .`

## Installing From Source
If for some reason you want to build the suitebro parser from source (as opposed to using the lib), you can use the flag `--install-option="--src"`. 

Example: `pip install -e . --install-option="--src"`

Note that this requires the latest version of Rust be installed, along with Build Tools for Visual Studio (2017) and Git Bash on Windows

## Potential Issues
#### Suitebro parser does not install correctly
- In this case, manually install tower-unite-suitebro by brecert: https://github.com/brecert/tower-unite-suitebro
