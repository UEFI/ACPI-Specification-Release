.. highlight:: none

.. _device-identification-objects:

Device Identification Objects
------------------------------

Device identification objects associate each platform device with a Plug
and Play device ID for each device. All the device identification
objects are listed in the table below:

.. list-table:: Device Identification Objects
   :name: device-identification-objects-table
   :widths: 5 30

   - 
      - Object
      - Description
   - 
      - \_ADR
      - Object that evaluates to a device's address on its parent bus.
   - 
      - \_CID
      - Object that evaluates to a device's Plug and Play-compatible ID list.
   - 
      - \_CLS
      - Object that evaluates to a package of coded device-class information.
   - 
      - \_DDN
      - Object that associates a logical software name (for example, COM1) with a device.
   - 
      - \_HID
      - Object that evaluates to a device's Plug and Play hardware ID.
   - 
      - \_HRV
      - Object that evaluates to an integer hardware revision number.
   - 
      - \_MLS
      - Object that provides a human readable description of a device in multiple languages.
   - 
      - \_PLD
      - Object that provides physical location description information.
   - 
      - \_SUB
      - Object that evaluates to a device's Plug and Play subsystem ID.
   - 
      - \_SUN
      - Object that evaluates to the slot-unique ID number for a slot.
   - 
      - \_STR
      - Object that contains a Unicode identifier for a device. Can also be used for thermal zones.
   - 
      - \_UID
      - Object that specifies a device's unique persistent ID, or a control method that generates it.

For any device that is on a non-enumerable type of bus (for example, an
ISA bus), OSPM enumerates the devices' identifier(s) and the ACPI system
firmware must supply an \_HID object (plus one or more optional objects
such as \_CID, \_CLS, \_HRV, \_SUB) for each device to enable OSPM to do
that. For devices on an enumerable type of bus, such as a PCI bus, the
ACPI system must identify which device on the enumerable bus is
identified by a particular address; the ACPI system firmware must supply
an \_ADR object for each device to enable this. A device object must
contain either an \_HID object or an \_ADR object, but must not
contain both.

If any of these objects are implemented as control methods, these
methods may depend on operation regions. Since the control methods may
be evaluated before an operation region provider becomes available, the
control method must be structured to execute in the absence of the
operation region provider. (_REG methods notify the platform runtime
firmware of the presence of operation region providers.) When a control
method cannot determine the current state of the hardware due to a lack
of operation region provider, it is recommended that the control method
should return the condition that was true at the time that control
passed from the platform boot firmware to the OS. (The control method
should return a default, boot value).


.. _adr-address:

\_ADR (Address)
################

This object is used to supply OSPM with the address of a device on its
parent bus. An \_ADR object must be used when specifying the address of
any device on a bus that has a standard enumeration algorithm (see
:ref:`configuration-and-plug-and-play`, for the situations when these devices
do appear in the ACPI namespace). The \_ADR object is valid only within an 
Augmented Device Descriptor.

**Arguments:**
   
   None  

**Return Value:**
   
   An **Integer** containing the address of the device
   
   An \_ADR object can be used to provide capabilities to the specified
   address even if a device is not present. This allows the system to
   provide capabilities to a slot on the parent bus.

   OSPM infers the parent bus and segment from the location of the \_ADR
   object's device package in the ACPI namespace. For more information
   about the positioning of device packages in the ACPI namespace, see :ref:`device-declare-device-package` 

   \_ADR object information must be static and can be defined for the following bus types listed in :ref:`adr-object-address-encodings`.

.. list-table:: ADR Object Address Encodings
   :name: adr-object-address-encodings
   :widths: 30 70
   :header-rows: 1

   - 
      - BUS
      - Address Encoding
   - 
      - EISA
      - EISA slot number 0-F
   - 
      - Floppy Bus
      - Drive select values used for programming the floppy controller to access the specified INT13 unit number. The \_ADR Objects should be sorted based on drive select encoding from 0-3.
   - 
      - I3C
      - Bits [63:52] - Reserved
		
        Bits [51:48] - Master Instance
		
        Bits [47:0] - I3C Device Provisional ID, following encoding defined in the `MIPI Specification for I3C <https://mipi.org/specifications/i3c-sensor-specification>`_. 
		
        If an I3C device supports a static address instead of a Provisional ID, then bits [47:7] are Reserved (zero), and bits [6:0] are the 7-bit static address.
		
   - 
      - IDE Controller
      - 0-Primary Channel, 1-Secondary Channel
   - 
      - IDE Channel
      - 0-Master drive, 1-Slave drive
   - 
      - Intel® High Definition Audio
      -  
        High word - SDI (Serial Data In) ID of the codec that contains the function group.
        Low word - Node ID of the function group.
   - 
      - PCI
      - High word-Device #, Low word-Function #. (for example, device 3, function 2 is 0x00030002). To refer to all the functions on a device #, use a function number of FFFF).
   - 
      - PCMCIA
      - Socket #; 0-First Socket
   - 
      - PC CARD
      - Socket #; 0-First Socket
   - 
      - Serial ATA
      - SATA Port: High word--Root port #, Low word--port number off of a SATA port multiplier, or 0xFFFF if no port multiplier attached. (For example, root port 2 would be 0x0002FFFF. If instead a port multiplier had been attached to root port 2, the ports connected to the multiplier would be encoded 0x00020000, 0x00020001, etc.) The value 0xFFFFFFFF is reserved.
   - 
      - SMBus
      - Lowest Slave Address
   - 
      - USB Root HUB
      - Only one child of the host controller. It must have an \_ADR of 0. No other children or values of \_ADR are allowed.
   - 
      - USB Ports
      - Port number (1-n)
   - 
      - SDIO Bus
      - High word - Slot number (0-First Slot) Low word - Function number (see SD specification for definitions.)
   - 
      - NVDIMM
      - NFIT Device handle as defined by the :ref:`nvdimm-region-mapping-structure`


.. _cid-compatible-id:

\_CID (Compatible ID)
#####################

This optional object is used to supply OSPM with a device's Plug and
Play-Compatible Device ID. Use \_CID objects when a device has no other
defined hardware standard method to report its compatible IDs.
The \_CID object is valid only within a Full Device Descriptor. 
An \_HID object must also be present.

**Arguments:**
   
  None

**Return Value:**
   
  An **Integer** or **String** containing a single CID *or* a **Package** containing a list of CIDs

  A \_CID object evaluates to either:

    *  A single Compatible Device ID
    *  A package of Compatible Device IDs for the device -- in the order of preference, highest preference first.

  Each Compatible Device ID must be either:

    *  A valid HID value (a 32-bit compressed EISA type ID or a string such as "ACPI0004").
    *  A string that uses a bus-specific nomenclature. For example, \_CID can be used to specify the PCI ID. The format of a PCI ID string is one of the following:: 

         "PCI\CC_ccss"
         "PCI\CC_ccsspp"
         "PCI\VEN_vvvv&DEV_dddd&SUBSYS_ssssssss&REV_rr"
         "PCI\VEN_vvvv&DEV_dddd&SUBSYS_ssssssss"
         "PCI\VEN_vvvv&DEV_dddd&REV_rr"
         "PCI\VEN_vvvv&DEV_dddd"

       Where::

          cc       - hexadecimal representation of the Class Code byte
          ss       - hexadecimal representation of the Subclass Code byte
          pp       - hexadecimal representation of the Programming Interface byte
          vvvv     - hexadecimal representation of the Vendor ID
          dddd     - hexadecimal representation of the Device ID
          ssssssss - hexadecimal representation of the Subsystem ID
          rr       - hexadecimal representation of the Revision byte

A compatible ID retrieved from a \_CID object is only meaningful if it is a non-NULL value.


.. _example-asl:

**Example ASL**::

   Device (XYZ) {
     Name (_HID, EISAID ("PNP0303")) // PC Keyboard Controller
     Name (_CID, EISAID ("PNP030B"))
   }


.. _cls-class-code:

\_CLS (Class Code)
###################

This object is used to supply OSPM with the PCI-defined base-class, sub-class and programming interface for a device. This object is optional. However, it may be useful for loading generic drivers on
hardware that is compatible with PCI -defined device classes, but that is not implemented on the PCI bus (and is therefore enumerated by ACPI.)

**Arguments:**
   
   None

**Return Value:**

   A **Package** containing the PCI -defined class information as a list of **Integers**::

      Package(3) {<base-class code>, <sub-class code>, <Programming Interface code>}

A list of available class codes and programming interface codes is
provided by the PCI SIG. See "PCI Code and ID Assignment Specification",
available from "Links to ACPI-Related Documents" (*http://uefi.org/acpi* ) under the heading "PCI Code and ID Assignment
Specification

**Example ASL:**

.. code-block-asl::

   Device(SATA) //AHCI- compatible SATA controller
      {
      Name(_HID, "...")
      Name(_CLS, Package (3)
         {
         0x01, // Base Class (01h == Mass Storage)
         0x06, // Sub-Class (06h == SATA)
         0x01, // Programming Interface (01h == AHCI)
         })
      Name(_CRS, ResourceTemplate()
         {
         ... // AHCI-defined system resources
         })
      }


.. _ddn-dos-device-name:

\_DDN (DOS Device Name)
########################

This object is used to associate a logical name (for example, COM1) with
a device. This name can be used by applications to connect to the
device.

**Arguments:**

   None

**Return Value:**

   A **String** containing the DOS device name


.. _hid-hardware-id:

\_HID (Hardware ID)
####################

This object is used to supply OSPM with the device's PNP ID or ACPI
ID.  

.. seealso::

   PNP ID and ACPI ID Registry is at *http://www.uefi.org/PNP_ACPI_Registry* .

When describing a platform, use of any \_HID objects is optional.
However, a \_HID object must be used to describe any device that will be
enumerated by OSPM. OSPM only enumerates a device when no bus enumerator
can detect the device ID. For example, devices on an ISA bus are
enumerated by OSPM. Use the \_ADR object to describe devices enumerated
by bus enumerators other than OSPM. The \_HID object is valid only within 
a Full Device Descriptor.

**Arguments:**

   None

**Return Value:**

   An **Integer** or **String** containing the HID

      A \_HID object evaluates to either a numeric 32-bit compressed EISA type
      ID or a string. If a string, the format must be an alphanumeric PNP or
      ACPI ID with no asterisk or other leading characters.

      A valid PNP ID must be of the form "AAA####" where A is an uppercase
      letter and # is a hex digit. A valid ACPI ID must be of the form
      "NNNN####" where N is an uppercase letter or a digit ('0'-'9') and # is
      a hex digit. This specification reserves the string "ACPI" for use only
      with devices defined herein. It further reserves all strings
      representing 4 HEX digits for exclusive use with PCI-assigned Vendor
      IDs.

**Example ASL:**

.. code-block-asl::

   Name (_HID, EISAID ("PNP0C0C")) // Control-Method Power Button
   Name (_HID, EISAID ("INT0800")) // Firmware Hub
   Name (_HID, "ACPI0003") // AC adapter device
   Name (_HID, "MSFT0003") // Vendor-defined device
   Name (_HID, "80860003") // PCI-assigned device identifier


.. _hrv-hardware-revision:

\_HRV (Hardware Revision)
##########################

This object is used to supply OSPM with the device's hardware revision.
The use of \_HRV is optional.

**Arguments:**

   None

**Return Value:**

   An **Integer (DWORD)** containing the hardware revision number

**Example ASL**::

   Name (_HRV, 0x0003) // Revision number 3 of this hardware device


.. _mls-multiple-language-string:

\_MLS (Multiple Language String)
##########################################

The \_MLS object provides OSPM a human readable description of a device
in multiple languages. This information may be provided to the end user
when the OSPM is unable to get any other information about this device.
Although this functionality is also provided by the \_STR object, \_MLS
expands that functionality and provides vendors with the capability to
provide multiple strings in multiple languages. The \_MLS object
evaluates to a package of packages. Each sub-package consists of a
Language identifier and corresponding unicode string for a given locale.
Specifying a language identifier allows OSPM to easily determine if
support for displaying the Unicode string is available. OSPM can use
this information to determine whether or not to display the device
string, or which string is appropriate for a user's preferred locale.

It is assumed that OSPM will always support the primary English locale
to accommodate English embedded in a non-English string, such as a brand
name.

If OSPM doesn't support the specific sub-language ID it may choose to
use the primary language ID for displaying device text.

**Arguments:**

   None

**Return Value:**

   A variable-length **Package** containing a list of language descriptor
   **Packages** as described below.

**Return Value Information**::

   Package {
      LanguageDescriptor[0] // Package
      LanguageDescriptor[n] // Package
   }

Each Language Descriptor sub-Package contains the elements described below::

   Package {
      LanguageId // String
      UnicodeDescription // Buffer
   }

*LanguageId* is a string identifying the language. 
This string follows the format specified in the Internet RFC 3066 document (Tags for the
Identification of Languages). In addition to supporting the existing
strings in RFC 3066, the table below lists aliases that are also supported.

.. list-table:: Additional Language ID Alias Strings
   :name: additional-language-id-alias-strings
   
   - 
      - RFC String
      - Supported Alias String
   - 
      - zh-Hans
      - zh-chs
   - 
      - zh-Hant
      - zh-cht

*UnicodeDescription* is a Buffer containing a Unicode (UTF-16) string.
This string contains the language-specific description of the device
corresponding to the LanguageID. The Unicode() ASL macro can be used to
create this Buffer.

**Example**::

      Device (XYZ) {
         Name (_ADR, 0x00020001)
         Name ( \_MLS, Package(){(2){"en", Unicode("ACME super DVD controller")}})
      }


.. _pld-physical-location-of-device:

\_PLD (Physical Location of Device)
######################################

This optional object is a method that conveys to OSPM a general
description of the physical location of a device's external connection
point. The \_PLD may be child object for any ACPI Namespace object the
system wants to describe. This information can be used by system
software to describe to the user which specific connector or device
input mechanism may be used for a given task or may need user
intervention for correct operation. The \_PLD should only be evaluated
when its parent device is present as indicated by the device's presence
mechanism (i.e. \_STA or other)

An externally exposed device connection point can reside on any surface
of a system's housing. The respective surfaces of a system's housing are
identified by the "Panel" field (described below). The \_PLD method
returns data to describe the location of where the device's connection
point resides and a Shape (described below) that may be rendered at that
position. One physical device may have several connection points. A
\_PLD describes the offset and rotation of a single device connection
point from an "origin" that resides in the lower left hand corner of its
Panel.

All Panel references (Top, Bottom, Right, Left, etc.) are interpreted as
though the user is facing the front of the system. For handheld mobile
devices, the front panel is the one holding the display screen, and its
origin is in the lower-left corner when the display is viewed in the
Portrait orientation. For example, the Right Panel is the right side of
the system as viewed from the front.

All "origin" references for a Panel are interpreted as its lower left
corner when the user is facing the respective Panel. The Top Panel shall
be viewed with the system is viewed resting on its Front Panel, and the
Bottom Panel shall be viewed with the system resting on its Back Panel.
All other Panels shall be viewed with the system resting on its Bottom
Panel. See :ref:`system-panel-and-panel-origin-positions` for more information.

.. figure:: Device_Configuration-2.png
   :scale: 20 %
   :name: system-panel-and-panel-origin-positions

   **System Panel and Panel Origin Positions**

The data bits also assume that if the system is capable of opening up
like a laptop that the device may exist on the base of the laptop system
or on the lid. In the case of the latter, the "Lid" bit (described
below) should be set indicating the device connection point is on the
lid. If the device is on the lid, the description describes the device's
connection point location when the system is opened with the lid up. If
the device connection point is not on the lid, then the description
describes the device's connection point location when the system with
the lid closed.

.. figure:: Device_Configuration-3.png
   :scale: 20 %
   :name: laptop-panel-and-panel-origin-position

   **Laptop Panel and Panel Origin Positions** 

To render a view of a system Panel, all \_PLDs that define the same
Panel and Lid values are collected. The \_PLDs are then sorted by the
value of their Order field and the view of the panel is rendered by
drawing the shapes of each connection point (in their correct Shape,
Color, Horizontal Offset, Vertical Offset, Width, Height, and
Orientation) starting with all Order = 0 \_PLDs first. Refer to
:ref:`pld-back-panel-rendering` for an example.

The location of a device connection point may change as a result of the
system connecting or disconnecting to a docking station or a port
replicator. As such, Notify event of type 0x09 will cause OSPM to
re-evaluate the \_PLD object residing under the particular device
notified. If a platform is unable to detect the change of connecting or
disconnecting to a docking station or port replicator, a \_PLD object
should not be used to describe the device connection points that will
change location after such an event.

**Arguments:**  
                
   None   

**Return Value:** 

   A variable-length **Package** containing a list of **Buffers**

This method returns a **package** containing a single or multiple buffer entries. At least one buffer entry must be returned using the bit definitions below.

.. list-table:: Buffer 0 Return Value
   :name: buffer-0-return-value
   :widths: 15 30 10 10 10 10
   :class: longtable

   - 
      - Name
      - Definition
      - DWORD
      - Bit Offset (DWORD)
      - Bit Offset (Buffer)
      - Length (bits)
   -
      - Revision
      - The current Revision is 0x2
      - 0
      - 0
      - 0
      - 7
   - 
      - Ignore Color
      - If this bit is set, the Color field is ignored, as the color is unknown.
      - 0
      - 7
      - 7
      - 1
   - 
      - Color
      - | 24-bit RGB value for the color of the device connection point:
        | Bits [15:8]=red value
        | Bits [23:16]=green value
        | Bits [31:24]=blue value
      - 0
      - 8
      - 8
      - 24
   - 
      - Width
      - Width of the widest point of the device connection point, in millimeters
      - 1
      - 0
      - 32
      - 16
   - 
      - Height
      - Height of the tallest point of the device connection point, in millimeters
      - 1
      - 16
      - 48
      - 16
   - 
      - User Visible
      - Set if the device connection point can be seen by the user without disassembly.
      - 2
      - 0
      - 64
      - 1
   - 
      - Dock
      - Set if the device connection point resides in a docking station or port replicator.
      - 2
      -  
      - 65
      - 1
   - 
      - Lid
      - Set if this device connection point resides on the lid of laptop system.
      - 2
      -  
      - 66
      - 1
   - 
      - Panel
      - | Describes which panel surface of the system's housing the device connection point resides on:
        | 0 - Top
        | 1 - Bottom
        | 2 - Left
        | 3 - Right
        | 4 - Front
        | 5 - Back
        | 6 - Unknown (Vertical Position and Horizontal Position will be ignored)
      - 2
      -  
      - 67
      - 3
   - 
      - Vertical Position on the panel where the device connection point resides
      - | 0 - Upper
        | 1 - Center
        | 2 - Lower
      - 2
      -  
      - 70
      - 2
   - 
      - Horizontal Position on the panel where the device connection point resides.
      -  
      - 2
      -  
      - 72
      - 2
   - 
      - Shape
      - | Describes the shape of the device connection point. The Width and Height fields may be used to distort a shape, e.g. A Round shape will look like an Oval shape if the Width and Height are not equal. And a Vertical Rectangle or Horizontal Rectangle may look like a square if Width and Height are equal. See :ref:`Default-Shape-Definitions`:
        | 0 - Round
        | 1 - Oval
        | 2 - Square
        | 3 - Vertical Rectangle
        | 4 - Horizontal Rectangle
        | 5 - Vertical Trapezoid
        | 6 - Horizontal Trapezoid
        | 7 - Unknown - Shape rendered as a Rectangle with dotted lines
        | 8 - Chamfered
        | 15:9 - *Reserved*
      - 2
      -  
      - 74
      - 4
   - 
      - Group Orientation
      - if Set, indicates vertical grouping, otherwise horizontal is assumed.
      - 2
      -  
      - 78
      - 1
   - 
      - Group Token
      - Unique numerical value identifying a group.
      - 2
      -  
      - 79
      - 1
   - 
      - Group Position
      - Identifies this device connection point's position in the group (i.e. 1st, 2nd)
      - 2
      -  
      - 87
      - 8
   - 
      - Bay
      - Set if describing a device in a bay or if device connection point is a bay.
      - 2
      -  
      - 95
      - 1
   - 
      - Ejectable
      - Set if the device is ejectable. Indicates ejectability in the absence of \_EJx objects.
      - 2
      -  
      - 96
      - 1
   - 
      - OSPM Ejection required
      - OSPM Ejection required: Set if OSPM needs to be involved with ejection process. User-operated physical hardware ejection is not possible.
      - 2
      -  
      - 97
      - 1
   - 
      - Cabinet Number
      - For single cabinet system, this field is always 0.
      - 2
      -  
      - 98
      - 8
   - 
      - Card Cage Number
      - For single card cage system, this field is always 0.
      - 2
      -  
      - 106
      - 8
   - 
      - Reference
      - if Set, this \_PLD defines a "reference" shape that is used to help orient the user with respect to the other shapes when rendering \_PLDs.
      - 2
      -  
      - 114
      - 1
   - 
      - Rotation
      - | Rotates the Shape clockwise in 45 degree steps around its origin where:
        | 0 - 0°
        | 1 - 45°
        | 2 - 90°
        | 3 - 135°
        | 4 - 180°
        | 5 - 225°
        | 6 - 270°
        | 7 - 315°
      - 2
      -  
      - 115
      - 4
   - 
      - Order
      - | Identifies the drawing order of the connection point described by a \_PLD:
        | Order = 0 connection points are drawn before Order = 1 connection points. 
        | Order = 1 before Order = 2, and so on. 
        | Order = 31 connection points are drawn last. 
        | Order should always start at 0 and be consecutively assigned.
      - 2
      -  
      - 119
      - 5
   - 
      - Reserved
      - Reserved, must contain a value of 0.
      - 2
      -  
      - 124
      - 4
   - 
      - Vertical Offset
      - Offset of Shape Origin from Panel Origin (in mm). A value of 0xFFFFFFFF indicates that this field is not supplied.
      - 2
      -  
      - 128
      - 16
   - 
      - Horizontal Offset
      - Offset of Shape Origin from Panel Origin (in mm). A value of 0xFFFFFFFF indicates that this field is not supplied.
      - 2
      -  
      - 144
      - 16

.. Note:: All additional buffer entries returned may contain OEM-specific data, but must begin in a {GUID, data} pair. These additional data may provide complimentary physical location information specific to certain systems or class of machines.


.. figure:: Device_Configuration-4.png
   :name: default-shape-definitions

   **Default Shape Definitions**


**Buffers 1–N Return Value (Optional)**:

- Buffer 1 Bit [127:0] - GUID 1
- Buffer 2 Bit [127:0] - Data 1
- Buffer 3 Bit [127:0] - GUID 2
- Buffer 4 Bit [127:0] - Data 2
- etc.


:ref:`pld-back-panel-rendering` provides an example of a rendering of the external device connection
points that may be conveyed to the user by \_PLD information. Note that
three \_PLDs (System Back Panel, Power Supply, and Motherboard (MB)
Connector Area) that are associated with the System Bus tree (_SB)
object. Their Reference flag is set indicating that are used to provide
the user with visual queues for identifying the relative locations of
the other device connection points.

The connection points (C1 through C16) are defined by \_PLD objects
found in the System bus tree.

The following connection points all have their Panel and Lid fields set
to Back and 0, respectively. And the Reference flag of the System Back
Panel, Power Supply, and MB Connector Area connection points are set to
1. in this example are used to render :ref:`pld-back-panel-rendering`:

.. list-table:: PLD Back Panel Example Settings
   :name: pld-back-panel-example-settings
   :widths: auto

   - 
      - Name
      - Ignore Color
      - R
      - G
      - B
      - Width
      - Height
      - VOff
      - HOff
      - Shape
      - Notation
      - Goup Position
      - Rotation
   - 
      - Back Panel
      - Yes
      - 0
      - 0
      - 0
      - 2032
      - 4318
      - 0
      - 0
      - V Rect
      -  
      - 1
      - 0
   - 
      - MB Conn area
      - Yes
      - 0
      - 0
      - 0
      - 445
      - 1556
      - 1588
      - 127
      - V Rect
      -  
      - 2
      - 0
   - 
      - Power Supply
      - Yes
      - 0
      - 0
      - 0
      - 1524
      - 889
      - 3302
      - 127
      - H Rect
      -  
      - 2
      - 0
   - 
      - USB Port 1
      - No
      - 0
      - 0
      - 0
      - 125
      - 52
      - 2223
      - 159
      - H Rect
      - C1
      - 3
      - 90
   - 
      - USB Port 2
      - No
      - 0
      - 0
      - 0
      - 125
      - 52
      - 2223
      - 254
      - H Rect
      - C2
      - 3
      - 90
   - 
      - USB Port 3
      - No
      - 0
      - 0
      - 0
      - 125
      - 52
      - 2223
      - 350
      - H Rect
      - C3
      - 3
      - 90
   - 
      - USB Port 4
      - No
      - 0
      - 0
      - 0
      - 125
      - 52
      - 2223
      - 445
      - H Rect
      - C4
      - 3
      - 90
   - 
      - USB Port 5
      - No
      - 0
      - 0
      - 0
      - 125
      - 52
      - 2007
      - 159
      - H Rect
      - C5
      - 3
      - 90
   - 
      - USB Port 6
      - No
      - 0
      - 0
      - 0
      - 125
      - 52
      - 2007
      - 254
      - H Rect
      - C6
      - 3
      - 90
   - 
      - Ethernet
      - No
      - 0
      - 0
      - 0
      - 157
      - 171
      - 2007
      - 350
      - V Rect
      - C7
      - 3
      - 90
   - 
      - Audio 1
      - No
      - FF
      - FF
      - FF
      - 127
      - 127
      - 1945
      - 151
      - Round
      - C8
      - 3
      - 90
   - 
      - Audio 2
      - No
      - 151
      - 247
      - 127
      - 127
      - 127
      - 1945
      - 286
      - Round
      - C9
      - 3
      - 90
   - 
      - Audio 3
      - No
      - 0
      - 0
      - 0
      - 127
      - 127
      - 1945
      - 427
      - Round
      - C10
      - 3
      - 90
   - 
      - SPDIF
      - No
      - 0
      - 0
      - 0
      - 112
      - 126
      - 1756
      - 176
      - V Trap
      - C11
      - 3
      - 90
   - 
      - Audio 4
      - No
      - 0
      - FF
      - 0
      - 127
      - 127
      - 1765
      - 288
      - Round
      - C12
      - 3
      - 90
   - 
      - Audio 5
      - No
      - 0
      - 0
      - FF
      - 127
      - 127
      - 1765
      - 429
      - Round
      - C13
      - 3
      - 90
   - 
      - SATA
      - No
      - 0
      - 0
      - 0
      - 239
      - 88
      - 3091
      - 159
      - H Rect
      - C14
      - 3
      - 90
   - 
      - 1394
      - No
      - 0
      - 0
      - 0
      - 112
      - 159
      - 2890
      - 254
      - H Trap
      - C15
      - 3
      - 0
   - 
      - Coax
      - No
      - 0
      - 0
      - 0
      - 159
      - 159
      - 2842
      - 143
      - Round
      - C16
      - 3
      - 90
   - 
      - PCI 1
      - No
      - 0
      - 0
      - 0
      - 1016
      - 127
      - 127
      - 127
      - H Rect
      - 1
      - 3
      - 0
   - 
      - PCI 2
      - No
      - 0
      - 0
      - 0
      - 1016
      - 127
      - 334
      - 127
      - H Rect
      - 2
      - 3
      - 0
   - 
      - PCI 3
      - No
      - 0
      - 0
      - 0
      - 1016
      - 127
      - 540
      - 127
      - H Rect
      - 3
      - 3
      - 0
   - 
      - PCI 4
      - No
      - 0
      - 0
      - 0
      - 1016
      - 127
      - 747
      - 127
      - H Rect
      - 4
      - 3
      - 0
   - 
      - PCI 5
      - No
      - 0
      - 0
      - 0
      - 1016
      - 127
      - 953
      - 127
      - H Rect
      - 5
      - 3
      - 0
   - 
      - PCI 6
      - No
      - 0
      - 0
      - 0
      - 1016
      - 127
      - 1159
      - 127
      - H Rect
      - 6
      - 3
      - 0
   - 
      - PCI 7
      - No
      - 0
      - 0
      - 0
      - 1016
      - 127
      - 1366
      - 127
      - H Rect
      - 7
      - 3
      - 0


Note that the origin is in the lower left hand corner of the Back Panel,
where positive Horizontal and Vertical Offset values are to the right
and up, respectively.


.. figure:: Device_Configuration-5.png
   :scale: 33 %
   :name: pld-back-panel-rendering

   **PLD Back Panel Rendering**


.. _sub-subsystem-id:

\_SUB (Subsystem ID)
##############################

This object is used to supply OSPM with the device's Subsystem ID. The
use of \_SUB is optional.

**Arguments:**

   None

**Return Value:**

   A String containing the SUB

   A \_SUB object evaluates to a string and the format must be a valid PNP
   or ACPI ID with no asterisk or other leading characters.

   See the definition of \_HID (:ref:`hid-hardware-id` ) for the definition of
   PNP and ACPI ID strings.

 **Example ASL**::

      Name (_SUB, "MSFT3000") // Vendor-defined subsystem


.. _str-string:

\_STR (String)
########################

The \_STR object evaluates to a Unicode string that describes the device
or thermal zone. It may be used by an OS to provide information to an
end user. This information is particularly valuable when no other
information is available.

**Arguments:**

   None

**Return Value:**

   A **Buffer** containing a Unicode string that describes the device

**Example ASL**::

      Device (XYZ) {
         Name (_ADR, 0x00020001)
         Name (_STR, Unicode ("ACME super DVD controller"))
      }

Then, when all else fails, an OS can use the info included in the \_STR object to describe the hardware to the user.


.. _sun-slot-user-number:

\_SUN (Slot User Number)
#########################

\_SUN is an object that evaluates to the slot-unique ID number for a
slot. \_SUN is used by OSPM UI to identify slots for the user. For
example, this can be used for battery slots, PCI slots, PCMCIA slots, or
swappable bay slots to inform the user of what devices are in each slot.
\_SUN evaluates to an integer that is the number to be used in the user
interface.

**Arguments:**

   None

**Return Value:**

   An **Integer** containing the slot's unique ID

   The \_SUN value is required to be unique among the slots of the same
   type. It is also recommended that this number match the slot number
   printed on the physical slot whenever possible.


.. _uid-unique-id:

\_UID (Unique ID)
##################

This object provides OSPM with a logical device ID that does not change
across reboots. This object is optional, but is required when the device
has no other way to report a persistent unique device ID. The \_UID must
be unique across all devices with either a common \_HID or \_CID. This
is because a device needs to be uniquely identified to the OSPM, which
may match on either a \_HID or a \_CID to identify the device. The
uniqueness match must be true regardless of whether the OSPM uses the
\_HID or the \_CID. OSPM typically uses the unique device ID to ensure
that the device-specific information, such as network protocol binding
information, is remembered for the device even if its relative location
changes. For most integrated devices, this object contains a unique
identifier.

In general, a \_UID object evaluates to either a numeric value or a string. However, when defining an object with an \_HID of ACPI0007 (processor definition objects), the \_UID object must return an integer. This integer is used as an identifier in the MADT, PPTT and other tables to connect non-enumerable devices to a processor object. When a string is used in these cases, there is no mechanism for connecting these devices.

**Arguments:**

   None

**Return Value:**

   An **Integer** or **String** containing the Unique ID
