Build scripts are [YAML](http://yaml.org/) files and must have the name "build.yml" to be recognized by Splash.

A build script consists of at least one of the following:
* Configuration block
* Target block

If both blocks are present in the same script the configuration block MUST come first.

# Configuration Block

A configuration block consists of one or more YAML documents (beginning with a "---" line), each containing a single node. This node MUST be named "recursive_config" or "file_config". These are reserved names which MUST NOT be used as the names for targets.

If the name of the node is "recursive_config" then the configuration applies to all targets that are:
* Declared in the current file
* Declared in subdirectories of the current file's parent folder

If the name of the node is "file_config" then the configuration applies only to targets declared in the current file.

The configuration node MAY contain the following nodes:

## toolchain (required)

This node specifies the [[name of the toolchain|Toolchain names]]

# Target Block