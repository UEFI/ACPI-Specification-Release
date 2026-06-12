.. _ac-adapters-and-power-source-objects:

AC Adapters and Power Source Objects
-------------------------------------

The Power Source objects describe the system's power source. These
objects may be defined under a Power Source device which is declared
using a hardware identifier (_HID) of "ACPI0003". Typically there will
be a power source device for each physical power supply contained within
the system. However, in cases where the power supply is shared, as in a
blade server configuration, this may not be possible. Instead the
firmware can choose to expose a virtual power supply that represents one
or more of the physical power supplies.


.. list-table:: **Power Source Objects**
   :name: power-source-objects
   :widths: auto

   *
     - **Object**
     - **Description**
   *
     - \_PSR
     - Returns whether this power source device is currently online.
   *
     - \_PCL
     - List of pointers to devices this power source is powering.
   *
     - \_PIF
     - Returns static information about a power source.
   *
     - \_PRL
     - List of pointers to all the other power source devices that belong in the same redundancy group of which the power supply device is a member.


.. _psr-power-source:

\_PSR (Power Source)
#####################

Returns whether the power source device is currently in use. This can be
used to determine if system is running off this power supply or adapter.
On mobile systes this will report that the system is not running on the
AC adapter if any of the batteries in the system is being forced to
discharge. In systems that contains multiple power sources, this object
reports the power source's online or offline status.

**Arguments:**

    None

**Return Value:**

    An Integer containing the power source status

        0 - Off-line (not on AC power)

        1 - On-line


.. _pcl-power-consumer-list:

\_PCL (Power Consumer List)
#################################

This object evaluates to a list of pointers, each pointing to a device
or a bus powered by the power source device. Pointing to a bus indicates
that all devices under the bus are powered by the power source device.

**Arguments:**

    None

**Return Value:**

A variable-length **Package** containing a list of **References** to devices or buses

.. _pif-power-source-information:

\_PIF (Power Source Information)
########################################

This object returns information about the Power Source, which remains
constant until the Power Source is changed. When the power source
changes, the platform issues a Notify(0x0) (Bus Check) to the Power
Source device to indicate that OSPM must re-evaluate the \_PIF object.

**Arguments:**

    None

**Return Value:**

    A Package with the following format:

.. Code-block::

    Package {
        Power Source State                                  // Integer (DWORD)
        Maximum Output Power                                // Integer (DWORD)
        Maximum Input Power                                 // Integer (DWORD)
        Model Number                                        // String (ASCIIZ)
        Serial Number                                       // String (ASCIIZ)
        OEM Information                                     // String (ASCIIZ)
    }


.. list-table:: **PIF Method Result Codes**
   :name: pif-method-result-codes
   :widths: auto

   *
     - **Element**
     - **Object Type**
     - **Description**
   *
     - Power Source State
     - Integer (DWORD)
     - Bit values that describe the type of this Power Source. These bits are especially useful in server scenarios.  Bit [0] - indicates the power source is a redundant one. If this bit is set, this Power Source device should have a \_PRL object.  Bit [1] - indicates the power source is being shared across multiple machines.  Bit [31:2] - Reserved.
   *
     - Maximum Output Power
     - Integer (DWORD)
     - The maximum rated output wattage of the power source device. [mW]  0xFFFFFFFF is returned if the information is unavailable.
   *
     - Maximum Input Power
     - Integer  (DWORD)
     - The maximum rated input wattage of the power source device. [mW]  0xFFFFFFFF is returned if the information is unavailable.
   *
     - Model Number
     - String (ASCIIZ)
     - OEM-specific Power Source model number. This element is optional and an empty string (a null character) should be used if this is not supported.
   *
     - Serial Number
     - String (ASCIIZ)
     - OEM-specific Power Source serial number. This element is optional and an empty string (a null character) should be used if this is not supported.
   *
     - OEM Information
     - String (ASCIIZ)
     - OEM-specific information that the UI uses to display about the Power Source device. This element is optional and a NULL string should be used if this is not supported.


.. _prl-power-source-redundancy-list:

\_PRL (Power Source Redundancy List)
###########################################

This optional object evaluates to a list of Power Source devices that
are in the same redundancy grouping as Power Source device under which
this object is defined. A redundancy grouping is a group of power
supplies that together provide redundancy. For example, on a system that
contains two power supplies that each could independently power the
system, both power supplies would be part of the same redundancy group.
This is used in conjunction with the Power Source State values specified
by the \_PIF object.

The entries should be in the format of a fully qualified ACPI namespace
path.

**Arguments:**

    None

**Return Value:**

    A variable-length Package containing a list of References to power source devices. It has the following format:

.. Code-block::

    Package {
        Power source[0], // Reference
        Power source[1], // Reference
        
        Power source[n] // Reference
    }


.. <end of file>