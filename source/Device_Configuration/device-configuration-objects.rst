.. _device-configuration-objects:

Device Configuration Objects
-----------------------------

This section describes objects that provide OSPM with device specific
information and allow OSPM to configure device operation and resource
utilization.

OSPM uses device configuration objects to configure hardware resources
for devices enumerated via ACPI. Device configuration objects provide
information about current and possible resource requirements, the
relationship between shared resources, and methods for configuring
hardware resources.

.. NOTE:: these objects must only be provided for devices that cannot be configured by any other hardware standard such as PCI, PCMCIA, and soon.

When OSPM enumerates a device, it calls \_PRS to determine the resource
requirements of the device. It may also call \_CRS to find the current
resource settings for the device. Using this information, the Plug and
Play system determines what resources the device should consume and sets
those resources by calling the device's \_SRS control method.

In ACPI, devices can consume resources (for example, legacy keyboards),
provide resources (for example, a proprietary PCI bridge), or do both.
Unless otherwise specified, resources for a device are assumed to be
taken from the nearest matching resource above the device in the device
hierarchy.

Some resources, however, may be shared amongst several devices. To
describe this, devices that share a resource (resource consumers) must
use the extended resource descriptors (0x7-0xA) described in :ref:`large-resource-data-type`. These descriptors point to a single device object
(resource producer) that claims the shared resource in its \_PRS. This
allows OSPM to clearly understand the resource dependencies in the
system and move all related devices together if it needs to change
resources. Furthermore, it allows OSPM to allocate resources only to
resource producers when devices that consume that resource appear.

The device configuration objects are listed in the table below. 

.. list-table:: **Device Configuration Objects**
   :name: device-configuration-objects-table
   :widths: 15 85

   *
     - **Object**
     - **Description**
   *
     - \_CCA
     - Cache Coherency Attribute -- specifies whether a device and its descendants support hardware managed cache coherency.
   *
     - \_CDM
     - Object that specifies a clock domain for a processor.
   *
     - \_CRS
     - Object that specifies a device's current resource settings, or a control method that generates such an object.
   *
     - \_DIS
     - Control method that disables a device.
   *
     - \_DMA
     - Object that specifies a device's current resources for DMA transactions.
   *
     - \_DSD
     - Object that evaluates to device specific information
   *
     - \_FIX
     - Object used to provide correlation between the fixed-hardware register blocks defined in the FADT and the devices that implement these fixed-hardware registers.
   *
     - \_GSB
     - Object that provides the Global System Interrupt Base for a hot-plugged I/O APIC device.
   *
     - \_HMA
     - Object that provides updated HMAT structures.
   *
     - \_HPP
     - Object that specifies the cache-line size, latency timer, SERR enable, and PERR enable values to be used when configuring a PCI device inserted into a hot-plug slot or initial configuration of a PCI device at system boot.
   *
     - \_HPX
     - Object that provides device parameters when configuring a PCI device inserted into a hot-plug slot or initial configuration of a PCI device at system boot. Supersedes \_HPP.
   *
     - \_MAT
     - Object that evaluates to a buffer of Interrupt Controller Structures.
   *
     - \_OSC
     - An object OSPM evaluates to convey specific software support / capabilities to the platform allowing the platform to configure itself appropriately.
   *
     - \_PRS
     - An object that specifies a device's possible resource settings, or a control method that generates such an object.
   *
     - \_PRT
     - Object that specifies the PCI interrupt routing table.
   *
     - \_PXM
     - Object that specifies a proximity domain for a device.
   *
     - \_SLI
     - Object that provides updated distance information for a system locality.
   *
     - \_SRS
     - Control method that sets a device's settings.


.. _cdm-clock-domain:

\_CDM (Clock Domain)
######################

This optional object conveys the processor clock domain to which a
processor belongs. A processor clock domain is a unique identifier
representing the hardware clock source providing the input clock for a
given set of processors. This clock source drives software accessible
internal counters, such as the Time Stamp Counter, in each processor.
Processor counters in the same clock domain are driven by the same
hardware clock source. In multi-processor platforms that utilize
multiple clock domains, such counters may exhibit drift when compared
against processor counters on different clock domains.

The \_CDM object evaluates to an integer that identifies the device as
belonging to a specific clock domain. OSPM assumes that two devices in
the same clock domain are connected to the same hardware clock.

**Arguments:**

    None

**Return Value:**

    An **Integer** (DWORD) containing a clock domain identifier.

In the case the platform does not convey any clock domain information to
OSPM via the SRAT or the \_CDM object, OSPM assumes all logical
processors to be on a common clock domain. If the platform defines \_CDM
object under a logical processor then it must define \_CDM objects under
all logical processors whose clock domain information is not provided
via the SRAT.


.. _crs-current-resource-settings:

\_CRS (Current Resource Settings)
##################################

This required object evaluates to a byte stream that describes the
system resources currently allocated to a device. Additionally, a bus
device must supply the resources that it decodes and can assign to its
children devices. If a device is disabled, then \_CRS returns a valid
resource template for the device, but the actual resource assignments in
the return byte stream are ignored. If the device is disabled when \_CRS
is called, it must remain disabled.

The format of the data contained in a \_CRS object follows the formats
defined in :ref:`resource-data-types-for-acpi`, which is a compatible extension of 
the Plug and Play BIOS Specification (see reference below).  The resource data is
provided as a series of data structures, with each of the resource data
structures having a unique tag or identifier. The resource descriptor
data structures specify the standard PC system resources, such as memory
address ranges, I/O ports, interrupts, and DMA channels.

.. seealso:: Plug and Play BIOS Specification Version 1.0A, May 5, 1994, Compaq Computer Corp., Intel Corp., Phoenix Technologies Ltd.

.. note: the PNBIOS document can be found online at http://www.osdever.net/documents/PNPBIOSSpecification-v1.0a.pdf


**Arguments:**

    None

**Return Value:**

    A **Buffer** containing a resource descriptor byte stream


.. _dis-disable:

\_DIS (Disable)
#################

This control method disables a device. When the device is disabled, it
must not be decoding any hardware resources. Prior to running this
control method, OSPM will have already put the device in the D3 state.

When a device is disabled via the \_DIS, the \_STA control method for
this device must return with the Disabled bit set.

**Arguments:**

    None

**Return Value:**

    None


.. _dma-direct-memory-access:

\_DMA (Direct Memory Access)
##############################

This optional object returns a byte stream in the same format as a \_CRS
object. \_DMA is only defined under devices that represent buses. It
specifies the ranges the bus controller (bridge) decodes on the
child-side of its interface. (This is analogous to the \_CRS object,
which describes the resources that the bus controller decodes on the
parent-side of its interface.) Any ranges described in the resources of
a \_DMA object can be used by child devices for DMA or bus master
transactions.

The \_DMA object is only valid if a \_CRS object is also defined. OSPM
must re-evaluate the \_DMA object after an \_SRS object has been
executed because the \_DMA ranges resources may change depending on how
the bridge has been configured.

If the \_DMA object is not present for a bus device, the OS assumes that
any address placed on a bus by a child device will be decoded either by
a device on the bus or by the bus itself, (in other words, all address
ranges can be used for DMA).

For example, if a platform implements a PCI bus that cannot access all
of physical memory, it has a \_DMA object under that PCI bus that
describes the ranges of physical memory that can be accessed by devices
on that bus.

A \_DMA object is not meant to describe any "map register" hardware that
is set up for each DMA transaction. It is meant only to describe the DMA
properties of a bus that cannot be changed without reevaluating the
\_SRS method.

**Arguments:**

    None

**Return Value:**

    A **Buffer** containing a resource descriptor byte stream


\_DMA Example ASL:

.. Code-block::

   Device(BUS0)
   {
      //
      // The _DMA method returns a resource template describing the
      // addresses that are decoded on the child side of this
      // bridge. The contained resource descriptors thus indicate
      // the address ranges that bus masters living below this
      // bridge can use to send accesses through the bridge toward a
      // destination elsewhere in the system (e.g. main memory).
      //
      // In our case, any bus master addresses need to fall between
      // 0 and 0x80000000 and will have 0x200000000 added as they
      // cross the bridge. Furthermore, any child-side accesses
      // falling into the range claimed in our _CRS will be
      // interpreted as a peer-to-peer traffic and will not be
      // forwarded upstream by the bridge.
      //
      // Our upstream address decoder will only claim one range from
      // 0x20000000 to 0x5fffffff in the _CRS. Therefore _DMA
      // should return two QWORDMemory descriptors, one describing
      // the range below and one describing the range above this
      // "peer-to-peer" address range.
      //
   Method(_DMA, ResourceTemplate()
   {
      QWORDMemory(
         ResourceConsumer,
         PosDecode, // _DEC
         MinFixed, // _MIF
         MaxFixed, // _MAF
         Prefetchable, // _MEM
         ReadWrite, // _RW
         0, // _GRA
         0, // _MIN
         0x1fffffff, // _MAX
         0x200000000, // _TRA
         0x20000000, // _LEN
         ,
         ,
         ,
      )
      QWORDMemory(
         ResourceConsumer,
         PosDecode, // _DEC
         MinFixed, // _MIF
         MaxFixed, // _MAF
         Prefetchable, // _MEM
         ReadWrite, // _RW
         0, // _GRA
         0x60000000, // _MIN
         0x7fffffff, // _MAX
         0x200000000, // _TRA
         0x20000000, // _LEN
         ,
         ,
         ,
      )
    })
   }


.. _dsd-device-specific-data:

\_DSD (Device Specific Data)
##############################

This optional object is used to provide device drivers (via OSPM) with
additional device properties and information. \_DSD returns a
variable-length package containing a list of Device Data Descriptor
structures each consisting of a UUID (see :ref:`universally-unique-identifiers-uuids`) and a
package (Data Structure). The UUID is all that is needed to define the
Data Structure. The UUID itself *may* place a restriction based on \_HID
or the optional \_CID, \_CLS, \_HRV, \_SUB objects, or \_HID and one of
those optional objects. However, it also may not place such a
restriction.

New UUIDs may be created by OEMs and IHVs or other interface or device
governing bodies (e.g. the PCI SIG or the UEFI Forum), as long as the
UUID is different from other published UUIDs.

The list of well-known UUIDs allocated for \_DSD and the definition of
data formats associated with them is available in an auxiliary document
hosted on the UEFI Forum: *http://www.uefi.org/acpi* .

**Arguments:**

    None

**Return Value:**

    .. _a-variable-length-package-containing-a-list-of-device-data-descriptor-structures-as-described-below.:

    A variable-length Package containing a list of Device Data Descriptor structures as described below.

.. _return-value-information-1:

**Return Value Information:**

.. Code-block::

        Package ()
        {
            Device Data Descriptor 0
            ...
            Device Data Descriptor n
        }

Each Device Data Descriptor structure consists of two elements, as
follows::

   UUID            // Buffer (16 bytes)
   Data Structure  // Package (depending on UUID)

*UUID uniquely determines the format of Data Structure.*

*Data Structure* is a set of device specific data items the format of which is uniquely determined by the *UUID* and the meaning of which is uniquely determined by the UUID possibly in combination with a PNP or ACPI device ID.

Multiple Device Data Descriptor structures with the same *UUID* are not
permitted.

\_DSD must return the same data each time it is evaluated. Firmware
should not expect it to be evaluated every time (in case it is
implemented as a method).

.. TODO: Is an Examples link needed here that is not an underline link?

**Examples:**

.. NOTE:: The UUID used in the following examples is assumed to define the data
    format for Data Structure as a list of packages of length 2
    (Properties) whose first element (Key) must be a String and the
    second element is a Value associated with that key. The set of valid
    Keys and the format and interpretation of the Values associated with
    them is then dependent on the PNP or ACPI device ID of the device.

.. Code-block::

        Device (MDEV) {
        Name (_HID, "PNP####")

        Name (_DSD, Package () {
                ToUUID("daffd814-6eba-4d8c-8a91-bc9bbf4aa301"),
                Package () {
                    Package (2) {...}, // Property 1
                    ...
                    Package (2) {...} // Property n
                }
            })
        }

        //
        // PWM controller with two pins that can be driven and a device using
        // those pins with the periods of 5000000 and 4500000 nanoseconds,
        // respectively.
        //
        Device (\_SB.PCI0.PWM) {
            Name (_HID, "PNP####")

            Name (_DSD, Package () {
                ToUUID("daffd814-6eba-4d8c-8a91-bc9bbf4aa301"),
                Package () {
                    Package (2) {"#pwm-cells", 2}
                }
            })
        }
        Device (\_SB.PCI0.BL) {
            Name (_HID, "ACPI####")

            Name (_DSD, Package () {
                ToUUID("daffd814-6eba-4d8c-8a91-bc9bbf4aa301"),
                Package () {
                    Package (2) {
                        "pwms",
                        Package () {
                        \_SB.PCI0.PWM, 0, 5000000,
                        \_SB.PCI0.PWM, 1, 4500000
                        }
                    }
                }
            })
        }
        //
        // SPI controller using a fixed frequency clock represented by the CLKO
        // device object.
        //
        Device (\_SB_.PCI0) {
            Device (CLK0) {
                Name (_HID, "PNP####")

                Name (_DSD, Package () {
                    ToUUID("daffd814-6eba-4d8c-8a91-bc9bbf4aa301"),
                    Package () {
                        Package (2) {"#clock-cells", 0},
                        Package (2) {"clock-frequency", 120000000}
                    }
                })
            }

            Device (SPI0) {
                Name (_HID, "PNP####")

                Name (_DSD, Package () {
                    ToUUID("daffd814-6eba-4d8c-8a91-bc9bbf4aa301"),
                    Package () {
                        Package (2) {"clocks", Package () {1, ^CLK0}}
                    }
                })

                ...
            }
        }


.. _fix-fixed-register-resource-provider:

\_FIX (Fixed Register Resource Provider)
#########################################

This optional object is used to provide a correlation between the
fixed-hardware register blocks defined in the FADT and the devices in
the ACPI namespace that implement these fixed-hardware registers. This
object evaluates to a package of Plug and Play-compatible IDs (32-bit
compressed EISA type IDs) that correlate to the fixed-hardware register
blocks defined in the FADT. The device under which \_FIX appears plays a
role in the implementation of the fixed-hardware (for example,
implements the hardware or decodes the hardware's address). \_FIX
conveys to OSPM whether a given device can be disabled, powered off, or
should be treated specially by conveying its role in the implementation
of the ACPI fixed-hardware register interfaces. This object takes no
arguments.

The \_CRS object describes a device's resources. That \_CRS object may
contain a superset of the resources in the FADT, as the device may
actually decode resources beyond what the FADT requires. Furthermore, in
a machine that performs translation of resources within I/O bridges, the
processor-relative resources in the FADT may not be the same as the
bus-relative resources in the \_CRS.

**Arguments:**

    None

**Return Value:**

    A variable-length **Package** containing a list of **Integers**, each containing
    a PNP ID

Each of fields in the FADT has its own corresponding Plug and Play ID,
as shown below:

.. Code-block:: 

    PNP0C20 - SMI_CMD
    PNP0C21 - PM1a_EVT_BLK / X\_ PM1a_EVT_BLK
    PNP0C22 - PM1b_EVT_BLK / X_PM1b_EVT_BLK
    PNP0C23 - PM1a_CNT_BLK / X_PM1a_CNT_BLK
    PNP0C24 - PM1b_CNT_BLK / X\_ PM1b_CNT_BLK
    PNP0C25 - PM2_CNT_BLK / X\_ PM2_CNT_BLK
    PNP0C26 - PM_TMR_BLK / X\_ PM_TMR_BLK
    PNP0C27 - GPE0_BLK / X_GPE0_BLK
    PNP0C28 - GPE1_BLK / X\_ GPE1_BLK
    PNP0B00 - FIXED_RTC
    PNP0B01 - FIXED_RTC
    PNP0B02 - FIXED_RTC

**Example ASL for \_FIX usage:**

.. Code-block::

    Scope(\_SB) {
        Device(PCI0) {                      // Root PCI Bus
            Name(_HID, EISAID("PNP0A03"))   // Need \_HID for root device
            Method (_CRS,0){                // Need current resources for root device
                                            // Return current resources for root bridge 0
            }
            Name(_PRT, Package(){           // Need PCI IRQ routing for PCI bridge
                                            // Package with PCI IRQ routing table information
            })
            Name(_FIX, Package(1) {
                EISAID("PNP0C25")}           // PM2 control ID
            )
            Device (PX40) {                 // ISA
                Name(_ADR,0x00070000)
                Name(_FIX, Package(1) {
                    EISAID("PNP0C20")}      // SMI command port
                )
                Device (NS17) {              // NS17 (Nat. Semi 317, an ACPI part)
                    Name(_HID, EISAID("PNP0C02"))
                    Name(_FIX, Package(3) {
                        EISAID("PNP0C22"),  // PM1b event ID
                        EISAID("PNP0C24"),  // PM1b control ID
                        EISAID("PNP0C28")}  // GPE1 ID
                }
            }                               // end PX40
            Device (PX43) {                 // PM Control
                Name(_ADR,0x00070003)
                Name(_FIX, Package(4) {
                    EISAID("PNP0C21"),      // PM1a event ID
                    EISAID("PNP0C23"),      // PM1a control ID
                    EISAID("PNP0C26"),      // PM Timer ID
                    EISAID("PNP0C27")}      // GPE0 ID
                )
            }                               // end PX43
        }                                   // end PCI0
    }                                       // end scope SB


.. _gsb-global-system-interrupt-base:

\_GSB (Global System Interrupt Base)
######################################

\_GSB is an optional object that evaluates to an integer that
corresponds to the Global System Interrupt Base for the corresponding
I/O APIC device. The I/O APIC device may either be bus enumerated (e.g.
as a PCI device) or enumerated in the namespace as described in :ref:`io-apic-device`.
Any I/O APIC device that either supports hot-plug or is
not described in the MADT must contain a \_GSB object.

If the I/O APIC device also contains a \_MAT object, OSPM evaluates the
\_GSB object first before evaluating the \_MAT object. By providing the
Global System Interrupt Base of the I/O APIC, this object enables OSPM
to process only the \_MAT entries that correspond to the I/O APIC
device. See :ref:`mat-multiple-apic-table-entry`. Since \_MAT is allowed to potentially return all the
MADT entries for the entire platform, \_GSB is needed in the I/O APIC
device scope to enable OSPM to identify the entries that correspond to
that device.

If an I/O APIC device is activated by a device-specific driver, the
physical address used to access the I/O APIC will be exposed by the
driver and cannot be determined from the \_MAT object. In this case,
OSPM cannot use the \_MAT object to determine the Global System
Interrupt Base corresponding to the I/O APIC device and hence requires
the \_GSB object.

The Global System Interrupt Base is a 64-bit value representing the
corresponding I/OAPIC device as defined in :ref:`global-system-interrupts`.


**Arguments:**

  None
  **Return Value:**
  An **Integer** containing the interrupt base


**Example ASL for \_GSB usage for a non-PCI based I/O APIC Device:**

.. Code-block::

    Scope(\_SB) {
        ...
        Device(APIC) { // I/O APIC Device
            Name(_HID, "ACPI0009") // ACPI ID for I/O APIC
        Name(_CRS, ResourceTemplate()
                { ...}) // only one resource pointing to I/O APIC register base
        Method(_GSB){
            Return (0x10) // Global System Interrupt Base for I/O APIC starts at 16
            }
        } // end APIC
    } // end scope SB


**Example ASL for \_GSB usage for a PCI-based I/O APIC Device:**

.. Code-block::

    Scope(\_SB) {
        Device(PCI0) // Host bridge
            Name(_HID, EISAID("PNP0A03"))   // Need \_HID for root device
            Device(PCI1) { // I/O APIC PCI Device
                Name(_ADR,0x00070000)
        Method(_GSB){
            Return (0x18)                   // Global System Interrupt Base for I/O APIC starts at 24
            }
          }                                 // end PCI1
        }                                   // end PCI0
    }                                       // end scope SB  


.. _hpp-hot-plug-parameters:

\_HPP (Hot Plug Parameters)
############################

This optional object evaluates to a package containing the cache-line
size, latency timer, SERR enable, and PERR enable values to be used when
configuring a PCI device inserted into a hot-plug slot or for performing
configuration of a PCI devices not configured by the platform boot
firmware at system boot. The object is placed under a PCI bus where this
behavior is desired, such as a bus with hot-plug slots. \_HPP provided
settings apply to all child buses, until another \_HPP object is
encountered.

**Arguments:**

  None
  
**Return Value:**

  A **Package** containing the **Integer** hot-plug parameters

**Example:**

.. Code-block::

    Method (_HPP, 0) {
        Return (Package(4){
            0x08, // CacheLineSize in DWORDS
            0x40, // LatencyTimer in PCI clocks
            0x01, // Enable SERR (Boolean)
            0x00 // Enable PERR (Boolean)
        })
    }


.. list-table:: **HPP Package Contents**
   :name: hpp-package-contents
   :widths: 20 20 60

   * - **Field**
     - **Object Type**
     - **Definition**
   * - Cache-line size
     - Integer
     - Cache-line size reported in number of DWORDs.
   * - Latency timer
     - Integer
     - Latency timer value reported in number of PCI clock cycles.
   * - Enable SERR
     - Integer
     - When set to 1, indicates that action must be performed to enable SERR in the command register.
   * - Enable PERR
     - Integer
     - When set to 1, indicates that action must be performed to enable PERR in the command register.

**Example: Using \_HPP**

.. Code-block::

    Scope(\_SB) {
        Device(PCI0) { // Root PCI Bus
            Name(_HID, EISAID("PNP0A03")) // \_HID for root device
            Method (_CRS,0){ // Need current resources for root dev
                                            // Return current resources for root bridge 0
            }
            Name(_PRT, Package(){ // Need PCI IRQ routing for PCI bridge
                                            // Package with PCI IRQ routing table information
            })
            Device (P2P1) { // First PCI-to-PCI bridge (No Hot Plug slots)
                Name(_ADR,0x000C0000)       // Device#Ch, Func#0 on bus PCI0
                Name(_PRT, Package(){       // Need PCI IRQ routing for PCI bridge
                                            // Package with PCI IRQ routing table information
            })
        }                                   // end P2P1
            Device (P2P2) { 
                                            // Second PCI-to-PCI bridge (Bus contains Hot plug slots)
                Name(_ADR,0x000E0000)       // Device#Eh, Func#0 on bus PCI0
                Name(_PRT, Package(){       // Need PCI IRQ routing for PCI bridge
                                            // Package with PCI IRQ routing table information
                })
                Name(_HPP, Package(){0x08,0x40, 0x01, 0x00})
                // Device definitions for Slot 1- HOT PLUG SLOT
                Device (S1F0) {             // Slot 1, Func#0 on bus P2P2
                    Name(_ADR,0x00020000)
                    Method(_EJ0, 1) {       // Remove all power to device}
                }
                Device (S1F1) {             // Slot 1, Func#1 on bus P2P2
                    Name(_ADR,0x00020001)
                    Method(_EJ0, 1) {       // Remove all power to device}
                }
                Device (S1F2) {             // Slot 1, Func#2 on bus P2P2
                    Name(_ADR,0x000200 02)
                    Method(_EJ0, 1) {       // Remove all power to device}
                }
                Device (S1F3) {             // Slot 1, Func#3 on bus P2P2
                    Name(_ADR,0x00020003)
                    Method(_EJ0, 1) {       // Remove all power to device}
                }
                Device (S1F4) {             // Slot 1, Func#4 on bus P2P2
                    Name(_ADR,0x00020004)
                    Method(_EJ0, 1) {       // Remove all power to device}
                }
                Device (S1F5) {             // Slot 1, Func#5 on bus P2P2
                    Name(_ADR,0x00020005)
                    Method(_EJ0, 1) {       // Remove all power to device}
                }
                Device (S1F6) {             // Slot 1, Func#6 on bus P2P2
                    Name(_ADR,0x00020006)
                    Method(_EJ0, 1) {       // Remove all power to device}
                }
                Device (S1F7) {             // Slot 1, Func#7 on bus P2P2
                    Name(_ADR,0x00020007)
                    Method(_EJ0, 1) {       // Remove all power to device}
                }
                // Device definitions for Slot 2- HOT PLUG SLOT
                Device (S2F0) {             // Slot 2, Func#0 on bus P2P2
                    Name(_ADR,0x00030000)
                    Method(_EJ0, 1) {       // Remove all power to device}
                }
                Device (S2F1) {             // Slot 2, Func#1 on bus P2P2
                    Name(_ADR,0x00030001)
                    Method(_EJ0, 1) {       // Remove all power to device}
                }
                Device (S2F2) {             // Slot 2, Func#2 on bus P2P2
                    Name(_ADR,0x00030002)
                    Method(_EJ0, 1) {       // Remove all power to device}
                }
                Device (S2F3) {             // Slot 2, Func#3 on bus P2P2
                    Name(_ADR,0x00030003)
                    Method(_EJ0, 1) {       // Remove all power to device}
                }
                Device (S2F4) {             // Slot 2, Func#4 on bus P2P2
                    Name(_ADR,0x00030004)
                    Method(_EJ0, 1) {       // Remove all power to device}
                }
                Device (S2F5) {             // Slot 2, Func#5 on bus P2P2
                    Name(_ADR,0x00030005)
                    Method(_EJ0, 1) {       // Remove all power to device}
                }
                Device (S2F6) {             // Slot 2, Func#6 on bus P2P2
                    Name(_ADR,0x00030006)
                    Method(_EJ0, 1) {       // Remove all power to device}
                }
                Device (S2F7) {             // Slot 2, Func#7 on bus P2P2
                    Name(_ADR,0x00030007)
                    Method(_EJ0, 1) {       // Remove all power to device}       
                }
            } // end P2P2
        } // end PCI0
    } // end Scope (\_SB)


OSPM will configure a PCI device on a card hot-plugged into slot 1 or
slot 2, with a cache line size of 32 (Notice this field is in DWORDs),
latency timer of 64, enable SERR, but leave PERR alone.


.. _hpx-hot-plug-parameter-extensions:

\_HPX (Hot Plug Parameter Extensions)
######################################

This optional object provides platform-specific information to the OSPM
PCI driver component responsible for configuring PCI, PCI-X, or PCI
Express Functions. The information conveyed applies to the entire
hierarchy downward from the scope containing the \_HPX object. If
another \_HPX object is encountered downstream, the settings conveyed by
the lower-level object apply to that scope downward.

OSPM uses the information returned by \_HPX to determine how to
configure PCI Functions that are hot-plugged into the system, to
configure Functions not configured by the platform firmware during
initial system boot, and to configure Functions any time they lose
configuration space settings (e.g. OSPM issues a Secondary Bus
Reset/Function Level Reset or Downstream Port Containment is triggered).
The \_HPX object is placed within the scope of a PCI-compatible bus
where this behavior is desired, such as a bus with hot-plug slots. It
returns a single package that contains one or more sub-packages, each
containing a single Setting Record. Each such Setting Record contains a
Setting Type (INTEGER), a Revision number (INTEGER) and type/revision
specific contents.

The format of data returned by the \_HPX object is extensible. The
Setting Type and Revision number determine the format of the Setting
Record. OSPM ignores Setting Records of types that it does not
understand. A Setting Record with higher Revision number supersedes that
with lower revision number, however, the \_HPX method can return both
together, OSPM shall use the one with highest revision number that it
understands. Type 3 records may have multiple records with the same
revision or different revision (refer to the Revision field in :ref:`pci-express-descriptor-setting-record-content`. Out of all the Type 3
records, the OSPM shall determine the highest revision number that it
understands and use all Type 3 records with that revision.

\_HPX may return multiple types or Record Settings (each setting in a
single sub-package.) OSPM is responsible for detecting the type of
Function and for applying the appropriate settings. OSPM is also
responsible for detecting the device / port type of the PCI Express
Function and applying the appropriate settings provided. For example,
the Secondary Uncorrectable Error Severity and Secondary Uncorrectable
Error Mask settings of Type 2 record are only applicable to PCI Express
to PCI-X/PCI Bridge whose device / port type is 1000b. Similarly, AER
settings are only applicable to hot plug PCI Express devices that
support the optional AER capability.

**Arguments:**

    None

**Return Value:**

    A variable-length **Package** containing a list of **Packages**, each containing
    a single PCI, PCI-X, PCI Express, or PCI Express Descriptor Record
    Setting as described below

    The \_HPX object supersedes the \_HPP object. If the \_HPP and \_HPX
    objects exist within a device's scope, OSPM will only evaluate the \_HPX
    object.

.. NOTE:: OSPM may override the settings provided by the \_HPX object's Type2
   record (PCI Express Settings) or Type3 record (PCI Express Descriptor
   Settings) when OSPM has assumed native control of the corresponding
   feature. For example, if OSPM has assumed ownership of AER (via
   \_OSC), OSPM may override AER related settings returned by \_HPX.

.. Note:: Since error status registers do not drive error signaling, OSPM is
   not required to clear error status registers as part of \_HPX handling.

.. Note:: There are other mechanisms besides \_HPX that provide
   platform-specific information to the OSPM PCI driver component
   responsible for configuring PCI, PCI-X, or PCI Express Functions
   (e.g., \_DSM Definitions for Latency Tolerance Reporting as defined
   in the PCI Firmware Specification). System firmware should only
   provide platform-specific information via one of these mechanisms for
   any given register or feature (i.e., if Latency Tolerance Reporting
   information is provided via \_DSM Definitions for Latency Tolerance
   Reporting then no information related to Latency Tolerance Reporting
   should be provided by \_HPX and vice versa). Failure to do so will
   result in undefined behavior from the OSPM.


.. _pci-setting-record-type-0:

PCI Setting Record (Type 0)
###########################

The PCI setting record contains the setting type 0, the current revision
1 and the type/revision specific content: cache-line size, latency
timer, SERR enable, and PERR enable values.

.. list-table:: **PCI Setting Record Content**
   :name: pci-setting-record-content
   :widths: 20 20 60

   * - **Field**
     - **Object Type**
     - **Definition**
   * - **Header**
     - 
     - 
   * - Type
     - Integer
     - 0x00: Type 0 (PCI) setting record.
   * - Revision
     - Integer
     - 0x01: Revision 1, defining the set of fields below.
   * - Cache-line size
     - Integer
     - Cache-line size reported in number of DWORDs.
   * - Latency timer
     - Integer
     - Latency timer value reported in number of PCI clock cycles.
   * - Enable SERR
     - Integer
     - When set to 1, indicates that action must be performed to enable SERR in the command register.
   * - Enable PERR
     - Integer
     - When set to 1, indicates that action must be performed to enable PERR in the command register.
	 
If the hot plug device includes bridge(s) in the hierarchy, the above
settings apply to the primary side (command register) of the hot plugged
bridge(s). The settings for the secondary side of the bridge(s) (Bridge
Control Register) are assumed to be provided by the bridge driver.

The Type 0 record is applicable to hot plugged PCI, PCI-X and PCI
Express devices. OSPM will ignore settings provided in the Type0 record
that are not applicable (for example, Cache-line size and Latency Timer
are not applicable to PCI Express).


.. _pci-x-setting-record-type-1:

PCI-X Setting Record (Type 1)
###############################

The PCI-X setting record contains the setting type 1, the current
revision 1 and the type/revision specific content: the maximum memory
read byte count setting, the average maximum outstanding split
transactions setting and the total maximum outstanding split
transactions to be used when configuring PCI-X command registers for
PCI-X buses and/or devices.

.. list-table:: **PCI-X Setting Record Content**
   :name: pci-x-setting-record-content
   :widths: 15 15 70

   * - **Field**
     - **Object Type**
     - **Definition**
   * - **Header**
     - 
     - 
   * - Type
     - Integer
     - 0x01: Type 1 (PCI-X) setting record.
   * - Revision
     - Integer
     - 0x01: Revision 1, defining the set of fields below.
   * - Maximum memory read byte count
     - Integer
     - Maximum memory read byte count reported:  Value 0: Maximum byte count 512  Value 1: Maximum byte count 1024  Value 2: Maximum byte count 2048  Value 3: Maximum byte count 4096
   * - Average maximum outstanding split transactions
     - Integer
     - The following values are defined:  Value 0: Maximum outstanding split transaction 1  Value 1: Maximum outstanding split transaction 2  Value 2: Maximum outstanding split transaction 3  Value 3: Maximum outstanding split transaction 4  Value 4: Maximum outstanding split transaction 8  Value 5: Maximum outstanding split transaction 12  Value 6: Maximum outstanding split transaction 16  Value 7: Maximum outstanding split transaction 32
   * - Total maximum outstanding split transactions
     - Integer
     - See the definition for the average maximum outstanding split transactions.

For simplicity, OSPM could use the Average Maximum Outstanding Split
Transactions value as the Maximum Outstanding Split Transactions
register value in the PCI-X command register for each PCI-X device.
Another alternative is to use a more sophisticated policy and the Total
Maximum Outstanding Split Transactions Value to gain even more
performance. In this case, the OS would examined each PCI-X device that
is directly attached to the host bridge, determine the number of
outstanding split transactions supported by each device, and configure
each device accordingly. The goal is to ensure that the aggregate number
of concurrent outstanding split transactions does not exceed the Total
Maximum Outstanding Split Transactions Value: an integer denoting the
number of concurrent outstanding split transactions the host bridge can
support (the minimum value is 1).

This object does not address providing additional information that would
be used to configure registers in bridge devices, whether
architecturally-defined or specification-defined registers or device
specific registers. It is expected that a driver for a bridge would be
the proper implementation mechanism to address both of those issues.
However, such a bridge driver should have access to the data returned by
the \_HPX object for use in optimizing its decisions on how to configure
the bridge. Configuration of a bridge is dependent on both system
specific information such as that provided by the \_HPX object, as well
as bridge specific information.


.. _pci-express-setting-record-type-2:

PCI Express Setting Record (Type 2)
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

The PCI Express setting record contains the setting type 2, the current
revision 1 and the type/revision specific content (the control registers
as listed in the table below) to be used when configuring registers in
the Advanced Error Reporting Extended Capability Structure or PCI
Express Capability Structure for the PCI Express devices.

The Type 2 Setting Record allows a PCI Express-aware OS that supports
native hot plug to configure the specified registers of the hot plugged
PCI Express device. A PCI Express-aware OS that has assumed ownership of
native hot plug (via \_OSC) but does not support or does not have
ownership of the AER register set must use the data values returned by
the \_HPX object's Type 2 record to program the AER registers of a
hot-added PCI Express device. However, since the Type 2 record also
includes register bits that have functions other than AER, OSPM must
ignore values contained within this setting record that are not
applicable.

To support PCIe RsvdP semantics for reserved bits, two values for each
register are provided: an "AND mask" and an "OR mask". Each bit
understood by firmware to be RsvdP shall be set to 1 in the "AND mask"
and 0 in the "OR mask". Each bit that firmware intends to be configured
as 0 shall be set to 0 in both the "AND mask" and the "OR mask". Each
bit that firmware intends to be configured a 1 shall be set to 1 in both
the "AND mask" and the "OR mask".

When configuring a given register, OSPM uses the following algorithm:

.. _read-the-registers-current-value-which-contains-the-registers-default-value.:

#.  Read the register's current value, which contains the register's default value.
#.  Perform a bit-wise AND operation with the "AND mask" from the table
    below.
#.  Perform a bit-wise OR operation with the "OR mask" from the table
    below.
#.  Override the computed settings for any bits if deemed necessary. For
    example, if OSPM is aware of an architected meaning for a bit that
    firmware considers to be RsvdP, OSPM may choose to override the
    computed setting for that bit. Note that firmware sets the "AND
    value" to 1 and the "OR value" to 0 for each bit that it considers to
    be RsvdP.
#.  Write the end result value back to the register.

Note that the size of each field in the following table matches the size
of the corresponding PCI Express register.

.. list-table:: **PCI Express Setting Record Content**
   :name: pci-express-setting-record-content
   :widths: 35 10 55

   * - **Field**
     - **Object Type**
     - **Definition**
   * - **Header**
     - 
     - 
   * - Type
     - Integer
     - 0x02: Type 2 (PCI Express) setting record.
   * - Revision
     - Integer
     - 0x01: Revision 1, defining the set of fields below.
   * - Uncorrectable Error Mask Register AND Mask
     - Integer
     - Bits [31:0] contain the "AND mask" to be used in the OSPM algorithm described above.
   * - Uncorrectable Error Mask Register OR Mask
     - Integer
     - Bits [31:0] contain the "OR mask" to be used in the OSPM algorithm described above.
   * - Uncorrectable Error Severity Register AND Mask
     - Integer
     - Bits [31:0] contain the "AND mask" to be used in the OSPM algorithm described above.
   * - Uncorrectable Error Severity Register OR Mask
     - Integer
     - Bits [31:0] contain the "OR mask" to be used in the OSPM algorithm described above.
   * - Correctable Error Mask Register AND Mask
     - Integer
     - Bits [31:0] contain the "AND mask" to be used in the OSPM algorithm described above.
   * - Correctable Error Mask Register OR Mask
     - Integer
     - Bits [31:0] contain the "OR mask" to be used in the OSPM algorithm described above.
   * - Advanced Error Capabilities and Control Register AND Mask
     - Integer
     - Bits [31:0] contain the "AND mask" to be used in the OSPM algorithm described above.
   * - Advanced Error Capabilities and Control Register OR Mask
     - Integer
     - Bits [31:0] contain the "OR mask" to be used in the OSPM algorithm described above.
   * - Device Control Register AND Mask
     - Integer
     - Bits [15 :0] contain the "AND mask" to be used in the OSPM algorithm described above.
   * - Device Control Register OR Mask
     - Integer
     - Bits [15:0] contain the "OR mask" to be used in the OSPM algorithm described above.
   * - Link Control Register AND Mask
     - Integer
     - Bits [15 :0] contain the "AND mask" to be used in the OSPM algorithm described above.
   * - Link Control Register OR Mask
     - Integer
     - Bits [15 :0] contain the "OR mask" to be used in the OSPM algorithm described above.
   * - Secondary Uncorrectable Error Severity Register AND Mask
     - Integer
     - Bits [31 :0] contain the "AND mask" to be used in the OSPM algorithm described above
   * - Secondary Uncorrectable Error Severity Register OR Mask
     - Integer
     - Bits [31 :0] contain the "OR mask" to be used in the OSPM algorithm described above
   * - Secondary Uncorrectable Error Mask Register AND Mask
     - Integer
     - Bits [31 :0] contain the "AND mask" to be used in the OSPM algorithm described above
   * - Secondary Uncorrectable Error Mask Register OR Mask
     - Integer
     - Bits [31 :0] contain the "OR mask" to be used in the OSPM algorithm described above



.. _pci-express-descriptor-setting-record-type-3:

PCI Express Descriptor Setting Record (Type 3)
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

The PCI Express Descriptor setting record contains the setting type 3,
the current revision 1 and the type/revision specific content (the
control registers as listed in the tables below) to be used when
configuring registers in PCI Express Functions. There may be multiple
PCI Express Descriptor setting records in a single \_HPX object with the
same or different revision. Each PCI Express Descriptor setting record
shall contain at least one, and may contain more than one, PCI Express
Register Descriptors as defined in :ref:`pci-express-register-descriptor`.

.. TODO: check link at end of above paragraph

The Type 3 Setting Record allows a PCI Express-aware OS to configure the
indicated registers of the PCI Express Function. A PCI Express-aware OS
that does not support or does not have ownership of a register in this
record must use the data values returned by the \_HPX object's Type 3
record to program that register of a PCI Express Function that has lost
its configuration space settings (e.g. a hot-added device, a device not
configured by the platform firmware during initial system boot, a
Device/Function that was reset via Secondary Bus Reset/Function Level
Reset, Downstream Port Containment was triggered, etc.).

To support PCIe RsvdP semantics for reserved bits, two values for each
register indicated by Write Register Offset are provided: a Write AND
Mask and a Write OR Mask. Each bit understood by firmware to be RsvdP
shall be set to 1 in the Write AND Mask and 0 in the Write OR Mask. Each
bit that firmware intends to be configured as 0 shall be set to 0 in
both the Write AND Mask and the Write OR Mask. Each bit that firmware
intends to be configured a 1 shall be set to 1 in both the Write AND
Mask and the Write OR Mask.

OSPM evaluates each PCI Express Register Descriptor in order starting
with the first PCI Express Register Descriptor and continuing through
the Nth PCI Express Register Descriptor as shown in :ref:`pci-express-descriptor-setting-record-content` 
for each PCI Express Function that has lost its configuration space
settings (e.g. a hot-added device, a device not configured by the
platform firmware during initial system boot, a Device/Function that was
reset via Secondary Bus Reset/Function Level Reset, Downstream Port
Containment was triggered, etc.) in the scope of the \_HPX method using
the following algorithm:

1. Verify the PCI Express Register Descriptor applies to the PCI Express Function. 

   a. Read the PCI Express Function's Device Type/Port from its PCI Express Capabilities Register. 
   b. Read the bit corresponding to the PCI Express Function's Device Port/Type in the Device/Port Type from :ref:`pci-express-register-descriptor` below.
   
      If set to 0b, then the PCI Express Register Descriptor does not apply to the PCI Express Function and OSPM moves to the next Function in the scope of the \_HPX method or the next PCI Express Register Descriptor if there are no more Functions.                              
      
      If set to 1b, then continue to the next step.

   c. Determine if the PCI Express Function is a non-SR-IOV Function, an SR-IOV Physical Function, or an SR-IOV Virtual Function.
   d. Read the bit corresponding to the PCI Express Function's type in the Function Type from :ref:`pci-express-register-descriptor`  below.
   
      If set to 0b, then the PCI Express Register Descriptor does not apply to the PCI Express Function and OSPM moves to the next Function in the scope of the \_HPX method or to the next PCI Express Register Descriptor if there are no more Functions.

      If set to 1b, then the PCI Express Register Descriptor applies to the PCI Express Function and OSPM continues to the next step.

2. Read the Configuration Space Location from :ref:`pci-express-register-descriptor`  below.

   a. If Configuration Space Location is 0, then the Match Register Offset and Write Register Offset field's byte offset is relative to offset 0 of the Function's configuration space.
   b. If Configuration Space Location is 1, then the Match Register Offset and Write Register Offset field's byte offset is relative to the starting offset of the Capability Structure indicated by PCIe Capability ID.
   
      If the Capability ID is 01h (PCI Power Management Capability Structure) or 10h (PCI Express Capability Structure) then OSPM shall check the Capability Version of the Function's Capability Structure against the PCIe Capability ID field. In the event that there are more than one PCI Express Register Descriptors for a given PCIe Capability ID with different PCIe Capability Versions, OSPM shall use the PCI Express Register Descriptors with the highest PCIe Capability Version supported by the Function.
   
      There may be more than one instance of a Capability Structure that matches the indicated PCIe Capability ID. Continue to step 3 for each such instance. If no Capability Structures indicated by PCIe Capability ID are found, then start back at step 1 above for the next Function in the scope of the \_HPX method or the next PCI Express Register Descriptor if there are no more Functions. 

   c. If Configuration Space Location is 2, then the Match Register Offset and Write Register Offset field's byte offset is relative to the starting offset of the Extended Capability Structure indicated by PCIe Capability ID and PCIe Capability Version.
 
      In the event that there are more than one PCI Express Register Descriptors for a given PCIe Capability ID with different PCIe Capability Versions, OSPM shall use the PCI Express Register Descriptors with the highest PCIe Capability Version supported by the Function.
    
      There may be more than one instance of an Extended Capability Structure that matches the indicated PCIe Capability ID and PCIe Capability Version. Continue to step 3 for each such instance. If no Extended Capability Structures indicated by PCIe Capability ID and PCIe Capability Version are found, then start back at step 1 above for the next Function in the scope of the \_HPX method or the next PCI Express Register Descriptor if there are no more Functions.
  
   d. If Configuration Space Location is 3, then the Match Register Offset and Write Register Offset field's byte offset is relative to the starting offset of the Extended Capability Structure indicated by PCIe Capability ID, PCIe Capability Version, PCIe Vendor ID, VSEC ID, and VSEC Rev.
    
      In the event that there are more than one PCI Express Register Descriptors for a given PCIe Capability ID with different PCIe Capability Versions, OSPM shall use the PCI Express Register Descriptors with the highest PCIe Capability Version supported by the Function.
        
      Once the PCI Express Register Descriptors that match the PCIe Capability ID with the highest PCIe Capability Version supported by the Function are found, the OSPM shall use PCI Express Register Descriptors among those with the highest VSEC Rev supported by the Function.
        
      There may be more than one instance of an Extended Capability Structure that matches the indicated PCIe Capability ID, PCIe Capability Version, PCIe Vendor ID, VSEC ID, and VSEC Rev. Continue to step 3 for each such instance. If no Extended Capability Structures indicated by PCIe Capability ID, PCIe Capability Version, PCIe Vendor ID, VSEC ID, and VSEC Rev are found, then start back at step 1 above for the next Function in the scope of the \_HPX method or the next PCI Express Register Descriptor if there are no more Functions.
   
   e. If Configuration Space Location is 4, then the Match Register Offset and Write Register Offset field's byte offset is relative to the starting offset of the Extended Capability Structure indicated by PCIe Capability ID, PCIe Capability Version, PCIe Vendor ID, DVSEC ID, and DVSEC Rev.
  
      In the event that there are more than one PCI Express Register Descriptors for a given PCIe Capability ID with different PCIe Capability Versions, OSPM shall use the PCI Express Register Descriptors with the highest PCIe Capability Version supported by the Function.
   
      Once the PCI Express Register Descriptors that match the PCIe Capability ID with the highest PCIe Capability Version supported by the Function are found, the OSPM shall use PCI Express Register Descriptors among those with the highest DVSEC Rev supported by the Function.

      There may be more than one instance of an Extended Capability Structure that matches the indicated PCIe Capability ID, PCIe Capability Version, PCIe Vendor ID, DVSEC ID, and DVSEC Rev. Continue to step 3 for each such instance. If no Extended Capability Structures indicated by PCIe Capability ID, PCIe Capability Version, PCIe Vendor ID, DVSEC ID, and DVSEC Rev are found, then start back at step 1 above for the next Function in the scope of the \_HPX method or the next PCI Express Register Descriptor if there are no more Functions.

3. Check the Match Register to see if the Write Register should be updated.

   a. Read the current value from the register indicated by the Match Register Offset.
   b. Perform a bit-wise AND operation on the result of step 3a with the Match AND Mask.
   c. Compare the result of step 3b with the Match Value. If they are equal then continue to step 4, else start back at step 1 above for the next Function
   d. In the scope of the \_HPX method or the next PCI Express Register Descriptor if there are no more Functions. 

4.  Update the Write Register.

   a. Read the current value from the register indicated by the Write Register Offset.
   b. Perform a bit-wise AND operation on the result of step 4a with the Write AND Mask.
   c. Perform a bit-wise OR operation on the result of step 4b with the Write OR Mask.
   d. Override the computed settings from step 4c for any bits if deemed necessary. For example, if OSPM is aware of an architected meaning for a bit that firmware considers to be RsvdP, OSPM may choose to override the computed setting for that bit. Note that firmware sets the Write AND Mask to 1 and the Write OR Mask to 0 for each bit that it considers to be RsvdP.
   e. Write the result of step 4d back to the register indicated by the Write Register Offset.


.. list-table:: **PCI Express Descriptor Setting Record Content**
   :name: pci-express-descriptor-setting-record-content
   :widths: 20 20 60

   * - **Field**
     - **Object Type**
     - **Definition**
   * - **Header**
     - 
     - 
   * - Type
     - Integer
     - 0x03: Type 3 (PCI Express Descriptor) setting record.
   * - Revision
     - Integer
     - 0x01: Revision 1, defining the set of fields below.
   * - PCI Express Register Descriptor Count
     - Integer
     - Number of Register Descriptors in this setting record.
   * - First PCI Express Register Descriptor
     - PCI Express Register Descriptor
     - The first PCI Express Register Descriptor  {add link}
   * - Second PCI Express Register Descriptor
     - PCI Express Register Descriptor
     - The second PCI Express Register Descriptor  {add link}
   * - ...
     - ...
     - ...
   * - Nth PCI Express Register Descriptor
     - PCI Express Register Descriptor
     - The Nth PCI Express Register Descriptor  {add link}


.. list-table:: **PCI Express Register Descriptor**
   :name: pci-express-register-descriptor
   :widths: 15 10 75

   * - **Field**
     - **Object Type**
     - **Definition**
   * - Device/Port Type
     - Integer
     - This field is a bitmask of Device/Port Types to which the PCI Express Register Descriptor applies. A bit is set to 1 to indicate the PCI Express Register Descriptor applies to the corresponding Device/Port Type and is set to 0 to indicate it does not apply to the corresponding Device/Port Type.  At least one bit shall be set. More than one bit may be set.  Bit [0]: PCI Express Endpoint  Bit [1]: Legacy PCI Express Endpoint  Bit [2]: RCiEP  Bit [3]: Root Complex Event Collector  Bit [4]: Root Port of PCI Express Root Complex  Bit [5]: Upstream Port of PCI Express Switch  Bit [6]: Downstream Port of PCI Express Switch  Bit [7]: PCI Express to PCI/PCI-X Bridge  Bit [8]: PCI/PCI-X to PCI Express Bridge  All other bits are reserved.
   * - Function Type
     - Integer
     - This field is a bitmask of Function Types to which the PCI Express Register Descriptor applies. A bit is set to 1 to indicate the PCI Express Register Descriptor applies to the corresponding Function Type and is set to 0 to indicate it does not apply to the corresponding Function Type.  At least one bit shall be set. More than one bit may be set.  Bit [0]: Non-SR-IOV Function  Bit [1]: SR-IOV Physical Function  Bit [2]: SR-IOV Virtual Function All other bits are reserved.
   * - Configuration Space Location
     - Integer
     - A value of 0 indicates the Match Register Offset and Write Register Offset fields are relative to offset 0 of the Function's configuration space.  A value of 1 indicates the Match Register Offset and Write Register Offset fields are located in a Capability Structure within the first 256 bytes of PCIe configuration space and are relative to offset 0 of the Capability Structure.  A value of 2 indicates the Match Register Offset and Write Register Offset fields are located in an Extended Capability Structure beyond the first 256 bytes of PCI configuration space and are relative to offset 0 of the Extended Capability Structure.  A value of 3 indicates the Match Register Offset and Write Register fields are located in a PCI Express Vendor-Specific Extended Capability and are relative to offset 0 of the Vendor-Specific Extended Capability.  A value of 4 indicates the Match Register Offset and Write Register Offset fields are located in a PCI Express Designated Vendor-Specific Extended Capability and are relative to offset 0 of the Designated Vendor-Specific Extended Capability.  All other values are reserved.
   * - PCIe Capability ID
     - Integer
     - PCIe Capability ID indicates the capability ID of the Capability Structure (if Configuration Space Location is 1) or Extended Capability Structure (if Configuration Space Location is 2) to which the PCI Express Register Descriptor applies. This field only applies if Configuration Space Location is 1 (Capability Structure), 2 (Extended Capability Structure), 3 (Vendor-Specific Extended Capability), or 4 (Designated Vendor-Specific Extended Capability).
   * - PCIe Capability Version
     - Integer
     - This field contains information about the Capability Version/Extended Capability Version and applies in the following conditions:  Configuration Space Location is 1 (Capability Structure) and Capability ID is 01h (PCI Power Management Capability Structure); or  Configuration Space Location is 1 (Capability Structure) and Capability ID is 10h (PCI Express Capability Structure); or Configuration Space Location is 2 (Extended Capability Structure); or  Configuration Space Location is 3 (Vendor-Specific Extended Capability); or Configuration Space Location is 4 (Designated Vendor-Specific Extended Capability).  Bit [4] indicates the applicability of the Capability Version/Extended Capability Version in bits [3:0]. Defined values are:  0b  The PCI Express Register Descriptor applies to Capability Structures/Extended Capability Structures with Capability Versions that are equal to the version in bits [3:0].  1b  The PCI Express Register Descriptor applies to Capability Structures/Extended Capability Structures with Capability Versions that are greater than or equal to the version in bits [3:0].  Bits [3:0] indicate the Capability Version of the Capability Structures/Extended Capability Structure. Note that the version of the Capability Structure/Extended Capability Structure is always 4 bits except for the PCI Power Management Capability Structure whose Version field is only 3 bits. For the PCI Power Management Capability structure, this field shall contain the Version in bits [2:0] and bit [3] shall be 0b.  All other bits are reserved.
   * - PCIe Vendor ID
     - Integer
     - If Configuration Space Location is 3 (Vendor-Specific Extended Capability Structure), this field indicates the vendor in the Vendor ID register at offset 0 of the Function's configuration space to which the PCI Express Register Descriptor applies.  If Configuration Space Location is 4 (Designated Vendor-Specific Extended Capability Structure), this field indicates the vendor in the DVSEC Vendor ID register at offset 4 in the Designated Vendor-Specific Extended Capability Structure to which the PCI Express Register Descriptor applies.  This field only applies if Configuration Space Location is 3 (Vendor-Specific Extended Capability Structure) or 4 (Designated Vendor-Specific Extended Capability Structure).
   * - VSEC/DVSEC ID
     - Integer
     - If Configuration Space Location is 3 (Vendor-Specific Extended Capability Structure), this field indicates the vendor-defined ID number (VSEC ID) of the Vendor-Specific Extended Capability Structure to which the PCI Express Register Descriptor applies.  If Configuration Space Location is 4 (Designated Vendor-Specific Extended Capability Structure), this field indicates the DVSEC ID of the Designated Vendor-Specific Extended Capability Structure to which the PCI Express Register Descriptor applies.  This field only applies if Configuration Space Location is 3 (Vendor-Specific Extended Capability Structure) or 4 (Designated Vendor-Specific Extended Capability Structure).
   * - VSEC/DVSEC Rev
     - Integer
     - This field contains information about the VSEC/DVSEC Rev and only applies if Configuration Space Location is 3 (Vendor-Specific Extended Capability Structure) or 4 (Designated Vendor-Specific Extended Capability Structure).  Bit [4] indicates the applicability of the VSEC/DVSEC Rev in bits [3:0]. Defined values are:  0b  The PCI Express Register Descriptor applies to Vendor Specific Extended Capabilities/Designat ed Vendor-Specific Capabilities with VSEC/DVSEC Revs that are equal to the revision in bits [3:0].  1b  The PCI Express Register Descriptor applies to Vendor Specific Extended Capabilities/Designat ed Vendor-Specific Capabilities with VSEC/DVSEC Revs that are greater than or equal to the revision in bits [3:0].  Bits [3:0] - If Configuration Space Location is 3 (Vendor-Specific Extended Capability Structure), this field indicates the VSEC Rev of the Vendor-Specific Extended Capability Structure. If Configuration Space Location is 4 (Designated Vendor-Specific Extended Capability Structure), this field indicates the DVSEC Revision of the Designated Vendor-Specific Extended Capability Structure.  All other bits are reserved.
   * - Match Register Offset
     - Integer
     - Byte offset of the PCIe configuration space register that is checked before the write. This offset shall be dword aligned (i.e. bits [1:0] are 00b).
   * - Match AND Mask
     - Integer
     - Bits 0 to 31 contain the AND mask to be used by the operating system engine during the check.
   * - Match Value
     - Integer
     - Bits 0 to 31 contain the value to be compared by Operating system engine before the write.
   * - Write Register Offset
     - Integer
     - Byte offset of the PCIe configuration space register to be modified. This offset shall be dword aligned (i.e. bits [1:0] are 00b).
   * - Write AND Mask
     - Integer
     - Bits 0 to 31 contain the AND mask to be used by the operating system engine to modify the value to be written to the register indicated by Write Register Offset.
   * - Write OR Mask
     - Integer
     - Bits 0 to 31 contain the OR mask to be used by the operating system engine to modify the value to be written to the register indicated by Write Register Offset.


.. _hpx-example:

\_HPX Example
##################

.. Code-block::

    Method (_HPX, 0) {
        Return (Package(2){
            Package(6){                     // PCI Setting Record
                0x00,                       // Type 0
                0x01,                       // Revision 1
                0x08,                       // CacheLineSize in DWORDS
                0x40,                       // LatencyTimer in PCI clocks
                0x01,                       // Enable SERR (Boolean)
                0x00                        // Enable PERR (Boolean)
            },
            Package(5){                     // PCI-X Setting Record
                0x01,                       // Type 1
                0x01,                       // Revision 1
                0x03,                       // Maximum Memory Read Byte Count
                0x04,                       // Average Maximum Outstanding Split Transactions
                0x07                        // Total Maximum Outstanding Split Transactions
            }
            Package(17){                    // PCI Express Descriptor setting Record (Type 3)
                0x03,                       // Type 3
                0x01,                       // Revision 1
                0x01,                       // Number of Register Descriptors
                0x01FF,                     // Device/Port Type - All types in PCIe 4.0
                0x03,                       // Function Type - All but VFs
                0x01,                       // Configuration Space Location - Capability Structure
                0x10,                       // PCIe Capability ID - PCI Express Cap Struct
                0x12,                       // PCIe Capability Version - Applies to rev 2 and higher
                0x0000,                     // PCIe Vendor ID - N/A
                0x00,                       // VSEC/DVSEC ID - N/A
                0x00,                       // VSEC/DVSEC Rev - N/A
                0x24,                       // Match Register Offset - Device Cap 2
                0x00000002,                 // Match AND Mask - Check Range B
                0x00000002                  // Match Value - CTO Range B supported?
                0x28,                       // Write Register Offset - Device Ctrl 2
                0xFFFFFFF0,                 // Write AND Mask - Clear CTO Range
                0x00000006                  // Write OR Mask - Set CTO range 65 ms to 210 ms
            }
            Package(17){                    // PCI Express Descriptor setting Record (Type 3)
                0x03,                       // Type 3
                0x01,                       // Revision 1
                0x01,                       // Number of Register Descriptors
                0x01FF,                     // Device/Port Type - All types in PCIe 4.0
                0x03,                       // Function Type - All but VFs
                0x01,                       // Configuration Space Location - Capability Structure
                0x10,                       // PCIe Capability ID - PCI Express Cap Struct
                0x12,                       // PCIe Capability Version - Applies to rev 2 and higher
                0x0000,                     // PCIe Vendor ID - N/A
                0x00,                       // VSEC/DVSEC ID - N/A
                0x00,                       // VSEC/DVSEC Rev - N/A
                0x24,                       // Match Register Offset - Device Cap 2
                0x00000006,                 // Match AND Mask - Check Range B/C
                0x00000004                  // Match Value - CTO Range B not supported but C is?
                0x28,                       // Write Register Offset - Device Ctrl 2
                0xFFFFFFF0,                 // Write AND Mask - Clear CTO Range
                0x00000009                  // Write OR Mask - Set CTO range 260 to 900 ms
            }
            Package(17){                    // PCI Express Descriptor setting Record (Type 3)
                0x03,                       // Type 3
                0x01,                       // Revision 1
                0x01,                       // Number of Register Descriptors
                0x01FF,                     // Device/Port Type - All types in PCIe 4.0
                0x03,                       // Function Type - All but VFs
                0x01,                       // Configuration Space Location - Capability Structure
                0x10,                       // PCIe Capability ID - PCI Express Cap Struct
                0x12,                       // PCIe Capability Version - Applies to rev 2 and higher
                0x0000,                     // PCIe Vendor ID - N/A
                0x00,                       // VSEC/DVSEC ID - N/A
                0x00,                       // VSEC/DVSEC Rev - N/A
                0x24,                       // Match Register Offset - Device Cap 2
                0x00000016,                 // Match AND Mask - Check Range B/C and CTO Disable
                0x00000010                  // Match Value - CTO Disable support but no range B/C?
                0x28,                       // Write Register Offset - Device Ctrl 2
                0xFFFFFFFF,                 // Write AND Mask - Don't mask anything
                0x00000010                  // Write OR Mask - Set CTO Disable
            }
        })
    }

 
.. _mat-multiple-apic-table-entry:

\_MAT (Multiple APIC Table Entry)
##################################

This optional object evaluates to a buffer returning data in the format
of a series of Multiple APIC Description Table (MADT) APIC Structure
entries. This object can appear under an I/O APIC or processor object
definition as processors may contain Local APICs. Specific types of MADT
entries are meaningful to (in other words, is processed by) OSPM when
returned via the evaluation of this object as described in :ref:`interrupt-controller-structure-types`.
Other entry types returned by the evaluation of \_MAT are ignored by OSPM.

.. TODO check link above

When \_MAT appears under a Processor object, OSPM uses the ACPI
processor ID in the entries returned from the object's evaluation to
identify the entries corresponding to either the ACPI processor ID of
the Processor object or the value returned by the \_UID object under a
Processor device.

**Arguments:**

    None

**Return Value:**

    A **Buffer** containing a list of Interrupt Controller Structures.

**Example ASL for \_MAT usage:**

.. code-block-asl:: 

    Scope(\_SB) {
        Device(PCI0) {                      // Root PCI Bus
            Name(_HID, EISAID("PNP0A03"))   // Need \_HID for root device
            Device (P64A) {                 // P64A ACPI
                Name (_ADR,0)
                OperationRegion (OPRM, SystemMemory,
                    Offset in system memory of Interrupt Controller Structures,
                    Length in bytes)
                Field (OPRM, ByteAcc, NoLock, Preserve) {
                    MATD, Length in bits
                }
                Method(_MAT, 0){
                    Return (MATD)
                }
                ...
            }                               // end P64A
            ...
        }                                   // end PCI0
        ...
    }                                       // end scope SB


.. _osc-operating-system-capabilities:

\_OSC (Operating System Capabilities)
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

This optional object is a control method that is used by OSPM to
communicate to the platform the feature support or capabilities provided
by a device's driver. This object is a child object of a device and may
also exist in the \\_SB scope, where it can be used to convey platform
wide OSPM capabilities. When supported, \_OSC is invoked by OSPM
immediately after placing the device in the D0 power state. Device
specific objects are evaluated *after* \_OSC invocation. This allows the
values returned from other objects to be predicated on the OSPM feature
support / capability information conveyed by \_OSC. OSPM may evaluate
\_OSC multiple times to indicate changes in OSPM capability to the
device but this may be precluded by specific device requirements. As
such, \_OSC usage descriptions in :ref:`acpi-defined-devices-and-device-specific-objects`, or other governing
specifications describe superseding device specific \_OSC capabilities
and / or preclusions.

\_OSC enables the platform to configure its ACPI namespace
representation and object evaluations to match the capabilities of OSPM.
This enables legacy operating system support for platforms with new
features that make use of new namespace objects that if exposed would
not be evaluated when running a legacy OS. \_OSC provides the capability
to transition the platform to native operating system support of new
features and capabilities when available through dynamic namespace
reconfiguration. \_OSC also allows devices with Compatible IDs to
provide superset functionality when controlled by their native (For
example, \_HID matched) driver as appropriate objects can be exposed
accordingly as a result of OSPM's evaluation of \_OSC.


**Arguments: (4)**

    Arg0 - A **Buffer** containing a UUID

    Arg1 - An **Integer** containing a Revision ID of the buffer format

    Arg2 - An **Integer** containing a count of entries in Arg3

    Arg3 - A **Buffer** containing a list of DWORD capabilities

    **Return Value:**

    A **Buffer** containing a list of capabilities

**Argument Information**

Arg0: UUID - used by the platform in conjunction with Revision ID to
ascertain the format of the Capabilities buffer.

Arg1: Revision ID - The revision of the Capabilities Buffer format. The
revision level is specific to the UUID.

Arg2: Count - Number of DWORDs in the Capabilities Buffer in Arg3

Arg3: Capabilities Buffer - Buffer containing the number of DWORDs
indicated by Count. The first DWORD of this buffer contains standard bit
definitions as described below. Subsequent DWORDs contain UUID-specific
bits that convey to the platform the capabilities and features supported
by OSPM. Successive revisions of the Capabilities Buffer must be
backwards compatible with earlier revisions. Bit ordering cannot be
changed.

Capabilities Buffers are device-specific and as such are described under
specific device definitions. See :ref:`acpi-defined-devices-and-device-specific-objects`  for any \_OSC definitions for
ACPI devices. The format of the Capabilities Buffer and behavior rules
may also be specified by OEMs and IHVs for custom devices and other
interface or device governing bodies for example, the PCI SIG.

The first DWORD in the capabilities buffer is used to return errors
defined by \_OSC. This DWORD must always be present and may not be
redefined/reused by unique interfaces utilizing \_OSC.

-  Bit [0]- Query Support Flag. If set, the \_OSC invocation is a query
   by OSPM to determine or negotiate with the platform the combination
   of capabilities for which OSPM may take control. In this case, OSPM
   sets bits in the subsequent DWORDs to specify the capabilities for
   which OSPM intends to take control. If clear, OSPM is attempting to
   take control of the capabilities corresponding to the bits set in
   subsequent DWORDs. OSPM may only take control of capabilities as
   indicated by the platform by the result of the query.
-  Bit [1] - Always clear (0).
-  Bit [2] - Always clear (0).
-  Bit [3] - Always clear (0).
-  All others - reserved.


**Return Value Information**

Capabilities Buffer (Buffer) - The platform acknowledges the
Capabilities Buffer by returning a buffer of DWORDs of the same length.
Set bits indicate acknowledgment that OSPM may take control of the
capability and cleared bits indicate that the platform either does not
support the capability or that OSPM may not assume control.

The first DWORD in the capabilities buffer is used to return errors
defined by \_OSC. This DWORD must always be present and may not be
redefined/reused by unique interfaces utilizing \_OSC.

-  Bit [0] - Reserved (not used)
-  Bit [1] - \_OSC failure. Platform Firmware was unable to process the
   request or query. Capabilities bits may have been masked.
-  Bit [2] - Unrecognized UUID. This bit is set to indicate that the
   platform firmware does not recognize the UUID passed in via Arg0.
   Capabilities bits are preserved.
-  Bit [3] - Unrecognized Revision. This bit is set to indicate that the
   platform firmware does not recognize the Revision ID passed in via
   Arg1. Capabilities bits beyond those comprehended by the firmware
   will be masked.
-  Bit [4] - Capabilities Masked. This bit is set to indicate that
   capabilities bits set by driver software have been cleared by
   platform firmware.
-  All others - reserved.

.. NOTE:: OSPM must not use the results of \_OSC evaluation to choose a
   compatible device driver. OSPM must use \_HID, \_CID, or native
   enumerable bus device identification mechanisms to select an
   appropriate driver for a device.

The platform may issue a **Notify**(device, 0x08) to inform OSPM to
re-evaluate \_OSC when the availability of feature control changes.
Platforms must **not **rely, however, on OSPM to evaluate \_OSC after
issuing a **Notify** for proper operation as OSPM cannot guarantee the
presence of a target entity to receive and process the **Notify** for the
device. For example, a device driver for the device may not be loaded at
the time the **Notify** is signaled. Further, the issuance and processing
rules for notification of changes in the Capabilities Buffer is device
specific. As such, the allowable behavior is governed by device
specifications either in :ref:`acpi-defined-devices-and-device-specific-objects` , for ACPI-define devices, or other OEM,
IHV, or device governing body's' device specifications.

It is permitted for \_OSC to return all bits in the Capabilities Buffer
cleared. An example of this is when significant time is required to
disable platform-based feature support. The platform may then later
issue a Notify to tell OSPM to re-evaluate \_OSC to take over native
control. This behavior is also device specific but may also rely on
specific OS capability.

In general, platforms should support both OSPM taking and relinquishing
control of specific feature support via multiple invocations of \_OSC
but the required behavior may vary on a per device basis.

Since platform context is lost when the platform enters the S4 sleeping
state, OSPM must re-evaluate \_OSC upon wake from S4 to restore the
previous platform state. This requirement will vary depending on the
device specific \_OSC functionality.


.. _rules-for-evaluating-osc:

Rules for Evaluating \_OSC
$$$$$$$$$$$$$$$$$$$$$$$$$$$$

This section defines when and how the OS must evaluate \_OSC, as well as
restrictions on firmware implementation.

.. _query-flag:

Query Flag
%%%%%%%%%%%%

If the Query Support Flag (Capabilities DWORD 1, bit 0 ) is set by the
OS when evaluating \_OSC, no hardware settings are permitted to be
changed by firmware in the context of the \_OSC call. It is strongly
recommended that the OS evaluate \_OSC with the Query Support Flag set
until \_OSC returns the Capabilities Masked bit clear, to negotiate the
set of features to be granted to the OS for native support; a platform
may require a specific combination of features to be supported natively
by an OS before granting native control of a given feature.


.. _evaluation-conditions:

Evaluation Conditions
%%%%%%%%%%%%%%%%%%%%%%

The OS must evaluate \_OSC under the following conditions:

During initialization of any driver that provides native support for
features described in the section above. These features may be supported
by one or many drivers, but should only be evaluated by the main bus
driver for that hierarchy. Secondary drivers must coordinate with the
bus driver to install support for these features. Drivers may not
relinquish control of features previously obtained (i.e., bits set in
Capabilities DWORD3 after the negotiation process must be set on all
subsequent negotiation attempts.)

When a Notify(<device>, 8) is delivered to the PCI Host Bridge device.

Upon resume from S4. Platform firmware will handle context restoration
when resuming from S1-S3.


Sequence of \_OSC Calls
%%%%%%%%%%%%%%%%%%%%%%%%%

The following rules govern sequences of calls to \_OSC that are issued
to the same host bridge and occur within the same boot.

-  The OS is permitted to evaluate \_OSC an arbitrary number of times.
-  If the OS declares support of a feature in the Status Field in one
   call to \_OSC, then it must preserve the set state of that bit
   (declaring support for that feature) in all subsequent calls.
-  If the OS is granted control of a feature in the Control Field in one
   call to \_OSC, then it must preserve the set state of that bit
   (requesting that feature) in all subsequent calls.
-  Firmware may not reject control of any feature it has previously
   granted control to.
-  There is no mechanism for the OS to relinquish control of a feature
   previously requested and granted.


.. _platform-wide-ospm-capabilities:

Platform-Wide OSPM Capabilities
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

OSPM evaluates \\_SB._OSC to convey platform-wide OSPM capabilities to
the platform. Argument definitions are as follows:

    **Arguments: (4)**

    Arg0 - UUID **(Buffer)**: 0811B06E-4A27-44F9-8D60-3CBBC22E7B48

    Arg1 - Revision ID **(Integer)**: 1

    Arg2 - Count of Entries in Arg3 **(Integer)**: 2

    Arg3 - DWORD capabilities **(Buffer)**: First DWORD: as described in :ref:`osc-operating-system-capabilities`, Second DWORD: see the following table. 

.. list-table:: **Platform-Wide \_OSC Capabilities DWORD 2**
   :name: platform-wide-osc-capabilities-dword-2
   :widths: 10 20 70

   * - **Bits**
     - **Field Name**
     - **Definition**
   * - 0
     - Processor Aggregator Device Support
     - This bit is set if OSPM supports the Processor Aggregator device as described in Processor Aggregator Device  {add link}
   * - 1
     - \_PPC \_OST Processing Support
     - This bit is set if OSPM will evaluate the \_OST object defined under a processor as a result of \_PPC change notification (Notify 0x80).
   * - 2
     - \_PR3 Support
     - This bit is set if OSPM supports reading \_PR3and using power resources to switch power. Note this handshake translates to an operating model that the platform and OSPM supports both the power model containing both D3hot and D3.
   * - 3
     - Insertion / Ejection \_OST Processing Support
     - This bit is set if OSPM will evaluate the \_OST object defined under a device when processing insertion and ejection source event codes.
   * - 4
     - APEI Support
     - This bit is set if OSPM supports the ACPI Platform Error Interfaces. See ACPI Platform Error Interfaces (APEI)  {add link}
   * - 5
     - CPPC Support
     - This bit is set if OSPM supports controlling processor performance via the interfaces described in the \_CPC object.
   * - 6
     - CPPC 2 Support
     - This bit is set if OSPM supports revision 2 of the \_CPC object.
   * - 7
     - Platform Coordinated Low Power Idle Support
     - This bit is set if OSPM supports platform coordinated low power idle states (see note below)*.
   * - 8
     - OS Initiated Low Power Idle Support
     - This bit is set if OSPM supports OS initiated low power idle states. \*(see note, below).
   * - 9
     - Fast Thermal Sampling support
     - This bit is set if OSPM supports \_TFP.
   * - 10
     - Greater Than 16 p-state support
     - This bit is set if OSPM supports greater than 16 p-states. If clear, no more than 16 p-states are supported.
   * - 11
     - Generic Event Device support
     - This bit is set if OSPM supports parsing of the generic event device.
   * - 12
     - Diverse CPPC Highest Optimization Support
     - This bit is set if OSPM can process processor device notifications for changes in CPPC Highest Performance. It also indicates support for optimizing for performance domains with diverse Highest Performance capabilities.  Potential OS optimizations for diverse CPPC highest performance include but are not limited to placement of work on specific logical processors yielding a performance or power benefit.  Note: These optimizations are independent of the platform's existing ability to expose diverse Highest Performance to OSPM as well as OSPM support for the MADT GICC's Processor Power Efficiency Class.
   * - 13
     - Interrupt ResourceSource support
     - This bit is set if OSPM supports the usage of the ResourceSource in the extended interrupt descriptor. As part of the handshake provided through \_OSC, the platform will indicate to the OS whether or not it supports usage of ResourceSource. If not set, the OS may choose to ignore the ResourceSource parameter in the extended interrupt descriptor.
   * - 14
     - Flexible Address Space for CPPC Registers
     - This bit is set if OSPM supports any CPPC register being located in PCC, SystemMemory, SystemIO, or Functional Fixed Hardware address spaces. If not set, per-register restrictions described in ACPI Specification 6.1 apply.
   * - 15
     - GHES_ASSIST Support
     - This bit is set if OSPM supports the GHES_ASSIS Flag in HEST Error Structures. See ACPI Platform Error Interfaces (APEI) {add link}
   * - 16
     - Multi PCC channel support for CPPC
     - The OSPM sets this bit when it supports multiple PCC channels for the CPPC protocol.
   * - 17
     - Generic Initiator Support
     - This bit is set if OSPM supports the Generic Initiator Affinity Structure in SRAT.
   * - 31:18
     - 
     - Reserved (must be 0)

.. NOTE:: \* As part of the handshake provided through _OSC, the OS will pass in flags to indicate whether it supports Platform Coordinated Low Power Idle or OS Initiated Low Power Idle or both (see "Idle State Coordination", Section 8.4.4.2), through flags 7 and 8. The platform will indicate which of the modes it supports in its response by clearing flags that are not supported. If both are supported, the default is platform coordinated and OSPM can switch the platform to OS Initiated via a processor architecture specific mechanism. By setting either flag 7 or 8 or both, the OSPM is asserting it supports any objects associated with Low Power Idle states (see LPI in Section 8.4.4.3, RDI in Section 8.5, and passive power resources in Section 7.2.5), and supports processor containers (see Section 8.4.3.1).

.. TODO: need to replace section references above with internal links.

**Return Value Information**

Capabilities Buffer (Buffer) - The platform acknowledges the
Capabilities Buffer by returning a buffer of DWORDs of the same length.
Set bits indicate acknowledgment and cleared bits indicate that the
platform does not support the capability.


.. _deprecated-osc-implementation-example-for-pci-host-bridge-devices:

{deprecated} OSC Implementation Example for PCI Host Bridge Devices
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

The following section is an excerpt from the PCI Firmware Specification
Revision 3.0 and is reproduced with the permission of the PCI SIG.

.. NOTE:: The PCI SIG owns the definition of \_OSC behavior and parameter bit
   definitions for PCI devices. In the event of a discrepancy between
   the following example and the PCI Firmware Specification, the latter
   has precedence.

The \_OSC interface defined in this section applies only to "Host
Bridge" ACPI devices that originate PCI, PCI-X or PCI Express
hierarchies. These ACPI devices must have a \_HID of (or \_CID
including) either EISAID("PNP0A03") or EISAID("PNP0A08"). For a host
bridge device that originates a PCI Express hierarchy, the \_OSC
interface defined in this section is required. For a host bridge device
that originates a PCI/PCI-X bus hierarchy, inclusion of an \_OSC object
is optional.

-  The \_OSC interface for a PCI/PCI-X/PCI Express hierarchy is
   identified by the following UUID: 33DB4D5B-1FF7-401C-9657-7441C03DD766

A revision ID of 1 encompasses fields defined in this section of this
revision of this specification, comprised of 3 DWORDs, including the
first DWORD described by the generic ACPI definition of \_OSC.

The first DWORD in the \_OSC Capabilities Buffer contain bits are
generic to \_OSC and include status and error information.

The second DWORD in the \_OSC capabilities buffer is the Support Field.
Bits defined in the Support Field provide information regarding OS
supported features. Contents in the Support Field are passed one-way;
the OS will disregard any changes to this field when returned. See :ref:`pci-x-setting-record-content`  for
descriptions of capabilities bits in this field passed as a parameter
into the \_OSC control method.

The third DWORD in the \_OSC Capabilities Buffer is the Control Field.
Bits defined in the Control Field are used to submit request by the OS
for control/handling of the associated feature, typically (but not
excluded to) those features that utilize native interrupts or events
handled by an OS-level driver. See :ref:`platform-wide-osc-capabilities-dword-2` for descriptions of
capabilities bits in this field passed as a parameter into the \_OSC
control method. If any bits in the Control Field are returned cleared
(masked to zero) by the \_OSC control method, the respective feature is
designated unsupported by the platform and must not be enabled by the
OS. Some of these features may be controlled by platform firmware prior
to OS boot or during runtime for a legacy OS, while others may be
disabled/inoperative until native OS support is available. See the
following table for descriptions of capabilities bits in this returned
field.

.. TODO: link in paragraph above not working

If the \_OSC control method is absent from the scope of a host bridge
device, then the OS must not enable or attempt to use any features
defined in this section for the hierarchy originated by the host bridge.
Doing so could contend with platform firmware operations, or produce
undesired results. It is recommended that a machine with multiple host
bridge devices should report the same capabilities for all host bridges,
and also negotiate control of the features described in the Control
Field in the same way for all host bridges.


.. list-table:: **Interpretation of \_OSC Support Field**
   :name: interpretation-of-osc-support-field
   :widths: 15 85

   * - **Support Field bit offset**
     - **Interpretation**
   * - 0
     - Extended PCI Config operation regions supported  The OS sets this bit to 1 if it supports ASL accesses through PCI Config operation regions to extended configuration space (offsets greater than 0xFF). Otherwise, the OS sets this bit to 0.
   * - 1
     - Active State Power Management supported  The OS sets this bit to 1 if it natively supports configuration of Active State Power Management registers in PCI Express devices. Otherwise, the OS sets this bit to 0.
   * - 2
     - Clock Power Management Capability supported  The OS sets this bit to 1 if it supports the Clock Power Management Capability, and will enable this feature during a native hot plug insertion event if supported by the newly added device. Otherwise, the OS sets this bit to 0.  Note: The Clock Power Management Capability is defined in an errata to the PCI Express Base Specification, 1.0.
   * - 3
     - PCI Segment Groups supported  The OS sets this bit to 1 if it supports PCI Segment Groups as defined by the \_SEG object, and access to the configuration space of devices in PCI Segment Groups as described by this specification. Otherwise, the OS sets this bit to 0.
   * - 4
     - MSI supported  The OS sets this bit to 1 if it supports configuration of devices to generate message-signaled interrupts, either through the MSI Capability or the MSI-X Capability. Otherwise, the OS sets this bit to 0.
   * - 5-31
     - *Reserved*
	 

.. list-table:: **Interpretation of \_OSC Control Field, Passed in via Arg3**
   :name: interpretation-of-osc-control-field-passed-in-via-arg3
   :widths: 15 85

   * - **Control Field bit offset**
     - **Interpretation**
   * - 0
     - PCI Express Native Hot Plug control  The OS sets this bit to 1 to request control over PCI Express native hot plug. If the OS successfully receives control of this feature, it must track and update the status of hot plug slots and handle hot plug events as described in the PCI Express Base Specification.
   * - 1
     - SHPC Native Hot Plug control  The OS sets this bit to 1 to request control over PCI/PCI-X Standard Hot-Plug Controller (SHPC) hot plug. If the OS successfully receives control of this feature, it must track and update the status of hot plug slots and handle hot plug events as described in the SHPC Specification.
   * - 2
     - PCI Express Native Power Management Events control  The OS sets this bit to 1 to request control over PCI Express native power management event interrupts (PMEs). If the OS successfully receives control of this feature, it must handle power management events as described in the PCI Express Base Specification.
   * - 3
     - PCI Express Advanced Error Reporting (AER) control  The OS sets this bit to 1 to request control over PCI Express AER. If the OS successfully receives control of this feature, it must handle error reporting through the AER Capability as described in the PCI Express Base Specification.
   * - 4
     - PCI Express Capability Structure control  The OS sets this bit to 1 to request control over the PCI Express Capability Structures (standard and extended) defined in the PCI Express Base Specification version 1.1. These capability structures are the PCI Express Capability, the virtual channel extended capability, the power budgeting extended capability, the advanced error reporting extended capability, and the serial number extended capability. If the OS successfully receives control of this feature, it is responsible for configuring the registers in all PCI Express Capabilities in a manner that complies with the PCI Express Base Specification. Additionally, the OS is responsible for saving and restoring all PCI Express Capability register settings across power transitions when register context may have been lost.
   * - 5-31
     - *Reserved*


.. list-table:: **Interpretation of \_OSC Control Field, Returned Value**
   :name: interpretation-of-osc-control-field-returned-value
   :widths: 15 85

   * - **Control Field bit offset**
     - **Interpretation**
   * - 0
     - PCI Express Native Hot Plug control  The firmware sets this bit to 1 to grant control over PCI Express native hot plug interrupts. If firmware allows the OS control of this feature, then in the context of the \_OSC method it must ensure that all hot plug events are routed to device interrupts as described in the PCI Express Base Specification. Additionally, after control is transferred to the OS, firmware must not update the state of hot plug slots, including the state of the indicators and power controller. If control of this feature was requested and denied or was not requested, firmware returns this bit set to 0.
   * - 1
     - SHPC Native Hot Plug control  The firmware sets this bit to 1 to grant control over control over PCI/PCI-X Standard Hot-Plug Controller (SHPC)hot plug. If firmware allows the OS control of this feature, then in the context of the \_OSC method it must ensure that all hot plug events are routed to device interrupts as described in the SHPC Specification. Additionally, after control is transferred to the OS, firmware must not update the state of hot plug slots, including the state of the indicators and power controller. If control of this feature was requested and denied or was not requested, firmware returns this bit set to 0.
   * - 2
     - PCI Express Native Power Management Events control  The firmware sets this bit to 1 to grant control over control over PCI Express native power management event interrupts (PMEs). If firmware allows the OS control of this feature, then in the context of the \_OSC method it must ensure that all PMEs are routed to root port interrupts as described in the PCI Express Base Specification. Additionally, after control is transferred to the OS, firmware must not update the PME Status field in the Root Status register or the PME Interrupt Enable field in the Root Control register. If control of this feature was requested and denied or was not requested, firmware returns this bit set to 0.
   * - 3
     - PCI Express Advanced Error Reporting control  The firmware sets this bit to 1 to grant control over PCI Express Advanced Error Reporting. If firmware allows the OS control of this feature, then in the context of the \_OSC method it must ensure that error messages are routed to device interrupts as described in the PCI Express Base Specification. Additionally, after control is transferred to the OS, firmware must not modify the Advanced Error Reporting Capability. If control of this feature was requested and denied or was not requested, firmware returns this bit set to 0.
   * - 4
     - PCI Express Capability Structure control  The firmware sets this bit to 1 to grant control over the PCI Express Capability. If the firmware does not grant control of this feature, firmware must handle configuration of the PCI Express Capability Structure.  If firmware grants the OS control of this feature, any firmware configuration of the PCI Express Capability may be overwritten by an OS configuration, depending on OS policy.
   * - 5-31
     - *Reserved*


.. _deprecated-asl-example:

{deprecated} ASL Example
#########################

A sample \_OSC implementation for a mobile system incorporating a PCI
Express hierarchy is shown below::

    Device(PCI0) // Root PCI bus
    {
        Name(_HID,EISAID("PNP0A08"))            // PCI Express Root Bridge
        Name(_CID,EISAID("PNP0A03"))            // Compatible PCI Root Bridge
        Name(SUPP,0)                            // PCI \_OSC Support Field value
        Name(CTRL,0)                            // PCI \_OSC Control Field value
        Method(_OSC,4)
        {                                       // Check for proper UUID
            If(LEqual(Arg0,ToUUID("33DB4D5B-1FF7-401C-9657-7441C03DD766")))
            {
                                        // Create DWord-adressable fields from the Capabilities Buffer
                CreateDWordField(Arg3,0,CDW1)
                CreateDWordField(Arg3,4,CDW2)
                CreateDWordField(Arg3,8,CDW3)
                                                // Save Capabilities DWord2 & 3
                Store(CDW2,SUPP)
                Store(CDW3,CTRL)
                // Only allow native hot plug control if OS supports:
                // \* ASPM
                // \* Clock PM
                // \* MSI/MSI-X
                If(LNotEqual(And(SUPP, 0x16), 0x16))
                {
                    And(CTRL,0x1E,CTRL)         // Mask bit 0 (and undefined bits)
                }
                // Always allow native PME, AER (no dependencies)
                // Never allow SHPC (no SHPC controller in this system)
                And(CTRL,0x1D,CTRL)
                If(LNot(And(CDW1,1)))           // Query flag clear?
                {                               // Disable GPEs for features granted native control.
                    If(And(CTRL,0x01))          // Hot plug control granted?
                    {
                        Store(0,HPCE)           // clear the hot plug SCI enable bit
                        Store(1,HPCS)           // clear the hot plug SCI status bit
                    }
                    If(And(CTRL,0x04))          // PME control granted?
                    {
                        Store(0,PMCE)           // clear the PME SCI enable bit
                        Store(1,PMCS)           // clear the PME SCI status bit
                    }
                    If(And(CTRL,0x10))          // OS restoring PCIe cap structure?
                    {                           // Set status to not restore PCIe cap structure
                                                // upon resume from S3
                        Store(1,S3CR)
                    }
                }
                If(LNotEqual(Arg1,One))
                {                               // Unknown revision
                    Or(CDW1,0x08,CDW1)
                }
                If(LNotEqual(CDW3,CTRL))
                {                               // Capabilities bits were masked
                    Or(CDW1,0x10,CDW1)
                }
                                                // Update DWORD3 in the buffer
                Store(CTRL,CDW3)
                Return(Arg3)
            } Else {
                Or(CDW1,4,CDW1)                 // Unrecognized UUID
                Return(Arg3)
            }
        }                                       // End \_OSC
    } // End PCI0


.. _prs-possible-resource-settings: 

\_PRS (Possible Resource Settings)
####################################

This optional object evaluates to a byte stream that describes the
possible resource settings for the device. When describing a platform,
specify a \_PRS for all the configurable devices. Static
(non-configurable) devices do not specify a \_PRS object. The
information in this package is used by OSPM to select a conflict-free
resource allocation without user intervention. This method must not
reference any operation regions that have not been declared available by
a \_REG method.

The format of the data in a \_PRS object follows the same format as the
\_CRS object (for more information, see the \_CRS object definition.

.. TODO: add link to CRS object above.

If the device is disabled when \_PRS is called, it must remain disabled.

**Arguments:**

    None

**Return Value:**

    A **Buffer** containing a Resource Descriptor byte stream


.. _prt-pci-routing-table:

\_PRT (PCI Routing Table)
###########################

PCI interrupts are inherently non-hierarchical. PCI interrupt pins are
wired to interrupt inputs of the interrupt controllers. The \_PRT object
provides a mapping from PCI interrupt pins to the interrupt inputs of
the interrupt controllers. The \_PRT object is required under all PCI
root bridges. \_PRT evaluates to a package that contains a list of
packages, each of which describes the mapping of a PCI interrupt pin.

**Arguments:**

    None

**Return Value:**

    A **Package** containing variable-length list of PCI interrupt mapping
    packages, as described below

.. NOTE:: The PCI function number in the Address field of the \_PRT packages must be 0xFFFF, indicating "any" function number or "all functions".

The \_PRT mapping packages have the fields listed in the table below.


.. list-table:: **Mapping Fields**
   :name: mapping-fields
   :widths: 10 10 80

   * - **Field**
     - **Type**
     - **Description**
   * - Address
     - DWORD
     - The address of the device (uses the same format as \_ADR).
   * - Pin
     - Byte
     - The PCI pin number of the device (0-INTA, 1-INTB, 2-INTC, 3-INTD).
   * - Source
     - NamePath  Or  Byte
     - Name of the device that allocates the interrupt to which the above pin is connected. The name can be a fully qualified path, a relative path, or a simple name segment that utilizes the namespace search rules. Note: This field is a NamePath and not a String literal, meaning that it should not be surrounded by quotes. If this field is the integer constant Zero (or a Byte value of 0), then the interrupt is allocated from the global interrupt pool.
   * - Source Index
     - DWORD
     - Index that indicates which resource descriptor in the resource template of the device pointed to in the Source field this interrupt is allocated from. If the Source field is the Byte value zero, then this field is the global system interrupt number to which the pin is connected.


There are two ways that \_PRT can be used. Typically, the interrupt
input that a given PCI interrupt is on is configurable. For example, a
given PCI interrupt might be configured for either IRQ 10 or 11 on an
8259 interrupt controller. In this model, each interrupt is represented
in the ACPI namespace as a PCI Interrupt Link Device.

These objects have \_PRS, \_CRS, \_SRS, and \_DIS control methods to
allocate the interrupt. Then, OSPM handles the interrupts not as
interrupt inputs on the interrupt controller, but as PCI interrupt pins.
The driver looks up the device's pins in the \_PRT to determine which
device objects allocate the interrupts. To move the PCI interrupt to a
different interrupt input on the interrupt controller, OSPM uses \_PRS,
\_CRS, \_SRS, and \_DIS control methods for the PCI Interrupt Link
Device.

In the second model, the PCI interrupts are hardwired to specific
interrupt inputs on the interrupt controller and are not configurable.
In this case, the Source field in \_PRT does not reference a device, but
instead contains the value zero, and the Source Index field contains the
global system interrupt to which the PCI interrupt is hardwired.


.. _example-using-_prt-to-describe-pci-irq-routing:

Example: Using \_PRT to Describe PCI IRQ Routing
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

The following example describes two PCI slots and a PCI video chip.
Notice that the interrupts on the two PCI slots are wired differently
(barber-poled)::

    Scope(\_SB) {
        Device(LNKA){
            Name(_HID, EISAID("PNP0C0F"))               // PCI interrupt link
            Name(_UID, 1)
            Name(_PRS, ResourceTemplate(){
                Interrupt(ResourceProducer,...) {10,11} // IRQs 10,11
            })
            Method(_DIS) {...}
            Method(_CRS) {...}
            Method(_SRS, 1) {...}
        }
        Device(LNKB){
            Name(_HID, EISAID("PNP0C0F"))               // PCI interrupt link
            Name(_UID, 2)
            Name(_PRS, ResourceTemplate(){
                Interrupt(ResourceProducer,...) {11,12} // IRQs 11,12
            })
            Method(_DIS) {...}
            Method(_CRS) {...}
            Method(_SRS, 1) {...}
        }
        Device(LNKC){
            Name(_HID, EISAID("PNP0C0F"))               // PCI interrupt link
            Name(_UID, 3)
            Name(_PRS, ResourceTemplate(){
                Interrupt(ResourceProducer,...) {12,14} // IRQs 12,14
            })
            Method(_DIS) {...}
            Method(_CRS) {...}
            Method(_SRS, 1) {...}
        }
        Device(LNKD){
            Name(_HID, EISAID("PNP0C0F"))               // PCI interrupt link
            Name(_UID, 4)
            Name(_PRS, ResourceTemplate(){
                Interrupt(ResourceProducer,...) {10,15} // IRQs 10,15
            })
            Method(_DIS) {...}
            Method(_CRS) {...}
            Method(_SRS, 1) {...}
        }
        Device(PCI0){
            ...
            Name(_PRT, Package{                         // A fully qualified pathname can be used,
                                                        // or a simple name segment utilizing the search rules.
                Package{0x0004FFFF, 0, \\_SB_.LNKA, 0}, // Slot 1, INTA
                Package{0x0004FFFF, 1, \\_SB_.LNKB, 0}, // Slot 1, INTB
                Package{0x0004FFFF, 2, \\_SB_.LNKC, 0}, // Slot 1, INTC
                Package{0x0004FFFF, 3, \\_SB_.LNKD, 0}, // Slot 1, INTD
                Package{0x0005FFFF, 0, LNKB, 0},        // Slot 2, INTA
                Package{0x0005FFFF, 1, LNKC, 0},        // Slot 2, INTB
                Package{0x0005FFFF, 2, LNKD, 0},        // Slot 2, INTC
                Package{0x0005FFFF, 3, LNKA, 0}, // Slot 2, INTD
                Package{0x0006FFFF, 0, LNKC, 0}         // Video, INTA
            })
        }
    }


.. _pxm-proximity:

\_PXM (Proximity)
###################

This optional object is used to describe proximity domain associations
within a machine. \_PXM evaluates to an integer that identifies a device
as belonging to a Proximity Domain defined in the System Resource
Affinity Table (SRAT). OSPM assumes that two devices in the same
proximity domain are tightly coupled. OSPM could choose to optimize its
behavior based on this. For example, in a system with four processors
and six memory devices, there might be two separate proximity domains (0
and 1), each with two processors and three memory devices. In this case,
the OS may decide to run some software threads on the processors in
proximity domain 0 and others on the processors in proximity domain 1.
Furthermore, for performance reasons, it could choose to allocate memory
for those threads from the memory devices inside the proximity domain
common to the processor and the memory device rather than from a memory
device outside of the processor's proximity domain.

Children of a device belong to the same proximity domain as their parent
unless they contain an overriding \_PXM. Proximity domains do not imply
any ejection relationships.

OSPM shall make no assumptions about the proximity or nearness of
different proximity domains. The difference between two integers
representing separate proximity domains does not imply distance between
the proximity domains (in other words, proximity domain 1 is not assumed
to be closer to proximity domain 0 than proximity domain 6).

If the Local APIC ID / Local SAPIC ID / Local x2APIC ID or the GICC ACPI
Processor UID of a dynamically added processor is not present in the
System Resource Affinity Table (SRAT), a \_PXM object must exist for the
processor's device or one of its ancestors in the ACPI Namespace. See
the System Resource Affinity Table (SRAT) for more information.

.. TODO: add SRAT link above

**Arguments:**

    None

**Return Value:**

    An **Integer** (DWORD) containing a proximity domain identifier.


.. _sli-system-locality-information:

\_SLI (System Locality Information)
####################################

The System Locality Information Table (SLIT) table defined in :ref:`generic-initiator-affinity-structure` provides relative
distance information between all System Localities for use during OS
initialization.

The value of each Entry[*i,j*] in the SLIT table, where i represents a row
of a matrix and *j* represents a column of a matrix, indicates the
relative distances from System Locality / Proximity Domain i to every
other System Locality *j* in the system (including itself).

The *i,j* row and column values correlate to the value returned by the
\_PXM object in the ACPI namespace. See :ref:`pxm-proximity`  for
more information.

Dynamic runtime reconfiguration of the system may cause the distance
between System Localities to change.

\_SLI is an optional object that enables the platform to provide the OS
with updated relative System Locality distance information at runtime.
\_SLI provide OSPM with an update of the relative distance from System
Locality i to all other System Localities in the system.

**Arguments:**

    None

**Return Value:**

    A **Buffer** containing a system locality information table

If System Locality i >= N, where N is the number of System Localities,
the \_SLI method returns a buffer that contains these relative
distances::

  [(i, 0), (i, 1), ..., (i, i-1), (i, i), (0, i), (1, i), ...(i-1, i), (i, i)]

If System Locality i < N, the \_SLI method returns a buffer that
contains these relative distances::

 [(i, 0), (i, 1), ..., (i, i), ...,(i, N-1), (0, i), (1, i),...(i, i), ..., (N-1, i)]

.. NOTE:: (*i, i*) is always a value of 10.


.. figure:: Device_Configuration-6.png
   :name: system-locality-information-table

   **System Locality information Table**


The System Locality information Table diagrams a 4-node system
where the nodes are numbered 0 through 3 (Node n = Node 3) and the
granularity is at the node level for the NUMA distance information. In
this example we assign System Localities / Proximity Domain numbers
equal to the node numbers (0-3). The NUMA relative distances between
proximity domains as implemented in this system are described in the
matrix represented in :ref:`example-relative-distances-between-proximity-domains`. Proximity Domains are
represented by the numbers in the top row and left column. Distances are
represented by the values in cells internal in the table from the
domains.

.. table:: **Example Relative Distances Between Proximity Domains**
   :name: example-relative-distances-between-proximity-domains
 
   +-------------+-------------+-------------+-------------+-------------+
   | Proximity   | 0           | 1           | 2           | 3           |
   | Domain      |             |             |             |             |
   +-------------+-------------+-------------+-------------+-------------+
   | 0           | 10          | 15          | 20          | 18          |
   +-------------+-------------+-------------+-------------+-------------+
   | 1           | 15          | 10          | 16          | 24          |
   +-------------+-------------+-------------+-------------+-------------+
   | 2           | 20          | 16          | 10          | 12          |
   +-------------+-------------+-------------+-------------+-------------+
   | 3           | 18          | 24          | 12          | 10          |
   +-------------+-------------+-------------+-------------+-------------+

An example of these distances between proximity domains encoded in a
System Locality Information Table for consumption by OSPM at boot time
is described in the table below.

.. list-table:: Example System Locality Information Table
   :name: example-system-locality-information-table
   :widths: 15 10 10 65

   * - **Field**
     - **Byte Length**
     - **Byte Offset**
     - **Description**
   * - **Header**
     - 
     - 
     - 
   * - Signature
     - 4
     - 0
     - 'SLIT'.
   * - Length
     - 4
     - 4
     - 60
   * - Revision
     - 1
     - 8
     - 1
   * - Checksum
     - 1
     - 9
     - Entire table must sum to zero.
   * - OEMID
     - 6
     - 10
     - OEM ID.
   * - OEM Table ID
     - 8
     - 16
     - For the System Locality Information Table, the table ID is the manufacturer model ID.
   * - OEM Revision
     - 4
     - 24
     - OEM revision of System Locality Information Table for supplied OEM Table ID.
   * - Creator ID
     - 4
     - 28
     - Vendor ID of utility that created the table. For the DSDT, RSDT, SSDT, and PSDT tables, this is the ID for the ASL Compiler.
   * - Creator Revision
     - 4
     - 32
     - Revision of utility that created the table. For the DSDT, RSDT, SSDT, and PSDT tables, this is the revision for the ASL Compiler.
   * - Number of System Localities
     - 8
     - 36
     - 4
   * - Entry[0][0]
     - 1
     - 44
     - 10
   * - Entry[0][1]
     - 1
     - 45
     - 15
   * - Entry[0][2]
     - 1
     - 46
     - 20
   * - Entry[0][3]
     - 1
     - 47
     - 18
   * - Entry[1][0]
     - 1
     - 48
     - 15
   * - Entry[1][1]
     - 1
     - 49
     - 10
   * - Entry[1][2]
     - 1
     - 50
     - 16
   * - Entry[1][3]
     - 1
     - 51
     - 24
   * - Entry[2][0]
     - 1
     - 52
     - 20
   * - Entry[2][1]
     - 1
     - 53
     - 16
   * - Entry[2][2]
     - 1
     - 54
     - 10
   * - Entry[2][3]
     - 1
     - 55
     - 12
   * - Entry[3][0]
     - 1
     - 56
     - 18
   * - Entry[3][1]
     - 1
     - 57
     - 24
   * - Entry[3][2]
     - 1
     - 58
     - 12
   * - Entry[3][3]
     - 1
     - 59
     - 10
	 
If a new "Node 4" is added, then the following table represents the updated system's NUMA relative distances of proximity domains.

.. table:: **Example Relative Distances Between Proximity Domains - 5 Node**
   :name: example-relative-distances-between-proximity-domains-5-node
   :widths: auto

   +-----------+-----------+-----------+-----------+-----------+-----------+
   | Proximity | 0         | 1         | 2         | 3         | 4         |
   | Domain    |           |           |           |           |           |
   +===========+===========+===========+===========+===========+===========+
   | 0         | 10        | 15        | 20        | 18        | 17        |
   +-----------+-----------+-----------+-----------+-----------+-----------+
   | 1         | 15        | 10        | 16        | 24        | 21        |
   +-----------+-----------+-----------+-----------+-----------+-----------+
   | 2         | 20        | 16        | 10        | 12        | 14        |
   +-----------+-----------+-----------+-----------+-----------+-----------+
   | 3         | 18        | 24        | 12        | 10        | 23        |
   +-----------+-----------+-----------+-----------+-----------+-----------+
   | 4         | 17        | 21        | 14        | 23        | 10        |
   +-----------+-----------+-----------+-----------+-----------+-----------+

The new node's \_SLI object would evaluate to a buffer containing
[17,21,14,23,10,17,21,14,23,10].

.. NOTE:: Some systems support interleave memory across the nodes. The SLIT representation of these systems is implementation specific.


.. _srs-set-resource-settings:

\_SRS (Set Resource Settings)
##############################

This optional control method takes one byte stream argument that
specifies a new resource allocation for a device. The resource
descriptors in the byte stream argument must be specified exactly as
listed in the \_CRS byte stream - meaning that the identical resource
descriptors must appear in the identical order, resulting in a buffer of
exactly the same length. Optimizations such as changing an IRQ
descriptor to an IRQNoFlags descriptor (or vice-versa) must not be
performed. Similarly, changing StartDependentFn to StartDependentFnNoPri
is not allowed. A \_CRS object can be used as a template to ensure that
the descriptors are in the correct format. For more information, see the
\_CRS object definition.

The settings must take effect before the \_SRS control method returns.

This method must not reference any operation regions that have not been
declared available by a \_REG method.

If the device is disabled, \_SRS enables the device at the specified
resources. \_SRS is not used to disable a device; use the \_DIS control
method instead.

**Arguments: (1)**

    Arg0 - A **Buffer** containing a Resource Descriptor byte stream

**Return Value:**

    None


.. _cca-cache-coherency-attribute:

\_CCA (Cache Coherency Attribute)
###################################

The \_CCA object returns whether or not a bus-master device supports
hardware managed cache coherency. Expected values are 0 to indicate it
is not supported, and 1 to indicate that it is supported. All other
values are reserved.

On platforms for which existing default cache-coherency behavior of the
OS is not adequate, \_CCA enables the OS to adapt to the differences. If
used, \_CCA must be included under all bus-master-capable devices
defined as children of \\_SB, to ensure that the operating system knows
when it can rely on hardware managed cache coherency. The value of \_CCA
is inherited by all descendants of these devices, so it need not be
repeated for their children devices and will be ignored by OSPM if it is
provided there. This includes slave devices on a shared DMA controller;
thus these DMA controllers must also be defined in the namespace under
the System Bus and include a \_CCA object.

If a device indicates it does not have hardware cache coherency support,
then OSPM must use a software cache flushing algorithm to ensure stale
or invalid data is not accessed from the caches.

\__CCA objects are only relevant for devices that can access CPU-visible
memory, such as devices that are DMA capable. On ARM based systems, the
\_CCA object must be supplied all such devices. On Intel platforms, if
the \_CCA object is not supplied, the OSPM will assume the devices are
hardware cache coherent.

**Arguments:**

    None

**Return Value:**

    An **Integer** indicating the device's support for hardware cache coherency::

        0 - The device does not have hardware managed cache coherency
        1 - The device has hardware managed cache coherency
        Other Values - Reserved

.. NOTE:: There are restrictions related to when this object is evaluated which have implications for implementing this object as a control method. The \_CCA method must only access Operation Regions that have been indicated to be available as defined by the \_REG method. The \_REG method is described in :ref:`reg-region`.


.. _cca-example-asl:

\_CCA Example ASL:
############################
.. Code-block::
    
    Scope (\_SB) {
        ...
        Device (XHCI) {
            ...
            Name (_CCA, ZERO)                       // Cache-incoherent bus-master, child of \\_SB
            ...
        }
        ...
        Device (PCI0) {                             // Root PCI Bus
            ...
            Name (_CCA, ONE)                        // Cache-coherent bus-master, child of \\_SB
            ...
            Device (PRT0) {
                ...                                 // Bus-master-capable, not a child of \\_SB
                ...                                 // Will inherit coherency from PCI0, no \_CCA required
                Device (NIC0) {
                    ...                             // Bus-master-capable, not a child of \\_SB
                    ...                             // Will inherit coherency from PRT0, no \_CCA required
                }
            }
        }
        ...
        Device (SDHC) {
            ...
            Name (_CCA, ONE)                        // Cache-coherent bus-master-capable, child of \\_SB
            ...
        }
        ...
        Device (GPIO) {
            ...                                     // Not bus-master-capable
            ...                                     // \_CCA not valid
        }
        ...
        Device (DMAC) {
            ...                                     // DMA controller; \_CCA must be specified
            Name (_CCA, ONE)                        // Cache coherent bus-master, child of \\_SB
            ...
        }
        ...
        Device (SPI1) {
            ...
            Name (_CRS, ResourceTemplate()
                {
                    FixedDMA(...)                   // Sharing the DMA, thus inherits coherency from it
                    ...
                    ...
                })
            ...                                     // \_CCA not valid
          }       
        }

 

.. _hmaheterogeneous-memory-attributes:

\_HMA(Heterogeneous Memory Attributes)
#######################################

The Heterogeneous Memory Attributes Table (HMAT) defined in :ref:`heterogeneous-memory-attribute-table-hmat`
provides Heterogeneous Memory Attributes. Dynamic runtime reconfiguration of the
system may cause proximities domains or memory attributes to change. If
the "Reservation Hint" is set, new HMAT update shall not reset the
"Reservation Hint" unless the memory range is removed.

\_HMA is an optional object that enables the platform to provide the OS
with updated Heterogeneous Memory Attributes information at runtime.
\_HMA provides OSPM with the latest HMAT in entirety overriding existing
HMAT.

**Arguments:**

    None

**Return Value:**

    A **Buffer** containing entire HMAT.


**Example ASL for \_HMA usage:**

.. Code-block:: 

    Scope (\_SB) {
        Device (Dev1) {
        ...
        }
        Device (Dev2) {
        ...
        }
        Method (_HMA, 0) {
            Return (HMAD)
        }
    }                         // end of \\_SB scope

