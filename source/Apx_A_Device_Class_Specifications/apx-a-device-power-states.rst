.. sectnum:: 
   :prefix: A-
   :start: 2

.. _apx-a-device-power-states:

Device Power States
------------------------

The following definitions apply to devices of all classes:

-  **D0**. State in which device is on and running. It is receiving full
   power from the system and is delivering full functionality to the
   user.
-  **D1**. Class-specific low-power state (defined in the following section)
   in which device context may or may not be lost. Buses in D1 cannot do
   anything to the bus that would force devices on that bus to lose
   context.
-  **D2**. Class-specific low-power state (defined in the following section)
   in which device context may or may not be lost. Attains greater power
   savings than D1. Buses in D2 can cause devices on that bus to lose
   some context (for example, the bus reduces power supplied to the
   bus). Devices in D2 must be prepared for the bus to be in D2 or
   higher.
-  **D3**. State in which device is off and not running. Device context is
   lost. Power can be removed from the device.

Device power-state transitions are typically invoked through
bus-specific mechanisms (for example, ATA Standby, USB Suspend, and so
on). In some cases, bus-specific mechanisms are not available and
device-specific mechanisms must be used. Notice that the explicit
command for entering the D3 state might be the removal of power.

It is the responsibility of the policy owner (or other software) to
restore any lost device context when returning to the D0 state.


.. _bus-power-management:

Bus Power Management
#####################

Policy owners for bus devices (for example, PCI, USB, Small Computer
System Interface [SCSI]) have the additional responsibility of tracking
the power states of all devices on the bus and for transitioning the bus
itself to only those power states that are consistent with those of its
devices. This means that the bus state can be no lower than the highest
state of one of its devices. However, enabled wake events can affect
this as well. For example, if a particular device is in the D2 state and
set to wake the system and the bus can only forward wake requests while
in the D1 state, then the bus must remain in the D1 state even if all
devices are in a lower state.

Below are summaries of relevant bus power management specifications with
references to the sources.


.. _display-power-management:

Display Power Management
#########################

Refer to the Display Power Management Signaling Specification (DPMS),
available from:

| Video Electronics Standards Association (VESA)
| 2150 North First Street
| Suite 440
| San Jose, CA 95131-2029

A DPMS-compliant video controller and DPMS-compliant monitor use the
horizontal and vertical sync signals to control the power mode of the
monitor. There are 4 modes of operation: normal, standby, suspend and
off. DPMS-compliant video controllers toggle the sync lines on or off to
select the power mode.


.. _pcmciapccardcardbus-power-management:

PCMCIA/PCCARD/CardBus Power Management
#######################################

PCMCIA and PCCARD devices do not have device power states defined. The
only power states available are on and off, controlled by the host bus
controller. The CardBus specification is a superset of the PCCARD
specification, incorporating the power management specification for PCI
bus. Power management capabilities query, state transition commands and
wake event reporting are identical.


.. _pci-power-management:

PCI Power Management
#####################

For information on PCI Power Management, see the PCI Special Interest Group (PCI-SIG) website. You can find a link to this site at http://uefi.org/acpi, under the heading "PCI Sig".

-  **PCI Bus Power Management Capabilities Query**. PCI Bus device
   capabilities are reported via the optional Capabilities List
   registers, which are accessed via the Cap_Ptr.
-  **PCI Bus Power Management State Transition Commands**. PCI Bus device
   power states are controlled and queried via the standard Power
   Management Status/Control Register (PMCSR).
-  **PCI Bus Wakeup Event Reporting**. PCI wake events are reported on the
   optional PME# signal, with setting of the Wake_Int bit in the PMCSR.
   Wake event reporting is controlled by the Wake_En bit in the PMCSR
   register.


.. _usb-power-management:

USB Power Management
#####################

See the Universal Serial Bus Implementers Forum (USB-IF ) Web site,
as listed at http://uefi.org/acpi under the heading "Universal Serial Bus Power Management".

-  **USB Power Management Capabilities Query**. USB device capabilities are
   reported to the USB Host via the standard Power Descriptors. These
   address power consumption, latency time, wake support, and battery
   support and status notification.
-  **USB Power Management State Transition Commands**. USB device power
   states are controlled by the USB Host via the standard SET_FEATURE
   command. USB device power states are queried via the standard USB
   GET_STATUS command.
-  **USB Wakeup Event Reporting**. USB wake event reporting is controlled
   using the SET_FEATURE command, with value DEVICE_REMOTE_WAKEUP. USB
   wake events are reported by sending remote wake resume signaling.


.. _device-classes:

Device Classes
###############

Below is a list of the class-specific device power management
definitions available in this specification. Notice that there exists a
default device class definition that applies to all devices, even if
there is a separate, class-specific section that adds additional
requirements.

-  **Audio Device Class**. Applies to audio devices.
-  **COM Port Device Class**. Applies to COM ports devices.
-  **Display Device Class**. Applies to CRT monitors, LCD panels, and video
   controllers for those devices.
-  **Input Device Class**. Applies to standard types of input devices such
   as keyboards, keypads, mice, pointing devices, joysticks, and game
   pads, plus new types of input devices such as virtual reality
   devices.
-  **Modem Device Class**. Applies to modem and modem-like (for example,
   ISDN terminal adapters) devices.
-  **Network Device Class**. Applies specifically to Ethernet and token ring
   adapters. ATM and ISDN adapters are not supported by this
   specification.
-  **PC Card Controller Device Class**. Applies to PC Card controllers and
   slots.
-  **Storage Device Class**. Applies specifically to ATA hard disks, floppy
   disks, ATAPI and SCSI CD-ROMs, and the IDE channel.
