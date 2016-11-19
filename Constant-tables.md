Named tables of constants are frequently used in embedded systems. These need to be accessed cross-language (firmware, HDL, test cases, etc).

Constant tables are YAML files with a .yml extension.

# Using constant tables

Create an entry in the "constants" section of your build.yml file, specifying the name of the constant table. Under this entry, add a list of generators you wish to use.

    constants:
        myconstants.yml:
            - c/enum
            - verilog/localparam

Once the table is declared, the generated table can be included in a source file just like an ordinary header file. The generated file's name is created from the base name (minus extension) of the constant table, plus a suffix which depends on the generator. For example to use a `c/enum` table in a C++ source file, you could do:

    #include "myconstants_enum.h"

# Constant table syntax

A constant table contains one or more blocks, each corresponding to an enumerated table of constants. The block contains metadata for the enumeration, as well as the list of values.

Example:

    opcodes:
        width: 8 # Width of the enum, in bits.
                 # May be rounded up to power of 2
                 # in non-HDL languages.
                 # Defaults to 32 if unspecified
        base: hex # Base of the numbers used in the list.
                  # Must be dec, hex, or bin.
                  # Defaults to dec if unspecified.
        values:
          OP_ADD: 42
          OP_SUB: 69
          OP_MUL: CC

# Generators

## c/define

This generator creates a C .h file called BASENAME_define.h. It contains a `#define` line for each constant in each table.

## c/enum

This generator creates a C .h file called BASENAME_enum.h. It contains an `enum` block for each constant table.

## verilog/define

This generator creates a Verilog .vh file called BASENAME_define.vh. It contains a `` `define`` line for each constant in each table.

## verilog/localparam

This generator creates a Verilog .vh file called BASENAME_localparam.vh. It contains a `localparam` line for each constant in each table.