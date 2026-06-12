.. _acpi-concepts:

ACPI Concepts
==============

Platforms compliant with the ACPI specification provide OSPM with direct
and exclusive control over the power management and motherboard device
configuration functions of a computer. During OS initialization, OSPM
takes over these functions from legacy implementations such as the APM
BIOS, SMM-based firmware, legacy applications, and the PNPBIOS. Having
done this, OSPM is responsible for handling motherboard device
configuration events as well as for controlling the power, performance,
and thermal status of the system based on user preference, application
requests and OS imposed Quality of Service (QOS) / usability goals. ACPI
provides low-level interfaces that allow OSPM to perform these
functions. The functional areas covered by the ACPI specification are:

.. glossary::

   System power management
      ACPI defines mechanisms for putting the computer as a whole in and out of system sleeping states. It also provides a general mechanism for any device to wake the computer.

   Device power management
      ACPI tables describe motherboard devices, their power states, the power planes the devices are connected to, and controls for putting devices into different power states. This enables the OS to put devices into low-power states based on application usage.

   Processor power management
       While the OS is idle but not sleeping, it will use commands described by ACPI to put processors in low-power states.

   Device and processor performance management
      While the system is active, OSPM will transition devices and processors into different performance states, defined by ACPI, to achieve a desirable balance between performance and energy conservation goals as well as other environmental requirements (for example, visibility and acoustics).

   Configuration / Plug and Play
      ACPI specifies information used to enumerate and configure motherboard devices. This information is arranged hierarchically so when events such as docking and undocking take place, the OS has precise, a priori knowledge of which devices are affected by the event.

   System Events
      ACPI provides a general event mechanism that can be used for system events such as thermal events, power management events, docking, device insertion and removal, and so on. This mechanism is very flexible in that it does not define specifically how events are routed to the core logic chip set.

   Battery management
      Battery management policy moves from the APM BIOS to the ACPI OS. An ACPI-compatible battery device needs either a Smart Battery subsystem interface, which is controlled by the OS directly through the embedded controller interface, or a Control Method Battery interface. A Control Method Battery interface is completely defined by AML control methods, allowing an OEM to choose any type of the battery and any kind of communication interface supported by ACPI. The battery must comply with the requirements of its interface, as described either herein or in other applicable standards. The OS may choose to alter the behavior of the battery, for example, by adjusting the Low Battery or Battery Warning trip point. When there are multiple batteries present, the battery subsystem is not required to perform any synthesis of a "composite battery" from the data of the separate batteries. In cases where the battery subsystem does not synthesize a "composite battery" from the separate battery's data, the OS must provide that synthesis.

   Thermal management
      Since the OS controls the power and performance states of devices and processors, ACPI also addresses system thermal management. It provides a simple, scalable model that allows OEMs to define thermal zones, thermal indicators, and methods for cooling thermal zones.

   Embedded Controller
      ACPI defines a standard hardware and software communications interface between an OS bus enumerator and an embedded controller. This allows any OS to provide a standard bus enumerator that can directly communicate with an embedded controller in the system, thus allowing other drivers within the system to communicate with and use the resources of system embedded controllers. This in turn enables the OEM to provide platform features that the OS and applications can use.

   SMBus Controller
      ACPI defines a standard hardware and software communications interface between an OS bus driver and an SMBus Controller. This allows any OS to provide a standard bus driver that can directly communicate with SMBus devices in the system. This in turn enables the OEM to provide platform features that the OS and applications can use.


OSPM's mission is to optimally configure the platform and to optimally
manage the system's power, performance, and thermal status given the
user's preferences and while supporting OS imposed Quality of Service
(QOS) / usability goals. To achieve these goals, ACPI requires that once
an ACPI compliant platform is in ACPI mode, the platform's hardware,
firmware, or other non-OS software must not manipulate the platform's
configuration, power, performance, and thermal control interfaces
independently of OSPM. OSPM alone is responsible for coordinating the
configuration, power management, performance management, and thermal
control policy of the system. Manipulation of these interfaces
independently of OSPM undermines the purpose of OSPM/ACPI and may
adversely impact the system's configuration, power, performance, and
thermal policy goals. There are two exceptions to this requirement. The
first is in the case of the possibility of damage to a system from an
excessive thermal conditions where an ACPI compatible OS is present and
OSPM latency is insufficient to remedy an adverse thermal condition. In
this case, the platform may exercise a failsafe thermal control
mechanism that reduces the performance of a system component to avoid
damage. If this occurs, the platform must notify OSPM of the performance
reduction if the reduction is of significant duration (in other words,
if the duration of reduced performance could adversely impact OSPM's
power or performance control policy - operating system vendors can
provide guidance in this area). The second exception is the case where
the platform contains Active cooling devices but does not contain
Passive cooling temperature trip points or controls,. In this case, a
hardware based Active cooling mechanism may be implemented without
impacting OSPM's goals. Any platform that requires both active and
passive cooling must allow OSPM to manage the platform thermals via ACPI
defined active and passive cooling interfaces.

.. toctree::
   :titlesonly:

   system-power-management
   power-states
   device-power-management
   controlling-device-power
   processor-power-management
   device-and-processor-performance-states
   configuration-and-plug-and-play
   system-events
   battery-management
   thermal-management
   flexible-platform-architecture-support
