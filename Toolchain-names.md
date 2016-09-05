Abstracted toolchain names provide the author of a build script with the ability to control which compiler(s) are used to build their projects.

The basic syntax for toolchains is "lang/toolchain/version" where:
* "lang" is an abbreviated version of the language name
* "toolchain" describes the specific toolchain requested. Use "generic" if you don't care; Splash will choose something sensible based on what compilers are available.
* "version" is an optional compiler version number in "1.2.3" format. A "+" character may be appended to the version number to indicate "this version or higher". Note that it is not legal to specify a version for a "generic" toolchain.

# C++

* c++/generic: Use any available compiler. Currently synonymous with "cpp/gnu" as no other toolchains are supported.
* c++/clang: Unimplemented; LLVM Clang compiler
* c++/gnu: GNU C++

# Other languages

Not yet implemented