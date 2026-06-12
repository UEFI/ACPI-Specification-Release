.. _embedded-controller-device:

Embedded Controller Device
---------------------------

Operation of the embedded controller host controller register interface
requires that the embedded controller driver has ACPI-specific
knowledge. Specifically, the driver needs to provide an "operational
region" of its embedded controller address space, and needs to use an
ACPI event to service the host controller interface. For more
information, see :numref:`acpi-embedded-controller-interface-specification`.

The embedded controller device object provides the \_HID of an
ACPI-integrated embedded controller device of PNP0C09 and the host
controller register locations using the device standard methods. In
addition, the embedded controller must be declared as a named device
object that includes a set of control methods. For more information, 
see :numref:`defining-an-embedded-controller-device-in-acpi-namespace`.
