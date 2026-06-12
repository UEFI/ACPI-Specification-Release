.. highlight:: none

.. _predefined-objects:

Predefined Objects
------------------

The AML interpreter of an ACPI compatible operating system supports the
evaluation of a number of predefined objects. The objects are considered
"built in" to the AML interpreter on the target operating system.

A list of predefined object names are shown in the following table.

.. Table:: Predefined Object Names
   :name: predefined-object-names
   :widths: 15 60

   ====== ======================================================
   Name   Description
   \\_GL  Global Lock mutex
   \\_OS  Name of the operating system
   \\_OSI Operating System Interface support
   \\_REV Revision of the ACPI specification that is implemented
   ====== ======================================================


.. _gl-global-lock-mutex: 

\\_GL (Global Lock Mutex)
#########################

This predefined object is a Mutex object that behaves like a Mutex as
defined in Section 19.6.87, "Mutex (Declare Synchronization/Mutex
Object)," with the added behavior that acquiring this Mutex also
acquires the shared environment Global Lock defined in Section 5.2.10.1,
"Global Lock." This allows Control Methods to explicitly synchronize
with the Global Lock if necessary.


.. _osi-operating-system-interfaces:

\_OSI (Operating System Interfaces)
###################################

This method is used by the system firmware to query OSPM about
interfaces and features that are supported by the host operating system.
The usage and implementation model for this method is as follows:

-  The \_OSI method is implemented within the operating system.
-  OSI is called by the firmware AML code, usually during initialization
   (such as via \_INI method). Thus, \_OSI is actually an "up-call"
   from the firmware AML to the OS – exactly the opposite of other
   control methods.
-  An \_OSI invocation by the firmware is a request to the operating
   system: "Do you support this interface/feature?"
-  The host responds to this \_OSI request with a simple yes or no
   (Ones/Zero, TRUE/FALSE, Supported/NotSupported).

The \_OSI method requires one argument and returns an integer. The
argument is a string that contains an optional ACPI-defined
OsVendorString followed by a required FeatureGroupString. The feature
group string can be either ACPI-defined or OS vendor defined.

\_OSI cannot and should not be used by the firmware in an attempt to
identify the host operating system; rather, this method is intended to
be used to identify specific features and interfaces that are supported
by the OS. The example below illustrates this::

  \_OSI ("Windows 2009")

In the \_OSI invocation above, "Windows" is the OsVendorString, and
"2009" is the vendor-defined FeatureGroupString. A return value of TRUE
(Ones) from this call does NOT indicate that the executing operating
system is Windows. It simply indicates that the actual OS conforms to
"Windows 2009" features and interfaces, and is thus compatible with
Windows 2009. ACPI implementations other than Windows often reply TRUE
to all Windows \_OSI requests.

The OsVendorString should always be accompanied by a FeatureGroupString.
However, the OsVendorString itself is optional and can be omitted if the
feature group string applies to all operating systems. The ACPI-defined
feature group strings may be used in this standalone manner. For
feature group strings may be used in this standalone manner. For
example::

  \_OSI ("3.0 Thermal Model")

**Arguments: (1)**

Arg0 – A **String** containing the optional OS vendor prefix (as defined
in Table 5-186) and/or the required Feature Group string (as
ACPI-defined in Table 5-187 , or a vendor-defined custom
feature/interface string). The optional OS vendor string is not needed
in the case of the ACPI-defined feature group strings.

**Return Value:**

An **Integer** containing a Boolean that indicates whether the requested
feature is supported:

0x0 (**Zero**) – The interface, behavior, or feature is not supported

**Ones** (-1) – The interface, behavior, or feature is supported. Note:
The value of Ones is 0xFFFFFFFF in 32-bit mode (DSDT revision 1) or
0xFFFFFFFFFFFFFFFF in 64-bit mode (DSDT revision 2 and greater).

.. Table:: Predefined Operating System Vendor String Prefixes
   :name: predefined-operating-system-vendor-string-prefixes

   ===================================== =======================================================
   Operating System Vendor String Prefix Description
   "FreeBSD" *<FeatureGroupString>*      Free BSD OS features/interfaces
   "HP-UX" *<FeatureGroupString>*        HP Unix Operating Environment OS features/interfaces
   "Linux" *<FeatureGroupString>*        GNU/Linux Operating system OS features/interfaces
   "OpenVMS" *<FeatureGroupString>*      HP OpenVMS Operating Environment OS features/interfaces
   "Windows" *<FeatureGroupString>*      Microsoft Windows OS features/interfaces
   ===================================== =======================================================

.. Table:: Standard ACPI-Defined Feature Group Strings
   :name: standard-acpi-defined-feature-group-strings

   =================================== =====================================================================================================================================
   Feature Group String                Description
   "Module Device"                     OSPM supports the declaration of module device (ACPI0004) in the namespace and will enumerate objects under the module device scope.
   "Processor Device"                  OSPM supports the declaration of processors in the namespace using the ACPI0007 processor device HID.
   "3.0 Thermal Model"                 OSPM supports the extensions to the ACPI thermal model in Revision 3.0.
   "Extended Address Space Descriptor" OSPM supports the Extended Address Space Descriptor
   "3.0 \_SCP Extensions"              OSPM evaluates \_SCP with the additional acoustic limit and power limit arguments defined in ACPI 3.0.
   "Processor Aggregator Device"       OSPM supports the declaration of the processor aggregator device in the namespace using the ACPI000C processor aggregator device HID.
   =================================== =====================================================================================================================================

OSPM may indicate support for multiple OS interface / behavior strings
if the operating system supports the behaviors. For example, a newer
version of an operating system may indicate support for strings from all
or some of the prior versions of that operating system.

\_OSI provides the platform with the ability to support new operating
system versions and their associated features when they become
available. OSPM can choose to expose new functionality based on the
\_OSI argument string. That is, OSPM can use the strings passed into
\_OSI to ensure compatibility between older platforms and newer
operating systems by maintaining known compatible behavior for a
platform. As such, it is recommended that \_OSI be evaluated by the
\\_SB.INI control method so that platform compatible behavior or
features are available early in operating system initialization.

Since feature group functionality may be dependent on OSPM
implementation, it may be required that OS vendor-defined strings be
checked before feature group strings.

Platform developers should consult OS vendor specific information for OS
vendor defined strings representing a set of OS interfaces and
behaviors. ACPI defined strings representing an operating system and an
ACPI feature group are listed in the following tables.

.. _osi-examples:

\_OSI Examples
$$$$$$$$$$$$$$

**Use of standard ACPI-defined feature group strings**:::

  Scope (_SB)
  {
    Name (PAD1, 0)
    Name (MDEV, 0)
    Method (_INI)
    {
      If (CondRefOf (\_OSI) // Ensure \_OSI exists in the OS
      {
        If (\_OSI ("Processor Aggregator Device")
        {
           Store (1, PAD1)
        }
        If (\_OSI ("Module Device")
        {
           // Expose PCI Root Bridge under Module Device –
           // OS support Module Device
           Store (0, MDEV1)
           Loadtable ("OEM1", "OEMID", "Table1")
        }
        Else
        {
          // Expose PCI Root Bridge under \\_SB –
          // OS does not support Module Device
          Store (1, MDEV1)
          Loadtable ("OEM2", "OEMID", "Table2")
        }
      }
    }
  }

**Use of OS vendor-defined feature group strings**::

  //
  // In this example, "Windows" is the OsVendorString, and the year strings
  // (2009, 2012, and 2105) are the vendor-defined FeatureGroupStrings
  //
  Scope (_SB)
  {
    Name (OSYS, 0x7D0) // Type of OS indicating supported features
    Method (_INI)
    {
      If (CondRefOf (\_OSI) // Ensure \_OSI exists in the OS
      {
        If (\_OSI ("Windows 2009")
        {
          Store (0x7D1, OSYS)
        }
        If (\_OSI ("Windows 2012")
        {
          Store (0x7D1, OSYS)
        }
        If (\_OSI ("Windows 2015")
        {
          Store (0x7D1, OSYS)
        }
      }
    }
  }

.. _os-os-name-object:

\\_OS (OS Name Object)
######################

This predefined object evaluates to a string that identifies the
operating system. In robust OSPM implementations, \\_OS evaluates
differently for each OS release. This may allow AML code to accommodate
differences in OSPM implementations. This value does not change with
different revisions of the AML interpreter.

**Arguments:**

None

**Return Value:**

A **String** containing the operating system name.

.. _rev-revision-data-object:

\\_REV (Revision Data Object)
#############################

This predefined object evaluates to an Integer (DWORD) representing the
revision of the ACPI Specification implemented by the specified \\_OS.

**Arguments:**

None

**Return Value:**

An **Integer** representing the revision of the currently executing ACPI
implementation.

  #.  Only ACPI 1 is supported, only 32-bit integers.
  #.  ACPI 2 or greater is supported. Both 32-bit and 64-bit integers are supported.

Actual integer width depends on the revision of the DSDT (revision < 2 means 32-bit. >= 2 means 64-bit).

Other values - Reserved


.. _dlm-devicelock-mutex:

\_DLM (DeviceLock Mutex)
########################

This object appears in a device scope when AML access to the device must
be synchronized with the OS environment. It is used in conjunction with
a standard Mutex object. With \_DLM, the standard Mutex provides
synchronization within the AML environment as usual, but also
synchronizes with the OS environment.

\_DLM evaluates to a package of packages, each containing a reference to
a Mutex and an optional resource template protected by the Mutex, If
only the Mutex name is specified, then the sharing rules (i.e. which
resources are protected by the lock) are defined by a predefined
contract between the AML and the OS device driver. If the resource
template is specified, then only those resources within the resource
template are protected.

**Arguments:**

None

**Return Value:**

A variable-length **Package** containing sub-\ **packages** of Mutex
**References** and resource templates. The resource template in each
subpackage is optional.

**Return Value Information**::

  Package {
    DeviceLockInfo [0] // **Package**
    . . .
    DeviceLockInfo [n] **// Package**
  }

Each variable-length DeviceLockInfo sub-\ **Package** contains either
one element or 2 elements, as described below::

  Package {
    DeviceLockMutex // **Reference** to a Mutex object
    Resources // **Buffer** or **Reference** (Resource Template)
  }


.. Table:: DeviceLockInfo Package Values
   :name: devicelockinfo-package-values



   =============== ===================================== ======================================================================================================================
   Element         Object Type                           Description
   DeviceLockMutex Reference                             A reference to the mutex that is to be shared between the AML code and the host operating system.
   Resources       **Buffer** (or reference to a Buffer) Optional. Contains a Resource Template that describes the resources that are to be protected by the Device Lock Mutex.
   =============== ===================================== ======================================================================================================================

**Example**::

  Device (DEV1)
  {
    Mutex (MTX1, 0)
    Name (RES1, ResourceTemplate ()
    {
      I2cSerialBusV2 (0x0400, DeviceInitiated, 0x00001000,
        AddressingMode10Bit, "\\_SB.DEV1",
        0, ResourceConsumer, I2C1)
    })
 
    Name (_DLM, Package (1)
    {
      Package (2)
      {
        MTX1,
        RES1
      }
    })
  }

  Device (DEV2)
  {
    Mutex (MTX2, 0)
    Mutex (MTX3, 0)
    Name (_DLM, Package (2)
    {
      Package (2)
      {
        \\DEV2.MTX2,
        ResourceTemplate ()
        {
          I2cSerialBusV2 (0x0400, DeviceInitiated, 0x00001000,
            AddressingMode10Bit, "\\_SB.DEV2",
            0, ResourceConsumer, I2C2)
        }
      },
      Package (1) // Optional resource not needed
      {
        \\DEV2.MTX3
      }
    })
  }
