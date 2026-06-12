.. _system-events:

System Events
-----------------------

ACPI includes a general event model used for Plug and Play, Thermal, and
Power Management events. There are two registers that make up the event
model: an event status register and an event enable register.

When an event occurs, the core logic sets a bit in the status register
to indicate the event. If the corresponding bit in the enable register
is set, the core logic will assert the SCI to signal the OS. When the OS
receives this interrupt, it will run the control methods corresponding
to any bits set in the event status register. These control methods use
AML commands to tell the OS what event occurred.

For example, assume a machine has all of its Plug and Play, Thermal, and
Power Management events connected to the same pin in the core logic. The
event status and event enable registers would only have one bit each:
the bit corresponding to the event pin.

When the system is docked, the core logic sets the status bit and
signals the SCI. The OS, seeing the status bit set, runs the control
method for that bit. The control method checks the hardware and
determines the event was a docking event (for example). It then signals
to the OS that a docking event has occurred, and can tell the OS
specifically where in the device hierarchy the new devices will appear.

Since the event model registers are generalized, they can describe many
different platform implementations. The single pin model above is just
one example. Another design might have Plug and Play, Thermal, and Power
Management events wired to three different pins so there would be three
status bits (and three enable bits). Yet another design might have every
individual event wired to its own pin and status bit. This design, at
the opposite extreme from the single pin design, allows very complex
hardware, yet very simple control methods. Countless variations in
wiring up events are possible. However, note that care must be taken to
ensure that if events share a signal that the event that generated the
signal can be determined in the corresponding event handling control
method allowing the proper device notification to be sent.

