.. _battery-device:

Battery Device
------------------------

A battery device is required to either have an ACPI Smart Battery Table
or a Control Method Battery interface. In the case of an ACPI Smart
Battery Table, the Definition Block needs to include a Bus/Device
Package for the SMBus host controller. This will install an OS specific
driver for the SMBus, which in turn will locate the Smart Battery System
Manager or Smart Battery Selector and Smart Battery Charger SMBus
devices.

The Control Method Battery interface is defined [*See Section*: Control Method Batteries].

.. Text: reference above is Section 10.2

