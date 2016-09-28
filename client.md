# Intro

TODO: write this

# Commands

## build

Usage: `splash build [args]`

Builds the specified list of targets.

Arguments:
* `--arch ARCH`: Only build targets for the specified architecture
* `--config CONFIG`: Only build targets for the specified configuration
* `target name`: Only buildd targets with the specified name

## dump-graph

Usage: `splash dump-graph`

Prints the entire dependency graph for the current working copy to stdout in graphviz format. The `--nobanner` option is typically used so that the output can be directly passed to `dot`.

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

## list-clients

Usage: `splash list-clients`

Print a list of all clients currently connected to the server.

    $ splash list-clients
    Type            Hostname             UUID                          
    splashdev       skipjack             3d94aecb-9c82-480c-aaa9-9768d52695f2
    splash          skipjack             3d94aecb-9c82-480c-aaa9-9768d52695f2
    splashbuild     skipjack             7d01bdc4-c437-4401-a1b6-e68a99ca579c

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

Prints a list of all targets defined for any architecture(s), one entry per line, with no pretty-printing.

    $ splash -nobanner list-targets-simple
    MultiArch

## list-toolchains

Usage: `splash list-toolchains`

Lists all toolchains provided by an active build client, including the supported languages/architectures, which nodes they are provided by, and which toolchain names they provide.

    $ splash list-toolchains
    Version              Hash            Languages       Name                      Architectures             Nodes                         
    ------------------------------------------------------------------------------------------------------------------------
    Xilinx ISE 14.7      ...de3ac0c1e    Verilog         verilog/generic           artix7-xc7a100t           83365e91-adaa-4d12-bb51-5735b414b1fc
                                                         verilog/ise               artix7-xc7a200t                                         
                                                         verilog/ise/14            coolrunner2-xc2c128                                     
                                                         verilog/ise/14.7          coolrunner2-xc2c256                                     
                                                         verilog/ise/14.7.0        coolrunner2-xc2c32a                                     
                                                                                   coolrunner2-xc2c64a                                     
                                                                                   kintex7-xc7k160t                                        
                                                                                   kintex7-xc7k70t                                         
                                                                                   spartan3a-xc3s200a                                      
                                                                                   spartan3a-xc3s50a                                       
                                                                                   spartan6-xc6slx16                                       
                                                                                   spartan6-xc6slx25                                       
                                                                                   spartan6-xc6slx25t                                      
                                                                                   spartan6-xc6slx4                                        
                                                                                   spartan6-xc6slx45                                       
                                                                                   spartan6-xc6slx45t                                      
                                                                                   spartan6-xc6slx75                                       
                                                                                   spartan6-xc6slx75t                                      
                                                                                   spartan6-xc6slx9                                        
                                                                                   zynq7-xc7z010                                           
                                                                                   zynq7-xc7z020                                           
                                                                                   zynq7-xc7z030                                           
    ------------------------------------------------------------------------------------------------------------------------
    GNU C 4.9.2          ...910854f88    C               c/generic                 mips-elf                  83365e91-adaa-4d12-bb51-5735b414b1fc
                                                         c/gnu                                                                             
                                                         c/gnu/4                                                                           
                                                         c/gnu/4.9                                                                         
                                                         c/gnu/4.9.2                                                                       
    ------------------------------------------------------------------------------------------------------------------------
    Xilinx Vivado 2014.4 ...f990afeeb    Verilog         verilog/vivado/2014       artix7-xc7a100t           83365e91-adaa-4d12-bb51-5735b414b1fc
                                                         verilog/vivado/2014.4     artix7-xc7a200t                                         
                                                         verilog/vivado/2014.4.0   kintex7-xc7k160t                                        
                                                                                   kintex7-xc7k70t                                         
                                                                                   zynq7-xc7z010                                           
                                                                                   zynq7-xc7z020                                           
                                                                                   zynq7-xc7z030                                           
