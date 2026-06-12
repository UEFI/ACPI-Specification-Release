.. highlight:: none

.. _system-configuration-objects:
 
System Configuration Objects
-----------------------------

.. _pic-method:

\_PIC Method
############

The \\_PIC optional method is used to report to the platform runtime
firmware the current interrupt model used by the OS. This control method
returns nothing. The argument passed into the method signifies the
interrupt model OSPM has chosen, PIC mode, APIC mode, or SAPIC mode.
Notice that calling this method is optional for OSPM. If the platform
CPU architecture supports PIC mode and the method is never called, the
platform runtime firmware must assume PIC mode. It is important that the
platform runtime firmware save the value passed in by OSPM for later use
during wake operations.

**Arguments: (1)**

Arg0 – An **Integer** containing a code for the current interrupt model::

  0 – PIC mode
  1 – APIC mode
  2 – SAPIC mode
  Other values – Reserved

**Return Value:**

None


