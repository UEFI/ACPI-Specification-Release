.. _acpi-system-management-bus-interface-specification:

ACPI System Management Bus Interface Specification
===================================================

This section describes the System Management Bus (SMBus) generic address
space and the use of this address space to access SMBus devices from
AML.

Unlike other address spaces, SMBus operation regions are inherently
non-linear, where each offset within an SMBus address space represents a
variable-sized (from 0 to 32 bytes) field. Given this uniqueness, SMBus
operation regions include restrictions on their field definitions and
require the use of an SMBus-specific data buffer for all transactions.

The SMBus interface presented in this section is intended for use with
any hardware implementation compatible with the SMBus specification.
SMBus hardware is broadly classified as either non-EC-based or EC-based.
EC-based SMBus implementations comply with the standard register set
defined in :ref:`acpi-embedded-controller-interface-specification`. 

Non-EC SMBus implementations can employ any hardware interface and are
typically used for their cost savings when SMBus security is not
required. Non-EC-based SMBus implementations require the development of
hardware specific drivers for each OS implementation. 
See :ref:`declaring-smbus-host-controller-objects` for more information.

Support of the SMBus generic address space by ACPI-compatible operating
systems is optional. As such, the Smart Battery System Implementer's
Forum (SBS-IF) has defined an SMBus interface based on a standard set of
control methods. This interface is documented in the SMBus Control
Method Interface Specification at http://smbus.org/specs/ (or see http://uefi.org/acpi 
under the heading "Smart Battery System Components and SMBus Specification"). 


.. toctree::
   :titlesonly:

   smbus-overview
   accessing-the-smbus-from-asl-code
   using-the-smbus-protocols
