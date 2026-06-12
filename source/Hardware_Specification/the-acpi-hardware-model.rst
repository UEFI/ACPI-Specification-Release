.. highlight:: none

.. _the-acpi-hardware-model:

The ACPI Hardware Model
---------------------------------

The ACPI hardware model is defined to allow OSPM to sequence the
platform between the various global system states (G0-G3) as illustrated
in the following figure by manipulating the defined interfaces. When
first powered on, the platform finds itself in the global system state
G3 or "Mechanical Off." This state is defined as one where power
consumption is very close to zero--the power plug has been removed;
however, the real-time clock device still runs off a battery. The G3
state is entered by any power failure, defined as accidental or
user-initiated power loss.

The G3 state transitions into either the G0 working state or the Legacy
state depending on what the platform supports. If the platform is an
ACPI-only platform, then it allows a direct boot into the G0 working
state by always returning the status bit SCI_EN set (1) (for more
information, see :ref:`legacyacpi-select-and-the-sci-interrupt`). If the platform supports both legacy and
ACPI operations (which is necessary for supporting a non-ACPI OS), then
it would always boot into the Legacy state (illustrated by returning the
SCI_EN clear (0)). In either case, a transition out of the G3 state
requires a total boot of OSPM.

The Legacy system state is the global state where a non-ACPI OS
executes. This state can be entered from either the G3 "Mechanical Off,"
the G2 "Soft Off," or the G0 "Working" states only if the hardware
supports both Legacy and ACPI modes. In the Legacy state, the ACPI event
model is disabled (no SCIs are generated) and the hardware uses legacy
power management and configuration mechanisms. While in the Legacy
state, an ACPI-compliant OS can request a transition into the G0 working
state by performing an ACPI mode request. OSPM performs this transition
by writing the ACPI_ENABLE value to the SMI_CMD, which generates an
event to the hardware to transition the platform into ACPI mode. When
hardware has finished the transition, it sets the SCI_EN bit and returns
control back to OSPM. While in the G0 "working state," OSPM can request
a transition to Legacy mode by writing the ACPI_DISABLE value to the
SMI_CMD register, which results in the hardware going into legacy mode
and resetting the SCI_EN bit LOW (for more information, see :ref:`legacyacpi-select-and-the-sci-interrupt`).

The G0 "Working" state is the normal operating environment of an ACPI
system. In this state different devices are dynamically transitioning
between their respective power states (D0, D1, D2, D3hot, or D3) and
processors are dynamically transitioning between their respective power
states (C0, C1, C2 or C3). In this state, OSPM can make a policy
decision to place the platform into the system G1 "sleeping" state. The
platform can only enter a single sleeping state at a time (referred to
as the global G1 state); however, the hardware can provide up to four
system sleeping states that have different power and exit latencies
represented by the S1, S2, S3, or S4 states. When OSPM decides to enter
a sleeping state it picks the most appropriate sleeping state supported
by the hardware (OS policy examines what devices have enabled wake
events and what sleeping states these support). OSPM initiates the
sleeping transition by enabling the appropriate wake events and then
programming the SLP_TYPx field with the desired sleeping state and then
setting the SLP_ENx bit. The system will then enter a sleeping state;
when one of the enabled wake events occurs, it will transition the
system back to the working state (for more information, see :ref:`waking-and-sleeping`).

Another global state transition option while in the G0 "working" state
is to enter the G2 "soft off" or the G3 "mechanical off" state. These
transitions represent a controlled transition that allows OSPM to bring
the system down in an orderly fashion (unloading applications, closing
files, and so on). The policy for these types of transitions can be
associated with the ACPI power button, which when pressed generates an
event to the power button driver. When OSPM is finished preparing the
operating environment for a power loss, it will either generate a pop-up
message to indicate to the user to remove power, in order to enter the
G3 "Mechanical Off" state, or it will initiate a G2 "soft-off"
transition by writing the value of the S5 "soft off" system state to the
SLP_TYPx register and setting the SLP_EN bit.

The G1 sleeping state is represented by four possible sleeping states
that the hardware can support. Each sleeping state has different power
and wake latency characteristics. The sleeping state differs from the
working state in that the user's operating environment is frozen in a
low-power state until awakened by an enabled wake event. No work is
performed in this state, that is, the processors are not executing
instructions. Each system sleeping state has requirements about who is
responsible for system context and wake sequences (for more information,
see :ref:`waking-and-sleeping`).

The G2 "soft off" state is an OS initiated system shutdown. This state
is initiated similar to the sleeping state transition (SLP_TYPx is set
to the S5 value and setting the SLP_EN bit initiates the sequence).
Exiting the G2 soft-off state requires rebooting the system. In this
case, an ACPI-only system will re-enter the G0 state directly (hardware
returns the SCI_EN bit set), while an ACPI/Legacy system transitions to
the Legacy state (SCI_EN bit is clear).

.. figure:: Images/Global_system_power_states.png
   :name: global-states-and-their-transitions
   :scale: 75 %

   **Global States and Their Transitions**

The ACPI architecture defines mechanisms for hardware to generate events
and control logic to implement this behavior model. Events are used to
notify OSPM that some action is needed, and control logic is used by
OSPM to cause some state transition. ACPI-defined events are "hardware"
or "interrupt" events. A hardware event is one that causes the hardware
to unconditionally perform some operation. For example, any wake event
will sequence the system from a sleeping state (S1, S2, S3, and S4 in
the global G1 state) to the G0 working state (see :ref:`example-sleeping-states`).

An interrupt event causes the execution of an event handler (AML code or
an ACPI-aware driver), which allows the software to make a policy
decision based on the event. For ACPI fixed-feature events, OSPM or an
ACPI-aware driver acts as the event handler. For generic logic events
OSPM will schedule the execution of an OEM-supplied AML control method
associated with the event.

For legacy systems, an event normally generates an OS-transparent
interrupt, such as a System Management Interrupt, or SMI. For ACPI
systems the interrupt events need to generate an OS-visible interrupt
that is shareable; edge-style interrupts will not work. Hardware
platforms that want to support both legacy operating systems and ACPI
systems support a way of re-mapping the interrupt events between SMIs
and SCIs when switching between ACPI and legacy models. This is
illustrated in the following block diagram.

.. figure:: Images/Example_event_structure.PNG
   :name: example-event-structure-for-a-legacyacpi-compatible-event-model
   :scale: 80 %

   Example Event Structure for a Legacy/ACPI Compatible Event Model

This example logic illustrates the event model for a sample platform
that supports both legacy and ACPI event models. This example platform
supports a number of external events that are power-related (power
button, LID open/close, thermal, ring indicate) or Plug and Play-related
(dock, status change). The logic represents the three different types of
events:

**OS Transparent Events**

        These events represent OEM-specific functions that have no OS support
        and use software that can be operated in an OS-transparent fashion (that
        is, SMIs).

**Interrupt Events**

        These events represent features supported by ACPI-compatible operating
        systems, but are not supported by legacy operating systems. When a
        legacy OS is loaded, these events are mapped to the transparent
        interrupt (SMI# in this example), and when in ACPI mode they are mapped
        to an OS-visible shareable interrupt (SCI#). This logic is represented
        by routing the event logic through the decoder that routes the events to
        the SMI# arbiter when the SCI_EN bit is cleared, or to the SCI# arbiter
        when the SCI_EN bit is set.

**Hardware events**

        These events are used to trigger the hardware to initiate some hardware
        sequence such as waking, resetting, or putting the system to sleep
        unconditionally.

In this example, the legacy power management event logic is used to
determine device/system activity or idleness based on device idle
timers, device traps, and the global standby timer. Legacy power
management models use the idle timers to determine when a device should
be placed in a low-power state because it is idle--that is, the device
has not been accessed for the programmed amount of time. The device
traps are used to indicate when a device in a low-power state is being
accessed by OSPM. The global standby timer is used to determine when the
system should be allowed to go into a sleeping state because it is
idle--that is, the user interface has not been used for the programmed
amount of time.

These legacy idle timers, trap monitors, and global standby timer are
not used by OSPM in the ACPI mode. This work is handled by different
software structures in an ACPI-compatible OS. For example, the driver
model of an ACPI-compatible OS is responsible for placing its device
into a low-power state (D1, D2, D3hot, or D3) and transitioning it back
to the On state (D0) when needed. And OSPM is responsible for
determining when the system is idle by profiling the system (using the
PM Timer) and other knowledge it gains through its operating structure
environment (which will vary from OS to OS). When the system is placed
into the ACPI mode, these events no longer generate SMIs, as OSPM
handles this function. These events are disabled through some
OEM-proprietary method.

On the other hand, many of the hardware events are shared between the
ACPI and legacy models (docking, the power button, and so on) and this
type of interrupt event changes to an SCI event when enabled for ACPI.
The ACPI OS will generate a request to the platform runtime firmware to
enter into the ACPI mode. The firmware sets the SCI_EN bit to indicate
that the system has successfully entered into the ACPI mode, so this is
a convenient mechanism to map the desired interrupt (SMI or SCI) for
these events (as shown in Figure 4-3).

The ACPI architecture specifies some dedicated hardware not found in the
legacy hardware model: the power management timer (PM Timer). This is a
free running timer that the ACPI OS uses to profile system activity. The
frequency of this timer is explicitly defined in this specification and
must be implemented as described.

Although the ACPI architecture reuses most legacy hardware as is, it
does place restrictions on where and how the programming model is
generated. If used, all fixed hardware features are implemented as
described in this specification so that OSPM can directly access the
fixed hardware feature registers.

Generic hardware features are manipulated by ACPI control methods
residing in the ACPI Namespace. These interfaces can be very flexible;
however, their use is limited by the defined ACPI control methods (for
more information, see :ref:`acpi-defined-devices-and-device-specific-objects`).
Generic hardware usually controls power planes, buffer isolation, and device
reset resources.  Additionally, "child" interrupt status bits can be accessed
via generic hardware interfaces; however, they have a "parent" interrupt status bit in the GP_STS register. ACPI defines eight address spaces that may be
accessed by generic hardware implementations. These include:

-  System I/O space
-  System memory space
-  PCI configuration space
-  Embedded controller space
-  System Management Bus (SMBus) space
-  CMOS
-  PCI BAR Target
-  IPMI space
-  Platform Communication Channel

Generic hardware power management features can be implemented accessing
spare I/O ports residing in any of these address spaces. The ACPI
specification defines an optional embedded controller and SMBus
interfaces needed to communicate with these associated address spaces.

.. _hardware-reserved-bits:

Hardware Reserved Bits
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

ACPI hardware registers are designed such that reserved bits always
return zero, and data writes to them have no side affects. OSPM
implementations must write zeros to reserved bits in enable and status
registers and preserve bits in control registers, and they will treat
these bits as ignored.

.. _hardware-ignored-bits:

Hardware Ignored Bits
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

ACPI hardware registers are designed such that ignored bits are
undefined and are ignored by software. Hardware-ignored bits can return
zero or one. When software reads a register with ignored bits, it masks
off ignored bits prior to operating on the result. When software writes
to a register with ignored bit fields, it preserves the ignored bit
fields.

.. _hardware-write-only-bits:

Hardware Write-Only Bits
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

ACPI hardware defines a number of write-only control bits. These bits
are activated by software writing a 1 to their bit position. Reads to
write-only bit positions generate undefined results. Upon reads to
registers with write-only bits, software masks out all write-only bits.

.. _cross-device-dependencies:

Cross Device Dependencies
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Cross Device Dependency is a condition in which an operation to a device
interferes with the operation of other unrelated devices, or allows
other unrelated devices to interfere with its behavior. This condition
is not supportable and can cause platform failures. ACPI provides no
support for cross device dependencies and suggests that devices be
designed to not exhibit this behavior. The following two examples
describe cross device dependencies:

.. _example-1-related-device-interference:

Example 1: Related Device Interference
################################################

This example illustrates a cross device dependency where a device
interferes with the proper operation of other unrelated devices. Device
A has a dependency that when it is being configured it blocks all
accesses that would normally be targeted for Device B. Thus, the device
driver for Device B cannot access Device B while Device A is being
configured; therefore, it would need to synchronize access with the
driver for Device A. High performance, multithreaded operating systems
cannot perform this kind of synchronization without seriously impacting
performance.

To further illustrate the point, assume that Device A is a serial port
and Device B is a hard drive controller. If these devices demonstrate
this behavior, then when a software driver configures the serial port,
accesses to the hard drive need to block. This can only be done if the
hard disk driver synchronizes access to the disk controller with the
serial driver. Without this synchronization, hard drive data will be
lost when the serial port is being configured.

.. _example-2-unrelated-device-interference:

Example 2: Unrelated Device Interference
##################################################

This example illustrates a cross-device dependency where a device
demonstrates a behavior that allows other unrelated devices to interfere
with its proper operation. Device A exhibits a programming behavior that
requires atomic back-to-back write accesses to successfully write to its
registers; if any other platform access is able to break between the
back-to-back accesses, then the write to Device A is unsuccessful. If
the Device A driver is unable to generate atomic back-to-back accesses
to its device, then it relies on software to synchronize accesses to its
device with every other driver in the system; then a device cross
dependency is created and the platform is prone to Device A failure.
