.. highlight:: none

.. _acpi-event-programming-model:

ACPI Event Programming Model
--------------------------------------

The ACPI event programming model is based on the SCI interrupt and
General-Purpose Event (GPE) register. ACPI provides an extensible method
to raise and handle the SCI interrupt, as described in this section.

:ref:`Hardware-Reduced-ACPI` platforms use :ref:`gpio-signaled-acpi-events`, or :ref:`Interrupt-signaled-ACPI-events`. Note that any ACPI platform may utilize GPIO-signaled and/or Interrupts-signaled
ACPI events (in other words, these events are not limited to Hardware-reduced ACPI
platforms).

.. _acpi-event-programming-model-components:

ACPI Event Programming Model Components
###########################################

The components of the ACPI event programming model are the following:

-  OSPM
-  FADT
-  PM1a_STS, PM1b_STS and PM1a_EN, PM1b_EN fixed register blocks
-  GPE0_BLK and GPE1_BLK register blocks
-  GPE register blocks defined in GPE block devices
-  SCI interrupt
-  ACPI AML code general-purpose event model
-  ACPI device-specific model events
-  ACPI Embedded Controller event model

The role of each component in the ACPI event programming model is
described in the following table.

.. list-table:: **ACPI Event Programming Model Components**
   :name: acpi-event-programming-model-components-table
   :widths: 40 60
   
   - 
      - Component
      - Description
   - 
      - OSPM
      - Receives all SCI interrupts raised (receives all SCI
        events). Either handles the event or masks the event off
        and later invokes an OEM-provided control method to
        handle the event. Events handled directly by OSPM are
        fixed ACPI events; interrupts handled by control methods
        are general-purpose events.
   - 
      - FADT
      - Specifies the base address for the following fixed
        register blocks on an ACPI-compatible platform: PM1x_STS
        and PM1x_EN fixed registers and the GPEx_STS and GPEx_EN
        fixed registers.
   - 
      - PM1x_STS and PM1x_EN fixed registers
      - PM1x_STS bits raise fixed ACPI events. While a PM1x_STS
        bit is set, if the matching PM1x_EN bit is set, the ACPI
        SCI event is raised.
   - 
      - GPEx_STS and GPEx_EN fixed registers
      - GPEx_STS bits that raise general-purpose events. For every
        event bit implemented in GPEx_STS, there must be a
        comparable bit in GPEx_EN. Up to 256 GPEx_STS bits and
        matching GPEx_EN bits can be implemented. While a
        GPEx_STS bit is set, if the matching GPEx_EN bit is set,
        then the general-purpose SCI event is raised.
   - 
      - SCI interrupt
      - A level-sensitive, shareable interrupt mapped to a
        declared interrupt vector. The SCI interrupt vector can
        be shared with other low-priority interrupts that have a
        low frequency of occurrence.
   - 
      - ACPI AML code general-purpose event model
      - A model that allows OEM AML code to use GPEx_STS events.
        This includes using GPEx_STS events as "wake" sources as
        well as other general service events defined by the OEM
        ("button pressed," "thermal event," "device present/not
        present changed," and so on).
   - 
      - ACPI device-specific model events
      - Devices in the ACPI namespace that have ACPI-specific
        device IDs can provide additional event model
        functionality. In particular, the ACPI embedded
        controller device provides a generic event model.
   - 
      - ACPI Embedded Controller event model
      - A model that allows OEM AML code to use the response from
        the Embedded Controller Query command to provide
        general-service event defined by the OEM.


.. _types-of-acpi-events:

Types of ACPI Events
#####################

At the ACPI hardware level, two types of events can be signaled by an SCI interrupt:

-  Fixed ACPI events
-  General-purpose events

In turn, the general-purpose events can be used to provide further
levels of events to the system. And, as in the case of the embedded
controller, a well-defined second-level event dispatching is defined to
make a third type of typical ACPI event. For the flexibility common in
today's designs, two first-level general-purpose event blocks are
defined, and the embedded controller construct allows a large number of
embedded controller second-level event-dispatching tables to be
supported. Then if needed, the OEM can also build additional levels of
event dispatching by using AML code on a general-purpose event to
sub-dispatch in an OEM defined manner.


.. _fixed-event-handling:

Fixed Event Handling
######################

When OSPM receives a fixed ACPI event, it directly reads and handles the
event registers itself. The following table lists the fixed ACPI events.
For a detailed specification of each event, see the :ref:`acpi-hardware-specification` 

.. list-table:: **Fixed ACPI Events**
   :name: fixed-acpi-events
   :widths: 35 65

   - 
     - **Event**
     - **Comment**
   - 
     - Power management timer carry bit set.
     - For more information, see the description of the TMR_STS and TMR_EN bits of the PM1x fixed register block in :ref:`pm1-event-grouping` 
   - 
     - Power button signal
     - A power button can be supplied in two ways. One way is to simply use the fixed status bit, and the other uses the declaration of an ACPI power device and AML code to determine the event. For more information about the alternate-device based power button, see :ref:`control-method-power-button`. Notice that during the S0 state, both the power and sleep buttons merely notify OSPM that they were pressed. If the system does not have a sleep button, it is recommended that OSPM use the power button to initiate sleep operations as requested by the user.
   - 
     - Sleep button signal
     - A sleep button can be supplied in one of two ways. One way is to simply use the fixed status button. The other way requires the declaration of an ACPI sleep button device and AML code to determine the event.
   - 
     - RTC alarm
     - ACPI-defines an RTC wake alarm function with a minimum of one-month granularity. The ACPI status bit for the device is optional. If the ACPI status bit is not present, the RTC status can be used to determine when an alarm has occurred. For more information, see the description of the RTC_STS and RTC_EN bits of the PM1x fixed register block in :ref:`pm1-event-grouping` 
   - 
     - Wake status
     - The wake status bit is used to determine when the sleeping state has been completed. For more information, see the description of the WAK_STS and WAK_EN bits of the PM1x fixed register block in :ref:`pm1-event-grouping` 
   - 
     - System bus master request
     - The bus-master status bit provides feedback from the hardware as to when a bus master cycle has occurred. This is necessary for supporting the processor C3 power savings state. For more information, see the description of the BM_STS bit of the PM1x fixed register block in :ref:`pm1-event-grouping` 
   - 
     - Global Release Status
     - This status is raised as a result of the Global Lock protocol, and is handled by OSPM as part of Global Lock synchronization. For more information, see the description of the GBL_STS bit of the PM1x fixed register block in :ref:`pm1-event-grouping`.


.. _general-purpose-event-handling:

General-Purpose Event Handling
###############################

When OSPM receives a general-purpose event, it either passes control to
an ACPI-aware driver, or uses an OEM-supplied control method to handle
the event. An OEM can implement up to 128 general-purpose event inputs
in hardware per GPE block, each as either a level or edge event. It is
also possible to implement a single 256-pin block as long as it's the
only block defined in the system.

An example of a general-purpose event is specified in :ref:`acpi-hardware-specification`  
where EC_STS and EC_EN bits are defined to
enable OSPM to communicate with an ACPI-aware embedded controller device
driver. The EC_STS bit is set when either an interface in the embedded
controller space has generated an interrupt or the embedded controller
interface needs servicing. Notice that if a platform uses an embedded
controller in the ACPI environment, then the embedded controller's SCI
output must be directly and exclusively tied to a single GPE input bit.

Hardware can cascade other general-purpose events from a bit in the
GPEx_BLK through status and enable bits in Operational Regions (I/O
space, memory space, PCI configuration space, or embedded controller
space). For more information, see the specification of the
General-Purpose Event Blocks (GPEx_BLK) in :ref:`general-purpose-event-register-blocks` 

OSPM manages the bits in the GPEx blocks directly, although the source
to those events is not directly known and is connected into the system
by control methods. When OSPM receives a general-purpose event (the
event is from either a GPEx_BLK STS bit, a GPIO pin, or an Interrupt),
OSPM does the following:

#.  Disables the interrupt source
#.  (GPEx_BLK EN bit): GPIO interrupt for GPIO-signaled events. | Interrupt for Interrupt-signaled events. | If an edge event, clears the status bit.
#.  Performs one of the following: Dispatches to an ACPI-aware device driver. | Queues the matching control method for execution. | Manages a wake event using device \_PRW objects. 
#.  If a level event, waits for the control method handler to complete and clears the status bit.
#.  Enables the interrupt source.

For OSPM to manage the bits in the GPEx_BLK blocks directly:

-  Enable bits must be read/write.
-  Status bits must be latching.
-  Status bits must be read/clear, and cleared by writing a "1" to the status bit.


.. _exx-_lxx-and-_qxx-methods-for-gpe-processing:

\_Exx, \_Lxx, and \_Qxx Methods for GPE Processing
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

The OEM AML code can perform OEM-specific functions custom to each event
the particular platform might generate by executing a control method
that matches the event. For GPE events, OSPM will execute the control
method of the name \\_GPE._TXX where XX is the hex value format of the
event that needs to be handled and T indicates the event handling type
(T must be either 'E' for an edge event or 'L' for a level event). The
event values for status bits in GPE0_BLK start at zero (_T00) and end at
the (GPE0_BLK_LEN / 2) - 1. The event values for status bits in GPE1_BLK
start at GPE1_BASE and end at GPE1_BASE + (GPE1_BLK_LEN / 2) - 1.
GPE0_BLK_LEN, GPE1_BASE, and GPE1_BLK_LEN are all defined in the FADT.

The \_Qxx methods are used for the Embedded Controller and SMBus (see below).


.. _queuing-the-matching-control-method-for-execution:

Queuing the Matching Control Method for Execution
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%

When a general-purpose event is raised, OSPM uses a naming convention to
determine which control method to queue for execution and how the GPE
EOI is to be handled. The GPEx_STS bits in the GPEx_BLK are indexed with
a number from 0 through FF. The name of the control method to queue for
an event raised from an enable status bit is always of the form
\\_GPE._Txx where xx is the event value and T indicates the event EOI
protocol to use (either 'E' for edge triggered, or 'L' for level
triggered). The event values for status bits in GPE0_BLK start at zero
(_T00), end at the (GPE0_BLK_LEN / 2) - 1, and correspond to each status
bit index within GPE0_BLK. The event values for status bits in GPE1_BLK
are offset by GPE_BASE and therefore start at GPE1_BASE and end at
GPE1_BASE + (GPE1_BLK_LEN / 2) - 1.

For example, suppose an OEM supplies a wake event for a communications
port and uses bit 4 of the GPE0_STS bits to raise the wake event status.
In an OEM-provided Definition Block, there must be a Method declaration
that uses the name \\_GPE._L04 or \\GPE._E04 to handle the event. An
example of a control method declaration using such a name is the
following::

  Method (\_GPE._L04) { // GPE 4 level wake handler
    Notify (\_SB.PCIO.COM0, 2)
  }

The control method performs whatever action is appropriate for the event
it handles. For example, if the event means that a device has appeared
in a slot, the control method might acknowledge the event to some other
hardware register and signal a change notify request of the appropriate
device object. Or, the cause of the general-purpose event can result
from more then one source, in which case the control method for that
event determines the source and takes the appropriate action.

When a general-purpose event is raised from the GPE bit tied to an
embedded controller, the embedded controller driver uses another naming
convention defined by ACPI for the embedded controller driver to
determine which control method to queue for execution. The queries that
the embedded controller driver exchanges with the embedded controller
are numbered from 0 through FF, yielding event codes 01 through FF. (A
query response of 0 from the embedded controller is reserved for "no
outstanding events.") The name of the control method to queue is always
of the form \_Qxx where xx is the number of the query acknowledged by
the embedded controller. An example declaration for a control method
that handles an embedded controller query is the following::

  Method(_Q34) { // embedded controller event for thermal
    Notify (\_SB.TZ0.THM1, 0x80)
  }

When an SMBus alarm is handled by the SMBus driver, the SMBus driver
uses a similar naming convention defined by ACPI for the driver to
determine the control method to queue for execution. When an alarm is
received by the SMBus host controller, it generally receives the SMBus
address of the device issuing the alarm and one word of data. On
implementations that use SMBALERT# for notifications, only the device
address will be received. The name of the control method to queue is
always of the form \_Qxx where xx is the SMBus address of the device
that issued the alarm. The SMBus address is 7 bits long corresponding to
hex values 0 through 7F, although some addresses are reserved and will
not be used. The control method will always be queued with one argument
that contains the word of data received with the alarm. An exception is
the case of an SMBus using SMBALERT# for notifications, in this case the
argument will be 0. An example declaration for a control method that
handles a SMBus alarm follows::

  Method(_Q18, 1) { // Thermal sensor device at address 001 1000
                    // Arg0 contains notification value (if any)
                    // Arg0 = 0 if device supports only SMBALERT#
    Notify (\_SB.TZ0.THM1, 0x80)
  }


.. _dispatching-to-an-acpi-aware-device-driver:

Dispatching to an ACPI-Aware Device Driver
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%

Certain device support, such as an embedded controller, requires a
dedicated GPE to service the device. Such GPEs are dispatched to native
OS code to be handled and not to the corresponding GPE-specific control
method.

In the case of the embedded controller, an OS-native, ACPI-aware driver
is given the GPE event for its device. This driver services the embedded
controller device and determines when events are to be reported by the
embedded controller by using the Query command. When an embedded
controller event occurs, the ACPI-aware driver dispatches the requests
to other ACPI-aware drivers that have registered to handle the embedded
controller queries or queues control methods to handle each event. If
there is no device driver to handle specific queries, OEM AML code can
perform OEM-specific functions that are customized to each event on the
particular platform by including specific control methods in the
namespace to handle these events. For an embedded controller event, OSPM
will queue the control method of the name \_QXX, where XX is the hex
format of the query code. Notice that each embedded controller device
can have query event control methods.

Similarly, for an SMBus driver, if no driver registers for SMBus alarms,
the SMBus driver will queue control methods to handle these. Methods
must be placed under the SMBus device with the name \_QXX where XX is
the hex format of the SMBus address of the device sending the alarm.


.. _gpe-wake-events:

GPE Wake Events
$$$$$$$$$$$$$$$$

An important use of the general-purpose events is to implement device
wake events. The components of the ACPI event programming model interact
in the following way:

-  When a device asserts its wake signal, the general-purpose status event bit used to track that device is set.
-  While the corresponding general-purpose enable bit is enabled, the SCI interrupt is asserted.
-  If the system is sleeping, this will cause the hardware, if possible, to transition the system into the S0 state.
-  Once the system is running, OSPM will dispatch the corresponding GPE handler.
-  The handler needs to determine which device object has signaled wake and performs a wake Notify command on the corresponding device object(s) that have asserted wake.
-  In turn OSPM will notify OSPM native driver(s) for each device that will wake its device to service it.

Events that wake may not be intermixed with non-wake (runtime) events on
the same GPE input. The only exception to this rule is made for the
special devices below. Only the following devices are allowed to utilize
a single GPE for both wake and runtime events:

#. Button Devices: PNP0C0C - Power Button Device | PNP0C0D - Lid Device | PNP0C0E - Sleep Button Device
#. PCI Bus Wakeup Event Reporting (PME): PNP0A03 - PCI Host Bridge

All wake events that are not exclusively tied to a GPE input (for
example, one input is shared for multiple wake events) must have
individual enable and status bits in order to properly handle the
semantics used by the system.


.. _managing-a-wake-event-using-device-_prw-objects:

Managing a Wake Event Using Device \_PRW Objects
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%

A device's \_PRW object provides the zero-based bit index into the
general-purpose status register block to indicate which general-purpose
status bit from either GPE0_BLK or GPE1_BLK is used as the specific
device's wake mask. Although the hardware must maintain individual
device wake enable bits, the system can have multiple devices using the
same general-purpose event bit by using OEM-specific hardware to provide
second-level status and enable bits. In this case, the OEM AML code is
responsible for the second-level enable and status bits.

OSPM enables or disables the device wake function by enabling or
disabling its corresponding GPE and by executing its \_PSW control
method (which is used to take care of the second-level enables). When
the GPE is asserted, OSPM still executes the corresponding GPE control
method that determines which device wakes are asserted and notifies the
corresponding device objects. The native OS driver is then notified that
its device has asserted wake, for which the driver powers on its device
to service it.

If the system is in a sleeping state when the enabled GPE bit is
asserted the hardware will transition the system into the S0 state, if
possible.


.. _determining-the-system-wake-source-using-wxx-control-methods:

Determining the System Wake Source Using \_Wxx Control Methods
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%

After a transition to the S0 state, OSPM may evaluate the \_SWS object
in the \\_GPE scope to determine the index of the GPE that was the
source of the transition event. When a single GPE is shared among
multiple devices, the platform provides a \_Wxx control method, where xx
is GPE index as described in :ref:`Determining the System Wake Source Using \_Wxx Control Methods 
<determining-the-system-wake-source-using-wxx-control-methods>` , that allows
the source device of the transition to be determined. If implemented,
the \_Wxx control method must exist in the \\_GPE scope or in the scope
of a GPE block device.

If *\_Wxx* is implemented, either hardware or firmware must detect and
save the source device as described in `sws-system-wake-source`. 
During invocation, the *\_Wxx* control method determines the
source device and issues a **Notify**\ (<device>,0x2) on the device that
caused the system to transition to the S0 state. If the device uses a
bus-specific method of arming for wakeup, then the **Notify** must be
issued on the parent of the device that has a \_PRW method. The *\_Wxx*
method must issue a Notify(<device>,0x2) only to devices that contain a
\_PRW method within their device scope. OSPM's evaluation of the \_SWS
and *\_Wxx* objects is indeterminate. As such, the platform must not
rely on \_SWS or *\_Wxx* evaluation to clear any hardware state,
including GPEx_STS bits, or to perform any wakeup-related actions.

If the GPE index returned by the \_SWS object is only referenced by a
single \_PRW object in the system, it is implied that the device
containing that \_PRW is the wake source. In this case, it is not
necessary for the platform to provide a *\_Wxx* method.


.. _gpio-signaled-acpi-events: 

GPIO-signaled ACPI Events
##########################

On Hardware-reduced ACPI platforms, ACPI events can be signaled when a
GPIO Interrupt is received by OSPM, and that GPIO Interrupt Connection
is listed in a GPIO controller device's \_AEI object. OSPM claims all
such GPIO interrupts, and maps them to the appropriate event method
required by the ACPI event model.


.. _declaring-gpio-controller-devices:

Declaring GPIO Controller Devices
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

A GPIO controller is modeled as a device in the namespace, with \_HID or
\_ADR and \_CRS objects, at a minimum. Optionally, the GPIO controller
device scope may include GeneralPurposeIO OpRegion declarations (
Section 5.5.2.4.5) and GPIO interrupt-to-ACPI Event mappings
(Section 5.6.5.2). Note that for :ref:`gpio-signaled-acpi-events`, the
corresponding event method (e.g. \_Exx, \_Lxx, or \_EVT) must also
appear in the target GPIO controller's scope. For GPIO event numbers
larger than 255 (0xFF), the \_EVT method is used.

Each pin on a GPIO Controller has a configuration (e.g. level-sensitive
interrupt, de-bounced input, high-drive output, etc.), which is
described to OSPM in the GPIO Interrupt or GPIO IO Connection resources
claimed by peripheral devices or used in operation region accesses.


.. _aei-object-for-gpio-signaled-events:

\_AEI Object for GPIO-signaled Events
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

The \_AEI object designates those GPIO interrupts that shall be handled by OSPM
as ACPI events (see :numref:`gpio-signaled-acpi-events`). This object appears within
the scope of the GPIO controller device whose pins are to be used as GPIO-signaled events.

**Arguments:**

  None

**Return Value:**

  A resource template Buffer containing only GPIO Interrupt Connection descriptors.

**Example**::

  Device (\_SB.GPI2)
  {
    Name(_HID, "XYZ0003")
    Name(_UID, 2)                     //Third instance of this controller on the platform
    Name(_CRS, ResourceTemplate ()
    {                                 //Register Interface
      MEMORY32FIXED(ReadWrite, 0x30000000, 0x200, )  //Interrupt line (GSIV 21)
      Interrupt(ResourceConsumer, Level, ActiveHigh, Exclusive) {21}
    })
    Name(_AEI, ResourceTemplate ()
    {                                 //Thermal Zone Event
      GpioInt(Edge, ActiveHigh, Exclusive, PullDown, , " \\\_SB.GPI2") {14}
                                      //Power Button
      GpioInt(Edge, ActiveLow, ExclusiveAndWake, PullUp, , " \\\_SB.GPI2") {36}
    })
  }


.. _the-event-method-for-handling-gpio-signaled-events:

The Event (_EVT) Method for Handling GPIO-signaled Events
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

GPIO Interrupt Connection Descriptors assign GPIO pins a
controller-relative, 0-based pin number. GPIO Pin numbers can be as
large as 65, 535. GPIO Interrupt Connections that are assigned by the
platform to signal ACPI events are listed in the \_AEI object under the
GPIO controller. Since the GPIO interrupt connection descriptor also
provides the mode of the interrupt associated with an event, it gives
OSPM all the information it needs to invoke a handler method for the
event. No naming convention is required to encode the mode and pin
number of the event. Instead, a handler for a GPIO-signaled event simply
needs to have a well-known name and take the pin number of the event as
a parameter. A single instance of the method handles all ACPI events for
a given GPIO controller device.

For GPIO-signaled events, the Event (_EVT) method is used. \_EVT is defined as follows:

**Arguments (1):**

  *Arg0* - EventNumber. An Integer indicating the event number (Controller-relative 
  zero-based GPIO pin number) of the current event. Must be in the range 0x0000 - 0xffff.

**Return Value:**

  None

**Description:**

  The \_EVT method handles a GPIO-signaled event. It must appear within
  the scope of the GPIO controller device whose pins are used to signal the event.

  OSPM handles GPIO-signaled events as follows:
  
  -  The GPIO interrupt is handled by OSPM because it is listed in the
     \_AEI object under a GPIO controller.
  -  When the event fires, OSPM handles the interrupt according to its
     mode and invokes the \_EVT method, passing it the pin number of
     the event.
  -  From this point on, handling is exactly like that for GPEs. The \_EVT
     method does a Notify() on the appropriate device, and OS-specific
     mechanisms are used to notify the driver of the event.
  -  For event numbers less than 255, \_Exx and \_Lxx methods may be used
     instead. In this case, they take precedence and \_EVT will not be invoked.

.. Note:: For event numbers less than 255, _Exx and _Lxx methods may be used instead. In this case, they take precedence and _EVT will not be invoked.

**Example**::

  Scope (\_SB.GPI2)
  {
    Method (_EVT,1) { // Handle all ACPI Events signaled by GPIO Controller GPI2
      Switch (Arg0)
      {
        Case (300) {
          …
          Notify (\_SB.DEVX, 0x80)
        }
        Case (1801) {
          …
          Notify (\_SB.DEVY, 0x80)
        }
        Case (14…) {
          …
          Notify (\_SB.DEVZ, 0x80)
        }
        …
      }
    } //End of Method
  } //End of Scope


.. _device-object-notifications:

Device Object Notifications
############################

During normal operation, the platform needs to notify OSPM of various
device-related events. These notifications are accomplished using the
Notify operator, which indicates a target device, thermal zone, or
processor object and a notification value that signifies the purpose of
the notification. Notification values from 0 through 0x7F are common
across all device object types. Notification values of 0xC0 and above
are reserved for definition by hardware vendors for hardware specific
notifications. Notification values from 0x80 to 0xBF are device-specific
and defined by each such device. For more information on the Notify
operator, see :numref:`notify-notify-object-of-event`.

.. list-table:: **Device Object Notification Values**
   :name: device-object-notification-values
   :class: longtable
   :widths: 15 85

   - 
     - **Value**
     - **Description**
   -
     - 0
     - Bus Check. This notification is performed on a device object to indicate to OSPM that it needs to perform a Plug and Play re-enumeration operation on the device tree starting from the point where it has been notified. OSPM will typically perform a full enumeration automatically at boot time, but after system initialization it is the responsibility of the ACPI AML code to notify OSPM whenever a re-enumeration operation is required. The more accurately and closer to the actual change in the device tree the notification can be done, the more efficient the operating system's response will be; however, it can also be an issue when a device change cannot be confirmed. For example, if the hardware cannot recognize a device change for a particular location during a system sleeping state, it issues a Bus Check notification on wake to inform OSPM that it needs to check the configuration for a device change.
   - 
     - 1
     - Device Check. Used to notify OSPM that the device either appeared or disappeared. If the device has appeared, OSPM will re-enumerate from the parent. If the device has disappeared, OSPM will invalidate the state of the device. OSPM may optimize out re-enumeration. If _DCK is present, then Notify(object,1) is assumed to indicate an undock request. If the device is a bridge, OSPM may re-enumerate the bridge and the child bus.
   - 
     - 2
     - Device Wake. Used to notify OSPM that the device has signaled its wake event, and that OSPM needs to notify OSPM native device driver for the device. This is only used for devices that support _PRW.
   - 
     - 3
     - Eject Request. Used to notify OSPM that the device should be ejected, and that OSPM needs to perform the Plug and Play ejection operation. OSPM will run the _EJx method. 	 
   - 
     - 4
     - Device Check Light. Used to notify OSPM that the device either appeared or disappeared. If the device has appeared, OSPM will re-enumerate from the device itself, not the parent. If the device has disappeared, OSPM will invalidate the state of the device.
   - 
     - 5
     - Frequency Mismatch. Used to notify OSPM that a device inserted into a slot cannot be attached to the bus because the device cannot be operated at the current frequency of the bus. For example, this would be used if a user tried to hot-plug a 33 MHz PCI device into a slot that was on a bus running at greater than 33 MHz.
   - 
     - 6
     - Bus Mode Mismatch. Used to notify OSPM that a device has been inserted into a slot or bay that cannot support the device in its current mode of operation. For example, this would be used if a user tried to hot-plug a PCI device into a slot that was on a bus running in PCI-X mode.
   - 
     - 7
     - Power Fault. Used to notify OSPM that a device cannot be moved out of the D3 state because of a power fault.
   - 
     - 8
     - Capabilities Check. This notification is performed on a device object to indicate to OSPM that it needs to re-evaluate the _OSC control method associated with the device. 
   - 
     - 9
     - Device _PLD Check. Used to notify OSPM to reevaluate the _PLD object, as the Device's connection point has changed.
   - 
     - 0xA
     - Reserved.
   - 
     - 0xB
     - System Locality Information Update. Dynamic reconfiguration of the system may cause existing relative distance information to change. The platform sends the System Locality Information Update notification to a point on a device tree to indicate to OSPM that it needs to invoke the _SLI objects associated with the System Localities on the device tree starting from the point notified.
   - 
     - 0x0C
     - Reserved.
   - 
     - 0x0D
     - System Resource Affinity Update. Dynamic migration of devices may cause existing system resource affinity to change. The platform software issues the System Resource Affinity Update notification to a point on a device tree to indicate to OSPM that it needs to invoke the _PXM object of the notified device to update the resource affinity.
   - 
     - 0x0E
     - Heterogeneous Memory Attributes Update. Dynamic reconfiguration of the system may cause existing latency, bandwidth or memory side caching attribute to change. The platform software issues the Heterogeneous Memory Attributes Update notification to a point on a device tree to indicate to OSPM that it needs to invoke the _HMA objects associated with the Heterogeneous Memory Attributes on the device tree starting from the point notified.
   - 
     - 0x0F
     - Error Disconnect Recover: Used to notify OSPM of asynchronous removal of devices for error containment purposes. The notification is issued on a bus device that is still present, but one or more of its child device have been disconnected from the system due to an error condition. OSPM should invalidate the software state associated with the disconnected child devices without attempting to access these child devices. Subsequently, OSPM can optionally attempt to recover the disconnected child devices and ,if possible, bring them back to functional state via bus specific methods. OSPM communicates the status of these recovery operations to the Firmware via the _OST method. Section 6.3.5.2 describes the associated _OST status codes. OSPM support for Error Disconnect Recover notification for a given type of bus is enumerated via a bus specific mechanism.
   - 
     - 0x10-0xFF
     - Reserved.

Below are the notification values defined for specific ACPI devices. For
more information concerning the object-specific notification, see the
section for the corresponding device/object.

.. list-table:: **System Bus Notification Values**
   :name: system-bus-notification-values
   :widths: 15 85

   -
     - **Hex value**
     - **Description**
   - 
     - 0x80
     - Reserved.
   - 
     - 0x81
     - **Graceful Shutdown Request**. Used to notify OSPM that a graceful shutdown of the operating system has been requested. Once the operating system has finished its graceful shutdown procedure it should initiate a transition to the G2 "soft off" state. The Notify operator must target the System Bus: (\_SB). See :numref:`ost-ospm-status-indication` for a description of shutdown processing.

.. list-table:: **Control Method Battery Device Notification Values**
   :name: control-method-battery-device-notification-values
   :widths: 15 85

   - 
     - **Hex value**
     - **Description**
   - 
     - 0x80
     - **Battery Status Changed**. Used to notify OSPM that the Control Method Battery device status has changed.
   - 
     - 0x81
     - **Battery Information Changed**. Used to notify OSPM that the Control Method Battery device information has changed. This only occurs when a battery is replaced.
   - 
     - 0x82 
     - **Battery Maintenance Data Status Flags Check**. Used to notify OSPM that the Control Method Battery device battery maintenance data status flags should be checked.
   - 
     - 0x83-0xBF
     - *Reserved*

.. list-table:: **Power Source Object Notification Values**
   :name: power-source-object-notification-values
   :widths: 15 85

   - 
     - **Hex value**
     - **Description**
   - 
     - 0x80
     - **Power Source Status Changed**. Used to notify OSPM that the power source status has changed.
   - 
     - 0x81
     - **Power Source Information Changed**. Used to notify OSPM that the power source information has changed.
   - 
     - 0x82-0xBF
     - *Reserved*
 
.. list-table:: **Thermal Zone Object Notification Values**
   :name: thermal-zone-object-notification-values
   :widths: 15 85

   - 
     - **Hex value**
     - **Description**
   - 
     - 0x80 
     - **Thermal Zone Status Changed**. Used to notify OSPM that the thermal zone temperature has changed.
   - 
     - 0x81 
     - **Thermal Zone Trip points Changed**. Used to notify OSPM that the thermal zone trip points have changed.	 
   - 
     - 0x82
     - **Device Lists Changed**. Used to notify OSPM that the thermal zone device lists (_ALx, \_PSL, \_TZD) have changed.	 
   - 
     - 0x83
     - **Thermal / Active Cooling Relationship Table Changed**. Used to notify OSPM that values in the either the thermal relationship table or the active cooling relationship table have changed.	 
   - 
     - 0x84-0xBF
     - *Reserved*     
     
  
.. list-table:: **Control Method Power Button Notification Values**
   :name: control-method-power-button-notification-values
   :widths: 15 85
   
   - 
     - **Hex value**
     - **Description** 
   - 
     - 0x80 
     - **S0 Power Button Pressed**. Used to notify OSPM that the power button has been pressed while the system is in the S0 state. Notice that when the button is pressed while the system is in the S1-S4 state, a Device Wake notification must be issued instead.
   - 
     - 0x81-0xBF
     - *Reserved*

     
.. list-table:: **Control Method Sleep Button Notification Values**
   :name: control-method-sleep-button-notification-values
   :widths: 15 85

   - 
     - **Hex value**
     - **Description** 
   - 
     - 0x80
     - **S0 Sleep Button Pressed**. Used to notify OSPM that the sleep button has been pressed while the system is in the S0 state. Notice that when the button is pressed while the system is in the S1-S4 state, a Device Wake notification must be issued instead.
   - 
     - 0x81-0xBF
     - 	*Reserved*    


.. list-table:: **Control Method Lid Notification Values**
   :name: control-method-lid-notification-values
   :widths: 15 85
   
   - 
     - **Hex value**
     - **Description**
   - 
     - 0x80 
     - **Lid Status Changed**. Used to notify OSPM that the control method lid device status has changed.
   - 
     - 0x81-0xBF
     - *Reserved*


.. list-table:: **NVDIMM Root Device Notification Values**
   :name: nvdimm-root-device-notification-values
   :widths: 15 85

   - 
     - **Hex value**
     - **Description** 
   - 
     - 0x80
     - **NFIT Update Notification**. Used to notify OSPM that it needs to re-evaluate the \_FIT method under the NVDIMM root device (see:numref:`nvdimm-root-device`).
   - 
     - 0x81
     - **Unconsumed Uncorrectable Memory Error Detected**. Used to pro-actively notify OSPM of uncorrectable memory errors detected (for example a memory scrubbing engine that continuously scans the NVDIMMs memory). This is an optional notification. Only locations that were mapped in to SPA by the platform will generate a notification.
   - 
     - 0x82
     - **ARS Stopped Notification**. This is an optional notification, used to notify OSPM when the platform completes ARS or when ARS has stopped prematurely for any ARS that was either started by the platform or by OSPM via **Start ARS** (see :numref:`function-index-2-start-ars`). The OSPM can evaluate **Query ARS Status** on receiving this event notification.
   -     
     - 0x83-0xBF 
     - *Reserved*


.. list-table:: **NVDIMM Device Notification Values**
   :name: nvdimm-device-notification-values
   :widths: 15 85

   - 
     - **Hex value**
     - **Description**
   - 
     - 0x80
     - *Reserved*
   - 
     - 0x81 
     - **NFIT Health Event Notification**. Used to notify OSPM of health event(s) for the NVDIMM device (see :numref:`nvdimm-device`). On receiving the NFIT Health Event Notification, the OSPM is required to determine new health event by re-enumerating the health of the corresponding NVDIMM device. This could be accomplished by evaluating the \_NCH method (see :numref:`nch-get-nvdimm-current-health-information`) or \_DSM method under the NVDIMM device. This is also used to notify OSPM of a change in the "Overall Health Status Attributes" field reported by the \_NCH method.
   -
     - 0x82-0xBF
     - *Reserved*
      
     
.. list-table:: **Processor Device Notification Values**
   :name: processor-device-notification-values
   :widths: 15 85

   - 
     - **Hex value**
     - **Description** 
   - 
     - 0x80 
     - **Performance Present Capabilities Changed**. Used to notify OSPM that the number of supported processor performance states has changed. This notification causes OSPM to re-evaluate the \_PPC object. See :numref:`ppc-performance-present-capabilities` for more information.
   - 
     - 0x81 
     - **C States Changed**. Used to notify OSPM that the number or type of supported processor C States has changed. This notification causes OSPM to re-evaluate the \_CST object. See :numref:`cst-c-states` for more information.
   - 
     - 0x82 
     - **Throttling Present Capabilities Changed**. Used to notify OSPM that the number of supported processor throttling states has changed. This notification causes OSPM to re-evaluate the \_TPC object. See :numref:`tpc-throttling-present-capabilities` for more information.
   - 
     - 0x83 
     - **Guaranteed Changed**. Used to notify OSPM that the value of the CPPC Guaranteed Register has changed.
   - 
     - 0x84
     - **Minimum Excursion**. Used to notify OSPM that an excursion to CPPC Minimum has occurred.
   - 
     - 0x85 
     - **Highest Performance Changed**. Used to notify OSPM that the value of the CPPC Highest Performance Register has changed.
   - 
     - 0x86-0xBF
     - *Reserved*


.. list-table:: **User Presence Device Notification Values**
   :name: user-presence-device-notification-values
   :widths: 15 85

   - 
     - **Hex value**
     - **Description** 
   - 
     - 0x80
     - **User Presence Changed**. Used to notify OSPM that a meaningful change in user presence has occurred, causing OSPM to re-evaluate the \_UPD object.
   - 
     - 0x81-0xBF
     - *Reserved* 


.. list-table:: **Ambient Light Sensor Device Notification Values**
   :name: ambient-light-sensor-device-notification-values
   :widths: 15 85

   - 
     - **Hex value**
     - **Description** 
   - 
     - 0x80
     - **ALS Illuminance Changed**. Used to notify OSPM that a meaningful change in ambient light illuminance has occurred, causing OSPM to re-evaluate the \_ALI object.
   - 
     - 0x81 
     - **ALS Color Temperature Changed**. Used to notify OSPM that a meaningful change in ambient light color temperature or chromaticity has occurred, causing OSPM to re-evaluate the \_ALT and/or \_ALC objects.	 
   - 
     - 0x82
     - **ALS Response Changed**. Used to notify OSPM that the set of points used to convey the ambient light response has changed, causing OSPM to re-evaluate the \_ALR object.
   - 
     - 0x83-0xBF
     - *Reserved*

      
.. list-table:: **Power Meter Object Notification Values**
   :name: power-meter-object-notification-values
   :widths: 15 85
   
   - 
     - **Hex value**
     - **Description** 
   - 
     - 0x80 
     - **Power Meter Capabilities Changed**. Used to notify OSPM that the power meter information has changed.
   - 
     - 0x81
     - **Power Meter Trip Points Crossed**. Used to notify OSPM that one of the power meter trip points has been crossed.	 
   - 
     - 0x82
     - **Power Meter Hardware Limit Changed**. Used to notify OSPM that the hardware limit has been changed by the platform.
   - 
     - 0x83
     - **Power Meter Hardware Limit Enforced**. Used to notify OSPM that the hardware limit has been enforced by the platform.   
   - 
     - 0x84
     - Power Meter Averaging Interval Changed. Used to notify OSPM that the power averaging interval has changed.
   - 
     - 0x85-0xBF
     - *Reserved*


.. list-table:: **Processor Aggregator Device Notification Values**
   :name: processor-aggregator-device-notification-values
   :widths: 15 85

   - 
     - **Hex value**
     - **Description** 
   - 
     - 0x80
     - **Processor Utilisation Request**. Used to notify OSPM that OSPM evaluates the \_PUR object which indicates to OSPM the number of logical processors to be idled.
   - 
     - 0x81-0xBF
     - *Reserved*


.. list-table:: **Error Device Notification Values**
   :name: error-device-notification-values
   :widths: 15 85

   - 
     - **Hex value**
     - **Description** 
   - 
     - 0x80 
     - **Notification For Generic Error Sources**. Used to notify OSPM to respond to this notification by checking the error status block of all generic error sources to identify the source reporting the error.
   - 
     - 0x81-0xBF
     - *Reserved*
   
 
.. list-table:: **Fan Device Notification Values**
   :name: fan-device-notification-values
   :widths: 15 85

   - 
     - **Hex value**
     - **Description** 
   - 
     - 0x80 
     - **Low Fan Speed**. Used to notify OSPM of a low (errant) fan speed. Causes OSPM to re-evaluate the \_FSL object.
   - 
     - 0x81-0xBF 
     - *Reserved*


.. list-table:: **Memory Device Notification Values**
   :name: memory-device-notification-values
   :widths: 15 85
   
   - 
     - **Hex value**
     - **Description** 
   - 
     - 0x80
     - **Memory Bandwidth Low Threshold crossed**. Used to notify OSPM that bandwidth of memory described by the memory device has been reduced by the platform to less than the low memory bandwidth threshold.
   - 
     - 0x81
     - **Memory Bandwidth High Threshold crossed**. Used to notify OSPM that bandwidth of memory described by the memory device has been increased by the platform to greater than or equal to the high memory bandwidth threshold.	 
   - 
     - 0x82-0xBF
     - *Reserved*


.. _device-class-specific-objects:
     
Device Class-Specific Objects
##############################

Most device objects are controlled through generic objects and control
methods and they have generic device IDs. These generic objects, control
methods, and device IDs are specified in Section 6, through Section 11 .
Section 5.6.8, "Predefined ACPI Names for Objects, Methods, and
Resources," lists all the generic objects and control methods defined in
this specification.

However, certain integrated devices require support for some
device-specific ACPI controls. This section lists these devices, along
with the device-specific ACPI controls that can be provided.

Some of these controls are for ACPI-aware devices and as such have Plug
and Play IDs that represent these devices. The table below lists the
Plug and Play IDs defined by the ACPI specification.

.. Note:: Plug and Play IDs that are not defined by the ACPI specification are
   defined and described in the "Links to ACPI-Related Documents"
   (http://uefi.org/acpi) under the heading "Legacy PNP Guidelines".


.. list-table:: **ACPI Device IDs**
   :name: acpi-device-ids
   :widths: 15 85

   - 
     - **Plug and Play ID**
     - **Description**
   - 
     - PNP0C08
     - 	 **ACPI**. Not declared in ACPI as a device. This ID is used by OSPM for the hardware resources consumed by the ACPI fixed register spaces, and the operation regions used by AML code. It represents the core ACPI hardware itself.
   - 
     - PNP0A05
     - **Generic Container Device**. A device whose settings are totally controlled by its ACPI resource information, and otherwise needs no device or bus-specific driver support. This was originally known as Generic ISA Bus Device. This ID should only be used for containers that do not produce resources for consumption by child devices. Any system resources claimed by a PNP0A05 device's \_CRS object must be consumed by the container itself.
   - 
     - PNP0A06
     - **Generic Container Device**. This device behaves exactly the same as the PNP0A05 device. This was originally known as Extended I/O Bus. This ID should only be used for containers that do not produce resources for consumption by child devices. Any system resources claimed by a PNP0A06 device's \_CRS object must be consumed by the container itself.	
   - 
     - PNP0C09
     - **Embedded Controller Device**. A host embedded controller controlled through an ACPI-aware driver.
   - 
     - PNP0C0A
     - **Control Method Battery**. A device that solely implements the ACPI Control Method Battery functions. A device that has some other primary function would use its normal device ID. This ID is used when the devices primary function is that of a battery.	 
   - 
     - PNP0C0B
     - **Fan**. A device that causes cooling when "on" (D0 device state).
   - 
     - PNP0C0C
     - **Power Button Device**. A device controlled through an ACPI-aware driver that provides power button functionality. This device is only needed if the power button is not supported using the fixed register space.    
   - 
     - PNP0C0D
     - **Lid Device**. A device controlled through an ACPI-aware driver that provides lid status functionality. This device is only needed if the lid state is not supported using the fixed register space.
   - 
     - PNP0C0E
     - **Sleep Button Device**. A device controlled through an ACPI-aware driver that provides power button functionality. This device is optional.

   - 
     - PNP0C0F
     - **PCI Interrupt Link Device**. A device that allocates an interrupt connected to a PCI interrupt pin. See :numref:`prt-pci-routing-table` for more details.
   - 
     - PNP0C80
     - **Memory Device**. This device is a memory subsystem.
   - 
     - ACPI0001
     - **SMBus 1.0 Host Controller**. An SMBus host controller (SMB-HC) compatible with the embedded controller-based SMB-HC interface 
       (see :numref:`smbus-host-controller-interface-via-embedded-controller`), and implementing the SMBus 1.0 Specification.
   - 
     - ACPI0002
     - **Smart Battery Subsystem**. The Smart battery Subsystem specified in Section 10, "Power Source Devices."
   - 
     - ACPI0003
     - **Power Source Device**. The Power Source device specified in Section 10, "Power Source Devices." This can represent either an AC Adapter (on mobile platforms) or a fixed Power Supply.
   - 
     - ACPI0004
     - **Module Device**. This device is a container object that acts as a bus node in a namespace. A Module Device without any of the \_CRS, \_PRS and \_SRS methods behaves the same way as the Generic Container Devices (PNP0A05 or PNP0A06). If the Module Device contains a \_CRS method, only these resources described in the \_CRS are available for consumption by its child devices. Also, the Module Device can support \_PRS and \_SRS methods if \_CRS is supported.	          
   - 
     - ACPI0005
     - **SMBus 2.0 Host Controller**. An SMBus host controller (SMB-HC compatible with the embedded controller-based SMB-HC interface 
       (see :numref:`smbus-host-controller-interface-via-embedded-controller`), and implementing the SMBus 2.0 Specification.
   - 
     - ACPI0006
     - **GPE Block Device**. This device allows a system designer to describe GPE blocks beyond the two that are described in the FADT.
   - 
     - ACPI0007
     - **Processor Device**. This device provides an alternative to declaring processors using the processor ASL statement. See :numref:`declaring-processors` for more details.

   - 
     - ACPI0008
     - **Ambient Light Sensor Device**. This device is an ambient light sensor. See :numref`ambient-light-sensor-device`.

   - 
     - ACPI0009
     - **I/OxAPIC Device**. This device is an I/O unit that complies with both the APIC and SAPIC interrupt models.

   - 
     - ACPI000A
     - **I/O APIC Device**. This device is an I/O unit that complies with the APIC interrupt model.

   - 
     - ACPI000B
     - **I/O SAPIC Device**. This device is an I/O unit that complies with the SAPIC interrupt model.

   - 
     - ACPI000C
     - **Processor Aggregator Device**. This device provides a control point for all processors in the platform. See :numref:`processor-aggregator-device`.
   - 
     - ACPI000D
     - **Power Meter Device**. This device is a power meter. See :numref:`power-meters`.
   - 
     - ACPI000E
     - **Time and Alarm Device**. This device is a control method-based real-time clock and wake alarm. See :numref:`time-and-alarm-device`.
   - 
     - ACPI000F
     - **User Presence Detection Device**. This device senses user presence (proximity). See :numref:`user-presence-detection-device`)
   - 
     - ACPI0010
     - **Processor container device**. Used to declare hierarchical processor topologies (see :numref:`processor-hierarchy`, and :numref:`processor-container-device`).
   - 
     - ACPI0011
     - Generic Buttons Device. This device reports button events corresponding to Human Interface Device (HID) control descriptors (see :numref:`generic-buttons-device`).
   - 
     - ACPI0012
     - NVDIMM Root Device. This device contains the NVDIMM devices. See :numref:`nvdimm-devices` and :numref:`nvdimm-firmware-interface-table-nfit-table`.
   - 
     - ACPI0013
     - **Generic Event Device**. This device maps Interrupt-signaled events. See :numref:`interrupt-signaled-acpi-events`.
   - 
     - ACPI0014
     - **Wireless Power Calibration Device**. This device uses user presence and notification.


.. _predefined-acpi-names-for-objects-methods-and-resources:

Predefined ACPI Names for Objects, Methods, and Resources
###########################################################

The following table summarizes the predefined names for the ACPI
namespace objects, control methods, and resource descriptor fields
defined in this specification. Provided for each name is a short
description and a reference to the section number and page number of the
actual definition of the name. ACPI names that are predefined by other
specifications are also listed along with their corresponding
specification reference.

.. Note:: All names that begin with an underscore are reserved for ACPI use only.
   
.. csv-table:: **Predefined ACPI Names**
   :name: predefined-acpi-names
   :delim: |
   :widths: 15 85

   **Name**|**Description**
   \_ACx|Active Cooling – returns the active cooling policy threshold values.
   \_ADR|Address: (1) returns the address of a device on its parent bus. (2) returns a unique ID for the display output device. (3) resource descriptor field.
   \_AEI|Designates those GPIO interrupts that shall be handled by OSPM as ACPI events.
   \_ALC|Ambient Light Chromaticity – returns the ambient light color chromaticity.
   \_ALI|Ambient Light Illuminance – returns the ambient light brightness.
   \_ALN|Alignment – base alignment, resource descriptor field.
   \_ALP|Ambient Light Polling – returns the ambient light sensor polling frequency.
   \_ALR|Ambient Light Response – returns the ambient light brightness to display brightness mappings.
   \_ALT|Ambient Light Temperature – returns the ambient light color temperature.
   \_ALx|Active List – returns a list of active cooling device objects.
   \_ART|Active cooling Relationship Table – returns thermal relationship information between platform devices and fan devices.
   \_ASI|Address Space Id – resource descriptor field.
   \_ASZ|Access Size – resource descriptor field.
   \_ATT|Type-Specific Attribute – resource descriptor field.
   \_BAS|Base Address – range base address, resource descriptor field.
   \_BBN|Bios Bus Number – returns the PCI bus number returned by the platform firmware.
   \_BCL|Brightness Control Levels – returns a list of supported brightness control levels.
   \_BCM|Brightness Control Method – sets the brightness level of the display device.
   \_BCT|Battery Charge Time – returns time remaining to complete charging battery.
   \_BDN|Bios Dock Name – returns the Dock ID returned by the platform firmware.
   \_BIF|Battery Information – returns a Control Method Battery information block.
   \_BIX|Battery Information Extended – returns a Control Method Battery extended information block.
   \_BLT|Battery Level Threshold – set battery level threshold preferences.
   \_BM|Bus Master – resource descriptor field.
   \_BMA|Battery Measurement Averaging Interval – Sets battery measurement averaging interval.
   \_BMC|Battery Maintenance Control – Sets battery maintenance and control features.
   \_BMD|Battery Maintenance Data – returns battery maintenance, control, and state data.
   \_BMS|Battery Measurement Sampling Time – Sets the battery measurement sampling time.
   \_BQC|Brightness Query Current – returns the current display brightness level.
   \_BST|Battery Status – returns a Control Method Battery status block.
   \_BTH|Battery Throttle Limit - specifies the thermal throttle limit of battery for the firmware when engaging charging.
   \_BTM|Battery Time – returns the battery runtime.
   \_BTP|Battery Trip Point – sets a Control Method Battery trip point.
   \_CBA|Configuration Base Address – returns the base address of the MMIO range corresponding to the Enhanced Configuration Access Mechanism for a PCI Express or Compute Express Link host bus. The full description for the _CBA object resides in the PCI Firmware Specification. A reference to that specification is found in the “Links to ACPI-Related Documents” (http://uefi.org/acpi) under the heading "PCI SIG".
   \_CCA|Cache Coherency Attribute -- specifies whether a device and its descendants support hardware managed cache coherency.
   \_CDM|Clock Domain – returns a logical processor’s clock domain identifier.
   \_CID|Compatible ID – returns a device’s Plug and Play Compatible ID list.
   \_CLS|Class Code – supplies OSPM with the PCI-defined class, subclass and programming interface for a device. Optional.
   \_CPC|Continuous Performance Control – declares an interface that allows OSPM to transition the processor into a performance state based on a continuous range of allowable values.
   \_CRS|Current Resource Settings – returns the current resource settings for a device.
   \_CRT|Critical Temperature – returns the shutdown critical temperature.
   \_CSD|C State Dependencies – returns a list of C-state dependencies.
   \_CST|C States – returns a list of supported C-states.
   \_CWS|Clear Wake Status – Clears the wake status of a Time and Alarm Control Method Device.
   \_DBT|Debounce Timeout -Debounce timeout setting for a GPIO input connection, resource descriptor field
   \_DCK|Dock – sets docking isolation. Presence indicates device is a docking station.
   \_DCS|Display Current Status – returns status of the display output device.
   \_DDC|Display Data Current – returns the EDID for the display output device.
   \_DDN|Dos Device Name – returns a device logical name.
   \_DEC|Decode – device decoding type, resource descriptor field.
   \_DEP|Operation Region Dependencies -- evaluates to a package and designates device objects that OSPM should assign a higher priority in start ordering due to future operation region accesses.
   \_DGS|Display Graphics State – returns the current state of the output device.
   \_DIS|Disable – disables a device.
   \_DLM|Device Lock Mutex- Designates a mutex as a Device Lock.
   \_DMA|Direct Memory Access – returns a device’s current resources for DMA transactions.
   \_DOD|Display Output Devices – enumerate all devices attached to the display adapter.
   \_DOS|Disable Output Switching – sets the display output switching mode.
   \_DPL|Device Selection Polarity - The polarity of the Device Selection signal on a SPISerialBus connection, resource descriptor field
   \_DRS|Drive Strength – Drive strength setting for a GPIO output connection, resource descriptor field
   \_DSD|Device Specific Data– returns device-specific information.
   \_DSM|Device Specific Method – executes device-specific functions.
   \_DSS|Device Set State – sets the display device state.
   \_DSW|Device Sleep Wake – sets the sleep and wake transition states for a device.
   \_DTI|Device Temperature Indication – conveys native device temperature to the platform.
   \_Exx|Edge GPE – method executed as a result of a general-purpose event.
   \_EC|Embedded Controller – returns EC offset and query information.
   \_EDL|Eject Device List – returns a list of devices that are dependent on a device (docking).
   \_EJD|Ejection Dependent Device – returns the name of dependent (parent) device (docking).
   \_EJx|Eject – begin or cancel a device ejection request (docking).
   \_END|Endian-ness – Endian orientation of a UART SerialBus connection, resource descriptor field
   \_EVT|Event Method - Event method for GPIO-signaled events numbered larger than 255.
   \_FDE|Floppy Disk Enumerate – returns floppy disk configuration information.
   \_FDI|Floppy Drive Information – returns a floppy drive information block.
   \_FDM|Floppy Drive Mode – sets a floppy drive speed.
   \_FIF|Fan Information – returns fan device information.
   \_FIT|Firmware Interface Table - returns a list of NFIT Structures.
   \_FIX|Fixed Register Resource Provider – returns a list of devices that implement FADT register blocks.
   \_FLC|Flow Control – Flow Control mechanism for a UART SerialBus connection, resource descriptor field
   \_FPS|Fan Performance States – returns a list of supported fan performance states.
   \_FSL|Fan Set Level – Control method that sets the fan device’s speed level (performance state).
   \_FST|Fan Status – returns current status information for a fan device.
   \_GAI|Get Averaging Interval – returns the power meter averaging interval.
   \_GCP| Get Capabilities – Returns the capabilities of a Time and Alarm Control Method Device
   \_GHL|Get Hardware Limit – returns the hardware limit enforced by the power meter.
   \_GL|Global Lock – OS-defined Global Lock mutex object.
   \_GLK|Global Lock – returns a device’s Global Lock requirement for device access.
   \_GPD|Get Post Data – returns the value of the VGA device that will be posted at boot.
   \_GPE|General Purpose Events: (1) predefined Scope (\_GPE). (2) Returns the SCI interrupt associated with the Embedded Controller.
   \_GRA|Granularity – address space granularity, resource descriptor field.
   \_GRT | Get Real Time – Returns the current time from a Time and Alarm Control Method Device.
   \_GSB|Global System Interrupt Base – returns the GSB for a I/O APIC device.
   \_GTF|Get Task File – returns a list of ATA commands to restore a drive to default state.
   \_GTM|Get Timing Mode – returns a list of IDE controller timing information.
   \_GWS |Get Wake Status – Gets the wake status of a Time and Alarm Control Method Device.
   \_HE|High-Edge – interrupt triggering, resource descriptor field.
   \_HID|Hardware ID – returns a device’s Plug and Play Hardware ID.
   \_HMA|Heterogeneous Memory Attributes - returns a list of HMAT structures.
   \_HOT|Hot Temperature – returns the critical temperature for sleep (entry to S4).
   \_HPP|Hot Plug Parameters – returns a list of hot-plug information for a PCI device.
   \_HPX|Hot Plug Parameter Extensions – returns a list of hot-plug information for a PCI device. Supersedes _HPP.
   \_HRV|Hardware Revision– supplies OSPM with the device’s hardware revision. Optional.
   \_IFT|IPMI Interface Type. See the Intelligent Platform Management Interface Specification at “Links to ACPI-Related Documents” (http://uefi.org/acpi) under the heading "Server Platform Management Interface Table".
   \_INI|Initialize – performs device specific initialization.
   \_INT|Interrupts – interrupt mask bits, resource descriptor field.
   \_IOR|IO Restriction – IO restriction setting for a GPIO IO connection, resource descriptor field
   \_IRC|Inrush Current – presence indicates that a device has a significant inrush current draw.
   \_Lxx|Level GPE – Control method executed as a result of a general-purpose event.
   \_LCK|Lock – locks or unlocks a device (docking).
   \_LEN|Length – range length, resource descriptor field.
   \_LID|Lid – returns the open/closed status of the lid on a mobile system.
   \_LIN|Lines in Use - Handshake lines in use in a UART SerialBus connection, resource descriptor field
   \_LL|Low Level – interrupt polarity, resource descriptor field.
   \_LPI|Low Power Idle States – returns the list of low power idle states supported by a processor or processor container.
   \_LSI|Label Storage Information – Returns information about the Label Storage Area associated with the NVDIMM object, including its size.
   \_LSR|Label Storage Read – Returns label data from the Label Storage Area of the NVDIMM object.
   \_LSW|Label Storage Write – Writes label data in to the Label Storage Area of the NVDIMM object.
   \_MAF|Maximum Address Fixed – resource descriptor field.
   \_MAT|Multiple Apic Table Entry – returns a list of Interrupt Controller Structures.
   \_MAX|Maximum Base Address – resource descriptor field.
   \_MBM|Memory Bandwidth Monitoring Data – returns bandwidth monitoring data for a memory device.
   \_MEM|Memory Attributes – resource descriptor field.
   \_MIF|Minimum Address Fixed – resource descriptor field.
   \_MIN|Minimum Base Address – resource descriptor field.
   \_MLS|Multiple Language String – returns a device description in multiple languages.
   \_MOD|Mode –Resource descriptor field
   \_MSG|Message – sets the system message waiting status indicator.
   \_MSM|Memory Set Monitoring – sets bandwidth monitoring parameters for a memory device.
   \_MTL|Minimum Throttle Limit – returns the minimum throttle limit of a specific thermal.
   \_MTP|Memory Type – resource descriptor field.
   \_NTT|Notification Temperature Threshold – returns a threshold for device temperature change that requires platform notification.
   \_OFF|Off – sets a power resource to the off state.
   \_ON|On – sets a power resource to the on state.
   \_OS|Operating System – returns a string that identifies the operating system.
   \_OSC|Operating System Capabilities – inform AML of host features and capabilities.
   \_OSI|Operating System Interfaces – returns supported interfaces, behaviors, and features.
   \_OST|Ospm Status Indication – inform AML of event processing status.
   \_PAI|Power Averaging Interval – sets the averaging interval for a power meter.
   \_PAR|Parity – Parity for a UART SerialBus connection, resource descriptor field
   \_PCL|Power Consumer List – returns a list of devices powered by a power source.
   \_PCT|Performance Control – returns processor performance control and status registers.
   \_PDC|Processor Driver Capabilities – inform AML of processor driver capabilities.
   \_PDL|P-state Depth Limit – returns the lowest available performance P-state.
   \_PHA|Clock Phase – Clock phase for a SPISerialBus connection, resource descriptor field
   \_PIC|PIC – inform AML of the interrupt model in use.
   \_PIF|Power Source Information – returns a Power Source information block.
   \_PIN| Pin List – List of GPIO pins described, resource descriptor field.
   \_PLD|Physical Location of Device  – returns a device’s physical location information.
   \_PMC|Power Meter Capabilities – returns a list of Power Meter capabilities info.
   \_PMD|Power Metered Devices – returns a list of devices that are measured by the power meter device.
   \_PMM|Power Meter Measurement – returns the current value of the Power Meter.
   \_POL|Polarity – Resource descriptor field
   \_PPC|Performance Present Capabilites – returns a list of the performance states currently supported by the platform.
   \_PPE|Polling for Platform Error – returns the polling interval to retrieve Corrected Platform Error information.
   \_PPI|Pin Configuration – Pin configuration for a GPIO connection, resource descriptor field
   \_PR|Processor – predefined scope for processor objects.
   \_PR0|Power Resources for D0 – returns a list of dependent power resources to enter state D0 (fully on).
   \_PR1|Power Resources for D1 – returns a list of dependent power resources to enter state D1.
   \_PR2|Power Resources for D2 – returns a list of dependent power resources to enter state D2.
   \_PR3|Power Resources for D3hot – returns a list of dependent power resources to enter state D3hot.
   \_PRE|Power Resources for Enumeration - Returns a list of dependent power resources to enumerate devices on a bus.
   \_PRL|Power Source Redundancy List – returns a list of power source devices in the same redundancy grouping.
   \_PRR|Power Resource for Reset – executes a reset on the associated device or devices.
   \_PRS|Possible Resource Settings – returns a list of a device’s possible resource settings.
   \_PRT|Pci Routing Table – returns a list of PCI interrupt mappings.
   \_PRW|Power Resources for Wake – returns a list of dependent power resources for waking.
   \_PS0|Power State 0 – sets a device’s power state to D0 (device fully on).
   \_PS1|Power State 1 – sets a device’s power state to D1.
   \_PS2|Power State 2 – sets a device’s power state to D2.
   \_PS3|Power State 3 – sets a device’s power state to D3 (device off).
   \_PSC|Power State Current – returns a device’s current power state.
   \_PSD|Power State Dependencies – returns processor P-State dependencies.
   \_PSE|Power State for Enumeration
   \_PSL|Passive List – returns a list of passive cooling device objects.
   \_PSR|Power Source – returns the power source device currently in use.
   \_PSS|Performance Supported States – returns a list of supported processor performance states.
   \_PSV|Passive – returns the passive trip point temperature.
   \_PSW|Power State Wake – sets a device’s wake function.
   \_PTC|Processor Throttling Control – returns throttling control and status registers.
   \_PTP|Power Trip Points – sets trip points for the Power Meter device.
   \_PTS|Prepare To Sleep – inform the platform of an impending sleep transition.
   \_PUR|Processor Utilization Request – returns the number of processors that the platform would like to idle.
   \_PXM|Proximity – returns a device’s proximity domain identifier.
   \_Qxx|Query – Embedded Controller query and SMBus Alarm control method.
   \_RBO|Register Bit Offset – resource descriptor field.
   \_RBW|Register Bit Width – resource descriptor field.
   \_RDI|Resource Dependencies for Idle - returns the list of power resource dependencies for system level low power idle states.
   \_REG|Region – inform AML code of an operation region availability change.
   \_REV|Revision – returns the revision of the ACPI specification that is implemented.
   \_RMV|Remove – returns a device’s removal ability status (docking).
   \_RNG|Range – memory range type, resource descriptor field.
   \_ROM|Read-Only Memory – returns a copy of the ROM data for a display device.
   \_RST|Device Reset   – executes a reset on the associated device or devices.
   \_RT|Resource Type – resource descriptor field.
   \_RTV|Relative Temperature Values – returns temperature value information.
   \_RW|Read-Write Status – resource descriptor field.
   \_RXL|Receive Buffer Size - Size of the receive buffer in a UART Serialbus connection, resource descriptor field.
   \_S0|S0 System State – returns values to enter the system into the S0 state.
   \_S1|S1 System State – returns values to enter the system into the S1 state.
   \_S2|S2 System State – returns values to enter the system into the S2 state.
   \_S3|S3 System State – returns values to enter the system into the S3 state.
   \_S4|S4 System State – returns values to enter the system into the S4 state.
   \_S5|S5 System State – returns values to enter the system into the S5 state.
   \_S1D|S1 Device State – returns the highest D-state supported by a device when in the S1 state.
   \_S2D|S2 Device State – returns the highest D-state supported by a device when in the S2 state.
   \_S3D|S3 Device State – returns the highest D-state supported by a device when in the S3 state.
   \_S4D|S4 Device State – returns the highest D-state supported by a device when in the S4 state.
   \_S0W|S0 Device Wake State – returns the lowest D-state that the device can wake itself from S0.
   \_S1W|S1 Device Wake State – returns the lowest D-state for this device that can wake the system from S1.
   \_S2W|S2 Device Wake State – returns the lowest D-state for this device that can wake the system from S2.
   \_S3W|S3 Device Wake State – returns the lowest D-state for this device that can wake the system from S3.
   \_S4W|S4 Device Wake State – returns the lowest D-state for this device that can wake the system from S4.
   \_SB|System Bus – scope for device and bus objects.
   \_SBS|Smart Battery Subsystem – returns the subsystem configuration.
   \_SCP|Set Cooling Policy – sets the cooling policy (active or passive).
   \_SDD|Set Device Data – sets data for a SATA device.
   \_SEG|Segment – returns a device’s PCI Segment Group number.
   \_SHL|Set Hardware Limit – sets the hardware limit enforced by the Power Meter.
   \_SHR|Sharable – interrupt share status, resource descriptor field.
   \_SI|System Indicators – predefined scope.
   \_SIZ|Size – DMA transfer size, resource descriptor field.
   \_SLI|System Locality Information – returns a list of NUMA system localities.
   \_SLV|Slave Mode – Slave mode setting for a SerialBus connection, resource descriptor field.
   \_SPD|Set Post Device – sets which video device will be posted at boot.
   \_SPE|Connection Speed – Connection speed for a SerialBus connection, resource descriptor field
   \_SRS|Set Resource Settings – sets a device’s resource allocation.
   \_SRT |Set Real Time – Sets the current time to a Time and Alarm Control Method Device.
   \_SRV|IPMI Spec Revision. See the Intelligent Platform Management Interface Specification at “Links to ACPI-Related Documents” (http://uefi.org/acpi) under the heading "Server Platform Management Interface Table".
   \_SST|System Status – sets the system status indicator.
   \_STA|Status : (1) returns the current status of a device. (2) Returns the current on or off state of a Power Resource.
   \_STB|Stop Bits - Number of stop bits used in a UART SerialBus connection, resource descriptor field
   \_STM|Set Timing Mode – sets an IDE controller transfer timings.
   \_STP|Set Expired Timer Wake Policy – sets expired timer policies of the wake alarm device.
   \_STR|String – returns a device’s description string.
   \_STV|Set Timer Value – set timer values of the wake alarm device.
   \_SUB|Supplies OSPM with the device's Subsystem ID. Optional.
   \_SUN|Slot User Number – returns the slot unique ID number.
   \_SWS|System Wake Source – returns the source event that caused the system to wake.
   \_T_x|Temporary – reserved for use by ASL compilers.
   \_TC1|Thermal Constant 1 – returns TC1 for the passive cooling formula.
   \_TC2|Thermal Constant 2 – returns TC2 for the passive cooling formula.
   \_TDL|T-State Depth Limit – returns the _TSS entry number of the lowest power throttling state.
   \_TFP|Thermal Fast Sampling Period - returns the thermal sampling period for passive cooling.
   \_TIP|Expired Timer Wake Policy – returns timer policies of the wake alarm device.
   \_TIV|Timer Values – returns remaining time of the wake alarm device.
   \_TMP|Temperature – returns a thermal zone’s current temperature.
   \_TPC|Throttling Present Capabilities – returns the current number of supported throttling states.
   \_TPT|Trip Point Temperature – inform AML that a devices’ embedded temperature sensor has crossed a temperature trip point.
   \_TRA|Translation – address translation offset, resource descriptor field.
   \_TRS|Translation Sparse – sparse/dense flag, resource descriptor field.
   \_TRT|Thermal Relationship Table – returns thermal relationships between platform devices.
   \_TSD|Throttling State Dependencies – returns a list of T-state dependencies.
   \_TSF|Type-Specific Flags – resource descriptor field.
   \_TSN|Thermal Sensor Device - returns a reference to the thermal sensor reporting a zone temperature
   \_TSP|Thermal Sampling Period – returns the thermal sampling period for passive cooling.
   \_TSS|Throttling Supported States – returns supported throttling state information.
   \_TST|Temperature Sensor Threshold – returns the minimum separation for a device’s temperature trip points.
   \_TTP|Translation Type – translation/static flag, resource descriptor field.
   \_TTS|Transition To State – inform AML of an S-state transition.
   \_TXL|Transmit Buffer Size – Size of the transmit buffer in a UART Serialbus connection, resource descriptor field
   \_TYP|Type – DMA channel type (speed), resource descriptor field.
   \_TZ|Thermal Zone – predefined scope: ACPI 1.0.
   \_TZD|Thermal Zone Devices – returns a list of device names associated with a Thermal Zone.
   \_TZM|Thermal Zone Member – returns a reference to the thermal zone of which a device is a member.
   \_TZP|Thermal Zone Polling – returns a Thermal zone’s polling frequency.
   \_UID|Unique ID – return a device’s unique persistent ID.
   \_UPC|USB Port Capabilities – returns a list of USB port capabilities.
   \_UPD|User Presence Detect – returns user detection information.
   \_UPP|User Presence Polling – returns the recommended user presence polling interval.
   \_VEN|Vendor-defined Data – Vendor-defined data for a GPIO or SerialBus connection, resource descriptor field
   \_VPO|Video Post Options – returns the implemented video post options.
   \_WAK|Wake – inform AML that the system has just awakened.
   \_WPC|Wireless Power Calibration - returns the notifier to wireless power controller.
   \_WPP|Wireless Power Polling - returns the recommended polling frequency
   \_Wxx|Wake Event – method executed as a result of a wake event.


.. _interrupt-signaled-acpi-events:

Interrupt-signaled ACPI events
###############################

ACPI 6.1introduces support for generating ACPI events when an interrupt
is received by the OSPM, and that interrupt is listed in the Generic
Event Device (GED) \_CRS object. OSPM claims all such interrupts, and
maps them to the appropriate event method required by the ACPI event
model.


.. _declaring-generic-event-device:

Declaring Generic Event Device
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

The Generic Event Device (GED) is modelled as a device in the namespace
with a \_HID defined to be ACPI0013. The GED must also provide one \_CRS
and \_EVT object for claiming interrupts and mapping them to ACPI
events, as described in the following sections. The platform declare its
support for the GED, and query whether an OS supports it, via the \_OSC
method, see :numref:`platform-wide-ospm-capabilities`.


.. _crs-object-for-interrupt-signaled-events:

\_CRS Object for Interrupt-signaled Events
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

The \_CRS object designates those interrupts that shall be handled by
OSPM as ACPI events. This object appears within the scope of the GED
whose interrupts sources are to be used as Interrupt-signaled events.

**Arguments**:

None

**Return Value**:

A resource template **Buffer** containing only Interrupt Resource
descriptors.

-  For event numbers less than 255, \_Exx and \_Lxx methods may be used
   instead. In this case, they take precedence and \_EVT will not be
   invoked.

**Example**::

   Device (\_SB.GED1)
   {
     Name(HID,"ACPI0013")
     Name(_CRS, ResourceTemplate ()
     {
       Interrupt(ResourceConsumer, Level, ActiveHigh, Exclusive) {41}
       Interrupt(ResourceConsumer, Level, ActiveHigh, Shared) {42}
       Interrupt(ResourceConsumer, Level, ActiveHigh, ExclusiveAndWake) {43}
     })
     …
   } //End of Scope


.. _the-event-method-for-handling-interrupt-signaled-events:

The Event (_EVT) Method for Handling Interrupt-signaled Events
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

Interrupts that are assigned by the platform to signal ACPI events are
listed in the \_CRS object under the GED device. Since the interrupt
descriptor also provides the mode of the interrupt associated with an
event, it gives OSPM all the information it needs to invoke a handler
method for the event. A single instance of the method handles all ACPI
events for a given GED.

-  Please refer to Section 5.6.4 for the OSPM requirements of handling
   an event (steps 1 – 5).

For Interrupt-signaled events, the Event (_EVT) method is used.

\_EVT is defined as follows:

   **Arguments: (1)**

   **Arg0** - EventNumber. An Integer indicating the event number (GSIV
   number) of the current event. Must be in the range 0x00000000 -
   0xffffffff.

**Return Value:**

None

**Description**

The \_EVT method handles an Interrupt-signaled event. It must appear
within the scope of the GED whose interrupts are used to signal the
event.

OSPM handles Interrupt-signaled events as follows:

-  The interrupt is handled by OSPM because it is listed in the \_CRS object under a GED.

-  When the event fires, OSPM handles the interrupt according to its
   mode and invokes the \_EVT method, passing it the interrupt number
   of the event. In the case of level interrupts, the ASL within the
   \_EVT method must be responsible for clearing the interrupt at the device.

-  From this point on, handling is exactly like that for GPEs. The \_EVT
   method may optionally call Notify() on the appropriate device, and
   OS-specific mechanisms are used to notify the driver of the event.

**Example**::

   Device (\_SB.GED1)
   {
     Name(HID,"ACPI0013")
     Name(_CRS, ResourceTemplate ()
     {
       Interrupt(ResourceConsumer, Level, ActiveHigh, Exclusive) {41}
       Interrupt(ResourceConsumer, Edge, ActiveHigh, Shared) {42}
       Interrupt(ResourceConsumer, Level, ActiveHigh, ExclusiveAndWake) {43}
     }
     Method (_EVT,1) { // Handle all ACPI Events signaled by the Generic
       Event Device(GED1)
       Switch (Arg0) // Arg0 = GSIV of the interrupt
       {
         Case (41) { // interrupt 41
           Store(One, ISTS) // clear interrupt status register at device X
           // which is mapped via an operation region
           Notify (\_SB.DEVX, 0x0) // insertion request
         }
         Case (42) { // interrupt 42
           Notify (\_SB.DEVX, 0x3) // ejection request
         }
         Case (43) { // interrupt 43
           Store(One, ISTS) // clear interrupt status register at device X
           // which is mapped via an operation region
           Notify (\_SB.DEVX, 0x2) // wake event
         }
       }
     } //End of Method
   } //End of GED1 Scope
   Device (\_SB.DEVX)
   {
     …
     Name(_PRW,Package()
     {
       Package(2){ // EventInfo
       \\_SB.GED1, // device reference
       0x2 // event (zero-based CRS index) = 2 (maps to interrupt 43)
     },
     0x03, // Can wake up from S3 state
     PWRA // PWRA must be ON for DEVX to wake system
     })
     …
   } //End of DEVX Scope


.. _ged-wake-events:

GED Wake Events
$$$$$$$$$$$$$$$$

An important use of the interrupt-signaled events is to implement device
wake events. Interrupt-based Wake Events are described in
Section 4.1.1.2. Note that the interrupt associated with that wake event
must be wake-capable per the Extended Interrupt resource descriptor
listed under the \_CRS object.

Consider the ASL example in the previous section, note that the
interrupts that map to the wake event for DEVX are wake-capable. The
components of the Interrupt-signaled ACPI event programming model
interact in the following way:

-  When a device asserts its wake signal and the interrupt has been
   enabled by the GED driver, the interrupt is asserted.

-  If the system is sleeping, this will cause the hardware, if possible,
   to transition the system into the S0 state.

-  Once the system is running, OSPM will dispatch the GED interrupt
   service routine.

-  The GED needs to determine which interrupt has been asserted and may
   perform a Notify command on the corresponding device object(s)
   that have asserted wake.

-  In turn OSPM will notify OSPM native driver(s) for each device that
   will wake its device to service it.

Wake events must be exclusively tied to a GED interrupt (for example,
one interrupt cannot be shared by multiple wake events) in order to
properly handle the semantics used by the system

Note that any ACPI platform may utilize GPIO-signaled and/or
Interrupts-signaled ACPI events (i.e. they are not limited to
Hardware-reduced ACPI platforms).

.. _managing-a-wake-event-using-device-_prw-objects-1:

Managing a Wake Event Using Device \_PRW Objects
################################################## 

A device's \_PRW object provides the zero-based bit index into the
general-purpose status register block to indicate which general-purpose
status bit from either GPE0_BLK or GPE1_BLK is used as the specific
device's wake mask. Although the hardware must maintain individual
device wake enable bits, the system can have multiple devices using the
same general-purpose event bit by using OEM-specific hardware to provide
second-level status and enable bits. In this case, the OEM AML code is
responsible for the second-level enable and status bits.

A device's \_PRW object provides the zero-based index into the \_AEI
object of a GPIO controller device or zero-based index into the \_CRS
object of a Generic Event Device (GED).

OSPM enables or disables the device wake function by enabling or
disabling its corresponding event and by executing its \_PSW control
method (which is used to take care of the second-level enables). When
the event is asserted, OSPM still executes the corresponding event
control method that determines which device wakes are asserted and
notifies the corresponding device objects. The native OS driver is then
notified that its device has asserted wake, for which the driver powers
on its device to service it.

If the system is in a sleeping state when the enabled event is asserted
the hardware will transition the system into the S0 state, if possible.
