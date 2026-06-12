.. highlight:: none

.. _control-method-lid-device:

Control Method Lid Device
--------------------------

Platforms containing lids convey lid status (open / closed) to OSPM
using a Control Method Lid Device.

To implement a control method lid device, AML code should issue a
Notify(lid_device, 0x80) for the device whenever the lid status has
changed. The \_LID control method for the lid device must be implemented
to report the current state of the lid as either opened or closed.

The lid device can support \_PRW and \_PSW methods to select the wake
functions for the lid when the lid transitions from closed to opened.

The Plug and Play ID of an ACPI control method lid device is PNP0C0D.


.. list-table:: **Control Method Lid Device**
   :name: control-method-lid-device-definition
   :widths: 10 40

   *
     - **Object**
     - **Description**
   *
     - \_LID
     - Returns the current status of the lid.


.. _lid:

\_LID
#######

Evaluates to the current status of the lid.

**Arguments:**

    None

**Return Value:**

    An Integer containing the current lid status

        0 - The lid is closed

        Non-zero - The lid is open
