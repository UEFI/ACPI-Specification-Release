.. highlight:: none

.. _control-method-batteries:

Control Method Batteries
-------------------------

The following section illustrates the operation and definition of the
Control Method Battery.

.. _battery-events:

Battery Events
#############################

The AML code handling an SCI for a battery event notifies the system of
which battery's status may have changed. The OS uses the \_BST control
method to determine the current status of the batteries and what action,
if any, should be taken (for more information about the \_BST control
method, see :ref:`battery-control-methods` ). The typical action is to notify applications
monitoring the battery status to provide the user with an up-to-date
display of the system battery state. But in some cases, the action may
involve generating an alert or even forcing a system into a sleeping
state. In any case, any changes in battery status should generate an SCI
in a timely manner to keep the system power state UI consistent with the
actual state of the system battery (or batteries).

Unlike most other devices, when a battery is inserted or removed from
the system, the device itself (the battery bay) is still considered to
be present in the system. For most systems, the \_STA for this device
will always return a value with bits 0-3 set and will toggle bit 4 to
indicate the actual presence of a battery (see :numref:`sta-power-resource-status` ). When
this insertion or removal occurs, the AML code handler for this event
should issue a Notify(battery_device, 0x81) to indicate that the static
battery information has changed. For systems that have battery slots in
a docking station or batteries that cannot be surprise-removed, it may
be beneficial or necessary to indicate that the entire device has been
removed. In this case, the standard methods and notifications described
in :ref:`device-insertion-removal-and-status-objects` should be used.

When the present state of the battery has changed or when the trip point
set by the \_BTP control method is reached or crossed, the hardware will
assert a general purpose event. The AML code handler for this event
issues a Notify(battery_device, 0x80) on the battery device. This
notification is also sent when the Status Flags returned from \_BMD
change.

In the case where the remaining battery capacity becomes critically low,
the AML code handler issues a Notify(battery_device, 0x80) and reports
the battery critical flag in the \_BST object. The OS performs an
emergency shutdown. For a full description of the critical battery
state, see :ref:`low-battery-levels`.

Sometimes the value to be returned from \_BST or \_BIF will be
temporarily unknown. In this case, the method may return the value
0xFFFFFFFF as a placeholder. When the value becomes known, the
appropriate notification (0x80 for \_BST or 0x81 for BIF) should be
issued, in like manner to any other change in the data returned by these
methods. This will cause OSPM to re-evaluate the method--obtaining the
correct data value.

When one or more of the status flags returned by the \_BMD control
method change, AML code issues a Notify(battery_device, 0x82) on the
battery device unless this change occurs during a call to \_BMC and the
value of the status flags in \_BMD match the value passed in to \_BMC.
If the value of the status bits cannot be set to reflect the action
requested by the executing \_BMC, the AML code will issue this
notification. For example, calling \_BMC with bit 0 set to initiate a
calibration cycle while AC power is not available will cause AML to
issue a Notify(battery_device, 0x82).


.. _battery-control-methods:

Battery Control Methods
#########################

The Control Method Battery is a battery with an AML code interface
between the battery and the host PC. The battery interface is completely
accessed by AML code control methods, allowing the OEM to use any type
of battery and any kind of communication interface supported by ACPI.
OSPM requires accurate battery data to perform optimal power management
policy and to provide the end user with a meaningful estimation of
remaining battery life. As such, control methods that return battery
information should calculate this information rather than return hard
coded data.

A Control Method Battery is described as a device object. Each device
object supporting the Control Method Battery interface contains the
following additional control methods. When there are two or more
batteries in the system, each battery will have an independent device
object in the namespace.


.. list-table:: **Battery Control Methods**
   :name: battery-control-methods-table
   :widths: 15 85

   *
     - **Object**
     - **Description**
   *
     - \_BIF
     - Returns static information about a battery (in other words, model number, serial number, design voltage, and so on).
   *
     - \_BIX
     - Returns extended static information about a battery (in other words, model number, serial number, design voltage, and so on).
   *
     - \_OSC
     - OSPM Capabilities conveyance for batteries.
   *
     - \_BMA
     - Sets the averaging interval of the battery capacity measurement, in milliseconds.
   *
     - \_BMS
     - Sets the sampling time of the battery capacity measurement, in milliseconds.
   *
     - \_BST
     - Returns the current battery status (in other words, dynamic information about the battery, such as whether the battery is currently charging or discharging, an estimate of the remaining battery capacity, and so on).
   *
     - \_BTH
     - Communicates battery thermal throttle limit set by battery thermal zone.
   *
     - \_BTP
     - Sets the Battery Trip point, which generates an SCI when batterycapacity reaches the specified point.
   *
     - \_PCL
     - List of pointers to the device objects representing devices powered by the battery.
   *
     - \_STA
     - Returns general status of the battery (for a description of the \_STA control method, see :numref:`sta-device-status`.
   *
     - \_BTM
     - Returns battery estimated runtime at the present average rate of drain, or the runtime at a specified rate.
   *
     - \_BCT
     - Returns battery estimated charging time.
   *
     - \_BMD
     - Returns battery information related to battery recalibration and charging control.
   *
     - \_BMC
     - Control calibration and charging.


A Control Method Battery device declaration in the ACPI namespace
requires the \_GLK object if potentially contentious accesses to device
resources are performed by non-OS code. See :ref:`glk-global-lock`  for details about the \_GLK object.


.. _bif-battery-information:

\_BIF (Battery Information)
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

This object returns the static portion of the Control Method Battery
information. This information remains constant until the battery is
changed. This object is deprecated in ACPI 4.0. The \_BIX object
provides expanded battery information and includes all of the
information provide by \_BIF. See :ref:`bix-battery-information-extended` ).

**Arguments:**

None

**Return Value:**

A Package containing the battery information as described below.


.. _return-value-information:

**Return Value Information:**

\_BIF returns a package in the format shown below::

      Package {
         Power Unit                       // Integer (DWORD)
         Design Capacity                  // Integer (DWORD)
         Last Full Charge Capacity        // Integer (DWORD)
         Battery Technology               // Integer (DWORD)
         Design Voltage                   // Integer (DWORD)
         Design Capacity of Warning       // Integer (DWORD)
         Design Capacity of Low           // Integer (DWORD)
         Battery Capacity Granularity 1   // Integer (DWORD)
         Battery Capacity Granularity 2   // Integer (DWORD)
         Model Number                     // String (ASCIIZ)
         Serial Number                    // String (ASCIIZ)
         Battery Type                     // String (ASCIIZ)
         OEM Information                  // String (ASCIIZ)
      }


.. list-table:: **BIF Return Package Values**
   :name: bif-return-package-values
   :class: longtable
   :widths: 20 20 60

   *
     - **Field**
     - **Format**
     - **Description**
   *
     - Power Unit
     - Integer (DWORD)
     - | Indicates the units used by the battery to report its capacity and charge/discharge rate information to the OS.  
       | 0x00000000 - Capacity information is reported in [mWh] and charge/discharge rate information in [mW].
       | 0x00000001 - Capacity information is reported in [mAh] and charge/discharge rate information in [mA].
   *
     - Design Capacity
     - Integer (DWORD)
     - | Battery's design capacity. Design Capacity is the nominal capacity of a new battery. The Design Capacity value is expressed as power [mWh] or current [mAh] depending on the Power Unit value.
       | 0x000000000 - 0x7FFFFFFF (in [mWh] or [mAh] )
       | 0xFFFFFFFF - Unknown design capacity
   *
     - Last Full Charge Capacity
     - Integer (DWORD)
     - | Predicted battery capacity when fully charged. The Last Full Charge Capacity value is expressed as power (mWh) or current (mAh) depending on the Power Unit value.
       | 0x000000000h - 0x7FFFFFFF (in [mWh] or [mAh] )
       | 0xFFFFFFFF - Unknown last full charge capacity
   *
     - Battery Technology
     - Integer (DWORD)
     - | 0x00000000 - Primary (for example, non-rechargeable)
       | 0x00000001 - Secondary (for example, rechargeable)
   *
     - Design Voltage
     - Integer (DWORD)
     - | Nominal voltage of a new battery.
       | 0x000000000 - 0x7FFFFFFF in [mV]
       | 0xFFFFFFFF - Unknown design voltage
   *
     - Design capacity of Warning
     - Integer (DWORD)
     - | OEM-designed battery warning capacity. See :ref:`low-battery-levels`
       | 0x000000000 - 0x7FFFFFFF in [mWh] or [mAh]
   *
     - Design Capacity of Low
     - Integer (DWORD)
     - | OEM-designed low battery capacity. See :ref:`low-battery-levels`
       | 0x000000000 - 0x7FFFFFFF in [mWh] or [mAh]
   *
     - Battery Capacity Granularity 1
     - Integer (DWORD)
     - Battery capacity granularity between low and warning in [mAh] or [mWh]. That is, this is the smallest increment in capacity that the battery is capable of measuring. See note below for more details
   *
     - Battery Capacity Granularity 2
     - Integer (DWORD)
     - Battery capacity granularity between warning and Full in [mAh] or [mWh]. That is, this is the smallest increment in capacity that the battery is capable of measuring. This may be a different value than Battery Capacity Granularity 1 to accommodate systems where the granularity accuracy may change depending on the battery level. See note below for more details.
   *
     - Model Number
     - String (ASCIIZ)
     - OEM-specific Control Method Battery model number
   *
     - Serial Number
     - String (ASCIIZ)
     - OEM-specific Control Method Battery serial number
   *
     - Battery Type
     - String (ASCIIZ)
     - The OEM-specific Control Method Battery type
   *
     - OEM Information
     - String (ASCIIZ)
     - OEM-specific information for the battery that the UI uses to display the OEM information about the Battery. If the OEM does not support this information, this field should contain a NULL string.


Additional Notes: 

* A secondary-type battery should report the corresponding capacity (except for Unknown). 
* On a multiple-battery system, all batteries in the system should return the same granularity. 
* Operating systems prefer these control methods to report data in terms of power (watts). 
* On a multiple-battery system, all batteries in the system must use the same power unit. 
* The definition of battery capacity granularity has been clarified. For OSPM to determine if systems support the clarified definition of battery capacity granularity, OSPM may evaluate an \_OSC method at
* the battery scope to indicate support for this capability, and for the platform to indicate if it supports these extended capabilities. 


.. _bix-battery-information-extended:

\_BIX (Battery Information Extended)
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

The \_BIX object returns the static portion of the Control Method
Battery information. This information remains constant until the battery
is changed. The \_BIX object returns all information available via the
\_BIF object plus additional battery information. The \_BIF object is
deprecated in lieu of \_BIX in ACPI 4.0.

**Arguments:**

None

**Return Value:**

A Package containing the battery information as described below

**Return Value Information:**

\_BIX returns a package in the format below.

.. Code-block::

   Package {
      // ASCIIZ is ASCII character string terminated with a 0x00.
      Revision                            //Integer
      Power Unit                          //Integer (DWORD)
      Design Capacity                     //Integer (DWORD)
      Last Full Charge Capacity           //Integer (DWORD)
      Battery Technology                  //Integer (DWORD)
      Design Voltage                      //Integer (DWORD)
      Design Capacity of Warning          //Integer (DWORD)
      Design Capacity of Low              //Integer (DWORD)
      Cycle Count                         //Integer (DWORD)
      Measurement Accuracy                //Integer (DWORD)
      Max Sampling Time                   //Integer (DWORD)
      Min Sampling Time                   //Integer (DWORD)
      Max Averaging Interval              //Integer (DWORD)
      Min Averaging Interval              //Integer (DWORD)
      Battery Capacity Granularity 1      //Integer (DWORD)
      Battery Capacity Granularity 2      //Integer (DWORD)
      Model Number                        //String (ASCIIZ)
      Serial Number                       //String (ASCIIZ)
      Battery Type                        //String (ASCIIZ)
      OEM Information                     //String (ASCIIZ)
      Battery Swapping Capability         //Integer (DWORD)
   }



.. list-table:: **BIX Return Package Values**
   :name: bix-return-package-values
   :class: longtable
   :widths: 20 20 60

   *
     - **Field**
     - **Format**
     - **Description**
   *
     - Revision
     - Integer
     - Current revision is: 1
   *
     - Power Unit
     - Integer (DWORD)
     - | Indicates the units used by the battery to report its capacity and charge/discharge rate information to the OS. 
       | 0x00000000 - Capacity information is reported in [mWh] and charge/discharge rate information in [mW]. 
       | 0x00000001 - Capacity information is reported in [mAh] and charge/discharge rate information in [mA].
   *
     - Design Capacity
     - Integer (DWORD)
     - | Battery's design capacity. Design Capacity is the nominal capacity of a new battery. The Design Capacity value is expressed as power [mWh] or current [mAh] depending on the Power Unit value.
       | 0x000000000 - 0x7FFFFFFF (in [mWh] or [mAh] )
       | 0xFFFFFFFF - Unknown design capacity
   *
     - Last Full Charge Capacity
     - Integer (DWORD)
     - | Predicted battery capacity when fully charged. The Last Full Charge Capacity value is expressed as power (mWh) or current (mAh) depending on the Power Unit value. 
       | 0x000000000h - 0x7FFFFFFF (in [mWh] or [mAh])
       | 0xFFFFFFFF - Unknown last full charge capacity
   *
     - Battery Technology
     - Integer (DWORD)
     - | 0x00000000 - Primary (for example, non-rechargeable)
       | 0x00000001 - Secondary (for example, rechargeable)
   *
     - Design Voltage
     - Integer (DWORD)
     - | Nominal voltage of a new battery.
       | 0x000000000 - 0x7FFFFFFF in [mV] 
       | 0xFFFFFFFF - Unknown design voltage
   *
     - Design capacity of Warning
     - Integer (DWORD)
     - | OEM-designed battery warning capacity. See :ref:`low-battery-levels` 
       | 0x000000000 - 0x7FFFFFFF in [mWh] or [mAh]
   *
     - Design Capacity of Low
     - Integer (DWORD)
     - | OEM-designed low battery capacity. See :ref:`low-battery-levels` 
       | 0x000000000 - 0x7FFFFFFF in [mWh] or [mAh]
   *
     - Cycle Count
     - Integer (DWORD)
     - | The number of cycles the battery has experienced. A cycle is defined as: An amount of discharge approximately equal to the value of Design Capacity.  
       | 0x000000000 - 0xFFFFFFFE
       | 0xFFFFFFFF - Unknown cycle count
   *
     - Measurement Accuracy
     - Integer (DWORD)
     - The accuracy of the battery capacity measurement, in thousandth of a percent. (0% - 100.000%) For example, The value 80000 would mean 80% accuracy.
   *
     - Max Sampling Time
     - Integer (DWORD)
     - The sampling time is the duration between two consecutive measurements of the battery's capacities specified in \_BST, such as present rate and remaining capacity. If the OSPM makes two succeeding readings through \_BST beyond the duration, two different results will be returned.  The Max Sampling Time is the maximum sampling time the battery can support, in milliseconds.  0xFFFFFFFF is returned if the information is unavailable.
   *
     - Min Sampling Time
     - Integer (DWORD)
     - The Min Sampling Time is the minimum sampling time the battery can support, in milliseconds.  0xFFFFFFFF is returned if the information is unavailable.
   *
     - Max Averaging Interval
     - Integer (DWORD)
     - The Average Interval is the length of time (in milliseconds) within which the battery averages the capacity measurements specified in \_BST, such as remaining capacity and present rate.  The Sampling time specifies the frequency of measurements, and the average interval specifies the width of the time window of every measurement.  This field indicates the maximum Average Interval that the battery supports.
   *
     - Min Averaging Interval
     - Integer (DWORD)
     - This field indicates the minimum Average Interval that the battery supports
   *
     - Battery Capacity Granularity 1
     - Integer (DWORD)
     - Battery capacity granularity between low and warning in [mAh] or [mWh]. That is, this is the smallest increment in capacity that the battery is capable of measuring. See note below for more details
   *
     - Battery Capacity Granularity 2
     - Integer (DWORD)
     - Battery capacity granularity between warning and Full in [mAh] or [mWh]. That is, this is the smallest increment in capacity that the battery is capable of measuring. This may be a different value than Battery Capacity Granularity 1 to accommodate systems where the granularity accuracy may change depending on the battery level. See note below for more details.
   *
     - Model Number
     - String (ASCIIZ)
     - OEM-specific Control Method Battery model number
   *
     - Serial Number
     - String (ASCIIZ)
     - OEM-specific Control Method Battery serial number
   *
     - Battery Type
     - String (ASCIIZ)
     - The OEM-specific Control Method Battery type
   *
     - OEM Information
     - String (ASCIIZ)
     - OEM-specific information for the battery that the UI uses to display the OEM information about the Battery. If the OEM does not support this information, this field should contain a NULL string.
   *
     - Battery Swapping Capability
     - Integer (DWORD)
     - | 0x00000000 Non swappable battery (for example, sealed internal battery not accessible to user) 
       | 0x00000001 Cold swappable battery, i.e. batteries that require system to be shut down in order to replace the battery while on DC power (for example, phone and laptop batteries accessible to user)
       | 0x00000010 Hot swappable battery, i.e. batteries that do not require the system to be shut down in order to replace/remove the battery while on DC power (for example, accessory batteries, cd tray batteries, external batteries, dock batteries, keyboard batteries)

.. Note:: 

   A secondary-type battery should report the corresponding capacity (except for Unknown).

   On a multiple-battery system, all batteries in the system should return the same granularity.

   Operating systems prefer these control methods to report data in terms of power (watts).

   On a multiple-battery system, all batteries in the system must use the same power unit.

   The definition of battery capacity granularity has been clarified.
   For OSPM to determine if systems support the clarified definition of
   battery capacity granularity, OSPM may evaluate an \_OSC method at
   the battery scope to indicate support for this capability, and for
   the platform to indicate if it supports these extended capabilities.


.. _osc-definition-for-control-method-battery:

\_OSC Definition for Control Method Battery
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

\_OSC for a control method battery is uniquely identified by the following UUID::

  F18FC78B-0F15-4978-B793-53F833A1D35B

The Revision 1 capabilities described under this \_OSC are defined in the table below. 


.. list-table:: **Control Method Battery \_OSC Capabilities DWORD2 Bit Definitions**
   :name: control-method-battery-osc-capabilities-dword2-bit-definitions
   :class: longtable
   :widths: 30 70

   *
     - **Capabilities DWORD2 bits**
     - **Interpretation**
   *
     - 0
     - 0 - OS does not support revised battery granularity definition.  1 - OS supports revised battery granularity definition.
   *
     - 1
     - | 0 - OS does not support specifying wake on low battery user preference.
       | 1 - OS supports specifying wake on low battery user preference, See :ref:`blt-battery-level-threshold` for more information.
   *
     - 2-31
     - *Reserved*


Bits defined in Capabilities DWORD2 provide information regarding OS
supported features. Contents in DWORD2 are passed one-way; the OS will
disregard the corresponding bits of DWORD2 in the Return Code.


.. _bma-battery-measurement-averaging-interval:

\_BMA (Battery Measurement Averaging Interval)
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

This object is used to set the averaging interval of the battery
capacity measurement, in milliseconds. The Battery Measurement Averaging
Interval is the length of time within which the battery averages the
capacity measurements specified in \_BST, such as remaining capacity and
present rate.

The OSPM may read the Max Average Interval and Min Average Interval with
\_BIX during boot time, and set a specific average interval within the
range with \_BMA.

**Arguments:(1)**

   Arg0 - AveragingInterval (Integer(DWORD)) the averaging interval of
   battery capacity measurement:

      0x00000001 - 0xFFFFFFFF (in units of millisecond)

**Return Value:**

   An Integer (DWORD) containing a result code as follows:

         0x00000000 - Success.

         0x00000001 - Failure to set Battery Measurement Averaging Interval
         because it is out of the battery's measurement capability.

         0x00000002 - 0xFFFFFFFF - Reserved.

.. _bms-battery-measurement-sampling-time:

\_BMS (Battery Measurement Sampling Time)
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

This object is used to set the sampling time of the battery capacity
measurement, in milliseconds.

The Sampling Time is the duration between two consecutive measurements
of the battery's capacities specified in \_BST, such as present rate and
remaining capacity. If the OSPM makes two succeeding readings through
\_BST beyond the duration, two different results will be returned.

The OSPM may read the Max Sampling Time and Min Sampling Time with \_BIX
during boot time, and set a specific sampling time within the range with
\_BMS.


**Arguments:(1)**

   Arg0 - SamplingTime (Integer(DWORD)) the sampling time of battery capacity measurement:

      0x00000001 - 0xFFFFFFFF (in units of millisecond)

**Return Value:**

   An Integer (DWORD) containing a result code as follows:

      0x00000000 - Success.

      0x00000001 - Failure to set Battery Measurement Sampling Time because it
      is out of the battery's measurement capability.

      0x00000002 - 0xFFFFFFFF - Reserved.

.. _bst-battery-status:

\_BST (Battery Status)
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

This object returns the present battery status. Whenever the Battery
State value changes, the system will generate an SCI to notify the OS.

**Arguments:**

   None

**Return Value:**

   A Package containing the battery status as described below

**Return Value Information:**

\_BST returns a package in the format below

.. Code-block::

   Package {
      Battery State               // Integer (DWORD)
      Battery Present Rate        // Integer (DWORD)
      Battery Remaining Capacity  // Integer (DWORD)
      Battery Present Voltage     // Integer (DWORD)
   }


.. list-table:: **BST Return Package Values**
   :name: bst-return-package-values
   :class: longtable
   :widths: 20 20 60

   *
     - **Element**
     - **Format**
     - **Description**
   *
     - Battery State
     - Integer (DWORD)
     - | Bit values. Notice that the Charging bit and the Discharging bit are mutually exclusive and must not both be set at the same time. Even in critical state, hardware should report the corresponding charging/discharging state. 
       | Bit [0] - 1 indicates the battery is discharging.
       | Bit [1] - 1 indicates the battery is charging.
       | Bit [2 ]- 1 indicates the battery is in the critical energy state (see :ref:`low-battery-levels`). This does not mean battery failure.
   *
     - Battery Present Rate
     - Integer (DWORD)
     - | Returns the power or current being supplied or accepted through the battery's terminals (direction depends on the Battery State value). The Battery Present Rate value is expressed as power [mWh] or current [mAh] depending on the Power Unit value.  Batteries that are rechargeable and are in the discharging state are required to return a valid Battery Present Rate value.
       | 0x00000000 - 0x7FFFFFFF in [mW] or [mA] 0xFFFFFFFF - Unknown rate
   *
     - Battery Remaining Capacity
     - Integer (DWORD)
     - | Returns the estimated remaining battery capacity. The Battery Remaining Capacity value is expressed as power [mWh] or current [mAh] depending on the Power Unit value.  Batteries that are rechargeable are required to return a valid Battery Remaining Capacity value.
       | 0x00000000 - 0x7FFFFFFF in [mWh] or [mAh]
       | 0xFFFFFFFF - Unknown capacity
   *
     - Battery Present Voltage
     - Integer (DWORD)
     - | Returns the voltage across the battery's terminals.  Batteries that are rechargeable must report Battery Present Voltage.
       | 0x000000000 - 0x7FFFFFFF in [mV]
       | 0xFFFFFFFF - Unknown voltage  Note: Only a primary battery can report unknown voltage.

Note that when the battery is a primary battery (a non-rechargeable
battery such as an Alkaline-Manganese battery) and cannot provide
accurate information about the battery to use in the calculation of the
remaining battery life, the Control Method Battery can report the
percentage directly to OS. It does so by reporting the Last Full Charged
Capacity =100 and BatteryPresentRate=0xFFFFFFFF. This means that Battery
Remaining Capacity directly reports the battery's remaining capacity [%]
as a value in the range 0 through 100 as follows:


.. figure:: Power_Source_and_Power_Meter_Devices-5.png
   :name: remaining-battery-percent-formula

   **Remaining Battery Percent Formula**


.. figure:: Power_Source_and_Power_Meter_Devices-6.png
   :name: remaining-battery-life-formula

   **Remaining Battery Life Formula**


.. _bth-battery-throttle-limit:

\_BTH (Battery Throttle Limit)
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

This method will communicate to the platform firmware the thermal
throttle limit set by on the battery.

**Arguments:**

   Arg0 - An integer from 0 to 100 containing the battery thermal throttle
   limit in percentage. At 100%, the battery can be charged at maximum
   current.

**Return Value:**

   None.

Note:: Firmware is responsible for taking the current thermal throttle limit into account when engaging charging


**Example:**

.. Code-block::

   Scope(\_SB) {
   Scope(\_SB.PCI0.ISA0) {
      Device(EC0) {
         Name(_HID, EISAID("PNP0C09"))                       // ID for this EC
         // current resource description for this EC
         Name(_CRS, ResourceTemplate() {
            IO(Decode16,0x62,0x62,0,1)
            IO(Decode16,0x66,0x66,0,1)
         })
         Name(_GPE, 0)                                       // GPE index for this EC
         // create EC's region and field for thermal support
         OperationRegion(EC0, EmbeddedControl, 0, 0xFF)
         Field(EC0, ByteAcc, Lock, Preserve) {
            TMP, 16,                                         // current temp
            PSV, 16,                                         // passive cooling temp
            BTH 16,                                          // battery charge rate limit
         }
         // following is a method that OSPM will schedule after
         // it receives an SCI and queries the EC to receive value 7
         Method(_Q07) {
            Notify (\_SB.PCI0.ISA0.EC0.TZ0, 0x80) }          // end of Notify method
                                                             // create a thermal zone
         ThermalZone (TZ0) {
            Method(_TMP) { Return (\_SB.PCI0.ISA0.EC0.TMP )} // get current temp
            Method(_PSV) { Return (\_SB.PCI0.ISA0.EC0.PSV) } // passive cooling temp
            Name(_TZD, Package (){\_SB.PCI0.ISA0.EC0.BAT0})  // passive cooling devices
            Name(_TC1, 4)                                    // bogus example constant
            Name(_TC2, 3)                                    // bogus example constant
            Name(_TSP, 150)                                  // passive sampling = 15 sec
         }                                                   // end of TZ0
         Device (BAT0) {
               Name(_HID, "PNP0C0A")
            Name(_UID, One)
            Method (_BTH, 0x1, NotSerialized) {
               Store(Arg0, \_SB.PCI0.ISA0.EC0.BTH)
                  }
         // additional battery objects
         }
      }                                                      // end of ECO
   }                                                         // end of \\_SB.PCI0.ISA0 scope
   }                                                         // end of \\_SB scope


.. _btp-battery-trip-point:

\_BTP (Battery Trip Point)
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

This object is used to set a trip point to generate an SCI whenever the
Battery Remaining Capacity reaches or crosses the value specified in the
\_BTP object. Specifically, if Battery Remaining Capacity is less than
the last argument passed to \_BTP, a notification must be issued when
the value of Battery Remaining Capacity rises to be greater than or
equal to this trip-point value. Similarly, if Battery Remaining Capacity
is greater than the last argument passed to \_BTP, a notification must
be issued when the value of Battery Remaining Capacity falls to be less
than or equal to this trip-point value. The last argument passed to
\_BTP will be kept by the system.

If the battery does not support this function, the \_BTP control method
is not located in the namespace. In this case, the OS must poll the
Battery Remaining Capacity value.

**Arguments:(1)**

   Arg0 - An Integer containing the new battery trip point
      0 - Clear the trip point
      1 - 0x7FFFFFFF - New trip point, in units of mWh or mAh depending on the Power Units value

**Return Value:**

   None


.. _btm-battery-time:

\_BTM (Battery Time)
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

This optional object returns the estimated runtime of the battery while
it is discharging.

**Arguments:(1)**

   Arg0 - An Integer containing the rate at which the battery is expected
   to discharge

      0 - Indicates that the battery will continue discharging at the current
      rate. The rate should be based on the average rate of drain, not the
      current rate of drain.

      1 - 0x7FFFFFFF The discharge rate (in mA or mW)

**Return Value:**

   An Integer containing the estimated remaining runtime:
   
      0 - The input discharge rate (Arg0) is too large for the battery or
      batteries to supply. If the input argument was 0, this value indicates
      that the battery is critical.
      1 - 0xFFFFFFFE - Estimated runtime in seconds
      0xFFFFFFFF - Runtime is unknown


.. _bct-battery-charge-time:

\_BCT (Battery Charge Time)
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

When the battery is charging, this optional object returns the estimated
time from present to when it is charged to a given percentage of Last
Full Charge Capacity.

**Arguments:**

   Arg0 - ChargeLevel (Integer (DWORD)): The queried charge level in units
   of percent of Last Full Charge Capacity. For example: 96 refers to 96%
   of Last Full Charge Capacity. Valid values are 1 - 100 (0x00000001 -
   0x00000064).

**Return Value:**

   An Integer (DWORD) containing a result code as follows:

      0x00000000 - Specified targeted charging capacity is smaller than the
      current remaining capacity or larger than 100% of Last Full Charge
      Capacity.
      0x00000001 - 0xFFFFFFFE - Estimated charging time in seconds
      0xFFFFFFFF - Charging time is unknown


.. _bmd-battery-maintenance-data:

\_BMD (Battery Maintenance Data)
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

This optional object returns information about the battery's
capabilities and current state in relation to battery calibration and
charger control features. If the \_BMC object (defined below) is present
under a battery device, this object must also be present. Whenever the
Status Flags value changes, AML code will issue a Notify(battery_device,
0x82). In addition, AML will issue a Notify(battery_device, 0x82) if
evaluating \_BMC did not result in causing the Status Flags to be set as
indicated in that argument to \_BMC. AML is not required to issue
Notify(battery_device, 0x82) if the Status Flags change while evaluating
\_BMC unless the change does not correspond to the argument passed to
\_BMC.

**Arguments:**

   None

**Return Value:**

   A Package containing the battery maintenance data as described below

**Return Value Information:**

\_BMD returns a package in the format below::

   Package {
      Status Flags                                   // Integer (DWORD)
      Capability Flags                               // Integer (DWORD)
      Recalibrate Count                              // Integer (DWORD)
      Quick Recalibrate Time                         // Integer (DWORD)
      Slow Recalibrate Time                          // Integer (DWORD)
   }


.. list-table:: **BMD Return Package Values**
   :name: bmd-return-package-values
   :class: longtable
   :widths: 20 20 60

   *
     - **Field**
     - **Format**
     - **Description**
   *
     - Status Flags
     - Integer (DWORD)
     - | Bit values. 
       | Bit [0] is mutually exclusive with bit [1] and bit [2]. If the charger is being manually controlled, there cannot be an AML controlled calibration cycle.
       | Bit[0] - 1 indicates the battery is running an AML controlled calibration cycle
       | Bit[1] - 1 indicates that charging has been disabled.
       | Bit[2] - 1 indicates the battery is configured to discharge while AC power is available.
       | Bit[3] - 1 indicates that the battery should be recalibrated.
       | Bit[4] - 1 indicates that the OS should put the system into standby to speed charging during a calibration cycle. This is optional (based on user preference) if "Slow Recalibrate Time" is not equal to 0x00000000.
       | Bit [31:5] - reserved.
   *
     - Capability Flags
     - Integer (DWORD)
     - | Bit values that describe the capabilities of the battery system. These bits allows a battery system with more limited capabilities to still be calibrated by OSPM.
       | Bit[0] - 1 indicates that an AML controlled calibration cycle is supported.
       | Bit[1] - 1 indicates that disabling the charger is supported.
       | Bit[2] - 1 indicates that discharging while running on AC is supported.
       | Bit[3] - 1 indicates that calling \_BMC for one battery will affect the state of all batteries in the system. This is for battery systems that cannot control batteries individually.
       | Bit[4] - 1 indicates that calibration should be done by first fully charging the battery and then discharging it. Not setting this bit will indicate that calibration can be done by simply discharging the battery.
       | Bits[31:5] - reserved.
   *
     - Recalibrate Count
     - Integer (DWORD)
     - | This is used by battery systems that can't detect when calibration is required, but wish to recommend that the battery should be calibrated after a certain number of cycles. Counting the number of cycles and partial cycles is done by the OS.  
       | 0x00000000 - Only calibrate when Status Flag bit [3] is set.
       | 0x00000000-0xFFFFFFFF - calibrate battery after detecting this many battery cycles.
   *
     - Quick Recalibrate Time
     - Integer (DWORD)
     - | Returns the estimated time it will take to calibrate the battery if the system is put into standby whenever Status Flags bit [4] is set. While the AML controlled calibration cycle is in progress, this returns the remaining time in the calibration cycle.
       | 0x000000000 - indicates that standby while calibrating the battery is not supported. The system should remain in S0 until calibration is completed.
       | 0x00000001 - 0xFFFFFFFE - estimated recalibration time in seconds.
       | 0xFFFFFFFF - indicates that the estimated time to recalibrate the battery is unknown.
   *
     - Slow Recalibrate Time
     - Integer (DWORD)
     - | Returns the estimated time it will take to calibrate the battery if Status Flag Bit [4] is ignored. While the AML controlled calibration cycle is in progress, this returns the remaining time in the calibration cycle.
       | 0x000000000 - indicates that battery calibration may not be successful if Status Flags Bit [4] is ignored.
       | 0x00000001 - 0xFFFFFFFE - estimated recalibration time in seconds.
       | 0xFFFFFFFF - indicates that the estimated time to recalibrate the battery is unknown.

See :ref:`battery-calibration` for amore information.

The *Capability Flags and Recalibration Count* are used to indicate what
functions are controlled by AML and what functions are controlled by
OSPM as described in section 3.9.5, "Battery Calibration". If the system
does not implement an AML controlled calibration cycle (bit [0]), it may
indicate using bit [1] and bit [2] that the OS can control a generic
calibration cycle without prompting the user to remove the power cord.
Recalibration Count may be used to indicate that the platform runtime
firmware cannot determine when calibration should be preformed so bit 3
of the Status Flags will never be set. In that case, OSPM will attempt
to count the number of cycles.

Bit [3] is used by systems that do not have individual control over the
batteries and can only perform calibration on all batteries in the
system at once. On such a system, if one battery requests calibration
and another battery does not, the OS may suggest that the user remove
the battery that doesn't need calibration, before initiating the
calibration cycle. When this bit is set, reading the Recalibrate Time
from either battery should give the time to recalibrate all batteries
present in the system.


.. _bmc-battery-maintenance-control:

\_BMC (Battery Maintenance Control)
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

This object is used to initiate calibration cycles or to control the
charger and whether or not a battery is powering the system. This object
is only present under a battery device if the \_BMD Capabilities Flags
field has bit 0, 1, or 2 set.

**Arguments:(1)**

   Arg0 - An Integer containing feature control flags:

      Bit [0] - Set to initiate an AML controlled calibration cycle. Clear to
      end the calibration cycle

      Bit [1] - Set to disable charging. Clear to enable charging

      Bit [2] - Set to allow the battery to discharge while AC power is
      available. Clear to prevent discharging while AC power is available

**Return Value:**

   None

See :ref:`battery-calibration` for more information.

Evaluating this object with bit0 set will initiate an AML controlled
recalibration cycle if \_BMD indicates that this is supported. The
calibration cycle is controlled by the platform and will typically
include disabling the AC adapter and discharging the battery, then
charging the battery. While the battery is charging, the platform
runtime firmware should set Bit [4] of the Status flags returned by
\_BMD if it is possible to put the system into standby during
calibration to speed up charging. Evaluating this with Bit [0] equal to
0 will abort the calibration cycle if one is in process. If the platform
runtime firmware determines that the calibration cycle must be aborted
(for example AC power is lost), or the calibration completes
successfully, the platform runtime firmware will end the cycle
automatically, clear the \_BMD Status Flag Bit [0], and send a notify
0x82. While the calibration cycle is in process, the battery will report
data normally, so the OS must disable battery alarms.

Bit [1] and Bit [2] may not be used in conjunction with the AML
controlled calibration cycle. Having Bit [0] set will override Bit [1]
and Bit [2]. Bit [1] will prevent the battery from charging even though
AC power is connected. Bit [2] will allow the system to draw its power
from the battery even though AC power is available. When the battery is
no longer capable of delivering current, this setting is automatically
cleared, and the system will continue running off AC power without
interruption. In addition, if AC power is lost this bit will be cleared.
When AC power comes back, the OS must set the bit again if the user
wants to continue discharging. When the system clears this bit
automatically, it will result in a change in the Status Flags returned
by \_BMD. This will cause a notify 0x82. Bit [1] is only cleared
automatically if an AML controlled calibration cycle is initiated.

When a battery is discharging because Bit [2] is set, the \_PSR method
of the AC adapter device will report that AC is offline because the
system is not running off of the AC adapter. If the batteries are
controlled individually (Bit [3] of the \_BMD Capabilities Flags),
setting either battery to discharge will cause \_PSR to report AC
offline. If more than one battery in the system has Bit [2] set to
discharge the battery, it is up to the system to decide which battery to
discharge, so only on a system that discharges the batteries one at a
time, a battery with Bit2 set may not be discharging if another battery
in the system is being discharged.

If Batteries are not controlled individually, calling \_BMC will
initiate calibration, disable charge, and/or allow discharge on all
batteries in the system. The state of these batteries will be reflected
in the \_BMD Status Flags for all batteries.

