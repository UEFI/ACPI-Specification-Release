.. highlight:: none

.. _fixed-hardware-programming-model:

Fixed Hardware Programming Model
------------------------------------------

Because of the changes needed for migrating legacy hardware to the fixed
category, ACPI limits the features specified by fixed hardware. Fixed
hardware features are defined by the following criteria:

-  Performance sensitive features
-  Features that drivers require during wake
-  Features that enable catastrophic OS software failure recovery

ACPI defines register-based interfaces to fixed hardware. CPU clock
control and the power management timer are defined as fixed hardware to
reduce the performance impact of accessing this hardware, which will
result in more quickly reducing a thermal condition or extending battery
life. If this logic were allowed to reside in PCI configuration space,
for example, several layers of drivers would be called to access this
address space. This takes a long time and will either adversely affect
the power of the system (when trying to enter a low-power state) or the
accuracy of the event (when trying to get a time stamp value).

Access to fixed hardware by OSPM allows OSPM to control the wake process
without having to load the entire OS. For example, if PCI configuration
space access is needed, the bus enumerator is loaded with all drivers
used by the enumerator. Defining these interfaces in fixed hardware at
addresses with which OSPM can communicate without any other driver's
assistance, allows OSPM to gather information prior to making a decision
as to whether it continues loading the entire OS or puts it back to
sleep.

If elements of the OS fail, it may be possible for OSPM to access
address spaces that need no driver support. In such a situation, OSPM
will attempt to honor fixed power button requests to transition the
system to the G2 state. In the case where OSPM event handler is no
longer able to respond to power button events, the power button override
feature provides a back-up mechanism to unconditionally transition the
system to the soft-off state.

