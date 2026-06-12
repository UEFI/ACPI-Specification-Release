.. highlight:: none

.. _resource-data-types-for-acpi:

Resource Data Types for ACPI
-----------------------------

The \_CRS, \_PRS, and \_SRS control methods use packages of resource descriptors to describe the resource requirements of devices.


.. _asl-macros-for-resource-descriptors:

ASL Macros for Resource Descriptors
####################################

ASL includes some macros for creating resource descriptors. The ASL
syntax for these macros is defined in :ref:`asl-operator-reference`, along with the other ASL operators.


.. _small-resource-data-type:

Small Resource Data Type
##########################

A small resource data type may be 2 to 8 bytes in size and adheres to the following format:

.. list-table:: Small Resource Data Type Tag Bit Definitions
   :name: small-resource-data-type-tag-bit-definitions
   :widths: auto
   
   * - **Offset**
     - **Field Description**
   * - Byte 0
     - Tag Bit [7]: Type-0 (Small item) || Tag Bits [6:3]: Small item name || Tag Bits [2:0]: Length- *n* bytes
   * - Bytes 1 to *n*
     - Data bytes (Length 0 - 7)


The following small information items are currently defined for Plug and Play devices:

.. list-table:: Small Resource Items
   :name: small-resource-items
   :widths: auto

   * - **Small Item Name**
     - **Value**
   * - *Reserved*
     - 0x00-0x03
   * - IRQ Format Descriptor
     - 0x04
   * - DMA Format Descriptor
     - 0x05
   * - Start Dependent Functions Descriptor
     - 0x06
   * - End Dependent Functions Descriptor
     - 0x07
   * - I/O Port Descriptor
     - 0x08
   * - Fixed Location I/O Port Descriptor
     - 0x09
   * - Fixed DMA Descriptor
     - 0x0A
   * - *Reserved*
     - 0x0B-0x0D
   * - Vendor Defined Descriptor
     - 0x0E
   * - End Tag Descriptor
     - 0x0F


.. _irq-descriptor:

IRQ Descriptor
$$$$$$$$$$$$$$$

**Type 0, Small Item Name 0x4, Length = 2 or 3**

The IRQ data structure indicates that the device uses an interrupt level
and supplies a mask with bits set indicating the levels implemented in
this device. For standard PC-AT implementation there are 15 possible
interrupts so a two-byte field is used. This structure is repeated for
each separate interrupt required.

.. list-table:: IRQ Descriptor Definition
   :name: irq-descriptor-definition
   :widths: 15 85

   * - Offset
     - Field Name
   * - Byte 0
     - Value = 0x22 or 0x23 (0010001nB) - Type = 0, Small item name = 0x4, Length = 2 or 3
   * - Byte 1
     - IRQ mask bits[7:0], \_INT  Bit [0] represents IRQ0, bit[1] is IRQ1, and so on.
   * - Byte 2
     - IRQ mask bits[15:8], \_INT  Bit [0] represents IRQ8, bit[1] is IRQ9, and so on.
   * - Byte 3
     - | IRQ Information. Each bit, when set, indicates this device is capable of driving a certain type of interrupt. (Optional--if not included then assume edge sensitive, high true interrupts.) These bits can be used both for reporting and setting IRQ resources. *Note:* This descriptor is meant for describing interrupts that are connected to PIC-compatible interrupt controllers, which can only be programmed for Active-High-Edge-Triggered or Active-Low-Level-Triggered interrupts. Any other combination is invalid. The Extended Interrupt Descriptor can be used to describe other combinations:
       | Bit [7:6] Reserved (must be 0)  
       | Bit [5] Wake Capability, \_WKC  
       |   0x0 = Not Wake Capable: This interrupt is not capable of waking the system.  
       |   0x1 = Wake Capable: This interrupt is capable of waking the system from a  low-power idle state or a system sleep state.  
       | Bit [4] Interrupt Sharing, \_SHR  
       |   0x0 = Exclusive: This interrupt is not shared with other devices.  
       |   0x1 = Shared: This interrupt is shared with other devices.  
       | Bit [3] Interrupt Polarity, \_LL  
       |   0 Active-High - This interrupt is sampled when the signal is high, or true  
       |   1 Active-Low - This interrupt is sampled when the signal is low, or false. 
       | Bit [2:1] *Ignored*  
       | Bit [0] Interrupt Mode, \_HE  
       |   0 Level-Triggered - Interrupt is triggered in response to signal in a low state.  
       |   1 Edge-Triggered - Interrupt is triggered in response to a change in signal state from low to high.

.. NOTE:: Low true, level sensitive interrupts may be electrically shared, but the process of how this might work is beyond the scope of this specification.

.. NOTE:: If byte 3 is not included, High true, edge sensitive, non-shareable is assumed.

See :ref:`irq-interrupt-resource-descriptor-macro` for a description of the ASL macros that create an IRQ descriptor.


.. _dma-descriptor:

DMA Descriptor
$$$$$$$$$$$$$$$$

**Type 0, Small Item Name 0x5, Length = 2**
   
The DMA data structure indicates that the device uses a DMA channel and supplies a mask with bits set indicating the channels actually implemented in this device. This structure is repeated for each separate channel required.

.. list-table:: DMA Descriptor Definition
   :name: dma-descriptor-definition
   :widths: 15 85

   * - **Offset**
     - **Field Name**
   * - Byte 0
     - Value = 0x2A (00101010B) - Type = 0, Small item name = 0x5, Length = 2
   * - Byte 1
     - DMA channel mask bits [7:0] (channels 0 - 7), \_DMA - Bit [0] is channel 0, etc.
   * - Byte 2
     - | Bit [7] Reserved (must be 0)  
       | Bits [6:5] DMA channel speed supported, \_TYP:
       |   00 Indicates compatibility mode
       |   01 Indicates Type A DMA as described in the EISA
       |   10 Indicates Type B DMA
       |   11 Indicates Type F
       | Bits [4:3] *Ignored*
       | Bit [2] Logical device bus master status, \_BM:
       |   0 Logical device is not a bus master 
       |   1 Logical device is a bus master  
       | Bits [1:0] DMA transfer type preference, \_SIZ:
       |   00 8-bit only 
       |   01 8- and 16-bit 
       |   10 16-bit only 
       |   11 *Reserved*

See :ref:`dma-dma-resource-descriptor-macro` for a description of the ASL macro that creates a DMA descriptor.


.. _start-dependent-functions-descriptor:

Start Dependent Functions Descriptor
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

**Type 0, Small Item Name 0x6, Length = 0 or 1**

Each logical device requires a set of resources. This set of resources
may have interdependencies that need to be expressed to allow
arbitration software to make resource allocation decisions about the
logical device. Dependent functions are used to express these
interdependencies. The data structure definitions for dependent
functions are shown here. For a detailed description of the use of
dependent functions refer to the next section.

.. list-table:: Start Dependent Functions Descriptor Definition
   :name: start-dependent-functions-descriptor-definition
   :widths: 15 85

   * - Offset
     - Field Name
   * - Byte 0
     - | Value = 0x30 or 0x31 (0011000nB) 
       | Type = 0, small item name = 0x6
       | Length = 0 or 1

Start Dependent Function fields may be of length 0 or 1 bytes. The extra
byte is optionally used to denote the compatibility or
performance/robustness priority for the resource group following the
Start DF tag. The compatibility priority is a ranking of configurations
for compatibility with legacy operating systems. This is the same as the
priority used in the PNPBIOS interface. For example, for compatibility
reasons, the preferred configuration for COM1 is IRQ4, I/O 3F8-3FF. The
performance/robustness performance is a ranking of configurations for
performance and robustness reasons. For example, a device may have a
high-performance, bus mastering configuration that may not be supported
by legacy operating systems. The bus-mastering configuration would have
the highest performance/robustness priority while its polled I/O mode
might have the highest compatibility priority.

If the Priority byte is not included, this indicates the dependent
function priority is 'acceptable'. This byte is defined as:

.. list-table:: Start Dependent Function Priority Byte Definition
   :name: start-dependent-function-priority-byte-definition
   :widths: 15 85

   * - Bits
     - Definition
   * - 1:0
     - | Compatibility priority. Acceptable values are:
       |   0 Good configuration: Highest Priority and preferred configuration
       |   1 Acceptable configuration: Lower Priority but acceptable configuration
       |   2 Sub-optimal configuration: Functional configuration but not optimal
       |   3 Reserved
   * - 3:2
     - | Performance/robustness. Acceptable values are:
       |   0 Good configuration: Highest Priority and preferred configuration
       |   1 Acceptable configuration: Lower Priority but acceptable configuration
       |   2 Sub-optimal configuration: Functional configuration but not optimal
       |   3 Reserved
   * - 7:4
     - Reserved (must be 0)

Notice that if multiple Dependent Functions have the same priority, they
are further prioritized by the order in which they appear in the
resource data structure. The Dependent Function that appears earliest
(nearest the beginning) in the structure has the highest priority, and
so on.

See :ref:`startdependentfn-start-dependent-function-resource-descriptor-macro` 
for a description of the ASL macro that creates a Start Dependent
Function descriptor.


.. _end-dependent-functions-descriptor:

End Dependent Functions Descriptor
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

**Type 0, Small Item Name 0x7, Length = 0**
      
Only one End Dependent Function item is allowed per logical device. This
enforces the fact that Dependent Functions cannot be nested.

.. list-table:: End Dependent Functions Descriptor Definition
   :name: end-dependent-functions-descriptor-definition

   * - Offset
     - Field Name
   * - Byte 0
     - Value = 0x38 (00111000B) - Type = 0, Small item name = 0x7, Length =0

See :ref:`enddependentfn-end-dependent-function-resource-descriptor-macro`  for
a description of the ASL macro that creates an End Dependent Functions
descriptor.


.. _io-port-descriptor:

I/O Port Descriptor
$$$$$$$$$$$$$$$$$$$$$$

**Type 0, Small Item Name 0x8, Length = 7**

There are two types of descriptors for I/O ranges. The first descriptor
is a full function descriptor for programmable devices. The second
descriptor is a minimal descriptor for old ISA cards with fixed I/O
requirements that use a 10-bit ISA address decode. The first type
descriptor can also be used to describe fixed I/O requirements for ISA
cards that require a 16-bit address decode. This is accomplished by
setting the range minimum base address and range maximum base address to
the same fixed I/O value.

.. list-table:: I/O Port Descriptor Definition
   :name: io-port-descriptor-definition
   :widths: 10 35 55

   * - Offset
     - Field Name
     - Definition
   * - Byte 0
     - I/O Port Descriptor
     - Value = 0x47 (01000111B) - Type = 0, Small item name = 0x8, Length = 7
   * - Byte 1
     - Information
     - Bits [7:1] Reserved and must be 0  Bit [0] (_DEC)  1 The logical device decodes 16-bit addresses  0 The logical device only decodes address bits[9:0]
   * - Byte 2
     - Range minimum base address, \_MIN bits[7:0]
     - Address bits [7:0] of the minimum base I/O address that the card may be configured for.
   * - Byte 3
     - Range minimum base address, \_MIN bits[15:8]
     - Address bits [15:8] of the minimum base I/O address that the card may be configured for.
   * - Byte 4
     - Range maximum base address, \_MAX bits[7:0]
     - Address bits [7:0] of the maximum base I/O address that the card may be configured for.
   * - Byte 5
     - Range maximum base address, \_MAX bits[15:8]
     - Address bits [15:8] of the maximum base I/O address that the card may be configured for.
   * - Byte 6
     - Base alignment, \_ALN
     - Alignment for minimum base address, increment in 1-byte blocks.
   * - Byte 7
     - Range length, \_LEN
     - The number of contiguous I/O ports requested.

See :ref:`io-io-resource-descriptor-macro`  for a description of the ASL macro that creates an
I/O Port descriptor.


.. _fixed-location-io-port-descriptor:

Fixed Location I/O Port Descriptor
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

**Type 0, Small Item Name 0x9, Length = 3**

This descriptor is used to describe 10-bit I/O locations.

.. list-table:: Fixed-Location I/O Port Descriptor Definition
   :name: fixed-location-io-port-descriptor-definition
   :widths: 10 35 55

   *
     - Offset
     - Field Name
     - Definition
   *
     - Byte 0
     - Fixed Location I/O Port Descriptor
     - Value = 0x4B (01001011B) - Type = 0, Small item name = 0x9, Length = 3
   *
     - Byte 1
     - Range base address, \_BAS bits[7:0]
     - Address bits [7:0] of the base I/O address that the card may be configured for. This descriptor assumes a 10-bit ISA address decode.
   *
     - Byte 2
     - Range base address, \_BAS bits[9:8]
     - Address bits [9:8] of the base I/O address that the card may be configured for. This descriptor assumes a 10-bit ISA address decode.
   *
     - Byte 3
     - Range length, \_LEN
     - The number of contiguous I/O ports requested.

See :ref:`fixedio-fixed-io-resource-descriptor-macro`  for a description of the ASL
macro that creates a Fixed I/O Port descriptor.


.. _fixed-dma-descriptor:

Fixed DMA Descriptor
$$$$$$$$$$$$$$$$$$$$$$

**Type 0, Small Item Name 0xA, Length = 5**
      
The Fixed DMA descriptor provides a means for platforms to statically
assign DMA request lines and channels to devices connected to a shared
DMA controller. This descriptor differs from the DMA descriptor in that
it supports many more DMA request lines and DMA controller channels, as
well as a flexible mapping between the two. The width of the bus used
for transfers to the device is also provided. This structure is repeated
for each separate request line/channel pair required, and can only be
used in the \_CRS object. (Dynamic arbitration of Fixed DMA resource is
not supported.)

.. list-table:: Fixed DMA Resource Descriptor
   :name: fixed-dma-resource-descriptor
   :widths: 15 85

   *
     - Offset
     - Field Name
   *
     - Byte 0
     - Value = 0x55 (01010101B) - Type = 0, Small item name = 0xA, Length = 0x5
   *
     - Byte 1
     - DMA Request Line bits [7:0] \_DMA[7:0]. A platform-relative number uniquely identifying the request line assigned. Request line-to-Controller mapping is done in a controller-specific OS driver.
   *
     - Byte 2
     - DMA Request Line bits [15:8] \_DMA[15:8]
   *
     - Byte 3
     - DMA Channel bits[7:0] \_TYP[7:0]. A controller-relative number uniquely identifying the controller's logical channel assigned. Channel numbers can be shared by multiple request lines.
   *
     - Byte 4
     - DMA Channel bits[15:8] \_TYP[15:8]
   *
     - Byte 5
     - DMA Transfer Width. \_SIZ. Bus width that the device connected to this request line supports.  0x00 8-bit  0x01 16-bit  0x02 32-bit  0x03 64-bit  0x04 128-bit  0x05 256-bit  0x06-0xFF Reserved



.. _vendor-defined-descriptor-type0:

Vendor-Defined Descriptor, Type 0
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

**Type 0, Small Item Name 0xE, Length = 1 to 7**

The vendor defined resource data type is for vendor use.

.. list-table:: Vendor-Defined Resource Descriptor Definition
   :name: vendor-defined-resource-descriptor-definition
   :widths: 15 85

   *
     - Offset
     - Field Name
   *
     - Byte 0
     - Value = 0x71 - 0x77 (01110nnnB) - Type = 0, small item name = 0xE, Length = 1-7
   *
     - Byte 1 to 7
     - Vendor defined

See :ref:`VendorShort-Short-Vendor-Resource-Descriptor` for
a description of the ASL macro that creates a short vendor-defined
resource descriptor.


.. _end-tag:

End Tag
$$$$$$$$$

**Type 0, Small Item Name 0xF, Length = 1**

The End tag identifies an end of resource data.

.. NOTE:: If the checksum field is zero, the resource data is treated as if
   the checksum operation succeeded. Configuration proceeds normally.

.. list-table:: End Tag Definition
   :name: end-tag-definition
   :widths: 15 85

   *
     - Offset
     - Field Name
   *
     - Byte 0
     - Value = 0x79 (01111001B) - Type = 0, Small item name = 0xF, Length = 1
   *
     - Byte 1
     - Checksum covering all resource data after the serial identifier. This checksum is generated such that adding it to the sum of all the data bytes will produce a zero sum.

The End Tag is automatically generated by the ASL compiler at the end of
the ResourceTemplate statement.


.. _large-resource-data-type:

Large Resource Data Type
###########################

To allow for larger amounts of data to be included in the configuration
data structure the large format is shown below. This includes a 16-bit
length field allowing up to 64 KB of data.

.. list-table:: Large Resource Data Type Tag Bit Definitions
   :name: large-resource-data-type-tag-bit-definitions
   :widths: 20 40

   *
     - Offset
     - Field Name
   *
     - Byte 0
     - | Value = 1xxxxxxxB
       | Type = 1 (Large item)
       | Large item name = xxxxxxxB
   *
     - Byte 1
     - Length of data items bits[7:0]
   *
     - Byte 2
     - Length of data items bits[15:8]
   *
     - Bytes 3 to (Length + 2)
     - Actual data items


The following large information items are currently defined:

.. list-table:: Large Resource Items
   :name: large-resource-items
   :class: longtable
   :widths: 40 20
   
   *
     - Large Item Name
     - Value
   *
     - *Reserved*
     - 0x00
   *
     - 24-Bit Memory Range Descriptor
     - 0x01 
   *
     - Generic Register Descriptor
     - 0x02
   *
     - *Reserved*
     - 0x03
   *
     - Vendor-Defined Descriptor
     - 0x04
   *
     - 32-Bit Memory Range Descriptor
     - 0x05
   *
     - 32-Bit Fixed Memory Range Descriptor
     - 0x06
   *
     - Address Space Resource Descriptors
     - 0x07
   *
     - Word Address Space Descriptor
     - 0x08
   *
     - Extended Interrupt Descriptor
     - 0x09
   *
     - QWord Address Space Descriptor
     - 0x0A
   *
     - Extended Address Space Descriptor
     - 0x0B
   *
     - GPIO Connection Descriptor
     - 0x0C
   *
     - Pin Function Descriptor
     - 0x0D
   *
     - GenericSerialBus Connection Descriptors
     - 0x0E
   *
     - Pin Configuration Descriptor
     - 0x0F
   *
     - Pin Group Descriptor
     - 0x10
   *
     - Pin Group Function Descriptor
     - 0x11
   *
     - Pin Group Configuration Descriptor
     - 0x12
   *
     - *Reserved*
     - 0x13-0x7F


.. _bit-memory-range-descriptor:

24-Bit Memory Range Descriptor
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

**Type 1, Large Item Value 0x1**

The 24-bit memory range descriptor describes a device's memory range
resources within a 24-bit address space

.. list-table:: 24-bit Memory Range Descriptor Definition
   :name: 24-bit-memory-range-descriptor-definition
   :class: longtable
   :widths: 10 35 55

   *
     - **Offset**
     - **Field Name, ASL Field Name**
     - **Definition**
   *
     - Byte 0
     - 24-bit Memory Range Descriptor
     - Value = 0x81 (10000001B) - Type = 1, Large item name = 0x01
   *
     - Byte 1
     - Length, bits[7:0]
     - Value = 0x09 (9)
   *
     - Byte 2
     - Length, bits[15:8]
     - Value = 0x00
   *
     - Byte 3
     - Information
     - | This field provides extra information about this memory:
       | Bit [7:1] *Ignored*  
       | Bit [0] Write status, \_RW: 
       |   1 writeable (read/write) 
       |   0 non-writeable (read-only)
   *
     - Byte 4
     - Range minimum base address, \_MIN, bits[7:0]
     - Address bits [15:8] of the minimum base memory address for which the card may be configured.
   *
     - Byte 5
     - Range minimum base address, \_MIN, bits[15:8]
     - Address bits [23:16] of the minimum base memory address for which the card may be configured
   *
     - Byte 6
     - Range maximum base address, \_MAX, bits[7:0]
     - Address bits [15:8] of the maximum base memory address for which the card may be configured.
   *
     - Byte 7
     - Range maximum base address, \_MAX, bits[15:8]
     - Address bits [23:16] of the maximum base memory address for which the card may be configured
   *
     - Byte 8
     - Base alignment, \_ALN, bits[7:0]
     - This field contains the lower eight bits of the base alignment. The base alignment provides the increment for the minimum base address. (0x0000 = 64 KB)
   *
     - Byte 9
     - Base alignment, \_ALN, bits[15:8]
     - This field contains the upper eight bits of the base alignment. The base alignment provides the increment for the minimum base address. (0x0000 = 64 KB)
   *
     - Byte 10
     - Range length, \_LEN, bits[7:0]
     - This field contains the lower eight bits of the memory range length. The range length provides the length of the memory range in 256 byte blocks.
   *
     - Byte 11
     - Range length, \_LEN, bits[15:8]
     - This field contains the upper eight bits of the memory range length. The range length field provides the length of the memory range in 256 byte blocks.

.. NOTE:: Address bits [7:0] of memory base addresses are assumed to be 0.

.. NOTE:: A Memory range descriptor can be used to describe a fixed memory
   address by setting the range minimum base address and the range
   maximum base address to the same value.

.. NOTE:: 24-bit Memory Range descriptors are used for legacy devices.

.. NOTE:: Mixing of 24-bit and 32-bit memory descriptors on the same device is
   not allowed.

See :ref:`memory24-memory-resource-descriptor-macro` for a description of the ASL macro
that creates a 24-bit Memory descriptor.


.. _vendor-defined-descriptor-type1:

Vendor-Defined Descriptor, Type 1
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

**Type 1, Large Item Value 0x4**

The vendor defined resource data type is for vendor use.

.. list-table:: Large Vendor-Defined Resource Descriptor Definition
   :name: large-vendor-defined-resource-descriptor-definition
   :widths: 15 30 55

   *
     - Offset
     - Field Name
     - Definition
   *
     - Byte 0
     - Vendor Defined Descriptor
     - Value = 0x84 (10000100B) - Type = 1, Large item name = 0x04
   *
     - Byte 1
     - Length, bits [7:0]
     - Lower eight bits of data length (UUID and vendor data)
   *
     - Byte 2
     - Length, bits [15:8]
     - Upper eight bits of data length (UUID and vendor data)
   *
     - Byte 3
     - UUID specific descriptor sub type
     - UUID specific descriptor sub type value
   *
     - Byte 4-19
     - UUID
     - UUID Value
   *
     - Byte 20-(Length+20)
     - Vendor Defined Data
     - Vendor defined data bytes

This specification (ACPI) defines the UUID specific descriptor subtype
field and the UUID field to address potential collision of the use of
this descriptor. It is strongly recommended that all newly defined
vendor descriptors use these fields prior to Vendor Defined Data.

See VendorLong for a description of the ASL macro that creates a long vendor-defined resource descriptor.


.. _32-bit-memory-range-descriptor:

32-Bit Memory Range Descriptor
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

**Type 1, Large Item Value 0x5**

This memory range descriptor describes a device's memory resources within a 32-bit address space.

.. list-table:: 32-Bit Memory Range Descriptor Definition
   :name: 32-bit-memory-range-descriptor-definition
   :widths: 15 30 55

   *
     - **Offset**
     - **Field Name**
     - **Definition**
   *
     - Byte 0
     - 32-bit Memory Range Descriptor
     - Value = 0x85 (10000101B) - Type = 1, Large item name = 0x05
   *
     - Byte 1
     - Length, bits [7:0]
     - Value = 0x11 (17)
   *
     - Byte 2
     - Length, bits [15:8]
     - Value = 0x00
   *
     - Byte 3
     - Information
     - | This field provides extra information about this memory:
       | Bit [7:1] *Ignored*  
       | Bit [0] Write status, \_RW:
       |   1 writeable (read/write) 
       |   0 non-writeable (read-only)
   *
     - Byte 4
     - Range minimum base address, \_MIN, bits [7:0]
     - Address bits [7:0] of the minimum base memory address for which the card may be configured.
   *
     - Byte 5
     - Range minimum base address, \_MIN, bits [15:8]
     - Address bits [15:8] of the minimum base memory address for which the card may be configured.
   *
     - Byte 6
     - Range minimum base address, \_MIN, bits [23:16]
     - Address bits [23:16] of the minimum base memory address for which the card may be configured.
   *
     - Byte 7
     - Range minimum base address, \_MIN, bits [31:24]
     - Address bits [31:24] of the minimum base memory address for which the card may be configured.
   *
     - Byte 8
     - Range maximum base address, \_MAX, bits [7:0]
     - Address bits [7:0] of the maximum base memory address for which the card may be configured.
   *
     - Byte 9
     - Range maximum base address, \_MAX, bits [15:8]
     - Address bits [15:8] of the maximum base memory address for which the card may be configured.
   *
     - Byte 10
     - Range maximum base address, \_MAX, bits [23:16]
     - Address bits [23:16] of the maximum base memory address for which the card may be configured.
   *
     - Byte 11
     - Range maximum base address, \_MAX, bits [31:24]
     - Address bits [31:24] of the maximum base memory address for which the card may be configured.
   *
     - Byte 12
     - Base alignment, \_ALN bits [7:0]
     - This field contains bits [7:0] of the base alignment. The base alignment provides the increment for the minimum base address.
   *
     - Byte 13
     - Base alignment, \_ALN bits [15:8]
     - This field contains bits [15:8] of the base alignment. The base alignment provides the increment for the minimum base address.
   *
     - Byte 14
     - Base alignment, \_ALN bits [23:16]
     - This field contains bits [23:16] of the base alignment. The base alignment provides the increment for the minimum base address.
   *
     - Byte 15
     - Base alignment, \_ALN bits [31:24]
     - This field contains bits [31:24] of the base alignment. The base alignment provides the increment for the minimum base address.
   *
     - Byte 16
     - Range length, \_LEN bits [7:0]
     - This field contains bits [7:0] of the memory range length. The range length provides the length of the memory range in 1-byte blocks.
   *
     - Byte 17
     - Range length, \_LEN bits [15:8]
     - This field contains bits [15:8] of the memory range length. The range length provides the length of the memory range in 1-byte blocks.
   *
     - Byte 18
     - Range length, \_LEN bits [23:16]
     - This field contains Bits [23:16] of the memory range length. The range length provides the length of the memory range in 1-byte blocks.
   *
     - Byte 19
     - Range length, \_LEN bits [31:24]
     - This field contains Bits [31:24] of the memory range length. The range length provides the length of the memory range in 1-byte blocks.

.. NOTE:: Mixing of 24-bit and 32-bit memory descriptors on the same device is not allowed.

See :ref:`memory32-memory-resource-descriptor-macro` for a description of the ASL macro that creates a 32-bit Memory descriptor.


.. _32-bit-fixed-memory-range-descriptor:

32-Bit Fixed Memory Range Descriptor
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

**Type 1, Large Item Value 0x6**

This memory range descriptor describes a device's memory resources within a 32-bit address space.

.. list-table:: 32-bit Fixed-Location Memory Range Descriptor Definition
   :name: 32-bit-Fixed-Location-Memory-Range-Descriptor-Definition
   :widths: auto

   *
     - **Offset**
     - **Field Name**
     - **Definition**
   *
     - Byte 0
     - 32-bit Fixed Memory Range Descriptor
     - Value = 0x86 (10000110B) - Type = 1, Large item name = 0x06
   *
     - Byte 1
     - Length, bits [7:0]
     - Value = 0x09 (9)
   *
     - Byte 2
     - Length, bits [15:8]
     - Value = 0x00
   *
     - Byte 3
     - Information
     - This field provides extra information about this memory.  Bit [7:1] *Ignored*  Bit [0] Write status, \_RW 1 writeable (read/write) 0 non-writeable (read-only))
   *
     - Byte 4
     - Range base address, \_BAS bits [7:0]
     - Address bits [7:0] of the base memory address for which the card may be configured.
   *
     - Byte 5
     - Range base address, \_BAS bits [15:8]
     - Address bits [15:8] of the base memory address for which the card may be configured.
   *
     - Byte 6
     - Range base address, \_BAS bits [23:16]
     - Address bits [23:16] of the base memory address for which the card may be configured.
   *
     - Byte 7
     - Range base address, \_BAS bits [31:24]
     - Address bits [31:24] of the base memory address for which the card may be configured.
   *
     - Byte 8
     - Range length, \_LEN bits [7:0]
     - This field contains bits [7:0] of the memory range length. The range length provides the length of the memory range in 1-byte blocks.
   *
     - Byte 9
     - Range length, \_LEN bits[15:8]
     - This field contains bits [15:8] of the memory range length. The range length provides the length of the memory range in 1-byte blocks.
   *
     - Byte 10
     - Range length, \_LEN bits [23:16]
     - This field contains bits [23:16] of the memory range length. The range length provides the length of the memory range in 1-byte blocks.
   *
     - Byte 11
     - Range length, \_LEN bits [31:24]
     - This field contains bits [31:24] of the memory range length. The range length provides the length of the memory range in 1-byte blocks.

.. NOTE:: Mixing of 24-bit and 32-bit memory descriptors on the same device is
   not allowed.

See :ref:`memory32fixed-memory-resource-descriptor-macro` for a description of the ASL macro that creates a 32-bit Fixed Memory descriptor.


.. _address-space-resource-descriptors:

Address Space Resource Descriptors
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

The QWORD, DWORD, WORD, and Extended Address Space Descriptors are
general-purpose structures for describing a variety of types of
resources. These resources also include support for advanced server
architectures (such as multiple root buses), and resource types found on
some RISC processors. These descriptors can describe various kinds of
resources. The following table defines the valid combination of each
field and how they should be interpreted.

.. table:: Valid Combination of Address Space Descriptor Fields
   :name: Valid-Combination-of-Address-Space-Descriptor-Fields
   :class: longtable
   :widths: 10 10 10 70

   +-------+-------+-------+-------------------------------------------+
   | \_LEN | \_MIF | \_MAF | Definition                                |
   +-------+-------+-------+-------------------------------------------+
   | 0     | 0     | 0     | Variable size, variable location resource |
   |       |       |       | descriptor for \_PRS.                     |
   |       |       |       |                                           |
   |       |       |       | If \_MIF is set, \_MIN must be a multiple |
   |       |       |       | of (_GRA+1). If \_MAF is set, \_MAX must  |
   |       |       |       | be (a multiple of (_GRA+1))-1.            |
   |       |       |       |                                           |
   |       |       |       | OS can pick the resource range that       |
   |       |       |       | satisfies following conditions:           |
   |       |       |       |                                           |
   |       |       |       | If \_MIF is not set, start address is a   |
   |       |       |       | multiple of (_GRA+1) and greater or equal |
   |       |       |       | to \_MIN. Otherwise, start address is     |
   |       |       |       | \_MIN.                                    |
   |       |       |       |                                           |
   |       |       |       | If \_MAF is not set, end address is (a    |
   |       |       |       | multiple of (_GRA+1))-1 and less or equal |
   |       |       |       | to \_MAX. Otherwise, end address is       |
   |       |       |       | \_MAX.                                    |
   +-------+-------+-------+-------------------------------------------+
   | 0     | 0     | 1     | Variable size, variable location resource |
   |       |       |       | descriptor for \_PRS.                     |
   |       |       |       |                                           |
   |       |       |       | If \_MIF is set, \_MIN must be a multiple |
   |       |       |       | of (_GRA+1). If \_MAF is set, \_MAX must  |
   |       |       |       | be (a multiple of (_GRA+1))-1.            |
   |       |       |       |                                           |
   |       |       |       | OS can pick the resource range that       |
   |       |       |       | satisfies following conditions:           |
   |       |       |       |                                           |
   |       |       |       | If \_MIF is not set, start address is a   |
   |       |       |       | multiple of (_GRA+1) and greater or equal |
   |       |       |       | to \_MIN. Otherwise, start address is     |
   |       |       |       | \_MIN.                                    |
   |       |       |       |                                           |
   |       |       |       | If \_MAF is not set, end address is (a    |
   |       |       |       | multiple of (_GRA+1))-1 and less or equal |
   |       |       |       | to \_MAX. Otherwise, end address is       |
   |       |       |       | \_MAX.                                    |
   +-------+-------+-------+-------------------------------------------+
   | 0     | 1     | 0     | Variable size, variable location resource |
   |       |       |       | descriptor for \_PRS.                     |
   |       |       |       |                                           |
   |       |       |       | If \_MIF is set, \_MIN must be a multiple |
   |       |       |       | of (_GRA+1). If \_MAF is set, \_MAX must  |
   |       |       |       | be (a multiple of (_GRA+1))-1.            |
   |       |       |       |                                           |
   |       |       |       | OS can pick the resource range that       |
   |       |       |       | satisfies following conditions:           |
   |       |       |       |                                           |
   |       |       |       | If \_MIF is not set, start address is a   |
   |       |       |       | multiple of (_GRA+1) and greater or equal |
   |       |       |       | to \_MIN. Otherwise, start address is     |
   |       |       |       | \_MIN.                                    |
   |       |       |       |                                           |
   |       |       |       | If \_MAF is not set, end address is (a    |
   |       |       |       | multiple of (_GRA+1))-1 and less or equal |
   |       |       |       | to \_MAX. Otherwise, end address is       |
   |       |       |       | \_MAX.                                    |
   +-------+-------+-------+-------------------------------------------+
   | 0     | 1     | 1     | (Invalid combination)                     |
   +-------+-------+-------+-------------------------------------------+
   | > 0   | 0     | 0     | Fixed size, variable location resource    |
   |       |       |       | descriptor for \_PRS.                     |
   |       |       |       |                                           |
   |       |       |       | \_LEN must be a multiple of (_GRA+1).     |
   |       |       |       |                                           |
   |       |       |       | OS can pick the resource range that       |
   |       |       |       | satisfies following conditions:           |
   |       |       |       |                                           |
   |       |       |       | Start address is a multiple of (_GRA+1)   |
   |       |       |       | and greater or equal to \_MIN.            |
   |       |       |       |                                           |
   |       |       |       | End address is (start address+_LEN-1) and |
   |       |       |       | less or equal to \_MAX.                   |
   +-------+-------+-------+-------------------------------------------+
   | > 0   | 0     | 1     | (Invalid combination)                     |
   +-------+-------+-------+-------------------------------------------+
   | > 0   | 1     | 0     | (Invalid combination)                     |
   +-------+-------+-------+-------------------------------------------+
   | > 0   | 1     | 1     | Fixed size, fixed location resource       |
   |       |       |       | descriptor.                               |
   |       |       |       |                                           |
   |       |       |       | \_GRA must be 0 and \_LEN must be (_MAX - |
   |       |       |       | \_MIN +1).                                |
   +-------+-------+-------+-------------------------------------------+


.. _qword-address-space-descriptor:

QWord Address Space Descriptor
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%

**Type 1, Large Item Value 0xA**

The QWORD address space descriptor is used to report resource usage in a
64-bit address space (like memory and I/O).

.. list-table:: QWORD Address Space Descriptor Definition
   :name: QWORD-Address-Space-Descriptor-Definition
   :class: longtable
   :widths: 10 25 65

   *
     - Offset
     - Field Name
     - Definition
   *
     - Byte 0
     - QWORD Address Space Descriptor
     - Value = 0x8A (10001010B) - Type = 1, Large item name = 0x0A
   *
     - Byte 1
     - Length, bits[7:0]
     - Variable length, minimum value = 0x2B (43)
   *
     - Byte 2
     - Length, bits[15:8]
     - Variable length, minimum value = 0x00
   *
     - Byte 3
     - Resource Type
     - Indicates which type of resource this descriptor describes. Defined values are:  0 Memory range 1 I/O range 2 Bus number range 3-191 Reserved  192-255 Hardware Vendor Defined
   *
     - Byte 4
     - General Flags
     - | Flags that are common to all resource types:  
       | Bits [7:4] Reserved (must be 0)
       | Bit [3] Max Address Fixed, \_MAF:
       |   1 The specified maximum address is fixed
       |   0 The specified maximum address is not fixed  and can be changed
       | Bit [2] Min Address Fixed,_MIF:
       |   1 The specified minimum address is fixed
       |   0 The specified minimum address is not fixed  and can be changed
       | Bit [1] Decode Type, \_DEC:
       |   1 This bridge subtractively decodes this address (top level bridges only)
       |   0 This bridge positively decodes this address  Bit [0] Ignored
   *
     - Byte 5
     - Type Specific Flags
     - Flags that are specific to each resource type. The meaning of the flags in this field depends on the value of the Resource Type field (see above).
   *
     - Byte 6
     - Address space granularity, \_GRA bits[7:0]
     - A set bit in this mask means that this bit is decoded. All bits less significant than the most significant set bit must be set. That is, the value of the full Address Space Granularity field (all 64 bits) must be a number (2n-1).
   *
     - Byte 7
     - Address space granularity, \_GRA bits[15:8]
     - 
   *
     - Byte 8
     - Address space granularity, \_GRA bits[23:16]
     - 
   *
     - Byte 9
     - Address space granularity, \_GRA bits[31:24]
     - 
   *
     - Byte 10
     - Address space granularity, \_GRA bits[39:32]
     - 
   *
     - Byte 11
     - Address space granularity, \_GRA bits[47:40]
     - 
   *
     - Byte 12
     - Address space granularity, \_GRA bits[55:48]
     - 
   *
     - Byte 13
     - Address space granularity, \_GRA bits[63:56]
     - 
   *
     - Byte 14
     - Address range minimum, \_MIN bits[7:0]
     - For bridges that translate addresses, this is the address space on the secondary side of the bridge.
   *
     - Byte 15
     - Address range minimum, \_MIN bits[15:8]
     - 
   *
     - Byte 16
     - Address range minimum, \_MIN bits[23:16]
     - 
   *
     - Byte 17
     - Address range minimum, \_MIN bits[31:24]
     - 
   *
     - Byte 18
     - Address range minimum, \_MIN bits[39:32]
     - 
   *
     - Byte 19
     - Address range minimum, \_MIN bits[47:40]
     - 
   *
     - Byte 20
     - Address range minimum, \_MIN bits[55:48]
     - 
   *
     - Byte 21
     - Address range minimum, \_MIN bits[63:56]
     - 
   *
     - Byte 22
     - Address range maximum, \_MAX bits[7:0]
     - For bridges that translate addresses, this is the address space on the secondary side of the bridge.
   *
     - Byte 23
     - Address range maximum, \_MAX bits[15:8]
     - 
   *
     - Byte 24
     - Address range maximum, \_MAX bits[23:16]
     - 
   *
     - Byte 25
     - Address range maximum, \_MAX bits[31:24]
     - 
   *
     - Byte 26
     - Address range maximum, \_MAX bits[39:32]
     - For bridges that translate addresses, this is the address space on the secondary side of the bridge.
   *
     - Byte 27
     - Address range maximum, \_MAX bits[47:40]
     - 
   *
     - Byte 28
     - Address range maximum, \_MAX bits[55:48]
     - 
   *
     - Byte 29
     - Address range maximum, \_MAX bits[63:56]
     - 
   *
     - Byte 30
     - Address Translation offset, \_TRA bits[7:0]
     - For bridges that translate addresses across the bridge, this is the offset that must be added to the address on the secondary side to obtain the address on the primary side. Non-bridge devices must list 0 for all Address Translation offset bits.
   *
     - Byte 31
     - Address Translation offset, \_TRA bits[15:8]
     - 
   *
     - Byte 32
     - Address Translation offset, \_TRA bits[23:16]
     - 
   *
     - Byte 33
     - Address Translation offset, \_TRA bits[31:24]
     - 
   *
     - Byte 34
     - Address Translation offset, \_TRA bits[39:32]
     - 
   *
     - Byte 35
     - Address Translation offset, \_TRA bits[47:40]
     - 
   *
     - Byte 36
     - Address Translation offset, \_TRA bits[55:48]
     - 
   *
     - Byte 37
     - Address Translation offset, \_TRA bits[63:56]
     - 
   *
     - Byte 38
     - Address length, \_LEN bits[7:0]
     - 
   *
     - Byte 39
     - Address length, \_LEN, bits[15:8]
     - 
   *
     - Byte 40
     - Address length, \_LEN bits[23:16]
     - 
   *
     - Byte 41
     - Address length, \_LEN bits[31:24]
     - 
   *
     - Byte 42
     - Address length, \_LEN bits[39:32]
     - 
   *
     - Byte 43
     - Address length, \_LEN bits[47:40]
     - 
   *
     - Byte 44
     - Address length, \_LEN bits[55:48]
     - 
   *
     - Byte 45
     - Address length, \_LEN bits[63:56]
     - 
   *
     - Byte 46
     - Resource Source Index
     - Reserved. If the platform specifies "Interrupt ResourceSource support" in bit 13 of :ref:`platform-wide-osc-capabilities-dword-2`, then this field must be zero.
   *
     - String
     - Resource Source
     - (Optional) If present, the device that uses this descriptor consumes its resources from the resources produced by the named device object. If not present, the device consumes its resources out of a global pool.


See QWordIO, QWordMemory, and ASL_QWordAddressSpace for a description of the ASL macros that creates a QWORD Address Space descriptor.


.. _dword-address-space-descriptor:

DWord Address Space Descriptor
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%

**Type 1, Large Item Value 0x7**

The DWORD address space descriptor is used to report resource usage in a 32-bit address space (like memory and I/O).

.. list-table:: **DWORD Address Space Descriptor Definition**
   :name: dword-address-space-descriptor-definition
   :class: longtable
   :widths: 10 25 65

   *
     - **Offset**
     - **Field Name**
     - **Definition**
   *
     - Byte 0
     - DWORD Address Space Descriptor
     - Value = 0x87 (10000111B) - Type = 1, Large item name = 0x07
   *
     - Byte 1
     - Length, bits [7:0]
     - Variable: Value = 23 (minimum)
   *
     - Byte 2
     - Length, bits [15:8]
     - Variable: Value = 0 (minimum)
   *
     - Byte 3
     - Resource Type
     - | Indicates which type of resource this descriptor describes. Defined values are:
       |   0 Memory range 
       |   1 I/O range 
       |   2 Bus number range 
       |   3-191 Reserved  
       |   192-255 Hardware Vendor Defined
   *
     - Byte 4
     - General Flags
     - | Flags that are common to all resource types:  
       | Bits [7:4] Reserved (must be 0)
       | Bit [3] Max Address Fixed, \_MAF:  
       |   1 The specified maximum address is fixed  
       |   0 The specified maximum address is not fixed  and can be changed  
       | Bit [2] Min Address Fixed,_MIF:  
       |   1 The specified minimum address is fixed  
       |   0 The specified minimum address is not fixed  and can be changed  
       | Bit [1] Decode Type, \_DEC:  
       |   1 This bridge subtractively decodes this address (top level bridges only)  
       |   0 This bridge positively decodes this address  
       | Bit [0] Ignored
   *
     - Byte 5
     - Type Specific Flags
     - Flags that are specific to each resource type. The meaning of the flags in this field depends on the value of the Resource Type field (see above).
   *
     - Byte 6
     - Address space granularity, \_GRA bits[7:0]
     - A set bit in this mask means that this bit is decoded. All bits less significant than the most significant set bit must be set. (in other words, the value of the full Address Space Granularity field (all 32 bits) must be a number (2n-1).
   *
     - Byte 7
     - Address space granularity, \_GRA bits[15:8]
     - 
   *
     - Byte 8
     - Address space granularity, \_GRA bits [23:16]
     - 
   *
     - Byte 9
     - Address space granularity, \_GRA bits [31:24]
     - 
   *
     - Byte 10
     - Address range minimum, \_MIN bits [7:0]
     - For bridges that translate addresses, this is the address space on the secondary side of the bridge.
   *
     - Byte 11
     - Address range minimum, \_MIN bits [15:8]
     - 
   *
     - Byte 12
     - Address range minimum, \_MIN bits [23:16]
     - 
   *
     - Byte 13
     - Address range minimum, \_MIN bits [31:24]
     - 
   *
     - Byte 14
     - Address range maximum, \_MAX bits [7:0]
     - For bridges that translate addresses, this is the address space on the secondary side of the bridge.
   *
     - Byte 15
     - Address range maximum, \_MAX bits [15:8]
     - 
   *
     - Byte 16
     - Address range maximum, \_MAX bits [23:16]
     - 
   *
     - Byte 17
     - Address range maximum, \_MAX bits [31:24]
     - 
   *
     - Byte 18
     - Address Translation offset, \_TRA bits [7:0]
     - For bridges that translate addresses across the bridge, this is the offset that must be added to the address on the secondary side to obtain the address on the primary side. Non-bridge devices must list 0 for all Address Translation offset bits.
   *
     - Byte 19
     - Address Translation offset, \_TRA bits [15:8]
     - 
   *
     - Byte 20
     - Address Translation offset, \_TRA bits [23:16]
     - 
   *
     - Byte 21
     - Address Translation offset, \_TRA bits [31:24]
     - 
   *
     - Byte 22
     - Address Length, \_LEN, bits [7:0]
     - 
   *
     - Byte 23
     - Address Length, \_LEN, bits [15:8]
     - 
   *
     - Byte 24
     - Address Length, \_LEN, bits [23:16]
     - 
   *
     - Byte 25
     - Address Length, \_LEN, bits [31:24]
     - 
   *
     - Byte 26
     - Resource Source Index
     - (Optional) Only present if Resource Source (below) is present. This field gives an index to the specific resource descriptor that this device consumes from in the current resource template for the device object pointed to in Resource Source.
   *
     - String
     - Resource Source
     - (Optional) If present, the device that uses this descriptor consumes its resources from the resources produced by the named device object. If not present, the device consumes its resources out of a global pool.  If not present, the device consumes this resource from its hierarchical parent.

See DWordIO, DWordMemory and ASL_DWordAddressSpace for a description of the ASL macro that creates a DWORD Address Space descriptor


.. _word-address-space-descriptor:

Word Address Space Descriptor
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%

**Type 1, Large Item Value 0x8**

The WORD address space descriptor is used to report resource usage in a 16-bit address space (like memory and I/O).

.. NOTE::  This descriptor is exactly the same as the DWORD descriptor specified in :ref:`end-dependent-functions-descriptor`; the only difference is that the address fields are 16 bits wide rather than 32 bits wide.

.. list-table:: WORD Address Space Descriptor Definition
   :name: word-address-space-descriptor-definition
   :class: longtable
   :widths: 10 25 65

   *
     - Offset
     - Field Name
     - Definition
   *
     - Byte 0
     - WORD Address Space Descriptor
     - Value = 0x88 (10001000B) - Type = 1, Large item name = 0x08
   *
     - Byte 1
     - Length, bits [7:0]
     - Variable length, minimum value = 0x0D (13)
   *
     - Byte 2
     - Length, bits [15:8]
     - Variable length, minimum value = 0x00
   *
     - Byte 3
     - Resource Type
     - | Indicates which type of resource this descriptor describes. Defined values are:
       |   0 Memory range 
       |   1 I/O range 
       |   2 Bus number range 
       |   3-191 Reserved  
       |   192-255 Hardware Vendor Defined
   *
     - Byte 4
     - General Flags
     - | Flags that are common to all resource types:  
       | Bit [3] Max Address Fixed, \_MAF:
       |   1 The specified maximum address is fixed
       |   0 The specified maximum address is not fixed  and can be changed
       | Bit [2] Min Address Fixed,_MIF:
       |   1 The specified minimum address is fixed
       |   0 The specified minimum address is not fixed  and can be changed
       | Bit [1] Decode Type, \_DEC:
       |   1 This bridge subtractively decodes this address (top level bridges only)
       |   0 This bridge positively decodes this address
       | Bit [0] *Ignored*
   *
     - Byte 5
     - Type Specific Flags
     - Flags that are specific to each resource type. The meaning of the flags in this field depends on the value of the Resource Type field (see above).
   *
     - Byte 6
     - Address space granularity, \_GRA bits[7:0]
     - A set bit in this mask means that this bit is decoded. All bits less significant than the most significant set bit must be set. (In other words, the value of the full Address Space Granularity field (all 16 bits) must be a number (2n-1).
   *
     - Byte 7
     - Address space granularity, \_GRA bits[15:8]
     - 
   *
     - Byte 8
     - Address range minimum, \_MIN, bits [7:0]
     - For bridges that translate addresses, this is the address space on the secondary side of the bridge.
   *
     - Byte 9
     - Address range minimum, \_MIN, bits [15:8]
     - 
   *
     - Byte 10
     - Address range maximum, \_MAX, bits [7:0]
     - For bridges that translate addresses, this is the address space on the secondary side of the bridge.
   *
     - Byte 11
     - Address range maximum, \_MAX, bits [15:8]
     - 
   *
     - Byte 12
     - Address Translation offset, \_TRA, bits [7:0]
     - For bridges that translate addresses across the bridge, this is the offset that must be added to the address on the secondary side to obtain the address on the primary side. Non-bridge devices must list 0 for all Address Translation offset bits.
   *
     - Byte 13
     - Address Translation offset, \_TRA, bits [15:8]
     - 
   *
     - Byte 14
     - Address Length, \_LEN, bits [7:0]
     - 
   *
     - Byte 15
     - Address Length, \_LEN, bits [15:8]
     - 
   *
     - Byte 16
     - Resource Source Index
     - (Optional) Only present if Resource Source (below) is present. This field gives an index to the specific resource descriptor that this device consumes from in the current resource template for the device object pointed to in Resource Source.
   *
     - String
     - Resource Source
     - (Optional) If present, the device that uses this descriptor consumes its resources from the resources produced by the named device object. If not present, the device consumes its resources out of a global pool. If not present, the device consumes this resource from its hierarchical parent.

See WordIO, WordBusNumber, and ASL_WordAddressSpace for a description of the ASL macros that create a Word address descriptor.


.. _extended-address-space-descriptor:

Extended Address Space Descriptor
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%

**Type 1, Large Item Value 0xB**

The Extended Address Space descriptor is used to report resource usage in the address space (like memory and I/O).

.. list-table:: Extended Address Space Descriptor Definition
   :name: Extended-Address-Space-Descriptor-Definition
   :class: longtable
   :widths: 10 25 65

   *
     - **Offset**
     - **Field Name**
     - **Definition**
   *
     - Byte 0
     - Extended Address Space Descriptor
     - Value = 0x8B (10001011B) - Type = 1, Large item name = 0x0B
   *
     - Byte 1
     - Length, bits[7:0]
     - Value = 0x35 (53)
   *
     - Byte 2
     - Length, bits[15:8]
     - Value = 0x00
   *
     - Byte 3
     - Resource Type
     - | Indicates which type of resource this descriptor describes. Defined values are:
       |   0 Memory range 
       |   1 I/O range 
       |   2 Bus number range 
       |   3-191 Reserved  
       |   192-255 Hardware Vendor Defined
   *
     - Byte 4
     - General Flags
     - | Flags that are common to all resource types:
       | Bits [7:4] Reserved (must be 0)
       | Bit [3] Max Address Fixed, \_MAF:
       |   1 The specified maximum address is fixed
       |   0 The specified maximum address is not fixed  and can be changed
       | Bit [2] Min Address Fixed,_MIF:
       |   1 The specified minimum address is fixed
       |   0 The specified minimum address is not fixed and can be changed
       | Bit [1] Decode Type, \_DEC:
       |   1 This bridge subtractively decodes this address (top level bridges only)
       |   0 This bridge positively decodes this address
       | Bit [0] Consumer/Producer:
       |   1-This device consumes this resource
       |   0-This device produces and consumes this resource
   *
     - Byte 5
     - Type Specific Flags
     - Flags that are specific to each resource type. The meaning of the flags in this field depends on the value of the Resource Type field (see above). For the Memory Resource Type, the definition is defined in :ref:`Resource-Type-Specific-Flags`. For other Resource Types, refer to the existing definitions for the Address Space Descriptors.
   *
     - Byte 6
     - Revision ID
     - Indicates the revision of the Extended Address Space descriptor. For ACPI 3.0, this value is 1.
   *
     - Byte 7
     - *Reserved*
     - 0
   *
     - Byte 8
     - Address space granularity, \_GRA bits[7:0]
     - A set bit in this mask means that this bit is decoded. All bits less significant than the most significant set bit must be set. That is, the value of the full Address Space Granularity field (all 64 bits) must be a number (2n-1).
   *
     - Byte 9
     - Address space granularity, \_GRA bits[15:8]
     - 
   *
     - Byte 10
     - Address space granularity, \_GRA bits[23:16]
     - 
   *
     - Byte 11
     - Address space granularity, \_GRA bits[31:24]
     - 
   *
     - Byte 12
     - Address space granularity, \_GRA bits[39:32]
     - 
   *
     - Byte 13
     - Address space granularity, \_GRA bits[47:40]
     - 
   *
     - Byte 14
     - Address space granularity, \_GRA bits[55:48]
     - 
   *
     - Byte 15
     - Address space granularity, \_GRA bits[63:56]
     - 
   *
     - Byte 16
     - Address range minimum, \_MIN bits[7:0]
     - For bridges that translate addresses, this is the address space on the secondary side of the bridge.
   *
     - Byte 17
     - Address range minimum, \_MIN bits[15:8]
     - 
   *
     - Byte 18
     - Address range minimum, \_MIN bits[23:16]
     - 
   *
     - Byte 19
     - Address range minimum, \_MIN bits[31:24]
     - 
   *
     - Byte 20
     - Address range minimum, \_MIN bits[39:32]
     - 
   *
     - Byte 21
     - Address range minimum, \_MIN bits[47:40]
     - 
   *
     - Byte 22
     - Address range minimum, \_MIN bits[55:48]
     - 
   *
     - Byte 23
     - Address range minimum, \_MIN bits[63:56]
     - 
   *
     - Byte 24
     - Address range maximum, \_MAX bits[7:0]
     - For bridges that translate addresses, this is the address space on the secondary side of the bridge.
   *
     - Byte 25
     - Address range maximum, \_MAX bits[15:8]
     - 
   *
     - Byte 26
     - Address range maximum, \_MAX bits[23:16]
     - 
   *
     - Byte 27
     - Address range maximum, \_MAX bits[31:24]
     - 
   *
     - Byte 28
     - Address range maximum, \_MAX bits[39:32]
     - For bridges that translate addresses, this is the address space on the secondary side of the bridge.
   *
     - Byte 29
     - Address range maximum, \_MAX bits[47:40]
     - 
   *
     - Byte 30
     - Address range maximum, \_MAX bits[55:48]
     - 
   *
     - Byte 31
     - Address range maximum, \_MAX bits[63:56]
     - 
   *
     - Byte 32
     - Address Translation offset, \_TRA bits[7:0]
     - For bridges that translate addresses across the bridge, this is the offset that must be added to the address on the secondary side to obtain the address on the primary side. Non-bridge devices must list 0 for all Address Translation offset bits.
   *
     - Byte 33
     - Address Translation offset, \_TRA bits[15:8]
     - 
   *
     - Byte 34
     - Address Translation offset, \_TRA bits[23:16]
     - 
   *
     - Byte 35
     - Address Translation offset, \_TRA bits[31:24]
     - 
   *
     - Byte 36
     - Address Translation offset, \_TRA bits[39:32]
     - 
   *
     - Byte 37
     - Address Translation offset, \_TRA bits[47:40]
     - 
   *
     - Byte 38
     - Address Translation offset, \_TRA bits[55:48]
     - 
   *
     - Byte 39
     - Address Translation offset, \_TRA bits[63:56]
     - 
   *
     - Byte 40
     - Address length, \_LEN bits[7:0]
     - 
   *
     - Byte 41
     - Address length, \_LEN, bits[15:8]
     - 
   *
     - Byte 42
     - Address length, \_LEN bits[23:16]
     - 
   *
     - Byte 43
     - Address length, \_LEN bits[31:24]
     - 
   *
     - Byte 44
     - Address length, \_LEN bits[39:32]
     - 
   *
     - Byte 45
     - Address length, \_LEN bits[47:40]
     - 
   *
     - Byte 46
     - Address length, \_LEN bits[55:48]
     - 
   *
     - Byte 47
     - Address length, \_LEN bits[63:56]
     - 
   *
     - Byte 48
     - Type Specific Attribute, \_ATT bits[7:0]
     - Attributes that are specific to each resource type. The meaning of the attributes in this field depends on the value of the Resource Type field (see above). For the Memory Resource Type definition, see :ref:`Type Specific Attributes <type-specific-attributes>`. For other Resource Types, this field is reserved to 0. 
   *
     - Byte 49
     - Type Specific Attribute, \_ATT bits[15:8]
     - 
   *
     - Byte 50
     - Type Specific Attribute, \_ATT bits[23:16]
     - 
   *
     - Byte 51
     - Type Specific Attribute, \_ATT bits[31:24]
     - 
   *
     - Byte 52
     - Type Specific Attribute, \_ATT bits[39:32]
     - 
   *
     - Byte 53
     - Type Specific Attribute, \_ATT bits[47:40]
     - 
   *
     - Byte 54
     - Type Specific Attribute, \_ATT bits[55:48]
     - 
   *
     - Byte 55
     - Type Specific Attribute, \_ATT bits[63:56]
     - 

See :ref:`extendedspace-extended-address-space-resource-descriptor-macro` for
a description of the ASL macro that creates an Extended Address Space descriptor.


.. _type-specific-attributes:

Type Specific Attributes
^^^^^^^^^^^^^^^^^^^^^^^^^^

The meaning of the Type Specific Attributes field of the Extended
Address Space Descriptor depends on the value of the Resource Type field
in the descriptor. When Resource Type = 0 (memory resource), the Type
Specific Attributes field values are defined per Memory Attribute
Definitions in the *UEFI Specification* under section titled
*GetMemoryMap()* .


.. _resource-type-specific-flags:

Resource Type Specific Flags
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%

The meaning of the flags in the Type Specific Flags field of the Address
Space Descriptors depends on the value of the Resource Type field in the
descriptor. The flags for each resource type are defined in the
following tables:

.. list-table:: **Memory Resource Flag (Resource Type = 0) Definitions**
   :name: memory-resource-flag-resource-type-0-definitions
   :class: longtable
   :widths: 20 80

   *
     - Bits
     - Meaning
   *
     - Bits [7:6]
     - Reserved (must be 0)
   *
     - Bit [5]
     - | Memory to I/O Translation, \_TTP:
       |   1 TypeTranslation: This resource, which is memory on the secondary side of the bridge, is I/O on the primary side of the bridge. 
       |   0 TypeStatic: This resource, which is memory on the secondary side of the bridge, is also  memory on the primary side of the bridge.
   *
     - Bits [4:3]
     - | Memory attributes, \_MTP. These bits are only defined if this memory resource describes system RAM (see *System Address Map Interfaces*):
       |   0 - AddressRangeMemory
       |   1 - AddressRangeReserved
       |   2 - AddressRangeACPI
       |   3 - AddressRangeNVS
   *
     - Bits [2:1]
     - | Memory attributes, \_MEM:
       |   0 - The memory is non-cacheable
       |   1 - The memory is cacheable
       |   2 - The memory is cacheable and supports write combining
       |   3 - The memory is cacheable and prefetchable. Note: OSPM ignores this field in the Extended address space descriptor. Instead it uses the Type Specific Attributes field to determine memory attributes.
   *
     - Bit [0]
     - | Write status, \_RW:
       |   1 - This memory range is read-write
       |   0 - This memory range is read-only

.. list-table:: **I/O Resource Flag (Resource Type = 1) Definitions**
   :name: io-resource-flag-resource-type-1-definitions
   :widths: 20 80
   
   *
     - Bits
     - Meaning
   *
     - Bits [7:6]
     - Reserved (must be 0)
   *
     - Bit [5]
     - Sparse Translation, \_TRS. This bit is only meaningful if Bit [4] is set.  1 SparseTranslation: The primary-side memory address of any specific I/O port within the secondary-side range can be found using the following function.  address = (((port & 0xFFFc) << 10) \|\| (port & 0xFFF)) + \_TRA  In the address used to access the I/O port, bits[11:2] must be identical to bits[21:12], this gives four bytes of I/O ports on each 4 KB page.  0 DenseTranslation: The primary-side memory address of any specific I/O port within the secondary-side range can be found using the following function.  address = port + \_TRA
   *
     - Bit [4]
     - I/O to Memory Translation, \_TTP  1 TypeTranslation: This resource, which is I/O on the secondary side of the bridge, is memory on the primary side of the bridge.  0 TypeStatic: This resource, which is I/O on the secondary side of the bridge, is also I/O on the primary side of the bridge.
   *
     - Bit [3:2]
     - Reserved (must be 0)
   *
     - Bit [1:0]
     - \_RNG  3 Memory window covers the entire range  2 ISARangesOnly. This flag is for bridges on systems with multiple bridges. Setting this bit means the memory window specified in this descriptor is limited to the ISA I/O addresses that fall within the specified window. The ISA I/O ranges are: n000-n0FF, n400-n4FF, n800-n8FF, nC00-nCFF. This bit can only be set for bridges entirely configured throughACPI namespace.  1 NonISARangesOnly. This flag is for bridges on systems with multiple bridges. Setting this bit means the memory window specified in this descriptor is limited to the non-ISA I/O addresses that fall within the specified window. The non-ISA I/O ranges are: n100-n3FF, n500-n7FF, n900-nBFF, nD00-nFFF. This bit can only be set for bridges entirely configured through ACPI namespace.  0 Reserved


.. list-table:: **Bus Number Range Resource Flag (Resource Type = 2) Definitions**
   :name: bus-number-range-resource-flag-resource-type-2-definitions
   :widths: 10 50

   *
     - **Bits**
     - **Meaning**
   *
     - Bit [7:0]
     - Reserved (must be 0)


.. _extended-interrupt-descriptor:

Extended Interrupt Descriptor
#######################################

**Type 1, Large Item Value 0x9**

The Extended Interrupt Descriptor is necessary to describe interrupt settings and possibilities for systems that support interrupts above 15.

To specify multiple interrupt numbers, this descriptor allows vendors to
list an array of possible interrupt numbers, any one of which can be used.

.. list-table:: **Extended Interrupt Descriptor Definition**
   :name: extended-interrupt-descriptor-definition
   :class: longtable
   :widths: 15 25 60

   *
     - **Offset**
     - **Field Name**
     - **Definition**
   *
     - Byte 0
     - Extended Interrupt Descriptor
     - Value = 0x89 (10001001B) - Type = 1, Large item name = 0x09
   *
     - Byte 1
     - Length, bits [7:0]
     - Variable length, minimum value = 0x06
   *
     - Byte 2
     - Length, bits [15:8]
     - Variable length, minimum value = 0x00
   *
     - Byte 3
     - Interrupt Vector Flags
     - | Interrupt Vector Information:
       | Bit [7:5] Reserved (must be 0)
       | Bit [4] Wake Capability, \_WKC:
       |   0x0 = Not Wake Capable: This interrupt is not capable of waking the system.
       |   0x1 = Wake Capable: This interrupt is capable of waking the system from a low-power idle state or a system sleep state.
       | Bit [3] Interrupt Sharing, \_SHR:
       |   0x0 = Exclusive: This interrupt is not shared with other devices.
       |   0x1 = Shared: This interrupt is shared with other devices.
       | Bit [2] Interrupt Polarity, \_LL:
       |   0 Active-High: This interrupt is sampled when the signal is high, or true.
       |   1 Active-Low: This interrupt is sampled when the signal is low, or  false.
       | Bit [1] Interrupt Mode, \_HE:
       |   0 Level-Triggered: Interrupt is triggered in response to the signal being in either a high or low state.
       |   1 Edge-Triggered: This interrupt is triggered in response to a change in signal state, either high to low or low to high.
       | Bit [0] Consumer/Producer:
       |   1 This device consumes this resource
       |   0 This device produces this resource
   *
     - Byte 4
     - Interrupt table length
     - Indicates the number of interrupt numbers that follow. When this descriptor is returned from \_CRS, or when OSPM passes this descriptor to \_SRS, this field must be set to 1.
   *
     - Byte 4 *n* +5
     - Interrupt Number, \_INT bits [7:0]
     - Interrupt number
   *
     - Byte 4 *n* +6
     - Interrupt Number, \_INT bits [15:8]
     - 
   *
     - Byte 4 *n* +7
     - Interrupt Number, \_INT bits [23:16]
     - 
   *
     - Byte 4 *n* +8
     - Interrupt Number, \_INT bits [31:24]
     - 
   *
     - ...
     - ...
     - Additional interrupt numbers
   *
     - Byte *x*
     - Resource Source Index
     - Reserved. If the platform specifies "Interrupt ResourceSource support" in bit 13 of :ref:`platform-wide-osc-capabilities-dword-2`, then this field must be zero.
   *
     - String
     - Resource Source
     - (Optional) If present, the device that uses this descriptor consumes its resources from the resources produces by the named device object. If not present, the device consumes its resources out of a global pool.

.. NOTE:: Low true, level sensitive interrupts may be electrically shared, the process of how this might work is beyond the scope of this specification.

If the OS is running using the 8259 interrupt model, only interrupt number values of 0-15 will be used, and interrupt numbers greater than
15 will be ignored. See the Interrupt section for a description of the ASL macro that creates an Extended Interrupt descriptor.


.. _generic-register-descriptor:

Generic Register Descriptor
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

**Type 1, Large Item Value 0x2**

The generic register descriptor describes the location of a fixed width
register within any of the ACPI-defined address spaces. See :ref:`generic-register-descriptor` for details.

.. list-table:: **Generic Register Descriptor Definition**
   :name: Generic-Register-Descriptor-Definition
   :class: longtable
   :widths: 15 25 60

   *
     - **Offset**
     - **Field Name, ASL Field Name**
     - **Definition**
   *
     - Byte 0
     - Generic Register Descriptor
     - Value = 0x82 (10000010B) Type = 1, Large item name = 0x02
   *
     - Byte 1
     - Length, bits[7:0]
     - Value = 0x0C (12)
   *
     - Byte 2
     - Length, bits[15:8]
     - Value = 0x00
   *
     - Byte 3
     - Address Space ID, \_ASI
     - | The address space where the data structure or register exists. Defined values are:
       |   0x00 System Memory  
       |   0x01 System I/O  
       |   0x02 PCI Configuration Space  
       |   0x03 Embedded Controller  
       |   0x04 SMBus  
       |   0x05 SystemCMOS  
       |   0x06 PciBarTarget  
       |   0x07 IPMI  
       |   0x08 GeneralPurposeIO  
       |   0x09 GenericSerialBus  
       |   0x0A PCC  
       |   0x7F Functional Fixed Hardware
   *
     - Byte 4
     - Register Bit Width, \_RBW
     - Indicates the register width in bits.
   *
     - Byte 5
     - Register Bit Offset, \_RBO
     - Indicates the offset to the start of the register in bits from the Register Address.
   *
     - Byte 6
     - Access Size, \_ASZ
     - | Specifies access size:
       |   0 - Undefined (legacy reasons)
       |   1 - Byte access
       |   2 - Word access
       |   3 - Dword access
       |   4 - QWord access
   *
     - Byte 7
     - Register Address, \_ADR bits[7:0]
     - Register Address
   *
     - Byte 8
     - Register Address, \_ADR bits[15:8]
     - 
   *
     - Byte 9
     - Register Address, \_ADR bits[23:16]
     - 
   *
     - Byte 10
     - Register Address, \_ADR bits[31:24]
     - 
   *
     - Byte 11
     - Register Address, \_ADR bits[39:32]
     - 
   *
     - Byte 12
     - Register Address, \_ADR bits[47:40]
     - 
   *
     - Byte 13
     - Register Address, \_ADR bits[55:48]
     - 
   *
     - Byte 14
     - Register Address, \_ADR bits[63:56]
     - 

See :ref:`release-release-a-mutex-synchronization-object` for a
description of the Generic Register Resource Descriptor Macro.


.. _connection-descriptors:

Connection Descriptors
$$$$$$$$$$$$$$$$$$$$$$$$

General-purpose I/O (GPIO) and Simple Peripheral Bus (SPB) controllers
are hardware resources provided in silicon solutions to enable flexible
configuration of a broad range of system designs. These controllers can
provide input, output, interrupt and serial communication connections to
arbitrary devices in a system. The function to which one of these
connections is put depends on the specific device involved and the needs
of the platform design. In order to support mobile platform
architectures, ACPI abstracts these connections as resources.


.. _gpio-connection-descriptor:

GPIO Connection Descriptor
%%%%%%%%%%%%%%%%%%%%%%%%%%%%

**Type 1, Large Item Name 0xC**

The GPIO Connection Descriptor describes connections between GPIO
controllers and peripheral devices. Two types of GPIO connections can be
described: IO connections and Interrupt connections, distinguished by
the GPIO Connection Type value in the descriptor. GPIO controllers and
the devices that connect to them may be located anywhere in the
namespace, but the connection must be described in the peripheral
device's resource objects (PRS, \_CRS, etc.).

.. list-table:: GPIO Connection Descriptor Definition
   :name: gpio-connection-descriptor-definition
   :class: longtable
   :widths: 15 25 60

   *
     - **Offset**
     - **Field Name**
     - **Definition**
   *
     - Byte 0
     - GPIO Connection Descriptor
     - Value = 0x8C, (10001100B) - Type = 1, Large item name = 0x0C
   *
     - Byte 1
     - Length, bits[7:0]
     - Variable length, minimum value = 0x16 + L (22 + length of the Resource Source Name string)
   *
     - Byte 2
     - Length, bits[15:8]
     - Variable length, minimum value = 0x00
   *
     - Byte 3
     - Revision ID
     - Indicates the revision for the GPIO interrupt descriptor. This value must be 1.
   *
     - Byte 4
     - GPIO Connection Type
     - Indicates the type of the descriptor:  0x00 = Interrupt Connection  0x01 = IO Connection  0x02 - 0xFF Reserved
   *
     - Byte 5
     - General Flags, bits [7:0]
     - Flags.  Bit [7:1] Reserved (must be 0)  Bit [0] Consumer/Producer:  0x0 = This device produces and consumes this resource  0x1 = This device consumes this resource
   *
     - Byte 6
     - General Flags, bits [15:8]
     - Bit [15:8] Reserved (must be 0).
   *
     - Byte 7
     - Interrupt and IO Flags, bits [7:0] for Interrupt Connections
     - | Bit [7:5] Reserved (must be 0)
       | Bit [4] Wake Capability, \_WKC: 
       |   0x0 = Not Wake Capable: This interrupt is not capable of waking the system.
       |   0x1 = Wake Capable: This interrupt is capable of waking the system from a low-power idle state  or a system sleep state.
       | Bit [3] Interrupt Sharing, \_SHR: 
       |   0x0 = Exclusive: This interrupt is not shared with other devices.
       |   0x1 = Shared: This interrupt is shared with other devices.
       | Bit [2:1] Interrupt Polarity, \_POL: 
       |   0x0 = Active-High: This interrupt is sampled when the signal is high, or true.
       |   0x1 = Active-Low: This interrupt is sampled when the signal is low, or false.
       |   0x2 = Active-Both: This interrupt is sampled on both rising and falling edges. Interrupt mode must be set to Edge-triggered.
       |   0x3 - Reserved (do not use)
       | Bit [0] Interrupt Mode, \_MOD
       |   0x0 = Level-Triggered: Interrupt is triggered in response to the signal being in either a high or low state.
       |   0x1 = Edge-Triggered: This interrupt is triggered in response to a change in signal state, either high to low or low to high. 
   *
     - Byte 7
     - Interrupt and IO Flags, bits [7:0] for IO Connections
     - | Bit [7:4] Reserved (must be 0)
       | Bit [3] IO Sharing, \_SHR: 
       |   0x0 = Exclusive: This IO connection is used exclusively by one device.
       |   0x1 = Shared: This IO connection is shared by two or more  devices.
       | Bit [2] Reserved (must be 0)
       | Bit [1:0] IO Restriction \_IOR:
       |   0x0 = This pin or pins can be used for either Input or Output.
       |   0x1 = This pin or pins can only be used for Input, and the pin configuration must be preserved while not in use.
       |   0x2 = This pin or pins can only be used for Output, and the pin configuration must be preserved while not in use.
       |   0x3 = This pin or pins can be used for either input or output, but the configuration must be preserved until  explicitly changed.
   *
     - Byte 8
     - Interrupt and IO Flags, bits [15:8]
     - Bit [15:8] Reserved (must be 0)
   *
     - Byte 9
     - Pin Configuration
     - | \_PPI:
       |   0x00 = Default Configuration (no configuration is applied)
       |   0x01 = Pull-up
       |   0x02 = Pull-down
       |   0x03 = No Pull
       |   0x04 - 0x7F; Reserved (do not use)
       |   0x80 - 0xFF; Vendor-defined values
   *
     - Byte 10
     - Output Drive Strength, bits [7:0]
     - The output-drive capability, in hundredths of milliamperes, to be applied when configuring the pin for output (high byte). \_DRS[7:0]
   *
     - Byte 11
     - Output Drive Strength, bits [15:8]
     - The output-drive capability, in hundredths of milliamperes, to be applied when configuring the pin for output (high byte). \_DRS[15:8]
   *
     - Byte 12
     - Debounce timeout, bits [7:0]
     - The debounce timeout, in hundredths of milliseconds, to be applied when configuring the pin for interrupt (low byte). \_DBT[7:0]
   *
     - Byte 13
     - Debounce timeout, bits [15:8]
     - The debounce timeout, in hundredths of milliseconds, to be applied when configuring the pin for interrupt (high byte). \_DBT [15:8]
   *
     - Byte 14
     - Pin Table Offset[7:0]
     - | Offset to the start of the pin table (low byte). The offset is relative to the start of this descriptor.  
       | NOTE: The number of pins in the table can be calculated from **PinCount = (Resource Source Name Offset - Pin Table Offset) / 2**
   *
     - Byte 15
     - Pin Table Offset[15:8]
     - Offset to the start of the pin table (high byte). The offset is relative to the start of this descriptor.
   *
     - Byte 16
     - Resource Source Index
     - Reserved for future use. This field must be 0.
   *
     - Byte 17
     - Resource Source Name Offset[7:0]
     - Offset to the start of the resource source name (low byte). The offset is relative to the start of this descriptor.  NOTE: The length of the ResourceSource name string can be calculated from Length L = Vendor Data Offset - Resource Source Name Offset. The length includes the string's terminating NULL character (if present)
   *
     - Byte 18
     - Resource Source Name Offset[15:8]
     - Offset to the start of the resource source name (high byte). The offset is relative to the start of this descriptor.
   *
     - Byte 19
     - Vendor Data Offset[7:0]
     - (low byte) Offset to the start of the Vendor-defined Data (the last byte of the ResourceSource + 1). This value must always be valid to allow for length calculations. In the case where there is no Vendor Data, this offset still must refer to the last byte of the ResourceSource + 1.  The offset is relative to the start of this descriptor.
   *
     - Byte 20
     - Vendor Data Offset[15:8]
     - (high byte) Offset to the start of the Vendor-defined Data .(the last byte of the ResourceSource + 1). This value must always be valid to allow for length calculations. In the case where there is no Vendor Data, this offset still must refer to the last byte of the ResourceSource + 1.  The offset is relative to the start of this descriptor.
   *
     - Byte 21
     - Vendor Data Length [7:0]
     - Length of Vendor-defined Data (low-byte).
   *
     - Byte 22
     - Vendor Data Length [15:8]
     - Length of Vendor-defined Data (high-byte).
   *
     - Byte PinTableOffset[15:0] + 2n (n is the index into the pin table)
     - Pin Number, bits [7:0]
     - | GPIO controller-relative pin number (low byte):
       |   \_PIN[7:0]. Pin numbers are zero-based.
       |   Pin number 0xFFFF = No Pin. OSPM will ignore this pin number.
   *
     - Byte PinTableOffset[15:0] + 2n + 1 (n is the index into the pin table)
     - Pin Number, bits [15:8]
     - | GPIO controller-relative pin number (high byte): 
       |   \_PIN[15:8]. Pin numbers are zero-based. 
       |   Pin number 0xFFFF = No Pin. OSPM will ignore this pin number.
   *
     - Byte ResourceSourceNameOff set[15:0]
     - Resource Source (length = L)
     - Name of the GPIO controller device to which this descriptor applies. The name can be a fully-qualified name, a relative name or a name segment that utilizes the namespace search rules.
   *
     - Byte VendorDataOffset[15:0 ]
     - Vendor-defined Data
     - (Optional)  Data specific to the GPIO controller device supplied by a vendor. This data is provided to the device driver for this GPIO Controller. \_VEN.


.. _genericserialbus-connection-descriptors:

GenericSerialBus Connection Descriptors
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%

**Type 1, Large Item Value 0x0E**

All Serial Bus Resource descriptors utilize the following format. For specific bus types, the type-specific fields are used.

.. list-table:: GenericSerialBus Connection Descriptors
   :name: genericserialbus-connection-descriptors-table
   :class: longtable
   :widths: 10 20 70

   *
     - **Offset**
     - **Field Name**
     - **Definition**
   *
     - Byte 0
     - Serial Bus Type
     - Value = 0x8E (10001110B) - Type = 1, Large item name = 0x0E
   *
     - Byte 1
     - Length, bits[7:0]
     - Variable length, minimum value = 0x09 + L(9 + ResourceSource string length)"
   *
     - Byte 2
     - Length, bits[15:8]
     - Variable length, minimum value = 0x00
   *
     - Byte 3
     - Revision ID
     - Indicates the revision of the Serial Bus Connection Descriptor. This value is 2.
   *
     - Byte 4
     - Resource Source Index
     - Reserved (must be 0)
   *
     - Byte 5
     - Serial Bus Type
     - | Indicates which type of serial bus connection this descriptor describes. Defined values are:  
       |   0 - Reserved
       |   1 - I2C
       |   2 - SPI
       |   3 - UART
       |   4-191 - Reserved
       |   192-255 - Hardware Vendor Defined
   *
     - Byte 6
     - General Flags [7:0]
     - | Flags that are common to all serial bus connection types: 
       | Bits[7:3] Reserved. Must be 0.
       | Bit[2] Connection Sharing, \_SHR:
       |   0x0: Exclusive: This Serial Bus connection is used exclusively by one device.
       |   0x1: Shared: This Serial Bus connection is shared by  two or more devices.
       | Bit[1] Consumer/Producer:
       |   0x1: This device consumes this resource
       |   0x0: This device produces and consumes this resource
       | Bit[0] Slave Mode:
       |   0x0: The communication over this connection is initiated by the controller.
       |   0x1: The communication over this connection is initiated by the device.
   *
     - Byte 7
     - Type Specific Flags, bits[7:0]
     - Flags specific to the indicated Serial Bus Type (see above).
   *
     - Byte 8
     - Type Specific Flags, bits[15:8]
     - Flags specific to the indicated Serial Bus Type (see above).
   *
     - Byte 9
     - Type Specific Revision ID
     - Revision ID for the data describing the serial bus connection specified by Serial Bus Type (see above).
   *
     - Byte 10
     - Type Data Length, bits[7:0]
     - Variable length, minimum size depends on the indicated Serial Bus Type (see above).
   *
     - Byte 11
     - Type Data Length, bits [15:8]
     - Variable length, minimum size depends on the indicated Serial Bus Type (see above).
   *
     - Byte 12
     - Type Specific Data
     - (Optional) Data specific to the serial bus connection type indicated in Serial Bus Type (see above).
   *
     - ...
     - ...
     - Additional data specific to the serial bus connection type.
   *
     - String
     - Resource Source
     - Name of the serial bus controller device to which this connection descriptor applies. The name can be a fully qualified path, a relative path, or a simple name segment that utilizes the namespace search rules.


.. _i2c-serial-bus-connection-resource-descriptor:

I2C Serial Bus Connection Resource Descriptor
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

.. list-table:: **I2C Serial Bus Connection Descriptor**
   :name: i2c-serial-bus-connection-descriptor-table
   :class: longtable
   :widths: 10 20 70

   *
     - **Offset**
     - **Field Name**
     - **Definition**
   *
     - Byte 0
     - I2C Bus Connection Descriptor
     - Value = 0x8E (10001110B) - Type = 1, Large item name = 0x0E
   *
     - Byte 1
     - Length, bits [7:0]
     - Variable length, minimum value = 0xF + L (15 + ResourceSource string length)
   *
     - Byte 2
     - Length, bits [15:8]
     - Variable, length minimum value = 0x00
   *
     - Byte 3
     - Revision ID
     - Indicates the revision for the I2C Resource Descriptor. This value is 2.
   *
     - Byte 4
     - Resource Source Index
     - Master Instance. If the controller device specified in the Resource Source field in this structure supports more than one Master, this field describes the instance of the Master to which the I2C Slave is connected. The first Master Instance is 0.
   *
     - Byte 5
     - Serial Bus Type
     - Serial Bus Type value must be 1 for I2C
   *
     - Byte 6
     - General Flags [7:0]
     - | Flags that are common to all serial bus connection types.
       | Bits [7:2]  Reserved. Must be 0.
       | Bit [1]  Consumer/Producer:
       |   0x1: This device consumes this resource.
       |   0x0: This device produces and consumes this resource.
       | Bit [0] Slave Mode, \_SLV:
       |   0x0: The communication over this connection is initiated by the controller.
       |   0x1: The communication over this connection is initiated by the device.
   *
     - Byte 7
     - Type Specific Flags, Bits[7:0]:
     - | Bits[7:1] Reserved. Must be 0.
       | Bit[0] 10-bit addressing mode, \_MOD:
       |   0x1: The connection uses 10-bit addressing  
       |   0x0: The connection uses 7-bit addressing. Note: If this device is connected to an I3C Host Controller, \_MOD must be 0.
   *
     - Byte 8
     - Type Specific Flags, bits[15:8]
     - Legacy Virtual Register, \_LVR  This field is used to provide LVR data as specified in the MIPI I3C Specification for an I2C device connected to an I3C Host Controller.  For I2C devices on an I2C bus, this field is Reserved and unused.
   *
     - Byte 9
     - Type Specific Revision ID
     - Indicates the revision of the I2C-specific Serial Bus Connection Descriptor Data. This value is 1.
   *
     - Byte 10
     - Type Data Length, bits[7:0]
     - Variable length, minimum value = 0x6 (6).
   *
     - Byte 11
     - Type Data Length, bits [15:8]
     - Variable length, minimum size = 0x0 (0)
   *
     - Byte 12
     - Connection Speed, bits [7:0]
     - Connection speed bits [7:0] of the maximum speed in hertz supported by this connection. \_SPE[7:0]
   *
     - Byte 13
     - Connection Speed, bits [15:8]
     - Connection speed bits [15:8] of the maximum speed in hertz supported by this connection. \_SPE[15:8]
   *
     - Byte 14
     - Connection Speed, bits [23:16]
     - Connection speed bits [23:16] of the maximum speed in hertz supported by this connection. \_SPE[23:16]
   *
     - Byte 15
     - Connection Speed, bits [31:24]
     - Connection speed bits [31:24] of the maximum speed in hertz supported by this connection. \_SPE[31:24]
   *
     - Byte 16
     - Slave Address, bits [7:0]
     - | Lower eight bits of the I2C bus address for this connection, \_ADR[7:0]:
       | Bits[6:0] The lowest 7 bits of the address. In 7-bit addressing mode this represents the complete address.
   *
     - Byte 17
     - Slave Address, bits[15:8]
     - | Upper eight bits of the I2C bus address for this connection. The upper eight bits are to support 10-bit addressing and should be set to 0 if 7-bit addressing is being used. \_ADR[15:8]:
       | Bits [15:10] Reserved. Must be 0.  
       | Bits [9:8]  In 7-bit addressing mode these are reserved and must be 0. In 10-bit addressing mode these are the highest two bits of the address.
   *
     - Byte 18
     - Vendor-defined Data
     - (Optional) Data specific to the controller device supplied by a vendor. The number of bytes in this field is Type Data Length - 6.
   *
     - ...
     - ...
     - (Optional) Additional vendor supplied data.
   *
     - String
     - Resource Source (Length = L)
     - Name of the serial bus controller device to which this connection descriptor applies. The name can be a fully qualified path, a relative path, or a simple name segment that utilizes the namespace search rules


.. _spi-serial-bus-connection-resource-descriptor:

SPI Serial Bus Connection Resource Descriptor
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

.. list-table:: **SPI Serial Bus Connection Descriptor**
   :name: spi-serial-bus-connection-descriptor-table
   :class: longtable
   :widths: 10 20 70

   *
     - **Offset**
     - **Field Name**
     - **Definition**
   *
     - Byte 0
     - SPI Bus Connection Descriptor
     - Value = 0x8E (10001110B) - Type = 1, Large item name = 0x0E
   *
     - Byte 1
     - Length, bits[7:0]
     - Variable length, minimum value = 0x12 + L (18 + Resource Source string length)
   *
     - Byte 2
     - Length, bits[15:8]
     - Variable length, minimum value = 0x00
   *
     - Byte 3
     - Revision ID
     - Indicates the revision of the Serial Bus Connection Descriptor. This value is 1.
   *
     - Byte 4
     - Resource Source Index
     - Reserved (must be 0)
   *
     - Byte 5
     - Serial Bus Type
     - Serial Bus Type value must be 2 for SPI
   *
     - Byte 6
     - General Flags[7:0]
     - | Flags that are common to all serial bus connection types.
       | Bits[7:2]  Reserved. Must be 0.
       | Bit[1]  Consumer/Producer:
       |   0x1: This device consumes this resource
       |   0x0: This device produces and consumes this resource
       | Bit[0] Slave Mode, \_SLV:
       |   0x0: The communication over this connection is initiated by the controller.
       |   0x1: The communication over this connection is initiated by the device.
   *
     - Byte 7
     - Type Specific Flags, bits[7:0]
     - | Bits [7:2]  Reserved (must be 0)
       | Bit[1]: Device Polarity, \_DPL  
       |   1 - The device selection line is active high  
       |   0 - The device selection line is active low  
       | Bit[0]: Wire Mode. \_MOD  
       |   1 - The connection is over 3 wires  
       |   0 - The connection is over 4 wires
   *
     - Byte 8
     - Type Specific Flags, bits[15:8]
     - Reserved. Must be 0.
   *
     - Byte 9
     - Type Specific Revision ID
     - Indicates the revision of the SPI-specific Serial Bus Connection Descriptor Data. This value must be 1.
   *
     - Byte 10
     - Type Data Length, bits[7:0]
     - Variable length, minimum value = 0x9 (9).
   *
     - Byte 11
     - Type Data Length, bits [15:8]
     - Variable length, minimum size = 0x0 (0)
   *
     - Byte 12
     - Connection Speed, bits [7:0]
     - Connection speed bits [7:0] of the maximum speed in hertz supported by this connection. \_SPE[7:0]
   *
     - Byte 13
     - Connection Speed, bits [15:8]
     - Connection speed bits [15:8] of the maximum speed in hertz supported by this connection. \_SPE[15:8]
   *
     - Byte 14
     - Connection Speed, bits [23:16]
     - Connection speed bits [23:16] of the maximum speed in hertz supported by this connection. \_SPE[23:16]
   *
     - Byte 15
     - Connection Speed, bits [31:24]
     - Connection speed bits [31:24] of the maximum speed in hertz supported by this connection. \_SPE[31:24]
   *
     - Byte 16
     - Data Bit Length
     - The size in bits of the smallest transfer unit. \_LEN
   *
     - Byte 17
     - Phase
     - | The phase (CPHA) of the clock pulse on which to capture data (the other being used to transmit), \_PHA:
       |   0 - First phase
       |   1 - Second phase
   *
     - Byte 18
     - Polarity
     - | The polarity of the clock (CPOL). This value indicates if the clock is low or high during the first phase (see Phase above). \_POL  
       |   0-Start Low
       |   1 -Start High
   *
     - Byte 19
     - Device Selection, bits [7:0]
     - Lower eight bits of the device selection value. This value is specific to the device and may refer to a chip-select line, GPIO line or other line selection mechanism. \_ADR[7:0]
   *
     - Byte 20
     - Device Selection, bits [15:8]
     - Upper eight bits of the device selection value. This value is specific to the device and may refer to a chip-select line, GPIO line or other line selection mechanism. \_ADR[15:8]
   *
     - Byte 21
     - Vendor Defined Data
     - (Optional) Data specific to the controller device supplied by a vendor. The number of bytes in this field is Type Data Length - 9.
   *
     - ...
     - ...
     - (Optional) Additional vendor supplied data.
   *
     - String
     - Resource Source (Length = L)
     - Name of the serial bus controller device to which this connection descriptor applies. The name can be a fully qualified path, a relative path, or a simple name segment that utilizes the namespace search rules.


.. _uart-serial-bus-connection-resource-descriptor:

UART Serial Bus Connection Resource Descriptor
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

.. list-table:: **UART Serial Bus Connection Descriptor**
   :name: uart-serial-bus-connection-descriptor-table
   :class: longtable
   :widths: 15 25 60

   *
     - **Offset**
     - **Field Name**
     - **Definition**
   *
     - Byte 0
     - Serial Bus Connection Descriptor
     - Value = 0x8E (10001110B) - Type = 1, Large item name = 0x0E
   *
     - Byte 1
     - Length, bits[7:0]
     - Variable length, minimum value = 0x13 + L (17 + Resource Source string length)
   *
     - Byte 2
     - Length, bits[15:8]
     - Variable length, minimum value = 0x00
   *
     - Byte 3
     - Revision ID
     - Indicates the revision of the Serial Bus Connection Descriptor. This value is 1.
   *
     - Byte 4
     - Resource Source Index
     - Reserved (must be 0)
   *
     - Byte 5
     - Serial Bus Type
     - Serial Bus Type value must be 3 for UART
   *
     - Byte 6
     - General Flags [7:0]
     - | Flags that are common to all serial bus connection types.
       | Bits[17:2]  Reserved. Must be 0.
       | Bit[1]  Consumer/Producer:
       |   0x1: This device consumes this resource
       |   0x0: This device produces and consumes this resource
       | Bit[0] Slave Mode. \_SLV  0x0: The communication over this connection is initiated by the controller:
       |   0x1: The communication over this connection is initiated by the device.
   *
     - Byte 7
     - Type Specific Flags, bits[7:0]
     - | Bit [7] - Endian-ness. \_END  
       |   Little Endian = 0  
       |   Big Endian = 1  
       | Bit [6:4] - Data bits. Number of bits per byte. \_LEN  
       |   000B - 5 bits  
       |   001B - 6 bits  
       |   010B - 7 bits  
       |   011B - 8 bits  
       |   100B - 9 bits  
       | Bits [3:2] - Stop Bits. Number of stop bits per character. \_STB  
       |   00B (0) - none  
       |   01B (1) - 1  
       |   10B (2) - 1.5  
       |   11B (3) - 2  Bits [1:0] - Flow control. Indicates type of flow control for the connection. \_FLC  
       |   00B (0) - None  
       |   01B (1) - Hardware flow control  
       |   10B (2) - XON/XOFF
   *
     - Byte 8
     - Type Specific Flags, bits[15:8]
     - Reserved. Must be 0.
   *
     - Byte 9
     - Type Specific Revision ID
     - Indicates the revision of the UART-specific Serial Bus Connection Descriptor Data. This value must be 1.
   *
     - Byte 10
     - Type Data Length, bits[7:0]
     - Variable length, minimum value = 0x0A (10).
   *
     - Byte 11
     - Type Data Length, bits [15:8]
     - Variable length, minimum size = 0x0 (0)
   *
     - Byte 12
     - Default Baud rate, bits[7:0]
     - Default baud rate of connection, in bits-per-second. \_SPE[7:0]  Bits [7:0]
   *
     - Byte 13
     - Default Baud rate, bits[15:8]
     - Default baud rate of connection, in bits-per-second. \_SPE[15:8]  Bits [15:8]
   *
     - Byte 14
     - Default Baud rate, bits[23:16]
     - Default baud rate of connection, in bits-per-second. \_SPE[23:16]  Bits [23:16]
   *
     - Byte 15
     - Default Baud rate, bits[31:24]
     - Default baud rate of connection, in bits-per-second. \_SPE[31:24]  Bits [31:24].
   *
     - Byte 16
     - Rx FIFO, bits[7:0]
     - Maximum receive buffer, in bytes, supported by this connection. \_RXL[7:0]  Bits [7:0]
   *
     - Byte 17
     - Rx FIFO, bits[15:8]
     - Maximum receive buffer, in bytes, supported by this connection. \_RXL[15:8]  Bits [15:8]
   *
     - Byte 18
     - Tx FIFO, bits[7:0]
     - Maximum receive buffer, in bytes, supported by this connection. \_TXL[7;0]  Bits [7:0]
   *
     - Byte 19
     - Tx FIFO, bits[15:8]
     - Maximum receive buffer, in bytes, supported by this connection. \_TXL[15:8]  Bits [15:8]
   *
     - Byte 20
     - Parity
     - Parity. \_PAR None = 0x00 Even = 0x01 Odd = 0x02 Mark = 0x03 Space = 0x04
   *
     - Byte 21
     - Serial Lines Enabled
     - | Serial lines enabled (Enabled = 1, Disabled = 0), \_LIN:
       | Bit [7] - Request to Send (RTS)
       | Bit [6] - Clear to Send (CTS)
       | Bit [5] - Data Terminal Ready (DTR)
       | Bit [4] - Data Set Ready (DSR)
       | Bit [3] - Ring Indicator (RI)
       | Bit [2] - Data Carrier Detect (DTD)
       | Bit [1] - Reserved. Must be 0.
       | Bit [0] - Reserved. Must be 0.
   *
     - Byte 22
     - Vendor Defined Data
     - (Optional) Data specific to the controller device supplied by a vendor. The number of bytes in this field is Type Data Length - 10.
   *
     - ...
     - ...
     - (Optional) Additional vendor supplied data.
   *
     - String
     - Resource Source (Length = L)
     - Name of the serial bus controller device to which this connection descriptor applies. The name can be a fully qualified path, a relative path, or a simple name segment that utilizes the namespace search rules.

 
.. _pin-function-descriptor:

Pin Function Descriptor
$$$$$$$$$$$$$$$$$$$$$$$$

.. list-table:: **Pin Function Description Definition**
   :name: pin-function-description-definition
   :class: longtable
   :widths: 30 30 40

   *
     - **Byte Offset**
     - **Field Name**
     - **Description**
   *
     - Byte 0
     - Resource Identifier
     - Value = 0x8D, (10001101B) - Type = 1, Large item name = 0x0D
   *
     - Byte 1
     - Length, bits[7:0]
     - Variable length, minimum value = 0x0F + L (15 + length of the  Resource Source Name string)
   *
     - Byte 2
     - Length, bits[15:8]
     - Variable length, minimum value = 0x00
   *
     - Byte 3
     - Revision ID
     - Indicates the revision for the Pin Function Descriptor. This value is 1
   *
     - Byte 4
     - Flags [7:0]
     - | Bit [7:1] - Reserved. Must be 0.  
       | Bit [0] - IO Sharing, \_SHR  0x0 = Exclusive: This function is used exclusively by one device.  
       |   0x1 = Shared: This function is shared by two or more devices.
   *
     - Byte 5
     - Flags [15:8]
     - Reserved. Must be 0.
   *
     - Byte 6
     - Pin pull configuration
     - Can be one of PullDefault, PullUp, PullDown, PullNone or a vendor-supplied value in the range 128-255.
   *
     - Byte 7
     - Function number (low byte)
     - The function number in which the pin is configured. This number is provider-specific.
   *
     - Byte 8
     - Function number (high byte)
     - The function number in which the pin is configured. This number is provider-specific.
   *
     - Byte 9
     - Pin table offset (low byte)
     - Offset to the start of the pin table (low byte). The offset is relative to the start of this descriptor.
   *
     - Byte 10
     - Pin table offset (high byte)
     - Offset to the start of the pin table (high byte). The offset is relative to the start of this descriptor.
   *
     - Byte 11
     - Resource source index
     - Reserved for future use. This field must be 0.
   *
     - Byte 12
     - Resource source name index (low byte)
     - Offset to the start of the resource source name (low byte). The offset is relative to the start of this descriptor.
   *
     - Byte 13
     - Resource source name index (high byte)
     - Offset to the start of the resource source name (high byte). The offset is relative to the start of this descriptor.
   *
     - Byte 14
     - Vendor data offset (low byte)
     - (low byte) Offset to the start of the Vendor-defined Data (the last byte of the ResourceSource + 1). This value must always be valid to allow for length calculations. In the case where there is no Vendor Data, this offset still must refer to the last byte of the ResourceSource + 1. The offset is relative to the start of this descriptor.
   *
     - Byte 15
     - Vendor data offset (high byte)
     - (high byte) Offset to the start of the Vendor-defined Data (the last byte of the ResourceSource + 1). This value must always be valid to allow for length calculations. In the case where there is no Vendor Data, this offset still must refer to the last byte of the ResourceSource + 1. The offset is relative to the start of this descriptor.
   *
     - Byte 16
     - Vendor data length (low byte)
     - Length of Vendor-defined Data (low-byte).
   *
     - Byte 17
     - Vendor data length (high byte)
     - Length of Vendor-defined Data (high-byte).
   *
     - Byte PinTableOffset[15:0] + 2n (n is the index into the pin table)Byte PinTableOffset[15:0] + 2n + 1 (n is the index into the pin table)
     - Pin Number,  bits [15:8]
     - Provider-relative pin number (high byte). \_PIN[15:8]. Pin numbers are zero-based.
   *
     - Byte PinTableOffset[15:0] + 2n + 1 (n is the index into the pin table)  Byte ResourceSourceNameOff set[15:0]
     - Resource Source (length = L)
     - Name of the function config provider to which this descriptor applies. The name can be a fully-qualified name, a relative name or a name segment that utilizes the namespace search
   *
     - Byte VendorDataOffset[15:0 ]
     - Vendor-defined Data
     - (Optional)  Data specific to the GPIO controller device supplied by a vendor. This data is provided to the device driver for this GPIO Controller. \_VEN.


.. _pin-configuration-descriptor:

Pin Configuration Descriptor
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

.. list-table:: **Pin Configuration Descriptor Definition**
   :name: pin-configuration-descriptor-definition
   :class: longtable
   :widths: 30 30 40

   *
     - **Byte Offset**
     - **Field Name**
     - **Description**
   *
     - Byte 0
     - Resource Identifier
     - Value = 0x8F, (10001110B) - Type = 1, Large item name = 0x0F
   *
     - Byte 1
     - Length, bits[7:0]
     - Variable length, minimum value = 0x13 + L (19 + length of the  Resource Source Name string)
   *
     - Byte 2
     - Length, bits[15:8]
     - Variable length, minimum value = 0x00
   *
     - Byte 3
     - Revision ID
     - Indicates the revision for the Function Configuration Descriptor. This value is 1
   *
     - Byte 4
     - Flags [7:0]
     - | Bit [7:2] - Reserved. Must be 0.
       | Bit [1] - Consumer/Producer  
       |   0x1: This device consumes this resource  
       |   0x0: This device produces and consumes this resource  
       | Bit [0] - IO Sharing, \_SHR  
       |   0x0 = Exclusive: This function is used exclusively by one device.  
       |   0x1 = Shared: This function is shared by two or more devices.
   *
     - Byte 5
     - Flags [15:8]
     - Reserved. Must be 0.
   *
     - Byte6
     - Pin Configuration Type, \_TYP
     - The pin configuration type (see Pin Configuration Types and Values).
   *
     - Byte 7
     - Pin Configuration Value, \_VAL, bits [7:0]
     - The pin configuration value associated with the pin configuration type (see Pin Configuration Types and Values).
   *
     - Byte 8
     - Pin Configuration Value, \_VAL, bits [15:8]
     - The pin configuration value associated with the pin configuration type (see Pin Configuration Types and Values).
   *
     - Byte 9
     - Pin Configuration Value, \_VAL, bits [23:16]
     - The pin configuration value associated with the pin configuration type (see Pin Configuration Types and Values).
   *
     - Byte 10
     - Pin Configuration Value, \_VAL, bits [31:24]
     - The pin configuration value associated with the pin configuration type (see Pin Configuration Types and Values).
   *
     - Byte 11
     - Pin Table  Offset[7:0]
     - Offset to the start of the pin table (low byte). The offset is relative to the start of this descriptor.
   *
     - Byte 12
     - Pin Table  Offset[15:8]
     - Offset to the start of the pin table (high byte). The offset is relative to the start of this descriptor.
   *
     - Byte 13
     - Resource  Source Index
     - Reserved for future use. This field must be 0.
   *
     - Byte 14
     - Resource  Source Name  Offset[7:0]
     - Offset to the start of the resource source name (low byte). The offset is relative to the start of this descriptor.
   *
     - Byte 15
     - Resource  Source Name  Offset[15:8]
     - Offset to the start of the resource source name (high byte). The offset is relative to the start of this descriptor.
   *
     - Byte 16
     - Vendor Data  Offset[7:0]
     - (low byte) Offset to the start of the Vendor-defined Data (the last byte of the ResourceSource + 1). This value must always be valid to allow for length calculations. In the case where there is no Vendor Data, this offset still must refer to the last byte of the ResourceSource + 1. The offset is relative to the start of this descriptor.
   *
     - Byte 17
     - Vendor Data  Offset[15:8]
     - (high byte) Offset to the start of the Vendor-defined Data (the last byte of the ResourceSource + 1). This value must always be valid to allow for length calculations. In the case where there is no Vendor Data, this offset still must refer to the last byte of the ResourceSource + 1. The offset is relative to the start of this descriptor.
   *
     - Byte 18
     - Vendor Data  Length [7:0]
     - Length of Vendor-defined Data (low-byte).
   *
     - Byte 19
     - Vendor Data  Length [15:8]
     - Length of Vendor-defined Data (high-byte).
   *
     - Byte PinTableOffset[15:0] + 2n (n is the index into the pin table)
     - Pin Number, \_PIN,  bits [7:0]
     - Provider-relative pin number (low byte). Pin numbers are zero-based.
   *
     - Byte PinTableOffset[15:0] + 2n + 1 (n is the index into the pin table)
     - Pin Number, \_PIN,  bits [15:8]
     - Provider-relative pin number (high byte). Pin numbers are zero-based.
   *
     - Byte ResourceSourceNameOff set[15:0]
     - Resource Source (length = L)
     - Name of the pin controller to which this descriptor applies. The name can be a fully-qualified name, a relative name or a name segment that utilizes the namespace search
   *
     - Byte VendorDataOffset[15:0 ]
     - Vendor-defined Data, \_VEN
     - (Optional)  Data specific to the pin controller device supplied by a vendor. This data is provided to the device driver for this pin controller.


.. _pin-group-descriptor:

Pin Group Descriptor
$$$$$$$$$$$$$$$$$$$$$$

.. list-table:: **Pin Group Descriptor Definition**
   :name: pin-group-descriptor-definition
   :class: longtable
   :widths: 30 30 40

   *
     - **Byte Offset**
     - **Field Name**
     - **Description**
   *
     - Byte 0
     - Resource Identifier
     - Value = 0x90, (10010000B) - Type = 1, Large item name = 0x10
   *
     - Byte 1
     - Length [7:0]
     - Variable length, minimum value = 0x0B + L (11 + length of the Resource Label)
   *
     - Byte 2
     - Length [15:8]
     - Value = 0x00
   *
     - Byte 3
     - Revision ID
     - Indicates the revision for the Pin Group Descriptor. This value is 1.
   *
     - Byte 4
     - Flags [7:0]
     - [7:1] Reserved. Must be 0.    Bit [0] - Consumer/Producer  0x1: This device consumes this resource  0x0: This device produces and consumes this resource
   *
     - Byte 5
     - Flags [15:8]
     - Reserved. Must be 0.
   *
     - Byte 6
     - Pin table offset [7:0]
     - Offset to the start of the pin table (low byte). The offset is relative to the start of this descriptor.
   *
     - Byte 7
     - Pin table offset [15:8]
     - Offset to the start of the pin table (high byte). The offset is relative to the start of this descriptor.
   *
     - Byte 8
     - Resource label offset [7:0]
     - Offset to the start of the resource label (low byte). The offset is relative to the start of this descriptor.  The length of the resource label string can be calculated from length L = Vendor data offset - Resource label offset. The length includes the string's terminating  '\0' character.
   *
     - Byte 9
     - Resource label offset [15:8]
     - Offset to the start of the resource label (high byte). The offset is relative to the start of this descriptor.
   *
     - Byte 10
     - Vendor data offset [7:0]
     - (low byte) Offset to the start of the Vendor-defined Data (the last byte of the Resource label offset (high byte) + 1). This value must always be valid to allow for length calculations. In the case where there is no Vendor Data, this offset still must refer to the last byte of the Resource label offset (high byte) + 1. The offset is relative to the start of this descriptor.
   *
     - Byte11
     - Vendor data offset [15:8]
     - (high byte) Offset to the start of the Vendor-defined Data (the last byte of the Pin table offset (high byte) + 1). This value must always be valid to allow for length calculations. In the case where there is no Vendor Data, this offset still must refer to the last byte of the Pin table offset (high byte) + 1. The offset is relative to the start of this descriptor.
   *
     - Byte 12
     - Vendor data length [7:0]
     - Length of Vendor-defined Data (low-byte).
   *
     - Byte 13
     - Vendor data length [15:8]
     - Length of Vendor-defined Data (high-byte).
   *
     - Byte PinTableOffset[15:0] + 2n (n is the index into the pin table)
     - Pin Number, \_PIN [7:0]
     - Provider-relative pin number (low byte). Pin numbers are zero-based.
   *
     - Byte PinTableOffset[15:0] + 2n + 1 (n is the index into the pin table)
     - Pin Number, \_PIN [15:8]
     - Provider-relative pin number (high byte). Pin numbers are zero-based.
   *
     - Byte ResourceLabelOffset[1 5:0]
     - Resource Label (length = L)
     - Label for the resource (string). Can be any non-empty string and is used by resource consumers to refer to this resource by name. Always terminated by '\0'.
   *
     - Byte VendorDataOffset[15:0 ]
     - Vendor-defined Data, \_VEN
     - (Optional)  Data specific to the GPIO controller device supplied by a vendor. This data is provided to the device driver for this GPIO Controller.


.. _pin-group-function-descriptor:

Pin Group Function Descriptor
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

.. list-table:: **Pin Group Function Descriptor Definition**
   :name: pin-group-function-descriptor-definition
   :class: longtable
   :widths: 30 30 40

   *
     - **Byte Offset**
     - **Field Name**
     - **Description**
   *
     - Byte 0
     - Resource Identifier
     - Value = 0x91, (10010001B) - Type = 1, Large item name = 0x11
   *
     - Byte 1
     - Length [7:0]
     - Variable length, minimum value = 0x0E + L1 + L2 (14 + length of the  Resource Source Name string + length of the Resource Source Label string)
   *
     - Byte 2
     - Length [15:8]
     - Variable length, minimum value = 0x00
   *
     - Byte 3
     - Revision ID
     - Indicates the revision for the Pin Function Descriptor. This value is 1
   *
     - Byte 4
     - Flags [7:0]
     - Bit [7:2] - Reserved. Must be 0.    Bit [1] - Consumer/Producer  0x1: This device consumes this resource  0x0: This device produces and consumes this resource    Bit [0] - IO Sharing, \_SHR  0x0 = Exclusive: This function is used exclusively by one device.  0x1 = Shared: This function is shared by two or more devices.
   *
     - Byte 5
     - Flags [15:8]
     - Reserved. Must be 0.
   *
     - Byte 6
     - Function number, \_FUN [7:0]
     - The function number in which the pin is configured. This number is provider-specific.
   *
     - Byte 7
     - Function number, \_FUN [15:8]
     - The function number in which the pin is configured. This number is provider-specific.
   *
     - Byte 8
     - Resource source index
     - Reserved for future use. This field must be 0.
   *
     - Byte 9
     - Resource source name index [7:0]
     - Offset to the start of the resource source name (low byte). The offset is relative to the start of this descriptor.
   *
     - Byte 10
     - Resource source name index [15:8]
     - Offset to the start of the resource source name (high byte). The offset is relative to the start of this descriptor.
   *
     - Byte 11
     - Resource source label offset [7:0]
     - Offset to the start of the Resource source label (low byte). The offset is relative to the start of this descriptor.  The length of the resource source label string can be calculated from length L2 = Vendor data offset - Resource source label offset. The length includes the string's terminating '\0' character.
   *
     - Byte 12
     - Resource source label offset [15:8]
     - Offset to the start of the resource source label (high byte). The offset is relative to the start of this descriptor.
   *
     - Byte 13
     - Vendor data offset [7:0]
     - (low byte) Offset to the start of the Vendor-defined Data (the last byte of the ResourceSource + 1). This value must always be valid to allow for length calculations. In the case where there is no Vendor Data, this offset still must refer to the last byte of the ResourceSource + 1. The offset is relative to the start of this descriptor.
   *
     - Byte 14
     - Vendor data offset [15:8]
     - (high byte) Offset to the start of the Vendor-defined Data (the last byte of the ResourceSource + 1). This value must always be valid to allow for length calculations. In the case where there is no Vendor Data, this offset still must refer to the last byte of the ResourceSource + 1. The offset is relative to the start of this descriptor.
   *
     - Byte 15
     - Vendor data length [7:0]
     - Length of Vendor-defined Data (low-byte).
   *
     - Byte 16
     - Vendor data length [15:8]
     - Length of Vendor-defined Data (high-byte).
   *
     - Byte ResourceSourceNameOff set[15:0]
     - Resource Source (length = L1)
     - Name of the function config provider to which this descriptor applies. The name can be a fully-qualified name, a relative name or a name segment that utilizes the namespace search
   *
     - Byte ResourceSourceLabelOf fset[15:0]
     - Resource Source Label (length = L2)
     - This name refers to the PinGroup resource in the current resource template buffer of the GPIO controller. The PinGroup resource is matched by comparing its ResourceLabel string to this field. Always terminated by '\0'.
   *
     - Byte VendorDataOffset[15:0 ]
     - Vendor-defined Data, \_VEN
     - (Optional)  Data specific to the GPIO controller device supplied by a vendor. This data is provided to the device driver for this GPIO Controller.


.. _pin-group-configuration-descriptor:

Pin Group Configuration Descriptor
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

.. list-table:: **Pin Group Configuration Descriptor Description**
   :name: pin-group-configuration-descriptor-description
   :class: longtable
   :widths: 20 25 60

   *
     - **Byte Offset**
     - **Field Name**
     - **Description**
   *
     - Byte 0
     - Resource Identifier
     - Value = 0x92, (10010001B) - Type = 1, Large item name = 0x12
   *
     - Byte 1
     - Length, bits[7:0]
     - Variable length, minimum value = 0x11 + L1 + L2 (17 + length of the  Resource Source Name string + length of the Resource Source Label string)
   *
     - Byte 2
     - Length, bits[15:8]
     - Variable length, minimum value = 0x00
   *
     - Byte 3
     - Revision ID
     - Indicates the revision for the Function Configuration Descriptor. This value is 1
   *
     - Byte 4
     - Flags [7:0]
     - | Bit [7:2] - Reserved. Must be 0.
       | Bit [1] - Consumer/Producer
       |   0x1: This device consumes this resource
       |   0x0: This device produces and consumes this resource
       | Bit [0] - IO Sharing, \_SHR
       |   0x0 = Exclusive: This function is used exclusively by one device.
       |   0x1 = Shared: This function is shared by two or more devices.
   *
     - Byte 5
     - Flags [15:8]
     - Reserved. Must be 0.
   *
     - Byte6
     - Pin Configuration Type, \_TYP
     - The pin configuration type (see `Pin Group Configuration Types and Values`).
   *
     - Byte 7
     - Pin Configuration Value, \_VAL, bits [7:0]
     - The pin configuration value associated with the pin configuration type (see `Pin-Group-Configuration-Types-and-Values`).
   *
     - Byte 8
     - Pin Configuration Value, \_VAL, bits [15:8]
     - The pin configuration value associated with the pin configuration type (see `Pin-Group-Configuration-Types-and-Values`).
   *
     - Byte 9
     - Pin Configuration Value, \_VAL, bits [23:16]
     - The pin configuration value associated with the pin configuration type (see `Pin-Group-Configuration-Types-and-Values`).
   *
     - Byte 10
     - Pin Configuration Value, \_VAL, bits [31:24]
     - The pin configuration value associated with the pin configuration type (see `Pin-Group-Configuration-Types-and-Values`).
   *
     - Byte 11
     - Resource  Source Index
     - Reserved for future use. This field must be 0.
   *
     - Byte 12
     - Resource  Source Name  Offset[7:0]
     - Offset to the start of the resource source name (low byte). The offset is relative to the start of this descriptor.
   *
     - Byte 13
     - Resource  Source Name  Offset[15:8]
     - Offset to the start of the resource source name (high byte). The offset is relative to the start of this descriptor.
   *
     - Byte 14
     - Resource source label offset (low byte)
     - Offset to the start of the resource source label (low byte). The offset is relative to the start of this descriptor.  The length of the resource source label string can be calculated from length L2 = Vendor data offset - Resource source label offset. The length includes the string's terminating '\0' character.
   *
     - Byte 15
     - Resource source label offset (high byte)
     - Offset to the start of the resource source label (high byte). The offset is relative to the start of this descriptor.
   *
     - Byte 16
     - Vendor Data  Offset[7:0]
     - (low byte) Offset to the start of the Vendor-defined Data (the last byte of the ResourceSource + 1). This value must always be valid to allow for length calculations. In the case where there is no Vendor Data, this offset still must refer to the last byte of the ResourceSource + 1. The offset is relative to the start of this descriptor.
   *
     - Byte 17
     - Vendor Data  Offset[15:8]
     - (high byte) Offset to the start of the Vendor-defined Data (the last byte of the ResourceSource + 1). This value must always be valid to allow for length calculations. In the case where there is no Vendor Data, this offset still must refer to the last byte of the ResourceSource + 1. The offset is relative to the start of this descriptor.
   *
     - Byte 18
     - Vendor Data  Length [7:0]
     - Length of Vendor-defined Data (low-byte).
   *
     - Byte 19
     - Vendor Data  Length [15:8]
     - Length of Vendor-defined Data (high-byte).
   *
     - Byte ResourceSourceNameOff set[15:0]
     - Resource Source (length = L1)
     - Name of the pin controller to which this descriptor applies. The name can be a fully-qualified name, a relative name or a name segment that utilizes the namespace search
   *
     - Byte ResourceSourceLabelOf fset[15:0]
     - Resource Source Label (length = L2)
     - This name refers to the PinGroup resource in current resource template buffer of the GPIO controller. The PinGroup resource is matched by comparing its ResourceLabel string to this field. Always terminated by '\0'.
   *
     - Byte VendorDataOffset[15:0 ]
     - Vendor-defined Data, \_VEN
     - (Optional)  Data specific to the pin controller device supplied by a vendor. This data is provided to the device driver for this pin controller.
