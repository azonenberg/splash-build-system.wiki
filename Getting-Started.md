# CentOS 7 / RHEL 7

## Package pre-requisites

So first we need the EPEL yum repository for cppcheck  
`$ sudo yum install epel-release`

Now we will install all the required packages for SPLASH itself  
`$ sudo yum install git gcc gcc-c++ flex bison make cmake cryptopp-devel yaml-cpp-devel cppcheck`

And now all the requires packages for Google protobuf  
`$ sudo yum install autoconf automake libtool curl unzip`

## Get SPLASH

`$ git clone https://github.com/azonenberg/splash-build-system.git`

## Get Google protobuf

`$ git clone https://github.com/google/protobuf.git`

## Build and install protobuf

`$ cd protobuf`  
`$ ./autogen.sh`  
`$ ./configure`  
`$ make -j$(nproc)`  
`$ make check -j$(nproc)`  
`$ sudo make install`  
`$ sudo ldconfig`  

## Build and install SPLASH

`$ cd splash-build-system`  
`$ git submodule update --init --recursive`  
`$ mkdir build`  
`$ cd build`  
`$ cmake ..`  
`$ make -j$(nproc)`  
`$ sudo make install`  

## Add /usr/local/lib to the library search path

`$ sudo sh -c "echo '/usr/local/lib' > /etc/ld.so.conf.d/local.conf"`  
`$ sudo ldconfig`  

## Note about Xilinx toolchain (ISE/Vivado) non-default install path

If your Xilinx toolchain is not installed in the default path at /opt/Xilinx you must set the install path in the XILINX environment variable.
