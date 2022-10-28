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

Both can co-exist and even be run together by defining proper aliases.

<details>
<summary><strong>Definition: </strong>Pipeline structures</summary>

```C
.Pipeline =
[
    .PipelineName = String
    .PipelinePlatform = String
    .PipelineToolchain = String
    .PipelineAllowUnityBuilds = Boolean

    .PipelineSteps = String[]
    .PipelineRequires = String[]

    .PipelineTasks = PipelineTask[]

    .PipelineVSInfo = PieplineVSInfo /* optional, vs-only */
]

.PipelineTask =
[
    .Step = String
    .Type = ChoiceOf{ 'Compile', 'Link', '...' } // TODO: Finish the list

    .AllowUnityBuilds = Boolean

    .TaskRequires = String[]

    .TaskCompiler = String
    .TaskCompilerFamily = String

    .TaskInputPattern = String[]
    .TaskInputAllowNoFiles = Boolean
    .TaskCustomOptions = String

    .CompilerOutputExtension = String
]

.PieplineVSInfo =
[
    .VSEnabled = Boolean /* required */
    .VSToolset = String /* required */
    .VSSuffix = String /* optional */
]
```

</details>
