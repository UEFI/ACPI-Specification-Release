.. _power-states:

Power States
-------------

From a user-visible level, the system can be thought of as being in one
of the states in the following diagram:

.. figure:: Images/Global_system_power_states.png
   :name: global-system-power-states-and-transitions
   :width: 600 px
   :scale: 75 %
   
   **Global System Power States and Transitions**

See :numref:`global-system-state-definitions` for detailed definitions of these states.

In general use, computers alternate between the Working and Sleeping
states. In the Working state, the computer is used to do work. User-mode
application threads are dispatched and running. Individual devices can
be in low-power (Dx) states and processors can be in low-power (Cx)
states if they are not being used. Any device the system turns off
because it is not actively in use can be turned on with short latency.
(What "short" means depends on the device. An LCD display needs to come
on in sub-second times, while it is generally acceptable to wait a few
seconds for a printer to wake.)

The net effect of this is that the entire machine is functional in the
Working state. Various Working sub-states differ in speed of
computation, power used, heat produced, and noise produced. Tuning
within the Working state is largely about trade-offs among speed, power,
heat, and noise.

When the computer is idle or the user has pressed the power button, the
OS will put the computer into one of the sleeping (Sx) states. No
user-visible computation occurs in a sleeping state. The sleeping
sub-states differ in what events can arouse the system to a Working
state, and how long this takes. When the machine must awaken to all
possible events or do so very quickly, it can enter only the sub-states
that achieve a partial reduction of system power consumption. However,
if the only event of interest is a user pushing on a switch and a
latency of minutes is allowed, the OS could save all system context into
an NVS file and transition the hardware into the S4 sleeping state. In
this state, the machine draws almost zero power and retains system
context for an arbitrary period of time (years or decades if needed).

The other states are used less often. Computers that support legacy BIOS
power management interfaces boot in the Legacy state and transition to
the Working state when an ACPI OS loads. A system without legacy support
(for example, a RISC system) transitions directly from the Mechanical
Off state to the Working state. Users typically put computers into the
Mechanical Off state by flipping the computer's mechanical switch or by
unplugging the computer.

.. _power-button:

Power Button
#############

In legacy systems, the power button typically either forces the machine
into Soft Off or Mechanical Off or, on a laptop, forces it to some
sleeping state. No allowance is made for user policy (such as the user
wants the machine to "come on" in less than 1 second with all context as
it was when the user turned the machine "off"), system alert functions
(such as the system being used as an answering machine or fax machine),
or application function (such as saving a user file).

In an OSPM system, there are two switches. One is to transition the
system to the Mechanical Off state. A mechanism to stop current flow is
required for legal reasons in some jurisdictions (for example, in some
European countries). The other is the "main" power button. This is in
some obvious place (for example, beside the keyboard on a laptop).
Unlike legacy on/off buttons, all it does is send a request to the
system. What the system does with this request depends on policy issues
derived from user preferences, user function requests, and application
data.

.. _platform-power-management-characteristics:

Platform Power Management Characteristics
##########################################

.. _mobile-pc:

Mobile PC
$$$$$$$$$$

Mobile PCs will continue to have aggressive power management
functionality. Going to OSPM/ACPI will allow enhanced power savings
techniques and more refined user policies.

Aspects of mobile PC power management in the ACPI specification are
thermal management (see :numref:`acpi-concepts-thermal-management`).

.. _desktop-pcs:

Desktop PCs
$$$$$$$$$$$$

Power-managed desktops will be of two types, though the first type will
migrate to the second over time.

**Ordinary "Green PC"**
	Here, new appliance functions are not the issue. The machine is really
	only used for productivity computations. At least initially, such
	machines can get by with very minimal function. In particular, they need
	the normal ACPI timers and controls, but don't need to support elaborate
	sleeping states, and so on. They, however, do need to allow the OS to
	put as many of their devices/resources as possible into device standby
	and device off states, as independently as possible (to allow for
	maximum compute speed with minimum power wasted on unused devices). Such
	PCs will also need to support wake from the sleeping state by means of a
	timer, because this allows administrators to force them to turn on just
	before people are to show up for work.

.. _home-pc:

**Home PC**
	Computers are moving into home environments where they are used in
	entertainment centers and to perform tasks like answering the phone. A
	home PC needs all of the functionality of the ordinary green PC. In
	fact, it has all of the ACPI power functionality of a laptop except for
	docking and lid events (and need not have any legacy power management).
	Note that there is also a thermal management aspect to a home PC, as a
	home PC user wants the system to run as quietly as possible, often in a
	thermally constrained environment.

.. _multiprocessor-and-server-pcs:

Multiprocessor and Server PCs
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

Perhaps surprisingly, server machines often get the largest absolute
power savings. Why? Because they have the largest hardware
configurations and because it's not practical for somebody to hit the
off switch when they leave at night.


**Day Mode**
	In day mode, servers are power-managed much like a corporate ordinary
	green PC, staying in the Working state all the time, but putting unused
	devices into low-power states whenever possible. Because servers can be
	very large and have, for example, many disk spindles, power management
	can result in large savings. OSPM allows careful tuning of when to do
	this, thus making it workable.

**Night Mode**
	In night mode, servers look like home PCs. They sleep as deeply as they
	can and are still able to wake and answer service requests coming in
	over the network, phone links, and so on, within specified latencies.
	So, for example, a print server might go into deep sleep until it
	receives a print job at 3 A.M., at which point it wakes in perhaps less
	than 30 seconds, prints the job, and then goes back to sleep. If the
	print request comes over the LAN, then this scenario depends on an
	intelligent LAN adapter that can wake the system in response to an
	interesting received packet.

