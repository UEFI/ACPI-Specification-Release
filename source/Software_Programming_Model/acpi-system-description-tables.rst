.. _acpi-system-description-tables:

ACPI System Description Tables
-------------------------------

This section specifies the structure of the system description tables:

-  :ref:`generic-address-structure-gas`
-  :ref:`root-system-description-pointer-rsdp`
-  :ref:`system-description-table-header`
-  :ref:`root-system-description-table-rsdt`
-  :ref:`extended-system-description-table-xsdt`
-  :ref:`fixed-acpi-description-table-fadt`
-  :ref:`firmware-acpi-control-structure-facs`
-  :ref:`differentiated-system-description-table-dsdt`
-  :ref:`secondary-system-description-table-ssdt`
-  :ref:`multiple-apic-description-table-madt`
-  :ref:`gic-cpu-interface-gicc-structure`
-  :ref:`smart-battery-table-sbst`
-  :ref:`extended-system-description-table-xsdt`
-  :ref:`embedded-controller-boot-resources-table-ecdt`
-  :ref:`system-locality-information-table-slit`
-  :ref:`system-resource-affinity-table-srat`
-  :ref:`corrected-platform-error-polling-table-cpep`
-  :ref:`maximum-system-characteristics-table-msct`
-  :ref:`acpi-ras-feature-table-rasf`
-  :ref:`memory-power-state-table-mpst`
-  :ref:`platform-memory-topology-table-pmtt`
-  :ref:`boot-graphics-resource-table-bgrt`
-  :ref:`firmware-performance-data-table-fpdt`
-  :ref:`generic-timer-description-table-gtdt`
-  :ref:`nvdimm-firmware-interface-table-nfit`
-  :ref:`heterogeneous-memory-attribute-table-hmat`
-  :ref:`platform-debug-trigger-table-pdtt`
-  :ref:`processor-properties-topology-table-pptt`

All numeric values in ACPI-defined tables, blocks, and structures are
always encoded in little endian format. Signature values are stored as
fixed-length strings.

.. _reserved-bits-and-fields:

Reserved Bits and Fields
#########################

For future expansion, all data items marked as reserved in this
specification have strict meanings. This section lists software
requirements for reserved fields. Notice that the list contains terms
such as ACPI tables and AML code defined later in this section of the
specification.

.. _reserved-bits-and-software-components:

Reserved Bits and Software Components
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

-  OEM implementations of software and AML code return the bit value of
   0 for all reserved bits in ACPI tables or in other software values,
   such as resource descriptors.
-  For all reserved bits in ACPI tables and registers, OSPM
   implementations must:
-  Ignore all reserved bits that are read.
-  Preserve reserved bit values of read/write data items (for example,
   OSPM writes back reserved bit values it reads).
-  Write zeros to reserved bits in write-only data items.

.. _reserved-values-and-software-components:

Reserved Values and Software Components
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

-  OEM implementations of software and AML code return only defined
   values and do not return reserved values.
-  OSPM implementations write only defined values and do not write
   reserved values.

.. _reserved-hardware-bits-and-software-components:

Reserved Hardware Bits and Software Components
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

-  Software ignores all reserved bits read from hardware enable or
   status registers.
-  Software writes zero to all reserved bits in hardware enable
   registers.
-  Software ignores all reserved bits read from hardware control and
   status registers.
-  Software preserves the value of all reserved bits in hardware control
   registers by writing back read values.

.. _ignored-hardware-bits-and-software-components:

Ignored Hardware Bits and Software Components
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

-  Software handles ignored bits in ACPI hardware registers the same way
   it handles reserved bits in these same types of registers.

.. _compatibility:

Compatibility
#######################

All versions of the ACPI tables must maintain backward compatibility. To
accomplish this, modifications of the tables consist of redefinition of
previously reserved fields and values plus appending data to the 1.0
tables. Modifications of the ACPI tables require that the version
numbers of the modified tables be incremented. The length field in the
tables includes all additions and the checksum is maintained for the
entire length of the table.

.. _address-format:

Address Format
########################

Addresses used in the ACPI 1.0 system description tables were expressed
as either system memory or I/O space. This was targeted at the IA-32
environment. Newer architectures require addressing mechanisms beyond
that defined in ACPI 1.0. To support these architectures ACPI must
support 64-bit addressing and it must allow the placement of control
registers in address spaces other than System I/O.

.. _functional-fixed-hardware:

Functional Fixed Hardware
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

ACPI defines the fixed hardware low-level interfaces as a means to
convey to the system OEM the minimum interfaces necessary to achieve a
level of capability and quality for motherboard configuration and system
power management. Additionally, the definition of these interfaces, as
well as others defined in this specification, conveys to OS Vendors
(OSVs) developing ACPI-compatible operating systems, the necessary
interfaces that operating systems must manipulate to provide robust
support for system configuration and power management.

While the definition of low-level hardware interfaces defined by ACPI
1.0 afforded OSPM implementations a certain level of stability, controls
for existing and emerging diverse CPU architectures cannot be
accommodated by this model as they can require a sequence of hardware
manipulations intermixed with native CPU instructions to provide the
ACPI-defined interface function. In this case, an ACPI-defined fixed
hardware interface can be functionally implemented by the CPU
manufacturer through an equivalent combination of both hardware and
software and is defined by ACPI as Functional Fixed Hardware.

In IA-32-based systems, functional fixed hardware can be accommodated in
an OS independent manner by using System Management Mode (SMM) based
system firmware. Unfortunately, the nature of SMM-based code makes this
type of OS independent implementation difficult if not impossible to
debug. As such, this implementation approach is not recommended. In some
cases, Functional Fixed Hardware implementations may require
coordination with other OS components. As such, an OS independent
implementation may not be viable.

OS-specific implementations of functional fixed hardware can be
implemented using technical information supplied by the CPU
manufacturer. The downside of this approach is that functional fixed
hardware support must be developed for each OS. In some cases, the CPU
manufacturer may provide a software component providing this support. In
other cases support for the functional fixed hardware may be developed
directly by the OS vendor.

The hardware register definition was expanded, in ACPI 2.0, to allow
registers to exist in address spaces other than the System I/O address
space. This is accomplished through the specification of an address
space ID in the register definition (see :ref:`generic-address-structure`  for more information). When specifically
directed by the CPU manufacturer, the system firmware may define an
interface as functional fixed hardware by indicating 0x7F (Functional
Fixed Hardware), in the address space ID field for register definitions.
It is emphasized that functional fixed hardware definitions may be
declared in the ACPI system firmware only as indicated by the CPU
Manufacturer for specific interfaces as the use of functional fixed
hardware requires specific coordination with the OS vendor.

Only certain ACPI-defined interfaces may be implemented using functional
fixed hardware and only when the interfaces are common across machine
designs for example, systems sharing a common CPU architecture that does
not support fixed hardware implementation of an ACPI-defined interface.
OEMs are cautioned not to anticipate that functional fixed hardware
support will be provided by OSPM differently on a system-by-system
basis. The use of functional fixed hardware carries with it a reliance
on OS specific software that must be considered. OEMs should consult OS
vendors to ensure that specific functional fixed hardware interfaces are
supported by specific operating systems.

-  FFH is permitted and applicable to both full and HW-reduced ACPI
   implementations.

.. _generic-address-structure:

Generic Address Structure
$$$$$$$$$$$$$$$$$$$$$$$$$$

The Generic Address Structure (GAS) provides the platform with a robust
means to describe register locations. This structure, described below
(:ref:`generic-address-structure-gas` ), is used to
express register addresses within tables defined by ACPI .


.. list-table:: Generic Address Structure (GAS)
   :name: generic-address-structure-gas
   :widths: 15 10 10 65

   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - Address Space ID
      - 1
      - 0
      - The address space where the data structure or register exists. Defined values are::

          0x00 System Memory space
          0x01 System I/O space
          0x02 PCI Configuration space
          0x03 Embedded Controller
          0x04 SMBus
          0x05 SystemCMOS
          0x06 PciBarTarget
          0x07 IPMI
          0x08 General PurposeIO
          0x09 GenericSerialBus
          0x0A Platform Communications Channel (PCC)
          0x0B to 0x7E Reserved
          0x7F Functional Fixed Hardware
          0x80 to 0xBF Reserved
          0xC0 to 0xFF OEM Defined
		  
   - 
      - Register Bit Width
      - 1
      - 1
      - The size in bits of the given register. When addressing a data structure, this field must be zero.
   - 
      - Register Bit Offset
      - 1
      - 2
      - The bit offset of the given register at the given address. When addressing a data structure, this field must be zero.
   - 
      - Access Size
      - 1
      - 3
      - Specifies access size. Unless otherwise defined by the Address Space ID::

          0 Undefined (legacy reasons)
          1 Byte access
          2 Word access
          3 Dword access
          4 QWord access
   - 
      - Address
      - 8
      - 4
      - The 64-bit address of the data structure or register in the given address space (relative to the processor). (See below for specific formats.)


.. list-table:: Address Space Format
   :name: address-space-format
   :widths: 20 80

   * - **Address Space**
     - **Format**
   * - 0-System Memory
     - The 64-bit physical memory address (relative to the processor) of the register. 32-bit platforms must have the high DWORD set to 0.
   * - 1-System I/O
     - The 64-bit I/O address (relative to the processor) of the register. 32-bit platforms must have the high DWORD set to 0.
   * - 2-PCI Configuration Space
     - PCI Configuration space addresses must be confined to devices on PCI Segment Group 0, bus 0. This restriction exists to accommodate access to fixed hardware prior to PCI bus enumeration. The format of addresses are defined as follows::

         Word Location     Description
         Highest Word      Reserved (must be 0)
         ---               PCI Device number on bus 0
         ---               PCI Function number
         Longest Word      Offset in the configuration space header

         For example: Offset 23h of Function 2 on device 7 on bus 0 segment 0 would be represented as: 0x0000000700020023.
   * - 0x7F-Functional Fixed Hardware
     - Use of GAS fields other than Address_Space_ID is specified by the CPU manufacturer. The use of functional fixed hardware carries with it a reliance on OS specific software that must be considered. OEMs should consult OS vendors to ensure that specific functional fixed hardware interfaces are supported by specific operating systems.
   * - 0x0A-PCC
     - 


.. _universally-unique-identifiers-uuids:

Universally Unique Identifiers (UUIDs)
################################################

UUIDs (Universally Unique IDentifiers), also known as GUIDs (Globally
Unique IDentifiers) are 128 bit long values that extremely likely to be
different from all other UUIDs generated until 3400 A.D. UUIDs are used
to distinguish between callers of ASL methods, such as \_DSM and \_OSC.

The format of both the binary and string representations of UUIDs, along
with an algorithm to generate them, is specified in `ISO/IEC 11578:1996 
Information technology - Open Systems Interconnection - Remote
Procedure Call (RPC) <https://www.iso.org/standard/2229.html>`_. 
This can also be found as part of the `DCE 1.1: Remote Procedure Call technical standard 
<https://pubs.opengroup.org/onlinepubs/9629399/toc.pdf>`_, 
and in the `Wikipedia entry for UUIDs <https://en.wikipedia.org/wiki/Universally_unique_identifier>`_. 

.. _root-system-description-pointer-rsdp:

Root System Description Pointer (RSDP)
################################################

During OS initialization, OSPM must obtain the Root System Description
Pointer (RSDP) structure from the platform. When OSPM locates the Root
System Description Pointer (RSDP) structure, it then locates the Root
System Description Table (RSDT) or the Extended Root System Description
Table (XSDT) using the physical system address supplied in the RSDP.

.. _finding-the-rsdp-on-ia-pc-systems:

Finding the RSDP on IA-PC Systems
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

OSPM finds the Root System Description Pointer (RSDP) structure by
searching physical memory ranges on 16-byte boundaries for a valid Root
System Description Pointer structure signature and checksum match as
follows:

-  The first 1 KB of the Extended BIOS Data Area (EBDA). For EISA or MCA
   systems, the EBDA can be found in the two-byte location 40:0Eh on the
   BIOS data area.
-  The BIOS read-only memory space between 0E0000h and 0FFFFFh.

.. _finding-the-rsdp-on-uefi-enabled-systems:

Finding the RSDP on UEFI Enabled Systems
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

In Unified Extensible Firmware Interface (UEFI) enabled systems, a
pointer to the RSDP structure exists within the EFI System Table. The OS
loader is provided a pointer to the EFI System Table at invocation. The
OS loader must retrieve the pointer to the RSDP structure from the EFI
System Table and convey the pointer to OSPM, using an OS dependent data
structure, as part of the hand off of control from the OS loader to the
OS.

The OS loader locates the pointer to the RSDP structure by examining the
EFI Configuration Table within the EFI System Table. EFI Configuration
Table entries consist of Globally Unique Identifier (GUID)/table pointer
pairs. The UEFI specification defines two GUIDs for ACPI; one for ACPI
1.0 and the other for ACPI 2.0 or later specification revisions.

The EFI GUID for a pointer to the ACPI 1.0 specification RSDP structure
is:

-   *eb9d2d30* - *2d88* -11d3- *9a16* -0090273fc14d.

The EFI GUID for a pointer to the ACPI 2.0 or later specification RSDP
structure is:

-  8868e871-e4f1-11d3-bc22-0080c73c8881.

The OS loader for an ACPI-compatible OS will search for an RSDP
structure pointer (:ref:`rsdp-structure` ) using the
current revision GUID first and if it finds one, will use the
corresponding RSDP structure pointer. If the GUID is not found then the
OS loader will search for the RSDP structure pointer using the ACPI 1.0
version GUID.

The OS loader must retrieve the pointer to the RSDP structure from the
EFI System Table before assuming platform control via the EFI
ExitBootServices interface. See the UEFI Specification for more
information.

.. _root-system-description-pointer-rsdp-structure:

Root System Description Pointer (RSDP) Structure
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

The revision number contained within the structure indicates the size of
the table structure.

   .. list-table:: RSDP Structure
      :name: rsdp-structure
      :widths: 15 10 10 65
	  
      - 
         - **Field**
         - **Byte Length**
         - **Byte Offset**
         - **Description**
      - 
         - Signature
         - 8
         - 0
         - "RSD PTR " (Notice that this signature must contain a trailing blank character.)
      - 
         - Checksum
         - 1
         - 8
         - This is the checksum of the fields defined in the ACPI 1.0 specification. This includes only the first 20 bytes of this     table, bytes 0 to 19, including the checksum field. These bytes must sum to zero.
      - 
         - OEMID
         - 6
         - 9
         - An OEM-supplied string that identifies the OEM.
      - 
         - Revision
         - 1
         - 15
         - The revision of this structure. Larger revision numbers are backward compatible to lower revision numbers. The ACPI version 1.0 revision number of this table is zero. The ACPI version 1.0 RSDP Structure only includes the first 20 bytes of this table, bytes 0 to 19. It does not include the Length field and beyond. The current value for this field is 2.
      - 
         - RsdtAddress
         - 4
         - 16
         - 32 bit physical address of the RSDT.
      - 
         - Length\*
         - 4
         - 20
         - The length of the table, in bytes, including the header, starting from offset 0. This field is used to record the size of the entire table. This field is not available in the ACPI version 1.0 RSDP Structure.
      - 
         - XsdtAddress\*
         - 8
         - 24
         - 64 bit physical address of the XSDT.
      - 
         - Extended Checksum\*
         - 1
         - 32
         - This is a checksum of the entire table, including both checksum fields.
      - 
         - *Reserved\**
         - 3
         - 33
         - Reserved field

\* These fields are only valid when the Revision value is 2 or above.


.. _system-description-table-header:

System Description Table Header
#########################################

All system description tables begin with the structure shown in the :ref:`description-header-fields`. The Signature field in this table determines the content of the system description table. Also see the :ref:`DESCRIPTION_HEADER Signatures for tables defined by ACPI <description-header-signatures-for-tables-defined-by-acpi>`. 


   .. list-table:: DESCRIPTION_HEADER Fields
      :name: description-header-fields
      :widths: 15 10 10 65
	  
      - 
         - **Field**
         - **Byte Length**
         - **Byte Offset**
         - **Description**
      - 
         - Signature
         - 4
         - 0
         - The ASCII string representation of the table identifier. Note that if OSPM finds a signature in a table that is not listed in :ref:`description-header-signatures-for-tables-defined-by-ACPI`, then OSPM ignores the entire table (it is not loaded into ACPI namespace); OSPM ignores the table even though the values in the Length and Checksum fields are correct.
      - 
         - Length
         - 4
         - 4
         - The length of the table, in bytes, including the header, starting from offset 0. This field is used to record the size of the entire table.
      - 
         - Revision
         - 1
         - 8
         - The revision of the structure corresponding to the signature field for this table. Larger revision numbers are backward compatible to lower revision numbers with the same signature.
      - 
         - Checksum
         - 1
         - 9
         - The entire table, including the checksum field, must add to zero to be considered valid.
      - 
         - OEMID
         - 6
         - 10
         - An OEM-supplied string that identifies the OEM.
      - 
         - OEM Table ID
         - 8
         - 16
         - An OEM-supplied string that the OEM uses to identify the particular data table. This field is particularly useful when defining a definition block to distinguish definition block functions. The OEM assigns each dissimilar table a new OEM Table ID.
      - 
         - OEM Revision
         - 4
         - 24
         - An OEM-supplied revision number. Larger numbers are assumed to be newer revisions.
      - 
         - Creator ID
         - 4
         - 28
         - Vendor ID of utility that created the table. For tables containing Definition Blocks, this is the ID for the ASL Compiler.
      - 
         - Creator Revision
         - 4
         - 32
         - Revision of utility that created the table. For tables containing Definition Blocks, this is the revision for the ASL Compiler.
			
For OEMs, good design practices will ensure consistency when assigning
OEMID and OEM Table ID fields in any table. The intent of these fields
is to allow for a binary control system that support services can use.
Because many support functions can be automated, it is useful when a
tool can programmatically determine which table release is a compatible
and more recent revision of a prior table on the same OEMID and OEM
Table ID.

:numref:`description-header-signatures-for-tables-defined-by-acpi` and :numref:`description-header-signatures-for-tables-reserved-by-acpi` contain the system description table signatures defined by this specification. These system description tables may be defined by ACPI and documented within this specification, or they may simply be reserved by ACPI and defined by other industry specifications. This allows OS and platform specific tables to be defined and pointed to by the RSDT/XSDT as needed. For tables defined by other industry specifications, the ACPI specification acts as gatekeeper to avoid collisions in table signatures.

Table signatures will be reserved by the ACPI promoters and posted
independently of this specification in ACPI errata and clarification
documents on the ACPI web site. Requests to reserve a 4-byte
alphanumeric table signature should be sent to the email address
info@acpi.info and should include the purpose of the table and reference
URL to a document that describes the table format. Tables defined
outside of the ACPI specification may define data value encodings in
either little endian or big endian format. For the purpose of clarity,
external table definition documents should include the endian-ness of
their data value encodings.

Since reference URLs can change over time and may not always be
up-to-date in this specification, a separate document containing the
latest known reference URLs can be found at "Links to ACPI-Related
Documents" ( *http://uefi.org/acpi* ), which should conspicuously be
placed in the same location as this specification.


   .. list-table:: DESCRIPTION_HEADER Signatures for tables defined by ACPI
      :name: description-header-signatures-for-tables-defined-by-acpi
      :widths: 10 20 70
      
      - 
         - **Signature**
         - **Description**
         - **Reference**
      - 
         - "APIC"
         - Multiple APIC Description Table
         - :ref:`multiple-apic-description-table-madt`
      - 
         - "BERT"
         - Boot Error Record Table
         - 
      - 
         - "BGRT"
         - Boot Graphics Resource Table
         - 
      - 
         - "CPEP"
         - Corrected Platform Error Polling Table
         - See Corrected Platform Error Polling Table (CPEP). 
      - 
         - "DSDT"
         - Differentiated System Description Table
         - See Differentiated System Description Table (DSDT). 
      - 
         - "ECDT"
         - Embedded Controller Boot Resources Table
         - See Embedded Controller Boot Resources Table (ECDT). 
      - 
         - "EINJ"
         - Error Injection Table
         - See Error Injection Table (EINJ). 
      - 
         - "ERST"
         - Error Record Serialization Table
         - See Error Serialization. 
      - 
         - "FACP"
         - Fixed ACPI Description Table (FADT)
         - See Fixed ACPI Description Table (FADT). 
      - 
         - "FACS"
         - Firmware ACPI Control Structure
         - See Firmware ACPI Control Structure (FACS). 
      - 
         - "FPDT"
         - Firmware Performance Data Table
         - See Firmware Performance Data Table (FPDT). 
      - 
         - "GTDT"
         - Generic Timer Description Table
         - See Generic Timer Description Table (GTDT). 
      - 
         - "HEST"
         - Hardware Error Source Table
         - See ACPI Error Source. 
      - 
         - "MSCT"
         - Maximum System Characteristics Table
         - See Maximum System Characteristics Table (MSCT). 
      - 
         - "MPST"
         - Memory Power StateTable
         - See Memory Power State Table (MPST). 
      - 
         - "NFIT"
         - NVDIMM Firmware Interface Table
         - See :ref:`nvdimm-firmware-interface-table-nfit-table`. 
      - 
         - "OEMx"
         - OEM Specific Information Tables
         - OEM Specific tables. All table signatures starting with "OEM" are reserved for OEM use.
      - 
         - "PCCT"
         - Platform Communications Channel Table
         - See Platform Communications Channel Table. 
      - 
         - "PMTT"
         - Platform Memory Topology Table
         - See Memory Topology Table (PMTT). 
      - 
         - "PSDT"
         - Persistent System Description Table
         - See Persistent System Description Table (PSDT). 
      - 
         - "RASF"
         - ACPI RAS FeatureTable
         - See RASF Communication Channel. 
      - 
         - "RSDT"
         - Root System Description Table
         - See Root System Description Table (RSDT).
      - 
         - "SBST"
         - Smart Battery Specification Table
         - See Smart Battery Table (SBST). 
      - 
         - "SDEV"
         - Secure DEVices Table
         - See Secure Devices (SDEV) ACPI Table. 
             
      - 
         - "SLIT"
         - System Locality Distance Information Table
         - See Generic Initiator Affinity Structure. 
      - 
         - "SRAT"
         - System Resource Affinity Table
         - See System Resource Affinity Table (SRAT). 
      - 
         - "SSDT"
         - Secondary System Description Table
         - See Secondary System Description Table (SSDT). 
      - 
         - "XSDT"
         - Extended System Description Table
         - See Extended System Description Table (XSDT). 
		 

   .. list-table:: DESCRIPTION_HEADER Signatures for tables reserved by ACPI
      :name: description-header-signatures-for-tables-reserved-by-acpi
      :widths: 15 85
      
      - 
         - Signature
         - Description and External Reference
      - 
         - "BOOT"
         - Reserved Signature
      - 
         - "CDIT"
         - Component Distance Information Table
            See "Links to ACPI-Related Documents" (
            *http://uefi.org/acpi* ) under the heading "Component
            Distance Information Table"
      - 
         - "CRAT"
         - Component Resource Attribute Table
            See "Links to ACPI-Related Documents" (
            *http://uefi.org/acpi* ) under the heading "Component
            Resource Attribute Table"
      - 
         - "CSRT"
         - Core System Resource Table
            See "Links to ACPI-Related Documents" (
            *http://uefi.org/acpi* ) under the heading "Core System
            Resource Table".
      - 
         - "DBG2"
         - Debug Port Table 2
            Microsoft Debug Port Table 2 Specification
            See "Links to ACPI-Related Documents" (
            *http://uefi.org/acpi* ) under the heading "Debug Port Table
            2".
      - 
         - "DBGP"
         - | Debug Port Table
            | See "Links to ACPI-Related Documents" (
              *http://uefi.org/acpi* ) under the heading "Debug Port
              Table".
      - 
         - "DMAR"
         - | DMA Remapping Table
            | See "Links to ACPI-Related Documents" (
              *http://uefi.org/acpi* ) under the heading "DMA Remapping
              Table".
      - 
         - "DPPT"
         - DMA Protection Policy Table
            See "Links to ACPI-Related Documents" (
            *http://uefi.org/acpi)* under the heading "DMA Protection
            Policy Table".
      - 
         - "DRTM"
         - Dynamic Root of Trust for Measurement Table
            See "Links to ACPI-Related Documents" (
            *http://uefi.org/acpi* ) under the heading "TCG D-RTM
            Architecture Specification".
      - 
         - "ETDT"
         - | Event Timer Description Table (Obsolete)
            | IA-PC Multimedia Timers Specification. This signature has
              been superseded by "HPET" and is now obsolete.
      - 
         - "HPET"
         - | IA-PC High Precision Event Timer Table
            | IA-PC High Precision Event Timer Specification
            | See "Links to ACPI-Related Documents" (
              *http://uefi.org/acpi* ) under the heading "IA-PC High
              Precision Event Timer Table".
      - 
         - "IBFT"
         - | iSCSI Boot Firmware Table
            | See "Links to ACPI-Related Documents" (
              *http://uefi.org/acpi* ) under the heading "iSCSI Boot
              Firmware Table".
      - 
         - "IORT"
         - I/O Remapping Table
            See "Links to ACPI-Related Documents" (http://uefi.org/acpi)
            under the heading "I/O Remapping Table"
      - 
         - "IVRS"
         - | I/O Virtualization Reporting Structure
            | See "Links to ACPI-Related Documents" (
              *http://uefi.org/acpi* ) under the heading "I/O
              Virtualization Reporting Structure".
      - 
         - "LPIT"
         - Low Power Idle Table
            See "Links to ACPI-Related Documents" (
            *http://uefi.org/acpi* ) under the heading "Low Power Idle
            Table".
      - 
         - "MCFG"
         - | PCI Express memory mapped configuration space base address
              Description Table
            | PCI Firmware Specification, Revision 3.0
            | See "Links to ACPI-Related Documents" (
              *http://uefi.org/acpi* ) under the heading "PCI Sig".
      - 
         - "MCHI"
         - | Management Controller Host Interface Table
            | DSP0256 Management Component Transport Protocol (MCTP)
              Host Interface Specification
            | See"Links to ACPI-Related Documents" (
              *http://uefi.org/acpi* ) under the heading "Management
              Controller Host Interface Table".
      - 
         - "MSDM"
         - Microsoft Data Management Table
            See: Microsoft Data Management Table Specification
            See "Links to ACPI-Related Documents" (
            *http://uefi.org/acpi* ) under the heading "Microsoft Data
            Management Table".
      - 
         - "SDEI"
         - Software Delegated Exceptions Interface
            See "Links to ACPI-Related Documents" (
            *http://uefi.org/acpi* ) under the heading "Software
            Delegated Exceptions Interface."
      - 
         - "SLIC"
         - Microsoft Software Licensing Table Specification
            See "Links to ACPI-Related Documents" (
            *http://uefi.org/acpi* ) under the heading "Microsoft
            Software Licensing Table Specification".
      - 
         - "SPCR"
         - | Serial Port Console Redirection Table
            | Microsoft Serial Port Console Redirection Table
            | See "Links to ACPI-Related Documents" (
              *http://uefi.org/acpi* ) under the heading "Serial Port
              Console Redirection Table".
      - 
         - "SPMI"
         - Server Platform Management Interface Table
            See "Links to ACPI-Related Documents" (
            *http://uefi.org/acpi* ) under the heading "Server Platform
            Management Interface Table".
      - 
         - "STAO"
         - \_STA Override Table
            See "Links to ACPI-Related Documents" (
            *http://uefi.org/acpi* ) under the heading "_STA Override
            Table".
      - 
         - "TCPA"
         - | Trusted Computing Platform Alliance Capabilities Table
            | TCPA PC Specific Implementation Specification
            | See "Links to ACPI-Related Documents" (
              *http://uefi.org/acpi* ) under the heading "Trusted
              Computing Platform Alliance Capabilities Table".
      - 
         - TPM2
         - Trusted Platform Module 2 Table
            See: Trusted Platform Module 2 Table Specification
            See "Links to ACPI-Related Documents" (
            *http://uefi.org/acpi* ) under the heading "Trusted Platform
            Module 2 Table".
      - 
         - "UEFI"
         - | UEFI ACPI Data Table
            | UEFI Specification
            | See "Links to ACPI-Related Documents" (
              *http://uefi.org/acpi* ) under the heading "Unified
              Extensible Firmware Interface Specifications".
      - 
         - "WAET"
         - | Windows ACPI Emulated Devices Table
            | See "Links to ACPI-Related Documents" (
              *http://uefi.org/acpi* ) under the heading "Windows ACPI
              Emulated Devices Table".
      - 
         - "WDAT"
         - | Watch Dog Action Table
            | Requirements for Hardware Watchdog Timers Supported by
              Windows - Design Specification
            | See "Links to ACPI-Related Documents" (
              *http://uefi.org/acpi* ) under the heading "Watchdog
              Action Table".
      - 
         - "WDRT"
         - | Watchdog Resource Table
            | Watchdog Timer Hardware Requirements for Windows Server
              2003
            | See "Links to ACPI-Related Documents" (
              *http://uefi.org/acpi* ) under the heading "Watchdog Timer
              Resource Table (WDRT)".
      - 
         - "WPBT"
         - Windows Platform Binary Table
            See "Links to ACPI-Related Documents" (
            *http://uefi.org/acpi* ) under the heading "Windows Platform
            Binary Table".
      - 
         - "WSMT"
         - See "Links to ACPI-Related Documents" (
            *http://uefi.org/acpi* ) under the heading "Windows SMM
            Security Mitigation Table (WSMT)."
      - 
         - "XENV"
         - Xen Project Table
            See "Links to ACPI-Related Documents" (
            *http://uefi.org/acpi* ) under the heading "Xen Project
            Table".


.. _root-system-description-table-rsdt:

Root System Description Table (RSDT)
##############################################

OSPM locates that Root System Description Table by following the pointer
in the RSDP structure. The RSDT, shown in :ref:`root-system-description-table-fields-rsdt` ,
starts with the signature 'RSDT' followed by an array of physical
pointers to other system description tables that provide various
information on other standards defined on the current system. OSPM
examines each table for a known signature. Based on the signature, OSPM
can then interpret the implementation-specific data within the table.

Platforms provide the RSDT to enable compatibility with ACPI 1.0
operating systems. The XSDT, described in the next section, supersedes
RSDT functionality.

   .. list-table:: Root System Description Table Fields (RSDT)
      :name: root-system-description-table-fields-rsdt
      :widths: 15 10 10 65
      
      - 
         - **Field**
         - **Byte Length**
         - **Byte Offset**
         - **Description**
      - 
         -  Signature
         - 4
         - 0
         - 'RSDT' Signature for the Root System Description Table.
      - 
         -  Length
         - 4
         - 4
         - Length, in bytes, of the entire RSDT. The length implies the number of Entry fields (n) at the end of the table.
      - 
         -  Revision
         - 1
         - 8
         - 1
      - 
         -  Checksum
         - 1
         - 9
         - Entire table must sum to zero.
      - 
         -  OEMID
         - 6
         - 10
         - OEM ID
      - 
         -  OEM Table ID
         - 8
         - 16
         - For the RSDT, the table ID is the manufacture model ID. This field must match the OEM Table ID in the FADT.
      - 
         -  OEM Revision
         - 4
         - 24
         - OEM revision of RSDT table for supplied OEM Table ID.
      - 
         -  Creator ID
         - 4
         - 28
         - Vendor ID of utility that created the table. For tables containing Definition Blocks, this is the ID for the ASL Compiler.
      - 
         -  Creator Revision
         - 4
         - 32
         - Revision of utility that created the table. For tables containing Definition Blocks, this is the revision for the ASL Compiler.
      - 
         - Entry
         - 4*n
         - 36
         - An array of 32-bit physical addresses that point to other DESCRIPTION_HEADERs. OSPM assumes at least the   DESCRIPTION_HEADER is addressable, and then can further address the table based upon its Length field.


.. _extended-system-description-table-xsdt:

Extended System Description Table (XSDT)
##################################################

The XSDT provides identical functionality to the RSDT but accommodates
physical addresses of DESCRIPTION HEADERs that are larger than 32 bits.
Notice that both the XSDT and the RSDT can be pointed to by the RSDP
structure. An ACPI-compatible OS must use the XSDT if present.


   .. list-table:: Extended System Description Table Fields (XSDT)
      :name: extended-system-description-table-fields-xsdt   
      :widths: 15 10 10 65
      
      - 
         - **Field**
         - **Byte Length**
         - **Byte Offset**
         - **Description**
      - 
         -  Signature
         - 4
         - 0
         - 'XSDT'. Signature for the Extended System Description Table.
      - 
         -  Length
         - 4
         - 4
         - Length, in bytes, of the entire table. The length implies the number of Entry fields (n) at the end of the table.
      - 
         -  Revision
         - 1
         - 8
         - 1
      - 
         -  Checksum
         - 1
         - 9
         - Entire table must sum to zero.
      - 
         -  OEMID
         - 6
         - 10
         - OEM ID
      - 
         -  OEM Table ID
         - 8
         - 16
         - For the XSDT, the table ID is the manufacture model ID. This field must match the OEM Table ID in the FADT.
      - 
         -  OEM Revision
         - 4
         - 24
         - OEM revision of XSDT table for supplied OEM Table ID.
      - 
         -  Creator ID
         - 4
         - 28
         - Vendor ID of utility that created the table. For tables containing Definition Blocks, this is the ID for the ASL Compiler.
      - 
         -  Creator Revision
         - 4
         - 32
         - Revision of utility that created the table. For tables containing Definition Blocks, this is the revision for the ASL Compiler.
      - 
         - Entry
         - 8*n
         - 36
         - An array of 64-bit physical addresses that point to other DESCRIPTION_HEADERs. OSPM assumes at least the DESCRIPTION_HEADER is addressable, and then can further address the table based upon its Length field.
			


.. _fixed-acpi-description-table-fadt:

Fixed ACPI Description Table (FADT)
#############################################

The Fixed ACPI Description Table (FADT) defines various fixed hardware
ACPI information vital to an ACPI-compatible OS, such as the base
address for the following hardware registers blocks: PM1a_EVT_BLK,
PM1b_EVT_BLK, PM1a_CNT_BLK, PM1b_CNT_BLK, PM2_CNT_BLK, PM_TMR_BLK,
GPE0_BLK, and GPE1_BLK.

The FADT also has a pointer to the DSDT that contains the Differentiated
Definition Block, which in turn provides variable information to an
ACPI-compatible OS concerning the base system design.

All fields in the FADT that provide hardware addresses provide
processor-relative physical addresses.

.. Note:: If the HW_REDUCED_ACPI flag in the table is set, OSPM will ignore
   fields related to the ACPI HW register interface: Fields at offsets
   46 through 108 and 148 through 232, as well as FADT Flag bits 1, 2,
   3,7,8,13, 14, 16, and 17).
   
.. Note:: In all cases where the FADT contains a 32-bit field and a
   corresponding 64-bit field the 64-bit field should always be
   preferred by the OSPM if the 64-bit field contains a non-zero value
   which can be used by the OSPM. In this case, the 32-bit field must be
   ignored regardless of whether or not it is zero, and whether or not
   it is the same value as the 64-bit field. The 32-bit field should
   only be used if the corresponding 64-bit field contains a zero value,
   or if the 64-bit value can not be used by the OSPM subject to e.g.
   CPU addressing limitations.

.. list-table:: FADT Format
   :name: fadt-format
   :widths: 15 10 10 65
      
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - Header
      - 
      - 
      - 
   - 
      -  Signature
      - 4
      - 0
      - 'FACP'. Signature for the Fixed ACPI Description Table. (This signature predates ACPI 1.0, explaining the mismatch with this table's name.)
   - 
      -  Length
      - 4
      - 4
      - Length, in bytes, of the entire FADT.
   - 
      - FADT Major Version
      - 1
      - 8
      - | 6   
        | Major Version of this FADT structure, in "Major.Minor" form, where 'Minor' is the value in the Minor Version Field (Byte offset 131 in this table)
   - 
      -  Checksum
      - 1
      - 9
      - Entire table must sum to zero.
   - 
      - OEMID
      - 6
      - 10
      - OEM ID
   - 
      - OEM Table ID
      - 8
      - 16
      - For the FADT, the table ID is the manufacture model ID. This field must match the OEM Table ID in the RSDT.
   - 
      - OEM Revision
      - 4
      - 24
      - OEM revision of FADT for supplied OEM Table ID.
   - 
      -  reator ID
      - 4
      - 28
      - Vendor ID of utility that created the table. For tables containing Definition Blocks, this is the ID for the ASL Compiler.
   - 
      -  Creator Revision
      - 4
      - 32
      - Revision of utility that created the table. For tables containing Definition Blocks, this is the revision for the ASL Compiler.
   - 
      - FIRMWARE_CTRL
      - 4
      - 36
      - Physical memory address of the FACS, where OSPM and Firmware exchange control information. See :ref:`firmware-acpi-control-structure-facs` for more information about the FACS. If the X_FIRMWARE_CTRL field contains a non zero value which can be used by the OSPM, then this field must be ignored by the OSPM. If the HARDWARE_REDUCED_ACPI flag is set, and both this field and the X_FIRMWARE_CTRL field are zero, there is no FACS available.
   - 
      - DSDT
      - 4
      - 40
      - Physical memory address of the DSDT. If the X_DSDT field contains a non-zero value which can be used by the OSPM, then this field must be ignored by the OSPM.
   - 
      -  *Reserved*
      - 1
      - 44
      - ACPI 1.0 defined this offset as a field named INT_MODEL, which was eliminated in ACPI 2.0. Platforms should set this field to zero but field values of one are also allowed to maintain compatibility with ACPI 1.0.
   - 
      - Preferred_PM_Profile
      - 1
      - 45
      - | This field is set by the OEM to convey the preferred power management profile to OSPM. OSPM can use this field to set default power management policy parameters during OS installation. Field Values:
        |  0 Unspecified
        |  1 Desktop
        |  2 Mobile
        |  3 Workstation
        |  4 Enterprise Server
        |  5 SOHO Server
        |  6 Appliance PC
        |  7 Performance Server
        |  8) Tablet      
        |  >8 Reserved
   - 
      - SCI_INT
      - 2
      - 46
      - System vector the SCI interrupt is wired to in 8259 mode. On systems that do not contain the 8259, this field contains the Global System interrupt number of the SCI interrupt. OSPM is required to treat the ACPI SCI interrupt as a sharable, level, active low interrupt.
   - 
      - SMI_CMD
      - 4
      - 48
      - System port address of the SMI Command Port. During ACPI OS initialization, OSPM can determine that the ACPI hardware registers are owned by SMI (by way of the SCI_EN bit), in which case the ACPI OS issues the ACPI_ENABLE command to the SMI_CMD port. The SCI_EN bit effectively tracks the ownership of the ACPI hardware registers. OSPM issues commands to the SMI_CMD port synchronously from the boot processor. This field is reserved and must be zero on system that does not support System Management mode.
   - 
      - ACPI_ENABLE
      - 1
      - 52
      - The value to write to SMI_CMD to disable SMI ownership of the ACPI hardware registers. The last action SMI does to relinquish ownership is to set the SCI_EN bit. During the OS initialization process, OSPM will synchronously wait for the ntransfer of SMI ownership to complete, so the ACPI system releases SMI ownership as quickly as possible. This field is reserved and must be zero on systems that do not support Legacy Mode.
   - 
      - ACPI_DISABLE
      - 1
      - 53
      - The value to write to SMI_CMD to re-enable SMI ownership of the ACPI hardware registers. This can only be done when ownership was originally acquired from SMI by OSPM using ACPI_ENABLE. An OS can hand ownership back to SMI by relinquishing use to the ACPI hardware registers, masking off all SCI interrupts, clearing the SCI_EN bit and then writing ACPI_DISABLE to the SMI_CMD port from the boot processor. This field is reserved and must be zero on systems that do not support Legacy Mode.
   - 
      - S4BIOS_REQ
      - 1
      - 54
      - The value to write to SMI_CMD to enter the S4BIOS state. The S4BIOS state provides an alternate way to enter the S4 state where the firmware saves and restores the memory context. A value of zero in S4BIOS_F indicates S4BIOS_REQ is not supported. (See :ref:`firmware-acpi-control-structure-facs`)
   - 
      - PSTATE_CNT
      - 1
      - 55
      - If non-zero, this field contains the value OSPM writes to the SMI_CMD register to assume processor performance state control responsibility.
   - 
      - PM1a_EVT_BLK
      - 4
      - 56
      - System port address of the PM1a Event Register Block. See :ref:`pm1-event-grouping` for a hardware description layout of this register block. This is a required field. If the X_PM1a_CNT_BLK field contains a non zero value which can be used by the OSPM, then this field must be ignored by the OSPM.
   - 
      - PM1b_EVT_BLK
      - 4
      - 60
      - System port address of the PM1b Event Register Block. See :ref:`pm1-event-grouping` for a hardware description layout of this register block. This field is optional; if this register block is not supported, this field contains zero. If the X_PM1b_EVT_BLK field contains a non zero value which can be used by the OSPM, then this field must be ignored by the OSPM.
   - 
      - PM1a_CNT_BLK
      - 4
      - 64
      - System port address of the PM1a Control Register Block. See :ref:`pm1-event-grouping` for a hardware description layout of this register block. This is a required field. If the X_PM1a_CNT_BLK field contains a non zero value which can be used by the OSPM, then this field must be ignored by the OSPM.
   - 
      - PM1b_CNT_BLK
      - 4
      - 68
      - System port address of the PM1b Control Register Block. See :ref:`pm1-event-grouping` for a hardware description layout of this register block. This field is optional; if this register block is not supported, this field contains zero. If the X_PM1b_CNT_BLK field contains a non zero value which can be used by the OSPM, then this field must be ignored by the OSPM.
   - 
      - PM2_CNT_BLK
      - 4
      - 72
      - System port address of the PM2 Control Register Block. See :ref:`pm2-control-register` for a hardware description layout of this register block. This field is optional; if this register block is not supported, this field contains zero. If the X_PM2_CNT_BLK field contains a non zero value which can be used by the OSPM, then this field must be ignored by the OSPM.
   - 
      - PM_TMR_BLK
      - 4
      - 76
      - System port address of the Power Management Timer Control Register Block. See the :ref:`power-management-timer-pm-tmr` for a hardware description layout of this register block. This is an optional field; if this register block is not supported, this field contains zero. If the X_PM2_CNT_BLK field contains a non-zero value which can be used by the OSPM, then this field must be ignored by the OSPM.
   - 
      - GPE0_BLK
      - 4
      - 80
      - System port address of General-Purpose Event 0 Register Block. See :ref:`general-purpose-event-register-blocks` for more information. If this register block is not supported, this field contains zero. If the X_GPE0_BLK field contains a nonzero value which can be used by the OSPM, then this field must be ignored by the OSPM.
   - 
      - GPE1_BLK
      - 4
      - 84
      - System port address of General-Purpose Event 1 Register Block. See :ref:`general-purpose-event-register-blocks` for more information. This is an optional field; if this register block is not supported, this field contains zero. If the X_GPE1_BLK field contains a nonzero value which can be used by the OSPM, then this field must be ignored by the OSPM.
   - 
      - PM1_EVT_LEN
      - 1
      - 88
      - Number of bytes decoded by PM1a_EVT_BLK and, if supported, PM1b\_ EVT_BLK. This value is >= 4.
   - 
      - PM1_CNT_LEN
      - 1
      - 89
      - Number of bytes decoded by PM1a_CNT_BLK and, if supported, PM1b_CNT_BLK. This value is >= 2.
   - 
      - PM2_CNT_LEN
      - 1
      - 90
      - Number of bytes decoded by PM2_CNT_BLK. Support for the PM2 register block is optional. If supported, this value is >= 1. If not supported, this field contains zero.
   - 
      - PM_TMR_LEN
      - 1
      - 91
      - Number of bytes decoded by PM_TMR_BLK. If the PM Timer is supported, this field's value must be 4. If not supported, this field contains zero.
   - 
      - GPE0_BLK_LEN
      - 1
      - 92
      - Number of bytes decoded by GPE0_BLK. The value is a non-negative multiple of 2.
   - 
      - GPE1_BLK_LEN
      - 1
      - 93
      - Number of bytes decoded by GPE1_BLK. The value is a non-negative multiple of 2.
   - 
      - GPE1_BASE
      - 1
      - 94
      - Offset within the ACPI general-purpose event model where GPE1 based events start.
   - 
      - CST_CNT
      - 1
      - 95
      - If non-zero, this field contains the value OSPM writes to the SMI_CMD register to indicate OS support for the \_CST object and C States Changed notification.
   - 
      - P_LVL2_LAT
      - 2
      - 96
      - The worst-case hardware latency, in microseconds, to enter
        and exit a C2 state. A value > 100 indicates the system does
        not support a C2 state.
   - 
      - P_LVL3_LAT
      - 2
      - 98
      - The worst-case hardware latency, in microseconds, to enter
        and exit a C3 state. A value > 1000 indicates the system
        does not support a C3 state.
   - 
      - FLUSH_SIZE
      - 2
      - 100
      - If WBINVD=0, the value of this field is the number of flush
        strides that need to be read (using cacheable addresses) to
        completely flush dirty lines from any processor's memory
        caches. Notice that the value in FLUSH_STRIDE is typically
        the smallest cache line width on any of the processor's
        caches (for more information, see the FLUSH_STRIDE field
        definition). If the system does not support a method for
        flushing the processor's caches, then FLUSH_SIZE and WBINVD
        are set to zero. Notice that this method of flushing the
        processor caches has limitations, and WBINVD=1 is the
        preferred way to flush the processors caches. This value is
        typically at least 2 times the cache size. The maximum
        allowed value for FLUSH_SIZE multiplied by FLUSH_STRIDE is 2
        MB for a typical maximum supported cache size of 1 MB.
        Larger cache sizes are supported using WBINVD=1.
        This value is ignored if WBINVD=1.
        This field is maintained for ACPI 1.0 processor
        compatibility on existing systems. Processors in new
        ACPI-compatible systems are required to support the WBINVD
        function and indicate this to OSPM by setting the WBINVD
        field = 1.
   - 
      - FLUSH_STRIDE
      - 2
      - 102
      - If WBINVD=0, the value of this field is the cache line width,
        in bytes, of the processor's memory caches. This value is
        typically the smallest cache line width on any of the
        processor's caches. For more information, see the
        description of the FLUSH_SIZE field.
        This value is ignored if WBINVD=1.
        This field is maintained for ACPI 1.0 processor
        compatibility on existing systems. Processors in new
        ACPI-compatible systems are required to support the WBINVD
        function and indicate this to OSPM by setting the WBINVD
        field = 1.
   - 
      - DUTY_OFFSET
      - 1
      - 104
      - The zero-based index of where the processor's duty cycle
        setting is within the processor's P_CNT register.
   - 
      - DUTY_WIDTH
      - 1
      - 105
      - The bit width of the processor's duty cycle setting value in
        the P_CNT register. Each processor's duty cycle setting
        allows the software to select a nominal processor frequency
        below its absolute frequency as defined by:
        THTL_EN = 1
        BF \* DC/(2DUTY_WIDTH)
        Where:
        BF-Base frequency
        DC-Duty cycle setting
        When THTL_EN is 0, the processor runs at its absolute BF. A
        DUTY_WIDTH value of 0 indicates that processor duty cycle is
        not supported and the processor continuously runs at its
        base frequency.
   - 
      - DAY_ALRM
      - 1
      - 106
      - The RTC CMOS RAM index to the day-of-month alarm value. If
        this field contains a zero, then the RTC day of the month
        alarm feature is not supported. If this field has a non-zero
        value, then this field contains an index into RTC RAM space
        that OSPM can use to program the day of the month alarm. See
        :ref:`real-time-clock-alarm` for a description of how this hardware works.
   - 
      - MON_ALRM
      - 1
      - 107
      - The RTC CMOS RAM index to the month of year alarm value. If
        this field contains a zero, then the RTC month of the year
        alarm feature is not supported. If this field has a non-zero
        value, then this field contains an index into RTC RAM space
        that OSPM can use to program the month of the year alarm. If
        this feature is supported, then the DAY_ALRM feature must be
        supported also.
   - 
      - CENTURY
      - 1
      - 108
      - The RTC CMOS RAM index to the century of data value (hundred
        and thousand year decimals). If this field contains a zero,
        then the RTC centenary feature is not supported. If this
        field has a non-zero value, then this field contains an
        index into RTC RAM space that OSPM can use to program the
        centenary field.
   - 
      - IAPC_BOOT_ARCH
      - 2
      - 109
      - IA-PC Boot Architecture Flags. See :ref:`arm-boot-architecture-flags` for a description of this field. 
   - 
      -  *Reserved*
      - 1
      - 111
      - Must be 0.
   - 
      - Flags
      - 4
      - 112
      - Fixed feature flags. See the :ref:`fixed-acpi-description-table-fixed-feature-flags` for a description of this field.
   - 
      - RESET_REG
      - 12
      - 116
      - The address of the reset register represented in Generic
        Address Structure format 
        (See :ref:`reset-register` for a description of the reset mechanism.)
        Note: Only System I/O space, System Memory space and PCI
        Configuration space (bus #0) are valid for values for
        Address_Space_ID. Also, Register_Bit_Width must be 8 and
        Register_Bit_Offset must be 0.
   - 
      - RESET_VALUE
      - 1
      - 128
      - Indicates the value to write to the RESET_REG port to reset
        the system. (See :ref:`reset-register` for a description of the reset mechanism.)
   - 
      - ARM_BOOT_ARCH
      - 2
      - 129
      - ARM Boot Architecture Flags. See the :ref:`arm-boot-architecture-flags` for a description of this field.
   - 
      -  *FADT Minor Version*
      - 1
      - 131
      - 3
        Minor Version of this FADT structure, in "Major.Minor" form,
        where 'Major' is the value in the Major Version Field (Byte
        offset 8 in this table).
   - 
      - X_FIRMWARE_CTRL
      - 8
      - 132
      - Extended physical address of the FACS. If this field contains
        a nonzero value which can be used by the OSPM, then the
        FIRMWARE_CTRL field must be ignored by the OSPM. If the
        HARDWARE_REDUCED_ACPI flag is set, and both this field and
        the FIRMWARE_CTRL field are zero, there is no FACS
        available.
   - 
      - X_DSDT
      - 8
      - 140
      - Extended physical address of the DSDT. If this field contains
        a nonzero value which can be used by the OSPM, then the DSDT
        field must be ignored by the OSPM.
   - 
      - X_PM1a_EVT_BLK
      - 12
      - 148
      - Extended address of the PM1a Event Register Block,
        represented in Generic Address Structure format. See :ref:`pm1-event-grouping` for a hardware description layout of
        this register block. This is a required field. If this field
        contains a nonzero value which can be used by the OSPM, then
        the PM1a_EVT_BLK field must be ignored by the OSPM.
   - 
      - X_PM1b_EVT_BLK
      - 12
      - 160
      - Extended address of the PM1b Event Register Block,
        represented in Generic Address Structure format. See :ref:`pm1-event-grouping` for a hardware description layout of
        this register block. This field is optional; if this
        register block is not supported, this field contains zero.
        If this field contains a nonzero value which can be used by
        the OSPM, then the PM1b_EVT_BLK field must be ignored by the
        OSPM.
   - 
      - X_PM1a_CNT_BLK
      - 12
      - 172
      - Extended address of the PM1a Control Register Block,
        represented in Generic Address Structure format. See :ref:`pm1-control-grouping` for a hardware description layout of
        this register block. This is a required field. If this field
        contains a nonzero value which can be used by the OSPM, then
        the PM1a_CNT_BLK field must be ignored by the OSPM.
   - 
      - X_PM1b_CNT_BLK
      - 12
      - 184
      - Extended address of the PM1b Control Register Block,
        represented in Generic Address Structure format. See :ref:`pm1-control-grouping` for a hardware description layout of
        this register block. This field is optional; if this
        register block is not supported, this field contains zero.
        If this field contains a nonzero value which can be used by
        the OSPM, then the PM1b_CNT_BLK field must be ignored by the
        OSPM.
   - 
      - X_PM2_CNT_BLK
      - 12
      - 196
      - Extended address of the PM2 Control Register Block,
        represented in Generic Address Structure format. See 
        PM2 Control (PM2_CNT) for a hardware description layout
        of this register block. This field is optional; if this
        register block is not supported, this field contains zero.
        If this field contains a nonzero value which can be used by
        the OSPM, then the PM2_CNT_BLK field must be ignored by the
        OSPM.
   - 
      - X_PM_TMR_BLK
      - 12
      - 208
      - Extended address of the Power Management Timer Control
        Register Block, represented in Generic Address Structure
        format. See :ref:`power-management-timer-pm-tmr` for a hardware
        description layout of this register block. This field is
        optional; if this register block is not supported, this
        field contains zero. If this field contains a nonzero value
        which can be used by the OSPM, then the PM_TMR_BLK field
        must be ignored by the OSPM.
   - 
      - X_GPE0_BLK
      - 12
      - 220
      - Extended address of the General-Purpose Event 0 Register
        Block, represented in Generic Address Structure format. See
        :ref:`general-purpose-event-register-blocks` for more information. This is an optional
        field; if this register block is not supported, this field
        contains zero. If this field contains a nonzero value which
        can be used by the OSPM, then the GPE0_BLK field must be
        ignored by the OSPM.ns a non-zero value then this field must
        be zero.
   - 
      - X_GPE1_BLK
      - 12
      - 232
      - Extended address of the General-Purpose Event 1 Register
        Block, represented in Generic Address Structure format. See
        :ref:`general-purpose-event-register-blocks` for more information. This is an optional
        field; if this register block is not supported, this field
        contains zero. If this field contains a nonzero value which
        can be used by the OSPM, then the GPE1_BLK field must be
        ignored by the OSPM.
   - 
      - SLEEP_CONTROL_REG
      - 12
      - 244
      - The address of the Sleep register, represented in Generic
        Address Structure format (see :ref:`sleep-control-and-status-registers` 
        for a description of the sleep mechanism).
        Note: Only System I/O space, System Memory space and PCI
        Configuration space (bus #0) are valid for values for
        Address_Space_ID. Also, Register_Bit_Width must be 8 and
        Register_Bit_Offset must be 0.
   - 
      - SLEEP_STATUS_REG         
      - 12
      - 256
      - The address of the Sleep status register, represented in
        Generic Address Structure format (see :ref:`sleep-control-and-status-registers`
        for a description of the sleep mechanism).
        Note: Only System I/O space, System Memory space and PCI
        Configuration space (bus #0) are valid for values for
        Address_Space_ID. Also, Register_Bit_Width must be 8 and
        Register_Bit_Offset must be 0.
   - 
      - Hypervisor Vendor Identity
      - 8
      - 268
      - 64-bit identifier of hypervisor vendor. All bytes in this
        field are considered part of the vendor identity.
        These identifiers are defined independently by the vendors
        themselves, usually following the name of the hypervisor
        product.
        Version information should NOT be included in this field -
        this shall simply denote the vendor's name or identifier.
        Version information can be communicated through a
        supplemental vendor-specific hypervisor API.
        Firmware implementers would place zero bytes into this
        field, denoting that no hypervisor is present in the actual
        firmware.

.. Note:: [Hypervisor Vendor Identity ] A firmware implementer would place
          zero bytes into this field, denoting that no hypervisor is present
          in the actual firmware.
		  
.. Note:: [Hypervisor Vendor Identity ] A hypervisor vendor that presents
          ACPI tables of its own construction to a guest (for 'virtual'
          firmware or its 'virtual' platform), would provide its identity in
          this field.
		  
.. Note:: [Hypervisor Vendor Identity ] If a guest operating system is aware
          of this field it can consult it and act on the result, based on
          whether it recognized the vendor and knows how to use the API that
          is defined by the vendor.


.. list-table:: Fixed ACPI Description Table Fixed Feature Flags
   :name: fixed-acpi-description-table-fixed-feature-flags
   :widths: 15 10 10 65

   - 
      - **FACP - Flag**
      - **Bit Length**
      - **Bit Offset**
      - **Description**
   - 
      - WBINVD
      - 1
      - 0
      - Processor properly implements a functional equivalent to the
        WBINVD IA-32 instruction.
        If set, signifies that the WBINVD instruction correctly
        flushes the processor caches, maintains memory coherency,
        and upon completion of the instruction, all caches for the
        current processor contain no cached data other than what
        OSPM references and allows to be cached. If this flag is not
        set, the ACPI OS is responsible for disabling all ACPI
        features that need this function. This field is maintained
        for ACPI 1.0 processor compatibility on existing systems.
        Processors in new ACPI-compatible systems are required to
        support this function and indicate this to OSPM by setting
        this field.
   - 
      - WBINVD_FLUSH
      - 1
      - 1
      - If set, indicates that the hardware flushes all caches on the
        WBINVD instruction and maintains memory coherency, but does
        not guarantee the caches are invalidated. This provides the
        complete semantics of the WBINVD instruction, and provides
        enough to support the system sleeping states. If neither of
        the WBINVD flags is set, the system will require FLUSH_SIZE
        and FLUSH_STRIDE to support sleeping states. If the FLUSH
        parameters are also not supported, the machine cannot
        support sleeping states S1, S2, or S3.
   - 
      - PROC_C1
      - 1
      - 2
      - A one indicates that the C1 power state is supported on all
        processors.
   - 
      - P_LVL2_UP
      - 1
      - 3
      - A zero indicates that the C2 power state is configured to
        only work on a uniprocessor (UP) system. A one indicates
        that the C2 power state is configured to work on a UP or
        multiprocessor (MP) system.
   - 
      - PWR_BUTTON
      - 1
      - 4
      - A zero indicates the power button is handled as a fixed
        feature programming model; a one indicates the power button
        is handled as a control method device. If the system does
        not have a power button, this value would be "1" and no
        power button device would be present.
        Independent of the value of this field, the presence of a
        power button device in the namespace indicates to OSPM that
        the power button is handled as a control method device.
   - 
      - SLP_BUTTON
      - 1
      - 5
      - A zero indicates the sleep button is handled as a fixed
        feature programming model; a one indicates the sleep button
        is handled as a control method device.
        If the system does not have a sleep button, this value would
        be "1" and no sleep button device would be present.
        Independent of the value of this field, the presence of a
        sleep button device in the namespace indicates to OSPM that
        the sleep button is handled as a control method device.
   - 
      - FIX_RTC
      - 1
      - 6
      - A zero indicates the RTC wake status is supported in fixed
        register space; a one indicates the RTC wake status is not
        supported in fixed register space.
   - 
      - RTC_S4
      - 1
      - 7
      - Indicates whether the RTC alarm function can wake the system
        from the S4 state. The RTC must be able to wake the system
        from an S1, S2, or S3 sleep state. The RTC alarm can
        optionally support waking the system from the S4 state, as
        indicated by this value.
   - 
      - TMR_VAL_EXT
      - 1
      - 8
      - A zero indicates TMR_VAL is implemented as a 24-bit value. A
        one indicates TMR_VAL is implemented as a 32-bit value. The
        TMR_STS bit is set when the most significant bit of the
        TMR_VAL toggles.
   - 
      - DCK_CAP
      - 1
      - 9
      - A zero indicates that the system cannot support docking. A
        one indicates that the system can support docking. Notice
        that this flag does not indicate whether or not a docking
        station is currently present; it only indicates that the
        system is capable of docking.
   - 
      - RESET_REG_SUP
      - 1
      - 10
      - If set, indicates the system supports system reset via the
        FADT RESET_REG as described in :ref:`reset-register`.
   - 
      - SEALED_CASE
      - 1
      - 11
      - System Type Attribute. If set indicates that the system has
        no internal expansion capabilities and the case is sealed.
   - 
      - HEADLESS
      - 1
      - 12
      - System Type Attribute. If set indicates the system cannot
        detect the monitor or keyboard / mouse devices.
   - 
      - CPU_SW_SLP
      - 1
      - 13
      - If set, indicates to OSPM that a processor native instruction
        must be executed after writing the SLP_TYPx register.
   - 
      - PCI_EXP_WAK
      - 1
      - 14
      - If set, indicates the platform supports the PCIEXP_WAKE_STS
        bit in the PM1 Status register and the PCIEXP_WAKE_EN bit in
        the PM1 Enable register. This bit must be set on platforms
        containing chipsets that implement PCI Express and supports
        PM1 PCIEXP_WAK bits.
   - 
      - USE_PLATFORM_CLOCK
      - 1
      - 15
      - A value of one indicates that OSPM should use a platform
        provided timer to drive any monotonically non-decreasing
        counters, such as OSPM performance counter services. Which
        particular platform timer will be used is OSPM specific,
        however, it is recommended that the timer used is based on
        the following algorithm: If the HPET is exposed to OSPM,
        OSPM should use the HPET. Otherwise, OSPM will use the ACPI
        power management timer. A value of one indicates that the
        platform is known to have a correctly implemented ACPI power
        management timer.
        A platform may choose to set this flag if a internal
        processor clock (or clocks in a multi-processor
        configuration) cannot provide consistent monotonically
        non-decreasing counters.
        Note: If a value of zero is present, OSPM may arbitrarily
        choose to use an internal processor clock or a platform
        timer clock for these operations. That is, a zero does not
        imply that OSPM will necessarily use the internal processor
        clock to generate a monotonically non-decreasing counter to
        the system.
   - 
      - S4_RTC_STS_VALID
      - 1
      - 16
      - A one indicates that the contents of the RTC_STS flag is
        valid when waking the system from S4.
        See :ref:`pm1-status-registers-fixed-hardware-feature-status-bits`
        for more information. Some existing systems do not reliably set this
        input today, and this bit allows OSPM to differentiate
        correctly functioning platforms from platforms with this errata.
   - 
      - REMOTE_POWER_ON_CAPABLE
      - 1
      - 17
      - A one indicates that the platform is compatible with remote
        power- on.
        That is, the platform supports OSPM leaving GPE wake events
        armed prior to an S5 transition. Some existing platforms do
        not reliably transition to S5 with wake events enabled (for
        example, the platform may immediately generate a spurious
        wake event after completing the S5 transition). This flag
        allows OSPM to differentiate correctly functioning platforms
        from platforms with this type of errata.
   - 
      - FORCE\_ APIC_CLUSTER_MODEL
      - 1
      - 18
      - A one indicates that all local APICs must be configured for
        the cluster destination model when delivering interrupts in
        logical mode.
        If this bit is set, then logical mode interrupt delivery
        operation may be undefined until OSPM has moved all local
        APICs to the cluster model.
        Note that the cluster destination model doesn't apply to
        Itanium™ Processor Family (IPF) local SAPICs. This bit is
        intended for xAPIC based machines that require the cluster
        destination model even when 8 or fewer local APICs are
        present in the machine.
   - 
      - FORCE_APIC_PHYSICAL_DESTINATION_MODE
      - 1
      - 19
      - A one indicates that all local xAPICs must be configured for
        physical destination mode. If this bit is set, interrupt
        delivery operation in logical destination mode is undefined.
        On machines that contain fewer than 8 local xAPICs or that
        do not use the xAPIC architecture, this bit is ignored.
   - 
      - HW_REDUCED_ACPI \*
      - 1
      - 20
      - A one indicates that the Hardware-Reduced ACPI (section 4.1)
        is implemented, therefore software-only alternatives are
        used for supported fixed-features defined in chapter 4.
   - 
      - LOW_POWER_S0_IDLE_CAPABLE
      - 1
      - 21
      - A one informs OSPM that the platform is able to achieve power
        savings in S0 similar to or better than those typically
        achieved in S3. In effect, when this bit is set it indicates
        that the system will achieve no power benefit by making a
        sleep transition to S3.
   - 
      - *Reserved*
      - 10
      - 22
      -  

\* The description of HW_REDUCED_ACPI provided here applies to ACPI specifications 5.0 and later.


.. _preferred-pm-profile-system-types:

Preferred PM Profile System Types
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

The following descriptions of preferred power management profile system
types are to be used as a guide for setting the Preferred_PM_Profile
field in the FADT. OSPM can use this field to set default power
management policy parameters during OS installation.


.. glossary::

   Desktop
     A single user, full featured, stationary computing device that resides on or near an individual's work area. Most often contains one processor. Must be connected to AC power to function. This device is used to perform work that is considered mainstream corporate or home computing (for example, word processing, Internet browsing, spreadsheets, and so on).

   Mobile
     A single-user, full-featured, portable computing device that is capable of running on batteries or other power storage devices to perform its normal functions. Most often contains one processor. This device performs the same task set as a desktop. However it may have limitations dues to its size, thermal requirements, and/or power source life.

   Workstation
     A single-user, full-featured, stationary computing device that resides on or near an individual's work area. Often contains more than one processor. Must be connected to AC power to function. This device is used to perform large quantities of computations in support of such work as CAD/CAM and other graphics-intensive applications.

   Enterprise Server
     A multi-user, stationary computing device that frequently resides in a separate, often specially designed, room. Will almost always contain more than one processor. Must be connected to AC power to function. This device is used to support large-scale networking, database, communications, or financial operations within a corporation or government.

   SOHO Server
     A multi-user, stationary computing device that frequently resides in a separate area or room in a small or home office. May contain more than one processor. Must be connected to AC power to function. This device is generally used to support all of the networking, database, communications, and financial operations of a small office or home office.

   Appliance PC
     A device specifically designed to operate in a low-noise, high-availability environment such as a consumer's living rooms or family room. Most often contains one processor. This category also includes home Internet gateways, Web pads, set top boxes and other devices that support ACPI. Must be connected to AC power to function. Normally they are sealed case style and may only perform a subset of the tasks normally associated with today's personal computers.

   Performance Server
     A multi-user stationary computing device that frequently resides in a separate, often specially designed room. Will often contain more than one processor. Must be connected to AC power to function. This device is used in an environment where power savings features are willing to be sacrificed for better performance and quicker responsiveness.

   Tablet
     A full-featured, highly mobile computing device which resembles writing tablets and which users interact with primarily through a touch interface. The touch digitizer is the primary user input device, although a keyboard and/or mouse may be present. Tablet devices typically run on battery power and are generally only plugged into AC power in order to charge. This device performs many of the same tasks as Mobile; however battery life expectations of Tablet devices generally require more aggressive power savings especially for managing display and touch components.


.. _system-type-attributes:

System Type Attributes
$$$$$$$$$$$$$$$$$$$$$$$

This set of flags is used by the OS to assist in determining assumptions
about power and device management. These flags are read at boot time and
are used to make decisions about power management and device settings.
For example, a system that has the SEALED_CASE bit set may take a very
aggressive low noise policy toward thermal management. In another
example an OS might not load video, keyboard or mouse drivers on a
HEADLESS system.


.. _ia-pc-boot-architecture-flags:

IA-PC Boot Architecture Flags
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

This set of flags is used by an OS to guide the assumptions it can make
in initializing hardware on IA-PC platforms. These flags are used by an
OS at boot time (before the OS is capable of providing an operating
environment suitable for parsing the ACPI namespace) to determine the
code paths to take during boot. In IA-PC platforms with reduced legacy
hardware, the OS can skip code paths for legacy devices if none are
present. For example, if there are no ISA devices, an OS could skip code
that assumes the presence of these devices and their associated
resources. These flags are used independently of the ACPI namespace. The
presence of other devices must be described in the ACPI namespace as
specified in :ref:`device-configuration`
These flags pertain only to IA-PC platforms. On other system
architectures, the entire field should be set to 0.

      .. list-table:: Fixed ACPI Description Table Boot IA-PC Boot
         :name: fixed-acpi-description-table-boot-ia-pc-boot-architecture-flags
         :widths: 15 10 10 65
		 
         - 
            - **IAPC_BOOT_ARCH**
            - **Bit length**
            - **Bit offset**
            - **Description**
         - 
            - LEGACY_DEVICES
            - 1
            - 0
            - If set, indicates that the motherboard supports
              user-visible devices on the LPC or ISA bus. User-visible
              devices are devices that have end-user accessible
              connectors (for example, LPT port), or devices for which
              the OS must load a device driver so that an end-user
              application can use a device. If clear, the OS may assume
              there are no such devices and that all devices in the
              system can be detected exclusively via industry standard
              device enumeration mechanisms (including the ACPI
              namespace).
         - 
            - 8042
            - 1
            - 1
            - If set, indicates that the motherboard contains support
              for a port 60 and 64 based keyboard controller, usually
              implemented as an 8042 or equivalent micro-controller.
         - 
            - VGA Not Present
            - 1
            - 2
            - If set, indicates to OSPM that it must not blindly probe
              the VGA hardware (that responds to MMIO addresses
              A0000h-BFFFFh and IO ports 3B0h-3BBh and 3C0h-3DFh) that
              may cause machine check on this system. If clear,
              indicates to OSPM that it is safe to probe the VGA
              hardware.
         - 
            - MSI Not Supported
            - 1
            - 3
            - If set, indicates to OSPM that it must not enable Message
              Signaled Interrupts (MSI) on this platform.
         - 
            - PCIe ASPM Controls
            - 1
            - 4
            - If set, indicates to OSPM that it must not enable OSPM
              ASPM control on this platform.
         - 
            - CMOS RTC Not Present
            - 1
            - 5
            - If set, indicates that the CMOS RTC is either not
              implemented, or does not exist at the legacy addresses.
              OSPM uses the Control Method Time and Alarm Namespace
              device instead.
         - 
            -  *Reserved*
            - 10
            - 6
            - Must be 0.


.. _arm-architecture-boot-flags:

ARM Architecture Boot Flags
$$$$$$$$$$$$$$$$$$$$$$$$$$$$

These flags are used by an OS at boot time (before the OS is capable of
providing an operating environment suitable for parsing the ACPI
namespace) to determine the code paths to take during boot. For the PSCI
flags, specifically, the flags describe if the platform is compliant
with the PSCI specification. A link to the PSCI specification can be found at "Links to ACPI-Related Documents" 
at http://uefi.org/acpi.

The ARM Architecture boot flags are described in the following table.

.. list-table:: **Fixed ACPI Description Table ARM Boot Architecture Flags**
   :name: arm-boot-architecture-flags
   :widths: 15 10 10 65
   
   - 
      - **ARM_BOOT_ARCH**
      - **Bit Length**
      - **Bit Offset**
      - **Description**
   - 
      - PSCI_COMPLIANT
      - 1
      - 0
      - 1 if PSCI is implemented.
   - 
      - PSCI_USE_HVC
      - 1
      - 1
      - 1 if HVC must be used as the PSCI conduit.instead of SMC.
   - 
      - Reserved
      - 14
      - 2
      - This value is zero.


.. _firmware-acpi-control-structure-facs:

Firmware ACPI Control Structure (FACS)
################################################

The Firmware ACPI Control Structure (FACS) is a structure in read/write
memory that the platform boot firmware reserves for ACPI usage. This
structure is optional if and only if the HARDWARE_REDUCED_ACPI flag in
the FADT is set. The FACS is passed to an ACPI-compatible OS using the
FADT. For more information about the FADT FIRMWARE_CTRL field, see :ref:`fixed-acpi-description-table-fadt`

The platform boot firmware aligns the FACS on a 64-byte boundary
anywhere within the system's memory address space. The memory where the
FACS structure resides must not be reported as system AddressRangeMemory
in the system address map. For example, the E820 address map reporting
interface would report the region as AddressRangeReserved. For more
information, see :ref:`system-address-map-interfaces`.


.. list-table:: Firmware ACPI Control Structure (FACS)
   :name: firmware-acpi-control-structure-facs-table
   :widths: 15 10 10 65
         
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - Signature
      - 4
      - 0
      - 'FACS'
   - 
      - Length
      - 4
      - 4
      - Length, in bytes, of the entire Firmware ACPI Control Structure. This value is 64 bytes or larger.
   - 
      - Hardware Signature
      - 4
      - 8
      - The value of the system's "hardware signature" at last
        boot. This value is calculated by the platform boot
        firmware on a best effort basis to indicate the base
        hardware configuration of the system such that different
        base hardware configurations can have different hardware
        signature values. Although memory described using 
        EfiPersistentMemory is not saved/restored by OS during S4, any change to
        persistent memory that impacts any OS visible firmware
        interfaces must change hardware signature (see  
        :ref:`uefi-memory-types-and-mapping-to-acpi-address-range-types`). Any change to
        the data in Persistent Memory itself should not be
        included in computing the hardware signature.
        OSPM uses this information in waking from an S4 state, by
        comparing the current hardware signature to the signature
        values saved in the non-volatile sleep image. If the
        values are not the same, OSPM assumes that the saved
        non-volatile image is from a different hardware
        configuration and cannot be restored.
   - 
      - Firmware Waking Vector
      - 4
      - 12
      - This field is superseded by the X_Firmware_Waking_Vector
        field.
        The 32-bit address field where OSPM puts its waking
        vector. Before transitioning the system into a global
        sleeping state, OSPM fills in this field with the
        physical memory address of an OS-specific wake function.
        During POST, the platform firmware first checks if the
        value of the X_Firmware_Waking_Vector field is non-zero
        and if so transfers control to OSPM as outlined in the
        X_Firmware_Waking_vector field description below. If the
        X_Firmware_Waking_Vector field is zero then the platform
        firmware checks the value of this field and if it is
        non-zero, transfers control to the specified address.
        On PCs, the wake function address is in memory below 1 MB
        and the control is transferred while in real mode. OSPM's
        wake function restores the processors' context.
        For IA-PC platforms, the following example shows the
        relationship between the physical address in the Firmware
        Waking Vector and the real mode address the BIOS jumps
        to. If, for example, the physical address is 0x12345,
        then the BIOS must jump to real mode address
        0x1234:0x0005. In general this relationship is
        Real-mode address =
        Physical address>>4 : Physical address and 0x000F
        Notice that on IA-PC platforms, A20 must be enabled when
        the BIOS jumps to the real mode address derived from the
        physical address stored in the Firmware Waking Vector.
   - 
      - Global Lock
      - 4
      - 16
      - This field contains the Global Lock used to synchronize
        access to shared hardware resources between the OSPM
        environment and an external controller environment (for
        example, the SMI environment). This lock is owned
        exclusively by either OSPM or the firmware at any one
        time. When ownership of the lock is attempted, it might
        be busy, in which case the requesting environment exits
        and waits for the signal that the lock has been released.
        For example, the Global Lock can be used to protect an
        embedded controller interface such that only OSPM or the
        firmware will access the embedded controller interface at
        any one time. See :ref:`global-lock`
        for more information on acquiring and releasing the Global Lock.
   - 
      - Flags
      - 4
      - 20
      - :ref:`Firmware-Control-Structure-Feature-Flags`
   - 
      - X Firmware Waking Vector
      - 8
      - 24
      - 64-bit physical address of OSPM's Waking Vector.
        Before transitioning the system into a global sleeping
        state, OSPM fills in this field and the OSPM Flags field
        to describe the waking vector. OSPM populates this field
        with the physical memory address of an OS-specific wake
        function. During POST, the platform firmware checks if
        the value of this field is non-zero and if so transfers
        control to OSPM by jumping to this address after creating
        the appropriate execution environment, which must be
        configured as follows:
        For 64-bit Itanium™ Processor Family (IPF) -based
        platforms:
        Interrupts must be disabled
        The processor must have psr.i set to 0. See the Intel®
        ItaniumTM Architecture Software Developer's Manual for
        more information.
        Memory address translation must be disabled
        The processor must have psr.it, psr.dt, and psr.rt set to
        0. See the Intel® ItaniumTM Architecture Software
        Developer's Manual for more information.
        For IA 32 and x64 platforms, platform firmware is
        required to support a 32 bit execution environment.
        Platform firmware can additionally support a 64 bit
        execution environment. If platform firmware supports a 64
        bit execution environment, firmware inspects the OSPM
        Flags during POST. If the 64BIT_WAKE_F flag is set, the
        platform firmware creates a 64 bit execution environment.
        Otherwise, the platform firmware creates a 32 bit
        execution environment.
        For 64 bit execution environment:
        Interrupts must be disabled
        EFLAGS.IF set to 0
        Long mode enabled
        Paging mode is enabled and physical memory for waking
        vector is identity mapped (virtual address equals
        physical address)
        Waking vector must be contained within one physical page
        Selectors are set to be flat and are otherwise not used
        For 32 bit execution environment:
        Interrupts must be disabled
        EFLAGS.IF set to 0
        Memory address translation / paging must be disabled
        4 GB flat address space for all segment registers
   - 
      - Version
      - 1
      - 32
      - 2-Version of this table
   - 
      -  *Reserved*
      - 3
      - 33
      - This value is zero.
   - 
      - OSPM Flags
      - 4
      - 36
      - OSPM enabled firmware control structure flags. Platform
        firmware must initialize this field to zero. See :ref:
        :ref:`ospm-enabled-firmware-control-structure-feature-flags`
        for more details.
   - 
      -  *Reserved*
      - 24
      - 40
      - This value is zero.


.. list-table:: Firmware Control Structure Feature Flags
   :name: firmware-control-structure-feature-flags
   :widths: 15 10 10 65
		 
   - 
      - **FACS - Flag**
      - **Bit Length**
      - **Bit Offset**
      - **Description**
   - 
      - S4BIOS_F
      - 1
      - 0
      - Indicates whether the platform supports S4BIOS_REQ. If
        S4BIOS_REQ is not supported, OSPM must be able to save
        and restore the memory state in order to use the S4
        state.
   - 
      - 64BIT_WAKE_SUPPORTED_F
      - 1
      - 1
      - Indicates that the platform firmware supports a 64 bit
        execution environment for the waking vector. When set and
        the OSPM additionally set 64BIT_WAKE_F, the platform
        firmware will create a 64 bit execution environment
        before transferring control to the
        X_Firmware_Waking_Vector.
   - 
      -  *Reserved*
      - 30
      - 2
      - The value is zero.


.. list-table:: OSPM Enabled Firmware Control Structure Feature Flags
   :name: ospm-enabled-firmware-control-structure-feature-flags
   :widths: 15 10 10 65

   - 
      - **FACS - Flag**
      - **Bit Length**
      - **Bit Offset**
      - **Description**
   - 
      - 64BIT_WAKE_F
      - 1
      - 0
      - OSPM sets this bit to indicate to platform firmware that
        the X_Firmware_Waking_Vector requires a 64 bit execution
        environment.
        This flag can only be set if platform firmware sets
        64BIT_WAKE_SUPPORTED_F in the FACS flags field.
        This bit field has no affect on ItaniumTM Processor
        Family (IPF) -based platforms, which require a 64 bit
        execution environment.
   - 
      -  *Reserved*
      - 31
      - 1
      - The value is zero.


.. _global-lock:

Global Lock
$$$$$$$$$$$$

The purpose of the ACPI Global Lock is to provide mutual exclusion
between the host OS and the platform runtime firmware. The Global Lock
is a 32-bit (DWORD) value in read/write memory located within the FACS
and is accessed and updated by both the OS environment and the SMI
environment in a defined manner to provide an exclusive lock. Note: this
is not a pointer to the Global Lock, it is the actual memory location of
the lock. The FACS and Global Lock may be located anywhere in physical
memory.

By convention, this lock is used to ensure that while one environment is
accessing some hardware, the other environment is not. By this
convention, when ownership of the lock fails because the other
environment owns it, the requesting environment sets a "pending" state
within the lock, exits its attempt to acquire the lock, and waits for
the owning environment to signal that the lock has been released before
attempting to acquire the lock again. When releasing the lock, if the
pending bit in the lock is set after the lock is released, a signal is
sent via an interrupt mechanism to the other environment to inform it
that the lock has been released. During interrupt handling for the "lock
released" event within the corresponding environment, if the lock
ownership were still desired an attempt to acquire the lock would be
made. If ownership is not acquired, then the environment must again set
"pending" and wait for another "lock release" signal.

The table below shows the encoding of the Global Lock DWORD in memory.


.. list-table:: Global Lock Structure within the FACS
   :name: global-lock-structure-within-the-facs
   :widths: 15 10 10 65
		 
   - 
      - **Field**
      - **Bit Length**
      - **Bit Offset**
      - **Description**
   - 
      - Pending
      - 1
      - 0
      - Non-zero indicates that a request for ownership of the
        Global Lock is pending.
   - 
      - Owned
      - 1
      - 1
      - Non-zero indicates that the Global Lock is Owned.
   - 
      - *Reserved*
      - 30
      - 2
      - Reserved for future use.
			

The following code sequence is used by both OSPM and the firmware to
acquire ownership of the Global Lock. If non-zero is returned by the
function, the caller has been granted ownership of the Global Lock and
can proceed. If zero is returned by the function, the caller has not
been granted ownership of the Global Lock, the "pending" bit has been
set, and the caller must wait until it is signaled by an interrupt event
that the lock is available before attempting to acquire access again.

.. Note:: In the examples that follow, the "GlobalLock" variable is a pointer
   that has been previously initialized to point to the 32-bit Global
   Lock location within the FACS.


.. code-block:: 

   AcquireGlobalLock:
           mov ecx, GlobalLock                ; ecx = Address of Global Lock in FACS
   acq10:  mov eax, [ecx]                     ; Get current value of Global Lock

           mov edx, eax
           and edx, not 1                     ; Clear pending bit
           bts edx, 1                         ; Check and set owner bit
           adc edx, 0                         ; If owned, set pending bit

           lock cmpxchg dword ptr[ecx], edx   ; Attempt to set new value
           jnz short acq10                    ; If not set, try again

           cmp dl, 3                          ; Was it acquired or marked pending?
           sbb eax, eax                       ; acquired = -1, pending = 0

           ret

The following code sequence is used by OSPM and the firmware to release
ownership of the Global Lock. If non-zero is returned, the caller must
raise the appropriate event to the other environment to signal that the
Global Lock is now free. Depending on the environment, this signaling is
done by setting the either the GBL_RLS or BIOS_RLS within their
respective hardware register spaces. This signal only occurs when the
other environment attempted to acquire ownership while the lock was
owned.

.. code-block::

   ReleaseGlobalLock:
          mov ecx, GlobalLock                  ; ecx = Address of Global Lock in FACS
   rel10: mov eax, [ecx]                       ; Get current value of Global Lock

          mov edx, eax
          and edx, not 03h                     ; Clear owner and pending field

          lock cmpxchg dword ptr[ecx], edx     ; Attempt to set it
          jnz short rel10                      ; If not set, try again

          and eax, 1                           ; Was pending set?

          ; if one is returned (we were pending) the caller must signal that the
          ; lock has been released using either GBL_RLS or BIOS_RLS as appropriate

          ret

Although using the Global Lock allows various hardware resources to be
shared, it is important to notice that its usage when there is ownership
contention could entail a significant amount of system overhead as well
as waits of an indeterminate amount of time to acquire ownership of the
Global Lock. For this reason, implementations should try to design the
hardware to keep the required usage of the Global Lock to a minimum.

The Global Lock is required whenever a logical register in the hardware
is shared. For example, if bit 0 is used by ACPI (OSPM) and bit 1 of the
same register is used by SMI, then access to that register needs to be
protected under the Global Lock, ensuring that the register's contents
do not change from underneath one environment while the other is making
changes to it. Similarly if the entire register is shared, as the case
might be for the embedded controller interface, access to the register
needs to be protected under the Global Lock.

.. _definition-blocks:

Definition Blocks
###########################

A Definition Block consists of data in AML format (see :ref:`definition-block-encoding`
"Definition Block Encoding") and contains information about hardware
implementation details in the form of AML objects that contain data, AML
code, or other AML objects. The top-level organization of this
information after a definition block is loaded is name-tagged in a
hierarchical namespace.

OSPM "loads" or "unloads" an entire definition block as a logical unit.
OSPM will load a definition block either as a result of executing the
AML Load() or LoadTable() operator or encountering a table definition
during initialization. During initialization, OSPM loads the
Differentiated System Description Table (DSDT), which contains the
Differentiated Definition Block, using the DSDT pointer retrieved from
the FADT. OSPM will load other definition blocks during initialization
as a result of encountering Secondary System Description Table (SSDT)
definitions in the RSDT/XSDT. The DSDT and SSDT are described in the
following sections.

As mentioned, the AML Load() and LoadTable() operators make it possible
for a Definition Block to load other Definition Blocks, either
statically or dynamically, where they in turn can either define new
system attributes or, in some cases, build on prior definitions.
Although this gives the hardware the ability to vary widely in
implementation, it also confines it to reasonable boundaries. In some
cases, the Definition Block format can describe only specific and
well-understood variances. In other cases, it permits implementations to
be expressible only by means of a specified set of "built in" operators.
For example, the Definition Block has built in operators for I/O space.

In theory, it might be possible to define something like PCI
configuration space in a Definition Block by building it from I/O space,
but that is not the goal of the definition block. Such a space is
usually defined as a "built in" operator.

Some AML operators perform simple functions, and others encompass
complex functions. The power of the Definition block comes from its
ability to allow these operations to be glued together in numerous ways,
to provide functionality to OSPM.

The AML operators defined in this specification are intended to allow
many useful hardware designs to be easily expressed, not to allow all
hardware designs to be expressed.

Note: To accommodate addressing beyond 32 bits, the integer type was
expanded to 64 bits in ACPI 2.0, see :ref:`asl-data-types` . Existing ACPI definition block implementations may contain an
inherent assumption of a 32-bit integer width. Therefore, to maintain
backwards compatibility, OSPM uses the Revision field, in the header
portion of system description tables containing Definition Blocks, to
determine whether integers declared within the Definition Block are to
be evaluated as 32-bit or 64-bit values. A Revision field value greater
than or equal to 2 signifies that integers declared within the
Definition Block are to be evaluated as 64-bit values. The ASL writer
specifies the value for the Definition Block table header's Revision
field via the ASL Definition Block's ComplianceRevision field. See :ref:`definitionblock-declare-definition-block` , for more information. It
is the responsibility of the ASL writer to ensure the Definition Block's
compatibility with the corresponding integer width when setting the
ComplianceRevision field.

.. _differentiated-system-description-table-dsdt:

Differentiated System Description Table (DSDT)
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

The Differentiated System Description Table (DSDT) is part of the system
fixed description. The DSDT is comprised of a system description table
header followed by data in Definition Block format. See :ref:`definition-blocks`  for a description of Definition Blocks. During
initialization, OSPM finds the pointer to the DSDT in the Fixed ACPI
Description Table (using the FADT's DSDT or X_DSDT fields) and then
loads the DSDT to create the ACPI Namespace.

.. list-table:: Differentiated System Description Table Fields (DSDT)
   :name: differentiated-system-description-table-fields-dsdt
   :widths: 15 10 10 65

   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - Signature
      - 4
      - 0
      - 'DSDT' Signature for the Differentiated System Description Table.
   - 
      - Length
      - 4
      - 4
      - Length, in bytes, of the entire DSDT (including the header).
   - 
      - Revision
      - 1
      - 8
      - 2. This field also sets the global integer width for the AML interpreter. Values less than two will cause the interpreter to use 32-bit integers and math. Values of two and greater will cause the interpreter to use full 64-bit integers and math.
   - 
      - Checksum
      - 1
      - 9
      - Entire table must sum to zero.
   - 
      - OEMID
      - 6
      - 10
      - OEM ID
   - 
      - OEM Table ID
      - 8
      - 16
      - The manufacture model ID.
   - 
      - OEM Revision
      - 4
      - 24
      - OEM revision of DSDT for supplied OEM Table ID.
   - 
      - Creator ID
      - 4
      - 28
      - Vendor ID for the ASL Compiler.
   - 
      - Creator Revision
      - 4
      - 32
      - Revision number of the ASL Compiler.
   - 
      - Definition Block
      - n
      - 36
      - n bytes of AML code (see :ref:`Definition-Block-Encoding`.)
	

.. _secondary-system-description-table-ssdt:

Secondary System Description Table (SSDT)
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

Secondary System Description Tables (SSDT) are a continuation of the
DSDT. The SSDT is comprised of a system description table header
followed by data in Definition Block format. There can be multiple SSDTs
present. After OSPM loads the DSDT to create the ACPI Namespace, each
secondary system description table listed in the RSDT/XSDT with a unique
OEM Table ID is loaded.

-  Additional tables can only add data; they cannot overwrite data from
   previous tables.

This allows the OEM to provide the base support in one table and add
smaller system options in other tables. For example, the OEM might put
dynamic object definitions into a secondary table such that the firmware
can construct the dynamic information at boot without needing to edit
the static DSDT. A SSDT can only rely on the DSDT being loaded prior to
it.

.. list-table:: Secondary System Description Table Fields (SSDT)
   :name: secondary-system-description-table-fields-ssdt
   :widths: 15 10 10 65

   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - Header
      -  
      -  
      -  
   - 
      -  Signature
      - 4
      - 0
      - 'SSDT' Signature for the Secondary System Description Table.
   - 
      -  Length
      - 4
      - 4
      - Length, in bytes, of the entire SSDT (including the header).
   - 
      -  Revision
      - 1
      - 8
      - 2
   - 
      -  Checksum
      - 1
      - 9
      - Entire table must sum to zero.
   - 
      -  OEMID
      - 6
      - 10
      - OEM ID
   - 
      -  OEM Table ID
      - 8
      - 16
      - The manufacture model ID.
   - 
      -  OEM Revision
      - 4
      - 24
      - OEM revision of DSDT for supplied OEM Table ID.
   - 
      -  Creator ID
      - 4
      - 28
      - Vendor ID for the ASL Compiler.
   - 
      -  Creator Revision
      - 4
      - 32
      - Revision number of the ASL Compiler.
   - 
      - Definition Block
      - n
      - 36
      - n bytes of AML code (see ___).
			   
			   

.. _persistent-system-description-table-psdt:

Persistent System Description Table (PSDT)
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

The table signature, "PSDT" refers to the Persistent System Description
Table (PSDT) defined in the ACPI 1.0 specification. The PSDT was judged
to provide no specific benefit and as such has been deleted from
follow-on versions of the ACPI specification. OSPM will evaluate a table
with the "PSDT" signature in like manner to the evaluation of an SSDT as
described in :ref:`secondary-system-description-table-ssdt`

.. _multiple-apic-description-table-madt:

Multiple APIC Description Table (MADT)
################################################

The ACPI interrupt model describes all interrupts for the entire system
in a uniform interrupt model implementation. Supported interrupt models
include the PC-AT-compatible dual 8259 interrupt controller, for Intel
processor-based systems, the Intel Advanced Programmable Interrupt
Controller (APIC) and Intel Streamlined Advanced Programmable Interrupt
Controller (SAPIC), and, for ARM processor-based systems, the Generic
Interrupt Controller (GIC). The choice of the interrupt model(s) to
support is up to the platform designer. The interrupt model cannot be
dynamically changed by the system firmware; OSPM will choose which model
to use and install support for that model at the time of installation.
If a platform supports multiple models, an OS will install support for
only one of the models; it will not mix models. Multi-boot capability is
a feature in many modern operating systems. This means that a system may
have multiple operating systems or multiple instances of an OS installed
at any one time. Platform designers must allow for this.

This section describes the format of the Multiple APIC Description Table
(MADT), which provides OSPM with information necessary for operation on
systems with APIC, SAPIC or GIC implementations.

ACPI represents all interrupts as "flat" values known as global system
interrupts. Therefore to support APICs, SAPICs or GICs on an
ACPI-enabled system, each used interrupt input must be mapped to the
global system interrupt value used by ACPI. See :ref:`global-system-interrupts` .
Global System Interrupts," for a description of Global System
Interrupts.

Additional support is required to handle various multi-processor
functions that implementations might support (for example, identifying
each processor's local interrupt controller ID).

All addresses in the MADT are processor-relative physical addresses.


.. list-table:: Multiple APIC Description Table (MADT) Format
   :name: multiple-apic-description-table-madt-format
   :widths: 15 10 10 65
   
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - Header
      -  
      -  
      -  
   - 
      -  Signature
      - 4
      - 0
      - 'APIC' Signature for the Multiple APIC Description Table.
   - 
      -  Length
      - 4
      - 4
      - Length, in bytes, of the entire MADT.
   - 
      -  Revision
      - 1
      - 8
      - 5
   - 
      -  Checksum
      - 1
      - 9
      - Entire table must sum to zero.
   - 
      -  OEMID
      - 6
      - 10
      - OEM ID
   - 
      -  OEM Table ID
      - 8
      - 16
      - For the MADT, the table ID is the manufacturer model ID.
   - 
      -  OEM Revision
      - 4
      - 24
      - OEM revision of MADT for supplied OEM Table ID.
   - 
      -  Creator ID
      - 4
      - 28
      - Vendor ID of utility that created the table. For tables
        containing Definition Blocks, this is the ID for the ASL
        Compiler.
   - 
      -  Creator Revision
      - 4
      - 32
      - Revision of utility that created the table. For tables
        containing Definition Blocks, this is the revision for
        the ASL Compiler.
   - 
      - Local Interrupt Controller Address
      - 4
      - 36
      - The 32-bit physical address at which each processor can access its local interrupt controller.
   - 
      - Flags
      - 4
      - 40
      - Multiple APIC flags. See Multiple APIC Flags for a description of this field.
   - 
      - Interrupt Controller Structure[n]
      - --
      - 44
      - A list of interrupt controller structures for this
        implementation. This list will contain all of the
        structures from Interrupt Controller Structure
        Types needed to support this platform. These structures are
        described in the following sections.
			   

.. list-table:: Multiple APIC Flags
   :name: multiple-apic-flags
   :widths: 15 10 10 65
		 
   - 
      - Multiple APIC Flags
      - Bit Length
      - Bit Offset
      - Description
   - 
      - PCAT_COMPAT
      - 1
      - 0
      - A one indicates that the system also has a PC-AT-compatible dual-8259 setup. The 8259 vectors must be disabled (that is, masked) when enabling the ACPI APIC operation.
   - 
      - *Reserved*
      - 31
      - 1
      - This value is zero.

Immediately after the Flags value in the MADT is a list of interrupt
controller structures that declare the interrupt features of the
machine. The first byte of each structure declares the type of that
structure and the second byte declares the length of that structure.


.. list-table:: Interrupt Controller Structure Types
   :name: interrupt-controller-structure-types
   :widths: 10 33 12 12 33

   - 
     - **Value**
     - **Description**
     - **\_MAT for Processor object (a)**
     - **\_MAT for an I/O APIC object (b)**
     - **Reference**
   - 	 
     - 0
     - Processor Local APIC
     - yes
     - no
     - 
   - 
     - 1
     - I/O APIC
     - no
     - yes
     - 
   - 
     - 2
     - Interrupt Source Override
     - no
     - yes
     - 
   - 
     - 3
     - Non-maskable Interrupt (NMI) Source
     - no
     - yes
     - 
   - 
     - 4
     - Local APIC NMI
     - yes
     - no
     - 
   - 
     - 5
     - Local APIC Address Override
     - no
     - no
     - 
   - 
     - 6
     - I/O SAPIC
     - no
     - yes
     - 
   - 
     - 7
     - Local SAPIC
     - yes
     - no
     - 
   - 
     - 8
     - Platform Interrupt Sources
     - no
     - yes
     - 
   - 
     - 9
     - Processor Local x2APIC
     - yes
     - no
     - 
   - 
     - 0xA
     - Local x2APIC NMI
     - yes
     - no
     - 
   - 
     - 0xB
     - GIC CPU Interface (GICC)
     - yes
     - no
     - 
   - 
     - 0xC
     - GIC Distributor (GICD)
     - no
     - no
     - 
   - 
     - 0xD
     - GIC MSI Frame
     - no
     - no
     - 
   - 
     - 0xE
     - GIC Redistributor (GICR)
     - no
     - no
     - 
   - 
     - 0xF
     - GIC Interrupt Translation Service (ITS)
     - no
     - no
     - 
   - 
     - 0x10 \- 0x7F
     - Reserved. OSPM skips structures of the reserved type.
     - no
     - no
     - 
   - 
     - 0x80 \- 0xFF
     - Reserved for OEM use
     - no
     - no
     - 

.. Note:: (a) When \_MAT (see :ref:`mat-multiple-apic-table-entry` ) appears under a
   Processor Device object (see :ref:`declaring-processors` ),
   OSPM processes the Interrupt Controller Structures returned by \_MAT
   with the types labeled "yes" and ignores other types.

.. Note:: (b) When \_MAT appears under an I/O APIC Device,
   OSPM processes the Interrupt Controller Structures returned by \_MAT
   with the types labeled "yes" and ignores other types.


.. _madt-processor-local-apic-sapic-structure-entry-order:

MADT Processor Local APIC / SAPIC Structure Entry Order
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

OSPM implementations may limit the number of supported processors on
multi-processor platforms. OSPM executes on the boot processor to
initialize the platform including other processors. To ensure that the
boot processor is supported post initialization, two guidelines should
be followed. The first is that OSPM should initialize processors in the
order that they appear in the MADT. The second is that platform firmware
should list the boot processor as the first processor entry in the MADT.

The advent of multi-threaded processors yielded multiple logical
processors executing on common processor hardware. ACPI defines logical
processors in an identical manner as physical processors. To ensure that
non multi-threading aware OSPM implementations realize optimal
performance on platforms containing multi-threaded processors, two
guidelines should be followed. The first is the same as above, that is,
OSPM should initialize processors in the order that they appear in the
MADT. The second is that platform firmware should list the first logical
processor of each of the individual multi-threaded processors in the
MADT before listing any of the second logical processors. This approach
should be used for all successive logical processors.

Failure of OSPM implementations and platform firmware to abide by these
guidelines can result in both unpredictable and non optimal platform
operation.

.. _processor-local-apic-structure:

Processor Local APIC Structure
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

When using the APIC interrupt model, each processor in the system is
required to have a Processor Local APIC record in the MADT, and a
processor device object in the DSDT. OSPM does not expect the
information provided in this table to be updated if the processor
information changes during the lifespan of an OS boot. While in the
sleeping state, processors are not allowed to be added, removed, nor can
their APIC ID or Flags change. When a processor is not present, the
Processor Local APIC information is either not reported or flagged as
disabled.


.. list-table:: Processor Local APIC Structure
   :name: processor-local-apic-structure-1
   :widths: 15 10 10 65
	  
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - Type
      - 1
      - 0
      - 0 Processor Local APIC structure
   - 
      - Length
      - 1
      - 1
      - 8
   - 
      - ACPI Processor UID
      - 1
      - 2
      - The OS associates this Local APIC Structure with a processor
        object in the namespace when the \_UID child object of the
        processor's device object (or the ProcessorId listed in the
        Processor declaration operator) evaluates to a numeric value
        that matches the numeric value in this field. Note that the
        use of the Processor declaration operator is deprecated. See
        the compatibility notes in ___ and ___
   - 
      - APIC ID
      - 1
      - 3
      - The processor's local APIC ID.
   - 
      - Flags
      - 4
      - 4
      - Local APIC flags. See ___ for a description of this field.
			

.. list-table:: Local APIC Flags
   :name: local-apic-flags
   :widths: 15 10 10 65
	  
   - 
      - **LocalAPIC Flags**
      - **Bit Length**
      - **Bit Offset**
      - **Description**
   - 
      - Enabled
      - 1
      - 0
      - If this bit is set the processor is ready for use.
        If this bit is clear and the Online Capable bit is set,
        system hardware supports enabling this processor during OS
        runtime.
        If this bit is clear and the Online Capable bit is also
        clear, this processor is unusable, and OSPM shall ignore the
        contents of the Processor Local APIC Structure.
   - 
      - Online Capbable
      - 1
      - 1
      - The information conveyed by this bit depends on the value of
        the Enabled bit.
        If the Enabled bit is set, this bit is reserved and must be
        zero.
        Otherwise, if this this bit is set, system hardware supports
        enabling this processor during OS runtime.
   - 
      - *Reserved*
      - 30
      - 2
      - Must be zero.
		 

.. _io-apic-structure:

I/O APIC Structure
$$$$$$$$$$$$$$$$$$$$$$$$$$$$

In an APIC implementation, there are one or more I/O APICs. Each I/O
APIC has a series of interrupt inputs, referred to as INTIn, where the
value of n is from 0 to the number of the last interrupt input on the
I/O APIC. The I/O APIC structure declares which global system interrupts
are uniquely associated with the I/O APIC interrupt inputs. There is one
I/O APIC structure for each I/O APIC in the system. For more information
on global system interrupts see :ref:`global-system-interrupts`


.. list-table:: I/O APIC Structure
   :name: io-apic-structure-1
   :widths: 15 10 10 65
   
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - Type
      - 1
      - 0
      - 1 I/O APIC structure
   - 
      - Length
      - 1
      - 1
      - 12
   - 
      - I/O APIC ID
      - 1
      - 2
      - The I/O APIC's ID.
   - 
      - *Reserved*
      - 1
      - 3
      - 0
   - 
      - I/O APIC Address
      - 4
      - 4
      - The 32-bit physical address to access this I/O APIC. Each I/O
        APIC resides at a unique address.
   - 
      - Global System Interrupt Base
      - 4
      - 8
      - The global system interrupt number where this I/O APIC's
        interrupt inputs start. The number of interrupt inputs is
        determined by the I/O APIC's Max Redir Entry register.


.. _platforms-with-apic-and-dual-8259-support:

Platforms with APIC and Dual 8259 Support
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

Systems that support both APIC and dual 8259 interrupt models must map
global system interrupts 0-15 to the 8259 IRQs 0-15, except where
Interrupt Source Overrides are provided (see :ref:`interrupt-source-override-structure`  below). This means that I/O APIC
interrupt inputs 0-15 must be mapped to global system interrupts 0-15
and have identical sources as the 8259 IRQs 0-15 unless overrides are
used. This allows a platform to support OSPM implementations that use
the APIC model as well as OSPM implementations that use the 8259 model
(OSPM will only use one model; it will not mix models).

When OSPM supports the 8259 model, it will assume that all interrupt
descriptors reporting global system interrupts 0-15 correspond to 8259
IRQs. In the 8259 model all global system interrupts greater than 15 are
ignored. If OSPM implements APIC support, it will enable the APIC as
described by the APIC specification and will use all reported global
system interrupts that fall within the limits of the interrupt inputs
defined by the I/O APIC structures. For more information on hardware
resource configuration see :ref:`device-configuration`

.. _interrupt-source-override-structure:

Interrupt Source Override Structure
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

Interrupt Source Overrides are necessary to describe variances between
the IA-PC standard dual 8259 interrupt definition and the platform's
implementation.

It is assumed that the ISA interrupts will be identity-mapped into the
first I/O APIC sources. Most existing APIC designs, however, will
contain at least one exception to this assumption. The Interrupt Source
Override Structure is provided in order to describe these exceptions. It
is not necessary to provide an Interrupt Source Override for every ISA
interrupt. Only those that are not identity-mapped onto the APIC
interrupt inputs need be described.

-  This specification only supports overriding ISA interrupt sources.

For example, if your machine has the ISA Programmable Interrupt Timer
(PIT) connected to ISA IRQ 0, but in APIC mode, it is connected to I/O
APIC interrupt input 2, then you would need an Interrupt Source Override
where the source entry is '0' and the Global System Interrupt is '2.'

.. list-table:: Interrupt Source Override Structure
   :name: interrupt-source-override-structure-1
   :widths: 15 10 10 65
	  
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - Type
      - 1
      - 0
      - 2 Interrupt Source Override
   - 
      - Length
      - 1
      - 1
      - 10
   - 
      - Bus
      - 1
      - 2
      - 0 Constant, meaning ISA
   - 
      - Source
      - 1
      - 3
      - Bus-relative interrupt source (IRQ)
   - 
      - Global System Interrupt
      - 4
      - 4
      - The Global System Interrupt that this bus-relative interrupt
        source will signal.
   - 
      - Flags
      - 2
      - 8
      - MPS INTI flags. See the corresponding tabel below for a description of this field.

The MPS INTI flags listed in :ref:`mps-inti-flags` are identical to
the flags used in the MPS version 1.4 specification, Table 4-10. The
Polarity flags are the PO bits and the Trigger Mode flags are the EL bits.

.. list-table:: MPS INTI Flags
   :name: mps-inti-flags
   :widths: 15 10 10 65
	  
   - 
      - **Local APIC - Flags**
      - **Bit Length**
      - **Bit Offset**
      - **Description**
   - 
      - Polarity      
      - 2
      - 0
      - Polarity of the APIC I/O input signals:
        00 Conforms to the specifications of the bus
        (For example, EISA is active-low for level-triggered
        interrupts) | 
        01 Active high | 
        10 *Reserved* | 
        11 Active low
   - 
      - Trigger Mode
       
      - 2
      - 2
      - Trigger mode of the APIC I/O Input signals:
        00 Conforms to specifications of the bus (For example, ISA is edge-triggered) | 
        01 Edge-triggered | 
        10 *Reserved* | 
        11 Level-triggered
   - 
      -  *Reserved*
      - 12
      - 4
      - Must be zero.

Interrupt Source Overrides are also necessary when an identity mapped
interrupt input has a non-standard polarity.

-  You must have an interrupt source override entry for the IRQ mapped
   to the SCI interrupt if this IRQ is not identity mapped. This entry
   will override the value in SCI_INT in FADT. For example, if SCI is
   connected to IRQ 9 in PIC mode and IRQ 9 is connected to INTIN11 in
   APIC mode, you should have 9 in SCI_INT in the FADT and an interrupt
   source override entry mapping IRQ 9 to INTIN11.


.. _non-maskable-interrupt-nmi-source-structure:

Non-Maskable Interrupt (NMI) Source Structure
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

This structure allows a platform designer to specify which I/O (S)APIC
interrupt inputs should be enabled as non-maskable. Any source that is
non-maskable will not be available for use by devices.

.. list-table:: NMI Source Structure
   :name: nmi-source-structure
   :widths: 15 10 10 65
   
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - Type
      - 1
      - 0
      - 3 NMI Source
   - 
      - Length
      - 1
      - 1
      - 8
   - 
      - Flags
      - 2
      - 2
      - Same as MPS INTI flags
   - 
      - Global System Interrupt
      - 4
      - 4
      - The Global System Interrupt that this NMI will signal.


.. _local-apic-nmi-structure:

Local APIC NMI Structure
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

This structure describes the Local APIC interrupt input (LINTn) that NMI
is connected to for each of the processors in the system where such a
connection exists. This information is needed by OSPM to enable the
appropriate local APIC entry.

Each Local APIC NMI connection requires a separate Local APIC NMI
structure. For example, if the platform has 4 processors with ID 0-3 and
NMI is connected LINT1 for processor 3 and 2, two Local APIC NMI entries
would be needed in the MADT.

.. list-table:: Local APIC NMI Structure
   :name: local-apic-nmi-structure-1
   :widths: 15 10 10 65
	  
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - Type
      - 1
      - 0
      - 4 Local APIC NMI Structure
   - 
      - Length
      - 1
      - 1
      - 6
   - 
      - ACPI Processor UID
      - 1
      - 2
      - Value corresponding to the \_UID listed in the processor's
        device object, or the Processor ID corresponding to the ID
        listed in the processor object. A value of 0xFF signifies
        that this applies to all processors in the machine.
        Note that the use of the Processor declaration operator is
        deprecated. See the compatibility note in Processor
        Local x2APIC
        Structure, and see Processor (Declare Processor). 
   - 
      - Flags
      - 2
      - 3
      - MPS INTI flags. See __ for a
        description of this field.
   - 
      - Local APIC LINT#
      - 1
      - 5
      - Local APIC interrupt input LINTn to which NMI is connected.


.. _local-apic-address-override-structure:

Local APIC Address Override Structure
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

This optional structure supports 64-bit systems by providing an override
of the physical address of the local APIC in the MADT's table header,
which is defined as a 32-bit field.

If defined, OSPM must use the address specified in this structure for
all local APICs (and local SAPICs), rather than the address contained in
the MADT's table header. Only one Local APIC Address Override Structure
may be defined.

.. list-table:: Local APIC Address Override Structure
   :name: local-apic-address-override-structure-1
   :widths: 15 10 10 65
   
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - Type
      - 1
      - 0
      - 5 Local APIC Address Override Structure
   - 
      - Length
      - 1
      - 1
      - 12
   - 
      -  *Reserved*
      - 2
      - 2
      - Reserved (must be set to zero)
   - 
      - Local APIC Address
      - 8
      - 4
      - Physical address of Local APIC. For Itanium™ Processor Family
        (IPF)-based platforms, this field contains the starting
        address of the Processor Interrupt Block. See the Intel®
        ItaniumTM Architecture Software Developer's Manual for more
        information.
			

.. _io-sapic-structure:

I/O SAPIC Structure
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

The I/O SAPIC structure is very similar to the I/O APIC structure. If
both I/O APIC and I/O SAPIC structures exist for a specific APIC ID, the
information in the I/O SAPIC structure must be used.

The I/O SAPIC structure uses the I/O APIC ID field as defined in the I/O
APIC table. The Global System Interrupt Base field remains unchanged but
has been moved. The I/O APIC Address field has been deleted. A new
address and reserved field have been added.

.. list-table:: I/O SAPIC Structure
   :name: io-sapic-structure-1
   :widths: 15 10 10 65
	  
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - Type
      - 1
      - 0
      - 6 I/O SAPIC Structure
   - 
      - Length
      - 1
      - 1
      - 16
   - 
      - I/O APIC ID
      - 1
      - 2
      - I/O SAPIC ID
   - 
      - *Reserved*
      - 1
      - 3
      - Reserved (must be zero)
   - 
      - Global System Interrupt Base
      - 4
      - 4
      - The global system interrupt number where this I/O SAPIC's
        interrupt inputs start. The number of interrupt inputs is
        determined by the I/O SAPIC's Max Redir Entry register.
   - 
      - I/O SAPIC Address
      - 8
      - 8
      - The 64-bit physical address to access this I/O SAPIC. Each
        I/O SAPIC resides at a unique address.

If defined, OSPM must use the information contained in the I/O SAPIC
structure instead of the information from the I/O APIC structure.

If both I/O APIC and an I/O SAPIC structures exist in an MADT, the
OEM/platform firmware writer must prevent "mixing" I/O APIC and I/O
SAPIC addresses. This is done by ensuring that there are at least as
many I/O SAPIC structures as I/O APIC structures and that every I/O APIC
structure has a corresponding I/O SAPIC structure (same APIC ID).


.. _local-sapic-structure:

Local SAPIC Structure
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

The Processor local SAPIC structure is very similar to the processor
local APIC structure. When using the SAPIC interrupt model, each
processor in the system is required to have a Processor Local SAPIC
record in the MADT, and a processor device object in the DSDT. OSPM does
not expect the information provided in this table to be updated if the
processor information changes during the lifespan of an OS boot. While
in the sleeping state, processors are not allowed to be added, removed,
nor can their SAPIC ID or Flags change. When a processor is not present,
the Processor Local SAPIC information is either not reported or flagged
as disabled.

.. list-table:: Processor Local SAPIC Structure
   :name: processor-local-sapic-structure
   :widths: 15 10 10 65
	  
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - Type
      - 1
      - 0
      - 7 Processor Local SAPIC structure
   - 
      - Length
      - 1
      - 1
      - Length of the Local SAPIC Structure in bytes.
   - 
      - ACPI Processor ID
      - 1
      - 2
      - OSPM associates the Local SAPIC Structure with a processor
        object declared in the namespace using the Processor
        statement by matching the processor object's ProcessorID
        value with this field. The use of the Processor statement is
        deprecated. See the compatibility note in Processor Local x2APIC Structure, 
        and Processor (Declare Processor). 
   - 
      - Local SAPIC ID
      - 1
      - 3
      - The processor's local SAPIC ID
   - 
      - Local SAPIC EID
      - 1
      - 4
      - The processor's local SAPIC EID
   - 
      - *Reserved*
      - 3
      - 5
      - Reserved (must be set to zero)
   - 
      - Flags
      - 4
      - 8
      - Local SAPIC flags. See Local APIC Flags for a description of this field.
   - 
      - ACPI Processor UID Value
      - 4
      - 12
      - OSPM associates the Local SAPIC Structure with a processor
        object declared in the namespace using the Device statement,
        when the \_UID child object of the processor device
        evaluates to a numeric value, by matching the numeric value
        with this field.
   - 
      - ACPI Processor UID String
      - >=1
      - 16
      - OSPM associates the Local SAPIC Structure with a processor
        object declared in the namespace using the Device statement,
        when the \_UID child object of the processor device
        evaluates to a string, by matching the string with this
        field. This value is stored as a null-terminated ASCII string.


.. _platform-interrupt-source-structure:

Platform Interrupt Source Structure
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

The Platform Interrupt Source structure is used to communicate which I/O
SAPIC interrupt inputs are connected to the platform interrupt sources.

Platform Management Interrupts (PMIs) are used to invoke platform
firmware to handle various events (similar to SMI in IA-32). The Intel®
ItaniumTM architecture permits the I/O SAPIC to send a vector value in
the interrupt message of the PMI type. This value is specified in the
I/O SAPIC Vector field of the Platform Interrupt Sources Structure.

INIT messages cause processors to soft reset.

If a platform can generate an interrupt after correcting platform errors
(e.g., single bit error correction), the interrupt input line used to
signal such corrected errors is specified by the Global System Interrupt
field in the following table. Some systems may restrict the retrieval of
corrected platform error information to a specific processor. In such
cases, the firmware indicates the processor that can retrieve the
corrected platform error information through the Processor ID and EID
fields in the structure below. OSPM is required to program the I/O SAPIC
redirection table entries with the Processor ID, EID values specified by
the ACPI system firmware. On platforms where the retrieval of corrected
platform error information can be performed on any processor, the
firmware indicates this capability by setting the CPEI Processor
Override flag in the Platform Interrupt Source Flags field of the
structure below. If the CPEI Processor Override Flag is set, OSPM uses
the processor specified by Processor ID, and EID fields of the structure
below only as a target processor hint and the error retrieval can be
performed on any processor in the system. However, firmware is required
to specify valid values in Processor ID, EID fields to ensure backward
compatibility.

If the CPEI Processor Override flag is clear, OSPM may reject a ejection
request for the processor that is targeted for the corrected platform
error interrupt. If the CPEI Processor Override flag is set, OSPM can
retarget the corrected platform error interrupt to a different processor
when the target processor is ejected.

Note that the \_MAT object can return a buffer containing Platform
Interrupt Source Structure entries. It is allowed for such an entry to
refer to a Global System Interrupt that is already specified by a
Platform Interrupt Source Structure provided through the static MADT
table, provided the value of platform interrupt source flags are
identical.

Refer to the ItaniumTM Processor Family System Abstraction Layer (SAL)
Specification for details on handling the Corrected Platform Error
Interrupt.

.. list-table:: Platform Interrupt Source Structure
   :name: platform-interrupt-source-structure-1
   :widths: 15 10 10 65

   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - Type
      - 1
      - 0
      - 8 Platform Interrupt Source structure
   - 
      - Length
      - 1
      - 1
      - 16
   - 
      - Flags
      - 2
      - 2
      - MPS INTI flags. See __ for a description of this field.
   - 
      - Interrupt Type
      - 1
      - 4
      - 1 PMI | 2 INIT | 3 Corrected Platform Error Interrupt. All other values are reserved.
   - 
      - Processor ID
      - 1
      - 5
      - Processor ID of destination.
   - 
      - Processor EID
      - 1
      - 6
      - Processor EID of destination.
   - 
      - I/O SAPIC Vector
      - 1
      - 7
      - Value that OSPM must use to program the vector field of the
        I/O SAPIC redirection table entry for entries with the PMI
        interrupt type.
   - 
      - Global System Interrupt
      - 4
      - 8
      - The Global System Interrupt that this platform interrupt will signal.
   - 
      - Platform Interrupt Source Flags
      - 4
      - 12
      - Platform Interrupt Source Flags. See Platform Interrupt
        Source Flags for a description of this field
	  

.. list-table:: Platform Interrupt Source Flags
   :name: platform-interrupt-source-flags
   :widths: 25 10 10 55
	
   - 
      - **Platform Interrupt Source Flags**
      - **Bit Length**
      - **Bit Offset**
      - **Description**
   - 
      - CPEI Processor Override
      - 1
      - 0
      - When set, indicates that retrieval of error information is
        allowed from any processor and OSPM is to use the
        information provided by the processor ID, EID fields of the
        Platform Interrupt Source Structure as a target processor hint.
   - 
      - *Reserved*
      - 31
      - 1
      - Must be zero.
		 

.. _processor-local-x2apic-structure:

Processor Local x2APIC Structure
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

The Processor X2APIC structure is very similar to the processor local
APIC structure. When using the X2APIC interrupt model, logical
processors are required to have a processor device object in the DSDT
and must convey the processor's APIC information to OSPM using the
Processor Local X2APIC structure.

-  [Compatibility note] On some legacy OSes, Logical processors with
   APIC ID values less than 255 (whether in XAPIC or X2APIC mode) must
   use the Processor Local APIC structure to convey their APIC
   information to OSPM, and those processors must be declared in the
   DSDT using the Processor() keyword. Logical processors with APIC ID
   values 255 and greater must use the Processor Local x2APIC structure
   and be declared using the Device() keyword. See :ref:`processor-declare-processor`
   "Processor (Declare Processor)" for more information.

OSPM does not expect the information provided in this table to be
updated if the processor information changes during the lifespan of an
OS boot. While in the sleeping state, logical processors must not be
added or removed, nor can their X2APIC ID or x2APIC Flags change. When a
logical processor is not present, the processor local X2APIC information
is either not reported or flagged as disabled.

The format of x2APIC structure is listed in :ref:`processor-local-x2apic-structure` .

.. list-table:: Processor Local x2APIC Structure
   :name: processor-local-x2apic-structure-1
   :widths: 15 10 10 65
	  
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - Type
      - 1
      - 0
      - 9 Processor Local x2APIC structure
   - 
      - Length
      - 1
      - 1
      - 16
   - 
      -  *Reserved*
      - 2
      - 2
      - Reserved - Must be zero
   - 
      - X2APIC ID
      - 4
      - 4
      - The processor's local x2APIC ID.
   - 
      - Flags
      - 4
      - 8
      - Same as Local APIC flags. See Local APIC
        Flags for a description of this field.
   - 
      - ACPI Processor UID
      - 4
      - 12
      - OSPM associates the X2APIC Structure with a processor object
        declared in the namespace using the Device statement, when
        the \_UID child object of the processor device evaluates to
        a numeric value, by matching the numeric value with this field.


.. _local-x2apic-nmi-structure:

Local x2APIC NMI Structure
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

The Local APIC NMI and Local x2APIC NMI structures describe the
interrupt input (LINTn) that NMI is connected to for each of the logical
processors in the system where such a connection exists. Each NMI
connection to a processor requires a separate NMI structure. This
information is needed by OSPM to enable the appropriate APIC entry.

NMI connection to a logical processor with local x2APIC ID 255 and
greater requires an X2APIC NMI structure. NMI connection to a logical
processor with an x2APIC ID less than 255 requires a Local APIC NMI
structure. For example, if the platform contains 8 logical processors
with x2APIC IDs 0-3 and 256-259 and NMI is connected LINT1 for processor
3, 2, 256 and 257 then two Local APIC NMI entries and two X2APIC NMI
entries must be provided in the MADT.

The Local APIC NMI structure is used to specify global LINTx for all
processors if all logical processors have x2APIC ID less than 255. If
the platform contains any logical processors with an x2APIC ID of 255 or
greater then the Local X2APIC NMI structure must be used to specify
global LINTx for ALL logical processors. The format of x2APIC NMI
structure is listed in :ref:`local-x2apic-nmi-structure` .

.. list-table:: Local x2APIC NMI Structure
   :name: local-x2apic-nmi-structure-1
   :widths: 15 10 10 65
   
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - Type
      - 1
      - 0
      - 0AH Local x2APIC NMI Structure
   - 
      - Length
      - 1
      - 1
      - 12
   - 
      - Flags
      - 2
      - 2
      - Same as MPS INTI flags. See MPS INTI
        Flags For a description of this field.
   - 
      - ACPI Processor UID
      - 4
      - 4
      - UID corresponding to the ID listed in the processor Device
        object. A value of 0xFFFFFFFF signifies that this applies to
        all processors in the machine.
   - 
      - Local x2APIC LINT#
      - 1
      - 8
      - Local x2APIC interrupt input LINTn to which NMI is connected.
   - 
      - *Reserved*
      - 3
      - 9
      - Reserved - Must be zero.


.. _apic-global-system-interrupts:

.. figure:: Images/ACPI_Software_Programming_Model-4.png

   APIC-Global System Interrupts
   

.. _gic-cpu-interface-gicc-structure:

GIC CPU Interface (GICC) Structure
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

In the GIC interrupt model, logical processors are required to have a
Processor Device object in the DSDT, and must convey each processor's
GIC information to the OS using the GICC structure.

The format of the GICC structure is shown in the following table. 

.. list-table:: GICC Structure
   :name: gicc-structure
   :widths: 15 10 10 65
      
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - Type
      - 1
      - 0
      - 0xB GICC structure
   - 
      - Length
      - 1
      - 1
      - 80
   - 
      - *Reserved*
      - 2
      - 2
      - Reserved - Must be zero
   - 
      - CPU Interface Number
      - 4
      - 4
      - GIC's CPU Interface Number. In GICv1/v2 implementations, this
        value matches the bit index of the associated processor in
        the GIC distributor's GICD_ITARGETSR register.
        For GICv3/4 implementations this field must be provided by
        the platform, if compatibility mode is supported.
        If it is not supported by the implementation, then this
        field must be zero.
   - 
      - ACPI Processor UID
      - 4
      - 8
      - The OS associates this GICC Structure with a processor device
        object in the namespace when the \_UID child object of the
        processor device evaluates to a numeric value that matches
        the numeric value in this field.
   - 
      - Flags
      - 4
      - 12
      - See GICC CPU Interface Flags.
   - 
      - Parking Protocol Version
      - 4
      - 16
      - Version of the ARM-Processor Parking Protocol implemented.
        See *http://uefi.org/acpi.* The document link is listed
        under "Multiprocessor Startup for ARM Platforms"
        For systems that support PSCI exclusively and do not support
        the parking protocol, this field must be set to 0.
   - 
      - Performance Interrupt GSIV
      - 4
      - 20
      - The GSIV used for Performance Monitoring Interrupts
   - 
      - Parked Address
      - 8
      - 24
      - The 64-bit physical address of the processor's Parking Protocol mailbox
   - 
      - Physical Base Address
      - 8
      - 32
      - On GICv1/v2 systems and GICv3/4 systems in GICv2
        compatibility mode, this field holds the 64-bit physical
        address at which the processor can access this GIC CPU
        Interface. If provided here, the "Local Interrupt Controller
        Address" field in the MADT must be ignored by the OSPM.
   - 
      - GICV
      - 8
      - 40
      - Address of the GIC virtual CPU interface registers. If the
        platform is not presenting a GICv2 with virtualization
        extensions this field can be 0.
   - 
      - GICH
      - 8
      - 48
      - Address of the GIC virtual interface control block registers.
        If the platform is not presenting a GICv2 with
        virtualization extensions this field can be 0.
   - 
      - VGIC Maintenance interrupt
      - 4
      - 56
      - GSIV for Virtual GIC maintenance interrupt
   - 
      - GICR Base Address
      - 8
      - 60
      - On systems supporting GICv3 and above, this field holds the
        64-bit physical address of the associated Redistributor. If
        all of the GIC Redistributors are in the always-on power
        domain, GICR structures should be used to describe the
        Redistributors instead, and this field must be set to 0. If
        a GICR structure is present in the MADT then this field must
        be ignored by the OSPM.
   - 
      - MPIDR
      - 8
      - 68
      - This fields follows the MPIDR formatting of ARM architecture.
        If ARMv7 architecure is used then the format must be::
		
          Bits [63:24] Must be zero
          Bits [23:16] Aff2 : Match Aff2 of target processor MPIDR
          Bits [15:8] Aff1 : Match Aff1 of target processor MPIDR
          Bits [7:0] Aff0 : Match Aff0 of target processor MPIDR
          For platforms implementing ARMv8 the format must be:
          Bits [63:40] Must be zero
          Bits [39:32] Aff3 : Match Aff3 of target processor MPIDR
          Bits [31:24] Must be zero
          Bits [23:16] Aff2 : Match Aff2 of target processor MPIDR
          Bits [15:8] Aff1 : Match Aff1 of target processor MPIDR
          Bits [7:0] Aff0 : Match Aff0 of target processor MPIDR
		
   - 
      - Processor Power Efficiency Class
      - 1
      - 76
      - Describes the relative power efficiency of the associated
        processor. Lower efficiency class numbers are more efficient
        than higher ones (e.g. efficiency class 0 should be treated
        as more efficient than efficiency class 1).
        However, absolute values of this number have no meaning: 2
        isn't necessarily half as efficient as 1.
   - 
      - *Reserved*
      - 1
      - 77
      - Must be zero.
   - 
      - SPE overflow Interrupt
      - 2
      - 78
      - Statistical Profiling Extension buffer overflow GSIV. This
        interrupt is a level triggered PPI. Zero if SPE is not
        supported by this processor.
			

.. list-table:: GICC CPU Interface Flags
   :name: gicc-cpu-interface-flags
   :widths: 15 10 10 65
   
   - 
      - **GIC Flags**
      - **Bit Length**
      - **Bit Offset**
      - **Description**
   - 
      - Enabled
      - 1
      - 0
      - If zero, this processor is unusable, and the operating system
        support will not attempt to use it.
   - 
      - Performance Interrupt Mode
      - 1
      - 1
      - 0 - Level-triggered | 1 - Edge-Triggered
   - 
      - VGIC Maintenance interrupt Mode Flags
      - 1
      - 2
      - 0 - Level-triggered | 1 - Edge-Triggered
   - 
      - *Reserved*
      - 29
      - 3
      - Must be zero.


.. _gic-distributor-gicd-structure:

GIC Distributor (GICD) Structure
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

ACPI represents all wired interrupts as "flat" values known as global
system interrupts (GSIVs) as described in :ref:`global-system-interrupts` . On
ARM-based systems the Generic Interrupt Controller (GIC) manages
interrupts on the system. Each interrupt is identified in the GIC by an
interrupt identifier (INTID). ACPI GSIVs map one to one to GIC INTIDs
for peripheral interrupts, whether shared (SPI) or private (PPI). The
GIC distributor structure describes the GIC distributor to the OS. One,
and only one, GIC distributor structure must be present in the MADT for
an ARM based system.

The format of the GICD structure is listed in :ref:`gicd-structure` .

.. list-table:: GICD Structure
   :name: gicd-structure
   :widths: 15 10 10 65
   
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - Type
      - 1
      - 0
      - 0xC GICD structure
   - 
      - Length
      - 1
      - 1
      - 24
   - 
      - *Reserved*
      - 2
      - 2
      - Reserved - Must be zero
   - 
      - GIC ID
      - 4
      - 4
      - This GIC Distributor's hardware ID
   - 
      - Physical Base Address
      - 8
      - 8
      - The 64-bit physical address for this Distributor
   - 
      - System Vector Base
      - 4
      - 16
      - Reserved - Must be zero
   - 
      - GIC version
      - 1
      - 20
      - 0x00: No GIC version is specified, fall back to hardware discovery for GIC version | 
        0x01: GICv1 | 
        0x02: GICv2 | 
        0x03: GICv3 | 
        0x04: GICv4 | 
        0x05-0xFF, Reserved for future use.  
   - 
      - *Reserved*
      - 3
      - 21
      - Must be zero
		 

.. _gic-msi-frame-structure:

GIC MSI Frame Structure
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

Each GICv2m MSI frame consists of a 4k page which includes registers to
generate message signaled interrupts to an associated GIC distributor.
The frame also includes registers to discover the set of distributor
lines which may be signaled by MSIs from that frame. A system may have
multiple MSI frames, and separate frames may be defined for secure and
non-secure access. This structure must only be used to describe
non-secure MSI frames.

The format of the GIC MSI Frame Structure is listed in :ref:`gic-msi-frame-structure` .

.. list-table:: GIC MSI Frame Structure
   :name: gic-msi-frame-structure-1
   :widths: 15 10 10 65
      
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - Type
      - 1
      - 0
      - 0xD GIC MSI Frame structure
   - 
      - Length
      - 1
      - 1
      - 24
   - 
      - *Reserved*
      - 2
      - 2
      - Reserved - Must be zero
   - 
      - GIC MSI Frame ID
      - 4
      - 4
      - GIC MSI Frame ID. In a system with multiple GIC MSI frames,
        this value must be unique to each one.
   - 
      - Physical Base Address
      - 8
      - 8
      - The 64-bit physical address for this MSI Frame
   - 
      - Flags
      - 4
      - 16
      - GIC MSI Frame Flags. See :ref:`gic-msi-frame-structure`
   - 
      - SPI Count
      - 2
      - 20
      - SPI Count used by this frame. Unless the SPI Count Select
        flag is set to 1 this value should match the lower 16 bits
        of the MSI_TYPER register in the frame.
   - 
      - SPI Base
      - 2
      - 22
      - SPI Base used by this frame. Unless the SPI Base Select flag
        is set to 1 this value should match the upper 16 bits of the
        MSI_TYPER register in the frame.


.. list-table:: GIC MSI Frame Flags
   :name: gic-msi-frame-flags
   :widths: 15 10 10 65
	  
   - 
      - **GIC MSI Frame Flags**
      - **Bit Length**
      - **Bit Offset**
      - **Description**
   - 
      - SPI Count/Base Select
      - 1
      - 0
      - 0: The SPI Count and Base fields should be ignored, and the
        actual values should be queried from the MSI_TYPER register
        in the associated GIC MSI frame. | 
        1: The SPI Count and Base values override the values
        specified in the MSI_TYPER register in the associated GIC
        MSI frame.
   - 
      - Reserved
      - 31
      - 1
      - Must be zero.


.. _gic-redistributor-gicr-structure:

GIC Redistributor (GICR) Structure
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

The GICR Structure is described in :ref:`gicr-structure`. This structure enables
the discovery of GIC Redistributor base addresses by providing the
Physical Base Address of a page range containing the GIC Redistributors.
More than one GICR Structure may be presented in the MADT. GICR
structures should only be used when describing GIC implementations which
conform to version 3 or higher of the GIC architecture and which place
all Redistributors in the always-on power domain.When a GICR structure
is presented, the OSPM must ignore the GICR Base Address field of the
GICC structures (see the following table). 

.. list-table:: GICR Structure
   :name: gicr-structure
   :widths: 15 10 10 65
   
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - Type
      - 1
      - 0
      - 0xE GICR structure
   - 
      - Length
      - 1
      - 1
      - 16
   - 
      - Reserved
      - 2
      - 2
      - Reserved - Must be zero
   - 
      - Discovery Range Base Address
      - 8
      - 4
      - The 64-bit physical address of a page range containing all
        GIC Redistributors
   - 
      - Discovery Range Length
      - 4
      - 12
      - Length of the GIC Redistributor Discovery page range.
		 

.. _gic-interrupt-translation-service-its-structure:

GIC Interrupt Translation Service (ITS) Structure
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

The GIC ITS is optionally supported in GICv3/v4 implementations. The
format of the GIC ITS Structure is listed in :ref:`gic-its-structure` :

.. list-table:: GIC ITS Structure
   :name: gic-its-structure
   :widths: 15 10 10 65
   
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - Type
      - 1
      - 0
      - 0xF GIC ITS structure
   - 
      - Length
      - 1
      - 1
      - 20
   - 
      - Reserved
      - 2
      - 2
      - Reserved - Must be zero
   - 
      - GIC ITS ID
      - 4
      - 4
      - GIC ITS ID. In a system with multiple GIC ITS units, this
        value must be unique to each one.
   - 
      - Physical Base Address
      - 8
      - 8
      - The 64-bit physical address for the Interrupt Translation Service
   - 
      - Reserved
      - 4
      - 16
      - Reserved - Must be zero
		 

.. _global-system-interrupts:

Global System Interrupts
#########################

Global System Interrupts can be thought of as ACPI Plug and Play IRQ
numbers. They are used to virtualize interrupts in tables and in ASL
methods that perform resource allocation of interrupts. Do not confuse
global system interrupts with ISA IRQs although in the case of the IA-PC
8259 interrupts they correspond in a one-to-one fashion.

There are two interrupt models used in ACPI-enabled systems.

The first model is the APIC model. In the APIC model, the number of
interrupt inputs supported by each I/O APIC can vary. OSPM determines
the mapping of the Global System Interrupts by determining how many
interrupt inputs each I/O APIC supports and by determining the global
system interrupt base for each I/O APIC as specified by the I/O APIC
Structure. OSPM determines the number of interrupt inputs by reading the
Max Redirection register from the I/O APIC. The global system interrupts
mapped to that I/O APIC begin at the global system interrupt base and
extending through the number of interrupts specified in the Max
Redirection register. This mapping is depicted in :ref:`apic-global-system-interrupts` .

There is exactly one I/O APIC structure per I/O APIC in the system.

.. _global-system-interrupts-1:

.. figure:: Images/ACPI_Software_Programming_Model-5.png

   8259 - Global System Interrupts

The other interrupt model is the standard AT style mentioned above which
uses ISA IRQs attached to a master slave pair of 8259 PICs. The system
vectors correspond to the ISA IRQs. The ISA IRQs and their mappings to
the 8259 pair are part of the AT standard and are well defined. This
mapping is depicted in the figure above.

.. _smart-battery-table-sbst:

Smart Battery Table (SBST)
####################################

If the platform supports batteries as defined by the Smart Battery
Specification 1.0 or 1.1, then an Smart Battery Table (SBST) is present.
This table indicates the energy level trip points that the platform
requires for placing the system into the specified sleeping state and
the suggested energy levels for warning the user to transition the
platform into a sleeping state. Notice that while Smart Batteries can
report either in current (mA/mAh) or in energy (mW/mWh), OSPM must set
them to operate in energy (mW/mWh) mode so that the energy levels
specified in the SBST can be used. OSPM uses these tables with the
capabilities of the batteries to determine the different trip points.
For more precise definitions of these levels, see :ref:`battery-gas-gauge`

.. list-table:: Smart Battery Description Table (SBST) Format
   :name: smart-battery-description-table-sbst-format
   :widths: 15 10 10 65
      
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - Header
      -  
      -  
      -  
   - 
      -  Signature
      - 4
      - 0
      - 'SBST' Signature for the Smart Battery Description Table.
   - 
      -  Length
      - 4
      - 4
      - Length, in bytes, of the entire SBST
   - 
      -  Revision
      - 1
      - 8
      - 1
   - 
      -  Checksum
      - 1
      - 9
      - Entire table must sum to zero.
   - 
      -  OEMID
      - 6
      - 10
      - OEM ID
   - 
      -  OEM Table ID
      - 8
      - 16
      - For the SBST, the table ID is the manufacturer model ID.
   - 
      -  OEM Revision
      - 4
      - 24
      - OEM revision of SBST for supplied OEM Table ID.
   - 
      -  Creator ID
      - 4
      - 28
      - Vendor ID of utility that created the table. For tables
        containing Definition Blocks, this is the ID for the ASL Compiler.
   - 
      -  Creator Revision
      - 4
      - 32
      - Revision of utility that created the table. For tables
        containing Definition Blocks, this is the revision for the
        ASL Compiler.
   - 
      - Warning Energy Level
      - 4
      - 36
      - OEM suggested energy level in milliWatt-hours (mWh) at which
        OSPM warns the user.
   - 
      - Low Energy Level
      - 4
      - 40
      - OEM suggested platform energy level in mWh at which OSPM will
        transition the system to a sleeping state.
   - 
      - Critical Energy Level
      - 4
      - 44
      - OEM suggested platform energy level in mWh at which OSPM
        performs an emergency shutdown.
			

.. _embedded-controller-boot-resources-table-ecdt:

Embedded Controller Boot Resources Table (ECDT)
#########################################################

This optional table provides the processor-relative, translated
resources of an Embedded Controller. The presence of this table allows
OSPM to provide Embedded Controller operation region space access before
the namespace has been evaluated. If this table is not provided, the
Embedded Controller region space will not be available until the
Embedded Controller device in the AML namespace has been discovered and
enumerated. The availability of the region space can be detected by
providing a \_REG method object underneath the Embedded Controller
device.

.. list-table:: Embedded Controller Boot Resources Table Format
   :name: embedded-controller-boot-resources-table-format
   :widths: 15 10 10 65
      
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - Header
      -  
      -  
      -  
   - 
      -  Signature
      - 4
      - 0
      - 'ECDT' Signature for the Embedded Controller Table.
   - 
      -  Length
      - 4
      - 4
      - Length, in bytes, of the entire Embedded Controller Table
   - 
      -  Revision
      - 1
      - 8
      - 1
   - 
      -  Checksum
      - 1
      - 9
      - Entire table must sum to zero.
   - 
      -  OEMID
      - 6
      - 10
      - OEM ID
   - 
      -  OEM Table ID
      - 8
      - 16
      - For the Embedded Controller Table, the table ID is the
        manufacturer model ID.
   - 
      -  OEM Revision
      - 4
      - 24
      - OEM revision of Embedded Controller Table for supplied OEM
        Table ID.
   - 
      -  Creator ID
      - 4
      - 28
      - Vendor ID of utility that created the table. For tables
        containing Definition Blocks, this is the ID for the ASL
        Compiler.
   - 
      -  Creator Revision
      - 4
      - 32
      - Revision of utility that created the table. For tables
        containing Definition Blocks, this is the revision for the
        ASL Compiler.
   - 
      - EC_CONTROL
      - 12
      - 36
      - Contains the processor relative address, represented in
        Generic Address Structure format, of the Embedded
        Controller Command/Status register.
        | Note: Only System I/O space and System Memory space are
        valid for values for Address_Space_ID.
   - 
      - EC_DATA
      - 12
      - 48
      - Contains the processor-relative address, represented in
        Generic Address Structure format, of the Embedded
        Controller Data register.
        | Note: Only System I/O space and System Memory space are
        valid for values for Address_Space_ID.
   - 
      - UID
      - 4
      - 60
      - Unique ID-Same as the value returned by the \_UID under the
        device in the namespace that represents this embedded
        controller.
   - 
      - GPE_BIT
      - 1
      - 64
      - The bit assignment of the SCI interrupt within the GPEx_STS
        register of a GPE block described in the FADT that the
        embedded controller triggers.
   - 
      - EC_ID
      - Variable
      - 65
      - ASCII, null terminated, string that contains a fully
        qualified reference to the namespace object that is this
        embedded controller device (for example,
        "\\_SB.PCI0.ISA.EC"). Quotes are omitted in the data field.
			
ACPI OSPM implementations supporting Embedded Controller devices must
also support the ECDT. ACPI 1.0 OSPM implementation will not recognize
or make use of the ECDT. The following example code shows how to detect
whether the Embedded Controller operation regions are available in a
manner that is backward compatible with prior versions of ACPI/OSPM.

.. code-block:: c


    Device(EC0)
    {
        Name(REGC,Ones)
        Method(_REG,2)
        {
            If(Arg0 == 3)
            {
                REGC = Arg1
            }
        }
    }

    Method(ECAV,0)
    {
        If (REGC == Ones)
        {
            If (_REV >=2)
            {
                Return(One)
            }
            Else
            {
                Return(Zero)
            }
        }
        Else
        {
            Return(REGC)
        }
    }

To detect the availability of the region, call the ECAV method. For
example:

 
.. code-block:: 

    If (\_SB.PCI0.EC0.ECAV())
    {
        //...regions are available...
    }
    else
    {
        //...regions are not available...
    }


.. _system-resource-affinity-table-srat:

System Resource Affinity Table (SRAT)
###############################################

This optional table provides information that allows OSPM to associate
the following types of devices with system locality / proximity domains
and clock domains:

-  processors,
-  memory ranges (including those provided by hot-added memory devices),
   and
-  generic initiators (e.g. heterogeneous processors and accelerators,
   GPUs, and I/O devices with integrated compute or DMA engines).

On NUMA platforms, SRAT information enables OSPM to optimally configure
the operating system during a point in OS initialization when evaluation
of objects in the ACPI Namespace is not yet possible.

OSPM evaluates the SRAT only during OS initialization. The Local APIC ID
/ Local SAPIC ID / Local x2APIC ID or the GICC ACPI Processor UID of all
processors started at boot time must be present in the SRAT. If the
Local APIC ID / Local SAPIC ID / Local x2APIC ID or the GICC ACPI
Processor UID of a dynamically added processor is not present in the
SRAT, a \_PXM object must exist for the processor's device or one of its
ancestors in the ACPI Namespace.

**Note**: SRAT is the place where proximity domains are defined, and \_PXM
provides a mechanism to associate a device object (and its children) to
an SRAT-defined proximity domain.

See :ref:`pxm-proximity`  (_PXM
Proximity) for more information.

.. list-table:: Static Resource Affinity Table Format
   :name: static-resource-affinity-table-format
   :widths: 15 10 10 65
      
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - Header
      -  
      -  
      -  
   - 
      -  Signature
      - 4
      - 0
      - 'SRAT'. Signature for the System Resource Affinity Table.
   - 
      -  Length
      - 4
      - 4
      - Length, in bytes, of the entire SRAT. The length implies the
        number of Entry fields at the end of the table
   - 
      -  Revision
      - 1
      - 8
      - 3
   - 
      -  Checksum
      - 1
      - 9
      - Entire table must sum to zero.
   - 
      -  OEMID
      - 6
      - 10
      - OEM ID.
   - 
      -  OEM Table ID
      - 8
      - 16
      - For the System Resource Affinity Table, the table ID is the
        manufacturer model ID.
   - 
      -  OEM Revision
      - 4
      - 24
      - OEM revision of System Resource Affinity Table for supplied OEM Table ID.
   - 
      -  Creator ID
      - 4
      - 28
      - Vendor ID of utility that created the table.
   - 
      -  Creator Revision
      - 4
      - 32
      - Revision of utility that created the table.
   - 
      -  *Reserved*
      - 4
      - 36
      - Reserved to be 1 for backward compatibility
   - 
      -  *Reserved*
      - 8
      - 40
      - Reserved
   - 
      - Static Resource Allocation Structure[n]
      - ---
      - 48
      - A list of static resource allocation structures for the
        platform. See Processor Local APIC/SAPIC Affinity
        Structure, Memory Affinity Structure, Processor Local x2APIC
        Affinity Structure, and GICC Affinity Structure. 
		

.. _processor-local-apicsapic-affinity-structure:

Processor Local APIC/SAPIC Affinity Structure
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

The Processor Local APIC/SAPIC Affinity structure provides the
association between the APIC ID or SAPIC ID/EID of a processor and the
proximity domain to which the processor belongs. See the Processor Local APIC/SAPIC Affinity structure.

.. list-table:: Processor Local APIC/SAPIC Affinity Structure
   :name: processor-local-apicsapic-affinity-structure-1
   :widths: 15 10 10 65
      
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - Type
      - 1
      - 0
      - 0 Processor Local APIC/SAPIC Affinity Structure
   - 
      - Length
      - 1
      - 1
      - 16
   - 
      - Proximity Domain [7:0]
      - 1
      - 2
      - Bit [7:0] of the proximity domain to which the processor belongs.
   - 
      - APIC ID
      - 1
      - 3
      - The processor local APIC ID.
   - 
      - Flags
      - 4
      - 4
      - Flags - Processor Local APIC/SAPIC Affinity Structure. See Processor Local APIC/SAPIC Affinity Structure for a description of this field.
   - 
      - Local SAPIC EID
      - 1
      - 8
      - The processor local SAPIC EID.
   - 
      - Proximity Domain [31:8]
      - 3
      - 9
      - Bit [31:8] of the proximity domain to which the processor belongs.
   - 
      - Clock Domain
      - 4
      - 12
      - The clock domain to which the processor belongs. See \_CDM (Clock Domain).
		 
			
.. list-table:: Flags - Processor Local APIC/SAPIC Affinity Structure
   :name: flags---processor-local-apicsapic-affinity-structure
   :widths: 15 10 10 65
   
   - 
      - **Field**
      - **Bit Length**
      - **Bit Offset**
      - **Description**
   - 
      - Enabled
      - 1
      - 0
      - If clear, the OSPM ignores the contents of the Processor
        Local APIC/SAPIC Affinity Structure. This allows system
        firmware to populate the SRAT with a static number of
        structures but only enable them as necessary.
   - 
      - *Reserved*
      - 31
      - 1
      - Must be zero.
		

.. _memory-affinity-structure:

Memory Affinity Structure
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

The Memory Affinity structure provides the following topology
information statically to the operating system:

-  The association between a range of memory and the proximity domain to
   which it belongs
-  Information about whether the range of memory can be hot-plugged. 

See the table below for more details. 

.. list-table:: Memory Affinity Structure
   :name: memory-affinity-structure-1
   :widths: 15 10 10 65
   
   - 
      - Field
      - Byte Length
      - Byte Offset
      - Description
   - 
      - Type
      - 1
      - 0
      - 1 Memory Affinity Structure
   - 
      - Length
      - 1
      - 1
      - 40
   - 
      - Proximity Domain
      - 4
      - 2
      - Integer that represents the proximity domain to which the
        "range of memory" belongs.
   - 
      - Reserved
      - 2
      - 6
      - Reserved
   - 
      - Base Address Low
      - 4
      - 8
      - Low 32 Bits of the Base Address of the memory range
   - 
      - Base Address High
      - 4
      - 12
      - High 32 Bits of the Base Address of the memory range
   - 
      - Length Low
      - 4
      - 16
      - Low 32 Bits of the length of the memory range.
   - 
      - Length High
      - 4
      - 20
      - High 32 Bits of the length of the memory range.
   - 
      - Reserved
      - 4
      - 24
      - Reserved
   - 
      - Flags
      - 4
      - 28
      - Flags - Memory Affinity Structure. Indicates whether the region of memory is enabled and can be hot plugged. See the		corresponding table below for more details. 
   - 
      - *Reserved*
      - 8
      - 32
      - Reserved
		 

.. list-table:: Flags - Memory Affinity Structure
   :name: flags---memory-affinity-structure
   :widths: 15 10 10 65
   
   - 
      - **Field**
      - **Bit Length**
      - **Bit Offset**
      - **Description**
   - 
      - Enabled
      - 1
      - 0
      - If clear, the OSPM ignores the contents of the Memory
        Affinity Structure. This allows system firmware to populate
        the SRAT with a static number of structures but only enable
        then as necessary.
   - 
      - Hot Pluggable
      - 1
      - 1
      - The information conveyed by this bit depends on the value of
        the Enabled bit.
        If the Enabled bit is set and the Hot Pluggable bit is also
        set. The system hardware supports hot-add and hot-remove of
        this memory region
        If the Enabled bit is set and the Hot Pluggable bit is
        clear, the system hardware does not support hot-add or
        hot-remove of this memory region.
        If the Enabled bit is clear, the OSPM will ignore the
        contents of the Memory Affinity Structure
   - 
      - NonVolatile
      - 1
      - 2
      - If set, the memory region represents Non-Volatile memory
   - 
      - *Reserved*
      - 29
      - 3
      - Must be zero.


.. _processor-local-x2apic-affinity-structure:

Processor Local x2APIC Affinity Structure
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

The Processor Local x2APIC Affinity structure provides the association
between the local x2APIC ID of a processor and the proximity domain to
which the processor belongs. :ref:`processor-local-x2apic-affinity-structure`  provides the
details of the Processor Local x2APIC Affinity structure.

.. list-table:: Processor Local x2APIC Affinity Structure
   :name: processor-local-x2apic-affinity-structure-1
   :widths: 15 10 10 65
	  
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - Type
      - 1
      - 0
      - 2 Processor Local x2APIC Affinity Structure
   - 
      - Length
      - 1
      - 1
      - 24
   - 
      - *Reserved*
      - 2
      - 2
      - Reserved - Must be zero
   - 
      - Proximity Domain
      - 4
      - 4
      - The proximity domain to which the logical processor belongs.
   - 
      - X2APIC ID
      - 4
      - 8
      - The processor local x2APIC ID.
   - 
      - Flags
      - 4
      - 12
      - Same as Processor Local APIC/SAPIC Affinity Structure flags. See the corresponding table below for a description of this field.
   - 
      - Clock Domain
      - 4
      - 16
      - The clock domain to which the logical processor belongs. See \_CDM (Clock Domain). 
   - 
      - *Reserved*
      - 4
      - 20
      - Reserved.
		 

On x86-based platforms, the OSPM uses the Hot Pluggable bit to
determine whether it should shift into PAE mode to allow for insertion
of hot-plug memory with physical addresses over 4 GB.


.. _gicc-affinity-structure:

GICC Affinity Structure
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

The GICC Affinity Structure provides the association between the ACPI
Processor UID of a processor and the proximity domain to which the
processor belongs. :ref:`gicc-affinity-structure`  provides the
details of the GICC Affinity structure.

.. list-table:: GICC Affinity Structure
   :name: gicc-affinity-structure-1
   :widths: 15 10 10 65
   
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - Type
      - 1
      - 0
      - 3 GICC Affinity Structure.
   - 
      - Length
      - 1
      - 1
      - 18
   - 
      - Proximity Domain
      - 4
      - 2
      - The proximity domain to which the logical processor belongs.
   - 
      - ACPI Processor UID
      - 4
      - 6
      - The ACPI Processor UID of the associated GICC.
   - 
      - Flags
      - 4
      - 10
      - Flags - GICC Affinity Structure. See the corresponding table below for a description of this field.
   - 
      - Clock Domain
      - 4
      - 14
      - The clock domain to which the logical processor belongs. See \_CDM (Clock Domain). 
			

.. list-table:: Flags - GICC Affinity Structure
   :name: flags-gicc-affinity-structure
   :widths: 15 10 10 65
   
   - 
      - **Field**
      - **Bit Length**
      - **Bit Offset**
      - **Description**
   - 
      - Enabled
      - 1
      - 0
      - If clear, the OSPM ignores the contents of the GICC Affinity
        Structure. This allows system firmware to populate the SRAT
        with a static number of structures but only enable them as necessary.
   - 
      - Reserved
      - 31
      - 1
      - Must be zero.


.. _gic-interrupt-translation-service-its-affinity-structure:

GIC Interrupt Translation Service (ITS) Affinity Structure
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

The GIC ITS Affinity Structure provides the association between a GIC
ITS and a proximity domain. This enables the OSPM to discover the memory
that is closest to the ITS, and use that in allocating its management
tables and command queue. The ITS is identified using an ID matching a
declaration of a GIC ITS in the MADT, see :ref:`gic-interrupt-translation-service-its-structure`
for details. The following table provides the details of the GIC ITS
Affinity structure.

.. list-table:: Architecture Specific Affinity Structure
   :name: architecture-specific-affinity-structure
   :widths: 15 10 10 65
	  
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - Type
      - 1
      - 0
      - 4 GIC ITS Affinity Structure
   - 
      - Length
      - 1
      - 1
      - 12
   - 
      - Proximity domain
      - 4
      - 2
      - Integer that represents the proximity domain to which the GIC ITS belongs to.
   - 
      - Reserved
      - 2
      - 6
      - Reserved must be zero
   - 
      - ITS ID
      - 4
      - 8
      - ITS ID matching a GIC ITS entry in the MADT
		 

.. _generic-initiator-affinity-structure:

Generic Initiator Affinity Structure
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

The Generic Initiator Affinity Structure provides the association
between a generic initiator and the proximity domain to which the
initiator belongs. See :ref:`generic-initiator-affinity-structure`  for details.

Support of Generic Initiator Affinity Structures by OSPM is optional,
and the platform may query whether the OS supports it via the \_OSC
method. See :ref:`platform-wide-ospm-capabilities` .

.. list-table:: Generic Initiator Affinity Structure
   :name: generic-initiator-affinity-structure-1
   :widths: 15 10 10 65
   
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - Type
      - 1
      - 0
      - 5 Generic Initiator Structure.
   - 
      - Length
      - 1
      - 1
      - 32
   - 
      - Reserved
      - 1
      - 2
      - Reserved and must be zero.
   - 
      - Device Handle Type
      - 1
      - 3
      - Device Handle Type::
	  
          0 - ACPI Device Handle
          1 - PCI Device Handle
          2-255 - Reserved
   - 
      - Proximity Domain
      - 4
      - 4
      - The proximity domain to which the generic initiator belongs.
   - 
      - Device Handle
      - 16
      - 8
      - Device Handle of the Generic Initiator. See Device Handle - ACPI for a
        description of the ACPI Device Handle, and Device Handle - PCI for a description of the PCI Device Handle.
   - 
      - Flags
      - 4
      - 24
      - Flags - Generic Initiator Affinity Structure. See the corresponding table below for a description of this field.
   - 
      - Reserved
      - 4
      - 28
      - Reserved and must be zero.
		 

.. list-table:: Device Handle - ACPI
   :name: device-handle-acpi
   :widths: 15 10 10 65
   
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - ACPI \_HID
      - 8
      - 0
      - The \_HID value
   - 
      - ACPI \_UID
      - 4
      - 8
      - The \_UID value
   - 
      - Reserved
      - 4
      - 12
      - Must be zero.
		 
		 
.. list-table:: Device Handle - PCI
   :name: device-handle---pci
   :widths: 15 10 10 65
   
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - PCI Segment
      - 2
      - 0
      - PCI segment number. For systems with fewer than 255 PCI buses, this number must be 0.
   - 
      - PCI BDF Number
      - 2
      - 2
      - PCI Bus Number (Bits 7:0 of Byte 2) | 
        PCI Device Number (Bits 7:3 of Byte 3) | 
        PCI Function Number (Bits 2:0 of Byte 3) 
   - 
      - Reserved
      - 12
      - 4
      - Must be zero
		 

.. list-table:: Flags - Generic Initiator Affinity Structure
   :name: flags---generic-initiator-affinity-structure
   :widths: 15 10 10 65
   
   - 
      - **Field**
      - **Bit Length**
      - **Bit Offset**
      - **Description**
   - 
      - Enabled
      - 1
      - 0
      - If clear, the OSPM ignores the contents of the Generic
        Initiator Affinity Structure. This allows system firmware to
        populate the SRAT with a static number of structures but
        only enable then as necessary.
   - 
      - Reserved
      - 31
      - 1
      - Must be zero.

**Note for Implementors**

If a generic device with coherent memory is attached to the system, it
is recommended to define affinity structures for both the device and
memory associated with the device. They both may have the same proximity
domain.


.. _system-locality-information-table-slit:

System Locality Information Table (SLIT)
#########################################

This optional table provides a matrix that describes the relative
distance (memory latency) between all System Localities, which are also
referred to as Proximity Domains. Systems employing a Non Uniform Memory
Access (NUMA) architecture contain collections of hardware resources
including for example, processors, memory, and I/O buses, that comprise
what is known as a "NUMA node". Processor accesses to memory or I/O
resources within the local NUMA node is generally faster than processor
accesses to memory or I/O resources outside of the local NUMA node.

The value of each Entry[i,j] in the SLIT table, where i represents a row
of a matrix and j represents a column of a matrix, indicates the
relative distances from System Locality / Proximity Domain i to every
other System Locality j in the system (including itself).

The i,j row and column values correlate to Proximity Domain values in
the System Resource Affinity Table (SRAT), and to values returned by
\_PXM objects in the ACPI namespace. See :ref:`system-resource-affinity-table-srat`  for
more information.

The entry value is a one-byte unsigned integer. The relative distance
from System Locality i to System Locality j is the i*N + j entry in the
matrix, where N is the number of System Localities. Except for the
relative distance from a System Locality to itself, each relative
distance is stored twice in the matrix. This provides the capability to
describe the scenario where the relative distances for the two
directions between System Localities is different.

The diagonal elements of the matrix, the relative distances from a
System Locality to itself are normalized to a value of 10. The relative
distances for the non-diagonal elements are scaled to be relative to 10.
For example, if the relative distance from System Locality i to System
Locality j is 2.4, a value of 24 is stored in table entry i*N+ j and in
j*N+ i, where N is the number of System Localities.

If one locality is unreachable from another, a value of 255 (0xFF) is
stored in that table entry. Distance values of 0-9 are reserved and have
no meaning.

.. list-table:: SLIT Format
   :name: slit-format
   :widths: 25 10 10 55
      
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - **Header**
      - 
      - 
      - 
   - 
      - Signature
      - 4
      - 0
      - 'SLIT'. Signature for the System Locality Distance Information Table.
   - 
      - Length
      - 4
      - 4
      - Length, in bytes, of the entire System Locality Distance Information Table.
   - 
      - Revision
      - 1
      - 8
      - 1
   - 
      - Checksum
      - 1
      - 9
      - Entire table must sum to zero.
   - 
      - OEMID
      - 6
      - 10
      - OEM ID.
   - 
      - OEM Table ID
      - 8
      - 16
      - For the System Locality Information Table, the table ID is the manufacturer model ID.
   - 
      - OEM Revision
      - 4
      - 24
      - OEM revision of System Locality Information Table for supplied OEM Table ID.
   - 
      - Creator ID
      - 4
      - 28
      - Vendor ID of utility that created the table. For the DSDT,
        RSDT, SSDT, and PSDT tables, this is the ID for the ASL Compiler.
   - 
      - Creator Revision
      - 4
      - 32
      - Revision of utility that created the table. For the DSDT,
        RSDT, SSDT, and PSDT tables, this is the revision for the ASL Compiler.
   - 
      - 
      - 
      - 
      - 
   - 
      - Number of System Localities
      - 8
      - 36
      - Indicates the number of System Localities in the system.
   - 
      - Entry[0][0]
      - 1
      - 44
      - Matrix entry (0,0), contains a value of 10.
   - 
      - ...
      -  
      -  
      - ...
   - 
      - Entry[0][Number of System Localities-1]
      - 1
      -  
      - Matrix entry (0, Number of System Localities-1)
   - 
      - Entry[1][0]
      - 1
      -  
      - Matrix entry (1,0)
   - 
      - ...
      -  
      -  
      - ...
   - 
      - Entry [Number of System Localities-1] [Number of System Localities-1]
      - 1
      -  
      - Matrix entry (Number of System Localities-1, Number of System Localities-1), contains a value of 10
			


.. _corrected-platform-error-polling-table-cpep:

Corrected Platform Error Polling Table (CPEP)
#############################################

Platforms may contain the ability to detect and correct certain
operational errors while maintaining platform function. These errors may
be logged by the platform for the purpose of retrieval. Depending on the
underlying hardware support, the means for retrieving corrected platform
error information varies. If the platform hardware supports
interrupt-based signaling of corrected platform errors, the MADT
Platform Interrupt Source Structure describes the Corrected Platform
Error Interrupt (CPEI). See :ref:`platform-interrupt-source-structure`. 
Alternatively, OSPM may poll processors for
corrected platform error information. Error log information retrieved
from a processor may contain information for all processors within an
error reporting group. As such, it may not be necessary for OSPM to poll
all processors in the system to retrieve complete error information.
This optional table provides information that allows OSPM to poll only
the processors necessary for a complete report of the platform's
corrected platform error information.

.. list-table:: Corrected Platform Error Polling Table Format
   :name: corrected-platform-error-polling-table-format
   :widths: 15 10 10 65
      
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - **Header**
      - 
      - 
      - 
   - 
      - Signature
      - 4
      - 0
      - 'CPEP'. Signature for the Corrected Platform Error Polling Table.
   - 
      - Length
      - 4
      - 4
      - Length, in bytes, of the entire CPET. The length implies the number of Entry fields at the end of the table
   - 
      - Revision
      - 1
      - 8
      - 1
   - 
      - Checksum
      - 1
      - 9
      - Entire table must sum to zero.
   - 
      - OEMID
      - 6
      - 10
      - OEM ID.
   - 
      - OEM Table ID
      - 8
      - 16
      - For the Corrected Platform Error Polling Table, the table ID
        is the manufacturer model ID.
   - 
      - OEM Revision
      - 4
      - 24
      - OEM revision of Corrected Platform Error Polling Table for
        supplied OEM Table ID.
   - 
      - Creator ID
      - 4
      - 28
      - Vendor ID of utility that created the table.
   - 
      - Creator Revision
      - 4
      - 32
      - Revision of utility that created the table.
   - 
      - 
      - 
      - 
      - 
   - 
      - *Reserved*
      - 8
      - 36
      - Reserved, must be 0.
   - 
      - CPEP Processor Structure[n]
      - ---
      - 44
      - A list of Corrected Platform Error Polling Processor
        structures for the platform. See corresponding table below. 
			

.. _corrected-platform-error-polling-processor-structure:

Corrected Platform Error Polling Processor Structure
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

The Corrected Platform Error Polling Processor structure provides
information on the specific processors OSPM polls for error information.
See corresponding table below for details of the Corrected Platform Error Polling Processor structure.

.. list-table:: Corrected Platform Error Polling Processor Structure
   :name: corrected-platform-error-polling-processor-structure-1
   :widths: 15 10 10 65
   
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - Type
      - 1
      - 0
      - 0 Corrected Platform Error Polling Processor structure for APIC/SAPIC based processors
   - 
      - Length
      - 1
      - 1
      - 8
   - 
      - Processor ID
      - 1
      - 2
      - Processor ID of destination.
   - 
      - Processor EID
      - 1
      - 3
      - Processor EID of destination.
   - 
      - Polling Interval
      - 4
      - 4
      - Platform-suggested polling interval (in milliseconds)
		 

.. _maximum-system-characteristics-table-msct:

Maximum System Characteristics Table (MSCT)
#####################################################

This section describes the format of the Maximum System Characteristic
Table (MSCT), which provides OSPM with information characteristics of a
system's maximum topology capabilities. If the system maximum topology
is not known up front at boot time, then this table is not present. OSPM
will use information provided by the MSCT only when the System Resource
Affinity Table (SRAT) exists. The MSCT must contain all proximity and
clock domains defined in the SRAT.

.. list-table:: Maximum System Characteristics Table (MSCT) Format
   :name: maximum-system-characteristics-table-msct-format
   :widths: 15 10 10 65
      
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - **Header**
      - 
      - 
      - 
   - 
      - Signature
      - 4
      - 0
      - 'MSCT' Signature for the Maximum System Characteristics Table.
   - 
      - Length
      - 4
      - 4
      - Length, in bytes, of the entire MSCT.
   - 
      - Revision
      - 1
      - 8
      - 1
   - 
      - Checksum
      - 1
      - 9
      - Entire table must sum to zero.
   - 
      - OEMID
      - 6
      - 10
      - OEM ID
   - 
      - OEM Table ID
      - 8
      - 16
      - For the MSCT, the table ID is the manufacturer model ID.
   - 
      - OEM Revision
      - 4
      - 24
      - OEM revision of MSCT for supplied OEM Table ID.
   - 
      - Creator ID
      - 4
      - 28
      - Vendor ID of utility that created the table. For tables
        containing Definition Blocks, this is the ID for the ASL
        Compiler.
   - 
      - Creator Revision
      - 4
      - 32
      - Revision of utility that created the table. For tables containing Definition Blocks, this is the revision for the ASL Compiler.
   - 
      - 
      - 
      - 
      - 
   - 
      - Offset to Proximity Domain Information Structure [OffsetProxDomInfo]
      - 4
      - 36
      - Offset in bytes to the Proximity Domain Information Structure table entry.
   - 
      - Maximum Number of Proximity Domains
      - 4
      - 40
      - Indicates the maximum number of Proximity Domains ever
        possible in the system. The number reported in this field is
        (maximum domains - 1). For example if there are 0x10000
        possible domains in the system, this field would report 0xFFFF.
   - 
      - Maximum Number of Clock Domains
      - 4
      - 44
      - Indicates the maximum number of Clock Domains ever possible
        in the system. The number reported in this field is (maximum
        domains - 1). See \_CDM (Clock Domain). 
   - 
      - Maximum Physical Address
      - 8
      - 48
      - Indicates the maximum Physical Address ever possible in the
        system. Note: this is the top of the reachable physical address.
   - 
      - Proximity Domain Information Structure[Maximum Number of Proximity Domains]
      - --
      - [OffsetProxDomInfo]
      - A list of Proximity Domain Information for this
        implementation. The structure format is defined in the
        Maximum Proximity Domain Information Structure section.


.. _maximum-proximity-domain-information-structure:

Maximum Proximity Domain Information Structure
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

The Maximum Proximity Domain Information Structure is used to report
system maximum characteristics. It is likely that these characteristics
may be the same for many proximity domains, but they can vary from one
proximity domain to another. This structure optimizes to cover the
former case, while allowing the flexibility for the latter as well.
These structures must be organized in ascending order of the proximity
domain enumerations. All proximity domains within the Maximum Number of
Proximity Domains reported in the MSCT must be covered by one of these
structures.

.. list-table:: Maximum Proximity Domain Information Structure
   :name: maximum-proximity-domain-information-structure-1
   :widths: 15 10 10 65
   
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - Revision
      - 1
      - 0
      - 1
   - 
      - Length
      - 1
      - 1
      - 22
   - 
      - Proximity Domain Range (low)
      - 4
      - 2
      - The starting proximity domain for the proximity domain range
        that this structure is providing information.
   - 
      - Proximity Domain Range (high)
      - 4
      - 6
      - The ending proximity domain for the proximity domain range
        that this structure is providing information.
   - 
      - Maximum Processor Capacity
      - 4
      - 10
      - The Maximum Processor Capacity of each of the Proximity
        Domains specified in the range. A value of 0 means that the
        proximity domains do not contain processors. This field must
        be >= the number of processor entries for the domain in the
        SRAT.
   - 
      - Maximum Memory Capacity
      - 8
      - 14
      - The Maximum Memory Capacity (size in bytes) of the Proximity
        Domains specified in the range. A value of 0 means that the
        proximity domains do not contain memory.
			

.. _acpi-ras-feature-table-rasf:

ACPI RAS Feature Table (RASF)
#######################################

The following table describes the structure of ACPI RAS Feature Table.

.. list-table:: RASF Table format
   :name: rasf-table-format
   :widths: 15 10 10 65
   
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - **Header**
      - 
      - 
      - 
   - 
      - Signature
      - 4
      - 0
      - 'RASF' is Signature for RAS Feature Table
   - 
      - Length
      - 4
      - 4
      - Length in bytes for entire RASF. The length implies the number of Entry fields at the end of the table
   - 
      - Revision
      - 1
      - 8
      - 1
   - 
      - Checksum
      - 1
      - 9
      - Entire table must sum to zero
   - 
      - OEMID
      - 6
      - 10
      - OEM ID
   - 
      - OEM Table ID
      - 8
      - 16
      - The table ID is the manufacturer model ID
   - 
      - OEM Revision
      - 4
      - 24
      - OEM revision of table for supplied OEM Table ID
   - 
      - Creator ID
      - 4
      - 28
      - Vendor ID of utility that created the table
   - 
      - Creator Revision
      - 4
      - 32
      - Revision of utility that created the table
   - 
      - **RASF Specific Entries**
      -  
      -  
      -  
   - 
      - RASF Platform Communication Channel Identifier
      - 12
      - 36
      - Identifier of the RASF Platform Communication Channel. OSPM
        should use this value to identify the PCC Sub channel
        structure in the RASF table


.. _rasf-pcc-sub-channel-identifier:

RASF PCC Sub Channel Identifier
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

RASF PCC Sub Channel Identifier is used by the OSPM to identify the PCC
Sub channel structure. RASF table references its PCC Subspace by this
identifier as shown in :ref:`rasf-table-format` .

.. _using-pcc-registers:

Using PCC registers
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

OSPM will write PCC registers by filling in the register value in PCC
sub channel space and issuing a PCC Execute command. See :ref:`pcc-command-codes-used-by-rasf-platform-communication-channel`.

To minimize the cost of PCC transactions, OSPM should read or write all
registers in the same PCC subspace via a single read or write command.

.. _rasf-communication-channel:

RASF Communication Channel
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

RASF Action Entries are defined in the PCC sub channel as below.

.. list-table:: RASF Platform Communication Channel Shared Memory Region
   :name: rasf-platform-communication-channel-shared-memory-region
   :widths: 15 10 10 65
      
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - Signature
      - 4
      - 0
      - The PCC Signature of 0x52415346 (corresponds to ASCII signature of RASF)
   - 
      - Command
      - 2
      - 4
      - PCC command field; see PCC Command Codes used by RASF Platform Communication Channel, and the Platform Communications Channel (PCC). 
   - 
      - Status
      - 2
      - 6
      - PCC status field. See Platform Communications Channel (PCC). 
   - 
      - Communication Space
      -  
      -  
      -  
   - 
      - Version
      - 2
      - 8
      - Byte 0 - Minor Version | Byte 1 - Major Version
   - 
      - RAS Capabilities
      - 16
      - 10
      - Bit Map describing the platform RAS capabilities as shown in Platform RAS Capabilities. The Platform populates this field. The OSPM uses this field to determine the RAS capabilities of the platform.
   - 
      - Set RAS Capabilities
      - 16
      - 26
      - Bit Map of the RAS features for which the OSPM is invoking
        the command. The Bit Map is described in :ref:`platform-ras-capabilities`.
        OSPM sets the bit corresponding to a RAS capability to
        invoke a command on that capability. The bitmap
        implementation allows OSPM to invoke a command on each RAS
        feature supported by the platform at the same time.
   - 
      - Number of RASF Parameter blocks
      - 2
      - 42
      - The Number of parameter blocks will depend on how many RAS
        Capabilities the Platform Supports. Typically, there will be
        one Parameter Block per RAS Feature, using which that
        feature can be managed by OSPM.
   - 
      - Set RAS Capabilities Status
      - 4
      - 44
      - Status::
	  
          0000b = Success
          0001b = Not Valid
          0010b = Not Supported
          0011b = Busy
          0100b = FailedF
          0101b = Aborted
          0110b = Invalid Data  
   - 
      - Parameter Blocks
      - Varies (N Bytes)
      - 48
      - Start of the parameter blocks, the structure of which is
        shown in the Parameter Block Structure for PATROL_SCRUB. 
        These parameter blocks are used as communication mailbox
        between the OSPM and the platform, and there is 1 parameter
        block for each RAS feature. NOTE: There can be only on parameter block per type.
	  

.. list-table:: PCC Command Codes used by RASF Platform Communication Channel
   :name: pcc-command-codes-used-by-rasf-platform-communication-channel
   :widths: 40 60
      
   - 
      - **Command**
      - **Description**
   - 
      - 0x00
      - Reserved
   - 
      - 0x01
      - Execute RASF Command.
   - 
      - 0x02-0xFF
      - All other values are reserved.


.. _platform-ras-capabilities:

Platform RAS Capabilities
$$$$$$$$$$$$$$$$$$$$$$$$$$

The following table defines the Platform RAS capabilities:

.. list-table:: Platform RAS Capabilities Bitmap
   :name: platform-ras-capabilities-bitmap
   :widths: 10 30 30 
   
   - 
      - **Bit**
      - **RAS Feature**
      - **Description**
   - 
      - 0
      - Hardware based patrol scrub supported
      - Indicates that the platform supports hardware based patrol scrub of DRAM memory
   - 
      - 1
      - Hardware based patrol scrub supported and exposed to software
      - Indicates that the platform supports hardware based patrol
        scrub of DRAM memory and platform exposes this capability to
        software using this RASF mechanism
   - 
      - 2-127
      - *Reserved*
      - Reserved for future use


.. _parameter-block:

Parameter Block
$$$$$$$$$$$$$$$$$$$$$$$$$

The following table describes the Parameter Blocks. The structure is
used to pass parameters for controlling the corresponding RAS Feature.

Each RAS Feature is assigned a TYPE number, which is the bit index into
the RAS capabilities bitmap described in :ref:`platform-ras-capabilities-bitmap` .

.. list-table:: Parameter Block Structure for PATROL_SCRUB
   :name: parameter-block-structure-for-patrol_scrub
   :widths: 15 10 10 65
      
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - Type
      - 2
      - 0
      - 0x0000 - Patrol scrub
   - 
      - Version
      - 2
      - 2
      - Byte 0 - Minor Version | Byte 1 - Major Version
   - 
      - Length
      - 2
      - 4
      - Length, in bytes of the entire parameter block structure
   - 
      - Patrol Scrub Command (INPUT)
      - 2
      - 6
      - 0x01 - GET_PATROL_PARAMETERS | 0x02 - START_PATROL_SCRUBBER | 0x03 - STOP_PATROL_SCRUBBER
   - 
      - Requested Address Range(INPUT)
      - 16
      - 8
      - OSPM Specifies the BASE (Bytes 7-0) and SIZE (Bytes 15-8) of the address range to be patrol scrubbed.
        OSPM sets this parameter for the following commands: GET_PATROL_PARAMETERS and START_PATROL_SCRUBBER
   - 
      - Actual Address Range (OUTPUT)
      - 16
      - 24
      - The platform returns this value in response to
        GET_PATROL_PARAMETERS. The platform calculates the nearest
        patrol scrub boundary address from where it can start. This
        range should be a superset of the Requested Address Range.
        BASE (Bytes 7-0) and SIZE (Bytes 15-8) of the address
   - 
      - Flags (OUTPUT)
      - 2
      - 40
      - The platform returns this value in response to GET_PATROL_PARAMETERS::
        
		  Bit [0]: Will be set if patrol scrubber is already running for address range specified in "Actual Address Range"   
		  Bits [3:1]: Current Patrol Speeds, if Bit [0] is set
		    000b - Slow
		    100b - Medium
		    111b - Fast
		    All other combinations are reserved.         
		  Bits [15:4]: RESERVED
		
   - 
      - Requested Speed (INPUT)
      - 1
      - 42
      - The OSPM Sets this field as follows, for the START_PATROL_SCRUBBER command::
	   
          Bit [0]: Will be set if patrol scrubber is already running for address range specified in "Actual Address Range"     
          Bits [2:0]: Requested Patrol Speeds
            000b - Slow
            100b - Medium
            111b - Fast
            All other combinations are reserved.
          Bits [7:3]: RESERVED
	

.. _sequence-of-operations:

Sequence of Operations:
%%%%%%%%%%%%%%%%%%%%%%%%

The following sequence documents the steps for OSPM to identify whether
the platform supports hardware based patrol scrub and invoke commands to
request hardware to patrol scrub the specified address range.

.. rubric:: Identify whether the platform supports hardware based patrol
   scrub and exposes the support to software by reading the RAS
   capabilities bitmap in RASF table
   :name: identify-whether-the-platform-supports-hardware-based-patrol-scrub-and-exposes-the-support-to-software-by-reading-the-ras-capabilities-bitmap-in-rasf-table
   :class: StepNumList-1

#. Call GET_PATROL_PARAMETERS, by setting the Requested Address Range.
#. Platform Returns Actual Address Range and Flags.
#. Based on the above two data, if the OPSM decides to start the patrol
   scrubber or change the speed of the patrol scrubber, then the OSPM
   calls START_PATROL_SCRUBBER, by setting the Requested Address Range
   and Requested Speed.

.. _memory-power-state-table-mpst:

Memory Power State Table (MPST)
#########################################

The following table describes the structure of new ACPI memory power
state table (MPST). This table defines the memory power node topology of
the configuration, as described earlier in :ref:`introduction` . The configuration includes
specifying memory power nodes and their associated information. Each
memory power node is specified using address ranges, supported memory
power states. The memory power states will include both hardware
controlled and software controlled memory power states. There can be
multiple entries for a given memory power node to support non contiguous
address ranges. MPST table also defines the communication mechanism
between OSPM and platform runtime firmware for triggering software
controlled memory powerstate transitions implemented in platform runtime
firmware.

The following figure provides a structured organization overview of MPST table.

.. _mpst-acpi-table-overview:

.. figure:: Images/ACPI_Software_Programming_Model-6.png

   MPST ACPI Table Overview


.. list-table:: MPST Table Structure
   :name: mpst-table-structure
   :widths: 20 10 10 60
   
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - **Header**
      - 
      - 
      - 
   - 
      - Signature
      - 4
      - 0
      - 'MPST'. Signature for Memory Power State Table
   - 
      - Length
      - 4
      - 4
      - Length in bytes for entire MPST. The length implies the number of Entry fields at the end of the table
   - 
      - Revision
      - 1
      - 8
      - 1
   - 
      - Checksum
      - 1
      - 9
      - Entire table must sum to zero
   - 
      - OEMID
      - 6
      - 10
      - OEM ID
   - 
      - OEM Table ID
      - 8
      - 16
      - For the memory power state table, the table ID is the manufacturer model ID
   - 
      - OEM Revision
      - 4
      - 24
      - OEM revision of memory power state Table for supplied OEM Table ID
   - 
      - Creator ID
      - 4
      - 28
      - Vendor ID of utility that created the table
   - 
      - Creator Revision
      - 4
      - 32
      - Revision of utility that created the table
   - 
      - **Memory PCC**
      -  
      -  
      -  
   - 
      - MPST Platform Communication Channel Identifier
      - 1
      - 36
      - Identifier of the MPST Platform Communication Channel.
   - 
      - *Reserved*
      - 3
      - 37
      - Reserved
   - 
      - **Memory Power Node**
      -  
      -  
      -  
   - 
      - Memory Power Node Count
      - 2
      - 40
      - Number of Memory power Node structure entries
   - 
      - *Reserved*
      - 2
      - 42
      - Reserved
   - 
      - Memory Power Node Structure [Memory Power Node Count]
      - ---
      - ---
      - This field provides information on the memory power nodes
        present in the system. The information includes memory node
        id, power states supported & associated latencies. Further
        details of this field are specified in Memory Power
        Node.
   - 
      - **Memory Power State Characteristics**
      -  
      -  
      -  
   - 
      - Memory Power State Characteristics Count
      - 2
      - ---
      - Number of Memory power State Characteristics Structure entries
   - 
      - *Reserved*
      - 2
      -  
      - Reserved
   - 
      - Memory Power State Characteristics Structure [m]
      - ---
      - ---
      - This field provides information of memory power states
        supported in the system. The information includes power
        consumed, transition latencies, relevant flags.
		
		
.. _mpst-pcc-sub-channel:

MPST PCC Sub Channel
$$$$$$$$$$$$$$$$$$$$$

The MPST PCC Sub Channel Identifier value provided by the platform in
this field should be programmed to the Type field of PCC Communications
Subspace Structure. The MPST table references its PCC Subspace in a
given platform by this identifier, as shown in :ref:`mpst-table-structure` .

.. _using-pcc-registers-1:

Using PCC registers
%%%%%%%%%%%%%%%%%%%%%

OSPM will write PCC registers by filling in the register value in PCC
sub channel space and issuing a PCC Execute command. See the table below. All other
command values are reserved.

.. list-table:: PCC Command Codes used by MPST Platform Communication Channel
   :name: pcc-command-codes-used-by-mpst-platform-communication-channel
   :widths: 25 75
   
   - 
      - Command
      -  Description
   - 
      - 0x00-0x02
      - All other values are reserved.
   - 
      - 0x03
      - Execute MPST Command.
   - 
      - 0x04-0xFF
      - All other values are reserved.
		 

.. list-table:: MPST Platform Communication Channel Shared Memory Region
   :name: mpst-platform-communication-channel-shared-memory-region
   :widths: 15 10 10 65

   - 
     - **Field**
     - **Byte Length**
     - **Byte Offset**
     - **Description**
   -  
     - Signature
     - 4
     - 0
     - The PCC signature. The signature of a subspace is computed by a bitwise-or of the value 0x50434300 with the subspace ID. For example, subspace 3 has signature 0x50434303.
   - 
     - Command
     - 2
     - 4
     - PCC command field: see :ref:`platform-communications-channel-pcc` and table ___
   -
     - Status
     - 2
     - 6
     - PCC status field: see :ref:`platform-communications-channel-pcc`
   - 
     - **Communication Space**
     - 
     - 
     -
   - 
     - MEMORY_POWER_COMMAND_REGISTER
     - 4
     - 8
     - Memory region for OSPM to write the requested memory power state. ::
	   
        Write:
          1 to this field to GET the memory power state
          2 to this field to set the memory power state
          3 - GET AVERAGE POWER CONSUMED
          4 - GET MEMORY ENERGY CONSUMED
		   
   - 
     - MEMORY_POWER_STATUS_REGISTER
     - 4
     - 12
     - Bits [3:0]: Status (specific to MEMORY_POWER_COMMAND_REGISTER)::

         -  0000b = Success
         -  0001b = Not Valid
         -  0010b = Not Supported
         -  0011b = Busy
         -  0100b = Failed
         -  0101b = Aborted
         -  0110b = Invalid Data
         -  Other values reserved

       Bit [4]: Background Activity specific to the following MEMORY_POWER \_COMMAND_REGISTER value::

         3 - GET AVERAGE POWER CONSUMED
         4 - GET MEMORY ENERGY CONSUMED
         0b = inactive
         1b = background memory activity is in progress

       Bits [31:5]: Reserved
	   
   - 
     - POWER STATE ID
     - 4
     - 16
     - On completion of a GET operation, OSPM reads the current platform state ID from this field. Prior to a SET operation, OSPM populates this field with the power state value which needs to be triggered. Power State values will be based on the platform capability. 
   - 
     - MEMORY_POWER_NODE_ID
     - 4
     - 20
     - This field identifies Memory power node number for the command.
   - 
     - MEMORY_ENERGY_CONSUMED
     - 8
     - 24
     - This field returns the energy consumed by the memory that constitutes the MEMORY_POWER_NODE_ID specified in the previous field. A value of all 1s in this field indicates that platform does not implement this field.
   - 
     - EXPECTED_AVERAGE_POWER_CONSUMED
     - 8
     - 32
     - This field returns the expected average power consumption for the memory constituted by MEMORY_POWER_NODE_ID. A value of all 1s in this field indicates that platform does not implement this field.

.. Note:: OSPM should use the ratio of computed memory power consumed to  expected average power consumed in determining the memory power management action.


.. _memory-power-state:

Memory Power State
$$$$$$$$$$$$$$$$$$$$$$$$$$$$

Memory Power State represents the state of a memory power node (which
maps to a memory address range) while the platform is in the G0 working
state. Memory power node could be in active state named MPS0 or in one
of the power manage states MPS1-MPSn.

It should be noted that active memory power state (MPS0) does not
preclude memory power management in that state. It only indicates that
any active state memory power management in MPS0 is transparent to the
OSPM and more importantly does not require assist from OSPM in terms of
restricting memory occupancy and activity.

MPS1-MPSn states are characterized by non-zero exit latency for exit
from the state to MPS0. These states could require explicit
OSPM-initiated entry and exit, explicit OSPM-initiated entry but
autonomous exit or autonomous entry and exit. In all three cases, these
states require explicit OSPM action to isolate and free the memory
address range for the corresponding memory power node.

Transitions to more aggressive memory power states (for example, from
MPS1 to MPS2) can be entered on progressive idling but require
transition through MPS0 (i.e. :math:`MPS1 \rightarrow MPS0 \rightarrow MPS2`). Power state transition
diagram is shown in :ref:`memory-power-state-transitions` .

It is possible that after OSPM request a memory power state, a brief
period of activity returns the memory power node to MPS0 state . If
platform is capable of returning to a memory power state on subsequent
period of idle, the platform must treat the previously requested memory
power state as a persistent hint.


.. _memory-power-state-transitions:

.. figure:: Images/ACPI_Software_Programming_Model-7.png

   Memory Power State Transitions


The following table enumerates the power state values that a node can
transition to.


.. list-table:: Power state Values
   :name: power-state-values
   :widths: 10 15 75
   
   - 
      - **Value**
      - **State Name**
      - **Description**
   - 
      - 0
      - MPS0
      - This state value maps to active state of memory node (Normal
        operation). OSPM can access memory during this state.
   - 
      - 1
      - MPS1
      - This state value can be mapped to any memory power state
        depending on the platform capability. The platform will
        inform the features of MPS1 state using the Memory Power
        State Structure. By convention, it is required that low
        value power state will have lower power savings and lower
        latencies than the higher valued power states.
   - 
      - 2,3...n
      - MPS2, MPS3, ... MPSn
      - Same description as MPS1.
		 

The following table provides the list of command status options:

.. list-table:: Command Status
   :name: command-status
   :widths: 15 10 10 65
   
   - 
      - **Field**
      - **Bit Length**
      - **Bit Offset**
      - **Description**
   - 
      - Command Complete
      - 1
      - 0
      - If set, the platform has completed processing the last command.
   - 
      - SCI Doorbell
      - 1
      - 1
      - If set, then this PCC Sub-Channel has signaled the SCI door
        bell. In Response to this SCI, OSPM should probe the Command
        Complete and the Platform Notification fields to determine
        the cause of SCI.
   - 
      - Error
      - 1
      - 2
      - If set, an error occurred executing the last command.
   - 
      - Platform Notification
      - 1
      - 3
      - Indicates that the SCI doorbell was invoked by the platform.
   - 
      - *Reserved*
      - 12
      - 4
      - Reserved.


.. _action-sequence:

Action Sequence
$$$$$$$$$$$$$$$$$$$$$$$$$

**SetMemoryPowerState**: The following sequence needs to be done to set a memory power state.

#. Write target POWER NODE ID value to MEMORY_POWER_NODE_ID register of PCC sub channel. StepNumList-1 Write target POWER NODE ID value to MEMORY_POWER_NODE_ID register of PCC sub channel.
#. Write desired POWER STATE ID value to POWER STATE ID register of PCC sub channel.
#. Write SET (See :ref:`mpst-platform-communication-channel-shared-memory-region` ) to MEMORY_POWER_STATE register of PCC sub channel.
#. Write PCC EXECUTE (See PCC Command Codes used by MPST Platform Communication Channel)
#. OSPM rings the door bell by writing to Doorbell register.
#. Platform completes the request and will generate SCI to indicate that the command is complete.
#. OSPM reads the Status register for the PCC sub channel and confirms that the command was successfully completed.

**GetMemoryPowerState**: The following sequence needs to be done to get the
current memory power state. 

#. Write target POWER NODE ID value to MEMORY_POWER_NODE_ID register of PCC sub channel. StepNumList-1 Write target POWER NODE ID value to MEMORY_POWER_NODE_ID register of PCC sub channel.
#. Write GET (See :ref:`mpst-platform-communication-channel-shared-memory-region` ) to MEMORY_POWER_STATE register of PCC sub channel.
#. Write PCC EXECUTE (See PCC Command Codes used by MPST Platform Communication Channel)
#. OSPM rings the door bell by writing to Doorbell register.
#. Platform completes the request and will generate SCI to indicate that command is complete.
#. OSPM reads Status register for the PCC sub channel and confirms that the command was successfully completed.
#. OSPM reads POWER STATE from POWER_STATE_ID register of PCC sub channel.


.. _memory-power-node:

Memory Power Node
$$$$$$$$$$$$$$$$$$$$$$$$$$$

Memory Power Node is a representation of a logical memory region that
needs to be transitioned in and out of a memory power state as a unit.
This logical memory region is made up of one more system memory address
range(s). A Memory Power Node is uniquely identified by Memory Power
Node ID.

Note that memory power node structure defined in :ref:`memory-power-node-structure-definition`  can
only represent a single address range. This address range should be 4K
aligned. If a Memory Power Node contains more than one memory address
range (i.e. non-contiguous range), firmware must construct a Memory
power Node structure for each of the memory address ranges but specify
the same Memory Power Node ID in all the structures.

Memory Power Nodes are not hierarchical. However, a given memory address
range covered by a Memory power node could be fully covered by another
memory power node if that nodes memory address range is inclusive of the
other node's range. For example, memory power node MPN0 may cover memory
address range 1G-2G and memory power node MPN1 covers 1-4G. Here MPN1
memory address range also comprehends the range covered by MPN0.

OSPM is expected to identify the memory power node(s) that corresponds
to the maximum memory address range that OSPM is able to power manage at
a given time. For example, if MPN0 covers 1G-2G and MPN1 covers 1-4G and
OSPM is able to power manage 1-4G, it should select MPN1. If MPN0 is in
a non-active memory power state, OSPM must move MPN0 to MPS0 (Active
state) before placing MPN1 in desired Memory Power State. Further, MPN1
can support more power states than MPN0. If MPN1 is in such a state ,
say MPS3 , that MPN0 does not support, software must not query MPN0. If
queried, MPN0 will return "not Valid" until MPN1 returns to MPS0.

-  [Implementation Note] In general, memory nodes corresponding to
   larger address space ranges correspond to higher memory aggregation
   (e.g. memory covered by a DIMM vs. memory covered by a memory
   channel) and hence typically present higher power saving
   opportunities.


.. _memory-power-node-structure:

Memory Power Node Structure
%%%%%%%%%%%%%%%%%%%%%%%%%%%%

The following structure specifies the fields used for communicating
memory power node information. Each entry in the MPST table will be
having corresponding memory power node structure defined.

This structure communicates address range, number of power states
implemented, information about individual power states, number of
distinct physical components that comprise this memory power node.

The physical component identifiers can be cross-referenced against the
memory topology table entries.


.. list-table:: Memory Power Node Structure definition
   :name: memory-power-node-structure-definition
   :widths: 15 10 10 65
      
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - Flag
      - 1
      - 0
      - The flag describes type of memory node. See the :ref:`flag-format` table below for details.
   - 
      - *Reserved*
      - 1
      - 1
      - For future use
   - 
      - Memory Power Node Id
      - 2
      - 2
      - This field provides memory power node number. This is a
        unique identification for Memory Power State Command and
        creation of freelists/cache lists in OSPM memory manager to
        bias allocation of non power managed nodes vs. power managed nodes.
   - 
      - Length
      - 4
      - 4
      - Length in bytes for Memory Power Node Structure. The length implies the number of Entry fields at the end of the table.
   - 
      - Base Address Low
      - 4
      - 8
      - Low 32 bits of Base Address of the memory range.
   - 
      - Base Address High
      - 4
      - 12
      - High 32 bits of Base Address of the memory range.
   - 
      - Length Low
      - 4
      - 16
      - Low 32 bits of Length of the memory range. This field along
        with "Length High" field is used to derive the end physical
        address of this address range.
   - 
      - Length High
      - 4
      - 20
      - High 32 bits of Length of the memory range.
   - 
      - Number of Power States (n)
      - 4
      - 24
      - This field indicates number of power states supported for
        this memory power node and in turn determines the number of
        entries in memory power state structure.
   - 
      - Number of Physical Components
      - 4
      - 28
      - This field indicates the number of distinct Physical
        Components that constitute this memory power node. This
        field is also used to identify the number of entries of
        Physical Component Identifier entries present at end of this table.
   - 
      - Memory Power State Structure [n]
      - ---
      - 32
      - This field provides information of various power states supported in the system for a given memory power node
   - 
      - Physical Component Identifier1
      - 2
      - ---
      - 2 byte identifier of distinct physical component that makes up this memory power node
   - 
      - ...
      - ...
      - ...
      -  
   - 
      - Physical Component Identifier m
      - 2
      - ---
      - 2 byte identifier of distinct physical component that makes up this memory power node
			

.. list-table:: Flag format
   :name: flag-format
   :widths: 10 20 70
      
   - 
      - **Bit**
      - **Name**
      - **Description**
   - 
      - 0
      - Enabled
      - If clear, the OSPM ignores this Memory Power Node Structure.
        This allows system firmware to populate the MPST with a
        static number of structures but enable them as necessary.
   - 
      - 1
      - Power Managed Flag
      - ::
	    
          1 - Memory node is power managed
		  
          0 - Memory node is not power managed. For non power managed
          node, OSPM shall not attempt to transition node into low
          power state. System behavior is undefined if OSPM attempts this.
          NOTE: If the memory range corresponding to the memory node
          includes platform firmware reserved memory that cannot be
          power managed, the platform should indicate such memory as
          "not power managed" to OSPM. This allows OSPM to ignore such
          ranges from its power optimization.
   - 
      - 2
      - Hot Pluggable
      - This flag indicates that the memory node supports the hot
        plug feature. See Interaction with Memory Hot Plug. 
   - 
      - 3-7
      - *Reserved*
      - Reserved for future use


.. _memory-power-state-structure:

Memory Power State Structure
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

.. list-table:: Memory Power State Structure definition
   :name: memory-power-state-structure-definition
   :widths: 15 10 10 65
   
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - Power State Value
      - 1
      - 0
      - This field provides value of power state. The specific value
        to be used is system dependent. However convention needs to
        be maintained where higher numbers indicates deeper power
        states with higher power savings and higher latencies. For
        example, a power state value of 2 will have higher power
        savings and higher latencies than a power state value of 1.
   - 
      - Power State Information Index
      - 1
      - 1
      - This field provides unique index into the memory power state
        characteristics entries which will provide details about the
        power consumed, power state characteristics and transition
        latencies. The indexing mechanism is to avoid duplication
        (and hence reduce potential for mismatch errors) of memory
        power state characteristics entries across multiple memory
        nodes.
			

.. _memory-power-state-characteristics-structure:

Memory Power State Characteristics structure
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

The table below describes the power consumed, exit latency and the
characteristics of the memory power state. This table is referenced by a
memory power node.

.. list-table:: Memory Power State Characteristics Structure
   :name: memory-power-state-characteristics-structure-table
   :widths: 25 10 10 55

   - 
     - **Field**
     - **Byte Length**
     - 
     - **Byte Offset**
   - 
     - Power State Structure ID
     - 1
     - 0
     - Bit [5:0] = This field describes the format of table Structure
	 
       Power State Structure ID Value = 1 

       Bit [7:6] = Structure Revision | Current revision is 1
   - 
     - Flag
     - 1
     - 1
     - The flag describes the caveats associated with entering the specified power state. Refer to :ref:`flag-format-of-memory-power-state-characteristics-structure`  for details.
   -
     - Reserved*
     - 2
     - 2
     - Reserved
   - 
     - Average Power Consumed in MPS0 state (in milli watts)
     - 4
     - 4
     - This field provides average power consumed for this memory power node in
       MPS0 state. This power is measured in milliWatts and signifies the total
       power consumed by this memory the given power state as measured in DC
       watts. Note that this value should be used as guideline only for
       estimating power savings and not as actual power consumed. Also memory
       power node can map to single or collection of RANKs/DIMMs. The actual
       power consumed is dependent on DIMM type, configuration and memory load.
   -
     - Relative Power Saving to MPS0 state
     - 4
     - 8
     - This is a percentage of power saved in MPSx state relative to MPS0 state
       and should be calculated as %%MPS0 power - MPSx power)/MPS0 Power)*100.
       When this entry is describing MPS0 state itself, OSPM should ignore this field.
   - 
     - Exit Latency (in ns) (MPSx --> MPS0)
     - 8
     - 12
     - This field provides latency of exiting out of a power state (MPSx) to active state (MPS0). The unit of this field is nanoseconds.

       When this entry is describing MPS0 state itself, OSPM should ignore this field.
   - 
     - *Reserved*
     - 8
     - 20
     - Reserved for future use.



.. list-table:: Flag format of Memory Power State Characteristics Structure
   :name: flag-format-of-memory-power-state-characteristics-structure
   :widths: 10 20 70
      
   - 
      - **Bit**
      - **Name**
      - **Description**
   - 
      - 0
      - Memory Content Preserved
      - If Bit [0] is set, it indicates memory contents will be
        preserved in the specified power state
        If Bit [0] is clear, it indicates memory contents will be
        lost in the specified power state (e.g. for states such as offline)
   - 
      - 1
      - Autonomous Memory Power State Entry
      - If Bit [1] is set, this field indicates that given memory
        power state entry transition needs to be triggered
        explicitly by OSPM by calling the Set Power State command.
        If Bit [1] is clear, this field indicates that given memory
        power state entry transition is automatically implemented in
        hardware and does not require a OSPM trigger. The role of
        OSPM in this case is to ensure that the corresponding memory
        region is idled from a software standpoint to facilitate
        entry to the state.
        Not meaningful for MPS0 - write it for this table
   - 
      - 2
      - Autonomous Memory Power State Exit
      - If Bit [1] is set, this field indicates that given memory
        power state exit needs to be explicitly triggered by the
        OSPM before the memory can be accessed. System behavior is
        undefined if OSPM or other software agents attempt to access
        memory that is currently in a low power state.
        If Bit [1] is clear, this field indicates that given memory
        power state is exited automatically on access to the memory
        address range corresponding to the memory power node.
   - 
      - 3-7
      - *Reserved*
      - Reserved for future use
		 
		 

.. _power-consumed:

Power Consumed
%%%%%%%%%%%%%%%%

Average Power Consumed in MPS0 state indicates the power in milli Watts
for the MPS0 state. Relative power savings to MPS0 indicates the savings
in the MPSx state as a percentage of savings relative to MPS0 state.

.. _exit-latency:

Exit Latency
%%%%%%%%%%%%%

Exit Latency provided in the Memory Power Characteristics structure for
a specific power state is inclusive of the entry latency for that state.

Exit latency must always be provided for a memory power state regardless
of whether the memory power state entry and/or exit are autonomous or
requires explicit trigger from OSPM.

.. _autonomous-memory-power-management:

Autonomous Memory Power Management
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

Not all memory power management states require OSPM to actively
transition a memory power node in and out of the memory power state.
Platforms may implement memory power states that are fully handled in
hardware in terms of entry and exit transition. In such fully autonomous
states, the decision to enter the state is made by hardware based on the
utilization of the corresponding memory region and the decision to exit
the memory power state is initiated in response to a memory access
targeted to the corresponding memory region.

The role of OSPM software in handling such autonomous memory power
states is to vacate the use of such memory regions when possible in
order to allow hardware to effectively save power. No other OSPM
initiated action is required for supporting these autonomously power
managed regions. However, it is not an error for OSPM explicitly
initiates a state transition to an autonomous entry memory power state
through the MPST command interface. The platform may accept the command
and enter the state immediately in which case it must return command
completion with SUCCESS (00000b) status. If platform does not support
explicit entry, it must return command completion with NOT SUPPORTED
(00010b) status.

.. _handling-bios-reserved-memory:

Handling BIOS Reserved Memory
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

Platform firmware may have regions of memory reserved for its own use
that are unavailable to OSPM for allocation. Memory nodes where all (or
a portion) of the memory is reserved by platform firmware may pose a
problem for OSPM because it does not know whether the platform firmware
reserved memory is in use.

If the platform firmware reserved memory impacts the ability of the
memory power node to enter memory power state(s), the platform must
indicate to OSPM (by clearing the Power Managed Flag - see :ref:`flag-format`  for details) that
this memory power node cannot be power managed. This allows OSPM to
ignore such ranges from its memory power optimization.

.. _interaction-with-numa-processor-and-memory-affinity-tables:

Interaction with NUMA processor and memory affinity tables
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

The memory power state table describes address range for each of the
memory power nodes specified. OSPM can use the address ranges
information provided in MPST table and derive processor affinity of a
given memory power node based on the SRAT entries created by the
platform boot firmware. The association of memory power node to
proximity domain can be used by OSPM to implement memory coalescing
taking into account NUMA node topology for memory allocation/release and
manipulation of different page lists in memory management code
(implementation specific).

An example of policy which can be implemented in OSPM for memory
coalescing is: OSPM can prefer allocating memory from local memory power
nodes before going to remote memory power nodes. The later sections
provide sample NUMA configurations and explain the policy for various
memory power nodes.

.. _interaction-with-memory-hot-plug:

Interaction with Memory Hot Plug
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

The hot pluggable memory regions are described using memory device
objects (see :ref:`memory-devices` ).
The memory address ranges of these memory device objects are defined
using the \_CRS method.

Scope (\_SB) {

 Device (MEM0) {

 Name (_HID, EISAID ("PNP0C80"))

 Name (_CRS, ResourceTemplate () {

 QwordMemory (

 ResourceConsumer,

 ,

 MinFixed,

 MaxFixed,

 Cacheable,

 ReadWrite,

 0xFFFFFFF,

 0x10000000,

 0x30000000,

 0, , ,

 )

 })

 }

}

The memory power state table (MPST) is a static structure created for
all memory objects independent of hot plug status (online or offline)
during initialization. The OSPM will populate the MPST table during the
boot. If hot-pluggable flag is set for a given memory power node in MPST
table, OSPM will not use this node till physical presence of memory is
communicated through ACPI notification mechanism.

The association between memory device object (e.g. MEM0) to the
appropriate memory power node id in the MPST table is determined by
comparing the address range specified using \_CRS method and address
ranges configured in the MPST table entries. This association needs to
be identified by OSPM as part of ACPI memory hot plug implementation.
When memory device is hot added, as part of existing acpi driver for
memory hot plug, OSPM will scan device object for \_CRS method and get
the relevant address ranges for the given memory object, OSPM will
determine the appropriate memory power node ids based on the address
ranges from \_CRS and enable it for power management and memory
coalescing.

Similarly when memory is hot removed, the corresponding memory power
nodes will be disabled.

.. _os-memory-allocation-considerations:

OS Memory Allocation Considerations
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

OSes (non-virtualized OS or a hypervisor/VMM) may need to allocate
non-migratable memory. It is recommended that the OSes (if possible)
allocate this memory from memory ranges corresponding to memory power
nodes that indicate they are not power manageable. This allows OS to
optimize the power manageable memory power nodes for optimal power
savings.

OSes can assume that memory ranges that belong to memory power nodes
that are power manageable (as indicated by the flag) are interleaved in
a manner that does no impact the ability of that range to enter power
managed states. For example, such memory is not cacheline interleaved.

Reference to memory in this document always refers to host physical
memory. For virtualized environments, this requires hypervisors to be
responsible for memory power management. Hypervisors also have the
ability to create opportunities for memory power management by vacating
appropriate host physical memory through remapping guest physical
memory.

OSes can assume that the memory ranges included in MPST always refer to
memory store - either volatile or non-volatile and never to MMIO or
MMCFG ranges.

.. _platform-memory-topology-table-pmtt:

Platform Memory Topology Table (PMTT)
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

This table describes the memory topology of the system to OSPM, where
the memory topology can be logical or physical. The topology is provided
to the last level physical component (e.g. DIMM).

.. list-table:: Platform Memory Topology Table
   :name: platform-memory-topology-table
   :widths: 15 10 10 65
      
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - **Header**
      -  
      -  
      -  
   - 
      - Signature
      - 4
      - 0
      - 'PMTT'. Signature for Platform Memory Topology Table.
   - 
      - Length
      - 4
      - 4
      - Length in bytes of the entire PMTT. The length implies the
        number of Memory Aggregator structures at the end of the
        table.
   - 
      - Revision
      - 1
      - 8
      - 1
   - 
      - Checksum
      - 1
      - 9
      - Entire table must sum to zero.
   - 
      - OEMID
      - 6
      - 10
      - OEM ID
   - 
      - OEM Table ID
      - 8
      - 16
      - For the PMTT, the table ID is the manufacturer model ID
   - 
      - OEM Revision
      - 4
      - 24
      - OEM revision of the PMTT for supplied OEM Table ID.
   - 
      - Creator ID
      - 4
      - 28
      - Vendor ID of utility that created the table.
   - 
      - Creator Revision
      - 4
      - 32
      - Revision of utility that created the table.
   - 
      - 
      - 
      - 
      - 
   - 
      - *Reserved*
      - 4
      - 36
      - Reserved, must be zero.
   - 
      - Memory Aggregator Device Structure [n]
      - ---
      - 40
      - A list of memory aggregator device structures for the platform. See :ref:`common-memory-aggregator-device-structure`.


.. list-table:: Common Memory Aggregator Device Structure
   :name: common-memory-aggregator-device-structure
   :widths: 15 10 10 65
      
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - Type
      - 1
      - 0
      - This field describes the type of the Memory Aggregator Device::

         0 - Socket
         1 - Memory Controller
         2 - DIMM
         3 - 0xFF - Reserved
   - 
      - *Reserved*
      - 1
      - 1
      - Reserved, must be zero.
   - 
      - Length
      - 2
      - 2
      - Length in bytes for this Structure. This length implies the
        length of the Type Specific Data at the end of the
        structure.
   - 
      - Flags
      - 2
      - 4
      - 	  
	    Bit [0] - set to 1 to indicate that this is a top level aggregator device. This device must be counted in the number of top level aggregator devices in PMTT table and must be surfaces via PMTT.
		
	    Bit [0] - set to 0 indicates that this is not a top level aggregator device.
		
	    Bit [1] - 1 indicates a physical element of the topology. 0 indicates a logical element of topology
        
	    Bits [2] and [3]::
		
	      01 - Indicates that components aggregated by this device implement both volatile and non-volatile memory
	      10 - Indicates that all components aggregated by this device implement non-volatile memory
	      11 - Reserved
		  
	    Bits [15:4] Reserved, must be zero
   - 
      - *Reserved*
      - 2
      - 6
      - Reserved, must be zero.
   - 
      - Type Specific Data
      - ---
      - 8
      - Type specific data. Interpretation of this data is specific
        to the type of the memory aggregator device. See Socket
        Structure, Memory Controller Structure, 
        and Physical Components Identifier Structure. 
			

.. list-table:: Socket Structure
   :name: socket-structure
   :widths: 15 10 10 65
      
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - Type
      - 1
      - 0
      - 0 - Socket
   - 
      - *Reserved*
      - 1
      - 1
      - Reserved, must be zero.
   - 
      - Length
      - 2
      - 2
      - Length in bytes for this Structure. The length implies the
        number of memory controller structures at the end of this
        structure.
   - 
      - Flags
      - 2
      - 4
      - 
        Bit [0] - 1 indicates that this is a top level aggregator device.
		
        Bit [1] - Set to 1 since socket is a physical element of the topology.

        Bit [2] and [3]::

          00 - Indicates that all components aggregated by this device implement volatile memory
          01 - Indicates that components aggregated by this device implement both volatile and non-volatile memory
          10 - Indicates that all components aggregated by this device implement non-volatile memory
          11 - Reserved

        Bit [4] - Bit [15] Reserved, must be zero
   - 
      - *Reserved*
      - 2
      - 6
      - Reserved, must be zero.
   - 
      - Socket Identifier
      - 2
      - 8
      - Uniquely identifies the socket in the system.
   - 
      - *Reserved*
      - 2
      - 10
      - Reserved, must be zero.
   - 
      - Memory Controller Structure [n]
      - ---
      - 12
      - A list of Memory Controller Structures.This list provides
        information on the memory controllers present in the socket.
        See *Memory Controller Structure*. 
			

.. list-table:: Memory Controller Structure
   :name: memory-controller-structure
   :widths: 15 10 10 65
      
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - Type
      - 1
      - 0
      - 1 - Memory Controller
   - 
      - *Reserved*
      - 1
      - 1
      - Reserved, must be zero.
   - 
      - Length
      - 2
      - 2
      - Length in bytes for this Structure. The length implies the
        number of physical component identifier structures at the
        end of this structure.
   - 
      - Flag
      - 2
      - 4
      - 
        Bit [0] - 1 indicates that this is a top level aggregator device.

        Bit [1] - 1 indicates a physical element of the topology. 0 indicates a logical element of the topology. 
		
        Bit [2] and [3]::

          -  00 - Indicates that all components aggregated by this device implement volatile memory
          -  01 - Indicates that components aggregated by this device implement both volatile and non-volatile memory
          -  10 - Indicates that all components aggregated by this device implement non-volatile memory
          -  11 - Reserved

        Bit [4] - Bit [15] Reserved
   - 
      - *Reserved*
      - 2
      - 6
      - Reserved, must be zero.
   - 
      - Read Latency (typical)
      - 4
      - 8
      - In nanoseconds as seen at the controller for a cacheline access.
   - 
      - Write latency (typical)
      - 4
      - 12
      - In nanoseconds as seen at the controller for a cacheline access.
   - 
      - Read Bandwidth (typical)
      - 4
      - 16
      - In MB/s
   - 
      - Write Bandwidth (typical)
      - 4
      - 20
      - In MB/s
   - 
      - Optimal access unit
      - 2
      - 24
      - In bytes
   - 
      - Optimal access alignment
      - 2
      - 26
      - In bytes
   - 
      - *Reserved*
      - 2
      - 28
      - Reserved, must be zero.
   - 
      - Number of Proximity Domains (m)
      - 2
      - 30
      - Number of Proximity Domains that immediately follow. A zero
        in this field indicates that proximity domain information is
        not provided by the platform and that no 4-byte domains follow.
   - 
      - Proximity Domain [m]
      - 4*m
      - 32
      - Proximity domains for memory address space(s) spawned by this
        memory controller. Each proximity domain is a 4-byte entity
        as defined in the System Resource Allocation Table (SRAT).
   - 
      - Physical Component Identifier Structure [n]
      - ---
      - ---
      - A list of Physical Components structures for this memory
        controller. See *Physical Components Identifier Structure*.
			

.. list-table:: Physical Components Identifier Structure
   :name: physical-components-identifier-structure
   :widths: 15 10 10 65
      
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - Type
      - 1
      - 0
      - 2- DIMM
   - 
      - *Reserved*
      - 1
      - 1
      - Reserved, must be zero.
   - 
      - Length
      - 2
      - 2
      - Length in bytes for this Structure.
   - 
      - Flag
      - 2
      - 4
      - 
        Bit [0] - 0 indicates that this is not a top level memory aggregator. DIMM is typically behind a memory controller or a socket device or both.

        Bit [1] - 1 indicates a physical element of the topology. Set to 0 to indicate a logical element of the topology

        Bit [2] and [3]::

          00 - Indicates that all components aggregated by this device implement volatile memory
          01 - Indicates that components aggregated by this device implement both volatile and non-volatile memory
          10 - Indicates that all components aggregated by this device implement non-volatile memory
          11 - Reserved

        Bit [4] - Bit [15] Reserved
   - 
      - *Reserved*
      - 2
      - 6
      - Reserved, must be zero.
   - 
      - Physical Component Identifier
      - 2
      - 8
      - Uniquely identifies the physical memory component in the system.
   - 
      - *Reserved*
      - 2
      - 10
      - Reserved, must be zero.
   - 
      - Size of DIMM
      - 4
      - 12
      - Size in MB of the DIMM device.
   - 
      - SMBIOS Handle
      - 4
      - 16
      - Refers to Type 17 table handle of corresponding SMBIOS
        record. The platform indicates that this field is not valid
        by setting a value of 0xFFFFFFFF. If the platform provides a
        valid handle, the upper 2 bytes must be 0 ( since SMBIOS
        handles are 2 bytes only).
        NOTE: The use of this handle is for management software to
        be able to cross-reference the physical DIMM described in
        SMBIOS against the topology described in this table. It is
        not expected that OSPM will utilize this field.


.. _boot-graphics-resource-table-bgrt:

Boot Graphics Resource Table (BGRT)
#############################################

The Boot Graphics Resource Table (BGRT) is an optional table that
provides a mechanism to indicate that an image was drawn on the screen
during boot, and some information about the image.

The table is written when the image is drawn on the screen. This should
be done after it is expected that any firmware components that may write
to the screen are done doing so and it is known that the image is the
only thing on the screen. If the boot path is interrupted (e.g., by a
key press), the valid bit within the status field should be changed to 0
to indicate to the OS that the current image is invalidated.

This table is only supported on UEFI systems.

.. list-table:: Boot Graphics Resource Table Fields
   :name: boot-graphics-resource-table-fields
   :widths: 15 10 10 65
      
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - **Header**
      -  
      -  
      -  
   - 
      - Signature
      - 4
      - 0
      - "BGRT" Signature for the table.
   - 
      - Length
      - 4
      - 4
      - Length, in bytes, of the entire table
   - 
      - Revision
      - 1
      - 8
      - 1
   - 
      - Checksum
      - 1
      - 9
      - Entire table must sum to zero.
   - 
      - OEMID
      - 6
      - 10
      - OEM ID
   - 
      - OEM Table ID
      - 8
      - 16
      - The table ID is the manufacturer model ID.
   - 
      - OEM Revision
      - 4
      - 24
      - OEM revision for supplied OEM Table ID.
   - 
      - Creator ID
      - 4
      - 28
      - Vendor ID of utility that created the table.
   - 
      - Creator Revision
      - 4
      - 32
      - Revision of utility that created the table.
   - 
      - 
      -  
      -  
      -  
   - 
      - Version
      - 2
      - 36
      - 2-bytes (16 bit) version ID. This value must be 1.
   - 
      - Status
      - 1
      - 38
      - 1-byte status field indicating current status of the image::

          Bits [7:3] = Reserved (must be zero)
          Bits [2:1] = *Orientation Offset* . These bits describe the clockwise degree offset from the image's default orientation.
                       [00] = 0, no offset
                       [01] = 90
                       [10] = 180
                       [11] = 270
   - 
      - Image Type
      - 1
      - 39
      - 1-byte enumerated type field indicating format of the image::

           0 = Bitmap
           1 - 255 Reserved (for future use)
   - 
      - Image Address
      - 8
      - 40
      - 8-byte (64 bit) physical address pointing to the firmware's in-memory copy of the image bitmap.
   - 
      - Image Offset X
      - 4
      - 48
      - A 4-byte (32-bit) unsigned long describing the display
        X-offset of the boot image. (X, Y) display offset of the top
        left corner of the boot image. The top left corner of the
        display is at offset (0, 0).
   - 
      - Image Offset Y
      - 4
      - 52
      - A 4-byte (32-bit) unsigned long describing the display
        Y-offset of the boot image. (X, Y) display offset of the top
        left corner of the boot image. The top left corner of the
        display is at offset (0, 0).

The BGRT is a dynamic ACPI table that enables boot firmware to provide
OPSM with a pointer to the location in memory where the boot graphics
image is stored.


.. _version:

Version
$$$$$$$$$$$$$$$$$

The version field identifies which revision of the BGRT table is
implemented. The version field should be set to 1.

.. _status:

Status
$$$$$$$$$$$$$$$$

.. table:: Status Description Field
   :name: status-description-field

   +-----------------------------------+-----------------------------------+
   | **Offset**                        | **Field Name**                    |
   +-----------------------------------+-----------------------------------+
   | Bit 0                             | Displayed                         |
   +-----------------------------------+-----------------------------------+

The status field contains information about the current status of the
table. The Valid bit is bit 0 of the lowest byte. It should be set to 1
while the image resource is displayed on the screen, and set to 0 while
it is not displayed.

All other bits are reserved.

.. _image-type:

Image Type
$$$$$$$$$$$

.. table:: Image Type Description Field
   :name: image-type-description-field

   +-----------------------------------+-----------------------------------+
   | **Value**                         | **Definition**                    |
   +-----------------------------------+-----------------------------------+
   | 0                                 | Image Type is Bitmap              |
   +-----------------------------------+-----------------------------------+

The Image type field contains information about the format of the image
being returned. If the value is 0, the Image Type is Bitmap. The format
for a Bitmap is defined atthe reference located in "Links to
ACPI-Related Documents" ( *http://uefi.org/acpi* ) under the heading
"Types of Bitmaps".

All other values not defined in the table are reserved for future use.

.. _image-address:

Image Address
$$$$$$$$$$$$$$

The Image Address contains the location in memory where an in-memory
copy of the boot image can be found. The image should be stored in
EfiBootServicesData, allowing the system to reclaim the memory when the
image is no longer needed.

Implementations must present the image in a 24 bit bitmap with pixel
format 0xRRGGBB, or a32-bit bitmap with the pixel format 0xrrRRGGBB,
where 'rr' is reserved.

.. _image-offset:

Image Offset
$$$$$$$$$$$$$

The Image Offset contains 2 consecutive 4 byte unsigned longs describing
the (X, Y) display offset of the top left corner of the boot image. The
top left corner of the display is at offset (0, 0).


.. _image-offset-1:

.. figure:: Images/ACPI_Software_Programming_Model-8.png

   Image Offset


.. _firmware-performance-data-table-fpdt:

Firmware Performance Data Table (FPDT)
#######################################

This section describes the format of the Firmware Performance Data Table
(FPDT), which provides sufficient information to describe the platform
initialization performance records. This information represents the boot
performance data relating to specific tasks within the firmware boot
process. The FPDT includes only those mileposts that are part of every
platform boot process:

-  End of reset sequence (Timer value noted at beginning of platform
   boot firmware initialization - typically at reset vector)
-  Handoff to OS Loader

This information represents the firmware boot performance data set that
would be used to track performance of each UEFI phase, and would be
useful for tracking impacts resulting from changes due to
hardware/software configuration.

All timer values are express in 1 nanosecond increments. For example, if
a record indicates an event occurred at a timer value of 25678, this
means that 25.678 microseconds have elapsed from the last reset of the
timer measurement. All timer values will be required to have an accuracy
of +/- 10%.

.. list-table:: Firmware Performance Data Table (FPDT) Format
   :name: firmware-performance-data-table-fpdt-format
   :widths: 15 10 10 65
      
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - **Header**
      -  
      -  
      -  
   - 
      - Signature
      - 4
      - 0
      - 'FPDT' Signature for the Firmware Performance Data Table.
   - 
      - Length
      - 4
      - 4
      - The length of the table, in bytes, of the entire FPDT.
   - 
      - Revision
      - 1
      - 8
      - The revision of the structure corresponding to the signature
        field for this table.
        For the Firmware Performance Data Table conforming to this
        revision of the specification, the revision is 1.
   - 
      - Checksum
      - 1
      - 9
      - The entire table, including the checksum field, must add to
        zero to be considered valid.
   - 
      - OEMID
      - 6
      - 10
      - An OEM-supplied string that identifies the OEM.
   - 
      - OEM Table ID
      - 8
      - 16
      - An OEM-supplied string that the OEM uses to identify this particular data table.
   - 
      - OEM Revision
      - 4
      - 24
      - An OEM-supplied revision number.
   - 
      - Creator ID
      - 4
      - 28
      - The Vendor ID of the utility that created this table.
   - 
      - Creator Revision
      - 4
      - 32
      - The revision of the utility that created this table.
   - 
      - 
      -  
      -  
      -  
   - 
      - Performance Records
      - --
      - 36
      - The set of Performance Records.
	  
	  
.. _performance-record-format:

Performance Record Format
$$$$$$$$$$$$$$$$$$$$$$$$$$

A performance record is comprised of a sub-header including a record
type and length, and a set of data, which may include a timer. The
format of the record layout is specific to the record type. In this
manner, records are only as large as needed to contain the specific type
of data to be conveyed.

.. list-table:: Performance Record Structure
   :name: performance-record-structure
   :widths: 15 10 10 65
      
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - Performance Record Type
      - 2
      - 0
      - This value depicts the format and contents of the performance record.
   - 
      - Record Length
      - 1
      - 2
      - This value depicts the length of the performance record, in bytes.
   - 
      - Revision
      - 1
      - 3
      - This value is updated if the format of the record type is
        extended. Any changes to a performance record layout must be
        backwards-compatible in that all previously defined fields
        must be maintained if still applicable, but newly defined
        fields allow the length of the performance record to be
        increased. Previously defined record fields must not be
        redefined, but are permitted to be deprecated.
   - 
      - Data
      - --
      - 4
      - The content of this field is defined by the Performance Record Type definition.


.. _performance-record-types:

Performance Record Types
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

The table below describes the various types of records contained within
the FPDT, and their associated Performance Record Type. Note that unless
otherwise specified, multiple performance records are permitted in the
FPDT for a given type, because some events can occur multiple times
during the boot process.

.. list-table:: Performance Record Types
   :name: performance-record-types-1
   :widths: 20 20 60

   - 
     - **Record Type Value**
     - **Type**
     - **Description**
   - 
     - 0x0000
     - Firmware Basic Boot Performance Pointer Record
     - Record containing a pointer to the Basic Boot Performance Data Record.
   -
     - 0x0001
     - S3 Performance Table Pointer Record
     - Record containing a pointer to an S3 Performance Table.
   -
     - 0x0002 - 0x0FFF
     - Reserved
     - Reserved for ACPI specification usage.
   - 
     - 0x1000 - 0x1FFF
     - Reserved
     - Reserved for Platform Vendor usage.
   -
     - 0x2000 - 0x2FFF
     - Reserved
     - Reserved for Hardware Vendor usage.
   - 
     - 0x3000 - 0x3FFF
     - Reserved
     - Reserved for platform firmware Vendor usage.
   - 
     - 0x4000 - 0xFFFF
     - Reserved
     - Reserved for future use
 

.. _runtime-performance-record-types:

Runtime Performance Record Types
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

The table below describes the various types of runtime records and their
associated Runtime Performance Record types. These Records are not
contained within the FPDT; they are referenced by their respective
pointer records in the FPDT.

.. list-table:: Runtime Performance Record Types
   :name: runtime-performance-record-types-1
   :widths: 15 15 70
      
   - 
      - **Record Type Value**
      - **Type**
      - **Description**
   - 
      - 0x0000
      - Basic S3 Resume Performance Record
      - Performance record describing minimal firmware performance metrics for S3 resume operations
   - 
      - 0x0001
      - Basic S3 Suspend Performance Record
      - Performance record describing minimal firmware performance metrics for S3 suspend operations
   - 
      - 0x0002
      - Firmware Basic Boot Performance Data Record
      - Performance record showing basic performance metrics for critical phases of the firmware boot process.
   - 
      - 0x0003 - 0x0FFF
      - Reserved
      - Reserved for ACPI specification usage.
   - 
      - 0x1000 - 0x1FFF
      - Reserved
      - Reserved for Platform Vendor usage.
   - 
      - 0x2000 - 0x2FFF
      - Reserved
      - Reserved for Hardware Vendor usage.
   - 
      - 0x3000 - 0x3FFF
      - Reserved
      - Reserved for platform firmware Vendor usage.
   - 
      - 0x4000 - 0xFFFF
      - Reserved
      - Reserved for future use
	  

.. _s3-performance-table-pointer-record:

S3 Performance Table Pointer Record
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

The S3 Performance Table Pointer Record contains a pointer to the S3
Performance Table. The S3 Performance Table itself exists in a range of
memory described as ACPI AddressRangeReserved in the system memory map.
The record pointer is a required entry in the FPDT for any system
supporting the S3 state, and the pointer must point to a valid static
physical address. Only one of these records will be produced.

.. list-table:: S3 Performance Table Pointer Record
   :name: s3-performance-table-pointer-record-1
   :widths: 15 10 10 65
   
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - Performance Record Type
      - 2
      - 0
      - 1 - S3 Performance Table Record
   - 
      - Record Length
      - 1
      - 2
      - 16 - This value depicts the length of the performance record, in bytes.
   - 
      - Revision
      - 1
      - 3
      - 1 - Revision of this Performance Record
   - 
      - *Reserved*
      - 4
      - 4
      - Reserved
   - 
      - S3PT Pointer
      - 8
      - 8
      - 64-bit processor-relative physical address of the S3 Performance Table


.. _firmware-basic-boot-performance-pointer-record:

Firmware Basic Boot Performance Pointer Record
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

The Firmware Basic Boot Performance Pointer Record contains a pointer to
the Firmware Basic Boot Performance Data Record. The Firmware Basic Boot
Performance Data Record itself exists in a range of memory described as
ACPI AddressRangeReserved in the system memory map. The record pointer
is a required entry in the FPDT for any system and the pointer must
point to a valid static physical address. Only one of these records will
be produced.

.. list-table:: S4 Performance Table Pointer Record
   :name: s4-performance-table-pointer-record
   :widths: 15 10 10 65
   
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - Performance Record Type
      - 2
      - 0
      - 0 - Firmware Basic Boot Performance Pointer Record
   - 
      - Record Length
      - 1
      - 2
      - 16 - This value depicts the length of the performance record, in bytes.
   - 
      - Revision
      - 1
      - 3
      - 1 - Revision of this Performance Record
   - 
      -  *Reserved*
      - 4
      - 4
      - Reserved
   - 
      - FBPT Pointer
      - 8
      - 8
      - 64-bit processor-relative physical address of the Firmware Basic Boot Performance Table


.. _s3-performance-table:

S3 Performance Table
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

The S3 Performance Table resides outside of the FPDT. It includes a
header, defined in :ref:`basic-s3-resume-performance-record` , and one or more
Performance Records.

All event entries must be initialized to zero during the initial boot
sequence, and overwritten during the platform runtime firmware S3 resume
sequence. The S3 Performance Table must include the Basic S3 Resume
Performance Record. Other entries are optional.

.. list-table:: S3 Performance Table Header
   :name: s3-performance-table-header
   :widths: 15 10 10 65
   
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **escription**
   - 
      - Signature
      - 4
      - 0
      - 'S3PT' is the signature to use.
   - 
      - Length
      - 4
      - 4
      - Length of the S3 Performance Table. This includes the header
        and allocated size of the subsequent records. This size
        would at minimum include the size of the header and the
        Basic S3 Resume Performance Record.
			

.. list-table:: Basic S3 Resume Performance Record
   :name: basic-s3-resume-performance-record
   :widths: 15 10 10 65
      
   - 
       - **Field**
       - **Byte Length**
       - **Byte Offset**
       - **Description**
   - 
      - Runtime Performance Record Type
      - 2
      - 0
      - 0 - The Basic S3 Resume Performance Record Type. Zero to one of these records will be produced.
   - 
      - Record Length
      - 1
      - 2
      - 24 - The value depicts the length of this performance record, in bytes.
   - 
      - Revision
      - 1
      - 3
      - 1 - Revision of this Performance Record
   - 
      - Resume Count
      - 4
      - 4
      - A count of the number of S3 resume cycles since the last full boot sequence.
   - 
      - FullResume
      - 8
      - 8
      - Timer recorded at the end of platform runtime firmware S3
        resume, just prior to handoff to the OS waking vector. Only
        the most recent resume cycle's time is retained.
   - 
      - AverageResume
      - 8
      - 16
      - Average timer value of all resume cycles logged since the
        last full boot sequence, including the most recent resume.
        Note that the entire log of timer values does not need to be
        retained in order to calculate this average.
        AverageResumenew = (AverageResumeold \* (ResumeCount -1) +
        FullResume) / ResumeCount
			

.. list-table:: Basic S3 Suspend Performance Record
   :name: basic-s3-suspend-performance-record
   :widths: 15 10 10 65
      
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - Runtime Performance Record Type
      - 2
      - 0
      - 1 - The Basic S3 Suspend Performance Record Type. Zero to one of these records will be produced.
   - 
      - Record Length
      - 1
      - 2
      - 20 - The value depicts the length of this performance record, in bytes.
   - 
      - Revision
      - 1
      - 3
      - 1 - Revision of this Performance Record
   - 
      - SuspendStart
      - 8
      - 4
      - Timer value recorded at the OS write to SLP_TYP upon entry to
        S3. Only the most recent suspend cycle's timer value is retained.
   - 
      - SuspendEnd
      - 8
      - 12
      - Timer value recorded at the final firmware write to SLP_TYP
        (or other mechanism) used to trigger hardware entry to S3.
        Only the most recent suspend cycle's timer value is retained.


.. _firmware-basic-boot-performance-table:

Firmware Basic Boot Performance Table
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

The Firmware Basic Boot Performance Table resides outside of the FPDT.
It includes a header, defined in :ref:`firmware-basic-boot-performance-table-header` , and one or
more Performance Records.

All event entries will be overwritten during the platform runtime
firmware S4 resume sequence. The Firmware Basic Boot Performance Table
must include the Firmware Basic Boot Performance Table.

.. list-table:: Firmware Basic Boot Performance Table Header
   :name: firmware-basic-boot-performance-table-header
   :widths: 15 10 10 65
   
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - Signature
      - 4
      - 0
      - 'FBPT' is the signature to use.
   - 
      - Length
      - 4
      - 4
      - Length of the Firmware Basic Boot Performance Table. This
        includes the header and allocated size of the subsequent
        records. This size would at minimum include the size of the
        header and the Firmware Basic Boot Performance Record.


.. _firmware-basic-boot-performance-data-record:

Firmware Basic Boot Performance Data Record
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

A firmware basic boot performance data record which contains timer
information associated with final OS loader activity as well as the data
associated with starting and ending boot time information. Only one of
these records will be produced.

.. list-table:: Firmware Basic Boot Performance Data Record Structure
   :name: firmware-basic-boot-performance-data-record-structure
   :widths: 15 10 10 65
      
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - Performance Record Type
      - 2
      - 0
      - 2 - Firmware Basic Boot Performance Data Record
   - 
      - Record Length
      - 1
      - 2
      - 48 - This value depicts the length of the performance record, in bytes.
   - 
      - Revision
      - 1
      - 3
      - 2 - Revision of this Performance Record
   - 
      - *Reserved*
      - 4
      - 4
      - Reserved
   - 
      - Reset End
      - 8
      - 8
      - Timer value logged at the beginning of firmware image  execution. This may not always be zero or near zero.
   - 
      - OS Loader LoadImage Start
      - 8
      - 16
      - Timer value logged just prior to loading the OS boot loader into memory. For non-UEFI compatible boots, this field must be zero.
   - 
      - OS Loader StartImage Start
      - 8
      - 24
      - Timer value logged just prior to launching the currently loaded OS boot loader image. For non-UEFI compatible boots, the timer value logged will be just prior to the INT 19h handler invocation.
   - 
      - ExitBootServices Entry
      - 8
      - 32
      - Timer value logged at the point when the OS loader calls the
        ExitBootServices function for UEFI compatible firmware.
        For non-UEFI compatible boots, this field must be zero.
   - 
      - ExitBootServices Exit
      - 8
      - 40
      - Timer value logged at the point just prior to the OS loader
        gaining control back from the ExitBootServices function for
        UEFI compatible firmware. For non-UEFI compatible boots, this field must be zero.
			
			

.. _generic-timer-description-table-gtdt:

Generic Timer Description Table (GTDT)
################################################

This section describes the format of the Generic Timer Description Table
(GTDT), which provides OSPM with information about a system's Generic
Timers configuration. The Generic Timer (GT) is a standard timer
interface implemented on ARM processor-based systems. The GT hardware
specification can be found at *Links to ACPI-Related Documents* (
*http://uefi.org/acpi* ) under the heading *ARM Architecture* . The GTDT
provides OSPM with information about a system's GT interrupt
configurations, for both per-processor timers, and platform
(memory-mapped) timers.

The GT specification defines the following per-processor timers:

-  Secure EL1 timer,
-  Non-Secure EL1 timer,
-  EL2 timer,
-  Virtual EL1 timer,
-  Virtual EL2 timer,

and defines the following memory-mapped Platform timers:

-  GT Block,
-  Server Base System Architecture (SBSA) Generic Watchdog.

.. list-table:: GTDT Table Structure
   :name: gtdt-table-structure
   :widths: 15 10 10 65
      
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - **Header**
      -  
      -  
      -  
   - 
      - Signature
      - 4
      - 0
      - 'GTDT'. Signature for the Generic Timer Description Table.
   - 
      - Length
      - 4
      - 4
      - Length, in bytes, of the entire Generic Timer Description Table.
   - 
      - Revision
      - 1
      - 8
      - 3
   - 
      - Checksum
      - 1
      - 9
      - Entire table must sum to zero.
   - 
      - OEMID
      - 6
      - 10
      - OEM ID.
   - 
      - OEM Table ID
      - 8
      - 16
      - The manufacturer model ID.
   - 
      - OEM Revision
      - 4
      - 24
      - OEM revision for supplied OEM Table ID.
   - 
      - Creator ID
      - 4
      - 28
      - Vendor ID of utility that created the table.
   - 
      - Creator Revision
      - 4
      - 32
      - Revision of utility that created the table.
   - 
      - 
      -  
      -  
      -  
   - 
      - CntControlBase Physical Address
      - 8
      - 36
      - The 64-bit physical address at which the Counter Control
        block is located.This value is optional if the system
        implements EL3 (Security Extensions). If not provided, this
        field must be 0xFFFFFFFFFFFFFFFF.
   - 
      - Reserved
      - 4
      - 44
      - Must be zero
   - 
      - Secure EL1 Timer GSIV
      - 4
      - 48
      - GSIV for the secure EL1 timer. This value is optional, as an
        operating system executing in the non-secure world (EL2 or
        EL1), will ignore the content of these fields.
   - 
      - Secure EL1 Timer Flags
      - 4
      - 52
      - Flags for the secure EL1 timer (defined below). This value is
        optional, as an operating system executing in the non-secure
        world (EL2 or EL1) will ignore the content of this field.
   - 
      - Non-Secure EL1 Timer GSIV
      - 4
      - 56
      - GSIV for the non-secure EL1 timer.
   - 
      - Non-Secure EL1 Timer Flags
      - 4
      - 60
      - Flags for the non-secure EL1 timer (defined below).
   - 
      - Virtual EL1 Timer GSIV
      - 4
      - 64
      - GSIV for the virtual EL1 timer.
   - 
      - Virtual EL1 Timer Flags
      - 4
      - 68
      - Flags for the virtual EL1 timer (defined below)
   - 
      - EL2 Timer GSIV
      - 4
      - 72
      - GSIV for the EL2 timer.
   - 
      - EL2 Timer Flags
      - 4
      - 76
      - Flags for the EL2 timer(defined below).
   - 
      - CntReadBase Physical Address
      - 8
      - 80
      - The 64-bit physical address at which the Counter Read block
        is located. This value is optional if the system implements EL3
        (Security Extensions). If not provided, this field must be
        0xFFFFFFFFFFFFFFFF.
   - 
      - Platform Timer Count
      - 4
      - 88
      - Number of entries in the Platform Timer Structure[] array
   - 
      - Platform Timer Offset
      - 4
      - 92
      - Offset to the Platform Timer Structure[] array from the start of this table
   - 
      - Virtual EL2 Timer GSIV
      - 4
      - 96
      - GSIV for the virtual EL2 timer. This field is mandatory for
        systems implementing ARMv8.1 VHE. For systems not
        implementing ARMv8.1 VHE, this field is 0.
   - 
      - Virtual EL2 Timer Flags
      - 4
      - 100
      - Flags for the virtual EL2 timer (defined below). This field
        is mandatory for systems implementing ARMv8.1 VHE. For
        systems not implementing ARMv8.1 VHE, this field is 0.
   - 
      - Platform Timer Structure[]
      - ---
      - Platform Timer Offset
      - Array of Platform Timer Type structures describing
        memory-mapped Timers available on this platform. These
        structures are described in the sections below.
			
The following flags each have the same definition, as shown in the table below: Secure EL1 Timer Flags, Non-Secure EL1 Timer Flags, EL2 Timer Flags, Virtual EL1 Timer Flags, and Virtual EL2 Timer Flags. 
   
.. list-table:: Flag Definitions: Secure EL1 Timer, Non-Secure EL1 Timer, EL2 Timer, Virtual EL1 Timer and Virtual EL2 Timer
   :name: flag-definitions-secure-el1-timer-non-secure-el1-timer-el2-timer-virtual-el1-timer-and-virtual-el2-timer
   :widths: 15 10 10 65
      
   - 
      - **Bit Field**
      - **Bit Offset**
      - **Number of bits**
      - **Description**
   - 
      - Timer interrupt Mode
      - 0
      - 1
      - This bit indicates the mode of the timer interrupt:: 

          1: Interrupt is Edge triggered
          0: Interrupt is Level triggered
   - 
      - Timer Interrupt polarity
      - 1
      - 1
      - This bit indicates the polarity of the timer interrupt::

          1: Interrupt is Active low
          0: Interrupt is Active high
   - 
      - Always-on Capability
      - 2
      - 1
      - This bit indicates the always-on capability of the timer implementation::
       
          1: This timer is guaranteed to assert its interrupt and wake a processor, regardless of the processor's power state. All of the methods by which an ARM Generic Timer may generate an interrupt must be supported, and must be capable of waking the processor.
          0: This timer may lose context or may not be guaranteed to assert interrupts when its associated processor enters a low-power state
   - 
      - *Reserved*
      - 3
      - 29
      - Reserved, must be zero.
		 
The GTDT Platform Timer Structure [] field is an array of Platform Timer
Type structures, each of which describes the configuration of an
available platform timer. These timers are in addition to the
per-processor timers described above them in the GTDT.


.. list-table:: Platform Timer Type Structures
   :name: platform-timer-type-structures
   :widths: 20 80
   
   - 
      - **Value**
      - **Description**
   - 
      - 0
      - GT Block
   - 
      - 1
      - SBSA Generic Watchdog
   - 
      - 0x02-0xFF
      - Reserved for future use

The first byte of each structure declares the type of that structure
and the second and third bytes declare the length of that structure.


.. _gt-block-structure:

GT Block Structure
$$$$$$$$$$$$$$$$$$

The GT Block is a standard timer block that is mapped into the system address space. Each GT Block implements up to 8 GTs (GT0 - GT7).

The format of the GT Block structure is shown in the following table. 

.. list-table:: GT Block Structure Format
   :name: gt-block-structure-format
   :widths: 15 10 10 65

   - 
     - **Field**
     - **Byte Length**
     - **Byte Offset**
     - **Description**
   - 
     - Type
     - 1
     - 0
     - 0x0 GT Block
   -
     - Length
     - 2
     - 1
     - 20+n*40, where n is the number of timers implemented in the GT Block
   -
     - Reserved
     - 1
     - 3
     - Must be zero
   - 
     - GT Block Physical address (CntCtlBase)
     - 8
     - 4
     - The 64-bit physical address at which the GT CntCTLBase Block is located
   - 
     - GT Block Timer Count
     - 4
     - 12
     - Number of Timers implemented in this GT Block ('n'). . Must be less than or equal to 8.
   - 
     - GT Block Timer Offset
     - 4
     - 16
     - Offset to the Platform Timer Structure array from the start of this structure
   -
     - GT Block Timer Structure[]
     - n*40
     - GT Block Timer Offset
     - Array of GT Block Timer Structures. See the GT Block Timer Structure Format table. 


.. list-table:: GT Block Timer Structure Format
   :name: gt-block-timer-structure-format
   :widths: 15 10 10 65
      
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - GT Frame Number
      - 1
      - 0
      - The frame number (0-7) for this timer ('x')
   - 
      - Reserved
      - 3
      - 1
      - Must be zero
   - 
      - GTx Physical Address (CntBaseX)
      - 8
      - 4
      - Physical Address at which the CntBase block for GTx is located
   - 
      - GTx Physical Address (CntEL0BaseX)
      - 8
      - 12
      - Physical Address at which the CntEL0Base block for GTx is
        located. If this block is not implemented for GTx, must be
        0xFFFFFFFFFFFFFFFF.
   - 
      - GTx Physical Timer GSIV
      - 4
      - 20
      - GSIV for the GTx physical timer
   - 
      - GTx Physical Timer Flags
      - 4
      - 24
      - Flags for the GTx physical timer. See Flag Definitions:
        GT Block Physical Timers and Virtual Timers. 
   - 
      - GTx Virtual Timer GSIV
      - 4
      - 28
      - GSIV for the GTx virtual timer If the Virtual Timer is not
        implemented for GTx, this field must be 0.
   - 
      - GTx Virtual Timer Flags
      - 4
      - 32
      - Flags for the GTx virtual timer, if implemented. See 
        Flag Definitions: GT Block Physical Timers and Virtual Timers. 
   - 
      - GTx Common Flags
      - 4
      - 36
      - See Common Flags. 
			

.. list-table:: Flag Definitions: GT Block Physical Timers and Virtual Timers
   :name: flag-definitions-gt-block-physical-timers-and-virtual-timers
   :widths: 15 10 10 65
   
   - 
      - Bit Field
      - Bit Offset
      - Number of bits
      - Description
   - 
      - Timer interrupt Mode
      - 0
      - 1
      - This bit indicates the mode of the timer interrupt::
	  
          1: Interrupt is Edge triggered.
          0: Interrupt is Level triggered.
   - 
      - Timer Interrupt polarity
      - 1
      - 1
      - This bit indicates the polarity of the timer interrupt::

          1: Interrupt is Active low
          0: Interrupt is Active high
   - 
      - Reserved
      - 2
      - 30
      - Reserved, must be zero.



Flag Definitions: Common Flags

.. list-table:: Flag Definitions - Common Flags
   :name: flag-definitions-common-flags
   :widths: 15 10 10 65
   
   - 
      - **Bit Field**
      - **Bit Offset**
      - **Number of bits**
      - **Description**
   - 
      - Secure Timer
      - 0
      - 1
      - This bit indicates whether the timer is secure or non-secure::
	  
          1: Timer is Secure
          0: Timer is Non-secure
   - 
      - Always-on Capability
      - 1
      - 1
      - This bit indicates the always-on capability of the Physical and Virtual Timers implementation::

          1: This timer is guaranteed to assert its interrupt and wake a processor, regardless of the processor's power state. All of the methods by which an ARM Generic Timer may generate an interrupt must be supported, and must be capable of waking the processor.
          0: This timer may lose context or may not be guaranteed to assert interrupts when its associated processor enters a low-power state.
   - 
      - Reserved
      - 2
      - 30
      - Reserved, must be zero.
		 

.. _sbsa-generic-watchdog-structure:

SBSA Generic Watchdog Structure
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

The SBSA Generic Watchdog is a Platform GT with built-in support for
use as the Watchdog timer on Server Base System Architecture
(SBSA)-compliant platforms.

The format of the SBSA Generic Watchdog structure is shown in the corresponding table below.

For more information about SBSA, see 
http://infocenter.arm.com/help/index.jsp?topic=/com.arm.doc.den0029/index.html. 


.. list-table:: SBSA Generic Watchdog Structure Format
   :name: sbsa-generic-watchdog-structure-format
   :widths: 15 10 10 65
   
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - Type
      - 1
      - 0
      - 0x1 Watchdog GT
   - 
      - Length
      - 2
      - 1
      - 28
   - 
      - Reserved
      - 1
      - 3
      - Must be zero
   - 
      - RefreshFrame Physical Address
      - 8
      - 4
      - Physical Address at which the RefreshFrame block is located
   - 
      - WatchdogControlFrame Physical Address
      - 8
      - 12
      - Physical Address at which the Watchdog Control Frame block is located
   - 
      - Watchdog Timer GSIV
      - 4
      - 20
      - GSIV for the SBSA Generic Watchdog timer
   - 
      - Watchdog Timer Flags
      - 4
      - 24
      - Flags for the SBSA Generic Watchdog timer. See Flag Definitions: SBSA Generic Watchdog Timer. 



.. list-table:: Flag Definitions - SBSA Generic Watchdog Timer
   :name: flag-definitions-sbsa-generic-watchdog-timer
   :widths: 15 10 10 65
   
   - 
      - Bit Field
      - Bit Offset
      - Number of bits
      - Description
   - 
      - Timer interrupt Mode
      - 0
      - 1
      - This bit indicates the mode of the timer interrupt::
	  
           1: Interrupt is Edge triggered
           0: Interrupt is Level triggered
   - 
      - Timer Interrupt polarity
      - 1
      - 1
      - This bit indicates the polarity of the timer interrupt::
	  
          1: Interrupt is Active low
          0: Interrupt is Active high
   - 
      - Secure Timer
      - 2
      - 1
      - This bit indicates whether the timer is secure or non-secure::
	  
          1: Timer is Secure
          0: Timer is Non-secure
   - 
      - Reserved
      - 3
      - 29
      - Reserved, must be zero.
		 

.. _nvdimm-firmware-interface-table-nfit:

NVDIMM Firmware Interface Table (NFIT)
#######################################

.. _nfit-overview:

NFIT Overview
$$$$$$$$$$$$$$

This optional table provides information that allows OSPM to enumerate
NVDIMMs present in the platform and associate system physical address
ranges created by the NVDIMMs. NVDIMMs are represented by zero or more
NVDIMM devices under a single NVDIMM root device in ACPI namespace.

OSPM evaluates NFIT only during system initialization. Any changes to
the NVDIMM state at runtime or information regarding hot added NVDIMMs
are communicated using the \_FIT method (See :ref:`fit-firmware-interface-table` ) of the NVDIMM
root device.

The NFIT consists of the following structures:

#. System Physical Address (SPA) Range Structure(s) (see Section 5.2.25.2) – Describes the SPA ranges occupied by NVDIMMs and the types of the SPA ranges.
#. NVDIMM Region Mapping Structure(s) (see Section 5.2.25.3)  – Describes mappings of NVDIMM regions to SPA ranges and NVDIMM region properties.
#. Interleave Structure(s) (see Section 5.2.25.4)  – Describes the various interleave options used by NVDIMM regions.
#. SMBIOS Management Information Structure(s) (see Section 5.2.25.5) – Describes SMBIOS Table entries for hot added NVDIMMs.
#. NVDIMM Control Region Structure(s) (see Section 5.2.25.6) – Describes NVDIMM function interfaces, and if applicable, their Block Control Windows.
#. NVDIMM Block Data Window Region Structure(s) (see Section 5.2.25.7) – Describes Block Data Windows for a NVDIMM function interfaces that have Block Control Windows.
#. Flush Hint Address Structure(s) (see Section 5.2.25.8) – Describes special system physical addresses that when written help achieve durability for writes to NVDIMM regions.
#. Platform Capabilities Structure (see Section 5.2.25.9) – Describes the Platform Capabilities to inform OSPM of platform-wide NVDIMM capabilities.


The following figure illustrates the above structures and how they are associated with each other.

.. _nvdimm-firmware-interface-table-nfit-overview:

.. figure:: Images/ACPI_Software_Programming_Model-9.png

   **NVDIMM Firmware Interface Table (NFIT) Overview**


The following table defines the NFIT.

.. list-table:: NVDIMM Firmware Interface Table (NFIT)
   :name: nvdimm-firmware-interface-table-nfit-table
   :widths: 15 10 15 60

   - 
     - **Field**
     - **Byte Length**
     - **Byte Offset**
     - **Description**
   -
     - **Header**
     - 
     - 
     -
   - 
     - Signature
     - 4
     - 0
     - 'NFIT' is Signature for this table
   - 
     - Length
     - 4
     - 4
     - Length in bytes for entire table.
   -
     - Revision
     - 1
     - 8
     - 1
   -
     - Checksum
     - 1
     - 9
     - Entire table must sum to zero
   - 
     - OEMID
     - 6
     - 10
     - OEM ID
   - 
     - OEM Table ID
     - 8
     - 16
     - The table ID is the manufacturer model ID
   -
     - OEM Revision
     - 4
     - 24
     - OEM revision of table for supplied OEM Table ID
   -
     - Creator ID
     - 4
     - 28
     - Vendor ID of utility that created the table
   -
     - Creator Revision
     - 4
     - 32
     - Revision of utility that created the table
   -
     - 
     - 
     - 
     -
   -
     - Reserved
     - 4
     - 36
     - NFIT Structure[n]
   -
     - ---
     - 40
     - A list of NFIT structures for this implementation.
     - Each NFIT Structure must start with a 2 byte Type field followed by a 2 byte length field. This allows OSPM to ignore unrecognized types. Supported NFIT Structure types are listed in :ref:`nfit-structure-types`.


.. list-table:: NFIT Structure Types
   :name: nfit-structure-types
   :widths: 20 80
   
   - 
      - **Value**
      - **Description**
   - 
      - 0
      - System Physical Address (SPA) Range Structure
   - 
      - 1
      - NVDIMM Region Mapping Structure
   - 
      - 2
      - Interleave Structure
   - 
      - 3
      - SMBIOS Management Information Structure
   - 
      - 4
      - NVDIMM Control Region Structure
   - 
      - 5
      - NVDIMM Block Data Window Region Structure
   - 
      - 6
      - Flush Hint Address Structure
   - 
      - 7
      - Platform Capabilities Structure
   - 
      - 8-0xFFFF
      - Reserved
		 

.. _system-physical-address-spa-range-structure:

System Physical Address (SPA) Range Structure
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

This structure describes the system physical address ranges occupied by
NVDIMMs, and their corresponding Region Types.

System physical address ranges described as Virtual CD or Virtual Disk
shall be described as AddressRangeReserved in E820, and EFI Reserved
Memory Type in the UEFI GetMemoryMap.

Platform is allowed to implement this structure just to describe system
physical address ranges that describe Virtual CD and Virtual Disk. For
Virtual CD Region and Virtual Disk Region (both volatile and
persistent), the following fields - Proximity Domain, SPA Range
Structure Index, Flags, and Address Range Memory Mapping Attribute, are
not relevant and shall be set to 0.

The default mapping of the NVDIMM Control Region shall be UC memory
attributes with AddressRangeReserved type in E820 and EfiMemoryMappedIO
type in UEFI GetMemoryMap. The default mapping of the NVDIMM Block Data
Window Region shall be WB memory attributes with AddressRangeReserved
type in E820 and EfiMemoryMappedIO type in UEFI GetMemoryMap.

.. list-table:: SPA Range Structure
   :name: spa-range-structure
   :widths: 15 10 10 65
      
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - Type
      - 2
      - 0
      - 0 - SPA Range Structure
   - 
      - Length
      - 2
      - 2
      - Length in bytes for entire structure.
   - 
      - SPA Range Structure Index
      - 2
      - 4
      - Used by NVDIMM Region Mapping Structure to uniquely refer to
        this structure. Value of 0 is Reserved and shall not be used
        as an index.
   - 
      - Flags
      - 2
      - 6
      - Bit [0] set to 1 indicates that Control region is strictly
        for management during hot add/online operation.
        Bit [1] set to 1 to indicate that data in Proximity Domain
        field is valid.
        Bits [15:2] : Reserved
   - 
      - Reserved
      - 4
      - 8
      - Reserved
   - 
      - Proximity Domain
      - 4
      - 12
      - Integer that represents the proximity domain to which the
        memory belongs. This number must match with corresponding
        entry in the SRAT table.
   - 
      - Address Range Type GUID
      - 16
      - 16
      - GUID that defines the type of the Address Range Type. The
        GUID can be any of the values defined in this section, or a
        vendor defined GUID.
   - 
      - System Physical Address Range Base
      - 8
      - 32
      - Start Address of the System Physical Address Range
   - 
      - System Physical Address Range Length
      - 8
      - 40
      - Range Length of the region in bytes
   - 
      - Address Range Memory Mapping Attribute
      - 8
      - 48
      - Memory mapping attributes for this address range::
	  
            EFI_MEMORY_UC = 0x00000001
            EFI_MEMORY_WC = 0x00000002
            EFI_MEMORY_WT = 0x00000004
            EFI_MEMORY_WB = 0x00000008
            EFI_MEMORY_UCE = 0x00000010
            EFI_MEMORY_WP = 0x00001000
            EFI_MEMORY_RP = 0x00002000
            EFI_MEMORY_XP = 0x00004000
            EFI_MEMORY_NV = 0x00008000
            EFI_MEMORY_MORE_RELIABLE = 0x00010000
            EFI_MEMORY_RO = 0x00020000
            EFI_MEMORY_SP = 0x00040000
			

The following GUIDs are used to describe the NVDIMM Region Types. Additional GUIDs can be generated to describe additional Address Range Types: 

* Persistent Memory (PM) Region::

  { 0x66F0D379, 0xB4F3, 0x4074, 0xAC, 0x43, 0x0D, 0x33, 0x18, 0xB7, 0x8C, 0xDB }

* NVDIMM Control Region::

  { 0x92F701F6, 0x13B4, 0x405D, 0x91, 0x0B, 0x29, 0x93, 0x67, 0xE8, 0x23, 0x4C }

* NVDIMM Block Data Window Region::

  { 0x91AF0530, 0x5D86, 0x470E, 0xA6, 0xB0, 0x0A, 0x2D, 0xB9, 0x40, 0x82, 0x49 }

* RAM Disk supporting a Virtual Disk Region - Volatile (a volatile memory region that contains a raw disk format)::

  { 0x77AB535A,0x45FC,0x624B,0x55,0x60,0xF7,0xB2,0x81,0xD1,0xF9,0x6E }

* RAM Disk supporting a Virtual CD Region - Volatile (a volatile memory region that contains an ISO image)::

  { 0x3D5ABD30,0x4175,0x87CE,0x6D,0x64,0xD2,0xAD,0xE5,0x23,0xC4,0xBB }

* RAM Disk supporting a Virtual Disk Region - Persistent (a persistent memory region that contains a raw disk format)::

  { 0x5CEA02C9,0x4D07,0x69D3,0x26,0x9F,0x44,0x96,0xFB,0xE0,0x96,0xF9 }

* RAM Disk supporting a Virtual CD Region - Persistent (a persistent memory region that contains an ISO image)::

  { 0x08018188,0x42CD,0xBB48,0x10,0x0F,0x53,0x87,0xD5,0x3D,0xED,0x3D }

.. Note:: The Address Range Type GUID values used in the ACPI NFIT must match
   the corresponding values in the Disk Type GUID of the RAM Disk device
   path that describe the same RAM Disk Type. Refer to the UEFI
   specification for details.


.. _nvdimm-region-mapping-structure:

NVDIMM Region Mapping Structure
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

The NVDIMM Region Mapping structure describes an NVDIMM region and its
mapping, if any, to an SPA range.

.. list-table:: NVDIMM Region Mapping Structure
   :name: nvdimm-region-mapping-structure-1:
   :widths: 20 10 10 60

   - 
     - **Field**
     - **Byte Length**
     - **Byte Offset**
     - **Description**
   -
     - Type
     - 2
     - 0
     - 1 - NVDIMM Region Mapping Structure
   - 
     - Length
     - 2
     - 2
     - Length in bytes for entire structure.
   -
     - NFIT Device Handle
     - 4
     - 4
     - The \_ADR of the NVDIMM device (see :ref:`nvdimm-device`) containing the NVDIMM region
   - 
     - NVDIMM Physical ID
     - 2
     - 8
     - Handle (i.e., instance number) for the SMBIOS Memory Device (Type 17) structure describing the NVDIMM containing the NVDIMM region. See the *DSP0134 System Management BIOS (SMBIOS) Reference Specification, Version 3.0.0* (2015-02-12) by the Distributed Management Task Force, Inc. (DMTF) at http://www.dmtf.org/standards/smbios  
   -
     - NVDIMM Region ID
     - 2
     - 10
     - Unique identifier for the NVDIMM region. This identifier shall be unique across all the NVDIMM regions in the NVDIMM. There could be multiple regions within the device corresponding to different address types. Also, for a given address type, there could be multiple regions due to interleave discontinuity.
   - 
     - SPA Range Structure Index
     - 2
     - 12
     - The SPA range, if any, associated with the NVDIMM region::

         0x0000: The NVDIMM region does not map to a SPA range. 
		         The following fields are not valid and should be ignored:
                   -  NVDIMM Region Size;
                   -  Region Offset;
                   -  NVDIMM Physical Address Region Base;
                   -  Interleave Structure Index; and
                   -  Interleave Ways.
                 Fields other than the above (e.g. NFIT Device Handle, NVDIMM Physical ID, 
				 NVDIMM Region ID, and NVDIMM State Flags) are valid.

         0x0001 to 0xFFFF: The index of the SPA Range Structure (see :ref:`system-physical-address-spa-range-structure` ) for the NVDIMM region.
   -
     - NVDIMM Control Region Structure Index
     - 2
     - 14
     - The index of the NVDIMM Control Region Structure (see :ref:`nvdimm-control-region-structure` ) for the NVDIMM region.
   - 
     - NVDIMM Region Size
     - 8
     - 16
     - 
	   The size of the NVDIMM region, in bytes. 
	 
	   If SPA Range Structure Index and Interleave Ways are both non-zero, this field shall match System Physical Address Range Length divided by Interleave Ways.
	   
	   NOTE: the size in SPA Range occupied by the NVDIMM for this region will not be the same as the NVDIMM Region Size when Interleave Ways is greater than 1.
   - 
     - Region Offset
     - 8
     - 24
     - 
	   In bytes: The Starting Offset for the NVDIMM region in the Interleave Set. This offset is with respect to System Physical Address Range Base in the SPA Range Structure.

       NOTE: The starting SPA of the NVDIMM region in the NVDIMM is provided by System Physical Address Range Base + Region Offset
   - 
     - NVDIMM Physical Address Region Base
     - 8
     - 32
     - In bytes. The base physical address within the NVDIMM of the NVDIMM region.
   - 
     - Interleave Structure Index
     - 2 
     - 40
     - The Interleave Structure (see ___), if any, for the NVDIMM region, as defined in ___. 
   - 
     - Interleave Ways
     - 2
     - 42
     - Number of NVDIMMs in the interleave set, including the NVDIMM containing the NVDIMM region, as defined in :ref:`interleave-structure-index-and-interleave-ways-definition`.
   - 
     - NVDIMM State Flags
     - 2
     - 44
     - 
       Bit [0] set to 1 indicates that the previous SAVE operation to the NVDIMM containing the NVDIMM region failed.

       Bit [0] set to 0 indicates that the previous SAVE succeeded, or there was no previous SAVE.

       Bit [1] set to 1 indicates that the last RESTORE operation from the NVDIMM containing the NVDIMM region failed.

       Bit [1] set to 0 indicates that the last RESTORE succeeded or there was no last RESTORE.

       Bit [2] set to 1 indicates that the platform flush of data to the NVDIMM containing the NVDIMM region before the previous SAVE failed. As a result, the restored data content may be inconsistent even if Bit [0] and Bit [1] do not indicate failure.

       Bit [2] set to 0 indicates that the platform flush succeeded, or there was no platform flush.

       Bit [3] set to 1 indicates that the NVDIMM containing the NVDIMM region is not able to accept persistent writes. For an energy-source backed NVDIMM device, Bit [3] is set if it is not armed or the previous ERASE operation did not complete.

       Bit [3] set to 0 indicates that the NVDIMM containing the NVDIMM region is armed.

       Bit [4] set to 1 indicates that the NVDIMM containing the NVDIMM region observed SMART and health events prior to OSPM handoff.

       Bit [5] set to 1 indicates that platform firmware is enabled to notify OSPM of SMART and health events related to the NVDIMM containing the NVDIMM region using Notify codes as specified in NVDIMM Device Notification Values.

       Bit [6] set to 1 indicates that the platform firmware did not map the NVDIMM containing the NVDIMM region into an SPA range. This could be due to various issues such as a device initialization error, device error, insufficient hardware resources to map the device, or a disabled device.

       Implementation Note: In case of device error, Bit [4] might be set along with Bit [6].

       Bit [7] to Bit [15] are reserved.

       Implementation Note: Platform firmware might report several set bits.
   - 
     - *Reserved*
     - 2
     - 46
     - Reserved


.. list-table:: Interleave Structure Index and Interleave Ways definition
   :name: interleave-structure-index-and-interleave-ways-definition
   :widths: 15 15 70
   
   - 
     - **Interleave Structure Index**
     - **Interleave Ways**
     - **Interpretation**
   - 
	 - 0
	 - 0 
	 - Interleaving, if any, of the NVDIMM region is not reported
   - 
     - 0
     - 1 
     - The NVDIMM region is not interleaved with other NVDIMMs (i.e., it is one-way interleaved)
   -
     - 0 
     - >1
     - The NVDIMM region is part of an interleave set with the number of NVDIMMs indicated in the Interleave Ways field, including the NVDIMM containing the NVDIMM region, but the Interleave Structure is not described.
   - 
     - > 0
     - > 1
     - The NVDIMM region is part of an interleave set with:
       
	   a) the number of NVDIMMs indicated in the Interleave Ways field, including the NVDIMM containing the NVDIMM region; and
	   b) the Interleave Structure (see :ref:`interleave-structure`) indicated by the Interleave Structure Index field.
   - 
     - All other combinations
     - 
     - Invalid case

.. Note:: Interleave Structure Index=0, Interleave Ways !=1 is to allow a PM
   range which is interleaved but the actual interleave is not described
   but only provides the physical Memory Devices (as described by SMBIOS
   Type 17) that contribute to the PM region. Typically, only block
   region requires the interleave structure since software has to undo
   the effect of interleave.


.. _interleave-structure:

Interleave Structure
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

Memory from DIMMs/NVDIMMs could be interleaved across memory channels,
memory controller and processor sockets. This structure describes the
memory interleave for a given address range. Since interleave is a
repeating pattern, this structure only describes the lines involved in
the memory interleave before the pattern start to repeat.

.. list-table:: Interleave Structure
   :name: interleave-structure-table
   :widths: 15 10 10 65

   - 
      - Field
      - Byte Length
      - Byte Offset
      - Description
   - 
      - Type
      - 2
      - 0
      - 2 - Interleave Structure
   - 
      - Length
      - 2
      - 2
      - Length in bytes for entire structure.
   - 
      - Interleave Structure Index
      - 2
      - 4
      - Index Number uniquely identifies the interleave description -
        this allows reuse of interleave description across multiple
        NVDIMMs. Index must be non-zero.
   - 
      - Reserved
      - 2
      - 6
      -  
   - 
      - Number of Lines Described (m)
      -  4
      - 8
      - Only need to describe the number of lines needed before the
        interleave pattern repeats
   - 
      - Line Size ( in bytes )
      - 4
      - 12
      - e.g. 64, 128, 256, 4096
   - 
      - Line 1 Offset
      - 4
      - 16
      - Line 1 Offset refers to the offset of the line, in multiples
        of Line Size, from the corresponding SPA Range Base for the
        NVDIMM region.
        Line 1 SPA = SPA Range Base + Region Offset + (Line 1
        Offset*Line Size). Line SPA is naturally aligned to the Line size.
   - 
      - ...
      - 4
      -  
      -  
   - 
      - Line m Offset
      - 4
      - 16+((m-1)*4)
      - 
        Line m Offset refers to the offset of the line, in multiples of Line Size, from the corresponding SPA Range Base for the NVDIMM region.
		
        Line m SPA = SPA Range Base + Region Offset + (Line m Offset*Line Size) where m is the last line number before the pattern repeats.


.. _smbios-management-information-structure:

SMBIOS Management Information Structure
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

This structure enables platform to communicate the additional SMBIOS
entries beyond the entries provided by SMBIOS Table at boot to the OS
(e.g. Type 17 entries corresponding to hot added NVDIMMs).

.. list-table:: SMBIOS Management Information Structure
   :name: smbios-management-information-structure-1
   :widths: 15 10 10 65
   
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - Type
      - 2
      - 0
      - 3 - SMBIOS Management Information Structure
   - 
      - Length
      - 2
      - 2
      - Length in bytes for entire structure.
   - 
      - Reserved
      - 4
      - 4
      -  
   - 
      - Data
      - \_
      - 8
      - SMBIOS Table Entries
		 

.. _nvdimm-control-region-structure:

NVDIMM Control Region Structure
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

The system shall include an NVDIMM Control Region Structure for every
Function Interface in the NVDIMM.

.. list-table:: NVDIMM Control Region Structure Mark
   :name: nvdimm-control-region-structure-mark
   :widths: 20 10 10 60

   - 
     - **Field**
     - **Byte Length**
     - **Byte Offset**
     - **Description**
   - 
     - Type
     - 2
     - 0
     - 4 - NVDIMM Control Region Structure
   - 
     - Length
     - 2
     - 2
     - Length in bytes for entire structure. The length of this structure is either 32 bytes or 80 bytes. The length of the structure can be 32 bytes only if the Number of Block Control Windows field has a value of 0.
   - 
     - NVDIMM Control Region Structure Index
     - 2
     - 4
     - Index Number uniquely identifies the NVDIMM Control Region Structure.
   - 
     - Vendor ID
     - 2
     - 6
     - Identifier indicating the vendor of the NVDIMM. This field shall be set to the value of the NVDIMM SPD Module Manufacturer ID Code field :sup:`\(a\)` with byte 0 set to DDR4 SPD byte 320 and byte 1 set to DDR4 SPD byte 321.
   - 
     - Device ID
     - 2
     - 8
     - Identifier for the NVDIMM, assigned by the module vendor. This field shall be set to the value of the NVDIMM SPD Module Product Identifier field :sup:`\(b\)`  with byte 0 set to SPD byte 192 and byte 1 set to SPD byte 193.
   - 
     - Revision ID
     - 2
     - 10
     - Revision of the NVDIMM, assigned by the module vendor. Byte 1 of this field is reserved. Byte 0 of this field shall be set to the value of the NVDIMM SPD Module Revision Code field :sup:`\(a\)` (i.e., SPD byte 349).
   - 
     - Subsystem Vendor ID
     - 2
     - 12
     - Vendor of the NVDIMM non-volatile memory subsystem controller :sup:`\(c\)`. This field shall be set to the value of the NVDIMM SPD Non-Volatile Memory Subsystem Controller Vendor ID field :sup:`\(b\)` with byte 0 set to SPD byte 194 and byte 1 set to SPD byte 195.
   - 
     - Subsystem Device ID
     - 2
     - 14
     - Identifier for the NVDIMM non-volatile memory subsystem controller, assigned by the non-volatile memory subsystem controller vendor. This field shall be set to the value of the NVDIMM SPD Non-Volatile Memory Subsystem Controller Device ID field :sup:`\(b\)` with byte 0 set to SPD byte 196 and byte 1 set to SPD byte 197.
   - 
     - Subsystem Revision ID
     - 2
     - 16
     - Revision of the NVDIMM non-volatile memory subsystem controller, assigned by the non-volatile memory subsystem controller vendor. Byte 1 of this field is reserved. Byte 0 of this field shall be set to the value of the NVDIMM SPD Non-Volatile Memory Subsystem Controller Revision Code field :sup:`\(b\)` (i.e. SPD byte 198).
   - 
     - Valid Fields
     - 1
     - 18
     - Valid bits for fields defined after the initial NFIT definition in ACPI 6.0 within the initially defined lengths of 32 and 80 bytes. Bits [7-1]: Reserved. Bit [0]: Manufacturing Location field and Manufacturing Date field. Bit [0] set to one indicates that the Manufacturing Location field and Manufacturing Date field are valid. Bit [0] set to zero indicates that the Manufacturing Location field and Manufacturing Date field are not valid and should be ignored. Systems compliant with this specification shall set Bit [0] to one. Systems that were compliant with ACPI 6.0 had Bit [0] set to zero, meaning they did not have Manufacturing Location and Manufacturing Date fields.
   - 
     - Manufacturing Location
     - 1
     - 19 
     - Manufacturing location for the NVDIMM, assigned by the module vendor. This field shall be set to the value of the NVDIMM SPD Module Manufacturing Location field :sup:`\(a\)` (SPD byte 322). Validity of this field is indicated in Valid Fields Bit [0].
   - 
     - Manufacturing Date
     - 2
     - 20
     - Date the NVDIMM was manufactured, assigned by the module vendor. This field shall be set to the value of the NVDIMM SPD Module Manufacturing Date field :sup:`\(a\)` with byte 0 set to SPD byte 323 and byte 1 set to SPD byte 324. Validity of this field is indicated in Valid Fields Bit [0].
   - 
     - *Reserved*
     - 2
     - 22
     - Reserved
   - 
     - Serial Number
     - 4
     - 24
     - Serial number of the NVDIMM, assigned by the module vendor. This field shall be set to the value of the NVDIMM SPD Module Serial Number field with byte 0 set to SPD byte 325, byte 1 set to SPD byte 326, byte 2 set to SPD byte 327, and byte 3 set to SPD byte 328.
   - 
     - Region Format Interface Code
     - 2
     - 28
     - 
       Identifier for the programming interface.
       
       This field shall be set to the value of the NVDIMM SPD Function Interface descriptor :sup:`(b)` for the function interface represented by the NVDIMM Control Region structure, with:
	   
         a. byte 0 bits 7:5 set to 000b;
         b. byte 0 bits 4:0 set to the Function Interface field (i.e., Function Interface descriptor bits 4:0);
         c. byte 1 bits 7:5 set to 000b; and
         d. byte 1 bits 4:0 set to the Function Class field (i.e., Function Interface descriptor bits 9:5).
	   
       EXAMPLE - A Function Interface Descriptor of 0x8021 means:
	   
         a. Function Interface Descriptor is implemented;
         b. there is no Extended Function Parameter Block;
         c. function class is byte-addressable energy backed (0x01); and
         d. function interface is byte addressable energy backed function interface 1 (0x01) :sup:`\(d\)`, and maps to a Region Format Interface Code of 0x0101.
   - 
     - Number of Block Control Windows
     - 2
     - 30
     - Number of Block Control Windows must match the corresponding number of Block Data Windows. Fields that follow this field are valid only if the number of Block Control Windows is non-zero.
   - 
     - Size of Block Control Window
     - 8
     - 32
     - In Bytes

   - 
     - Command Register Offset in Block Control Window
     - 8
     - 40
     - In Bytes. Logical offset. Refer to Note. The start of the subsequent Block Control Windows is calculated by adding Size of Block Control Window. 
   - 
     - Size of Command Register in Block Control Windows
     - 8
     - 48
     - In Bytes	 
   - 
     - Status Register Offset in Block Control Window
     - 8
     - 56
     - Logical offset in bytes. Refer to Note1. The start of the subsequent Block Control Window is calculated by adding Size of Block Control Window.	 
   - 
     - Size of Status Register in Block Control Windows
     - 8
     - 64
     - In Bytes	 
   - 
     - NVDIMM Control Region Flag
     - 2
     - 72
     - Bit [0] set to 1 to indicate that the Block Data Windows implementation is buffered. The content of the data window is only valid when so indicated by Status Register.
   - 
     - *Reserved*
     - 6
     - 74
     - Reserved

Notes for above table:

  \(a\) See JEDEC Standard No. 21-C *JEDEC Configurations for Solid State Memories* , Annex L: Serial Presence Detect (SPD) for DDR4 SDRAM modules, DDR4 SPD Document Release 2.
  
  \(b\) See JEDEC Standard No. 21-C *JEDEC Configurations for Solid State Memories* , Annex L: Serial Presence Detect (SPD) for DDR4 SDRAM modules, DDR4 SPD Document Release 3 (forthcoming).
  
  \(c\) In an NVDIMM, the module contains a non-volatile memory subsystem controller.
  
  \(d\) See JEDEC Standard No. 2233-22 B *yte Addressable Energy Backed Interface,* Version 1.0 (forthcoming). 

.. NOTE:: "Logical offset" in the structure above refers to the offset from the start of
   NVDIMM Control Region. The logical offset is with respect to the
   device, not with respect to system physical address space. Software
   should construct the device address space (accounting for interleave)
   before applying the block control start offset.


.. _nvdimm-block-data-window-region-structure:

NVDIMM Block Data Window Region Structure
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

This structure shall be provided only if the number of Block Data Windows is non-zero.

.. list-table:: NVDIMM Block Data Windows Region Structure
   :name: nvdimm-block-data-windows-region-structure
   :widths: 15 10 10 65

   - 
      - Field
      - Byte Length
      - Byte Offset
      - Description
   - 
      - Type
      - 2
      - 0
      - 5 - NVDIMM Block Data Window Region Structure
   - 
      - Length
      - 2
      - 2
      - Length in bytes for entire structure.
   - 
      - NVDIMM Control Region Structure Index
      - 2
      - 4
      - Provides association for the corresponding NVDIMM Control Region. Shall be Non-zero.
   - 
      - Number of Block Data Windows
      - 2
      - 6
      - Number of Block Data Windows shall match the corresponding number of Block Control Windows.
   - 
      - Block Data Window Start Offset
      - 8
      - 8
      - Logical offset in bytes (see note below). The start of the subsequent Block Data Window is calculated by adding Size of Block Data Window.
   - 
      - Size of Block Data Window
      - 8
      - 16
      - In Bytes
   - 
      - Block Accessible Memory Capacity
      - 8
      - 24
      - In Bytes
   - 
      - Beginning address of first block in Block Accessible Memory
      - 8
      - 32
      - In Bytes. The address of the next block is obtained by adding the value of this field to Size of Block Data Window.

.. NOTE:: Logical offset in table above refers to offset from the start of
   NVDIMM Data Window Region. The logical offset is with respect to the
   device not with respect to system physical address space. Software
   should construct the device address space (accounting for interleave)
   before applying the Block Data Window start offset.


.. _flush-hint-address-structure:

Flush Hint Address Structure
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

Software needs an assurance of durability (i.e. a guarantee that the
writes have reached the target NVDIMM) after writing to a NVDIMM region.
The Flush Hint feature is platform specific and if supported, the
platform exposes this durability mechanism to OSPM by providing a Flush
Hint Address Structure.

For a given NVDIMM (as indicated by the NFIT Device Handle in the Flush
Hint Address Structure), software can write to any one of these Flush
Hint Addresses to cause any preceding writes to the NVDIMM region to be
flushed out of the intervening platform buffers to the targeted NVDIMM (to achieve durability).
Note that the platform buffers do not include processor cache(s)! Processors typically include ISA to flush data out of processor caches.

.. list-table:: Flush Hint Address Structure
   :name: flush-hint-address-structure-1:
   :widths: 15 10 10 65
  
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - Type
      - 2
      - 0
      - 6 - Flush Hint Address Structure
   - 
      - Length
      - 2
      - 2
      - Length in bytes for entire structure.
   - 
      - NFIT Device Handle
      - 4
      - 4
      - Indicates the NVDIMM supported by the Flush Hint Addresses in this structure.
   - 
      - Number of Flush Hint Addresses in this structure (m)
      - 2
      - 8
      - Number of Flush Hint Addresses in this structure.
   - 
      - Reserved
      - 6
      - 10
      - Reserved
   - 
      - Flush Hint Address 1
      - 8
      - 16
      - 64-bit system physical address that needs to be written to
        cause durability flush. Software is allowed to write up to a
        cache line of data. The content of the data is not relevant
        to the functioning of the flush hint mechanism.
   - 
      - ...
      - 8
      - 24
      -  
   - 
      - Flush Hint Address m
      - 8
      - 16+ ((m-1)*8)
      - 64-bit system physical address that needs to be written to
        cause durability flush. Software is allowed to write up to a
        cache line of data. The content of the data is not relevant
        to the functioning of the flush hint mechanism.
		
		
.. _platform-capabilities-structure:

Platform Capabilities Structure
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

This structure informs OSPM of the NVDIMM platform capabilities.

.. list-table:: Platform Capabilities Structure
   :name: platform-capabilities-structure-table
   :widths: 15 10 10 65
      
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - Type
      - 2
      - 0
      - 7 - Platform Capabilities Structure
   - 
      - Length
      - 2
      - 2
      - Length in bytes for entire structure.
   - 
      - Highest Valid Capability
      - 1
      - 4
      - The bit index of the highest valid capability implemented by
        the platform. The subsequent bits shall not be considered to
        determine the capabilities supported by the platform.
   - 
      - Reserved
      - 3
      - 5
      - Reserved (0)
   - 
      - Capabilities
      - 4
      - 8
      - 
        Bit[0] - CPU Cache Flush to NVDIMM Durability on Power Loss
        Capable. If set to 1, indicates that platform ensures the
        entire CPU store data path is flushed to persistent memory
        on system power loss.
		
        Bit[1] - Memory Controller Flush to NVDIMM Durability on
        Power Loss Capable. If set to 1, indicates that platform
        provides mechanisms to automatically flush outstanding write
        data from the memory controller to persistent memory in the
        event of platform power loss. Note: If bit 0 is set to 1
        then this bit shall be set to 1 as well.
		
        Bit[2] - Byte Addressable Persistent Memory Hardware
        Mirroring Capable. If set to 1, indicates that platform
        supports mirroring multiple byte addressable persistent
        memory regions together. If this feature is supported and
        enabled, healthy hardware mirrored interleave sets will have
        the EFI_MEMORY_MORE_RELIABLE Address Range Memory Mapping
        Attribute set in the System Physical Address Range structure
        in the NFIT table.
		
        Bits[31:3] - Reserved
   - 
      - Reserved
      - 4
      - 12
      - Reserved (1)
		 

.. _nvdimm-representation-format:

NVDIMM Representation Format
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

If software or an NVDIMM manufacturer displays, prints on a label, or
otherwise makes available an identifier for an NVDIMM (e.g., to uniquely
identify the NVDIMM), then the following hexadecimal format should be
used:

  * If the Manufacturing Location and Manufacturing Date fields are valid::

      C language format string: "%02x%02x-%02x-%02x%02x-%02x%02x%02x%02x"

    Format values:

      #. Vendor ID byte 0 (including the parity bit)
      #. Vendor ID byte 1
      #. Manufacturing Location byte
      #. Manufacturing Date byte 0 (i.e., the year)
      #. Manufacturing Date byte 1 (i.e., the week)
      #. Serial Number byte 0
      #. Serial Number byte 1
      #. Serial Number byte 2
      #. Serial Number byte 3


  * If the Manufacturing Location and Manufacturing Date fields are not valid:: 

      C language format string: "%02x%02x-%02x%02x%02x%02x"

    Format values:

      #. Vendor ID byte 0 (including the parity bit)
      #. Vendor ID byte 1
      #. Serial Number byte 0
      #. Serial Number byte 1
      #. Serial Number byte 2
      #. Serial Number byte 3

This format matches the order of SPD bytes 320 to 328 from low to high
(i.e., showing the lowest or first byte on the left).


.. _secure-devices-sdev-acpi-table:

Secure Devices (SDEV) ACPI Table
##########################################

The Secure DEVices (SDEV) table is a list of secure devices known to the
system. The table is applicable to systems where a secure OS partition
and a non-secure OS partition co-exist. A secure device is a device that
is protected by the secure OS, preventing accesses from non-secure OS.

The table provides a hint as to which devices should be protected by the
secure OS. The enforcement of the table is provided by the secure OS and
any pre-boot environment preceding it. The table itself does not provide
any security guarantees. It is the responsibility of the system
manufacturer to ensure that the operating system is configured to enable
security features that make use of the SDEV table.

There are three options for each device in the system::

  1) Device is listed in SDEV. "Allow handoff..." flag is clear.

     This provides a hint that the device should be always protected within the secure OS.

     For example, the secure OS may require that a device used for user authentication must be protected to guard against tampering by malicious software.

  2) Device is listed in SDEV. "Allow handoff..." flag is set.

     This provides a hint that the device should be initially protected by
     the secure OS, but it is up to the discretion of the secure OS to allow
     the device to be handed off to the non-secure OS when requested. Any OS
     component that expected the device to be operating in secure mode would
     not correctly function after the handoff has been completed.

     For example, a device may be used for variety of purposes, including
     user authentication. If the secure OS determines that the necessary
     components for driving the device are missing, it may release control of
     the device to the non-secure OS. In this case, the device cannot be used
     for secure authentication, but other operations can correctly function.

  3) Device not listed in SDEV

     For example, the status quo is that no hints are provided. Any OS component that expected the device to be in secure mode would not correctly function.

The OS vendor provides guidance on which devices can be listed in the
SDEV table; in other words, which devices are compatible with the secure
OS, and which devices should have the "allow handoff" flag set.

See table below for the SDEV ACPI definition.

.. list-table:: SDEV ACPI Table
   :name: sdev-acpi-table
   :widths: 20 10 10 60
      
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - **Header**
      -  
      -  
      -  
   - 
      - Signature
      - 4
      - 0
      - 'SDEV'. Signature for the Table
   - 
      - Length
      - 4
      - 4
      - Length, in bytes, of the entire Table.
   - 
      - Revision
      - 1
      - 8
      - 1
   - 
      - Checksum
      - 1
      - 9
      - Entire table must sum to zero.
   - 
      - OEM ID
      - 6
      - 10
      - OEM ID
   - 
      - OEM Table ID
      - 8
      - 16
      - For the SDEV Table, the table ID is the manufacturer model ID.
   - 
      - OEM Revision
      - 4
      - 24
      - OEM revision of SDEV Table for supplied OEM Table ID.
   - 
      - Creator ID
      - 4
      - 28
      - Vendor ID of utility that created the table.
   - 
      - Creator Revision
      - 4
      - 32
      - Revision of utility that created the table.
   - 
     - 
     - 
     - 
     - 
   - 
      - Secure Device Structures []
      - ---
      - 36
      - A list of structures containing one or more Secure Device Structures as defined in next section.
			

.. _secure-device-structures:

Secure Device Structures
$$$$$$$$$$$$$$$$$$$$$$$$$

.. list-table:: Secure Device Structures
   :name: secure-device-structures-table
   :widths: 10 90
         
   - 
      - **Value**
      - **Description**
   - 
      - 1
      - PCIe Endpoint Device based Secure Device.
   - 
      - 0
      - ACPI_NAMESPACE_DEVICE based Secure Device.
   - 
      - All Other Values
      - Reserved for future use. For forward compatibility,
        software skips structures it does not comprehend by
        skipping the appropriate number of bytes indicated by the
        Length field. All new device structures must include the Type, Flags,
        and Length fields as the first 3 fields respectively.
			   

.. _pcie-endpoint-device-based-device-structure:

PCIe Endpoint Device Based Device Structure
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

.. list-table:: PCIe Endpoint Device Based Device Structure
   :name: pcie-endpoint-device-based-device-structure-table
   :widths: 15 10 10 65
         
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - Type
      - 1
      - 0
      - 0x01: PCIe Endpoint device.
   - 
      - Flags
      - 1
      - 1
      - Bit 0: Allow handoff to non-secure OS. All other bits are reserved and must be zero.
   - 
      - Length
      - 2
      - 2
      - Length of this Entry in Bytes.
   - 
      - PCI Segment Number
      - 2
      - 4
      - PCI segment number of the device .
   - 
      - Start Bus Number
      - 2
      - 6
      - This field describes the bus number (bus number of the first PCI Bus produced by the PCI Host Bridge) under which the secure device resides.
   - 
      - PCI Path Offset
      - 2
      - 8
      - 
         Pointer to the PCI path entry offset in the Secure PCI Device Structure data region. 
		 
         A PCI Path describes the hierarchal path from the Host Bridge to the device.
          
         For example, a device in an N-deep hierarchy is
         identified by N {PCI Device Number, PCI Function Number}
         pairs, where N is a positive integer. Even offsets
         contain the Device numbers, and odd offsets contain the
         Function numbers. The first {Device, Function} pair
         resides on the bus identified by the 'Start Bus Number'
         field. Each subsequent pair resides on the bus directly
         behind the bus of the device identified by the previous
         pair. The identity (Bus, Device and Function) of the
         target device is obtained by recursively walking down
         these N {Device, Function} pairs.
   - 
      - PCI Path Length
      - 2
      - 10
      - Length of the PCI path entry.
   - 
      - Vendor specific data Offset
      - 2
      - 12
      - Offset of the data specific to the device.
   - 
      - Vendor specific data Length
      - 2
      - 14
      - Length of the data specific to the device.


**Example**

The following table is an example for implementing a PCIe Endpoint
Device Based Device Structure for a PCIe device (Bus 1, Dev 2, Function
1), that is a child of a PCIe Root Port (Bus 0, Dev 18, Function 0).

.. list-table:: PCIe Endpoint Device Based Device Structure Example
   :name: pcie-endpoint-device-based-device-structure-example
   :widths: 15 10 10 65
   
   - 
     - **Field**
     - **Byte Length**
     - **Byte Offset**
     - **Value**
   - 
     - Type
     - 1
     - 0
     - 0x01: PCIe Endpoint device.
   - 
     - Flags
     - 1
     - 1
     - 0x01
   - 
     - Length
     - 2
     - 2
     - 0x18
   - 
     - PCI Segment Number
     - 2
     - 4
     - 0x0
   - 
     - Start Bus Number
     - 2
     - 6
     - 0x0
   - 
     - PCI Path Offset
     - 2
     - 8
     - 0x10 (16 DEC)
   - 
     - PCI Path Length
     - 2
     - 10
     - 0x4
   - 
     - Vendor-specific data Offset
     - 2
     - 12
     - 0x14 (20 DEC)
   - 
     - Vendor-specific data Length
     - 2
     - 14
     - 0x4
   - 
     - PCI Path
     -  
     -  
     -  
   - 
     - PCI Device
     - 1
     - 16
     - 0x12 (18 DEC)
   - 
     - PCI Function
     - 1
     - 17
     - 0x0
   - 
     - PCI Device
     - 1
     - 18
     - 0x2
   - 
     - PCI Function
     - 1
     - 19
     - 0x1
   - 
     - Vendor specific data
     - 4
     - 20
     - 0xDEADBEEF
		 

.. _acpi_namespace_device-based-secure-device-structure:

ACPI_NAMESPACE_DEVICE based Secure Device Structure
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

.. list-table:: ACPI_NAMESPACE_DEVICE based Secure Device Structure
   :name: acpi_namespace_device-based-secure-device-structure-1
   :widths: 15 10 10 65
         
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - Type
      - 1
      - 0
      - 0x00: ACPI integrated devices
   - 
      - Flags
      - 1
      - 1
      - Bit 0: Allow handoff to non-secure OS. All other bits are reserved and must be zero.
   - 
      - Length
      - 2
      - 2
      - Length of this entry in bytes.
   - 
      - Device Identifier Offset
      - 2
      - 4
      - Offset, in Secure ACPI Device structure of null terminated
        ASCII string that contains a fully qualified reference to
        the ACPI name-space object that is this device. (For
        example, "\\_SB.I2C0" represents the ACPI object name for
        an embedded I2C Device in southbridge; Quotes are omitted
        in the data field). Refer to ACPI specification for fully
        qualified references for ACPI name-space objects.
   - 
      - Device Identifier Length
      - 2
      - 6
      - Length of Device Identifier string in bytes, including the termination byte.
   - 
      - Vendor specific data Offset
      - 2
      - 8
      - Offset, in Secure ACPI Device Structure, of the data specific to the device supplied by the vendor.
   - 
      - Vendor specific data Length
      - 2
      - 10
      - Length of the data specific to the device supplied by the vendor.
			   

.. _heterogeneous-memory-attribute-table-hmat:

Heterogeneous Memory Attribute Table (HMAT)
#####################################################

.. _hmat-overview:

HMAT Overview
$$$$$$$$$$$$$$$$$$$$$$$

The Heterogeneous Memory Attribute Table (HMAT) describes the memory
attributes, such as memory side cache attributes and bandwidth and
latency details, related to Memory Proximity Domains. The software is
expected to use this information as hint for optimization.

OSPM evaluates HMAT only during system initialization. Any changes to
the HMAT state at runtime or information regarding HMAT for hot plug
are communicated using the \_HMA method.

The HMAT consists of the following structures:

#. Memory Proximity Domain Attributes Structure(s).  
   Describes attributes of memory proximity domains.

#. System Locality Latency and Bandwidth Information Structure(s) (see :ref:`System-Locality-Latency-and-Bandwidth-Information-Structure`).  
   Describes the memory access latency and bandwidth information from various memory access initiator proximity domains. 

#. Memory Side Cache Information Structure(s) (see ___).
   Describes memory side cache information for memory proximity domains if the memory side cache is present
   and the physical device (SMBIOS handle) forms the memory side cache.

These structures are illustrated by the following figure.


.. _hmat-representation:

.. figure:: Images/ACPI_Software_Programming_Model-10.png

   HMAT Representation


.. list-table:: Heterogeneous Memory Attribute Table Header
   :name: heterogeneous-memory-attribute-table-header
   :widths: 15 10 10 65
   
   - 
     - **Field**
     - **Byte Length**
     - **Byte Offset**
     - **Description** 
   - 
     - **Header**
     - 
     - 
     - 
   - 
     - Signature
     - 4
     - 0
     - 'HMAT' is Signature for this table
   - 
     - Length
     - 4
     - 4
     - Length in bytes for entire table.
   - 
     - Revision
     - 1
     - 8
     - 2
   - 
     - Checksum
     - 1
     - 9
     - Entire table must sum to zero
   - 
     - OEMID
     - 6
     - 10
     - OEM ID	 
   - 
     - OEM Table ID
     - 8
     - 16
     - The table ID is the manufacturer model ID
   - 
     - OEM Revision
     - 4
     - 24
     - OEM revision of table for supplied OEM Table ID
   - 
     - Creator ID
     - 4
     - 28
     - Vendor ID of utility that created the table
   - 
     - Creator Revision
     - 4
     - 32
     - Revision of utility that created the table
   - 
     - Reserved
     - 4
     - 36
     - To make the structures 8 byte aligned
   - 
     - HMAT Table Structures[n]
     - \_
     - 40
     - A list of HMAT table structures for this implementation.


.. list-table:: HMAT Structure Types
   :name: hmat-structure-types
   :widths: 15 85
   
   - 
      - Value
      - Description
   - 
      - 0
      - Memory Proximity Domain Attributes Structure
   - 
      - 1
      - System Locality Latency and Bandwidth Information Structure
   - 
      - 2
      - Memory Side Cache Information Structure
   - 
      - 3-0xFFFF
      - Reserved


.. _memory-side-cache-overview:

Memory Side Cache Overview
$$$$$$$$$$$$$$$$$$$$$$$$$$$

Memory side cache allows to optimize the performance of memory
subsystems. :ref:`memory-side-cache-example`  shows an example
of system physical address (SPA) range with memory side cache in front
of actual memory that is seen by the software. When the software
accesses an SPA, if it is present in the near memory (hit) it would be
returned to the software, if it is not present in the near memory (miss)
it would access the next level of memory and so on.

.. _memory-side-cache-example:

.. figure:: Images/ACPI_Software_Programming_Model-11.png

   Memory Side Cache Example

The term "far memory" is used to denote the last level memory (Level 0 Memory) in the memory hierarchy as shown in :ref:`memory-side-cache-example`. The Level n Memory acts as memory side cache to Level n-1 Memory and Level n-1
memory acts as memory side cache for Level n-2 memory and so on. If Non-Volatile memory is cached by memory side cache, then platform is
responsible for persisting the modified contents of the memory side cache corresponding to the Non-Volatile memory area on power failure,
system crash or other faults.


.. _memory-proximity-domain-attributes-structure:

Memory Proximity Domain Attributes Structure
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

This structure describes the system physical address (SPA) range
occupied by the memory subsystem and its associativity with processor
proximity domain as well as hint for memory usage.

.. list-table:: Memory Proximity Domain Attributes Structure
   :name: memory-proximity-domain-attributes-structure-1
   :widths: 15 10 10 65
   
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - Type
      - 2
      - 0
      - 0 - Memory Proximity Domain Attributes Structure
   - 
      - Reserved
      - 2
      - 2
      -  
   - 
      - Length
      - 4
      - 4
      - 40 - Length in bytes for entire structure.
   - 
      - Flags
      - 2
      - 8
      - Bit [0]: set to 1 to indicate that data in the Proximity
        Domain for the Attached Initiator field is valid.
        Bit [1]: Reserved. Previously defined as Memory Proximity
        Domain field is valid. Deprecated since ACPI 6.3.
        Bit [2]: Reserved. Previously defined as Reservation Hint.
        Deprecated since ACPI 6.3.
        Bits [15:3] : Reserved.
   - 
      - Reserved
      - 2
      - 10
      -  
   - 
      - Proximity Domain for the Attached Initiator
      - 4
      - 12
      - This field is valid only if the memory controller responsible
        for satisfying the access to memory belonging to the
        specified memory proximity domain is directly attached to an
        initiator that belongs to a proximity domain. In that case,
        this field contains the integer that represents the
        proximity domain to which the initiator (Generic Initiator
        or Processor) belongs. This number shall match the
        corresponding entry in the SRAT table's processor affinity
        structure (e.g., Processor Local APIC/SAPIC Affinity
        Structure, Processor Local x2APIC Affinity Structure, GICC
        Affinity Structure) if the initiator is a processor, or the
        Generic Initiator Affinity Structure if the initator is a
        generic initiator.
        **Note:** this field provides additional information as to the
        initiator node that is closest (as in directly attached) to
        the memory address ranges within the specified memory
        proximity domain, and therefore should provide the best performance.
   - 
      - Proximity Domain for the Memory
      - 4
      - 16
      - Integer that represents the memory proximity domain to which this memory belongs.
   - 
      - Reserved
      - 4
      - 20
      -  
   - 
      - Reserved
      - 8
      - 24
      - Previously defined as the Start Address of the System Physical Address Range. Deprecated since ACPI Specification 6.3.
   - 
      - Reserved
      - 8
      - 32
      - Previously defined as the Range Length of the region in bytes. Deprecated since ACPI Specification 6.3.

.. NOTE: The Proximity Domain values must first be assigned and described
   in the SRAT table, the same values are then used in the SLIT, HMAT,
   MSCT, and NFIT tables when the associated characteristics need to be
   described for the matching Proximity Domains.


.. _system-locality-latency-and-bandwidth-information-structure:

System Locality Latency and Bandwidth Information Structure
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

This optional structure provides a matrix that describes the normalized
memory read/write latency, read/write bandwidth between Initiator
Proximity Domains (Processor or I/O) and Target Proximity Domains
(Memory).

The Entry Base Unit for latency is in picoseconds. The Entry Base Unit
for bandwidth is in megabytes per second (MB/s). The Initiator to Target
Proximity Domain matrix entry can have one of the following values:

  -  0: the corresponding latency or bandwidth information is not provided.
  -  1-0xFFFE: the corresponding latency or bandwidth information expressed in multiples of Entry Base Unit.
  -  0xFFFF: the initiator and target domains are unreachable from each other.

The represented latency or bandwidth value is determined as follows:

  -  Represented latency = (Initiator to Target Proximity Domain matrix entry value \* Entry Base Unit) picoseconds.
  -  Represented bandwidth = (Initiator to Target Proximity Domain matrix entry value \* Entry Base Unit) MB/s.

The following examples show how to report latency and throughput values:

  -  If the "Entry Base Unit" is 1 for latency and the matrix entry has the value of 10, the latency is 10 picoseconds.
  -  If the "Entry Base Unit" is 1000 for latency and the matrix entry has the value of 100, the latency is 100 nanoseconds.
  -  If the "Entry Base Unit" is 1 for BW and the matrix entry has the value of 10, the BW is 10 MB/s.
  -  If the "Entry Base Unit" is 1024 for BW and the matrix entry has the value of 100, the BW is 100 GB/s.


.. NOTE:: The lowest latency number represents best performance and the highest bandwidth number represents best performance. 
   The latency and bandwidth numbers represented in this structure correspond to
   specification rated latency and bandwidth for the platform. The
   represented latency is determined by aggregating the specification
   rated latencies of the memory device and the interconnects from
   initiator to target. The represented bandwidth is determined by the
   lowest bandwidth among the specification rated bandwidth of the
   memory device and the interconnects from the initiator to target.


.. list-table:: System Locality Latency and Bandwidth Information Structure
   :name: system-locality-latency-and-bandwidth-information-structure-1:
   :widths: 20 20 20 40

   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
     - Type
     - 2
     - 0
     - 1 - System Locality Latency and Bandwidth Information Structure
   - 
     - Reserved
     - 2
     - 2
     - Reserved
   - 
     - Length
     - 4
     - 4
     - Length in bytes for entire structure.
   - 
     - Flags
     - 1
     - 8
     - Bits [3:0] Memory Hierarchy::

         0 - Memory: If the memory side cache is not present, this structure represents the memory performance. If memory side cache is present, this structure represents the memory performance when no hits occur in any of the memory side caches associated with the memory.
         1 - 1st level memory side cache
         2 - 2nd level memory side cache
         3 - 3rd level memory side cache

       Bits[7:4] Reserved
   - 
     - Data Type
     - 1
     - 9
     - Type of data represented by this structure instance::

         If Memory Hierarchy = 0:
           -  0 - Access Latency (if read and write latencies are same)
           -  1 - Read Latency
           -  2 - Write Latency
           -  3 - Access Bandwidth (if read and write bandwidth are same)
           -  4 - Read Bandwidth
           -  5 - Write Bandwidth
		   
         If Memory Hierarchy = 1, 2, 3, or 4:
           -  0 - Access Hit Latency (if read hit and write hit latencies are same)
           -  1 - Read Hit Latency
           -  2 - Write Hit Latency
           -  3 - Access Hit Bandwidth (if read hit and write hit latency are same)
           -  4 - Read Hit Bandwidth
           -  5 - Write Hit Bandwidth

         Other values reserved.
   - 
     - Reserved
     - 2
     - 10
     - Reserved
   - 
     - Number of Initiator Proximity Domains (s)
     - 4
     - 12
     - Indicates total number of Proximity Domains that can initiate memory access requests to other proximity domains. This is typically the processor or I/O proximity domains.
   - 
     - Number of Target Proximity Domains (t)
     - 4
     - 16
     - Indicates total number of Proximity Domains that can act as target. This is typically the Memory Proximity Domains.
   - 
     - Reserved
     - 4
     - 20
     - Reserved
   - 
     - Entry Base Unit
     - 8
     - 24
     - Base unit for Matrix Entry Values (latency or bandwidth). Base unit for latency in picoseconds. Base unit for bandwidth in megabytes per second (MB/s). This field shall be non-zero.
   - 
     - Initiator Proximity Domain List[0]
     - 4
     - 32
     - 
   - 
     - Initiator Proximity Domain List[1]
     - 4
     - 
     - 
   - 
     - ...
     - 
     - 
     - 
   - 
     - Initiator Proximity Domain List[s-1]
     - 4
     - 
     - 
   - 
     - Target Proximity Domain List[0]
     - 4
     - 32 + 4 x s
     - 
   - 
     - Target Proximity Domain List[1]
     - 4
     - 
     -   
   - 
     - ...
     - 
     - 
     - 
   - 
     - Target Proximity Domain List[t-1]
     - 4
     - 
     - 
   - 
     -  
     - 
     - 
     -  
   - 
     - **Latency/bandwith values**
     - 
     - 
     - Total Number Entry shall be equal to Number of Initiator Proximity Domains * Number of Target Proximity Domains
   - 
     - Entry[0][0]
     - 2
     - 32 + 4 x s + 4 x t
     - Matrix entry (Initiator Proximity Domain List[0], Target Proximity Domain List[0])
   - 
     - Entry[0][1]
     - 2
     - 
     - Matrix entry (Initiator Proximity Domain List[0], Target Proximity Domain List[1])

   - 
     - ...
     - 
     - 
     - 
   - 
     - Entry[0][Number of Target Proximity Domains -1]
     - 2
     - 
     - Matrix entry (Initiator Proximity Domain List[0], Target Proximity Domain List[t-1])
   - 
     - Entry[1][0]
     - 2
     - 
     - Matrix entry (Initiator Proximity Domain List[1], Target Proximity Domain List[0])
   - 
     - Entry[1][1]
     - 2
     - 
     - Matrix entry (Initiator Proximity Domain List[1], Target Proximity Domain List[1])
   - 
     - ...
     - 
     - 
     - 
   - 
     - Entry[1][Number of Target Proximity Domains -1]
     - 
     - 
     - Matrix entry (Initiator Proximity Domain List[1], Target Proximity Domain List[t-1])
   - 
     - ...
     - 
     - 
     - 
   - 
     - Entry[Number of Initiator Proximity Domains - 1][ Number of Target Proximity Domains -1]
     - 2
     - 
     -  Matrix entry (Initiator Proximity Domain List[s-1], Target Proximity Domain List[t-1])

**Implementation note:** The Flag field in this table allows read latency,
write latency, read bandwidth and write bandwidth as well as Memory
Hierarchy levels. Hence this structure could be repeated up to 4 x
number of Memory Hierarchy levels if memory attributes expressed for
each memory level.

If both SLIT table and the HMAT table with the memory latency
information are present, the OSPM should attempt to use the data in the
HMAT rather than the data in the SLIT.


.. _memory-side-cache-information-structure:

Memory Side Cache Information Structure
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

System memory hierarchy could be constructed to have a large size of low
performance far memory and smaller size of high performance near memory.
The Memory Side Cache Information Structure describes
memory side cache information for a given memory domain. The software
could use this information to effectively place the data in memory to
maximize the performance of the system memory that use the memory side cache.


.. list-table:: Memory Side Cache Information Structure
   :name: memory-side-cache-information-structure-1
   :widths: 15 10 10 65
      
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - Type
      - 2
      - 0
      - 2 - Memory Side Cache Information Structure
   - 
      - Reserved
      - 2
      - 2
      -  
   - 
      - Length
      - 4
      - 4
      - Length in bytes for entire structure.
   - 
      - Proximity Domain for the Memory
      - 4
      - 8
      - Integer that represents the memory proximity domain to which
        the memory side cache information applies. This number shall
        match the corresponding entry in the SRAT table's Memory
        Affinity Structure
   - 
      - Reserved
      - 4
      - 12
      -  
   - 
      - Memory Side Cache Size
      - 8
      - 16
      - Size of memory side cache in bytes for the above memory proximity domain.
   - 
      - Cache Attributes
      - 4
      - 24
      - ::
	  
          Bits [3:0] - Total Cache Levels for this Memory Proximity Domain
            -  0 - None
            -  1 - One level cache
            -  2 - Two level cache
            -  3 - Three level cache
            -  Other values reserved
       
          Bits [7:4] : Cache Level described in this structure
            -  0 - None
            -  1 - One level cache
            -  2 - Two level cache
            -  3 - Three level cache
            -  Other values reserved
       
          Bits [11:8] - Cache Associativity
            -  0 - None
            -  1 - Direct Mapped
            -  2 - Complex Cache Indexing (implementation specific)
            -  Other values reserved
       
          Bits [15:12] - Write Policy
            -  0 - None
            -  1 - Write Back (WB)
            -  2 - Write Through (WT)
            -  Other values reserved
       
          Bits [31:16] - Cache Line size in bytes. Number of bytes accessed from next cache level on cache miss.
   - 
      - Reserved
      - 2
      - 28
      -  
   - 
      - Number of SMBIOS handles (n)
      - 2
      - 30
      - Number of SMBIOS handles that contributes to the memory side cache physical devices.
   - 
      - SMBIOS Handles
      - 2xn
      - 32
      - Refers to corresponding SMBIOS Type-17 Handles Structure that contains Physical Memory Component related information

**Implementation Note:** A proximity domain should contain only one set of
memory attributes. If memory attributes differ, represent them in
different proximity domains. If the Memory Side Cache Information
Structure is present, the System Locality Latency and Bandwidth
Information Structure shall contain latency and bandwidth information
for each memory side cache level.


.. _platform-debug-trigger-table-pdtt:

Platform Debug Trigger Table (PDTT)
####################################

This section describes the format of the Platform Debug Trigger Table
(PDTT) description table, which is an optional table that describes one
or more PCC subspace identifiers that can be used to trigger/notify the
platform specific debug facilities to capture non-architectural system
state. This is intended as a standard mechanism for the OSPM to notify
the platform of a fatal crash (e.g. kernel panic or bug check).

This table is intended for platforms that provide debug hardware
facilities that can capture system info beyond the normal OS crash dump.
This trigger could be used to capture platform specific state
information (e.g. firmware state, on-chip hardware facilities, auxiliary
controllers, etc.). This type of debug feature could be leveraged on
mobile, client, and enterprise platforms.

Certain platforms may have multiple debug subsystems that must be
triggered individually. This table accommodates such systems by allowing
multiple triggers to be listed.

After triggering debug facilities, the CPU may continue to operate as
expected so that the kernel may continue with crash processing/handling
(e.g. possibly attempting to attach a debugger or proceed with a full
crash dump prior to rebooting the system), depending on the value
defined in Trigger order. Please refer to :ref:`pdtt-pcc-trigger-order` for more details.

After triggering debug facilities, the CPU must continue to operate as
expected so that the kernel may continue with crash processing/handling
(e.g. possibly attempting to attach a debugger or proceed with a full
crash dump prior to rebooting the system).

On some platforms, the debug trigger may put some hardware
components/peripherals into a frozen non-operational state, and so the
debug trigger is not recommended to be used during normal run-time
operation.

Other platforms may allow the debug trigger for capture system state
to debug run-time behavioral issues (e.g. system performance and power
issues), specified by the "Run-time" flag field in the
*PDTT Platform Communication Channel Identifier Structure*.

When multiple triggers exist, the triggers within each of the two
groups, defined by trigger order, will be executed in order. OSPM may
need to wait for PCC completion before executing next trigger based on
the "Wait for Completion" flag field in :ref:`pdtt-platform-communication-channel-identifier-structure`.

Note: The mechanism by which this system debug state information is
retrieved by the user is platform and vendor specific. This will most
likely will require special tools and privileges in order to access and
parse the platform debug information captured by this trigger.

.. list-table:: PDTT Structure
   :name: pdtt-structure
   :widths: 15 10 10 65
   
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - Signature
      - 4
      - 0
      - 'PDTT'
   - 
      - Length
      - 4
      - 4
      - Length in bytes of the entire Platform Debug Trigger Table
   - 
      - Revision
      - 1
      - 8
      - 0
   - 
      - Checksum
      - 1
      - 9
      - Entire table must sum to zero.
   - 
      - OEM ID
      - 6
      - 10
      - OEM ID
   - 
      - OEM Table ID
      - 8
      - 16
      - The table ID is the manufacturer model ID.
   - 
      - OEM Revision
      - 4
      - 24
      - OEM revision for supplied OEM Table ID.
   - 
      - Creator ID
      - 4
      - 28
      - Vendor ID of utility that created the table.
   - 
      - Creator Revision
      - 4
      - 32
      - Revision of utility that created the table.
   - 
      - Trigger Count
      - 1
      - 36
      - Number of PDTT Platform Communication Channel Identifiers
   - 
      - Reserved
      - 3
      - 37
      - Must be zero
   - 
      - Trigger Identifier Array Offset
      - 4
      - 40
      - Offset to the "PDTT Platform Communication Channel Identifiers[]" Array
   - 
      - PDTT Platform Communication Channel Identifiers []
      - ---
      - Trigger Identifier Array Offset
      - Array of PDTT Platform Communication Channel Identifiers to
        notify various platform debug facilities. This identifier
        selects the PCC subspace index that must be listed in the
        PCCT. It also describes per trigger flags.
        Each Identifier is 2 bytes. Must provide a minimum of one
        identifier. 
        See the PDTT Platform Communication Channel Identifier Structure below.

.. list-table:: PDTT Platform Communication Channel Identifier Structure
   :name: pdtt-platform-communication-channel-identifier-structure
   :widths: 15 10 10 65
   
   - 
      - **Field**
      - **Bit Length**
      - **Bit Offset**
      - **Description**
   - 
      - PDTT PCC Sub Channel Identifier
      - 8
      - 0
      - PCC sub channel ID. Note: this must be an index listed in the PCCT
   - 
      - Run-time
      - 1
      - 8
      - 0: Trigger must only be invoked in fatal crash scenarios. This debug trigger may put some hardware components/peripherals into a frozen non-operational state. | 1: Trigger may be invoked at run-time as well as in fatal crash scenarios. 
   - 
      - Wait for Completion
      - 1
      - 9
      - 0: OSPM may initiate next trigger immediately | 1: OSPM must wait for PCC complete prior to initiating the next trigger in the list
   - 
      - Trigger Order
      - 1
      - 10
      - Used in fatal crash scenarios: 0: OSPM must initiate trigger before kernel crash dump processing | 1: OSPM must initiate trigger at the end of crash dump processing.
   - 
      - Reserved
      - 5
      - 11
      - Must be zero


.. _pdtt-pcc-sub-channel:

PDTT PCC Sub Channel
$$$$$$$$$$$$$$$$$$$$$

The PDTT PCC Sub Channel Identifier value provided by the platform in
this field should be programmed to the Type field of PCC Communications
Subspace Structure. The PDTT references its PCC Subspace in a given
platform by this identifier, as shown in :ref:`pdtt-platform-communication-channel-identifier-structure` .


.. _using-pcc-registers-2:

Using PCC registers
%%%%%%%%%%%%%%%%%%%%

OSPM will write PCC registers by filling in the register value in PCC sub channel space and issuing a PCC execute platform debug trigger command. See :ref:`pcc-commands-codes-used-by-platform-debug-trigger-table`. All other command values are reserved.

.. list-table:: PCC Commands Codes used by Platform Debug Trigger Table
   :name: pcc-commands-codes-used-by-platform-debug-trigger-table
   :widths: 20 80
   
   - 
      - **Command**
      - **Description**
   - 
      - 0x00
      - Execute Platform Debug Trigger (doorbell only - no command/response).
   - 
      - 0x01
      - Execute Platform Debug Trigger (with vendor specific command in communication space).
   - 
      - 0x01-0xFF
      - All other values are reserved.
	  

.. list-table:: PDTT Platform Communication Channel
   :name: pdtt-platform-communication-channel
   :widths: 15 10 10 65

   - 
      - **Field**
      - **Bit Length**
      - **Bit Offset**
      - **Description**
   - 
     - Signature
     - 4
     - 0
     - The PCC signature. The signature of a subspace is computed by a bitwise-or of the value 0x50434300 with the subspace ID. For example, subspace 3 has signature 0x50434303.
   - 
     - Command
     - 2
     - 4
     - PCC command field, see Section 14 and Table YYY	 
   - 
     - Status
     - 2
     - 6
     - PCC status field (see :ref:`Platform-Communications-Channel-pcc`)
   - 
     - **Communication Space**
     - ---
     - ---
     - ---
   - 
     - Vendor-specific 
     - Variable
     - 8
     - Optional vendor specific command/response area written by OSPM - must be zero if not supported


.. _pdtt-pcc-trigger-order:

PDTT PCC Trigger Order
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

The trigger order defines two categories for triggers

Trigger Order 0: Triggers are invoked by OSPM before executing its crash
dump processing functions.

Trigger Order 1: Triggers are invoked by OSPM at the end of crash dump
processing functions, typically after the kernel has processed crash
dumps.

Capturing platform specific debug information from certain IPs would
require intrusive mechanism which may limit kernel operations after the
operations. Trigger order allows the platform to define such operations
that will be invoked at the end of kernel operations by OSPM.


.. _example-os-invoking-multiple-debug-triggers:

Example: OS Invoking Multiple Debug Triggers
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

To illustrate how these debug triggers are intended to be used by the
OS, consider this example of a system with 4 independent debug triggers
as shown in :ref:`example-platform-with-4-debug-triggers-figure` . These triggers
are described to the OS via the PDTT example in :ref:`example-platform-with-4-debug-triggers-table`.

**Note:** This example assumes no vendor specific communication is required,
so only PCC command 0x0 is used.

When the OS encounters a fatal crash, prior to collecting a crash dump
and rebooting the system, the OS may choose to invoke the debug triggers
in the order listed in the PDTT. The addresses of the doorbell register
and the PCC general communication space (if needed) are retrieved from
the PCCT, depending on the PCC subspace type (see :ref:`pcc-subspace-structure-type-0-generic-communications-subspace`, ___, or ___).

.. figure:: Images/ACPI_Software_Programming_Model-12.png
   :name: example-platform-with-4-debug-triggers-figure

   Example: Platform with four debug triggers


.. list-table:: Example: Platform with 4 debug triggers
   :name: example-platform-with-4-debug-triggers-table
   :widths: 15 10 75
      
   - 
      - **Field**
      - **Value**
      - **Notes**
   - 
      - Signature
      - 'PDTT'
      -  
   - 
      - ...
      - ...
      - ...
   - 
      - Trigger Count
      - 4
      - Describing the 4 triggers illustrated in Figure XXX above
   - 
      - Reserved
      - 0
      -  
   - 
      - Trigger Identifier Array Offset
      - 44
      -  
   - 
      - PDTT PCC Identifiers [0]
      - 0x0004
      - 
        [Bits 0:7] - 4 (channel subspace ID 4) |
        [Bit 8] - 0 (Trigger may only be invoked in fatal crash scenarios) |
        [Bit 9] - 0 (OSPM may initiate next trigger immediately)
   - 
      - PDTT PCC Identifiers [1]
      - 0x0201
      - 
        [Bits 0:7] - 1 (channel ID subspace 1) |
        [Bit 8] - 0 (Trigger may only be invoked in fatal crash scenarios) |
        [Bit 9] - 1 (OSPM must wait for PCC complete prior to initiating the next trigger in the list)
   - 
      - PDTT PCC Identifiers [2]
      - 0x0002
      - 
        [Bits 0:7] - 2 (channel ID subspace 2) | 
        [Bit 8] - 0 (Trigger may only be invoked in fatal crash scenarios) |
        [Bit 9] - 0 (OSPM may initiate next trigger immediately)
   -   
      - PDTT PCC Identifiers [3]
      - 0x0203
      - 
        [Bits 0:7] - 3 (channel ID subspace 3) |
        [Bit 8] - 0 (Trigger may only be invoked in fatal crash scenarios) |
        [Bit 9] - 1 (OSPM must wait for PCC complete prior to initiating the next trigger in the list)

Walking through the list of triggers in the PDTT, the OS may execute the
following steps:

#. For Trigger 0, retrieves doorbell register address from PCCT
   per PCC subspace ID 4 and writes to it with appropriate
   write/preserve mask. Since OS does not need to wait for completion,
   OS does not need to send a PCC command and should ignore the PCC
   subspace base address
#. For Trigger 1, retrieves doorbell register address and PCC subspace
   address from PCCT per PCC subspace ID 1. Since OS must wait for
   completion, OS must write PCC command (0x0) and write to the doorbell
   register per section 14 and poll for the completion bit.
#. For Trigger 2, , retrieves doorbell register address from PCCT per
   PCC subspace ID 2 and writes to it with appropriate write/preserve
   mask. Since OS does not need to wait for completion, OS does not need
   to send a PCC command and should ignore the PCC subspace base address
#. For Trigger 3, retrieves doorbell register address and PCC subspace
   address from PCCT per PCC subspace ID 3. Since OS must wait for
   completion, OS must write PCC command (0x0) and write to the doorbell
   register per section 14 and poll for the completion bit.

.. NOTE:: When wait for completion is necessary, the OS must poll bit zero
  (completion bit) of the status field of that PCC channel (see :ref:`pcc-subspace-structure-type-2-hw-reduced-communications-subspace` and the Generic Communications Channel Shared Memory Region.


.. _processor-properties-topology-table-pptt:

Processor Properties Topology Table (PPTT)
###########################################

This optional table is used to describe the topological structure of
processors controlled by the OSPM, and their shared resources, such as
caches. The table can also describe additional information such as which
nodes in the processor topology constitute a physical package. The
structure of PPTT is described in :ref:`processor-properties-topology-table` .

.. list-table:: Processor Properties Topology Table
   :name: processor-properties-topology-table
   :widths: 15 10 10 65
      
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - **Header**
      -  
      -  
      -  
   - 
      - Signature
      - 4
      - 0
      - 'PPTT' Processor Properties Topology Table
   - 
      - Length
      - 4
      - 4
      - Length of entire PPTT table in bytes
   - 
      - Revision
      - 1
      - 8
      - 2
   - 
      - Checksum
      - 1
      - 9
      - The entire table must sum to zero.
   - 
      - OEMID
      - 6
      - 10
      - OEM ID.
   - 
      - OEM Table ID
      - 8
      - 16
      - OEM revision of table for supplied OEM Table ID
   - 
      - OEM Revision
      - 4
      - 24
      - OEM revision of the PPTT for the supplied OEM Table ID.
   - 
      - Creator ID
      - 4
      - 28
      - Vendor ID of utility that created the table
   - 
      - Creator Revision
      - 4
      - 32
      - Revision of utility that created the table
   - 
      - **Body**
      -  
      -  
      -  
   - 
      - Processor topology structure[N]
      - ---
      - 36
      - List of processor topology structures


.. Note:: Processor topology structures are described in the following sections.


.. _processor-hierarchy-node-structure-type-0:

Processor hierarchy node structure (Type 0)
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

The processor hierarchy node structure is described in :ref:`processor-hierarchy-node-structure` . This
structure can be used to describe a single processor or a group. To
describe topological relationships, each processor hierarchy node
structure can point to a parent processor hierarchy node structure. This
allows representing tree like topology structures. Multiple trees may be
described, covering for example multiple packages. For the root of a
tree, the parent pointer should be 0.

If PPTT is present, one instance of this structure must be present for
every individual processor presented through the MADT interrupt
controller structures. In addition, an individual entry must be present
for every instance of a group of processors that shares a common
resource described in the PPTT. Resources are described in other PPTT
structures such as Type 1 cache structures. Each physical package in the
system must also be represented by a processor node structure.

Each processor node includes a list of resources that are private to
that node. Resources are described in other PPTT structures such as Type
1 cache structures. The processor node's private resource list includes
a reference to each of the structures that represent private resources
to a given processor node. For example, an SoC level processor node
might contain two references, one pointing to a Level 3 cache resource
and another pointing to an ID structure. For compactness, separate
instances of an identical resource can be represented with a single
structure that is listed as a resource of multiple processor nodes.

For example, is expected that in the common case all processors will
have identical L1 caches. For these platforms a single L1 cache
structure could be listed by all processors, as shown in the following figure.

.. _L1-cache-structure:

.. figure:: Images/ACPI_Software_Programming_Model-13.png

   L1 Cache Structure

**Note:** though less space efficient, it is also acceptable to declare a
node for each instance of a resource. In the example above, it would be
legal to declare an L1 for each processor.


.. list-table:: Processor Hierarchy Node Structure
   :name: processor-hierarchy-node-structure
   :widths: 15 10 10 65
      
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - Type
      - 1
      - 0
      - 0 - processor structure
   - 
      - Length
      - 1
      - 1
      - Length of the local processor structure in bytes
   - 
      - Reserved
      - 2
      - 2
      - Must be zero
   - 
      - Flags
      - 4
      - 4
      - See Processor Structure Flags.
   - 
      - Parent
      - 4
      - 8
      - Reference to parent processor hierarchy node structure. The
        reference is encoded as the difference between the start of
        the PPTT table and the start of the parent processor
        structure entry. A value of zero must be used where a node
        has no parent.
   - 
      - ACPI Processor ID
      - 4
      - 12
      - If the processor structure represents an actual processor,
        this field must match the value of ACPI processor ID field
        in the processor's entry in the MADT.
        If the processor structure represents a group of associated
        processors, the structure might match a processor container
        in the name space. In that case this entry will match the
        value of the \_UID method of the associated processor
        container. Where there is a match it must be represented.
        The flags field, described in *Processor Structure Flags*, 
        includes a bit to describe whether the ACPI processor ID is valid.
   - 
      - Number of private resources
      - 4
      - 16
      - Number of resource structure references in Private Resources (below)
   - 
      - Private resources[N]
      - N*4
      - 20
      - Each resource is a reference to another PPTT structure. The
        structure referred to must not be a processor hierarchy
        node. Each resource structure pointed to represents
        resources that are private the processor hierarchy node. For
        example, for cache resources, the cache type structure
        represents caches that are private to the instance of
        processor topology represented by this processor hierarchy
        node structure.
        The references are encoded as the difference between the
        start of the PPTT table and the start of the resource
        structure entry.

Processor Structure Flags are described in the following table. 

.. list-table:: Processor Structure Flags
   :name: processor-structure-flags
   :widths: 15 10 10 65
      
   - 
      - **Field**
      - **Bit Length**
      - **Bit Offset**
      - **Description**
   - 
      - Physical package
      - 1
      - 0
      - Set to 1 if this node of the processor topology represents
        the boundary of a physical package, whether socketed or
        surface mounted.
        Set to 0 if this instance of the processor topology does not
        represent the boundary of a physical package.
        Each valid processor must belong to exactly one package.
        That is, the leaf must itself be a physical package or have
        an ancestor marked as a physical package.
   - 
      - ACPI Processor ID valid
      - 1
      - 1
      - For non-leaf entries in the processor topology, the ACPI
        Processor ID entry can relate to a Processor container in
        the namespace. The processor container will have a matching
        ID value returned through the \_UID method. As not every
        processor hierarchy node structure in PPTT may have a
        matching processor container, this flag indicates whether
        the ACPI processor ID points to valid entry. Where a valid
        entry is possible the ACPI Processor ID and \_UID method are mandatory.
        For leaf entries in PPTT that represent processors listed in
        MADT, the ACPI Processor ID must always be provided and this
        flag must be set to 1.
   - 
      - Processor is a Thread
      - 1
      - 2
      - For leaf entries: must be set to 1 if the processing element
        representing this processor shares functional units with
        sibling nodes.
        For non-leaf entries: must be set to 0.
   - 
      - Node is a Leaf
      - 1
      - 3
      - Must be set to 1 if node is a leaf in the processor hierarchy. Else must be set to 0.
   - 
      - Identical Implementation
      - 1
      - 4
      - A value of 1 indicates that all children processors share an
        identical implementation revision.
        This field should be ignored on leaf nodes by the OSPM.
        Note: this implies an identical processor version and
        identical implementation reversion, not just a matching
        architecture revision.
   - 
      - Reserved
      - 27
      - 5
      - Must be zero

.. Note:: Threads sharing a core must be grouped under a unique Processor
   hierarchy node structure for each group of threads.

.. Note:: Processors may be marked as disabled in the MADT. In this case,
   the corresponding processor hierarchy node structures in PPTT should be
   considered as disabled. Additionally, all processor hierarchy node
   structures representing a group of processors with all child processors
   disabled should be considered as being disabled. All resources attached
   to disabled processor hierarchy node structures in PPTT should also be
   considered disabled.


.. _cache-type-structure-type-1:

Cache Type Structure - Type 1
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

The cache type structure is described in :ref:`cache-type-structure-table`. The cache
type structure can be used to represent a set of caches that are private
to a particular processor hierarchy node structure, that is, to a
particular node in the processor topology tree. The set of caches is
described as a NULL, or zero, terminated linked list. Only the head of
the list needs to be listed as a resource by a processor node (and
counted toward Number of Private Resources), as the cache node itself
contains a link to the next level of cache.

Cache type structures are optional, and can be used to complement or
replace cache discovery mechanisms provided by the processor
architecture. For example, some processor architectures describe
individual cache properties, but do not provide ways of discovering
which processors share a particular cache. When cache structures are
provided, all processor caches must be described in a cache type
structure.

Each cache type structure includes a reference to the cache type
structure that represents the next level cache. The level in this
context must relate to the CPU architecture's definition of cache level.
The list must include all caches that are private to a processor
hierarchy node. It is not permissible to skip levels. That is, a cache
node included in a given hierarchy processor node level must not point
to a cache structure referred to by a processor node in a different
level of the hierarcy.

For example, if a node represents a CPU that has a private L1 and
private L2 cache, the list would contain both caches (L1->L2->0). If on
the other hand the L2 cache was shared, the list would just include the
L1 (L1->0), and a parent processor topology node, to all processors that
share the L2, would contain the cache type structure that represents the
shared L2.

Processors, or higher level nodes within the hierarchy, with separate
instruction and data caches must describe the instruction and data
caches with separate linked lists of cache type structures both listed
as private resources of the relevant processor hierarchy node structure.
If the separate instruction are data caches are unified at a higher
level of cache then the linked lists should converge.

Consider the example shown in the following figure.

.. _cache-type-structure-type-1-example:

.. figure:: Images/ACPI_Software_Programming_Model-14.png

   Cache Type Structure - Type 1 Example

In this example:

-  Each processor has private L1 data, L1 intruction and L2 caches. The
   two processors are contained in a cluster which provides an L3 cache.
-  Each processor's hierarchy node has two separate cache type
   structures as private resources for L1I and L1D
-  Both the L1I and L1D cache structures point to the L2 cache structure
   as their next level of cache
-  L2 cache type structure terminates the linked list of the CPU's
   caches. The resulting list denotes all private caches at the
   processor level
-  Both processor nodes have their parent pointer pointing to node that
   represents the cluster.
-  The cluster node includes the L3 cache as it's private resource. The
   L3 node in turn has no next level of cache.

An entry in the list indicates primarily that a cache exists at this
node in the hierarchy. Where possible, cache properties should be
discovered using processor architectural mechanisms, but the cache type
structure may also provide the properties of the cache. A flag is
provided to indicate whether properties provided in the table are valid,
in which case the table content should be used in preference to
processor architected discovery. On Arm-based systems, all cache
properties must be provided in the table.

.. list-table:: Cache Type Structure
   :name: cache-type-structure-table
   :widths: 15 10 10 65
      
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - Type
      - 1
      - 0
      - 1 - Cache type structure
   - 
      - Length
      - 1
      - 1
      - 24
   - 
      - Reserved
      - 2
      - 2
      - Must be zero
   - 
      - Flags
      - 4
      - 4
      - See *Cache Structure Flags*.
   - 
      - Next Level of Cache
      - 4
      - 8
      - Reference to next level of cache that is private to the
        processor topology instance. The reference is encoded as the
        difference between the start of the PPTT table and the start
        of the cache type structure entry. This value will be zero
        if this entry represents the last cache level appropriate to
        the the processor hierarchy node structures using this entry.
   - 
      - Size
      - 4
      - 12
      - Size of the cache in bytes.
   - 
      - Number of sets
      - 4
      - 16
      - Number of sets in the cache
   - 
      - Associativity
      - 1
      - 20
      - Integer number of ways.
   - 
      - Attributes
      - 1
      - 21
      - Bits 1:0: Allocation type:
        0x0 - Read allocate |
        0x1 - Write allocate | 
        0x2 or 0x03 indicate Read and Write allocate
		  
        Bits:3:2: Cache type:
        0x0 Data |
        0x1 Instruction |
        0x2 or 0x3 Indicate a unified cache

        Bits 4: Write policy:
        0x0 Write back |
        0x1 Write through

        Bits:7:5 Reserved must be zero.
   - 
      - Line size
      - 2
      - 22
      - Line size in bytes

The cache type structure flags are described in the following table. 

.. list-table:: Cache Structure Flags
   :name: cache-structure-flags
   :widths: 15 10 10 65
      
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - Size property valid
      - 1
      - 0
      - Set to 1 if the size properties described is valid. A value
        of 0 indicates that, where possible, processor architecture
        specific discovery mechanisms should be used to ascertain
        the value of this property.
   - 
      - Number of sets valid
      - 1
      - 1
      - Set to 1 if the number of sets property described is valid. A
        value of 0 indicates that, where possible, processor
        architecture specific discovery mechanisms should be used to
        ascertain the value of this property.
   - 
      - Associativity valid
      - 1
      - 2
      - Set to 1 if the associativity property described is valid. A
        value of 0 indicates that, where possible, processor
        architecture specific discovery mechanisms should be used to
        ascertain the value of this property.
   - 
      - Allocation type valid
      - 1
      - 3
      - Set to 1 if the allocation type attribute described is valid.
        A value of 0 indicates that, where possible, processor
        architecture specific discovery mechanisms should be used to
        ascertain the value of this attribute.
   - 
      - Cache type valid
      - 1
      - 4
      - Set to 1 if the cache type attribute described is valid. A
        value of 0 indicates that, where possible, processor
        architecture specific discovery mechanisms should be used to
        ascertain the value of this attribute.
   - 
      - Write policy valid
      - 1
      - 5
      - Set to 1 if the write policy attribute described is valid. A
        value of 0 indicates that, where possible, processor
        architecture specific discovery mechanisms should be used to
        ascertain the value of this attribute.
   - 
      - Line size valid
      - 1
      - 6
      - Set to 1 if the line size property described is valid. A
        value of 0 indicates that, where possible, processor
        architecture specific discovery mechanisms should be used to
        ascertain the value of this property.
   - 
      - Reserved
      - 25
      - 7
      - Must be zero


.. _id-structure-type-2:

ID structure - Type 2
$$$$$$$$$$$$$$$$$$$$$$

The ID type structure is described in :ref:`id-type-structure`. The ID
structure can be used to provide an ID (or vendor specific part number)
for a particular processor hierarchy node structure. The ID structure is
optional, and may be used by software to determine special features
and/or errata workarounds for that processor hierarchy node. This ID
structure can also be used to identify all underlying hierarchy nodes
and components, which may include identifying proprietary hardware
components that are not explicitly described in this table.

This ID structure would typically be used to describe an ID of a
physical package node, but may be optionally used at any node level.

Example: In the case where this ID structure is used to uniquely
describe a physical package node, it could represent a single
system-on-chip (SoC) on a single die and all nodes and components within
that node (e.g. processors, caches, system buses and DMA engines,
interrupt controllers, on-chip peripherals, etc.). The silicon vendor of
this SoC has a known erratum with a particular hardware component in
that SoC that could impact behavior and/or correctness. An operating
system vendor may query this ID structure to first determine the silicon
vendor, then later acquire the remaining ID fields to determine part
number, matching it against the part with a known erratum. The operating
system may then remedy errata by either disabling relevant features or
applying an appropriate software work around.

.. list-table:: ID Type Structure
   :name: id-type-structure
   :widths: 15 10 10 65
      
   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - Type
      - 1
      - 0
      - 2 - ID structure
   - 
      - Length
      - 1
      - 1
      - 30
   - 
      - Reserved
      - 2
      - 2
      - Must be zero
   - 
      - VENDOR_ID
      - 4
      - 4
      - This identifies the node vendor using the vendor ACPI ID as
        described in the ACPI ID registry at http://www.uefi.org/acpi_id_list
   - 
      - LEVEL_1_ID
      - 8
      - 8
      - Vendor specific value to identify first level unique node ID (e.g. chip family ID)
   - 
      - LEVEL_2_ID
      - 8
      - 16
      - Vendor specific value to identify second level unique node ID (e.g. chip ID)
   - 
      - MAJOR_REV
      - 2
      - 24
      - Vendor specific value to identify major revision of the node
   - 
      - MINOR_REV
      - 2
      - 26
      - Vendor specific value to identify minor revision of the node
   - 
      - SPIN_REV
      - 2
      - 28
      - Vendor specific value to identify spin revision of the node
