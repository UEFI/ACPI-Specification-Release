.. NOTE: This draft UEFI specification content and all related discussions are confidential, and any unauthorized use or disclosure of such information is strictly prohibited. For the current published UEFI specifications, see https://uefi.org/specifications. 

.. _controlling-device-power:

Controlling Device Power
-------------------------

ACPI interfaces provide the control methods and information needed to
manage device power. OSPM leverages these interfaces to perform tasks
like determining the capabilities of a device, executing methods to set
a device's power state or get its status, and enabling a device to wake
the machine.

-  Other buses enumerate some devices on the main board. For example,
   PCI devices are reported through the standard PCI enumeration
   mechanisms. Power management of these devices is handled through
   their own bus specification (in this case, PCI). All other devices on
   the main board are handled through ACPI. Specifically, the ACPI table
   lists legacy devices that cannot be reported through their own bus
   specification, the root of each bus in the system, and devices that
   have additional power management or configuration options not covered
   by their own bus specification.

For more detailed information see :ref:`power-and-performance-management`

.. _getting-device-power-capabilities:

Getting Device Power Capabilities
##################################

As the OS enumerates devices in the system, it gets information about
the power management features that the device supports. The
Differentiated Definition Block given to the OS by the platform boot
firmware describes every device handled by ACPI. This description
contains the following information:

-  A description of what power resources (power planes and clock
   sources) the device needs in each power state that the device
   supports. For example, a device might need a high power bus and a
   clock in the D0 state but only a low-power bus and no clock in the D2
   state.
-  A description of what power resources a device needs in order to wake
   the machine (or none to indicate that the device does not support
   wake). The OS can use this information to infer what device and
   system power states from which the device can support wake.
-  The optional control method the OS can use to set the power state of
   the device and to get and set resources.

In addition to describing the devices handled by ACPI, the table lists
the power planes and clock sources themselves and the control methods
for turning them on and off. For detailed information, see :ref:`power-and-performance-management`

.. _setting-device-power-states:

Setting Device Power States
##################################

OSPM uses the Set Power State operation to put a device into one of the
four power states.

When a device is put in a lower power state, it configures itself to
draw as little power from the bus as possible. The OS tracks the state
of all devices on the bus, and will put the bus in the best power state
based on the current device requirements on that bus. For example, if
all devices on a bus are in the D3 state, the OS will send a command to
the bus control chip set to remove power from the bus (thus putting the
bus in the D3 state). If a particular bus supports a low-power supply
state, the OS puts the bus in that state if all devices are in the D1 or
D2 state. Whatever power state a device is in, the OS must be able to
issue a Set Power State command to resume the device.

-  The device does not need to have power to do this. The OS must turn
   on power to the device before it can send commands to the device.

OSPM also uses the Set Power State operation to enable power management
features such as wake (described in :ref:`power-and-performance-management`).

For power-down operations (transitions from Dx to some deeper Dy), OSPM
first evaluates the appropriate control method for the target state
(\_PSx), then turns-off any unused power resources. Notice that this
might not mean that power is actually removed from the device. If other
active devices are sharing a power resource, the power resource will
remain on. In the power-up case (transitions from some Dx back to the
shallower D0), the power resources required for D0 are first turned on,
and then the control method (\_PS0) is evaluated.

.. _getting-device-power-status:

Getting Device Power Status
##################################

OSPM uses the Get Power Status operation to determine the current power
configuration (states and features), as well as the status of any
batteries supported by the device. The device can signal an SCI to
inform the OS of changes in power status. For example, a device can
trigger an interrupt to inform the OS that the battery has reached low
power level.

Devices use the ACPI event model to signal power status changes (for
example, battery status changes) to OSPM. The platform signals events to
the OS via an interrupt, either SCI, or GPIO. An interrupt status bit is
set to indicate the event to the OS. The OS runs the control method
associated with the event. This control method signals to the OS which
device has changed.

ACPI supports two types of batteries: batteries that report only basic
battery status information and batteries that support the Smart Battery
System Implementers Forum *Smart Battery Specification* . For batteries
that report only basic battery status information (such as total
capacity and remaining capacity), the OS uses control methods from the
battery's description table to read this information. To read status
information for Smart Batteries, the OS can use a standard Smart Battery
driver that directly interfaces to Smart Batteries through the
appropriate bus enumerator.

.. _waking-the-system:

Waking the System
##################################

The wake operation enables devices to wake the system from a sleeping or
low-power idle state. This operation must not depend on the CPU because
the CPU will not be executing instructions.

The OS ensures any bridges between the device and the core logic are in
the lowest power state in which they can still forward the wake signal.
When a device with wake enabled decides to wake the system, it sends the
defined signal on its bus. Bus bridges must forward this signal to
upstream bridges using the appropriate signal for that bus. Thus, the
signal eventually reaches the core chip set (for example, an ACPI chip
set), which in turn wakes the system.

Before putting the system in a sleeping power state, the OS determines
which devices are needed to wake the system based on application
requests, and then enables wake on those devices in a device and bus
specific manner.

The OS enables the wake feature on devices by setting that device's SCI
Enable bit or unmasking its wake interrupt. The location of this control
is listed in the device's entry in the description table. Only devices
that have their wake feature enabled can wake the system. The OS keeps
track of the power states that the wake devices support, and keeps the
system in a power state in which the wake can still wake the system
(based on capabilities reported in the description table).

When the system is in a Sleeping or low-power idle state and a wake
device decides to wake the system, it signals to the core logic. The
status bit corresponding to the device waking the system is set, and the
core logic resumes the system. After the OS is running again, it
determines the device responsible for the wake event by either running a
control method (for wake events) or processing the device's ISR (for
wake interrupts).

-  Besides using ACPI mechanism to enable a particular device to wake
   the system, an ACPI platform must also be able to record and report
   the wake source to OSPM. When a system is woken from certain states
   (such as the S4 state), it may start out in non-ACPI mode. In this
   case, the SCI status bit may be cleared when ACPI mode is re-entered.
   However the platform must still attempt to record the wake source for
   retrieval by OSPM at a later point.
-  Although the above description explains how a device can wake the
   system, note that a device can also be put into a low power state
   during the S0 system state, and that this device may generate a wake
   signal in the S0 state as the following example illustrates.

.. _example-modem-device-power-management:

Example: Modem Device Power Management
#######################################

To illustrate how these power management methods function in ACPI,
consider an integrated modem. (This example is greatly simplified for
the purposes of this discussion.) The power states of a modem are
defined as follows (from the Modem Device Class Power Management Specification):

D0
  Modem controller on
  Phone interface on
  Speaker on
  Can be on hook or off hook
  Can be waiting for answer

D1
  Modem controller in low-power mode (context retained by device)
  Phone interface powered by phone line or in low-power mode
  Speaker off
  Must be on hook

D2
  Same as D3

D3
  Modem controller off (context lost)
  Phone interface powered by phone line or off
  Speaker off
  On hook

The power policy for the modem is defined as follows:

D3 D0
  COM port opened

D0, D1 D3
  COM port closed

D0 D1
  Modem put in answer mode

D1 D0
  Application requests dial or the phone rings while the modem is in
  answer mode

The wake policy for the modem is very simple: When the phone rings and
wake is enabled, wake the system.

Based on that policy, the modem and the COM port to which it is attached
can be implemented in hardware as shown in Figure 3-2. This is just an
example for illustrating features of ACPI. This example is not intended
to describe how OEMs should build hardware.

.. figure:: Images/ACPI_Concepts-3.png
   :name: example-modem-and-com-port-hardware
   
   Example Modem and COM Port Hardware

.. NOTE::
   Although not shown above, each discrete part has some isolation logic
   so that the part is isolated when power is removed from it. Isolation
   logic controls are implemented as power resources in the ACPI
   Differentiated Description Block so that devices are isolated as
   power planes are sequenced off.

.. _obtaining-the-modem-capabilities:

Obtaining the Modem Capabilities
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

The OS determines the capabilities of this modem when it enumerates the
modem by reading the modem's entry in the Differentiated Definition
Block. In this case, the entry for the modem would report:

The device supports D0, D1, and D3:

-  D0 requires PWR1 and PWR2 as power resources
   D1 requires PWR1 as a power resource
   (D3 implicitly requires no power resources)
-  To wake the system, the modem needs no power resources (implying it
   can wake the system from D0, D1, and D3)

.. _control-methods-for-setting-power-state-and-resources:


**Control methods for setting power state and resources**

.. _setting-the-modem-power-state:

Setting the Modem Power State
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

While the OS is running (G0 state), it switches the modem to different
power states according to the power policy defined for modems.

When an application opens the COM port, the OS turns on the modem by
putting it in the D0 state. Then if the application puts the modem in
answer mode, the OS puts the modem in the D1 state to wait for the call.
To make this power-down transition, OSPM first runs a control method
(_PS1) provided in the modem's entry to put the device in the D1 state.
In this example, this control method asserts the MDM_D1 signal that
tells the modem controller to go into a low-power mode. OSPM then checks
to see what power resources are no longer needed by the modem device. In
this case, PWR2 is no longer needed. Then it checks to make sure no
other device in the system requires the use of the PWR2 power resource.
If the resource is no longer needed, the OSPM uses the \_OFF control
method associated with that power resource in the Differentiated
Definition Block to turn off the PWR2 power plane. This control method
sends the appropriate commands to the core chip set to stop asserting
the PWR2_EN line.

OSPM does not always turn off power resources when a given device is put
in a lower power state. For example, assume that the PWR1 power plane
also powers an active line printer (LPT) port. Suppose the user
terminates the modem application, causing the COM port to be closed, and
therefore causing the modem to be shut off (state D3). As always, OSPM
begins the state transition process by running the modem's control
method to switch the device to the D3 power state. The control method
causes the MDM_D3 line to be asserted. Notice that these registers might
not be in the device itself. For example, the control method could read
the register that controls MDM_D3.The modem controller now turns off all
its major functions so that it draws little power, if any, from the PWR1
line. OSPM continues by checking to see which power resources are no
longer needed. Because the LPT port is still active, PWR1 is in use.
OSPM does not turn off the PWR1 resource. Because the COM port is
closed, the same sequence of events take place to put it in the D3
state, but the power resource is not turned off due to the LPT
dependency.

.. _obtaining-the-modem-power-status:

Obtaining the Modem Power Status
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

Integrated modems have no batteries; the only power status information
for the device is the power state of the modem. To determine the modem's
current power state (D0-D3), OSPM runs a control method (_PSC) supplied
in the modem's entry in the Differentiated Definition Block. This
control method reads from the necessary registers to determine the
modem's power state.

.. _waking-the-system-1:

Waking the System
$$$$$$$$$$$$$$$$$$

As indicated in the modem capabilities, this modem can wake the machine
from any device power state. Before putting the system in a Sleep or LPI
state, the OS enables wake on any devices that applications have
requested to be able to wake the system. Then, it chooses the deepest
sleeping or LPI state that can still provide the power resources
necessary to allow all enabled wake devices to wake the system. Next,
the OS puts each of those devices in the appropriate power state. In
this case, the OS puts the modem in the D3 state because it supports
wake from that state. Finally, the OS puts the system into a sleep or
LPI state.

Waking the system via modem starts with the modem's phone interface
asserting its ring indicate (RI) line when it detects a ring on the
phone line. This line is routed to the core logic to generate a wake
event. The chipset then wakes the system and the hardware will
eventually pass control back to the OS (the wake mechanism differs
depending on the sleeping state, or LPI). After the OS is running, it
puts the device in the D0 state and begins handling interrupts from the
modem to process the event.
