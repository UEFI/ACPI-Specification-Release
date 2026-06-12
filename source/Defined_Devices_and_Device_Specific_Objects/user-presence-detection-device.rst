.. highlight:: none

.. _user-presence-detection-device:

User Presence Detection Device
-------------------------------

The following section illustrates the operation and definition of the
control method-based User Presence Detection (UPD) device.

The user presence detection device can optionally support power
management objects (e.g. \_PS0, \_PS3) to allow the OS to manage the
device's power consumption.

The Plug and Play ID of an ACPI control method user presence detection
device is ACPI000F.

.. list-table:: **User Presence Detection Device**
   :name: user-presence-detection-device-table
   :widths: auto

   *
     - **Object**
     - **Description**
   *
     - \_UPD
     - The current user presence detection reading. [Required]
   *
     - \_UPP
     - User presence detection polling frequency in tenths of seconds. [Optional]


.. _upd-user-presence-detect:

\_UPD (User Presence Detect)
#############################

This control method returns the user presence detection reading,
indicating whether or not the user is currently present from the
perspective of this sensor. Three states are currently defined for UPD
sensor readings: absent, present, and unknown, represented by the values
0x00, 0x01, and 0xFF respectively. The unknown state is used to convey
that the sensor is currently unable to determine user presence due to
some environmental or other transient factor. All other values are
reserved.

**Arguments:**

    None

**Return Value:**

    An Integer containing the user presence code:

        0x00 - Absent: A user is not currently detected by this sensor.

        0x01 - Present: A user is currently detected by this sensor.

        0xFF - Unknown: The sensor is currently unable to determine if a user is
        present or absent.


.. _upp-user-presence-polling:

\_UPP (User Presence Polling)
###############################

This optional object evaluates to a recommended polling frequency (in
tenths of seconds) for this user presence sensor. A value of zero - or
the absence of this object when other UPD objects are defined -
indicates that the OS does not need to poll the sensor in order to
detect meaningful changes in user presence (the hardware is capable of
generating asynchronous notifications).

**Arguments:**

    None

**Return Value:**

    An Integer containing the recommended polling frequency in tenths of
    seconds. A value of zero indicates that polling is not required.

The use of polling is allowed but strongly discouraged by this
specification. OEMs should design systems that asynchronously notify
OSPM whenever a meaningful change in user presence occurs--relieving the
OS of the overhead associated with polling.

This value is specified as tenths of seconds. For example, a value of 10
would be used to indicate a 1 second polling frequency. As this is a
recommended value, OSPM will consider other factors when determining the
actual polling frequency to use.


.. _user-presence-sensor-events:

User Presence Sensor Events
#############################

To communicate changes in user presence to OSPM, AML code should issue a
Notify(upd_device, 0x80) whenever a change in user presence has
occurred. The OS receives this notification and calls the \_UPD control
method to determine the current user presence status.

UPD notifications should be generated whenever a transition occurs
between one of the user presence states (absent, present, or unknown) -
but at a level of granularity that provides an appropriate response
without overly taxing the system with unnecessary interrupts.
