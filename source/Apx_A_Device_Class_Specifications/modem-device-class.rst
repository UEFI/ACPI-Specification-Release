.. sectnum:: 
   :prefix: A-
   :start: 8
   
.. _modem-device-class:

Modem Device Class
------------------------

-  The requirements expressed in this section apply to modems and
   similar devices, such as USB controlled ISDN Terminal Adapters
   ("digital modems") and computer-connected telephone devices ("CT
   phones"). This specification will refer to these devices as "modems;
   the same considerations apply to digital modems and CT phones unless
   explicitly stated otherwise.
-  The scope of this section is further restricted to modems that
   support power management using methods defined by the relevant
   PC-modem connection bus. These include PCI, USB, PCCARD (PCMCIA),
   CardBus, and modems on the system motherboard described by ACPI
   system firmware control methods. The scope does not include
   bus-specific means for devices to alert the host PC (for example, how
   to deliver a "ringing"' message), nor does it address how those
   alerting operations are controlled.

.. _technology-overview:

Technology Overview
####################

Modems are traditionally serial devices, but today modems may be
attached to a PC by many different means. Further, many new modems
expose a software serial interface, where the modem controller function
is implemented in software. This specification addresses three different
connection types:

-  Traditional connections without power-managed connections (for
   example, COM, LPT, ISA)
-  Power managed connections (for example, PCCARD, CardBus, PCI, USB)
-  Motherboard modems

For some of the above modem connection types mentioned, there are three
different modem architectures possible:

-  Traditional modem (DAA, DSP, and controller in hardware)
-  Controller-less design (DAA and DSP in hardware)
-  "Soft modem" design (DAA and CODEC only in hardware)

The hardware components of the modem shall be controlled by the relevant
bus commands, where applicable (USB, PCI, CardBus). The software
components are dependent on the power state of the CPU.

.. _traditional-connections:

Traditional Connections
$$$$$$$$$$$$$$$$$$$$$$$$

In older methods (COM, LPT, ISA) the modem is controlled primarily by
serialized ASCII command strings (for example, V.25ter) and traditional
V.24 (RS-232) out-of-band leads. In these legacy devices, there are no
common means for power management other than the power switch for the
device, or the entire system unit.

An external modem connected to a COM port or LPT port typically has its
own power supply. An LPT port modem might run from the current on the
LPT port +5V supply. For COM or LPT port modems, power is typically
controlled by a user switch.

The most common modem type is an ISA card with an embedded COM port.
From a software standpoint, they are logically identical to external
modems, but the modems are powered by the PC system unit. Power is drawn
from the ISA bus without independent power switching.

Power-Managed Connections
$$$$$$$$$$$$$$$$$$$$$$$$$$$

PCMCIA, PCCARD and CardBus slots are powered and power-managed by the
system, using means defined in the relevant bus specifications. For
PCMCIA and PCCARD devices, only D0 and D3 states are available, via
Socket Services in the OS and/or ACPI system firmware. CardBus adds
intermediate states, using the same mechanisms defined for PCI Bus.

PCI bus slots are powered and power-managed by the system, using means
defined in the PCI specification.

USB devices may be powered by the USB itself (100mA or 500mA), or have
their own external power supply. All USB devices are power-managed by
the USB bus master, using means defined in the USB specification.

Motherboard Modems
$$$$$$$$$$$$$$$$$$$

A modem embedded in the motherboard is powered by controls on the
motherboard. It should be power-managed by using control methods exposed
via ACPI system firmware tables.

.. _modem-device-power-state-definitions:

Modem Device Power State Definitions
#######################################

**Table A-16: Modem Device Power State Definitions**

.. list-table::
   :widths: 15 15 70

   *
     - **State**
     - **Status**
     - **Definition**
   *
     - D0
     - Required
     - Phone interface is on (may be on or off hook)  Speaker is on  Controller Context is preserved
   *
     - D1
     - N/A
     - Not defined (do not use)
   *
     - D2
     - Optional
     - Phone interface is not powered by the host (on hook)  Speaker is off  Controller context is preserved  2 seconds maximum restore time
   *
     - D3
     - Required
     - Phone interface is not powered by host (on hook)  Speaker is off  Controller context may be lost  5 seconds maximum restore time

.. _modem-device-power-management-policy:

Modem Device Power Management Policy
######################################

**Table A-17: Modem Device Power Management Policy**

.. list-table:: 
   :widths: 15 15 70

   *
     - **Present State**
     - **Next State**
     - **Cause**
   *
     - D2/D3
     - D0
     - System issues a bus command to enter the D0 state (for example, an application is answering or originating a call).
   *
     - D0
     - D2
     - System issues a bus command to enter the D2 state. (for example, an application is listening for an incoming call).
   *
     - D0
     - D3
     - System issues a bus command to enter the D3 state (for example, all applications have closed the Modem device).


Modem Device Wake Events
#########################

For any type of modem device, wake events (if supported and enabled) are
only generated in response to detected "ringing" from an incoming call.
All other events associated with modems (V.8bis messages, and so on)
require that the PC be in the "working" state to capture them. The
methods and signals used to generate the wake may vary as a function of
the modem connection (bus) type and modem architecture.

Machine wake is allowed from any modem power state (D0, D2, and D3), and
is accomplished by methods described in the appropriate bus power
management specification (PCI, USB, PCCARD), or by ACPI system board
control methods (for Modem on Motherboard implementations).

If the specific modem implementation or connection type does not enable
it to assert system wake signaling, these modems will not be able to
wake the machine. The OS modem policy owner will have to retain the PC
in the "working" state to perform all types of event detection
(including ringing).


Modem Device Minimum Power Capabilities
#########################################

A modem or similar device conforming to this specification must support
the D0 and D3 states. Support of the D2 state is optional.
