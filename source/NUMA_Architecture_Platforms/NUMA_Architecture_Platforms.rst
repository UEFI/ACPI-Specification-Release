.. _non-uniform-memory-access-numa-architecture-platforms:

Non-Uniform Memory Access (NUMA) Architecture Platforms
========================================================

Systems employing a Non Uniform Memory Access (NUMA) architecture
contain collections of hardware resources including processors, memory,
and I/O buses, that comprise what is commonly known as a "NUMA node".
Two or more NUMA nodes are linked to each other via a high-speed
interconnect. Processor accesses to memory or I/O resources within the
local NUMA node are generally faster than processor accesses to memory
or I/O resources outside of the local NUMA node, accessed via the node
interconnect. ACPI defines interfaces that allow the platform to convey
NUMA node topology information to OSPM both statically at boot time and
dynamically at run time as resources are added or removed from the
system.

.. toctree::
   :titlesonly:

   numa-node
   system-locality
   system-locality-distance-information
   heterogeneous-memory-attributes-information
