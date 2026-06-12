.. _device-and-processor-performance-states:

Device and Processor Performance States
----------------------------------------

This section describes the concept of device and processor performance
states. Device and processor performance states (Px states) are power
consumption and capability states within the active/executing states, C0
for processors and D0 for devices. Performance states allow OSPM to make
tradeoffs between performance and energy conservation. Device and
processor performance states have the greatest impact when the states
invoke different device and processor efficiency levels as opposed to a
linear scaling of performance and energy consumption. Since performance
state transitions occur in the active/executing device states, care must
be taken to ensure that performance state transitions do not adversely
impact the system.

Examples of device performance states include:

-  A hard drive that provides levels of maximum throughput that
   correspond to levels of power consumption.
-  An LCD panel that supports multiple brightness levels that correspond
   to levels of power consumption.
-  A graphics component that scales performance between 2D and 3D
   drawing modes that corresponds to levels of power consumption.
-  An audio subsystem that provides multiple levels of maximum volume
   that correspond to levels of maximum power consumption.
-  A Direct-RDRAMTM controller that provides multiple levels of memory
   throughput performance, corresponding to multiple levels of power
   consumption, by adjusting the maximum bandwidth throttles.

Processor performance states are described in :ref:`processor-configuration-and-control` 

