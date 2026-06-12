.. sectnum:: 
   :prefix: A-
   :start: 1

.. _apx-a-overview:

Overview
-----------

The power management of individual devices is the responsibility of a
policy owner in the operating system. This software element will
implement a power management policy that is appropriate for the type (or
class) of device being managed. Device power management policy typically
operates in conjunction with a global system power policy implemented in
the operating system.

In general, the device-class power management policy strives to reduce
power consumption while the system is working by transitioning among
various available power states according to device usage. The challenge
facing policy owners is to minimize power consumption without adversely
impacting the system's usability. This balanced approach provides the
user with both power savings and good performance.

Because the policy owner has very specific knowledge about when a device
is in use or potentially in use, there is no need for hardware timers or
such to determine when to make these transitions. Similarly, this level
of understanding of device usage makes it possible to use fewer device
power states. Generally, intermediate states attempt to draw a
compromise between latency and consumption because of the uncertainty of
actual device usage. With the increased knowledge in the OS, good
decisions can be made about whether the device is needed at all. With
this ability to turn devices off more frequently, the benefit of having
intermediate states diminishes.

The policy owner also determines what class-specific events can cause
the system to transition from sleeping to working states, and enables
this functionality based on application or user requests. Notice that
the definition of the wake events that each class supports will
influence the system's global power policy in terms of the level of
power management a system sleeping state can attain while still meeting
wake latency requirements set by applications or the user.

