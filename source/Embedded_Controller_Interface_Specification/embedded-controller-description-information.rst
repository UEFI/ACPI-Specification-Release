.. _embedded-controller-description-information:

Embedded Controller Description Information
---------------------------------------------

Certain aspects of the embedded controller's operation have
OEM-definable values associated with them. The following is a list of
values that are defined in the software layers of the ACPI
specification:

-  Status flag indicating whether the interface requires the use of the Global Lock.
-  Bit position of embedded controller interrupt in general-purpose status register.
-  Decode address for command/status register.
-  Decode address for data register.
-  Base address and query value of any EC-SMBus controller.

For implementation details of the above information, see :ref:`defining-an-embedded-controller-device-in-acpi-namespace`
and :ref:`defining-an-ec-smbus-host-controller-in-acpi-namespace`.

An embedded controller will require the inclusion of the GLK method in
its ACPI namespace if potentially contentious accesses to device
resources are performed by non-OS code. See :ref:`glk-global-lock`
for details about the \_GLK method.


