.. _device-insertion-removal-and-status-objects:

Device Insertion, Removal, and Status Objects
-----------------------------------------------

The objects defined in this section provide mechanisms for handling
dynamic insertion and removal of devices and for determining device and
notification processing status.

Device insertion and removal objects are also used for docking and
undocking mobile platforms to and from a peripheral expansion dock.
These objects give information about whether or not devices are present,
which devices are physically in the same device (independent of which
bus the devices live on), and methods for controlling ejection or
interlock mechanisms.

The system is more stable when removable devices have a
software-controlled, VCR-style ejection mechanism instead of a
"surprise-style" ejection mechanism. In this system, the eject button
for a device does not immediately remove the device, but simply signals
the operating system. OSPM then shuts down the device, closes open
files, unloads the driver, and sends a command to the hardware to eject
the device.

#. If the device is physically inserted while the system is in
   the working state (in other words, hot insertion), the hardware
   generates a general-purpose event.

#. The control method servicing the event uses the Notify(device,0)
   command to inform OSPM of the bus that the new device is on or the
   device object for the new device. If the Notify command points to the
   device object for the new device, the control method must have
   changed the device's status returned by \_STA to indicate that the
   device is now present. The performance of this process can be
   optimized by having the object of the Notify as close as possible, in
   the namespace hierarchy, to where the new device resides. The Notify command can also be used from the _WAK control method (for more information about _WAK, see Section 7.4.5 "\_WAK (System Wake)") to indicate device changes that may have occurred while the system was sleeping. For more information about the Notify command, see Section 5.6.3 "Device Object Notification."
   
   .. TODO: fix links in paragraph above. 

#. OSPM uses the identification and configuration objects to identify,
   configure, and load a device driver for the new device and any
   devices found below the device in the hierarchy.

#. If the device has a \_LCK control method, OSPM may later run this
   control method to lock the device.

The new device referred to in step 2 need not be a single device, but
could be a whole tree of devices. For example, it could point to the
PCI-PCI bridge docking connector. OSPM will then load and configure all
devices it found below that bridge. The control method can also point to
several different devices in the hierarchy if the new devices do not all
live under the same bus. (in other words, more than one bus goes through
the connector).

For removing devices, ACPI supports both hot removal (system is in the
S0 state), and warm removal (system is in a sleep state: S1-S4). This is
done using the \_EJx control methods. Devices that can be ejected
include an \_EJx control method for each sleeping state the device
supports (a maximum of 2 \_EJx objects can be listed). For example, hot
removal devices would supply an \_EJ0; warm removal devices would use
one of \_EJ1-EJ4. These control methods are used to signal the hardware
when an eject is to occur.

The sequence of events for dynamically removing a device goes as
follows:

#. The eject button is pressed and generates a general-purpose event. (If the system was in a sleeping state, it should wake the system).
#. The control method for the event uses the Notify(device, 3) command
   to inform OSPM which specific device the user has requested to eject.
   Notify does not need to be called for every device that may be
   ejected, but for the top-level device. Any child devices in the
   hierarchy or any ejection-dependent devices on this device (as
   described by \_EJD, below) are automatically removed.
#. The OS shuts down and unloads devices that will be removed.
#. If the device has a \_LCK control method, OSPM runs this control
   method to unlock the device.
#. The OS looks to see what \_EJx control methods are present for the
   device. If the removal event will cause the system to switch to
   battery power (in other words, an undock) and the battery is low,
   dead, or not present, OSPM uses the lowest supported sleep state
   \_EJx listed; otherwise it uses the highest state \_EJx. Having made
   this decision, OSPM runs the appropriate \_EJx control method to
   prepare the hardware for eject.
#. Warm removal requires that the system be put in a sleep state. If the
   removal will be a warm removal, OSPM puts the system in the
   appropriate Sx state. If the removal will be a hot removal, OSPM
   skips to step 8, below.
#. For warm removal, the system is put in a sleep state. Hardware then
   uses any motors, and so on, to eject the device. Immediately after
   ejection, the hardware transitions the system to S0. If the system
   was sleeping when the eject notification came in, the OS returns the
   system to a sleeping state consistent with the user's wake settings.
#. OSPM calls \_STA to determine if the eject successfully occurred. (In
   this case, control methods do not need to use the Notify(device,3)
   command to tell OSPM of the change in \_STA) If there were any
   mechanical failures, \_STA returns 3: device present and not
   functioning, and OSPM informs the user of the problem.

.. NOTE:: This mechanism is the same for removing a single device and for removing several devices, as in an undock.

ACPI does not disallow surprise-style removal of devices; however, this
type of removal is not recommended because system and data integrity
cannot be guaranteed when a surprise-style removal occurs. Because the
OS is not informed, its device drivers cannot save data buffers and it
cannot stop accesses to the device before the device is removed. To
handle surprise-style removal, a general-purpose event must be raised.
Its associated control method must use the Notify command to indicate
which bus the device was removed from.

The device insertion and removal objects are listed in the table below.

.. list-table:: **Device Insertion, Removal, and Status Objects**
   :widths: 10 90

   * - **Object**
     - **Description**
   * - \_EDL
     - Object that evaluates to a package of namespace references of device objects that depend on the device containing \_EDL.
   * - \_EJD
     - Object that evaluates to the name of a device object on which a device depends. Whenever the named device is ejected, the dependent device must receive an ejection notification.
   * - \_EJx
     - Control method that ejects a device.
   * - \_LCK
     - Control method that locks or unlocks a device.
   * - \_OST
     - Control method invoked by OSPM to convey processing status to the platform.
   * - \_RMV
     - Object that indicates that the given device is removable.
   * - \_STA
     - Control method that returns a device's status.


.. _edl-eject-device-list:

\_EDL (Eject Device List)
##########################

This object evaluates to a package of namespace references containing
the names of device objects that depend on the device under which the
\_EDL object is declared. This is primarily used to support docking
stations. Before the device under which the \_EDL object is declared may
be ejected, OSPM prepares the devices listed in the \_EDL object for
physical removal.

**Arguments:**

   None

**Return Value:**

   A variable-length **Package** containing a list of namespace references

Before OSPM ejects a device via the device's \_EJx methods, all
dependent devices listed in the package returned by \_EDL are prepared
for removal. Notice that \_EJx methods under the dependent devices are
not executed.

When describing a platform that includes a docking station, an \_EDL
object is declared under the docking station device. For example, if a
mobile system can attach to two different types of docking stations,
\_EDL is declared under both docking station devices and evaluates to
the packaged list of devices that must be ejected when the system is
ejected from the docking station.

An ACPI-compliant OS evaluates the \_EDL method just prior to ejecting
the device.


.. _ejd-ejection-dependent-device:

\_EJD (Ejection Dependent Device)
###################################

This object is used to specify the name of a device on which the device,
under which this object is declared, is dependent. This object is
primarily used to support docking stations. Before the device indicated
by \_EJD is ejected, OSPM will prepare the dependent device (in other
words, the device under which this object is declared) for removal.

**Arguments:**

   None

**Return Value:**

   A **String** containing the device name

\_EJD is evaluated once when the ACPI table loads. The EJx methods of
the device indicated by \_EJD will be used to eject all the dependent
devices. A device's dependents will be ejected when the device itself is
ejected.

.. NOTE:: OSPM will not execute a dependent device's \_EJx methods when the device indicated by \_EJD is ejected.

When describing a platform that includes a docking station, usually more
than one \_EJD object will be needed. For example, if a dock attaches
both a PCI device and an ACPI-configured device to a mobile system, then
both the PCI device description package and the ACPI-configured device
description package must include an \_EJD object that evaluates to the
name of the docking station (the name specified in an \_ADR or \_HID
object in the docking station's description package). Thus, when the
docking connector signals an eject request, OSPM first attempts to
disable and unload the drivers for both the PCI and ACPI configured
devices.

.. NOTE:: An ACPI 1.0 OS evaluates the \_EJD methods only once during the table load process. This greatly restricts a table designer's freedom to describe dynamic dependencies such as those created in scenarios with multiple docking stations. This restriction is illustrated in the example below; the \_EJD information supplied via and ACPI 1.0-compatible namespace omits the IDE2 device from DOCK2's list of  ejection dependencies. Starting in ACPI 2.0, OSPM is presented with a more in-depth view of the ejection dependencies in a system by use of  the \_EDL methods.

.. TODO: does the Example below need a link?

**Example**

An example use of \_EJD and \_EDL is as follows:

.. Code-block::

   Scope(\_SB.PCI0) {
      Device(DOCK1) {                                 // Pass through dock - DOCK1
         Name(_ADR, ...)
         Method(_EJ0, 0) {...}
         Method(_DCK, 1) {...}
         Name(_BDN, ...)
         Method(_STA, 0) {0xF}
         Name(_EDL, Package( ) {                      // DOCK1 has two dependent devices - IDE2 and CB2
         \\_SB.PCI0.IDE2,
         \\_SB.PCI0.CB2})
      }
      Device(DOCK2) {                                 // Pass through dock - DOCK2
         Name(_ADR, ...)
         Method(_EJ0, 0) {...}
         Method(_DCK, 1) {...}
         Name(_BDN, ...)
         Method(_STA, 0) {0x0}
         Name(_EDL, Package( ) {                      // DOCK2 has one dependent device - IDE2
         \\_SB.PCI0.IDE2})
      }
      Device(IDE1) {                                  // IDE Drive1 not dependent on the dock
         Name(_ADR, ...)
      }
      Device(IDE2) {                                  // IDE Drive2
         Name(_ADR, ...)
         Name(_EJD,"\\_SB.PCI0.DOCK1")                // Dependent on DOCK1
      }
      Device(CB2) {                                   // CardBus Controller
         Name(_ADR, ...)
         Name(_EJD,"\\_SB.PCI0.DOCK1")                // Dependent on DOCK1
      }
   }                                                  // end \\_SB.PCIO


.. _ejx-eject:

\_EJx (Eject)
###############

These control methods are optional and are supplied for devices that
support a software-controlled VCR-style ejection mechanism or that
require an action be performed such as isolation of power/data lines
before the device can be removed from the system. To support warm
(system is in a sleep state) and hot (system is in S0) removal, an \_EJx
control method is listed for each sleep state from which the device
supports removal, where x is the sleeping state supported. For example,
\_EJ0 indicates the device supports hot removal; \_EJ1-EJ4 indicate the
device supports warm removal.

**Arguments: (1)**

   Arg0 - An Integer containing a device ejection control

   0 - Cancel a mark for ejection request (EJ0 will never be called with this value)
  
   1 - Hot eject or mark for ejection

**Return Value:**

   None

For hot removal, the device must be immediately ejected when OSPM calls
the \_EJ0 control method. The \_EJ0 control method does not return until
ejection is complete. After calling \_EJ0, OSPM verifies the device no
longer exists to determine if the eject succeeded. For \_HID devices,
OSPM evaluates the \_STA method. For \_ADR devices, OSPM checks with the
bus driver for that device.

For warm removal, the \_EJ1-_EJ4 control methods do not cause the device
to be immediately ejected. Instead, they set proprietary registers to
prepare the hardware to eject when the system goes into the given sleep
state. The hardware ejects the device only after OSPM has put the system
in a sleep state by writing to the SLP_EN register. After the system
resumes, OSPM calls \_STA to determine if the eject succeeded.

A device object may have multiple \_EJx control methods. First, it lists
an EJx control method for the preferred sleeping state to eject the
device. Optionally, the device may list an EJ4 control method to be used
when the system has no power (for example, no battery) after the eject.
For example, a hot-docking notebook might list \_EJ0 and \_EJ4.


.. _lck-lock:

\_LCK (Lock)
##############

This control method is optional and is required only for a device that
supports a software-controlled locking mechanism. When the OS invokes
this control method, the associated device is to be locked or unlocked
based upon the value of the argument that is passed. On a lock request,
the control method must not complete until the device is completely
locked.

**Arguments:**

   Arg0 - An Integer containing a device lock control

   0 - Unlock the device

   1 - Lock the device

**Return Value:**

   None

When describing a platform, devices use either a \_LCK control method or
an \_EJx control method for a device.


.. _ost-ospm-status-indication:

\_OST (OSPM Status Indication)
################################

This object is an optional control method that is invoked by OSPM to
indicate processing status to the platform. During device ejection,
device hot add, Error Disconnect Recover, or other event processing,
OSPM may need to perform specific handshaking with the platform. OSPM
may also need to indicate to the platform its inability to complete a
requested operation; for example, when a user presses an ejection button
for a device that is currently in use or is otherwise currently
incapable of being ejected. In this case, the processing of the ACPI
**Eject Request** notification by OSPM fails. OSPM may indicate this failure
to the platform through the invocation of the \_OST control method. As a
result of the status notification indicating ejection failure, the
platform may take certain action including reissuing the notification or
perhaps turning on an appropriate indicator light to signal the failure
to the user.

**Arguments: (3)**

   Arg0 - An **Integer** containing the source event

   Arg1 - An **Integer** containing the status code

   Arg2 - A **Buffer** containing status information

**Return Value:**

   None

**Argument Information:**

Arg0 - source_event: DWordConst

If the value of *source_event* is <= 0xFF, this argument is the ACPI
notification value whose processing generated the status indication.
This is the value that was passed into the **Notify** operator.

If the value of source_event is 0x100 or greater then the OSPM status
indication is a result of an OSPM action as indicated in :ref:`ost-source-event-codes`. For example, a value
of 0x103 will be passed into \_OST for this argument upon the failure of
a user interface invoked device ejection.

If OSPM is unable to identify the originating notification value, OSPM
invokes \_OST with a value that contains all bits set (ones) for this
parameter.

Arg1 – Status Code: DWordConst. OSPM indicates a notification value specific status. See Table 6-207, Table 6-208, and Table 6-210 for status code descriptions.

.. note: add links above. 

Arg2 - A buffer containing detailed OSPM-specific information about the
status indication. This argument may be null.

.. list-table:: OST Source Event Codes
   :name: ost-source-event-codes
   :widths: 15 85

   * - **Source Event Code**
     - **Description**
   * - 0-0xFF
     - Reserved for Notification Values
   * - 0x100
     - Operation System Shutdown Processing
   * - 0x101-0x102
     - *Reserved*
   * - 0x103
     - Ejection Processing
   * - 0x104-0x1FF
     - *Reserved*
   * - 0x200
     - Insertion Processing
   * - 0x201-0xFFFFFFFF
     - *Reserved*

.. list-table:: General Processing Status Codes
   :name: general-processing-status-codes
   :widths: 15 85

   * - **Status Code**
     - **Description**
   * - 0
     - Success
   * - 1
     - Non-specific failure
   * - 2
     - Unrecognized Notify Code
   * - 3-0x7F
     - *Reserved*
   * - 0x80-0xFFFFFFFF
     - Notification value specific status codes

.. list-table:: Operating System Shutdown Processing (Source Events : 0x100) Status Codes
   :name: operating-system-shutdown-processing
   :widths: 15 85

   * - **Status Code**
     - **Description**
   * - 0x80
     - OS Shutdown Request denied
   * - 0x81
     - OS Shutdown in progress
   * - 0x82
     - OS Shutdown completed
   * - 0x83
     - OS Graceful Shutdown not supported
   * - 0x84-0xFFFFFFFF
     - *Reserved*


.. _processing-sequence-for-graceful-shutdown-request:

Processing Sequence for Graceful Shutdown Request:
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

Following receipt of the Graceful Shutdown Request (see :ref:`system-bus-notification-values`,
value 0x81) the OS will be responsible for responding with one of the
following status codes:

.. TODO: link in above paragraph not working

-  0x80 (OS Shutdown Request denied) - This value will be sent if the OS
   is not capable of performing a graceful shutdown.
-  0x81 (OS Shutdown in progress) - The OS has initiated the graceful
   shutdown procedure.
-  0x83 (OS Graceful Shutdown not supported) - The OS does not support
   the Graceful Shutdown Request.

If the OS does initiate a graceful shutdown it should continue to
generate the "OS Shutdown in progress" message (_OST source event 0x100
status code 0x81) every 10 seconds. This functions as a heartbeat so
that the service which requested the graceful shutdown knows that the
request is currently being processed. The platform should assume that
the OS shutdown is not proceeding if it does not receive the "OS
Shutdown in progress" message for 60 seconds.

When the graceful shutdown procedure has completed the OSPM will send
the "OS Shutdown completed" message and then transition the platform to
the G2 "soft-off" power state.

.. list-table:: Ejection Request / Ejection Processing (Source Events: 0x03 and 0x103) Status Codes
   :name: ejection-request-ejection-processing
   :widths: 15 85

   * - **Status Code**
     - **Description**
   * - 0x80
     - Device ejection not supported by OSPM
   * - 0x81
     - Device in use by application
   * - 0x82
     - Device Busy
   * - 0x83
     - Ejection dependency is busy or not supported for ejection by OSPM
   * - 0x84
     - Ejection is in progress (pending)
   * - 0x85-0xFFFFFFFF
     - *Reserved*

.. list-table:: Insertion Processing (Source Event: 0x200) Status Codes
   :name: insertion-processing
   :widths: 15 85

   * - **Status Code**
     - **Description**
   * - 0x80
     - Device insertion in progress (pending)
   * - 0x81
     - Device driver load failure
   * - 0x82
     - Device insertion not supported by OSPM
   * - 0x83-0x8F
     - *Reserved*
   * - 0x90-0x9F
     - Insertion failure - Resources Unavailable as described by the following bit encodings:  Bit [3] Bus or Segment Numbers  Bit [2] Interrupts  Bit [1] I/O  Bit [0] Memory
   * - 0xA0-0xFFFFFFFF
     - *Reserved*

It is possible for the platform to issue multiple notifications to OSPM
and for OSPM to process the notifications asynchronously. As such, OSPM
may invoke \_OST for notifications independent of the order the
notification are conveyed by the platform or by software to OSPM.

The figure below provides and example event flow of device ejection on a
platform employing the \_OST object.

.. figure:: Device_Configuration-7.png
   :name: device-ejection-flow-example-using-_ost

   **Device Ejection Flow Example Using \_OST**

.. NOTE:: To maintain compatibility with OSPM implementations of previous revisions of the ACPI specification, the platform must not rely on OSPM's evaluation of the \_OST object for proper platform operation.


**Example ASL for \_OST usage:**

.. Code-block::

   External (\_SB.PCI4, DeviceObj)
   Scope(\_SB.PCI4) {
      OperationRegion(LED1, SystemIO, 0x10C0, 0x20)
      Field(LED1, AnyAcc, NoLock, Preserve)
      {                                                  // LED controls
         S0LE, 1,                                        // Slot 0 Ejection Progress LED
         S0LF, 1,                                        // Slot 0 Ejection Failure LED
         S1LE, 1,                                        // Slot 1 Ejection Progress LED
         S1LF, 1,                                        // Slot 1 Ejection Failure LED
         S2LE, 1,                                        // Slot 2 Ejection Progress LED
         S2LF, 1,                                        // Slot 2 Ejection Failure LED
         S3LE, 1,                                        // Slot 3 Ejection Progress LED
         S3LF, 1                                         // Slot 3 Ejection Failure LED
      }
      Device(SLT3) { // hot plug device
         Name(_ADR, 0x000C0003)
         Method(_OST, 3, Serialized) { // OS calls \_OST with notify code 3 or 0x103
                                                         // and status codes 0x80-0x83
                                                         // to indicate a hot remove request failure.
                                                         // to indicate a hot remove request failure.
                                                         // Status code 0x84 indicates an ejection
                                                         // request pending.
            If(LEqual(Arg0,Ones)) // Unspecified event
            {
                                                         // Perform generic event processing here
            }
            Switch(And(Arg0,0xFF)) // Mask to retain low byte
            {
               Case(0x03) // Ejection request
               {
                  Switch(Arg1)
                  {
                     Case(Package(){0x80, 0x81, 0x82, 0x83})
                     {                                   // Ejection Failure for some reason
                        Store(Zero, ^^S3LE)              // Turn off Ejection Progress LED
                        Store(One, ^^S3LF)               // Turn on Ejection Failure LED
                     }
                     Case(0x84)                          // Eject request pending
                     {
                        Store(One, ^^S3LE)               // Turn on Ejection Request LED
                        Store(Zero, ^^S3LF)              // Turn off Ejection Failure LED
                     }
                  }
               }
            }
         }                                               // end \_OST
         Method(_EJ0, 1) // Successful ejection sequence
         {
            Store(Zero, ^^S3LE) // Turn off Ejection Progress LED
         }
      }                                                  // end SLT3
   }                                                     // end scope \\_SB.PCI4
   Scope (\_GPE)
   {
      Method(_E13)
      {
         Store(One, \\_SB.PCI4.S3LE)                     // Turn on ejection request LED
         Notify(\_SB.PCI4.SLT3, 3)                       // Ejection request driven from GPE13
      }
   }


.. _processing-sequence-for-error-disconnect-recover:

Processing Sequence for Error Disconnect Recover
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

If the OS attempts recovery operation following the receipt of the Error
Disconnect Recover Request (see :ref:`ipmi-status-codes` , value 0x0F) the
OS will be responsible for invoking \_OST with one of the following
status codes in the lower word of Arg1:

-  0x80 (Success) -This value will be sent if the OS successfully
   recovers all the child devices affected by Error Disconnect Recover,
   reconfigures then and brings them back to functional state. All child
   devices are accessible at the time \_OST is evaluated.
-  0x81 (Not recovered) - The OS did not successfully recover one or
   more child devices that were affected by Error Disconnect Recover.
   Access to the child devices affected by Error Disconnect Recover may
   be unreliable.

The upper word of Arg1 can be used to communicate bus-specific status
information.


.. _rmv-remove:

\_RMV (Remove)
#################

The optional \_RMV object indicates to OSPM whether the device can be
removed while the system is in the working state and does not require
any ACPI system firmware actions to be performed for the device to be
safely removed from the system (in other words, any device that only
supports surprise-style removal). Any such removable device that does
not have \_LCK or \_EJx control methods must have an \_RMV object. This
allows OSPM to indicate to the user that the device can be removed and
to provide a way for shutting down the device before removing it. OSPM
will transition the device into D3 before telling the user it is safe to
remove the device.

This method is reevaluated after a device-check notification.

**Arguments:**

   None

**Return Value:**

   An Integer containing the device removal status::

     0 - The device cannot be removed
     1 - The device can be removed

.. NOTE:: Operating Systems implementing ACPI 1.0 interpret the presence of this object to mean that the device is removable.


.. _device-configuration-status:

\_STA (Status)
###############

This object returns the current status of a device, which can be one of
the following: enabled, disabled, or removed.

OSPM evaluates the \_STA object before it evaluates a device \_INI
method. The return values of the Present and Functioning bits determines
whether \_INI should be evaluated and whether children of the device
should be enumerated and initialized. See :ref:`ini-init` .

If a device object describes a device that is not on an enumerable bus
and the device object does not have an \_STA object, then OSPM assumes
that the device is present, enabled, shown in the UI, and functioning.

This method must not reference any operation regions that have not been
declared available by a \_REG method.

**Arguments:**

   None

**Return Value:**

   An **Integer** containing a device status bitmap::

      Bit [0] - Set if the device is present.
      Bit [1] - Set if the device is enabled and decoding its resources.
      Bit [2] - Set if the device should be shown in the UI.
      Bit [3] - Set if the device is functioning properly (cleared if device failed its diagnostics).
      Bit [4] - Set if the battery is present.
      Bits [31:5] - Reserved (must be cleared).

**Return Value Information**

If bit [0] is cleared, then bit 1 must also be cleared (in other words,
a device that is not present cannot be enabled).

A device can only decode its hardware resources if both bits 0 and 1 are
set. If the device is not present (bit [0] cleared) or not enabled (bit
[1] cleared), then the device must not decode its resources.

If a device is present in the machine, but should not be displayed in
OSPM user interface, bit 2 is cleared. For example, a notebook could
have joystick hardware (thus it is present and decoding its resources),
but the connector for plugging in the joystick requires a port
replicator. If the port replicator is not plugged in, the joystick
should not appear in the UI, so bit [2] is cleared.

\_STA may return bit 0 clear (not present) with bit [3] set (device is
functional). This case is used to indicate a valid device for which no
device driver should be loaded (for example, a bridge device.) Children
of this device may be present and valid. OSPM should continue
enumeration below a device whose \_STA returns this bit combination.

Bit [4] of \_STA applies only to the Control Method Battery Device
(PNP0C0A). For all other devices, OSPM must ignore this bit.

If a device object (including the processor object) does not have an
\_STA object, then OSPM assumes that all of the above bits are set
(i.e., the device is present, enabled, shown in the UI, and
functioning).
