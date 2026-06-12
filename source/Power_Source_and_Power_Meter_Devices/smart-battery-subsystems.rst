.. _smart-battery-subsystems:

Smart Battery Subsystems
--------------------------

The Smart Battery subsystem is defined by the:

-  System Management Bus Specification (SMBS)
-  Smart Battery Data Specification (SBDS)
-  Smart Battery Charger Specification (SBCS)
-  Smart Battery System Manager Specification (SBSM)
-  Smart Battery Selector Specification (SBSS)

An ACPI-compatible Smart Battery subsystem consists of:

-  An SMB-HC (CPU to SMB-HC) interface
-  At least one Smart Battery
-  A Smart Battery Charger
-  Either a Smart Battery System Manager or a Smart Battery Selector if
   more than one Smart Battery is supported

In such a subsystem, a standard way of communicating with a Smart
Battery and Smart Battery Charger is through the SMBus physical
protocols. The Smart Battery System Manager or Smart Battery Selector
provides event notification (battery insertion/removal, and so on) and
charger SMBus routing capability for any Smart Battery subsystem. A
typical Smart Battery subsystem is illustrated below:


.. figure:: Power_Source_and_Power_Meter_Devices-2.png
   :name: typical-smart-battery-subsystem-sbs

   **Typical Smart Battery Subsystem (SBS)**


SMBus defines a fixed 7-bit slave address per device. This means that
all batteries in the system have the same address (defined to be 0xB).
The slave addresses associated with Smart Battery subsystem components
are shown in the following table.


.. list-table:: **Example SMBus Device Slave Addresses**
   :name: example-smbus-device-slave-addresses
   :widths: auto

   *
     - **SMBus Device Description**
     - **SMBus Slave Address (A0-A6)**
   *
     - SMBus Host Slave Interface
     - 0x8
   *
     - Smart Battery Charger/Charger Selector or Charger System Manager
     - 0x9
   *
     - Smart Battery System Manager or Smart Battery Selector
     - 0xA
   *
     - Smart Battery
     - 0xB


Each SMBus device has up to 256 registers that are addressed through the
SMBus protocol's Command value. SMBus devices are addressed by providing
the slave address with the desired register's Command value. Each SMBus
register can have non-linear registers; that is, command register 1 can
have a 32-byte string, while command register 2 can have a byte, and
command register 3 can have a word.

The SMBus host slave interface provides a standard mechanism for the
host CPU to generate SMBus protocol commands that are required to
communicate with SMBus devices (in other words, the Smart Battery
components). ACPI defines such an SMB-HC that resides in embedded
controller address space; however, an OS can support any SMB-HC that has
a native SMB-HC device driver.

-  Event notification for battery insertion and removal
-  Event notification for AC power connected or disconnected
-  Status of which Smart Battery is communicating with the SMB-HC
-  Status of which Smart Battery(s) are powering the system
-  Status of which Smart Battery(s) are connected to the charger
-  Status of which Smart Batteries are present in the system
-  Event notification when the Smart Battery System Manager switches
   from one power source to another
-  Hardware-switching to an alternate Smart Battery when the Smart
   Battery supplying power runs low
-  Hardware switching between battery-powered and AC-powered powered
   operation  

The Smart Battery System Manager function can reside in a standalone
SMBus slave device (Smart Battery System Manager that responds to the
0xA slave address), may be present within a smart charger device (Smart
Battery Charger that responds to the 0x9 slave address), or may be
combined within the embedded controller (that responds to the 0xA slave
address). If both a Smart Battery Charger and a standalone Smart Battery
System Manager are present in the same Smart Battery subsystem, then the
driver assumes that the standalone Smart Battery System Manager is wired
to the batteries.

The Smart Battery charger is an SMBus device that provides a standard
programming model to control the charging of Smart Batteries present in
a Smart Battery subsystem. For single battery systems, the Smart Battery
Charger is also responsible for notifying the system of the battery and
AC status.

The Smart Battery provides intelligent chemistry-independent power to
the system. The Smart Battery is capable of informing the Smart Battery
charger of its charging requirements (which provides chemistry
independence) and providing battery status and alarm features needed for
platform battery management.


.. _acpi-smart-battery-status-change-notification-requirements:

ACPI Smart Battery Status Change Notification Requirements
################################################################

The Smart Battery System Manager, the Smart Battery Selector, and the
Smart Battery Charger each have an optional mechanism for notifying the
system that the battery configuration or AC status has changed. ACPI
requires that this interrupt mechanism be through the SMBus Alarm Notify
mechanism.

For systems using an embedded controller as the SMBus host, a battery
system device issues a status change notification by either mastering
the SMBus to send the notification directly to the SMBus host, or by
emulating it in the embedded controller. In either case, the process is
the same. After the notification is received or emulated, the embedded
controller asserts an SCI. The source of the SCI is identified by a GPE
that indicates the SCI was caused by the embedded controller. The
embedded controller's status register alarm bit is set, indicating that
the SMBus host received an alarm message. The Alarm Address Register
contains the address of the SMBus device that originated the alarm and
the Alarm Data Registers contain the contents of that device's status
register.


.. _smart-battery-charger:

Smart Battery Charger
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

This requires a Smart Battery Charger, on a battery or AC status change, 
to generate an SMBus Alarm Notify. The contents of the Smart Battery 
Charger's ChargerStatus() command register (0x13) is placed in the 
embedded controller's Alarm Data Registers, the Smart Battery Charger's 
slave address (*See Note Below*) (0x09) is placed in the embedded controller's Alarm 
Address Register and the EC's Status Register's Alarm bit is set. The 
embedded controller then asserts an SCI.

.. Note:: The 1.0 SMBus protocol specification is ambiguous 
   about the definition of the "slave address" written into the command 
   field of the host controller. In this case, the slave address is 
   actually the combination of the 7-bit slave address and the Write 
   protocol bit. Therefore, bit 0 of the initiating device's slave address 
   is aligned to bit 1 of the host controller's slave command register, 
   bit 1 of the slave address is aligned to bit 2 of the controller's 
   slave command register, and so on.


.. _smart-battery-charger-with-optional-system-manager-or-selector:

Smart Battery Charger with optional System Manager or Selector
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

A Smart Battery Charger that contains the optional System Manager or
Selector function (as indicated by the ChargerSpecInfo() command
register, 0x11, bit 4) is required to generate an SMBus Alarm Notify on
a battery or AC status change. The content of the Smart Battery Charger
with an optional System Manager, the BatterySystemState() command
register (0x21) (or in the case of an optional Selector, the
SelectorState() (0x01) ), is placed in the EC's Alarm Data Registers,
the Smart Battery Charger's slave address (0x09) is placed in the
embedded controller's Alarm Address Register, and the embedded
controller's Status Register's Alarm bit is set. The embedded controller
then asserts an SCI.


.. _smart-battery-system-manager:

Smart Battery System Manager
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

The Smart Battery System Manager is required to generate an SMBus Alarm
Notify on a battery or AC status change. The content of the Smart
Battery System Manager's BatterySystemState() command register (0x01) is
placed in the EC's Alarm Data Registers, the Smart Battery System
Manager's slave address (0x0A) is placed in the EC's Alarm Address
Register, and the embedded controller's Status Register's Alarm bit is
set. The embedded controller then asserts an SCI.


.. _smart-battery-selector:

Smart Battery Selector
$$$$$$$$$$$$$$$$$$$$$$$

The requirements for the Smart Battery Selector are the same as the
requirements for the Smart Battery System Manager, with the exception
that the contents of the SelectorState() command register (0x01) are
used instead of BatterySystemState(). The Smart Battery Selector is a
subset of the Smart Battery System Manager and does not have the added
support for simultaneous charge/discharge of multiple batteries. The
System Manager is the preferred implementation.


.. _smart-battery-objects:

Smart Battery Objects
######################

The Smart Battery subsystem requires a number of objects to define its
interface. These are summarized below:

.. list-table:: **Smart Battery Objects**
   :name: smart-battery-objects-table
   :widths: auto

   *
     - **Object**
     - **Description**
   *
     - \_HID
     - This is the hardware ID named object that contains a string. For Smart Battery subsystems, this object returns the value of "ACPI0002." This identifies the Smart Battery subsystem to the Smart Battery driver.
   *
     - \_SBS
     - This is the Smart Battery named object that contains a DWORD. This named object returns the configuration of the Smart Battery.
	 

.. _sbs-smart-battery-subsystem:

\_SBS (Smart Battery Subsystem)
#############################################

The \_SBS control method returns the configuration of the Smart Battery
subsystem. This named object returns a DWORD value with a number from 0
to 4. If the number of batteries is greater than 0, then the Smart
Battery driver assumes that a Smart Battery System Manager or Smart
Battery Selector is present. If 0, then the Smart Battery driver assumes
a single Smart Battery and neither a Smart Battery System Manager nor
Smart Battery Selector is present.

The DWORD returned by \_SBS is encoded as follows::

  0 - Maximum of one Smart Battery and no Smart Battery System Manager or Smart Battery Selector.
  1 - Maximum of one Smart Battery and a Smart Battery System Manager or Smart Battery Selector.
  2 - Maximum of two Smart Batteries and a Smart Battery System Manager or Smart Battery Selector.
  3 - Maximum of three Smart Batteries and a Smart Battery System Manager or Smart Battery Selector.
  4 - Maximum of four Smart Batteries and a Smart Battery System Manager or Smart Battery Selector.

**Arguments:**

None

**Return Value:**

An Integer containing the Smart Battery subsystem configuration::

  0 - Maximum 1 Smart Battery, system manager/selector not present
  1 - Maximum 1 Smart Battery, system manager/selector present
  2 - Maximum 2 Smart Batteries, system manager/selector present
  3 - Maximum 3 Smart Batteries, system manager/selector present
  4 - Maximum 4 Smart Batteries, system manager/selector present

The maximum number of batteries is for the entire system. Therefore, if
the platform is capable of supporting four batteries, but only two are
normally present in the system, then this field should return 4. Notice
that a value of 0 indicates a maximum support of one battery and there
is no Smart Battery System Manager or Smart Battery Selector present in
the system

As the SMBus is not an enumerable bus, all devices on the bus must be
declared in the ACPI name-space. As the Smart Battery driver understands
Smart Battery, Smart Battery Charger, and Smart Battery System Manager
or Smart Battery Selector; only a single device needs to be declared per
Smart Battery subsystem. The driver gets information about the subsystem
through the hardware ID (which defines a Smart Battery subsystem) and
the number of Smart Batteries supported on this subsystem (_SBS named
object). The ACPI Smart Battery table indicates the energy levels of the
platform at which the system should warn the user and then enter a
sleeping state. The Smart Battery driver then reflects these as
threshold alarms for the Smart Batteries.

A Smart Battery device declaration in the ACPI namespace requires the
\_GLK object if potentially contentious accesses to device resources are
performed by non-OS code. See :ref:`glk-global-lock` for details about the \_GLK object.


.. _example-single-smart-battery-subsystem:

Example: Single Smart Battery Subsystem
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

This section illustrates how to define a Smart Battery subsystem
containing a single Smart Battery and charger. The platform
implementation is illustrated below:


.. figure:: Power_Source_and_Power_Meter_Devices-3.png
   :name: single-smart-battery-subsystem

   **Single Smart Battery Subsystem**


In this example, the platform is using an SMB-HC that resides within the
embedded controller and meets the ACPI standard for an embedded
controller interface and SMB-HC interface. The embedded controller
interface sits at system I/O port addresses 0x62 and 0x66. The SMB-HC is
at base address 0x80 within embedded controller address space (as
defined by the ACPI embedded controller specification) and responds to
events on query value 0x30.

In this example the Smart Battery subsystem only supports a single Smart
Battery. The ASL code for describing this interface is shown below:

.. Code-block::

   Device (EC0) {
      Name (_HID, EISAID("PNP0C09"))
      Name (_CRS,
         ResourceTemplate () {                              // port 0x62 and 0x66
            IO (Decode16, 0x62, 0x62, 0, 1),
            IO (Decode16, 0x66, 0x66, 0, 1)
         }
      )
      Name (_GPE, 0)
      Device (SMB0) {
         Name (_HID, "ACPI0001")                            // Smart Battery Host Controller
         Name (_EC, 0x8030)                                 // EC offset (0x80), Query (0x30)
         Device (SBS0){                                     // Smart Battery Subsystem
            Name (_HID, "ACPI0002")                         // Smart Battery Subsystem ID
            Name(_SBS, 0x1)                                 // Indicates support for one battery
         }                                                  // end of SBS0
      }                                                     // end of SMB0
   }                                                        // end of EC

.. _multiple-smart-battery-subsystem-example:

Multiple Smart Battery Subsystem: Example
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

This section illustrates how to define a Smart Battery subsystem that
contains three Smart Batteries, a Smart Battery System Manager, and a
Smart Battery Charger. The platform implementation is illustrated below:


.. figure:: Power_Source_and_Power_Meter_Devices-4.png
   :name: smart-battery-subsystem

   **Smart Battery Subsystem**
   

In this example, the platform is using an SMB-HC that resides within the
embedded controller and meets the ACPI standard for an embedded
controller interface and SMB-HC interface. The embedded controller
interface sits at system I/O port addresses 0x100 and 0x101. The SMB-HC
resides at base address 0x90 within embedded controller address space
(as defined by the ACPI embedded controller specification) and responds
to events on query value 0x31.

In this example the Smart Battery subsystem supports three Smart
Batteries. The Smart Battery Charger and Smart Battery System Manager
reside within the embedded controller, meet the Smart Battery System
Manager and Smart Battery Charger interface specification, and respond
to their 7-bit addresses (0xA and 0x9 respectively). The ASL code for
describing this interface is shown below:

.. Code-block-asl::

   Device (EC1) {

   Name (_HID, EISAID("PNP0C09"))
      Name (_CRS,
         ResourceTemplate () {                           // port 0x100 and 0x101
            IO(Decode16, 0x100, 0x100, 0, 2)
         }
      )
      Name (_GPE, 1)
      Device (SMB1) {
         Name (_HID, "ACPI0001")                         // Smart Battery Host Controller
         Name (_EC, 0x9031)                              // EC offset (0x90), Query (0x31)
         Device (SBS1){                                  // Smart Battery Subsystem
            Name (_HID, "ACPI0002")                      // Smart Battery Subsystem ID
            Name (_SBS, 0x3)                             // Indicates support for three batteries
         } // end of SBS1
      } // end of SMB1
   } // end of EC


.. <end of file>