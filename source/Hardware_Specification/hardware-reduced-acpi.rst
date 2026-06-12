.. highlight:: none

.. _hardware-reduced-acpi:

Hardware-Reduced ACPI
-------------------------------

For certain classes of systems the ACPI Hardware Specification may not
be adequate. Examples include legacy-free, UEFI-based platforms with
recent processors, and those implementing mobile platform architectures.
For such platforms, a Hardware-reduced ACPI mode is defined. Under this
definition, the ACPI Fixed Hardware interface is not implemented, and
software alternatives for many of the features it supports are used
instead. Note, though, that Hardware-reduced ACPI is not intended to
support every possible ACPI system that can be built today. Rather, it
is intended to introduce new systems that are designed to be HW-reduced
from the start. The ACPI HW Specification should be used if the platform
cannot be designed to work without it. Specifically, the following
features are not supported under the HW-reduced definition:

-  The Global Lock, SMI_CMD, ACPI Enable and ACPI Disable.
   Hardware-reduced ACPI systems always boot in ACPI mode, and do not
   support hardware resource sharing between OSPM and other asynchronous
   operating environments, such as UEFI Runtime Services or System
   Management Mode.
-  Bus Master Reload and Arbiter Disable. Systems that depend on OS use
   of these bits to maintain cache coherency across processor sleep
   states are not supported.
-  GPE block devices are not supported.

Platforms that require the above features must implement the ACPI
Hardware Specification.

Platforms that are designed for the Hardware-reduced ACPI definition
must implement Revision 5 or greater of the Fixed ACPI Descriptor Table,
and must set the HW_REDUCED_ACPI flag in the Flags field.

.. _ffh-is-permitted-and-applicable-to-both-full-and-hw-reduced-acpi-implementations.:

**Note:** FFH is permitted and applicable to both full and HW-reduced ACPI implementations.

.. _hardware-reduced-events:

Hardware-Reduced Events
#########################

HW-reduced ACPI platforms require alternatives to some of the features
supported in the ACPI HW Specification, where none already exists. There
are two areas that require such alternatives: The ACPI Platform Event
Model, and System and Device Wakeup.


.. _gpio-signaled-events-or-interrupt-signaled-events:

GPIO-Signaled Events or Interrupt Signaled Events
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

General Purpose Input/Output (GPIO) hardware can be used for signaling
platform events. GPIO HW is a generalization of the GPE model, and is a
shared hardware resource used for many applications. ACPI support for
GPIO is described in section :ref:`connection-resources`. ACPI 6.1
introduces the capability to signal events via interrupts. See
:ref:`interrupt-signaled-acpi-events` for further details.

GPIO based event signaling is provided through GPIO interrupt
connections, which describe the connection to a GPIO controller and pin,
and which are mapped to the ACPI Event Handling mechanism via the ACPI
Event Information namespace object (_AEI). OSPM treats GPIO Interrupt
Connections listed in \_AEI exactly as it does SCI interrupts: it
executes the Event Method associated with the specific event. The name
of the method to run is determined by the pin information contained in
the GPIO Interrupt Connection resource. See :ref:`gpio-signaled-acpi-events`
for further details.

GPIO-signaled events can also be wake events, just as GPE events can on
traditional ACPI platforms. Designating which events are wake events is
done through attributes of the GPIO Interrupt Connection resource
used.Devices may use \_PRW to manage wake events as described in
:ref:`prw-power-resources-for-wake`.

Interrupt based event signaling follows a similar methodology, a generic
event device (GED) is declared which in turn describes all interrupts
associated with event generation. The interrupts are listed in a \_CRS
object. When an interrupt is asserted the OSPM will execute the event
method (_EVT) declared in the GED object specifying the interrupt
identifier as a parameter. In this way the interrupt can be associated
with specific platform events.


.. _hardware-reduced-interrupt-based-wake-events:

Interrupt-based Wake Events
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

Wake events on HW-reduced ACPI platforms are always caused by an
interrupt reaching the processor. Therefore, there are two requirements
for waking the system from a sleep or low-power idle state, or a device
from a low-power state. First, the interrupt line must be Wake-Capable.
Wake-capable interrupts are designed to be able to be delivered to the
processor from low-power states. This implies that it must also cause
the processor and any required platform hardware to power-up so that an
Interrupt Service Routine can run. Secondly, an OS driver must enable
the interrupt before entering a low-power state, or before OSPM puts the
system into a sleep or low-power idle state.

Wake-capable interrupts are designated as such in their Extended
Interrupt or GPIO Interrupt Connection resource descriptor.

