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

<details>
<summary><strong>Definition: </strong>Pipeline structures</summary>

```C
.Pipeline =
[
    .PipelineName = String /* required */
    .PipelinePlatform = String /* required */
    .PipelineToolchain = String /* required */
    .PipelineAllowUnityBuilds = Boolean /* optional, default: false */

    .PipelineSteps = String[] /* required, default: ['Build', 'Link', 'Test'] */
    .PipelineRequires = String[] /* optional */

    .PipelineTasks = PipelineTask[] /* required, various defaults */

    .PipelineVSInfo = PieplineVSInfo /* optional, vs-only */
]

.PipelineTask =
[
    .Step = String /* required */
    .Type = ChoiceOf{ 'Compile', 'Link', 'Test' } /* required */

    .AllowUnityBuilds = Boolean /* optional */

    .TaskRequires = String[] /* optional */

    .TaskCompiler = String /* optional */
    .TaskCompilerFamily = String /* optional, compiler default */

    .TaskInputPattern = String[] /* optional, IBT default */
    .TaskInputAllowNoFiles = Boolean /* optional, default: false */
    .TaskCustomOptions = String /* optional */

    .CompilerOutputExtension = String /* optional or compiler default */
]

.PieplineVSInfo =
[
    .VSEnabled = Boolean /* required */
    .VSToolset = String /* required */
    .VSSuffix = String /* optional */
]
```

</details>

There are currently two default pipelines available to be used, modified or extended uppon.
- `.Pipeline_Windows_x64`
- `.Pipeline_Linux_x64`

### Pipeline: Windows-x64

This pipeline defaults to the Visual Studio 2019 toolset (v142) and defines four tasks:
* `.Task_BuildSources` - Used to compile C++ sources. _(.cxx and .cpp)_
* `.Task_BuildResources` - Used to build Windows SDK resource files. _(.rc)_
* `.Task_LinkExecutable` - Used to link libraries and object files into binaries. _(Outputs .dll or .exe)_
* `.Task_TestExecutable` - Used to run the previously build executable od DLL. _(Debug config only)_

It comes with three steps: Build, Link and Test


### Pipeline: Linux-x64

This pipeline defaults to the Visual Studio 2019 toolset (v142) and defines two tasks:
* `.Task_BuildSources` - Used to compile C++ sources. _(.cxx and .cpp)_
* `.Task_LinkExecutable` - Used to link libraries and object files into binaries. _(Outputs target executable)_

It comes with two steps: Build and Link


