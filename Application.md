# Overview

An application in IBT describes the general command line interface available in your project. By default, IBT provides a pre-defined class that comes with multiple commands which allow to generate various project files, build from command line, work with licenses and much more.

You are however allowed to extend the CLI to your heart's desire, using all the utility functions that IBT provides or extending existing commands.

## Defining an 'Application'

<details>
<summary>General definition:</summary>

```moonscript
import Application from require 'ice.application'

--
-- imported definitions of commands...
--

class ProjectApplication extends Application
    @name: '<name of the project>'
    @description: '<quick description of the project>'
    @commands: {
        '<command_string>': CommandClass
    }

    @arguments { 
         -- Flags and/or options available when no command was specified.
         -- Values are available via the 'args' parameter.
    }

    -- Callback executed when no command is selected
    execute: (args, project) =>
        print "Hello, World!"
  
```
</details>

From the definition we can see that there are only a handful of things to be defined. The **name** and **description** fields are not too important but can give some initial information about the project when using the CLI. _(If the execute command is not overridden)_

The most important field is the `commands` list. Here we provide information about what commands are available and under which names. When defining your own application, you need to provide all commands by yourself, including the built-in ones.

This allows you to change and/or extend the CLI to your liking.

> _**Note:** (v1.2.0) Currently, the internal implementation will always run conan and generate fastbuild scripts in the 'build' directory, even if you replace the **build** command to use a different build system)_

### The **execute** method

The 'execute' callback should be used to define behavior when no command was specified. This can be either a fallback to the build-in **help** command or specific behavior to your project, like printing a summary of issues from github.

This method gets access to some project values and actions using the 'args' param and also project details from the 'project' param.

<details>
<summary>Parameter details</summary>

```moonscript
-- Values for defined arguments in the Application type.
args = { ... }

-- The 'project' param is available starting from IBT/1.0.1
project = {
  script: @project_script
  workspace_dir: @workspace_root
  source_dir: @source_directory
  output_dir: @output_directory
  fastbuild_solution_name: @solution_name
  action: {
    install_conan_dependencies: -> ...
    generate_fastbuild_variables_script: -> ...
    generate_fastbuild_workspace_script: -> ...
  }
```
</details>

***

If the CLI should end up with an error, this can be done by returning a `false` value, any number that is not `0` or a table with the `return_code` and `message` fields.

Returning `false` or a `number` will always show an **unknown error** messages along with the return code. Returning a table allows to provide much more context to the error.

```moonscript
class App
  execute: (args, project) => 
    -- Always fail the CLI when no command is specified
    return_code: -2, message: "Please provide a command!"
```