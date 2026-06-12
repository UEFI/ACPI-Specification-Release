.. _device-power-state-definitions:

Device Power State Definitions
-------------------------------

Device power states are states of particular devices; as such, they are
generally not visible to the user. For example, some devices may be in
the Off state even though the system as a whole is in the Working state.

Device states apply to any device on any bus. They are generally defined
in terms of four principal criteria:

-  Power consumption-How much power the device uses.
-  Device context--How much of the context of the device is retained by
   the hardware. The OS is responsible for restoring any lost device
   context (this may be done by resetting the device).
-  Device driver--What the device driver must do to restore the device
   to full on.
-  Restore time--How long it takes to restore the device to full on.

The device power states are defined below, although very generically.
Many devices do not have all four power states defined. Devices may be
capable of several different low-power modes, but if there is no
user-perceptible difference between the modes, only the lowest power
mode will be used. The Device Class Power Management Specifications,
included in Appendix A of this specification, describe which of these
power states are defined for a given type (class) of device and define
the specific details of each power state for that device class. For a
list of the available Device Class Power Management Specifications, see
:ref:`device-class-specifications`. 

.. glossary::

   D3 (Off)
     Power has been fully removed from the device. Also referred to as D3cold in this and other specs. All device context is lost when this state is entered, so the OS software will reinitialize the device when powering it back on. Since all device context and power are lost, devices in this state do not decode their address lines, and cannot be enumerated by software. Devices in this state have the longest restore times.

   D3hot
     The meaning of the D3hot State is defined by each device class. In general, D3hot is expected to save as much power as possible without affecting PNP Enumeration. Devices in D3hot must have enough power to remain enumerable by software. For example, PCI Configuration space access and contents must operate as in shallower power states. Similarly, ACPI identification and configuration objects must operate as in shallower power states. Otherwise, no device functionality is supported, and Driver software is required to restore any lost context, or reinitialize the device, during its transition back to D0.
  
     Devices in this state can have long restore times. All classes of devices define this state.

.. note::
   For devices that support both D3hot and D3 exposed to OSPM via \_PR3, device software/drivers must always assume OSPM will target D3and must assume all device context will be lost and the device will no longer be enumerable.

.. glossary::

   D2
     The meaning of the D2 Device State is defined by each device class. Many device classes may not define D2. In general, D2 is expected to save more power and preserve less device context than D1 or D0. Buses in D2 may cause the device to lose some context (for example, by reducing power on the bus, thus forcing the device to turn off some of its functions).

   D1
     The meaning of the D1 Device State is defined by each device class. Many device classes may not define D1. In general, D1 is expected to save less power and preserve more device context than D2.

   D0 (Fully-On)
     This state is assumed to be the highest level of power consumption. The device is completely active and responsive, and is expected to remember all relevant context continuously.

Transitions amongst these power states are restricted for simplicity.
Power-down transitions (from higher-power, or shallower, to lower-power,
or deeper) are allowed between any two states. However, power-up
transitions (from deeper to shallower) are required to go through D0;
i.e. Dy to Dx<y is illegal for all x !=0.


.. list-table:: **Summary of Device Power States**
   :name: summary-of-device-power-states
   :widths: 18 18 18 18

   - 
      - **Device State**
      - **Power Consumption**
      - **Device Context Retained**
      - **Driver Restoration**
   - 
      - D0 - Fully-On
      - As needed for operation
      - All
      - None
   - 
      - D1
      - D0>D1>D2> D3hot>D3
      - >D2
      - <D2
   - 
      - D2
      - D0>D1>D2> D3hot>D3
      - <D1
      - >D1
   - 
      - D3hot
      - D0>D1>D2>D3hot>D3
      - Optional
      - None <->Full initialization and load
   - 
      - D3 - Off
      - 0
      - None
      - Full initialization and load


.. Note:: Devices often have different power modes within a given state.
   Devices can use these modes as long as they can automatically
   transparently switch between these modes from the software, without
   violating the rules for the current Dx state the device is in.
   Low-power modes that adversely affect performance (in other words,
   low speed modes) or that are not transparent to software cannot be
   done automatically in hardware; the device driver must issue commands
   to use these modes.

.. _device-performance-states:

Device Performance States
###########################

Device performance states (Px states) are power consumption and
capability states within the active (D0) device power state. Performance
states allow OSPM to make tradeoffs between performance and energy
conservation. Device performance states have the greatest impact when
the implementation is such that the states invoke different device
efficiency levels as opposed to a linear scaling of performance and
energy consumption. Since performance state transitions occur in the
active device states, care must be taken to ensure that performance
state transitions do not adversely impact the system.

Device performance states, when necessary, are defined on a per device
class basis (See :ref:`device-class-specifications`  for
more information).

