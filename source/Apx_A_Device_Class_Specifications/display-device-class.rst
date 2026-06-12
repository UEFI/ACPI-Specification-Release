.. sectnum:: 
   :prefix: A-
   :start: 6

.. _display-device-class:

Display Device Class
--------------------------

The requirements expressed in this section apply to all devices engaged
in the display of program content, which includes full screen display
devices, display controllers, and graphics adapters. This class does not
include video capture devices unless they are children of the graphics
adapter. This class does not include edge displays or hardware
indicators for device states.

While saving power from the display and adapter are primary goals of
Display Device Class power management definitions, the definitions are
also intended to ensure that the user perceives the system as "off"
during system sleeping states, as required above. When the system enters
a lower power state, the screen must go black so the user knows the
system is idle. This is important because devices that cannot actually
save power (standard televisions, for example) can still support the
user notice of system idle by going black.

.. _display-device-power-state-definitions:

Display Device Power State Definitions
#######################################

.. _crt-monitors-power-state-definitions:

**Table A-7: CRT Monitors Power State Definitions**

.. list-table:: 
   :widths: 10 15 75

   *
     - **State**
     - **Status**
     - **Definition**
   *
     - D0
     - Required
     - This state is equivalent to the "On" state defined in the VESA DPMS specification (see Related Documents) and is signaled to the display using the DPMS method.  Display is fully on  Video image is active
   *
     - D1
     - Optional
     - This state is equivalent to the "Standby" state defined in the VESA DPMS and is signaled to the display using the DPMS method.  Display is functional but may be conserving energy  Video image is blank  Latency to return to D0 must be less than 5 seconds
   *
     - D2
     - Required
     - This state is equivalent to the "Suspend" state defined in the VESA DPMS specification and is signaled to the display using the DPMS method.  Display is functional and conserving energy  Video image is blank  Latency to return to D0 is less than 10 seconds
   *
     - D3
     - Required
     - This state is equivalent to the "Off" state defined in the VESA DPMS specification and is signaled to the display using the DPMS method.  Display is non-functional  Video image is blank

CRT Monitors are a special case in power management. On the one hand,
they support a common defined method (DPMS) for changing power states.
On the other hand, that procedure and the CRT support is extremely slow
and out of keeping with other faster power control methods used by other
forms of display. This definition should not preclude the use of faster
and more effective methods of transitioning the CRT if they are
available and known to the controller. DPMS is not recommended as
solution for new display devices in the future.

.. _internal-flat-panel-displays-power-state-definitions:

**Table A-8: Internal Flat Panel Displays Power State Definitions**

.. list-table:: 
   :widths: 10 15 75

   *
     - **State**
     - **Status**
     - **Definition**
   *
     - D0
     - Required
     - This state is equivalent to the "On" state for a DPMS device, but is signaled to the panel by the correct application of power and/or controller specific signaling.  Display is fully on  Backlight (if present) is fully on(subject to performance state requirements - see below)  Video image is active
   *
     - D1
     - Optional
     - This state is not required to be physically different than a D3 state if the device is able to meet the resume requirement and the driver is able to restore state.  Display retains internal state but may be conserving energy  Backlight(if present) is fully off  Video image is blank  Latency to return to D0 must be less than 500 milliseconds
   *
     - D2
     - Optional
     - This state is not required to be physically different than a D3 state if the device is able to meet the resume requirement and the driver is able to restore state.  Display retains state but is conserving energy  Backlight (if present) is fully off;  Video image is blank  Latency to return to D0 is less than 500 milliseconds
   *
     - D3
     - Required
     - This state is equivalent to the "Off" state defined in the VESA DPMS specification. It is signaled by the removal of power or possibly by controller-specific signaling.  Display is non-functional  Backlight (if present) is fully off.  Video image is blank  Latency to return to D0 is less than 500 milliseconds

Internal flat panels (also known as local flat panels or sometimes as
LCDs) do not normally support or require DPMS signaling to change power
states. Instead, controllers capable of managing such panels tend to
provide vendor-specific methods to control internal flat panels, often
involving special sequencing of power signals to the panel. Some may be
managed only by the application or removal of power.

Backlight control for power management states is likewise controller and
even platform specific. Note that on-off backlight control for power
management states is often unrelated to backlight intensity or
brightness control that is used while in the D0 state.

The 500 milliseconds is only to allow some existing hardware to function
. The target for new devices should be 100 milliseconds.


.. _external-digital-displays-power-state-definitions:

**Table A-9: External Digital Displays Power State Definitions**

.. list-table::
   :widths: 10 15 75

   *
     - **State**
     - **Status**
     - **Definition**
   *
     - D0
     - Required
     - This state is equivalent to the "On" state for a DPMS device, but is signaled to the display by the correct application of power and/or controller specific signaling. Display is fully on. Video image is active.
   *
     - D1
     - Optional
     - This state is not required to be physically different than a D3 state if the device is able to meet the resume requirement and the driver is able to restore state. It is signaled by the removal of display output and time expiring. The physical state entered is no different than D2.  Display retains internal state but may be conserving energy  Video image is blank  Latency to return to D0 must be less than 250 milliseconds\*.
   *
     - D2
     - Optional
     - This state is not required to be physically different than a D3 state if the device is able to meet the resume requirement and the driver is able to restore state. It is signaled by the removal of display output and time expiring The physical state entered is no different than D1. Display retains state but is conserving energy. Video image is blank. Latency to return to D0 is less than 250 milliseconds\*.
   *
     - D3
     - Required
     - This state is equivalent to the "Off" state defined in the VESA DPMS specification. It is signaled by the removal of display output and time expiring. Display is non-functional. Video image is blank. Latency to return to D0 is less than 250 milliseconds\*.

.. Note:: \* Although a latency of 250 milliseconds is shown here, because not all devices in this group are faster, the target resume time for a new device should be less than 100 milliseconds.

.. _standard-tv-devices-and-analong-hdtvs-power-state-definitions:

**Table A-10: Standard TV Devices and Analog HDTVs Power State Definitions**

.. list-table:: 
   :widths: 10 15 75
   
   *
     - **State**
     - **Status**
     - **Definition**
   *
     - D0
     - Required
     - This state is equivalent to the "On" state for a DPMS device.  Display is fully on  Video image is active
   *
     - D1
     - Optional
     - Video image is blank  Latency to return to D0 must be less than 100 milliseconds
   *
     - D2
     - Optional
     - Video image is blank  Latency to return to D0 must be less than 100 milliseconds
   *
     - D3
     - Required
     - This state is not equivalent to the "Off" state defined in the VESA DPMS specification because not power is actually saved.  Video image is blank  Latency to return to D0 is less than 100 milliseconds


.. _other-new-full-screen-display-devices:

**Table A-11: Other (new) Full Screen Display Devices Power State Definitions**

Some devices not specifically defined above already exist, such as
projectors that emulate CRTs or HDTVs. Others may be coming. It is
important for any device used for full screen display to support power
transitions and power management states, but the primary requirement for
the method should be low overhead.

.. list-table::
   :widths: 10 15 75
   
   *
     - State
     - Status
     - Definition
   *
     - D0
     - Required
     - This state is equivalent to the "On" state for a DPMS device, but is signaled to the panel by the correct application of power and/or device specific signaling known to the controller.  Display is fully on  Video image is active
   *
     - D1
     - Optional
     - This state is not required to be physically different than a D3 state if the device is able to meet the resume requirement and the driver is able to restore state. It is signaled to the panel by the correct application of power and/or device specific signaling known to the controller.  Display retains internal state but may be conserving energy  Video image is blank  Latency to return to D0 must be less than 100 milliseconds
   *
     - D2
     - Optional
     - This state is not required to be physically different than a D3 state if the device is able to meet the resume requirement and the driver is able to restore state. It is signaled to the panel by the correct application of power and/or device specific signaling known to the controller.  Display retains state but is conserving energy  Video image is blank  Latency to return to D0 is less than 100 milliseconds
   *
     - D3
     - Required
     - This state is equivalent to the "Off" state defined in the VESA DPMS specification. It is signaled by the removal of display output and/or device specific methods known to the controller.  Display is non-functional  Video image is blank  Latency to return to D0 is less than 250 milliseconds

.. Note:: \* Although a latency of 250 milliseconds is shown here, because not all devices in this group are faster, the target resume time for a new device should be less than 100 milliseconds.


.. _video-controllers-power-state-definitions:

**Table A-12: Video Controllers (Graphics Adapters) Power State Definitions**

.. list-table:: 
   :widths: 10 15 75
   
   *
     - State
     - Status
     - Definition
   *
     - D0
     - Required
     - Back-end is on  Video controller context is preserved  Video memory contents are preserved
   *
     - D1
     - Optional
     - Back-end is off, except for CRT control signaling (DPMS)  Video controller context is preserved  Video memory contents is preserved  Latency to return to D0 is less than 100 milliseconds
   *
     - D2
     - Optional
     - Back-end is off, except for CRT control signaling (DPMS)  Video controller context is lost  Video memory contents is lost  Latency to return to D0 is less than 200 milliseconds
   *
     - D3
     - Required
     - Back-end is off  Video controller context is lost (power removed)  Video memory contents is lost (power removed)  Latency to return to D0 is less than 200 milliseconds


Display Codecs
$$$$$$$$$$$$$$$$

Like the displays they control, display codecs are children of the
adapter and cannot be in a higher state than the adapter or a lower
state than the displays they control . It is generally not helpful to
deal with codecs entirely separately from the adapter or the displays
they control. While it may vary from device to device, a codec will
either be safely powered down when its display is powered down or it may
require power as long as the adapter receives power.


.. _display-device-power-management-policy:

Display Device Power Management Policy
########################################

**Table A-13: Display Device Power Management Policy**

.. list-table:: 
   :widths: 10 10 80
   
   *
     - **Present State**
     - **Next State**
     - **Cause**
   *
     - D0
     - D1
     - User inactivity for a period of time (T1)
   *
     - D1
     - D2
     - User inactivity for a period of time (T2 > T1)
   *
     - D2
     - D3
     - User inactivity for a period of time (T3 > T2)
   *
     - D1/D2/D3
     - D0
     - User activity or application UI change (for example, dialog pop-up)

These state transition definitions apply to both the full screen display
and the video controller. However, the control of the two devices is
independent, except that a video controller will never be put into a
lower power state than its full screen display. Also, while full screen
displays can transition directly from D1 to D3 or from D2 to D3, the
adapters require a transition to D0 from D1 or D2 before entering D3.

Transitions for the video controller are commanded via the bus-specific
control mechanism for device states. Monitor/LCD transitions are
commanded by signaling from the video controller and are only generated
as a result of explicit commands from the policy-owner. Full screen
display power control is functionally independent from any other
interface the monitor may provide (such as USB). For instance, Hubs and
HID devices in the monitor enclosure may be power-managed by their
driver over the USB bus, but the Monitor/LCD device itself may not; it
must be power-managed from the video controller using the methods above.

Display Device Wake Events
###########################

Display devices incorporating a system power switch should generate a
wake event when the switch is pressed while the system is sleeping.

Display Device Minimum Power Capabilities
##########################################

A CRT monitor conforming to this specification must support the D0, D2,
and D3 states. Other full screen displays only need to support D0 and
D3. Support for the D1 state is optional in all cases. Transitional
latencies for the D1 or D2 state must meet the requirements above.

A video controller conforming to this specification must support the D0
and D3 states. Support for the D1 and D2 states is optional.
Transitional latencies for the D1 must be less than 100 milliseconds
while D2 and D3 must transition to D0 in less than 200 milliseconds.

Display Device Performance States
##################################

Performance states for display devices and adapters have one clear
difference from defined power management states. There is no display in
any power management state higher than D0. However, performance states
are all applied within D0, which means they save power while continuing
to display. Not all display class devices will support performance
states, but in all cases, they must allow continued display where they
exist.

Common Requirements for Display Class Performance States
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

The definition of each state (up the line toward the OSPM) must include
maximum latency information on transitions into the state and
transitions out of the state. (For states other than DPS1, it may be
necessary to indicate whether the latency is the time from DPS0 to DPSx
or only from DPSx-1 to DPSx.)

Each state has to have a relative weight indicator or a relative power
savings indicator (i.e., it can make a difference in OSPM policies
whether DPS1 saves 2% power and DPS2 save 75% power even if latency is
longer.)

While ASL NameSpace structures may provide some of this information, it
is recommended that display class performance states be entered and
exited by driver and not by control method wherever possible.

Performance states for Full Screen Displays
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

CRT Performance States
%%%%%%%%%%%%%%%%%%%%%%%

Some CRTs (in theory) have the capability for "reduced on" -- a mode
which displays but uses less power than full performance. Even without
this capability, a CRT may be able to use reduced refresh or other
methods to reduce the total power of displaying.

Internal Flat Panel
%%%%%%%%%%%%%%%%%%%%

In general, panels consume a fixed amount of power. However, some panels
are also capable of supporting reduced refresh. More important, the
amount of backlight brightness is a major factor in system power. This
clearly needs to be coordinated with direct ASL control methods for
brightness and with ambient light sensing when present. However, a
performance state may be achieved by offsetting the brightness value
computed by other methods, either by a fixed amount or a fixed
percentage.

DVI Full Screen Devices
%%%%%%%%%%%%%%%%%%%%%%%%

DVI Devices are normally capable of frequency control and may be able to
benefit by frequency control. However, because of sensitivity to signal
loss, DVI devices may have limitations on other types of performance
control.

Standard TV and Analog HDTVs
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%

Standard TV and Analog HDTVs do not appear capable of performance
states. Codecs controlling them may be capable of power saving, however.

New Devices
%%%%%%%%%%%%

The ability to reduce power while continuing to display will be
increasingly important.

Performance States for Video Controllers/Display Adapters
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

Adapters are somewhat limited during performance states because they
have to continue to support display on one or more full screen devices.
However, they can still do a number of things to support performance
states, including

-  Changes to basic display and render capabilities, including speed or
   frequency range supported.
-  Feature/Capability/Quality Control - limiting specific hardware
   features, limiting refresh rates, limiting resolutions.

The limiting factor on what can be supported may sometimes be in the
OSPM. If the OSPM support dynamic changes in these features during a
performance state change (even if no other time), more opportunities
arise.

Once again, the latency on transitions and the power saved by specific
states have to be made available to the OSPM in order to use these
options effectively.
