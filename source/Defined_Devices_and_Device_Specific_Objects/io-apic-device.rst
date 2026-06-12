.. _io-apic-device:

I/O APIC Device
----------------

This optional device describes a discrete I/O APIC device that is not
bus enumerated (e.g., as a PCI device). Describing such a device in the
ACPI namespace is only necessary if hot plug of this device is
supported. If hot plug of this device is not supported, an MADT I/O APIC 
entry is sufficient to describe this device.
See *I/O APIC Structure* and *I/O SAPIC Structure* for more details. 

.. todo: First link above is previously Section 5.2.12.3, and second link is previously Section 5.2.12.9.  

An I/O APIC device is an I/O unit that complies with either of the APIC
interrupt models supported by ACPI. These interrupt models are described 
in I/O-APIC-Structure and I/O SAPIC Structure 
(as noted above). If the device is an I/O unit that complies with the APIC
interrupt model, it is declared using the ACPI000A identifier. If this
device is an I/O unit that complies with the SAPIC interrupt model, it
is declared using the ACPI000B identifier. If this device complies with
both the APIC and SAPIC interrupt models (I/OxAPIC), it is declared
using the ACPI0009 identifier.

.. todo: (as noted above) refers to both links in previous paragraph. Is this reference adequate?

An I/O APIC device declared using any of the above identifiers must
contain a \_GSB object to report its Global System Interrupt Base
(see *GSB(Global System Interrupt Base)*. It must also contain a \_CRS
object that reports the base address of the I/O APIC device. The \_CRS
object is required to contain only one resource, a memory resource pointing
to the I/O APIC register base.

.. todo: link above refers to Section 6.2.7

.. Note:: Because the \_CRS and \_GSB methods provide sufficient information, it is not necessary to provide \_MAT under an I/O APIC device.

For an I/O APIC device that is described both in the MADT and in the
namespace, the base address described in the MADT entry must be the same
as the base address in the IO APIC device \_CRS at boot time. OSPM must
use the information from the MADT until such a time as the \_CRS and
\_GSB methods in the namespace device can be processed. At this point
OSPM must ignore the MADT entry.

