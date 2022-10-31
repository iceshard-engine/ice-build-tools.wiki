# What is needed

The IBT conan package can be easily installed in any project. The recipe makes use of the deploy functionality of Conan which will copy all required files into your workspace.

This is achieved using the `conan install` command with an explicit package reference. In the default case the reference would be `ice-build-tools/<version>@iceshard/stable`. Additional arguments can be provided, like `-if` which tells the command where to install the given package.

## Installation and overview

First, check which version of IBT _(starting from 1.0.0)_ you want to install and run one the following commands:

```bash
# Run this command in your projects folder
conan install ice-build-tools/1.0.0@iceshard/stable

# ... or this command if you want to install IBT in a different location
conan install ice-build-tools/1.0.0@iceshard/stable -if path/to/project
```

After it successfully installs the IBT you will find a few new files and folders.
* The main script which is `ibt.bat` or `ibt.sh` depending on the OS you are using.
* The `workspace.moon` script which describes your basic setup.
* The `tools` directory which will contain the most basic `conanfile.txt`.
* The `deploy_manifest.txt` which contains the summary of deployed files and can be removed.


### The 'ibt.*' shell scripts

These scripts ensure and wrap access to the packages referenced in 'tools/conanfile.txt' and access the command line tools from a virtual environment.

_Please see [application](Application) and [commands](Commands) for more details._


### The 'workspace.moon'

_Please see [workspace](Workspace) for more details._

 
### The 'tools/conanfile.txt'

This file is used to control the installed version of IBT and additional tools that should be updated separately from your project's direct dependencies. 
In most cases this will not change often.


## Project templates _(planned-feature)_

Using the **template** option of this conan package you can select what project template you want to use when installing IBT.

This allows the package to setup the whole workspace for various scenarios. By default, the installation will setup a "Hello, World" project using a dependency on `fmt` to showcase the simplest setup.

Additional planed templates are:
- **IceShard Game** - _(iceshard-game, game)_ Setups the workspace with all dependencies required to create a simple 2D game with iceshard.
- **IceShard Module** - _(iceshard-module)_ Setups the workspace with all dependencies required to create a module for iceshard.

Examples on how to install a specific project template.

```bash
# Installation without an argument will setup a "Hello, World" project.
conan install ice-build-tools/1.0.0@iceshard/stable

# The 'game' or'iceshard-game' templates will setup the project using the IceShard game framework.
conan install ice-build-tools/1.0.0@iceshard/stable -o"template=game"
conan install ice-build-tools/1.0.0@iceshard/stable -o"template=iceshard-game"

# The 'iceshard-module' template will setup the project for a DLL module that can be consumed by game projects.
conan install ice-build-tools/1.0.0@iceshard/stable -o"template=iceshard-module"
```

More on this feature coming soon.