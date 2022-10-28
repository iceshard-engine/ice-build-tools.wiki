# What is needed

The IBT conan package can be easily installed in any project. The recipe makes used of the deploy functionality of Conan which will copy all required files into your workspace.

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
  * _The default behavior can be changed, see [IBT Package Optins](#ibt-package-options)._
* The `workspace.moon` script which describes your projects basic setup.
* The `tools` directory which will contain `conanfile.txt` and `application.moon`.
* The `deploy_manifest.txt` which contains the summary of deployed files and can be removed.

### The 'ibt.*' shell scripts

These scripts ensure and wrap access to the packages referenced in 'tools/conanfile.txt' and access the command line tools from a virtual environment.

The available commands are defined in 'tools/application.moon' and can be changed or extended freely. For more information on commands see **TODO-COMMAND-LINK**.

### The 'workspace.moon'


 
### The 'tools/conanfile.txt'

This file is used to control the installed version of IBT and additional tools that should be updated separately from your projects direct dependencies. 
In most cases this will not change often.



