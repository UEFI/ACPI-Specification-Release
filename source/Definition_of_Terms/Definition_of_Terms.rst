.. _definition-of-terms:

Definition of Terms
===================

This specification uses a particular set of terminology, defined in this
section. This section has three parts:

General ACPI terms are defined and presented alphabetically.

The ACPI global system states (working, sleeping, soft off, and
mechanical off) are defined. Global system states apply to the entire
system, and are visible to the user.

The ACPI device power states are defined. Device power states are states
of particular devices; as such, they are generally not visible to the
user. For example, some devices may be in the off state even though the
system as a whole is in the working state. Device states apply to any
device on any bus.

.. toctree::
   :includehidden:

   general-acpi-terminology
   global-system-state-definitions
   device-power-state-definitions
   sleeping-and-soft-off-state-definitions
   processor-power-state-definitions
   device-and-processor-performance-state-definitions
