# What is needed

To start using IBT we need to get access the commands it provides. This can be achieved in multiple ways:
1. Semi-Automatic installation
  * Creating a script that checks for the conan package
  * _(if missing)_ Installs the IBP
  * _(if missing)_ Generates the scripts to access the exported paths values
  * Accesses the generated batch scripts to access the IBT command line
2. Manual installation
  * Install the desired conan package.
  * Generate the batch scripts in your project.
  * Use the generated scripts to access the IBT commandline.

With the first approach you will end up with a not-so-nice batch and/or shell script in your repository. However, updating IBT works quite well using this approach, as you only need to delete the generated files and the script will setup everything from scratch every time.

With the manual approach you don't need anything (todo-check) to be submitted to your repository. However, you need to run the setup whenever your generated scripts are deleted.

## Semi-Automatic installation
TBD

## Manual installation
* _Requires: conan package manager_
