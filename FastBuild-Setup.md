# FastBuild integration

IBT only uses FastBuild for generation and compilation tasks. This limits work required to keep things up to date. 

FastBuild was picked from the huge amount of different build systems for following reasons:
* Performance _(duh...)_
* Lack of abstraction over command line options.
  * Allows to use the compilers documentation achieve the desired behavior.
  * All options are controlled by IBT or the user.
* Validation of build scripts.
* Active development and support.
* Simple but flexible project build scripts.
* Lots of additional features:
  * Distributed builds.
  * Caching of intermediate build artifacts. _(object files)_
  * Build monitoring.
  * And many more...

## Workspace setup

_**Note:** IBT provides a dependency to the latest `fastbuild-installer` package so you don't need to have it installed on your system beforehand._

Minimal recommended fastbuild files.
- fbuild.bff _(in your root source code directory)_
- configs.bff _(same as fbuild.bff)_
- projects.bff _(same as fbuild.bff)_
- <target>.bff _(directory of the defined target)_


### Contents of **fbuild.bff**

This file should contain [workspace settings](FastBuild-Settings) and [pipeline definitions](FastBuild-Pipelines) which define how to build your targets.

Each pipeline defines a set of stages and steps for all targets.
Pipelines can be extended as you please adding things like code generation, resource compilation, deploy commands, etc...


### Contents of **configs.bff**

This file should contain all configurations rule definitions.
Rules will be applied in order if the requirements are met. More information regarding rules can be found [here](FastBuild-Rules). 


### Contents of **projects.bff**

Most of the times contains include directives to the actual target .bff's.

_**Note:** Projects need to be added in an order that does not violate their dependencies._


### Contents of **<target>.bff** 

Describes a single target in your workspace. This can also be interpreted as a single project in a Visual Studio solution.

