.. _deprecated-content-1:

Deprecated Content
--------------------------------------

Device Identification Objects (:ref:`device-identification-objects` ):

+-----------------------------------+-----------------------------------+
| Object                            | Description                       |
+===================================+===================================+
| \_PRD                             | Object that evaluates to a        |
|                                   | package of device property        |
|                                   | subpackages.                      |
+-----------------------------------+-----------------------------------+

| 
| ==============================================================================

.. _unload-unload-definition-block:

19.6.146 Unload (Unload Definition Block)
))))))))))))))))))))))))))))))))))))))))))))))))))))
.. TODO: this is a SubHeading. Replace this with the appropriate directive

Syntax

Unload (Handle)

Arguments

Handle is evaluated as a DDBHandle data type.

Description

Performs a run-time unload of a Definition Block that was loaded using a
Load term or LoadTable term. Loading or unloading a Definition Block is
a synchronous operation, and no control method execution occurs during
the function. On completion of the Unload operation, the Definition
Block has been unloaded (all the namespace objects created as a result
of the corresponding Load operation will be removed from the namespace).

==============================================================================

.. _osc-implementation-example-for-pci-host-bridge-devices:

6.2.11.3 OSC Implementation Example for PCI Host Bridge Devices
))))))))))))))))))))))))))))))))))))))))))))))))))))))))))))))))))))))))))
.. TODO: this is a SubHeading. Replace this with the appropriate directive

The following section is an excerpt from the PCI Firmware Specification
Revision 3.0 and is reproduced with the permission of the PCI SIG.

-  The PCI SIG owns the definition of \_OSC behavior and parameter bit
   definitions for PCI devices. In the event of a discrepancy between
   the following example and the PCI Firmware Specification, the latter
   has precedence.

The \_OSC interface defined in this section applies only to "Host
Bridge" ACPI devices that originate PCI, PCI-X or PCI Express
hierarchies. These ACPI devices must have a \_HID of (or \_CID
including) either EISAID("PNP0A03") or EISAID("PNP0A08"). For a host
bridge device that originates a PCI Express hierarchy, the \_OSC
interface defined in this section is required. For a host bridge device
that originates a PCI/PCI-X bus hierarchy, inclusion of an \_OSC object
is optional.

.. _the-_osc-interface-for-a-pcipci-xpci-express-hierarchy-is-identified-by-the-following-uuid:

The \_OSC interface for a PCI/PCI-X/PCI Express hierarchy is identified by the following UUID:
Bullet The \_OSC interface for a PCI/PCI-X/PCI Express hierarchy is identified by the following UUID:

.. _db4d5b-1ff7-401c-9657-7441c03dd766:

33DB4D5B-1FF7-401C-9657-7441C03DD766
BulletPara 33DB4D5B-1FF7-401C-9657-7441C03DD766

A revision ID of 1 encompasses fields defined in this section of this
revision of this specification, comprised of 3 DWORDs, including the
first DWORD described by the generic ACPI definition of \_OSC.

The first DWORD in the \_OSC Capabilities Buffer contain bits are
generic to \_OSC and include status and error information.

The second DWORD in the \_OSC capabilities buffer is the Support Field.
Bits defined in the Support Field provide information regarding OS
supported features. Contents in the Support Field are passed one-way;
the OS will disregard any changes to this field when returned. See :ref:`pci-x-setting-record-content`  for
descriptions of capabilities bits in this field passed as a parameter
into the \_OSC control method.

The third DWORD in the \_OSC Capabilities Buffer is the Control Field.
Bits defined in the Control Field are used to submit request by the OS
for control/handling of the associated feature, typically (but not
excluded to) those features that utilize native interrupts or events
handled by an OS-level driver. See :ref:`platform-wide-osc-capabilities-dword-2`  for descriptions of
capabilities bits in this field passed as a parameter into the \_OSC
control method. If any bits in the Control Field are returned cleared
(masked to zero) by the \_OSC control method, the respective feature is
designated unsupported by the platform and must not be enabled by the
OS. Some of these features may be controlled by platform firmware prior
to OS boot or during runtime for a legacy OS, while others may be
disabled/inoperative until native OS support is available. See the
following table for descriptions of capabilities bits in this returned
field.

If the \_OSC control method is absent from the scope of a host bridge
device, then the OS must not enable or attempt to use any features
defined in this section for the hierarchy originated by the host bridge.
Doing so could contend with platform firmware operations, or produce
undesired results. It is recommended that a machine with multiple host
bridge devices should report the same capabilities for all host bridges,
and also negotiate control of the features described in the Control
Field in the same way for all host bridges.

Table: Interpretation of \_OSC Support Field

+-----------------------------------+-----------------------------------+
| Support Field bit offset          | Interpretation                    |
+===================================+===================================+
| 0                                 | Extended PCI Config operation     |
|                                   | regions supported                 |
|                                   |                                   |
|                                   | The OS sets this bit to 1 if it   |
|                                   | supports ASL accesses through PCI |
|                                   | Config operation regions to       |
|                                   | extended configuration space      |
|                                   | (offsets greater than 0xFF).      |
|                                   | Otherwise, the OS sets this bit   |
|                                   | to 0.                             |
+-----------------------------------+-----------------------------------+
| 1                                 | Active State Power Management     |
|                                   | supported                         |
|                                   |                                   |
|                                   | The OS sets this bit to 1 if it   |
|                                   | natively supports configuration   |
|                                   | of Active State Power Management  |
|                                   | registers in PCI Express devices. |
|                                   | Otherwise, the OS sets this bit   |
|                                   | to 0.                             |
+-----------------------------------+-----------------------------------+
| 2                                 | Clock Power Management Capability |
|                                   | supported                         |
|                                   |                                   |
|                                   | The OS sets this bit to 1 if it   |
|                                   | supports the Clock Power          |
|                                   | Management Capability, and will   |
|                                   | enable this feature during a      |
|                                   | native hot plug insertion event   |
|                                   | if supported by the newly added   |
|                                   | device. Otherwise, the OS sets    |
|                                   | this bit to 0.                    |
|                                   |                                   |
|                                   | Note: The Clock Power Management  |
|                                   | Capability is defined in an       |
|                                   | errata to the PCI Express Base    |
|                                   | Specification, 1.0.               |
+-----------------------------------+-----------------------------------+
| 3                                 | PCI Segment Groups supported      |
|                                   |                                   |
|                                   | The OS sets this bit to 1 if it   |
|                                   | supports PCI Segment Groups as    |
|                                   | defined by the \_SEG object, and  |
|                                   | access to the configuration space |
|                                   | of devices in PCI Segment Groups  |
|                                   | as described by this              |
|                                   | specification. Otherwise, the OS  |
|                                   | sets this bit to 0.               |
+-----------------------------------+-----------------------------------+
| 4                                 | MSI supported                     |
|                                   |                                   |
|                                   | The OS sets this bit to 1 if it   |
|                                   | supports configuration of devices |
|                                   | to generate message-signaled      |
|                                   | interrupts, either through the    |
|                                   | MSI Capability or the MSI-X       |
|                                   | Capability. Otherwise, the OS     |
|                                   | sets this bit to 0.               |
+-----------------------------------+-----------------------------------+
| 5-31                              |  *Reserved*                       |
+-----------------------------------+-----------------------------------+

Table: Interpretation of \_OSC Control Field, Passed in via Arg3

+-----------------------------------+-----------------------------------+
| Control Field bit offset          | Interpretation                    |
+===================================+===================================+
| 0                                 | PCI Express Native Hot Plug       |
|                                   | control                           |
|                                   |                                   |
|                                   | The OS sets this bit to 1 to      |
|                                   | request control over PCI Express  |
|                                   | native hot plug. If the OS        |
|                                   | successfully receives control of  |
|                                   | this feature, it must track and   |
|                                   | update the status of hot plug     |
|                                   | slots and handle hot plug events  |
|                                   | as described in the PCI Express   |
|                                   | Base Specification.               |
+-----------------------------------+-----------------------------------+
| 1                                 | SHPC Native Hot Plug control      |
|                                   |                                   |
|                                   | The OS sets this bit to 1 to      |
|                                   | request control over PCI/PCI-X    |
|                                   | Standard Hot-Plug Controller      |
|                                   | (SHPC) hot plug. If the OS        |
|                                   | successfully receives control of  |
|                                   | this feature, it must track and   |
|                                   | update the status of hot plug     |
|                                   | slots and handle hot plug events  |
|                                   | as described in the SHPC          |
|                                   | Specification.                    |
+-----------------------------------+-----------------------------------+
| 2                                 | PCI Express Native Power          |
|                                   | Management Events control         |
|                                   |                                   |
|                                   | The OS sets this bit to 1 to      |
|                                   | request control over PCI Express  |
|                                   | native power management event     |
|                                   | interrupts (PMEs). If the OS      |
|                                   | successfully receives control of  |
|                                   | this feature, it must handle      |
|                                   | power management events as        |
|                                   | described in the PCI Express Base |
|                                   | Specification.                    |
+-----------------------------------+-----------------------------------+
| 3                                 | PCI Express Advanced Error        |
|                                   | Reporting (AER) control           |
|                                   |                                   |
|                                   | The OS sets this bit to 1 to      |
|                                   | request control over PCI Express  |
|                                   | AER. If the OS successfully       |
|                                   | receives control of this feature, |
|                                   | it must handle error reporting    |
|                                   | through the AER Capability as     |
|                                   | described in the PCI Express Base |
|                                   | Specification.                    |
+-----------------------------------+-----------------------------------+
| 4                                 | PCI Express Capability Structure  |
|                                   | control                           |
|                                   |                                   |
|                                   | The OS sets this bit to 1 to      |
|                                   | request control over the PCI      |
|                                   | Express Capability Structures     |
|                                   | (standard and extended) defined   |
|                                   | in the PCI Express Base           |
|                                   | Specification version 1.1. These  |
|                                   | capability structures are the PCI |
|                                   | Express Capability, the virtual   |
|                                   | channel extended capability, the  |
|                                   | power budgeting extended          |
|                                   | capability, the advanced error    |
|                                   | reporting extended capability,    |
|                                   | and the serial number extended    |
|                                   | capability. If the OS             |
|                                   | successfully receives control of  |
|                                   | this feature, it is responsible   |
|                                   | for configuring the registers in  |
|                                   | all PCI Express Capabilities in a |
|                                   | manner that complies with the PCI |
|                                   | Express Base Specification.       |
|                                   | Additionally, the OS is           |
|                                   | responsible for saving and        |
|                                   | restoring all PCI Express         |
|                                   | Capability register settings      |
|                                   | across power transitions when     |
|                                   | register context may have been    |
|                                   | lost.                             |
+-----------------------------------+-----------------------------------+
| 5-31                              |  *Reserved*                       |
+-----------------------------------+-----------------------------------+

Table: Interpretation of \_OSC Control Field, Returned Value

+-----------------------------------+-----------------------------------+
| Control Field bit offset          | Interpretation                    |
+===================================+===================================+
| 0                                 | PCI Express Native Hot Plug       |
|                                   | control                           |
|                                   |                                   |
|                                   | The firmware sets this bit to 1   |
|                                   | to grant control over PCI Express |
|                                   | native hot plug interrupts. If    |
|                                   | firmware allows the OS control of |
|                                   | this feature, then in the context |
|                                   | of the \_OSC method it must       |
|                                   | ensure that all hot plug events   |
|                                   | are routed to device interrupts   |
|                                   | as described in the PCI Express   |
|                                   | Base Specification. Additionally, |
|                                   | after control is transferred to   |
|                                   | the OS, firmware must not update  |
|                                   | the state of hot plug slots,      |
|                                   | including the state of the        |
|                                   | indicators and power controller.  |
|                                   | If control of this feature was    |
|                                   | requested and denied or was not   |
|                                   | requested, firmware returns this  |
|                                   | bit set to 0.                     |
+-----------------------------------+-----------------------------------+
| 1                                 | SHPC Native Hot Plug control      |
|                                   |                                   |
|                                   | The firmware sets this bit to 1   |
|                                   | to grant control over control     |
|                                   | over PCI/PCI-X Standard Hot-Plug  |
|                                   | Controller (SHPC)hot plug. If     |
|                                   | firmware allows the OS control of |
|                                   | this feature, then in the context |
|                                   | of the \_OSC method it must       |
|                                   | ensure that all hot plug events   |
|                                   | are routed to device interrupts   |
|                                   | as described in the SHPC          |
|                                   | Specification. Additionally,      |
|                                   | after control is transferred to   |
|                                   | the OS, firmware must not update  |
|                                   | the state of hot plug slots,      |
|                                   | including the state of the        |
|                                   | indicators and power controller.  |
|                                   | If control of this feature was    |
|                                   | requested and denied or was not   |
|                                   | requested, firmware returns this  |
|                                   | bit set to 0.                     |
+-----------------------------------+-----------------------------------+
| 2                                 | PCI Express Native Power          |
|                                   | Management Events control         |
|                                   |                                   |
|                                   | The firmware sets this bit to 1   |
|                                   | to grant control over control     |
|                                   | over PCI Express native power     |
|                                   | management event interrupts       |
|                                   | (PMEs). If firmware allows the OS |
|                                   | control of this feature, then in  |
|                                   | the context of the \_OSC method   |
|                                   | it must ensure that all PMEs are  |
|                                   | routed to root port interrupts as |
|                                   | described in the PCI Express Base |
|                                   | Specification. Additionally,      |
|                                   | after control is transferred to   |
|                                   | the OS, firmware must not update  |
|                                   | the PME Status field in the Root  |
|                                   | Status register or the PME        |
|                                   | Interrupt Enable field in the     |
|                                   | Root Control register. If control |
|                                   | of this feature was requested and |
|                                   | denied or was not requested,      |
|                                   | firmware returns this bit set to  |
|                                   | 0.                                |
+-----------------------------------+-----------------------------------+
| 3                                 | PCI Express Advanced Error        |
|                                   | Reporting control                 |
|                                   |                                   |
|                                   | The firmware sets this bit to 1   |
|                                   | to grant control over PCI Express |
|                                   | Advanced Error Reporting. If      |
|                                   | firmware allows the OS control of |
|                                   | this feature, then in the context |
|                                   | of the \_OSC method it must       |
|                                   | ensure that error messages are    |
|                                   | routed to device interrupts as    |
|                                   | described in the PCI Express Base |
|                                   | Specification. Additionally,      |
|                                   | after control is transferred to   |
|                                   | the OS, firmware must not modify  |
|                                   | the Advanced Error Reporting      |
|                                   | Capability. If control of this    |
|                                   | feature was requested and denied  |
|                                   | or was not requested, firmware    |
|                                   | returns this bit set to 0.        |
+-----------------------------------+-----------------------------------+
| 4                                 | PCI Express Capability Structure  |
|                                   | control                           |
|                                   |                                   |
|                                   | The firmware sets this bit to 1   |
|                                   | to grant control over the PCI     |
|                                   | Express Capability. If the        |
|                                   | firmware does not grant control   |
|                                   | of this feature, firmware must    |
|                                   | handle configuration of the PCI   |
|                                   | Express Capability Structure.     |
|                                   |                                   |
|                                   | If firmware grants the OS control |
|                                   | of this feature, any firmware     |
|                                   | configuration of the PCI Express  |
|                                   | Capability may be overwritten by  |
|                                   | an OS configuration, depending on |
|                                   | OS policy.                        |
+-----------------------------------+-----------------------------------+
| 5-31                              |  *Reserved*                       |
+-----------------------------------+-----------------------------------+

.. _asl-example:

6.2.11.4 ASL Example
)))))))))))))))))))))))))))))))
.. TODO: this is a SubHeading. Replace this with the appropriate directive

A sample \_OSC implementation for a mobile system incorporating a PCI
Express hierarchy is shown below:

Device(PCI0) // Root PCI bus

{

 Name(_HID,EISAID("PNP0A08")) // PCI Express Root Bridge

 Name(_CID,EISAID("PNP0A03")) // Compatible PCI Root Bridge

 Name(SUPP,0) // PCI \_OSC Support Field value

 Name(CTRL,0) // PCI \_OSC Control Field value

 

 Method(_OSC,4)

 { // Check for proper UUID

 If(LEqual(Arg0,ToUUID("33DB4D5B-1FF7-401C-9657-7441C03DD766")))

 {

 // Create DWord-adressable fields from the Capabilities Buffer

 CreateDWordField(Arg3,0,CDW1)

 CreateDWordField(Arg3,4,CDW2)

 CreateDWordField(Arg3,8,CDW3)

 

 // Save Capabilities DWord2 & 3

 Store(CDW2,SUPP)

 Store(CDW3,CTRL)

 // Only allow native hot plug control if OS supports:

 // \* ASPM

 // \* Clock PM

 // \* MSI/MSI-X

 If(LNotEqual(And(SUPP, 0x16), 0x16))

 {

 And(CTRL,0x1E,CTRL) // Mask bit 0 (and undefined bits)

 }

 // Always allow native PME, AER (no dependencies)

 

 // Never allow SHPC (no SHPC controller in this system)

 And(CTRL,0x1D,CTRL)

 

 If(LNot(And(CDW1,1))) // Query flag clear?

 { // Disable GPEs for features granted native control.

 If(And(CTRL,0x01)) // Hot plug control granted?

 {

 Store(0,HPCE) // clear the hot plug SCI enable bit

 Store(1,HPCS) // clear the hot plug SCI status bit

 }

 If(And(CTRL,0x04)) // PME control granted?

 {

 Store(0,PMCE) // clear the PME SCI enable bit

 Store(1,PMCS) // clear the PME SCI status bit

 }

 If(And(CTRL,0x10)) // OS restoring PCIe cap structure?

 { // Set status to not restore PCIe cap structure

 // upon resume from S3

 Store(1,S3CR)

 }

 }

 

 If(LNotEqual(Arg1,One))

 { // Unknown revision

 Or(CDW1,0x08,CDW1)

 }

 

 If(LNotEqual(CDW3,CTRL))

 { // Capabilities bits were masked

 Or(CDW1,0x10,CDW1)

 }

 // Update DWORD3 in the buffer

 Store(CTRL,CDW3)

 Return(Arg3)

 } Else {

 Or(CDW1,4,CDW1) // Unrecognized UUID

 Return(Arg3)

 }

 } // End \_OSC

} // End PCI0

 

| 
|  
