.. _acpi-hardware-specification:

============================
ACPI Hardware Specification
============================

ACPI defines standard interface mechanisms that allow an ACPI-compatible
OS to control and communicate with an ACPI-compatible hardware platform.
These interface mechanisms are optional (See "Hardware-Reduced ACPI",
below).However, if the ACPI Hardware Specification is implemented,
platforms must comply with the requirements in this section.

This section describes the hardware aspects of ACPI.

ACPI defines "hardware" as a programming model and its behavior. ACPI
strives to keep much of the existing legacy programming model the same;
however, to meet certain feature goals, designated features conform to a
specific addressing and programming scheme. Hardware that falls within
this category is referred to as "fixed."

Although ACPI strives to minimize these changes, hardware engineers
should read this section carefully to understand the changes needed to
convert a legacy-only hardware model to an ACPI/Legacy hardware model or
an ACPI-only hardware model.

ACPI classifies hardware into two categories: Fixed or Generic. Hardware
that falls within the fixed category meets the programming and behavior
specifications of ACPI. Hardware that falls within the generic category
has a wide degree of flexibility in its implementation.

.. toctree::
   :titlesonly:

   hardware-reduced-acpi
   fixed-hardware-programming-model
   generic-hardware-programming-model
   diagram-legends
   register-bit-notation
   the-acpi-hardware-model
   acpi-hardware-features
   acpi-register-model
