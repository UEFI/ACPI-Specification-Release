.. _acpi-concepts-thermal-management:

Thermal Management
-------------------

ACPI allows the OS to play a role in the thermal management of the
system while maintaining the platform's ability to mandate cooling
actions as necessary. In the passive cooling mode, OSPM can make cooling
decisions based on application load on the CPU as well as the thermal
heuristics of the system. OSPM can also gracefully shutdown the computer
in case of high temperature emergencies.

The ACPI thermal design is based around regions called thermal zones.
Generally, the entire PC is one large thermal zone, but an OEM can
partition the system into several logical thermal zones if necessary.
:ref:`thermal-zone`  is an example mobile PC
diagram that depicts a single thermal zone with a central processor as
the thermal-coupled device. In this example, the whole notebook is
covered as one large thermal zone. This notebook uses one fan for active
cooling and the CPU for passive cooling.

.. figure:: Images/Thermal_zone.png
   :name: thermal-zone
   :scale: 75 %

   **Thermal Zone**

The following sections are an overview of the thermal control and
cooling characteristics of a computer. For some thermal implementation
examples on an ACPI platform, see :numref:`thermal-zone-interface-requirements` 

.. _active-and-passive-cooling-modes:

Active and Passive Cooling Modes
#################################

ACPI defines two cooling modes, Active and Passive:

Passive cooling
  OS reduces the power consumption of devices at the cost of system
  performance to reduce the temperature of the system.

Active cooling
  OS increases the power consumption of the system (for example, by
  turning on a fan) to reduce the temperature of the system.

These two cooling modes are inversely related to each other. Active
cooling requires increased power to reduce the heat within the system
while Passive cooling requires reduced power to decrease the
temperature. The effect of this relationship is that Active cooling
allows maximum system performance, but it may create undesirable fan
noise, while Passive cooling reduces system performance, but is
inherently quiet.

.. _performance-vs.-energy-conservation:

Performance vs. Energy Conservation
####################################

A robust OSPM implementation provides the means for the end user to
convey to OSPM a preference (or a level of preference) for either
performance or energy conservation. Allowing the end user to choose this
preference is most critical to mobile system users where maximizing
system run-time on a battery charge often has higher priority over
realizing maximum system performance.

A user's preference for performance corresponds to the Active cooling
mode while a user's preference for energy conservation corresponds to
the Passive cooling mode. ACPI defines an interface to convey the
cooling mode to the platform. Active cooling can be performed with
minimal OSPM thermal policy intervention. For example, the platform
indicates through thermal zone parameters that crossing a thermal trip
point requires a fan to be turned on. Passive cooling requires OSPM
thermal policy to manipulate device interfaces that reduce performance
to reduce thermal zone temperature.

.. _acoustics-noise:

Acoustics (Noise)
##################

Active cooling mode generally implies that fans will be used to cool the
system and fans vary in their audible output. Fan noise can be quite
undesirable given the loudness of the fan and the ambient noise
environment. In this case, the end user's physical requirement for fan
silence may override the preference for either performance or energy
conservation.

A user's desire for fan silence corresponds to the Passive cooling mode.
Accordingly, a user's desire for fan silence also means a preference for
energy conservation.

For more information on thermal management and examples of platform
settings for active and passive cooling, see :numref:`acpi-concepts-thermal-management` 

.. _multiple-thermal-zones:

Multiple Thermal Zones
#######################

The basic thermal management model defines one thermal zone, but in
order to provide extended thermal control in a complex system, ACPI
specifies a multiple thermal zone implementation. Under a multiple
thermal zone model, OSPM will independently manage several
thermal-coupled devices and a designated thermal zone for each
thermal-coupled device, using Active and/or Passive cooling methods
available to each thermal zone. Each thermal zone can have more than one
Passive and Active cooling device. Furthermore, each zone might have
unique or shared cooling resources. In a multiple thermal zone
configuration, if one zone reaches a critical state then OSPM must shut
down the entire system.

