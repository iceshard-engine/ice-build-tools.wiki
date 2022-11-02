# Overview

Currently you can replace, extend or update the following global FastBuild variables used by IBT.

* `^BuildPipelines = PipelineDefinition[]`
* `^ConfigurationList = ConfigDefinition[]`
* `^GlobalRules = GlobalRuleDefinition[]`
* `^SolutionItems = String[]`

## Build pipelines

Pipelines define a list of steps and tasks to do for each target that was defined in the workspace. Pipelines can be defined for totally separate tasks and subset of sources.

For example, you can have the following two pipelines:
* C++ pipeline to build executables.
* ShaderCompiler pipeline to compile shader sources _(for ex.: .glsl)_ to SPIR-V.

Both can co-exist and even be run together or separately.

There are currently two default pipelines available to be used, modified or extended uppon.
- `.Pipeline_Windows_x64`
- `.Pipeline_Linux_x64`

More on this can be found under [build pipelines](FastBuild%3A-Build-Pipelines).