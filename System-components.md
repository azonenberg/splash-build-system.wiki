# Introduction

This page describes all of the major blocks in a Splash system. They may all run on one developer's PC for a small-scale system, or be run across many workstations and servers in a large-scale environment.

All communications between nodes are performed using Google Protocol Buffers. There is currently no security however the socket wrapper class will be replaced by a TLS 1.2 stream before the first release.

Once TLS is deployed, client certificates may be used to identify individual nodes to the server, although shared-secret authentication will be supported for smaller deployments or localhost applications.

# Developer Client (spmake, formerly splash)

Main page: [[client]]

The Splash client is the primary user interface for developers to interface with the system. It sends commands to splashctl and displays the results. It must be able to reach the splashctl server, but does not need network access to any other part of the system.

Implementation status: Initial skeleton added 2016-09-20, not yet usable for much.

# Developer Service (splashdev)

An instance of the Splash developer service must be running on each developer workstation. It must be able to reach the splashctl server, but does not need network access to any other part of the system.

splashdev runs a file notifier on the developer's working copy. Each time a source file changes, it is re-hashed and sent to the splashctl server, which evaluates dependencies for that node. (This replaces the FUSE hashing filesystem in Google's deployment of Blaze.)

Implementation status: Largely feature complete

# Control Server (splashctl)

Exactly one instance of the Splash controller must be running in any given deployment. It must be on a server that is accessible to all developer workstations and build servers.

splashctl's function is to maintain a directed acyclic graph in memory that has a node representing each input or output file in the system. Whenever a developer requests a build, it traverses the graph from the target object. If a source file node does not have its data in cache, the splashdev service sends the modified file to the server. If an output file node does not have its data in cache, splashdev dispatches a list of build operations to the scheduler to generate the file.

The scheduler then sends the jobs to build nodes. Build nodes do not need to have identical configurations; the scheduler ensures that build nodes only get jobs which can be compiled using tools and libraries available to them.

Implementation status: Accepts connections from clients and keeps track of working copy state and available toolchains. Parses build.yml files, scans source files for dependencies, and creates the dependency graph. Cannot actually dispatch build commands yet.

# Build Server (splashbuild)

An instance of the Splash build server must be running on each build node. It must be able to reach the splashctl server, but does not need network access to any other part of the system.

During startup, the build server searches the local filesystem and identifies compilers and toolchains present on the system, then reports them to splashctl.

The build server accepts build commands from splashctl, executes them, then returns the command's output file, stdout, and sterr (plus log files if any) to the server.

Implementation status: Initial toolchain reporting and dependency scanning are working, cannot actually build anything yet

# Example dataflow

TODO: clarify more?

* Splashctl initializes
* Splashbuild instance starts up on build node
* Splashbuild enumerates compilers on local machine
* Splashbuild reports available compilers, number of CPU cores, amount of RAM, etc to splashctl
* Splashdev instance starts up on developer workstation
* Splashdev hashes all source files in working copy and sends list of hashes to splashctl
* Splashctl requests contents of any source files that it doesn't have in the cache
* Splashctl creates graph nodes for additional source files as needed, creating multiple nodes if a file is compiled by different compilers etc
* Splashctl creates a "dependency scan" job, requesting a specific compiler, for each source file
* Splashctl finds an available build server and pushes the dependency scan job to it
* Build server uses the requested compiler to find dependencies for that file