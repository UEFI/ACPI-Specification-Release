.. _configuration-and-plug-and-play:

Configuration and "Plug and Play"
----------------------------------

In addition to power management, ACPI interfaces provide controls and
information that enable OSPM to configure the required resources of
motherboard devices along with their dynamic insertion and removal. ACPI
Definition Blocks, including the Differentiated System Description Table
(DSDT) and Secondary System Description Tables (SSDTs), describe
motherboard devices in a hierarchical format called the ACPI namespace.
The OS enumerates motherboard devices simply by reading through the ACPI
Namespace looking for devices with hardware IDs.

Each device enumerated by ACPI includes ACPI-defined objects in the ACPI
Namespace that report the hardware resources that the device could
occupy, an object that reports the resources that are currently used by
the device, and objects for configuring those resources. The information
is used by the Plug and Play OS (OSPM) to configure the devices.

.. NOTE::
   When preparing to boot a system, the platform boot firmware only
   needs to configure boot devices. This includes boot devices described
   in the ACPI system description tables as well as devices that are
   controlled through other standards.

.. _device-configuration-example-configuring-the-modem:

Device Configuration Example: Configuring the Modem
####################################################

Returning to the modem device example above, the OS will find the modem
and load a driver for it when the OS finds it in the DSDT. This table
will have control methods that give the OS the following information:

-  The device can use IRQ 3, I/O 3F8-3FF or IRQ 4, I/O 2E8-2EF
-  The device is currently using IRQ 3, I/O 3F8-3FF

The OS configures the modem's hardware resources using Plug and Play
algorithms. It chooses one of the supported configurations that does not
conflict with any other devices. Then, OSPM configures the device for
those resources by running a control method supplied in the modem's
section of the Differentiated Definition Block. This control method will
write to any I/O ports or memory addresses necessary to configure the
device to the given resources.

.. _numa-nodes:

NUMA Nodes
###########

Systems employing a Non Uniform Memory Access (NUMA) architecture
contain collections of hardware resources including processors, memory,
and I/O buses, that comprise what is commonly known as a "NUMA node".
Processor accesses to memory or I/O resources within the local NUMA node
is generally faster than processor accesses to memory or I/O resources
outside of the local NUMA node. ACPI defines interfaces that allow the
platform to convey NUMA node topology information to OSPM both
statically at boot time and dynamically at run time as resources are
added or removed from the system.

