.. sectnum:: 
   :prefix: A-
   :start: 7
   
.. _input-device-class:

Input Device Class
-----------------------

The requirements expressed in this section apply to standard types of
input devices such as keyboards, keypads, mice, pointing devices,
joysticks, game pads, to devices that combine these kinds of input
functionality (composite devices, and so on), and to new types of input
devices such as virtual reality devices, simulation devices, and so on.

.. _input-device-power-state-definitions:

Input Device Power State Definitions
#####################################

**Table A-14: Input Device Power State Definitions**

.. list-table:: 
   :widths: 15 15 70

   *
     - **State**
     - **Status**
     - **Definition**
   *
     - D0
     - Required
     - Device is receiving full power from its power source, delivering full functionality to the user, and preserving applicable context and state information.
   *
     - D1
     - Optional
     - Input device power consumption is greatly reduced. In general, device is in a power management state and is not delivering any functionality to the user except wake functionality if applicable. Device status, state, or other information indicators (for example, LEDs, LCD displays, and so on) are turned off to save power.  The following device context and state information should be preserved by the policy owner or other software:  Keyboard. Num, caps, scroll lock states (and Compose and Kana states if applicable) and associated LED/indicator states, repeat delay, and repeat rate.  Joystick. Forced feedback effects (if applicable).  Any input device. All context and state information that cannot be preserved by the device when it's conserving power.
   *
     - D2
     - N/A
     - This state is not defined for input devices, use D1 as the power management state instead.
   *
     - D3
     - Required
     - Input device is off and not running. In general, the device is not delivering any functionality to the user except wake functionality if applicable. Device context and state information is lost.

.. _input-device-power-management-policy:

Input Device Power Management Policy
#####################################

**Table A-15: Input Device Power Management Policy**

.. list-table::
   :widths: 15 15 70

   *
     - **Present State**
     - **Next State**
     - **Cause**
   *
     - D3
     - D0
     - Requested by the system
   *
     - D0
     - D1/D3\*
     - Requested by the system (for example, system goes to sleep with wake enabled)
   *
     - D0/D1
     - D3
     - Requested by the system (for example, system goes to sleep with wake disabled)  Power is removed
   *
     - D1/D3
     - D0
     - Device with enabled wake capability requests transition by generating a wake event  Requested by the system

.. Note:: This depends on whether the device features D1 or D3 wake capability or not; 
  device will be put in the state with the lowest possible power consumption.

Input Device Wake Events
#########################

It is recommended, but not required, that input devices implement and
support bus-specific wake mechanisms if these are defined for their bus
type. This is recommended because a user typically uses an input device
of some kind to wake the system when it is in a power management state
(for example, when the system is sleeping).

The actual input data (particular button or key pressed) that's
associated with a wake event should never be discarded by the device
itself, but should always be passed along to the policy owner or other
software for further interpretation. This software implements a policy
for how this input data should be interpreted, and decides what should
be passed along to higher-level software, and so on.

It is recommended that the device button(s) or key(s) used for power
management purposes are clearly labeled with text and/or icons. This is
recommended for keyboards and other input devices on which all buttons
or keys are typically labeled with text and/or icons that identify their
usage.

For example, a keyboard could include a special-purpose power management
button (for example, "Power") that, when pressed during a system
sleeping state, generates a wake event. Alternatively, the button(s) on
mice and other pointing devices could be used to trigger a wake event.

Examples of more advanced wake events include keyboard wake signaling
when any key is pressed, mouse wake signaling on detection of X/Y
motion, joystick wake signaling on X/Y motion, and so on. However, in
order to avoid accidental or unintentional wake of the system, and to
give the user some control over which input events will result in a
system wake, it's suggested that more advanced types of wake events are
implemented as features that can be turned on or off by the user (for
example, as part of the OSPM user interface).

Input Device Minimum Power Capabilities
########################################

An input device conforming to this specification must support the D0 and
D3 states. Support for the D1 state is optional.
