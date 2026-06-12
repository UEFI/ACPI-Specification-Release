.. highlight:: none

.. _si-system-indicators:

\\_SI System Indicators
-------------------------

ACPI provides an interface for a variety of simple and icon-style
indicators on a system. All indicator controls are in the \\_SI portion
of the namespace. The following table lists all defined system
indicators. (Notice that there are also per-device indicators specified
for battery devices).

.. list-table:: **System Indicator Control Methods**
   :name: system-indicator-control-methods
   :widths: auto

   *
     - **Object**
     - **Description**
   *
     - \_SST
     - System status indicator
   *
     - \_MSG
     - Messages waiting indicator
   *
     - \_BLT
     - Battery Level Threshold
	 

.. _sst-system-status:

\_SST (System Status)
#######################

This optional object is a control method that OSPM invokes to set the
system status indicator as desired.

**Arguments:(1)**

    Arg0 - An Integer containing the system status indicator identifier:

        0 - No system state indication. Indicator off

        1 - Working

        2 - Waking

        3 - Sleeping. Used to indicate system state S1, S2, or S3

        4 - Sleeping with context saved to non-volatile storage

**Return Value:**

        None


.. _msg-message:

\_MSG (Message)
##################

This control method sets the system's message-waiting status indicator.

**Arguments:(1)**

    Arg0 - An Integer containing the number of waiting messages

**Return Value:**

    None


.. _blt-battery-level-threshold:

\_BLT (Battery Level Threshold)
#################################

This optional control method is used by OSPM to indicate to the platform
the user's preference for various battery level thresholds. This method
allows platform battery indicators to be synchronized with OSPM provided
battery notification levels. Note that if \_BLT is implemented on a
multi-battery system, it is required that the power unit for all
batteries must be the same (see :numref:`control-method-batteries` 
for more details on battery levels.

**Arguments:(3)**

        Arg0 - An Integer containing the preferred threshold for the battery
        warning level

        Arg1 - An Integer containing the preferred threshold for the battery low
        level

        Arg2 - An Integer containing the preferred threshold for the battery
        wake level

**Return Value:**

    None

**Additional Information**

The battery warning level in the range 0x00000001 - 0x7FFFFFFF (in units
of mWh or mAh, depending on the Power Units value) is the user's
preference for battery warning. If the level specified is less than the
design capacity of warning, it may be ignored by the platform so that
the platform can ensure a successful wake on low battery.

The battery low level in the range 0x00000001 - 0x7FFFFFFF (in units of
mWh or mAh, depending on the Power Units value) is the user's preference
for battery low. If this level is less than the design capacity of low,
it may be ignored by the platform.

The battery wake level in the range 0x00000001 - 0x7FFFFFFF (in units of
mWh or mAh, depending on the Power Units value) is the user's preference
for battery wake. If this level is less than the platform's current wake
on low battery level, it may be ignored by the platform. If the platform
does not support a configurable wake on low battery level, this may be
ignored by the platform.

