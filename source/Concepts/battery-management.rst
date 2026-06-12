.. _battery-management:

Battery Management
----------------------------

Battery management policy moves from the APM BIOS to the ACPI-compatible
OS. Batteries must comply with the requirements of their associated
interfaces, as described either herein or in other applicable standards.
The OS may choose to alter the behavior of the battery, for example, by
adjusting the Low Battery or Battery Warning trip point. When there are
multiple batteries present, the battery subsystem is not required to
perform any synthesis of a "composite battery" from the data of the
separate batteries. In cases where the battery subsystem does not
synthesize a "composite battery" from the separate battery's data, the
OS must provide that synthesis.

An ACPI-compatible battery device needs either a Smart Battery subsystem
interface or a Control Method Battery interface.

-  Smart Battery is controlled by the OS directly through the embedded controller (EC). See :numref:`smart-battery-subsystems` and :numref:`smbus-host-controller-interface-via-embedded-controller` for more information. 
-  Control Method Battery is completely accessed by AML code control methods, allowing the OEM to choose any type of battery and any kind of communication interface supported by ACPI. See :numref:`control-method-batteries` for more information.

This section describes concepts common to all battery types.


.. _battery-communications:

Battery Communications
#######################

Both the Smart Battery and Control Method Battery interfaces provide a
mechanism for the OS to query information from the platform's battery
system. This information may include full charged capacity, present
battery capacity, rate of discharge, and other measures of the battery's
condition. All battery system types must provide notification to the OS
when there is a change such as inserting or removing a battery, or when
a battery starts or stops discharging. Smart Batteries and some Control
Method Batteries are also able to give notifications based on changes in
capacity. Smart batteries provide extra information such as estimated
run-time, information about how much power the battery is able to
provide, and what the run-time would be at a predetermined rate of
consumption.


.. _battery-capacity:

Battery Capacity
#################

Each battery must report its designed capacity, latest full-charged
capacity, and present remaining capacity. Remaining capacity decreases
during usage, and it also changes depending on the environment.
Therefore, the OS must use latest full-charged capacity to calculate the
battery percentage. In addition the battery system must report warning
and low battery levels at which the user must be notified and the system
transitioned to a sleeping state. See :numref:`reporting-battery-capacity` 
for the relation of these five values.

A system may use either rate and capacity [mA/mAh] or power and energy
[mW/mWh] for the unit of battery information calculation and reporting.
Mixing [mA] and [mW] is not allowed on a system.

.. figure:: Images/Reporting_battery_capacity.png
   :name: reporting-battery-capacity
   
   **Reporting Battery Capacity**


.. _battery-gas-gauge:

Battery Gas Gauge
##################

At the most basic level, the OS calculates Remaining Battery Percentage
[%] using the following formula:

.. figure:: Images/Remaining_battery_percentage.png 
   :name: remaining-battery-percentage-formula

   **Formula for Remaining Battery Percentage**

Control Method Battery also reports the Present Drain Rate [mA or mW]
for calculating the remaining battery life. At the most basic level,
Remaining Battery life is calculated by following formula:

.. figure:: Images/Remaining_battery_life.png
   :name: present-drain-rate-formula

   **Formula for the Present Drain Rate**

.. *Future task*: see if we can convert the above two images to formulas

Smart Batteries also report the present rate of drain, but since they
can directly report the estimated run-time, this function should be used
instead as it can more accurately account for variations specific to the
battery.


.. _low-battery-levels:

Low Battery Levels
###################

A system has an OEM-designed initial capacity for warning, initial
capacity for low, and a critical battery level or flag. The values for
warning and low represent the amount of energy or battery capacity
needed by the system to take certain actions. The critical battery level
or flag is used to indicate when the batteries in the system are
completely drained. OSPM can determine independent warning and low
battery capacity values based on the OEM-designed levels, but cannot set
these values lower than the OEM-designed values, as shown in the figure
below.

.. figure:: Images/Low_battery_and_warning.png
   :name: Low-Battery-and-Warning

   **Low Battery and Warning**

Each Control Method Battery in a system reports the OEM-designed initial
warning capacity and OEM-designed initial low capacity as well as a flag
to report when that battery has reached or is below its critical energy
level. Unlike Control Method Batteries, Smart Batteries are not
necessarily specific to one particular machine type, so the OEM-designed
warning, low, and critical levels are reported separately in a Smart
Battery Table described in :ref:`smart-battery-table-sbst` .

The table below describes how these values should be set by the OEM and
interpreted by the OS.

.. list-table:: **Low Battery Levels**
   :name: low-battery-levels-table
   :widths: 10 40

   - 
      - Level
      - Description
   - 
      - Warning
      - When the total available energy (mWh) or capacity (mAh) in the batteries falls below this level, the OS will notify the user through the UI. This value should allow for a few minutes of run-time before the "Low" level is encountered so the user has time to wrap up any important work, change the battery, or find a power outlet to plug the system in.
   - 
      - Low
      - This value is an estimation of the amount of energy or battery capacity required by the system to transition to any supported sleeping state. When the OS detects that the total available battery capacity is less than this value, it will transition the system to a user defined system state (S1-S4). In most situations this should be S4 so that system state is not lost if the battery eventually becomes completely empty. The design of the OS should consider that users of a multiple battery system may remove one or more of the batteries in an attempt replace or charge it. This might result in the remaining capacity falling below the "Low" level not leaving sufficient battery capacity for the OS to safely transition the system into the sleeping state. Therefore, if the batteries are discharging simultaneously, the action might need to be initiated at the point when both batteries reach this level.
   - 
      - Critical
      - 
        The Critical battery state indicates that all available batteries are discharged and do not appear to be able to supply power to run the system any longer. When this occurs, the OS must attempt to perform an emergency shutdown as described below. 

        For a smart battery system, this would typically occur when all batteries reach a capacity of 0, but an OEM may choose to put a larger value in the Smart Battery Table to provide an extra  margin of safely.

        For a Control Method Battery system with multiple batteries, the flag is reported per battery. If any battery in the system is in a critically low state and is still providing power to the system (in other words, the battery is discharging), the system is considered to be in a critical energy state. The \_BST control method is required to return the Critical flag on a discharging battery only when all batteries have reached a critical state; the ACPI system firmware is otherwise required to switch to a non-critical battery.


.. _emergency-shutdown:

Emergency Shutdown
$$$$$$$$$$$$$$$$$$$

Running until all batteries in a system are critical is not a situation
that should be encountered normally, since the system should be put into
a sleeping state when the battery becomes low. In the case that this
does occur, the OS should take steps to minimize any damage to system
integrity. The emergency shutdown procedure should be designed to
minimize bad effects based on the assumption that power may be lost at
any time. For example, if a hard disk is spun down, the OS should not
try to spin it up to write any data, since spinning up the disk and
attempting to write data could potentially corrupt files if the write
were not completed. Even if a disk is spun up, the decision to attempt
to save even system settings data before shutting down would have to be
evaluated since reverting to previous settings might be less harmful
than having the potential to corrupt the settings if power was lost
halfway through the write operation.


.. _battery-calibration:

Battery Calibration
####################

The reported capacity of many batteries generally degrade over time,
providing less run time for the user. However, it is possible with many
battery systems to provide more usable runtime on an old battery if a
calibration or conditioning cycle is run occasionally. The user has
typically been able to perform a calibration cycle either by going into
the platform boot firmware setup menu, or by running a custom driver and
calibration application provided by the OEM. The calibration process
typically takes several hours, and the laptop must be plugged in during
this time. Ideally the application that controls this should make this
as good of a user experience as possible, for example allowing the user
to schedule the system to wake up and perform the calibration at some
time when the system will not be in use. Since the calibration user
experience does not need to be different from system to system it makes
sense for this service to be provided by the OSPM. In this way OSPM can
provide a common experience for end users and eliminate the need for
OEMs to develop custom battery calibration software.

In order for OSPM to perform generic battery calibration, generic
interfaces to control the two basic calibration functions are required.
These functions are defined in :ref:`power-source-and-power-meter-devices`
and :ref:`bst-battery-status`.
First, there is a means to detect when it would be beneficial to
calibrate the battery. Second there is a means to perform that
calibration cycle. Both of those functions may be implemented by
dedicated hardware such as a battery controller chip, by firmware in the
embedded controller, by the platform firmware, or by OSPM. From here on
any function implemented through AML, whether or not the AML code relies
on hardware, will be referred to as "AML controlled" since the interface
is the same whether the AML passes control to the hardware or not.

Detection of when calibration is necessary can be implemented by
hardware or AML code and be reported through the \_BMD method.
Alternately, the \_BMD method may simply report the number of cycles
before calibration should be performed and let the OS attempt to count
the cycles. A counter implemented by the hardware or the platform
firmware will generally be more accurate since the batteries can be used
without the OS running, but in some cases, a system designer may opt to
simplify the hardware or firmware implementation.

When calibration is desirable and the user has scheduled the calibration
to occur, the calibration cycle can be AML controlled or OSPM
controlled. OSPM can only implement a very simple algorithm since it
doesn't have knowledge of the specifics of the battery system. It will
simply discharge the battery until it quits discharging, then charge it
until it quits charging. In the case where the AC adapter cannot be
controlled through the \_BMC, it will prompt the user to unplug the AC
adapter and reattach it after the system powers off. If the calibration
cycle is controlled by AML, the OS will initiate the calibration cycle
by calling \_BMC. That method will either give control to the hardware,
or will control the calibration cycle itself. If the control of the
calibration cycle is implemented entirely in AML code, the platform
runtime firmware may avoid continuously running AML code by having the
initial call to \_BMC start the cycle, set some state flags, and then
exit. Control of later parts of the cycle can be accomplished by putting
code that checks these state flags in the battery event handler (_Qxx,
\_Lxx, or \_Exx).

Details of the control methods for this interface are defined in :ref:`control-method-batteries`.
