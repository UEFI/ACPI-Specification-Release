.. _power-meters:

Power Meters
-------------

The following section describes Power Metering objects. These objects
may be defined under a Power Meter device which is declared using the
ACPI000D hardware identifier (_HID).


.. list-table:: **Power Meter Objects**
   :name: power-meter-objects
   :widths: auto

   *
     - Object
     - Description
   *
     - \_GAI
     - Gets the averaging interval used by the power meter.
   *
     - \_GHL
     - Gets the hardware power consumption limit that is enforced by the Power Meter.
   *
     - \_PAI
     - Sets the power averaging interval used by the Power Meter.
   *
     - \_PMC
     - Returns Power Meter capabilities.
   *
     - \_PMD
     - Returns a list of devices whose power consumption is measured by the Power Meter.
   *
     - \_PMM
     - Returns the power consumption measured by the Power Meter.
   *
     - \_PTP
     - Sets Power Meter device trip points.
   *
     - \_SHL
     - Sets the hardware power consumption limit that is enforced by the Power Meter.


.. _pmc-power-meter-capabilities:

\_PMC (Power Meter Capabilities)
###########################################

This object returns the capabilities of a power meter. This information
remains constant unless either the power meter's firmware or the BMC
hardware changes, at which time the platform is required to send
Notify(power_meter, 0x80) for the OSPM to re-evaluate \_PMC.

**Arguments:**

    None

**Return Value:**

A Package with the following format:

.. Code-block::

    Package {
        Supported Capabilities                              // Integer (DWORD)
        Measurement Unit                                    // Integer (DWORD)
        Measurement Type                                    // Integer (DWORD)
        Measurement Accuracy                                // Integer (DWORD)
        Measurement Sampling Time                           // Integer (DWORD)
        Minimum Averaging Interval                          // Integer (DWORD)
        Maximum Averaging Interval                          // Integer (DWORD)
        Hysteresis Margin                                   // Integer (DWORD)
        Hardware Limit Is Configurable                      // Boolean (DWORD)
        Min Configurable Hardware Limit                     // Integer (DWORD)
        Max Configurable Hardware Limit                     // Integer (DWORD)
        Model Number                                        // String
        Serial Number                                       // String
        OEM Information                                     // String
    }


.. list-table:: **PMC Method Result Codes**
   :name: pmc-method-result-codes
   :widths: auto

   *
     - **Element**
     - **Object Type**
     - **Description**
   *
     - Supported Capabilities
     - Integer  (DWORD)
     - A bitmask that represents the capability flags:  Bit [0] - indicates the power meter supports measurement.  Bit [1] - indicates the power meter supports trip points.  Bit [2] - indicates the power meter supports hardware enforced limit.  Bit [3 ]- indicates that the power meter supports notifications when the hardware limit is enforced.  Bit [7:4] - reserved.  Bit [8] - indicates the power meter only reports data when discharging. This applies to power meters that are battery-type devices.  Bit [9:31] Reserved
   *
     - Measurement Unit
     - Integer (DWORD)
     - The units used by the power meter to report measurement and configure trip points and hardware enforced limits.  0x00000000 - indicates measurements are reported in [mW].
   *
     - Measurement Type
     - Integer (DWORD)
     - The type of measurement the power meter is measuring. A power meter may measure either input or output power, not both.  0x00000000 - indicates the power meter is measuring input power.  0x00000001 - indicates the power meter is measuring output power.
   *
     - Measurement Accuracy
     - Integer (DWORD)
     - The accuracy of the power meter device, in thousandth of a percent. (0% - 100.000%) For example, The value 80000 would mean 80% accuracy.
   *
     - Measurement Sampling Time
     - Integer (DWORD)
     - The sampling time of the power meter device, in milliseconds. This is the minimum amount of time at which the measurement value will change. In other words, the same reading will be returned by \_PMM if OSPM makes 2 consecutive reads within a measurement sampling time. 0xFFFFFFFF is returned if the information is unavailable.
   *
     - Minimum Averaging Interval
     - Integer (DWORD)
     - This is the minimum length of time (in milliseconds) within which the power meter firmware is capable of averaging the measurements within it.
   *
     - Maximum Averaging Interval
     - Integer (DWORD)
     - This is the maximum length of time (in milliseconds) within which the power meter firmware is capable of averaging the measurements within it.
   *
     - Hysteresis Margin
     - Integer (DWORD)
     - The margin used by the BMC for hysteresis, in the unit of [Measurement Unit / Measurement Sampling Time]. This indicates the margin built around the trip points and hardware limit notifications. This margin prevents unnecessary notifies to the OSPM when the reading is fluctuating very close to one of the trip points or the hardware limit. 0xFFFFFFFF is returned if the information is unavailable.
   *
     - Hardware Limit Is Configurable
     - Integer (DWORD)
     - This boolean value represents whether hardware enforced limit is configurable by the OSPM.  0x00000000 (zeros) - indicates the limit is read-only.  0xFFFFFFFF (ones) - indicates the limit is writable.
   *
     - Minimum Configurable Hardware Limit
     - Integer (DWORD)
     - The minimum value that can be configured into the hardware enforced limit, expressed in the units as specified by Measurement Unit.
   *
     - Maximum Configurable Hardware Limit
     - Integer (DWORD)
     - The maximum value that can be configured into the hardware enforced limit, expressed in the units as specified by Measurement Unit.
   *
     - Model Number
     - String (ASCIIZ)
     - OEM-specific Power meter model number. This element is optional and an empty string (a null character) should be used if this is not supported.
   *
     - Serial Number
     - String (ASCIIZ)
     - OEM-specific Power meter serial number. This element is optional and an empty string (a null character) should be used if this is not supported.
   *
     - OEM Information
     - String (ASCIIZ)
     - OEM-specific information that the UI uses to display about the Power meter device. This element is optional and a NULL string should be used if this is not supported.


.. _ptp-power-trip-points:

\_PTP (Power Trip Points)
#######################################

This object sets the upper and lower trip points for the power meter
device. These 2 trip points define a hysteresis range for which the OSPM
can tolerate without re-reading the current measurement via \_PMM. When
the power meter draw goes outside the range, a Notify(power_meter, 0x81)
should be sent to notify the OSPM, at which time the OSPM should
re-evaluate \_PMM and also set a pair of trip points around the newest
reading. If the latest value measured by the power meter is outside of
the range defined by the trip points by the time \_PTP is called, a
result code is returned.

**Arguments:(2)**

    Arg0 (Integer) : Upper Trip Point

    Arg1 (Integer) : Lower Trip Point

**Return Value:**

    An Integer containing the status of the operation::

        0x00000000 - Success
        0x00000001 - Failure to set trip points because latest measurement is out of range
        0x00000002 - Failure to set trip points due to hardware timeout
        0x00000003 - Failure to set trip points due to unknown hardware error
        0x00000004 - 0xFFFFFFFF - Reserved


.. _pmm-power-meter-measurement:

\_PMM (Power Meter Measurement)
################################

This object returns the latest measurement reading from the power meter
device. The value returned represents real power (i.e. power factor is
included in the value). In most cases this is a rolling average value
that is computed by the firmware over an averaging interval. On systems
where this interval can be configured, the \_PAI object should be
present under the power meter device (see :ref:`pai-power-averaging-interval`).
[*See Section*: PAI Power Averaging Interval.]

**Arguments**

    None

**Return Value**

    An Integer is returned to represent the latest measurement reading from
    the power meter device. This value should be in the unit specified in
    the power meter capabilities (typically in milliwatts), and is required
    to be the RMS value if the power meter is measuring in AC. If an error
    occurs while obtaining the meter reading or if the value is not
    available then an Integer with all bits set is returned.


.. _pai-power-averaging-interval:

\_PAI (Power Averaging Interval)
#################################

This object sets the averaging interval used by the power meter. The
averaging interval is the total time the power meter will take
instantaneous measurement samples for, before averaging them to produce
the average power measurement as returned by \_PMM. If the platform
changes the averaging interval independently from OSPM, the platform
must issue a Notify(power_meter, 0x84) to indicate the change to the
OSPM. Upon receiving the notification, OSPM evaluates the \_GAI object
to read the new averaging interval.

**Arguments:(1)**

    Arg0 - An Integer that represents the desired value OSPM chose to be the
    power averaging interval, in milliseconds. This value needs to be within
    the minimum and maximum averaging interval as specified by \_PMC.
    Otherwise, a failure result code is returned.

**Return Value:**

    An Integer containing the status of the operation::

        0x00000000 - Success
        0x00000001 - Failure to set power averaging interval because it is out of range
        0x00000002 - Failure to set power averaging interval due to hardware timeout
        0x00000003 - Failure to set power averaging interval due to unknown hardware error
        0x00000004 - 0xFFFFFFFF - Reserved


.. _gai-get-averaging-interval:

\_GAI (Get Averaging Interval)
######################################

This object gets the averaging interval used by the power meter. The
averaging interval is the total time the power meter will take
instantaneous measurement samples for, before averaging them to produce
the average power measurement as returned by \_PMM. If the platform
changes the averaging interval independently from OSPM, the platform
must issue a Notify(power_meter, 0x84) to indicate the change to the
OSPM. Upon receiving the notification, OSPM evaluates the \_GAI object
to read the new averaging interval.

**Arguments:**

    None

**Return Value:**

    An Integer containing the currently configured power averaging interval,in milliseconds. If an error occurs while obtaining the averaging interval or if the value is not available then an Integer with all bits set is returned.


.. _shl-set-hardware-limit:

\_SHL (Set Hardware Limit)
##############################

This object sets the hardware limit enforced by the power meter. This
limit, if supported, will be enforced by the circuitry on the platform
hardware, to the best of its effort. This value is typically also
configurable via other out-of-band management mechanism. When the
enforcement happens, the platform should send a Notify(power_meter,
0x83) to the OSPM.

**Arguments:(1)**

    Arg0 - An Integer value that represent the desired value OSPM chose as
    the hardware enforced limit of this power meter, in the unit specified
    in \_PMC. This value needs to be within the minimum and maximum hardware
    limit as specified by \_PMC. Otherwise, a failure result code is
    returned.

**Return Value:**

    An Integer containing the status of the operation::

        0x00000000 - Success
        0x00000001 - Failure to set hardware limit because it is out of range
        0x00000002 - Failure to set hardware limit due to the hardware timeout
        0x00000003 - Failure to set hardware limit due to unknown hardware error
        0x00000004 - 0xFFFFFFFF - Reserved


.. _ghl-get-hardware-limit:

\_GHL (Get Hardware Limit)
####################################

This object gets the hardware limit enforced by the power meter. This
limit can be changed by either the OSPM or by the platform through some
out-of-band mechanism. When this value is changed, a Notify(power_meter,
0x82) should be sent to notify the OSPM to re-read the hardware limit.
If an error occurs while obtaining the hardware limit or if the value is
not available then an Integer with all bits set is returned.

**Arguments:**

    None

**Return Value:**

    An Integer is returned to represent the currently configured hardware enforced limit of the power meter, in the unit specified in \_PMC.


.. _pmd-power-metered-devices:

\_PMD (Power Metered Devices)
#####################################

This object evaluates to a package of device names. Each name
corresponds to a device in the ACPI namespace that is being measured by
the power meter device. The measurement reported by the power meter is
roughly correspondent to the total power draw of all the devices
returned.

If this control method is present, the package needs to contain at least
1 device. On a system that supports power metering, a system power meter
that measures the power draw of the entire system should always be
present and have a \_PMD that contains \\_SB as its sole entry.

**Arguments:**

    None

**Return Value:**

  A variable-length Package consisting of references to devices being measured by the power meter::

    Package {
        Power Meter[0]                          // NamePath
        Power Meter[1]                          // NamePath
        ...
        Power Meter[n]                          // NamePath
    }

