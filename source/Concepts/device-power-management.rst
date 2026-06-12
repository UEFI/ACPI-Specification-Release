.. _device-power-management:

Device Power Management
------------------------

This section describes ACPI-compatible device power management. The ACPI
device power states are introduced, the controls and information an
ACPI-compatible OS needs to perform device power management are
discussed, the wake operation devices use to wake the computer from a
sleeping state is described, and an example of ACPI-compatible device
management using a modem is given

.. _device-power-management-model:

Device Power Management Model
##############################

ACPI Device Power Management is based on an integrated model consisting
of:

Distributed device power state policy
   For each hardware device on the system, there is a Power Policy Owner in
   the Operating System that is responsible for continuously determining
   the best power state for the device. The best device power state is the
   one that, at any point in time, minimizes the consumption of power by
   the device consistent with the usage requirements of the device by the
   system and its user. Policy is typically defined for a class of devices,
   and incorporates application activity, user scenarios and other
   operating state as necessary. It is applied to all devices of a given class.

Layered device power state control
   Once power state decisions are made for a device, they must be
   carried-out by device drivers. The model partitions the control
   functionality between the device, bus and platform layers. Device
   drivers at each layer perform control using mechanisms available at that
   level, coordinated by OSPM. In general, the ordering proceeds from
   Device/Class level, to Bus level, to Platform level when a device is
   powering down, and the inverse when powering-up.

   For instance, a device-level driver has access, via the device
   programming interface, to settings and control registers that invoke
   specific, sometimes proprietary, power control features in the device.
   The device driver uses these controls as appropriate for the target
   ACPI-defined power state determined by the policy owner. Similarly,
   classes of devices may have standardized power features, invoked in
   standardized ways that Class Drivers might use when entering a target
   power state.

   At the bus level, power management standards come into play to provide
   bus-specific controls that work for every device connected to the bus,
   regardless of device class. PCI, for instance, defines fields in the
   device Configuration Space for setting the device's power state (D0-D3).
   Bus-level drivers utilize these standards to perform control in addition
   to that applied by the device-specific or device class driver.
   Bus-specific mechanisms also enable additional power savings in the
   system by enabling the bus infrastructure hardware itself to enter lower
   power states, as defined in the bus standard.

   Finally, for platform-level power state control, ACPI defines mechanisms
   (\_PRx, \_PSx, \_ON, \_OFF) for putting a device into a given power
   state. The Operating System's Power Management software (OSPM) utilizes these
   mechanisms to execute the lowest-level, platform-specific control for a
   given device (such as turning power rails and clocks off and on,
   resetting hardware, etc.).

Operating System coordination
   Finally, ACPI defines information and behavior requirements that enable
   OSPM to inform the Power Policy Owner about supported state and wake-up
   capabilities, and to coordinate the actions of the various levels of
   device drivers in controlling power. OSPM, in this role, is responsible
   for ensuring that device power management is coordinated with System
   Power Management such as entering sleep states (S1-S4) or Low-power Idle
   states (LPI). Integrated with device power state policy and control,
   wake-up policy and control are also coordinated by OSPM. Power Policy
   Owners, which decide when the device might be needed to wake the system,
   ensure that only device power states that the device can wake from are
   selected when the platform enters a Sleep or LPI state. Enabling of
   wake-up hardware is also performed at the device, bus and platform
   levels and coordinated by OSPM. OSPM ensures further that the Sleep or
   LPI state selected for the system is compatible with the device state
   and wake-up capabilities of all the devices currently enabled for wake.

.. _power-management-standards:

Power Management Standards
###########################

To manage power of all the devices in the system, the OS needs standard
methods for sending commands to a device. These standards define the
operations used to manage power of devices on a particular I/O
interconnect and the power states that devices can be put into. Defining
these standards for each I/O interconnect creates a baseline level of
power management support the OS can utilize. Independent Hardware
Vendors (IHVs) do not have to spend extra time writing software to
manage power of their hardware, because simply adhering to the standard
gains them direct OS support. For OS vendors, the I/O interconnect
standards allow the power management code to be centralized in the
driver for each I/O interconnect. Finally, I/O interconnect-driven power
management allows the OS to track the states of all devices on a given
I/O interconnect. When all the devices are in a given state (or example,
D3 - off), the OS can put the entire I/O interconnect into the power
supply mode appropriate for that state (for example, D3 - off).

I/O interconnect-level power management specifications are written for a
number of buses including:

-  PCI
-  PCI Express
-  CardBus
-  USB
-  IEEE 1394

.. _device-power-states:

Device Power States
####################

To unify nomenclature and provide consistent behavior across devices,
standard definitions are used for the power states of devices.
Generally, these states are defined in terms of the following criteria:

-  Power consumption--How much power the device uses.
-  Device context--How much of the context of the device is retained by
   the hardware.
-  Device driver--What the device driver must do to restore the device
   to fully on.
-  Restore latency--How long it takes to restore the device to fully on.

More specifically, power management specifications for each class of
device (for example, modem, network adapter, hard disk, and so on) more
precisely define the power states and power policy for the class. See
:ref:`appendix-a-device-power-states` for a detailed description of the 
general device power states (D0-D3). 

 
.. _acpi-concepts-device-power-state-definitions:

Device Power State Definitions
###############################

The device power state definitions are device-independent, but classes
of devices on a bus must support some consistent set of power-related
characteristics. For example, when the bus-specific mechanism to set the
device power state to a given level is invoked, the actions a device
might take and the specific sorts of behaviors the OS can assume while
the device is in that state will vary from device type to device type.
For a fully integrated device power management system, these
class-specific power characteristics must also be standardized:

**Device Power State Characteristics**
  Each class of device has a standard definition of target power
  consumption levels, state-change latencies, and context loss.

**Minimum Device Power Capabilities**
  Each class of device has a minimum standard set of power capabilities.

**Device Functional Characteristics**
  Each class of device has a standard definition of what subset of device
  functionality or features is available in each power state (for example,
  the net card can receive, but cannot transmit; the sound card is fully
  functional except that the power amps are off, and so on).

**Device Wakeup Characteristics**
  Each class of device has a standard definition of its wake policy.

The Device Class power management specifications define these power
state characteristics for each class of device. See :ref:`device-class-specifications`.

