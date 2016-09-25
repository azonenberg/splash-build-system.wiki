# Intro

TODO: write this

# Commands

## build

Usage: `splash build TARGET [args]`

Builds the specified list of targets. Unimplemented.

## init

Usage: `splash init CONTROL_SERVER [PORT]`

Initializes the current directory as a Splash working copy connecting to the specified control server and port. If the port number is not specified, it defaults to 49000.

    $ splash init localhost
    Initializing working copy at ./tests/MultiArch

## list-arches

Usage: `splash list-arches [target]`

Print a list of all configurations defined for the specified target. If no target is specified, print all configurations which have at least one target defined.

    $ splash list-arches
    i386-linux-gnu
    x86_64-linux-gnu

## list-configs

Usage: `splash list-configs`

Print a list of all configurations defined for any target or architecture(s).

    $ splash list-configs
    debug
    release

## list-targets

Usage: `splash list-targets`

Prints a list of all targets defined for any architecture(s), what toolchains they use, and what source file they were declared in.

    $ splash -nobanner list-targets
    Target                         Toolchain       Script
    MultiArch                      c++/generic     src/build.yml  


## list-targets-simple

Usage: `splash list-targets-simple`

    $ splash -nobanner list-targets-simple
    MultiArch