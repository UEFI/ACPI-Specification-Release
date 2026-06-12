.. _numa-node:

NUMA Node
----------

A conceptual model for a node in a NUMA configuration may contain one or
more of the following components:

-  Processor
-  Memory
-  I/O Resources
-  Networking, Storage
-  Chipset

The components defined as part of the model are intended to represent
all possible components of a NUMA node. A specific node in an
implementation of a NUMA platform may not provide all of these
components. At a minimum, each node must have a chipset with an
interface to the interconnect between nodes.

The defining characteristic of a NUMA system is a coherent global memory
and/or I/O address space that can be accessed by all of the
processors. Hence, at least one node must have memory, at least one node
must have I/O resources, and at least one node must have processors.
Other than the chipset, which must have components present on every
node, each is implementation dependent. In the ACPI namespace, NUMA
nodes are described as module devices. See the :ref:`module-device` section.
