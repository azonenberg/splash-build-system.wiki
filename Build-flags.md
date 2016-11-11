# Introduction

A build in Splash is controlled by flags, just like with a conventional build system. The key difference is that Splash abstracts the flags in order to prevent end user build scripts from needing extensive conditional logic to support different compilers.

The internal Splash driver code for a specific toolchain is responsible for translating the meta-flag to a toolchain-specific flag, or terminating the build with an error if the flag requests an operation that the target toolchain is not capable of performing.

Any given flag will apply at one or more of the following points in a build:
* Software compilation
* Software linking
* HDL synthesis
* HDL technology mapping
* HDL place-and-route
* Bitstream or firmware image creation

Flags are divided into groups based on what they configure:
* Warnings
* Errors
* Optimization
* Debug
* Analysis
* Dialect
* Output

# Warning flags

## warning/max

Applies at: software compilation

Enables all warning messages for the specified toolchain.

# Error flags

# Optimization flags

## optimize/none

Applies at: software compilation

Disables all optimizations. If this is not possible, use the lowest optimization level available.

## optimize/speed

Applies at: software compilation

Optimize for performance.

# Debug flags

## debug/gdb

Applies at: software compilation

Generate debug information for GDB.

# Analysis flags

# Dialect flags

## dialect/c++11

Applies at: software compilation

Compile using the C++ 11 standard.

# Output flags

## output/reloc

Applies at: software compilation, software linking

Generate relocatable code (without use of absolute addresses)

## output/shared

Applies at: software linking

Produce a shared library instead of an executable.