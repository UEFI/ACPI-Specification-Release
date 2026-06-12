.. highlight:: none

.. _overview-of-the-system-description-table-architecture:

Overview of the System Description Table Architecture
---------------------------------------------------------------

The :ref:`root-system-description-pointer-rsdp`  structure is located in the
system's memory address space and is setup by the platform firmware.
This structure contains the address of the :ref:`extended-system-description-table-xsdt`,
which references other description tables that provide
data to OSPM, supplying it with knowledge of the base system's
implementation and configuration (see :ref:`root-system-description-pointer-and-table` ).

.. figure:: Images/Root_system_description_pointer_and_table.PNG
   :name: root-system-description-pointer-and-table

   Root System Description Pointer and Table

All system description tables start with identical headers. The primary
purpose of the system description tables is to define for OSPM various
industry-standard implementation details. Such definitions enable
various portions of these implementations to be flexible in hardware
requirements and design, yet still provide OSPM with the knowledge it
needs to control hardware directly.

The  :ref:`extended-system-description-table-xsdt` points to other tables in
memory. Always the first table, it points to the :ref:`fixed-acpi-description-table-fadt`.
The data within this table includes various fixed-length
entries that describe the fixed ACPI features of the hardware. The FADT
table always refers to the :ref:`differentiated-system-description-table-dsdt`,
which contains information and descriptions for various system
features. The relationship between these tables is shown in :ref:`description-table-structures` .

.. figure:: Images/Description_table_structures.PNG
   :name: description-table-structures

   Description Table Structures

OSPM finds the RSDP structure as described in :ref:`finding-the-rsdp-on-ia-pc-systems`  ("Finding
the RSDP on IA-PC Systems") or :ref:`finding-the-rsdp-on-uefi-enabled-systems` ("Finding the
RSDP on UEFI Enabled Systems").

When OSPM locates the structure, it looks at the physical address for
the Root System Description Table or the Extended System Description
Table. The Root System Description Table starts with the signature
"RSDT", while the Extended System Description Table starts with the
signature "XSDT". These tables contain one or more physical pointers to
other system description tables that provide various information about
the system. As shown in :ref:`description-table-structures` , there is
always a physical address in the Root System Description Table for the :ref:`fixed-acpi-description-table-fadt`.

When OSPM follows a physical pointer to another table, it examines each
table for a known signature. Based on the signature, OSPM can then
interpret the implementation-specific data within the description table.

The purpose of the FADT is to define various static system information
related to configuration and power management. The Fixed ACPI
Description Table starts with the "FACP" signature. The FADT describes
the implementation and configuration details of the ACPI hardware
registers on the platform.

For a specification of the ACPI Hardware Register Blocks (PM1a_EVT_BLK,
PM1b_EVT_BLK, PM1a_CNT_BLK, PM1b_CNT_BLK, PM2_CNT_BLK, PM_TMR_BLK,
GP0_BLK, GP1_BLK, and one or more P_BLKs), see :ref:`acpi-register-model`
The PM1a_EVT_BLK, PM1b_EVT_BLK, PM1a_CNT_BLK,
PM1b_CNT_BLK, PM2_CNT_BLK, and PM_TMR_BLK blocks are for controlling
low-level ACPI system functions.

The GPE0_BLK and GPE1_BLK blocks provide the foundation for an
interrupt-processing model for Control Methods. The P_BLK blocks are for
controlling processor features.

Besides ACPI Hardware Register implementation information, the FADT also
contains a physical pointer to a data structure known as the :ref:`differentiated-system-description-table-dsdt`,
which is encoded in Definition Block format (See :ref:`definition-blocks` ).

A Definition Block contains information about the platform's hardware
implementation details in the form of data objects arranged in a
hierarchical (tree-structured) entity known as the "ACPI namespace",
which represents the platform's hardware configuration. All definition
blocks loaded by OSPM combine to form one namespace that represents the
platform. Data objects are encoded in a format known as ACPI Machine
Language or AML for short. Data objects encoded in AML are "evaluated"
by an OSPM entity known as the AML interpreter. Their values may be
static or dynamic. The AML interpreter's dynamic data object evaluation
capability includes support for programmatic evaluation, including
accessing address spaces (for example, I/O or memory accesses),
calculation, and logical evaluation, to determine the result. Dynamic
namespace objects are known as "control methods". OSPM "loads" an entire
definition block as a logical unit - adding to or removing the
associated objects from the namespace. The DSDT contains a Definition
Block named the Differentiated Definition Block that contains
implementation and configuration information OSPM can use to perform
power management, thermal management, or Plug and Play functionality
that goes beyond the information described by the ACPI hardware
registers.

Definition Blocks can either define new system attributes or, in some
cases, build on prior definitions. A Definition Block can be loaded from
system memory address space. One use of a Definition Block is to
describe and distribute platform version changes.

Definition blocks enable wide variations of hardware platform
implementations to be described to the ACPI-compatible OS while
confining the variations to reasonable boundaries. Definition blocks
enable simple platform implementations to be expressed by using a few
well-defined object names. In theory, it might be possible to define a
PCI configuration space-like access method within a Definition Block, by
building it from I/O space, but that is not the goal of the Definition
Block specification. Such a space is usually defined as a "built in"
operator.

Some operators perform simple functions and others encompass complex
functions. The power of the Definition Block comes from its ability to
allow these operations to be glued together in numerous ways, to provide
functionality to OSPM. The operators present are intended to allow many
useful hardware designs to be ACPI-expressed, not to allow all hardware
designs to be expressed.

.. _address-space-translation:

Address Space Translation
#############################

Some platforms may contain bridges that perform translations as I/O
and/or Memory cycles pass through the bridges. This translation can take
the form of the addition or subtraction of an offset. Or it can take the
form of a conversion from I/O cycles into Memory cycles and back again.
When translation takes place, the addresses placed on the processor bus
by the processor during a read or write cycle are not the same addresses
that are placed on the I/O bus by the I/O bus bridge. The address the
processor places on the processor bus will be known here as the
processor-relative address. And the address that the bridge places on
the I/O bus will be known as the bus-relative address. Unless otherwise
noted, all addresses used within this section are processor-relative
addresses.

For example, consider a platform with two root PCI buses. The platform
designer has several choices. One solution would be to split the 16-bit
I/O space into two parts, assigning one part to the first root PCI bus
and one part to the second root PCI bus. Another solution would be to
make both root PCI buses decode the entire 16-bit I/O space, mapping the
second root PCI bus's I/O space into memory space. In this second
scenario, when the processor needs to read from an I/O register of a
device underneath the second root PCI bus, it would need to perform a
memory read within the range that the root PCI bus bridge is using to
map the I/O space.

-  Industry standard PCs do not provide address space translations
   because of historical compatibility issues.
