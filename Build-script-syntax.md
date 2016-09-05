# Introduction

Build scripts are [YAML](http://yaml.org/) files and must have the name "build.yml" to be recognized by Splash.

A build script consists of one or both of the following:
* Configurations
* Targets

If both blocks are present in the same script the configuration block MUST come first.

Splash configurations use directory-level scoping. If a target does not specify an optional property (target architecture, compiler flags, etc) then the default value defined in the parent directory will be inherited. If a target specifies a property, then this value replaces the inherited default.

In order to append to the parent scope's value (for example, to add an additional compiler flag while keeping the defaults) the special keyword "global" may be included in the list. This keyword expands to "flags from parent scope" when the graph is rebuilt.

# Configurations

The configurations block consists of one or more YAML documents (beginning with a "---" line), each containing a single node. This node MUST be named "recursive_config" or "file_config". These are reserved names which MUST NOT be used as the names for targets.

If the name of the node is "recursive_config" then the configuration applies to all targets that are:
* Declared in the current file
* Declared in subdirectories of the current file's parent folder

If the name of the node is "file_config" then the configuration applies only to targets declared in the current file.

The configuration node MAY contain the following nodes:

## toolchain (required)

This node specifies the [[name of the toolchain|Toolchain names]] being configured. It is illegal to have more than one recursive_config or file_config node for the same toolchain in the same build script, however multiple nodes each configuring separate toolchains are allowed.

Example:

    toolchain:     c++/generic

## arches (optional)

This node contains a list of [[architecture triplets|Architecture-triplets]] to build targets for.

Example:

    arches:
        - global
        - i386-linux-gnu

## flags (optional)

This node contains a list of [[build flags|Build-flags]] which apply to all configurations.

Example:

    flags:
        - warning/max
        - debug/gdb
        - dialect/c++11


## configurations (optional)

This node contains one or more child nodes specifying [[build flags|Build-flags]] for different configurations of the build (example: debug vs release use different levels of optimizations).

If a configuration from the parent scope is not specified in a child script, the flags for that configuration are inherited unchanged.

Note that the configuration-specific flags are appended to the project-wide flags; the "global" flag imports the _configuration-specific flags_ from the _parent scope_. There is no way to prevent a particular configuration from inheriting the project-wide flags from the current scope.

Example:

    configurations:
        debug:
            - optimize/none
        release:
            - optimize/speed

# Target Block

The target block contains one or more target nodes. The name of the node is used as the base name for the target's output; the file extension (if any) is defined by the toolchain and architecture being targeted.

Each target node MAY contain one or more of the following nodes:

## toolchain (required)

This node specifies the [[name of the toolchain|Toolchain names]] used to build the target.

TODO: add ability to override toolchain per architecture for some weird reason?

Example:

    toolchain:     cpp/generic

## type (optional)

This node specifies the type of output file being requested.

Legal values:
* exe (default for CPU-based architectures)
* lib/shared
* lib/static

TODO: Define types for FPGAs etc

## arches (optional)

This node contains a list of [[architecture triplets|Architecture-triplets]] to build the target for.

Example:

    arches:
        - global
        - i386-linux-gnu

## sources (required)

This node contains a list of source files to compile in order to produce the requested output.

Example:

    sources:
        - main.cpp

## flags (optional):

This node contains a list of [[build flags|Build-flags]] which apply to all configurations of the target.

Example:

    flags:
        - global
        - optimize/size

## TODO

Decide if we should allow configuration-specific flags per target