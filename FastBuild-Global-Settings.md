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
