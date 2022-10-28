# Overview

Currently you can replace, extend or update the following global FastBuild variables used by IBT.

* `^BuildPipelines = PipelineDefinition[]`
* `^ConfigurationList = ConfigDefinition[]`
* `^GlobalRules = GlobalRuleDefinition[]`
* `^SolutionItems = String[]`

## Build pipelines

A build pipeline structure is defined in the following maner:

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
