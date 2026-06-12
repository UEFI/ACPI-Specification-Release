.. highlight:: none

.. _control-method-power-and-sleep-button-devices:

Control Method Power and Sleep Button Devices
----------------------------------------------

The system's power or sleep button can either be implemented using the
fixed register space as defined in :ref:`console-buttons` or
implemented in AML code as a control method power button device. In
either case, the power button override function or similar unconditional
system power or reset functionality is still implemented in external
hardware.

To implement a control method power-button or sleep-button device,
implement AML code that delivers two types of notifications concerning
the device. The first is Notify(Object, 0x80) to signal that the button
was pressed while the system was in the S0 state to indicate that the
user wants the machine to transition from S0 to some sleeping state. The
other notification is Notify(Object, 0x2) to signal that the button was
pressed while the system was in an S1 to S4 state and to cause the
system to wake. When the button is used to wake the system, the wake
notification (Notify(Object, 0x2)) must occur after OSPM actually wakes,
and a button-pressed notification (Notify(Object, 0x80)) must not occur.

The Wake Notification indicates that the system is awake because the
user pressed the button and therefore a complete system resume should
occur (for example, turn on the display immediately, and so on).

