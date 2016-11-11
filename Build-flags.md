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
* Analysis
* Debug
* Dialect
* Errors
* Libraries
* Optimization
* Output
* Warnings

# Analysis flags

# Debug flags

## debug/gdb

Applies at: software compilation

Generate debug information for GDB.

# Dialect flags

## dialect/c++11

Applies at: software compilation

Compile using the C++ 11 standard.

# Error flags

# Library flags

## library/optional/&lt;NAME&gt;

Applies at: software compilation, software linking

Searches for, and attempts to link to, the library called NAME.lib (on Windows) or libNAME.so/libNAME.a (on POSIX).

If the library was found, the global symbol HAVE_LIB_&lt;NAME$gt; is defined at compile time. If NAME contains characters which are not valid in a C identifier, such as '-' or '.', they are replaced with underscores.

## library/required/&lt;NAME&gt;

Applies at: software linking

Searches for, and attempts to link to, the library called NAME.lib (on Windows) or libNAME.so/libNAME.a (on POSIX).

If the library is not found, the build fails.

# Optimization flags

## optimize/none

Applies at: software compilation

Disables all optimizations. If this is not possible, use the lowest optimization level available.

## optimize/speed

Applies at: software compilation

Optimize for performance.

# Output flags

## output/reloc

Applies at: software compilation, software linking

Generate relocatable code (without use of absolute addresses)

## output/shared

Applies at: software linking

Produce a shared library instead of an executable.

# Warning flags

## warning/max

Applies at: software compilation

Enables all warning messages for the specified toolchain.