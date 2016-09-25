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
    Initializing working copy at /nfs4/home/azonenberg/code/splash-build-system/tests/MultiArch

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