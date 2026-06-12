.. _wireless-power-controllers:

Wireless Power Controllers
------------------------------------

FCC regulations dictate reduced output power levels for wireless devices
in the presence of a human body. To get platform certifications and for
regulatory compliance, wireless devices put static transmit power limit
data in device memory (either EEPROM or flash) and apply it on a per
band/country basis. FCC regulations allow devices to dynamically reduce
Effective Isotropically Radiated Power (EIRP) when in close proximity to
a human body to mitigate its adverse effects.

On current platforms, a dedicated Specific Absorption Rate (SAR) sensor
for each wireless device is used for notifying the wireless device that
the system is in close proximity to a human body. This solution requires
multiple SAR sensors for systems that have multiple wireless devices,
and doesn't provide any mechanism for the wireless devices to
collaborate for better efficiency.

The idea is to create a well-defined Wireless Power Calibration ACPI
device with an ACPI event which can constitute the basis for notifying
the Operating System (OS) and all other wireless devices on a given
system. Wireless Power Calibration device event can be triggered from
any proximity sensor device or by wireless device to mitigate
interference from other wireless devices as well. The OS can then map
specific notifications to each wireless device to invoke specific
actions.

   1. Define Plug and play ID for Wireless Power Calibration device(ACPI0014)

      Wireless Power Calibration Device. This device can have a control method
      to sense proximity using platform defined sensor such as SAR, depth
      camera, touch device etc.

      Device can also have control method to broadcast other wireless device
      notifying the user proximity change or in band interference.

   2. Define a notification value for the device
   
      Notifying the Wireless Power Calibration device with specific ACPI notify event id will enable wireless device or platform drivers to notify if EIRP needs to be regulated.


.. list-table:: **Wireless Power Calibration**
   :name: wireless-power-calibration
   :widths: auto

   *
     - **Object**
     - **Description**
   *
     - \_WPC
     - Indicate the WPC device current operational state.[Required]
   *
     - \_WPP
     - Evaluate the WPC object and return the status of last operational state.[Optional]
	 

.. _wireless-power-calibration-device:

Wireless Power Calibration Device
##################################

The following sections illustrate the operation and definition of the
control method based Wireless Power Calibration Device (WPC).


.. _wireless-power-calibration-_wpc:

Wireless Power Calibration (_WPC)
##################################

The wireless power calibration can support the \_WPC methods per
participant device to calibrate power and notify the participant device
as the case me be. (i.e. Either direct proximity based power calibration
or notification for interference mitigation).

The \_WPC method of the WPC device functions as a notifier to the
participant wireless devices and indicates either the messaging is for
interference mitigation or direct power calibration.

**Return Value:**

   0x00 - Direct Proximity Power Control

   0x01 - Interference Mitigation Control

   0x02 - Operational Band Change Control

   0xFF - Reserved


.. _wireless-power-polling-_wpp:

Wireless Power Polling (_WPP)
#############################

This optional method evaluates the recommended polling frequency (in
tenths of seconds) for this Wireless Power Calibration device. A value
of zero - or the absence of this object when other WPC objects are
defined - indicates that the OS does not need to poll the WPC device in
order to detect meaningful changes in Wireless power calibration (the
hardware is capable of generating asynchronous notifications).

**Argument:**

   None

**Return:**

   An Integer containing the recommended polling frequency in tenths of seconds. A value of zero indicates that polling is not required.

.. <end of file>