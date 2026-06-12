.. sectnum:: 
   :prefix: A-
   :start: 9
   
.. _network-device-class:

Network Device Class
-------------------------

The requirements expressed in this section apply to Ethernet and token
ring adapters. ATM and ISDN adapters are not supported by this
specification.

.. _network-device-power-state-definitions:

Network Device Power State Definitions
#######################################

For the purpose of the following state definitions "no bus transmission"
means that transmit requests from the host processor are not honored,
and "no bus reception" means that received data are not transferred to
host memory.

**Table A-18: Network Device Power State Definitions**

.. list-table::
   :widths: 15 15 70

   *
     - **State**
     - **Status**
     - **Definition**
   *
     - D0
     - Required
     - Device is on and running and is delivering full functionality and performance to the user  Device is fully compliant with the requirements of the attached network
   *
     - D1
     - Optional
     - No bus transmission allowed  No bus reception allowed  No interrupts can occur  Device context may be lost
   *
     - D2
     - Optional
     - No bus transmission allowed  No bus reception allowed  No interrupts can occur  Device context may be lost
   *
     - D3
     - Required
     - Device context is assumed to be lost  No bus transmission allowed  No bus reception allowed  No interrupts can occur

This document does not specify maximum power and maximum latency
requirements for the sleeping states because these numbers are very
different for different network technologies. The device must meet the
requirements of the bus that it attaches to.

Although the descriptions of states D1 and D2 are the same, the choice
of whether to implement D1 or D2 or both may depend on bus services
required, power requirements, or time required to restore the physical
layer. For example, a device designed for a particular bus might include
state D1 because it needs a bus service such as a bus clock to support
Magic Packet™ wake, and that service is available in the bus device's D1
power state but not in D2. Also, a device might include both state D1
and state D2 to provide a choice between lower power and lower latency.

.. _network-device-power-management-policy:

Network Device Power Management Policy
#######################################

**Table A-19: Network Device Power Management Policy**

.. list-table::
   :widths: 15 15 70
   
   *
     - **Present State**
     - **Next State**
     - **Cause**
   *
     - D0
     - Dx
     - System enters sleep state. If wake is enabled, Dx is the lowest power state (for example, D1, D2, D3) from which the network device supports system wake.  An appropriate time-out has elapsed after a "link down" condition was detected. Dx is the lowest power state in which the network device can detect "link up."
   *
     - D0
     - D3
     - System initiated network shutdown.  System enters sleep state and wake is either not enabled or the network device is capable of waking from D3.
   *
     - D1/D2/D3
     - D0
     - System wake (transition to S0), including a wake caused by a network wake event.

Network Device Wake Events
###########################

Network wake events are generally the result of either a change in the
link status or the reception of a wake frame from the network.

Link Status Events
$$$$$$$$$$$$$$$$$$$

Link status wake events are useful to indicate a change in the network's
availability, particularly when this change may impact the level at
which the system should re-enter the sleeping state. For example, a
transition from "link off" to "link on" may trigger the system to
re-enter sleep at a higher level (for example, S2 versus S3) so that
wake frames can be detected. Conversely, a transition from "link on" to
"link off" may trigger the system to re-enter sleep at a deeper level
(for example, S3 versus S2) since the network is not currently
available. The network device should implement an internal delay to
avoid unnecessary transitions when the link status toggles on or off
momentarily.

Wake Frame Events
$$$$$$$$$$$$$$$$$$

Wake frame events are used to wake the system whenever meaningful data
is presented to the system over the network. Examples of meaningful data
include the reception of a Magic Packet™, a management request from a
remote administrator, or simply network traffic directly targeted to the
local system. In all of these cases the network device was
pre-programmed by the policy owner or other software with information on
how to identify wake frames from other network traffic. The details of
how this information is passed between software and network device
depend on the OS and therefore are not described in this specification.

Network Device Minimum Power Capabilities
##########################################

A network device conforming to this specification must support the D0
and D3 states. Support for the D1 and D2 states is optional.

