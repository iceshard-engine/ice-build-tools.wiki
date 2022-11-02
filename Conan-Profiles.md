# Overview

IBT uses a flexible matching mechanism between Conan dependencies and fastbuild [pipelines](Build-Pipelines).
To ensure that IBT properly generates fastbuild bindings for conan packages, we need to define a list of conan profiles we want to access.

This list is very similar to what you would find in a `conan_profile.txt` file. The difference is that it allows to handle multiple profiles in one location, generate all required bindings by IBT.

<details>
<summary><strong>Definition:</strong> profile list</summary>

```json with comments
[
  {
    "name": "string", # Used for printing messages and errors when validating the profile
    "id": "string", // OS-Unique identifier for this entry. Used to generate directories and identifiers in FastBuild scripts.
    "os": "string of [Windows|Linux]", // Used to filter out profiles not to be used on a specific OS. Same as in Conan.
    "arch": "string of [x86_64]", // Only 64bit currently. Same as in Conan.
    "build_type": "string of [Debug|Release]", // Same as in Conan.
    "compiler": { 
      "name": "string of [Visual Studio|clang|gcc]", // Name of the compiler. Same as in Conan
      "version": "string", // Compiler version. Same as in Conan.
      "libcxx": "string", // The standard library used by this profile. Unix only. Same as in Conan.
    }
  }
]
```

</details>