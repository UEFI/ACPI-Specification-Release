.. _acpi-software-programming-model:

ACPI Software Programming Model
=================================

ACPI defines a hardware register interface that an ACPI-compatible OS
uses to control core power management features of a machine, as
described in :ref:`acpi-hardware-specification`  ACPI also provides an abstract interface for
controlling the power management and configuration of an ACPI system.
Finally, ACPI defines an interface between an ACPI-compatible OS and the
platform runtime firmware.

To give hardware vendors flexibility in choosing their implementation,
ACPI uses tables to describe system information, features, and methods
for controlling those features. These tables list devices on the system
board or devices that cannot be detected or power managed using some
other hardware standard, plus their capabilities as described in :ref:`acpi-concepts`  They also list
system capabilities such as the sleeping power states supported, a
description of the power planes and clock sources available in the
system, batteries, system indicator lights, and so on. This enables OSPM
to control system devices without needing to know how the system
controls are implemented.

Topics covered in this section are:

-  The ACPI system description table architecture is defined, and the
   role of OEM-provided definition blocks in that architecture is
   discussed.
-  The concept of the ACPI Namespace is discussed.

.. toctree::
   :titlesonly:

   overview-of-the-system-description-table-architecture
   acpi-system-description-tables
   acpi-namespace
   definition-block-encoding
   control-methods-and-the-acpi-source-language-asl
   acpi-event-programming-model
   predefined-objects
   system-configuration-objects
