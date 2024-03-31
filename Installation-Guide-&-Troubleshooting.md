PyTower currently has the following dependencies: cargo, git, and pip.

Within Python, PyTower has a few dependencies that are automatically installed (such as requests, numpy, and scipy)

## Installation Instructions
1. Download Rust (latest nightly build): https://www.rust-lang.org/tools/install
2. (On Windows) Download Git Bash: https://git-scm.com/download/win
3. Ensure that `git` and `cargo` are added to the PATH environment variable. You can test this by running `git --version` and `cargo --version` in command line.
4. (On Windows) Install Build Tools for Visual Studio (2017 or later with C++): https://visualstudio.microsoft.com/downloads/?q=build+tools#build-tools-for-visual-studio-2022
5. In the root repository directory, run `pip install -e .`

### Potential Issues
#### Suitebro parser does not install correctly
- In this case, manually install tower-unite-suitebro by brecert: https://github.com/brecert/tower-unite-suitebro
