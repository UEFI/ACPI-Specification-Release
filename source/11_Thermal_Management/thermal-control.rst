.. _thermal-control:

Thermal Control
----------------

ACPI defines interfaces that allow OSPM to be proactive in its system
cooling policies. With OSPM in control of the operating environment,
cooling decisions can be made based on the system's application load,
the user's preference towards performance or energy conservation, and
thermal heuristics. Graceful shutdown of devices or the entire system at
critical heat levels becomes possible as well. The following sections
describe the ACPI thermal model and the ACPI Namespace objects available
to OSPM to apply platform thermal management policy.

The ACPI thermal model is based around conceptual platform regions
called thermal zones that physically contain devices, thermal sensors,
and cooling controls. Generally speaking, the entire platform is one
large thermal zone, but the platform can be partitioned into several
ACPI thermal zones if necessary to enable optimal thermal management.

ACPI Thermal zones are a logical collection of interfaces to temperature
sensors, trip points, thermal property information, and thermal
controls. Thermal zone interfaces apply either thermal zone wide or to
specific devices, including processors, contained within the thermal
zone. ACPI defines namespace objects that provide the thermal zone-wide
interfaces in :numref:`thermal-objects`. A subset of these objects may also 
be defined under devices. OS implementations compatible with the ACPI 3.0 
thermal model, interface with these objects but also support OS native 
device driver interfaces that perform similar functions at the device level. 
This allows the integration of devices with embedded thermal sensors and controls,
perhaps not accessible by AML, to participate in the ACPI thermal model
through their inclusion in the ACPI thermal zone. OSPM is responsible
for applying an appropriate thermal policy when a thermal zone contains
both thermal objects and native OS device driver interfaces for thermal control.

Some devices in a thermal zone may be comparatively large producers of
thermal load in relation to other devices in the thermal zone. Devices
may also have varying degrees of thermal sensitivity. For example, some
devices may tolerate operation at a significantly higher temperature
than other devices. As such, the platform can provide OSPM with
information about the platform's device topology and the resulting
influence of one device's thermal load generation on another device.
This information must be comprehended by OSPM for it to achieve optimal
thermal management through the application of cooling controls.

ACPI expects all temperatures to be represented in tenths of degrees.
This resolution is deemed sufficient to enable OSPM to perform robust
platform thermal management.

.. figure:: Thermal_management-2.png
   :name: thermal-management-figure
   :scale: 75 %

   **ACPI Thermal Zone**


.. _active-passive-and-critical-policies:

Active, Passive, and Critical Policies
#############################################

There are three cooling policies that OSPM uses to control the thermal
state of the hardware. The policies are active, passive and critical.

-  Active Cooling. OSPM takes a direct action such as turning on one or
   more fans. Applying active cooling controls typically consume power
   and produce some amount of noise, but are able to cool a thermal zone
   without limiting system performance. Active cooling temperature trip
   points declare the temperature thresholds OSPM uses to decide when to
   start or stop different active cooling devices.
-  Passive Cooling. OSPM reduces the power consumption of devices to
   reduce the temperature of a thermal zone, such as slowing
   (throttling) the processor clock. Applying passive cooling controls
   typically produces no user-noticeable noise. Passive cooling
   temperature trip points specify the temperature thresholds where OSPM
   will start or stop passive cooling.
-  Critical Trip Points. These are threshold temperatures at which OSPM
   performs an orderly, but critical, shutdown of a device or the entire
   system. The \_HOT object declares the critical temperature at which
   OSPM may choose to transition the system into the S4 sleeping state,
   if supported, The \_CRT object declares the critical temperature at
   which OSPM must perform a critical shutdown.

When a thermal zone appears in the ACPI Namespace or when a new device
becomes a member of a thermal zone, OSPM retrieves the temperature
thresholds (trip points) at which it executes a cooling policy. When
OSPM receives a temperature change notification, it evaluates the
thermal zone's temperature interfaces to retrieve current temperature
values. OSPM compares the current temperature values against the
temperature thresholds. If any temperature is greater than or equal to a
corresponding active trip point then OSPM will perform active cooling .
If any temperature is greater than or equal to a corresponding passive
trip point then OSPM will perform passive cooling. If the \_TMP object
returns a value greater than or equal to the value returned by the \_HOT
object then OSPM may choose to transition the system into the S4
sleeping state, if supported. If the \_TMP object returns a value
greater than or equal to the value returned by the \_CRT object then
OSPM must shut the system down. Embedded Hot and Critical trip points
may also be exposed by individual devices within a thermal zone. Upon
passing of these trip points, OSPM must decide whether to shut down the
device or the entire system based upon device criticality to system
operation. OSPM must also evaluate the thermal zone's temperature
interfaces when any thermal zone appears in the namespace (for example,
during system initialization) and must initiate a cooling policy as
warranted independent of receipt of a temperature change notification.
This allows OSPM to cool systems containing a thermal zone whose
temperature has already exceeded temperature thresholds at
initialization time.

An optimally designed system that uses several thresholds can notify
OSPM of thermal increase or decrease by raising an event every several
degrees. This enables OSPM to anticipate thermal trends and incorporate
heuristics to better manage the system's temperature.

To implement a preference towards performance or energy conservation,
OSPM can request that the platform change the priority of active cooling
(performance) versus passive cooling (energy conservation/silence) by
evaluating the \_SCP (Set Cooling Policy) object for the thermal zone or
a corresponding OS-specific interface to individual devices within a
thermal zone.


.. _dynamically-changing-cooling-temperature-trip-points:

Dynamically Changing Cooling Temperature Trip Points
###############################################################

The platform or its devices can change the active and passive cooling
temperature trip points and notify OSPM to reevaluate the trip point
interfaces to establish the new policy threshold settings. The following
are the primary uses for this type of thermal notification:

-  When OSPM changes the platform's cooling policy from one cooling mode
   to another.
-  When a swappable bay device is inserted or removed. A swappable bay
   is a slot that can accommodate several different devices that have
   identical form factors, such as a CD-ROM drive, disk drive, and so
   on. Many mobile PCs have this concept already in place.
-  After the crossing of an active or passive trip point is signaled to
   implement hysteresis.

In each situation, OSPM must be notified to re-evaluate the thermal
zone's trip points via the AML code execution of a Notify(thermal_zone,
0x81) statement or via an OS specific interface invoked by device
drivers for zone devices participating in the thermal model.


.. _ospm-change-of-cooling-policy:

OSPM Change of Cooling Policy
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

When OSPM changes the platform's cooling policy from one cooling mode to
the other, the following occurs:

#. OSPM notifies the platform of the new cooling mode by running the Set
   Cooling Policy (_SCP) control method in all thermal zones and
   invoking the OS-specific Set Cooling Policy interface to all
   participating devices in each thermal zone.
#. Thresholds are updated in the hardware and OSPM is notified of the
   change.
#. OSPM re-evaluates the active and passive cooling temperature trip
   points for the zone and all devices in the zone to obtain the new
   temperature thresholds.


.. _resetting-cooling-temperatures-to-adjust-to-bay-device-insertion-or-removal:

Resetting Cooling Temperatures to Adjust to Bay Device Insertion or Removal
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

The platform can adjust the thermal zone temperature to accommodate the
maximum operating temperature of a bay device as necessary. For example:

1. Hardware detects that a device was inserted into or removed from the
   bay, updates the temperature thresholds, and then notifies OSPM of
   the thermal policy change and device insertion events.
#. OSPM re-enumerates the devices and re-evaluates the active and
   passive cooling temperature trip points.


.. _resetting-cooling-temperatures-to-implement-hysteresis:

Resetting Cooling Temperatures to Implement Hysteresis
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

An OEM can build hysteresis into platform thermal design by dynamically
resetting cooling temperature thresholds. For example:

1. When the temperature increases to the designated threshold, OSPM will
   turn on the associated active cooling device or perform passive
   cooling.
#. The platform resets the threshold value to a lower temperature (to
   implement hysteresis) and notifies OSPM of the change. Because of
   this new threshold value, the fan will be turned off at a lower
   temperature than when it was turned on (therefore implementing a
   negative hysteresis).
#. When the temperature hits the lower threshold value, OSPM will turn
   off the associated active cooling device or cease passive cooling.
   The hardware will reset \_ACx to its original value and notify OSPM
   that the trip points have once again been altered.


.. _detecting-temperature-changes:

Detecting Temperature Changes
###############################

The ability of the platform and its devices to asynchronously notify an
ACPI-compatible OS of meaningful changes in the thermal zone's
temperature is a highly desirable capability that relieves OSPM from
implementing a poll-based policy and generally results in a much more
responsive and optimal thermal policy implementation. Each notification
instructs OSPM to evaluate whether a trip point has been crossed and
allows OSPM to anticipate temperature trends for the thermal zone.

It is recognized that much of the hardware used to implement thermal
zone functionality today is not capable of generating ACPI-visible
notifications (SCIs) or only can do so with wide granularity (for
example, only when the temperature crosses the critical threshold). In
these environments, OSPM must poll the thermal zone's temperature
periodically to implement an effective policy.

While ACPI specifies a mechanism that enables OSPM to poll thermal zone
temperature, platform reliance on thermal zone polling is strongly
discouraged by this specification. OEMs should design systems that
asynchronously notify OSPM whenever a meaningful change in the zone's
temperature occurs - relieving OSPM of the overhead associated with
polling. In some cases, embedded controller firmware can overcome
limitations of existing thermal sensor capabilities to provide the
desired asynchronous notification.

Notice that the \_TZP (thermal zone polling) object is used to indicate
whether a thermal zone must be polled by OSPM, and if so, a recommended
polling frequency. See :ref:`tzp-thermal-zone-polling` for more
information.


.. _temperature-change-notifications:

Temperature Change Notifications
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

Thermal zone-wide temperature sensor hardware that supports asynchronous
temperature change notifications does so using an SCI. The AML code that
responds to this SCI must execute a Notify(thermal_zone, 0x80) statement
to inform OSPM that a meaningful change in temperature has occurred.
Alternatively, devices with embedded temperature sensors may signal
their associated device drivers and the drivers may use an OS-specific
interface to signal OSPM's thermal policy driver. A device driver may
also invoke a device specific control method that executes a
Notify(thermal_zone, 0x80) statement. When OSPM receives this thermal
notification, it will evaluate the thermal zone's temperature interfaces
to evaluate the current temperature values. OSPM will then compare the
values to the corresponding cooling policy trip point values (either
zone-wide or device-specific). If the temperature has crossed over any
of the policy thresholds, then OSPM will actively or passively cool (or
stop cooling) the system, or shut the system down entirely.

Both the number and granularity of thermal zone trip points are
OEM-specific. However, it is important to notice that since OSPM can use
heuristic knowledge to help cool the system, the more events OSPM
receives the better understanding it will have of the system's thermal
characteristic.


.. figure:: Thermal_management-3.png
   :name: thermal-events

   **Thermal Events**

For example, the simple thermal zone illustrated above includes hardware
that will generate a temperature change notification using a 5° Celsius
granularity. All thresholds (_PSV, \_AC1, \_AC0, and \_CRT) exist within
the monitored range and fall on 5 boundaries. This granularity is
appropriate for this system as it provides sufficient opportunity for
OSPM to detect when a threshold is crossed as well as to understand the
thermal zone's basic characteristics (temperature trends).

**Note:** The ACPI specification defines Kelvin as the standard unit for absolute temperature values. All thermal zone objects must report temperatures in Kelvin when reporting absolute temperature values. All figures and examples in this section of the specification use Celsius for reasons of clarity. ACPI allows Kelvin to be declared in precision of 1/10th of a degree (for example, 310.5). 

Kelvin is expressed as follows:

.. θ/K = T/°C + 273.2

.. math::

   \theta /K = T/(degrees Celsius) + 273.2

.. note: replace "degrees Celsius" with appropriate math symbol and add corresponding LaTeX packages as needed. 


.. _polling:

Polling
$$$$$$$$$$$$$$$$$$$$$

Temperature sensor hardware that is incapable of generating thermal
change events, or that can do so for only a few thresholds should inform
OSPM to implement a poll-based policy. OSPM does this to ensure that
temperature changes across threshold boundaries are always detectable.

Polling can be done in conjunction with hardware notifications. For
example, thermal zone hardware that only supports a single threshold
might be configured to use this threshold as the critical temperature
trip point. Assuming that hardware monitors the temperature at a finer
granularity than OSPM would, this environment has the benefit of being
more responsive when the system is overheating.

A thermal zone advertises the need to be polled by OSPM via the \_TZP
object. See :ref:`tzp-thermal-zone-polling` for more information.


.. _active-cooling:

Active Cooling
###############

Active cooling devices typically consume power and produce some amount
of noise when enabled. These devices attempt to cool a thermal zone
through the removal of heat rather than limiting the performance of a
device to address an adverse thermal condition.

The active cooling interfaces in conjunction with the active cooling
lists or the active cooling relationship table (_ART) allow the platform
to use an active device that offers varying degrees of cooling
capability or multiple cooling devices. The active cooling temperature
trip points designate the temperature where Active cooling is engaged or
disengaged (depending upon the direction in which the temperature is
changing). For thermal zone-wide active cooling controls, the \_ALx
object evaluates to a list of devices that actively cool the zone or the
\_ART object evaluates to describe the entire active cooling
relationship of various devices. For example:

-  If a standard single-speed fan is the Active cooling device, then
   \_AC0 evaluates to the temperature where active cooling is engaged
   and the fan is listed in \_AL0.
-  If the zone uses two independently controlled single-speed fans to
   regulate the temperature, then \_AC0 will evaluate to the maximum
   cooling temperature using two fans, and \_AC1 will evaluate to the
   standard cooling temperature using one fan.
-  If a zone has a single fan with a low speed and a high speed, the
   \_AC0 will evaluate to the temperature associated with running the
   fan at high-speed, and \_AC1 will evaluate to the temperature
   associated with running the fan at low speed. \_AL0 and \_AL1 will
   both point to different device objects associated with the same
   physical fan, but control the fan at different speeds.
-  If the zone uses two independently controlled multiple-speed fans to
   regulate the temperature, \_AC0 of the target devices evaluates to
   the temperature at which OSPM will engage fan devices described by
   the \_ART object as needed up to a maximum capability level.

For ASL coding examples that illustrate these points, see :ref:`thermal-zone-interface-requirements` and :ref:`thermal-zone-examples`. 


.. _passive-cooling:

Passive Cooling
########################

Passive cooling controls are able to cool a thermal zone without
creating noise and without consuming additional power (actually saving
power), but do so by decreasing the performance of the devices in the
zone .


.. _processor-clock-throttling:

Processor Clock Throttling
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

The processor passive cooling threshold (_PSV) in conjunction with the
processor list (_PSL) allows the platform to indicate the temperature at
which a passive control, for example clock throttling, will be applied
to the processor(s) residing in a given thermal zone. Unlike other
cooling policies, during passive cooling of processors OSPM may take the
initiative to actively monitor the temperature in order to cool the
platform.

On an ACPI-compatible platform that properly implements CPU throttling,
the temperature transitions will be similar to the following figure, in
a coolable environment, running a coolable workload:

.. figure:: Thermal_management-4.png
   :name: temperature-and-cpu-performance-versus-time

   **Temperature and CPU Performance Versus Time**

The following equation should be used by OSPM to assess the optimum CPU
performance change necessary to lower the thermal zone's temperature:

**Equation #1**

.. ΔP [%] = \_TC1 \* ( T\ :sub:`n`\  - T\ :sub:`n-1`\  ) + \_TC2 \* (T\ :sub:`n`\  - T\ :sub:`t`\ )

.. math::

   \Delta P [\%] = \_TC1 * ( T_{n}  - T_{n-1}  ) + \_TC2 * (T_{n} - T_{t} )

Where:

| T\ :sub:`n`\  = current temperature
| T\ :sub:`t`\  = target temperature (_PSV)

The two coefficients \_TC1 and \_TC2 and the sampling period \_TSP are
hardware-dependent constants the OEM must supply to OSPM (for more
information, see :numref:`thermal-objects`).
The \_TSP object contains a time interval that OSPM uses to poll the
hardware to sample the temperature. Whenever the time value returned by
\_TSP has elapsed, OSPM will evaluate \_TMP to sample the current
temperature (shown as T\ :sub:`n`\  in the above equation). Then OSPM will use the
sampled temperature and the passive cooling temperature trip point
(_PSV) (which is the target temperature T\ :sub:`t`\ ) to evaluate the equation for
:math:`\Delta P`. The granularity of :math:`\Delta P` is determined by the CPU duty width of the
system.

**Note:** Equation #1 has an implied formula.

**Equation #2**:

.. Pn = Pn-1 + HW[- ?P ] where Minimum% <= Pn <= 100%

| :math:`P_{n} = P_{n-1} + HW[- ?P]`
|  
| where: 
| 
| :math:`Minimum \% <= P_{n} <= 100 \%`

For this equation, whenever Pn-1 + ?P lies outside the range
Minimum0-100%, then Pn will be truncated to Minimum0-100%. Minimum% is
the \_MTL limit, or 0% if \_MTL is not defined. For hardware that cannot
assume all possible values of Pn between Minimum0 and 100%, a hardware
specific mapping function HW is used.

In addition, the hardware mapping function in Equation #2 should be
interpreted as follows.

For absolute temperatures:

1. If the right hand side of Equation #1 is negative, :math:`HW[\Delta P]` is rounded
   to the next available higher setting of frequency.
2. If the right hand side of Equation #1 is positive, :math:`HW[\Delta P]` is rounded
   to the next available lower setting of frequency.

For relative temperatures:

1. If the right hand side of Equation #1 is positive, :math:`HW[\Delta P]` is rounded
   to the next available higher setting of frequency.
2. If the right hand side of Equation #1 is negative, :math:`HW[\Delta P]` is rounded
   to the next available lower setting of frequency.

   *  The calculated Pn becomes Pn-1 during the next sampling period.
   *  For more information about CPU throttling, see :ref:`processor-power-state-c0`. A detailed explanation of this thermal feedback equation is beyond the scope of this specification.


.. _critical-shutdown:

Critical Shutdown
##################

When the thermal zone-wide temperature sensor value reaches the
threshold indicated by \_CRT, OSPM must immediately shut the system
down. The system must disable the power either after the temperature
reaches some hardware-determined level above \_CRT or after a
predetermined time has passed. Before disabling power, platform
designers should incorporate some time that allows OSPM to run its
critical shutdown operation. There is no requirement for a minimum
shutdown operation window that commences immediately after the
temperature reaches \_CRT. This is because:

-  Temperature might rise rapidly in some systems and slowly on others,
   depending on casing design and environmental factors.
-  Shutdown can take several minutes on a server and only a few seconds
   on a hand-held device.

Because of this indistinct discrepancy and the fact that a critical heat
situation is a remarkably rare occurrence, ACPI does not specify a
target window for a safe shutdown. It is entirely up to the OEM to build
in a safe buffer that it sees fit for the target platform.

