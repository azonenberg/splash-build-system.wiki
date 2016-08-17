# Introduction

This page describes all of the major blocks in a Splash system. They may all run on one developer's PC for a small-scale system, or be run across many workstations and servers in a large-scale environment.

All communications between nodes are performed using TLS 1.2. Client certificates may be used to identify individual nodes to the server, although shared-secret authentication is supported for smaller deployments or localhost applications.

# Developer Client (splash)

The Splash client is the primary user interface for developers to interface with the system. It sends commands to splashctl and displays the results. It must be able to reach the splashctl server, but does not need network access to any other part of the system.

# Developer Service (splashdev)

An instance of the Splash developer service must be running on each developer workstation. It must be able to reach the splashctl server, but does not need network access to any other part of the system.

splashdev runs a file notifier on the developer's working copy. Each time a source file changes, it is re-hashed and sent to the splashctl server, which evaluates dependencies for that node. (This replaces the FUSE hashing filesystem in Google's deployment of Blaze.)

# Control Server (splashctl)

Exactly one instance of the Splash controller must be running in any given deployment. It must be on a server that is accessible to all developer workstations and build servers.

splashctl's function is to maintain a directed acyclic graph in memory that has a node representing each input or output file in the system. Whenever a developer requests a build, it traverses the graph from the target object. If a source file node does not have its data in cache, the splashdev service sends the modified file to the server. If an output file node does not have its data in cache, splashdev dispatches a list of build operations to the scheduler (splashsched) to generate the file.

# Scheduling Server (splashsched)

Exactly one instance of the Splash scheduler must be running in any given deployment. It must be on a server that is accessible to all build servers, but does not need to be reachable from developer workstations.

The scheduling server takes lists of build operations from the control server, then dispatches them to build nodes. Build nodes do not need to have identical configurations; splashsched ensures that build nodes only get jobs which can be compiled using tools and libraries available to them.

# Build Server (splashbuild)

An instance of the Splash build server must be running on each build node. It must be able to reach the splashsched server, but does not need network access to any other part of the system.

During startup, the build server searches the local filesystem and identifies compilers and toolchains present on the system, then reports them to splashsched.

The build server accepts build commands from splashsched, executes them, then returns the command's result.

# Example dataflow

* Splashctl initializes
* Splashsched initializes
* Splashbuild instance starts up on build node
* Splashbuild enumerates compilers on local machine
* Splashbuild reports available compilers, number of CPU cores, amount of RAM, etc to splashsched
* Splashdev instance starts up on developer workstation
* Splashdev hashes all source files in working copy and sends list of hashes to splashctl
* Splashctl requests contents of any source files that it doesn't have in the cache
* Splashctl creates graph nodes for additional source files as needed, creating multiple nodes if a file is compiled by different compilers etc
* Splashctl creates a "dependency scan" job, requesting a specific compiler, for each source file and pushes it to splashsched for deployment
* Splashsched finds an available build server and pushes the dependency scan job to it
* Build server uses the requested compiler to find dependencies for that file