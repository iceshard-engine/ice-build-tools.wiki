# FastBuild integration

IBT only uses FastBuild for generation and compilation tasks. This limits work required to keep things up to date. 

FastBuild was picked from the huge amount of different build systems for following reasons:
* Speed _(duh...)_
* Lack of abstraction over compiler command line arguments.
  * Allows to just use the compilers documentation to add flags and get the desired behavior.
  * All options are controlled by us or the user.
* Simple to understand errors and validation of build scripts.
* Active development and great support when questions arise.
* Simple but flexible scripting language.
* Lots of additional features:
  * Distributed builds.
  * Caching of intermediate build artifacts. _(object files)_
  * Build monitoring.

## Workspace setup

_**Note:** IBT provides a dependency to the latest `fastbuild-installer` package so you don't need to have it installed on your system beforehand._

Minimal recommended fastbuild files.
- fbuild.bff _(in your root source code directory)_
- configs.bff _(same as fbuild.bff)_
- projects.bff _(same as fbuild.bff)_
- aliases.bff _(same as fbuild.bff)_
- <target>.bff _(directory of the defined target)_


### Contents of **fbuild.bff**

This file should contain [workspace settings](FastBuild-Settings) and [pipeline definitions](FastBuild-Pipelines) which define how to build your targets.

Each pipeline generally defines a set of stages and steps for all targets.
Pipelines can be extended as you please adding things like code generation, resource compilation, deploy commands, etc...


### Contents of **configs.bff**

This file should contain all configurations you want to utilize and rule definitions.
Rules will be applied in order if their requirements are met. More information regarding rules can be found [here](FastBuild-Rules). 


### Contents of **projects.bff**

Simples of them all, as it should only contains include directives to the actual target bffs.

_**Note:** Projects need to be added in an order that does not violate their dependencies._


### Contents of **alliases.bff** 

Definitions on how to define aliases for the resulting targets. This helps to run build commands using simpler targets like `all-x64-Debug` or `game-android-x64-Release`.


### Contents of **<target>.bff** 

Describes a single target in your workspace. This can also be interpreted as a single project in a VisualStudio solution.




