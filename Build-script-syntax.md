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

This node specifies the [[name of the toolchain|Toolchain names]] being configured.

Example:

    toolchain:     cpp/generic

## arches (optional)

This node contains a list of [[architecture triplets|Architecture-triplets]] to build the target for.

Example:

    arches:
        - global
        - i386-linux-gnu

## flags (optional)

This node contains a list of [[build flags|Build-flags]] which apply to all configurations.

## configurations (optional)

This node contains one or more children 

# Target Block