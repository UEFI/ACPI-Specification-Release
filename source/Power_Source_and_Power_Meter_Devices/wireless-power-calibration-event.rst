.. _wireless-power-calibration-event:

Wireless Power Calibration Event
---------------------------------

To communicate the changes in wireless power transmission or
interference mitigation to the OSPM. AML code should issue a Notify
(wpc_device, 0xXX) whenever a change in power calibration or
interference mitigation is required to happen. The OS receives this
notification and may call the \_WPD control method to determine the
notification action associated with it. Event generated may contain the
information related to associate action that recipient devices need to
take.

WPD notification should occur whenever a change in power transmission
needed either as a result of human proximity or interference mitigation.
The granularity of the interference mitigation and power transmission
can be address as per the operational device characteristics.

The WPC notification for interference mitigation will generate pairwise
event among participant devices or multicast is if the interference is
observed in all the bands of operations involving the wireless devices.


.. list-table:: **Wireless Power Control Notification Values**
   :name: wireless-power-control-notification-values
   :widths: auto

   *
     - **Hex Value**
     - **Description**
   *
     - 0x80
     - Proximity based power calibration
   *
     - 0x81
     - Interference mitigation between Wifi (802.11) and Bluetooth devices
   *
     - 0x82-85
     - Reserved for Wifi/BT interference mitigation for later use
   *
     - 0x86
     - Interference mitigation between Wifi (802.11) and LTE/3GPP bands
   *
     - 0x87-90
     - Reserved for Wifi/LTE/3GPP interference mitigation for later use
   *
     - 0x91
     - Interference mitigation between Bluetooth and LTE/3GPP devices
   *
     - 0x92-0x95
     - Reserved for Bluetooth and LTE/3GPP interference mitigation for later use
	 
.. <end of file>