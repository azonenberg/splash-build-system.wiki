# Architecture Triplets

All binaries or object files in Splash are associated with an architecture triplet. Each target must specify one or more triplets to compile for.

TODO: How do we handle nocgen BSP files et al?

The Splash architecture triplets for conventional CPU targets are the same as used by GCC. Several additional architecture triplets were defined for platforms not supported by GCC:

* _generic_: architecture-independent targets (generated documentation, etc)
* _family-device-speedgrade_: FPGA/CPLD targets. Example: spartan6-xc6slx25-2. The package or temperature range suffix are not included in the triplet.