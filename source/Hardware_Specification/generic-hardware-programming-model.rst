.. highlight:: none

.. _generic-hardware-programming-model:

Generic Hardware Programming Model
--------------------------------------------

Although the fixed hardware programming model requires hardware
registers to be defined at specific address locations, the generic
hardware programming model allows hardware registers to reside in most
address spaces and provides system OEMs with a wide degree of
flexibility in the implementation of specific functions in hardware.
OSPM directly accesses the fixed hardware registers, but relies on
OEM-provided ACPI Machine Language (AML) code to access generic hardware
registers.

AML code allows the OEM to provide the means for OSPM to control a
generic hardware feature's control and event logic.

The section entitled "ACPI Source Language Reference" describes the ACPI
Source Language (ASL)--a programming language that OEMs use to create
AML. The ASL language provides many of the operators found in common
object-oriented programming languages, but it has been optimized to
enable the description of platform power management and configuration
hardware. An ASL compiler converts ASL source code to AML, which is a
very compact machine language that the ACPI AML code interpreter
executes.

AML does two things:

-  Abstracts the hardware from OSPM
-  Buffers OEM code from the different OS implementations

One goal of ACPI is to allow the OEM "value added" hardware to remain
basically unchanged in an ACPI configuration. One attribute of
value-added hardware is that it is all implemented differently. To
enable OSPM to execute properly on different types of value added
hardware, ACPI defines higher level "control methods" that it calls to
perform an action. The OEM provides AML code, which is associated with
control methods, to be executed by OSPM. By providing AML code, generic
hardware can take on almost any form.

Another important goal of ACPI is to provide OS independence. To do
this, the OEM AML code has to execute the same under any ACPI-compatible
OS. ACPI allows for this by making the AML code interpreter part of
OSPM. This allows OSPM to take care of synchronizing and blocking issues
specific to each particular OS.

The generic feature model is represented in the following block diagram.
In this model the generic feature is described to OSPM through AML code.
This description takes the form of an object that sits in the ACPI
Namespace associated with the hardware to which it is adding value.

.. figure:: Images/Generic_hardware_feature_model.PNG
   :name: Generic-Hardware-Feature-Model

   Generic Hardware Feature Model

As an example of a generic hardware control feature, a platform might be
designed such that the IDE HDD's D3 state has value-added hardware to
remove power from the drive. The IDE drive would then have a reference
to the AML **PowerResource** object (which controls the value added power
plane) in its namespace, and associated with that object would be
control methods that OSPM invokes to control the D3 state of the drive:

-  \_PS0: A control method to sequence the IDE drive to the D0 state.
-  \_PS3: A control method to sequence the IDE drive to the D3 state.
-  \_PSC: A control method that returns the status of the IDE drive (on
   or off).

The control methods under this object provide an abstraction layer
between OSPM and the hardware. OSPM understands how to control power
planes (turn them on or off or to get their status) through its defined
**PowerResource** object, while the hardware has platform-specific AML code
(contained in the appropriate control methods) to perform the desired
function. In this example, the platform would describe its hardware to
the ACPI OS by writing and placing the AML code to turn the hardware off
within the \_PS3 control method. This enables the following sequence:

When OSPM decides to place the IDE drive in the D3 state, it calls the
IDE driver and tells it to place the drive into the D3 state (at which
point the driver saves the device's context).

When the IDE driver returns control, OSPM places the drive in the D3
state.

OSPM finds the object associated with the HDD and then finds within that
object any AML code associated with the D3 state.

OSPM executes the appropriate \_PS3 control method to control the
value-added "generic" hardware to place the HDD into an even lower power
state.

As an example of a generic event feature, a platform might have a
docking capability. In this case, it will want to generate an event.
Notice that all ACPI events generate an SCI, which can be mapped to any
shareable system interrupt. In the case of docking, the event is
generated when a docking has been detected or when the user requests to
undock the system. This enables the following sequence:

OSPM responds to the SCI and calls the AML code event handler associated
with that generic event. The ACPI table associates the hardware event
with the AML code event handler.

The AML-code event handler collects the appropriate information and then
executes an AML Notify command to indicate to OSPM that a particular bus
needs re-enumeration.

The following sections describe the fixed and generic hardware feature
set of ACPI. These sections enable a reader to understand the following:

-  Which hardware registers are required or optional when an ACPI
   feature, concept or interface is required by a design guide for a
   platform class
-  How to design fixed hardware features
-  How to design generic hardware features
-  The ACPI Event Model
