.. _declaring-a-power-resource-object:

Declaring a Power Resource Object
----------------------------------

An ASL **PowerResource** statement is used to declare a **PowerResource**
object. A Power Resource object refers to a software-controllable power
plane, clock plane, or other resource upon which an integrated ACPI
power-managed device might rely. Power resource objects can appear
wherever is convenient in the namespace.  

The syntax of a **PowerResource** statement is::

 **PowerResource** (*resourcename, systemlevel, resourceorder*) {TermList}

...where the *systemlevel* parameter is a number and the *resourceorder*
parameter is a numeric constant (a WORD). For a formal definition of the
*PowerResource* statement syntax, see :ref:`asl-reference`.

.. TODO: check link above

*Systemlevel* is the deepest system sleep level OSPM must maintain to keep
this power resource on (0 equates to S0, 1 equates to S1, and so on).

Each power-managed ACPI device lists the resources it requires for its
supported power states. OSPM multiplexes this information from all
devices and then enables and disables the required Power Resources
accordingly. The *resourceorder* field in the Power Resource object is a
value per Power Resource that provides the system with the order in
which Power Resources must be enabled or disabled. Each unique
*resourceorder* value represents a level, and any number of power
resources may have the same level. Power Resource levels are enabled
from low values to high values and are disabled from high values to low
values. The operating software enables or disables all Power Resources
in any one *resourceorder* level at a time before moving on to the next
ordered level. Putting Power Resources in different order levels
provides power sequencing and serialization where required. Note that no
ordering is guaranteed within each level (i.e. between Power Resources
with the same *resourceorder* value).

A Power Resource can have named objects under its Namespace location.
For a description of the ACPI-defined named objects for a Power
Resource, see :ref:`device-power-management-objects` 

The power management object list is encoded as TermList, so that rather
than describing a static power management object list, it is possible to
describe a dynamic power management object list according to the system
settings. See ":ref:`definition-block-loading`. 

The following ASL code block example demonstrates the use of a **PowerResource**:

.. code-block-asl::

    PowerResource(PIDE, 0, 0) {
        Method(_STA) {
            Return (Xor (GIO.IDEI, One, Zero))              // inverse of isolation
        }
        Method(_ON) {
            Store (One, GIO.IDEP)                           // assert power
            Sleep (10)                                      // wait 10ms
            Store (One, GIO.IDER)                           // de-assert reset#
            Stall (10)                                      // wait 10us
            Store (Zero, GIO.IDEI)                          // de-assert isolation
        }
        Method(_OFF) {
            Store (One, GIO.IDEI)                           // assert isolation
            Store (Zero, GIO.IDER)                          // assert reset#
            Store (Zero, GIO.IDEP)                          // de-assert power
        }
    } 


.. _defined-methods-for-a-power-resource:

Defined Methods for a Power Resource
#####################################

The Power Resource Methods table below lists the control methods that may be defined under a power
resource. \_ON, \_OFF and \_STA are required to allow basic control of
each power resource. \_RST is required in cases where reset of devices
is managed through a shared power resource. As OSPM changes the state of
device objects in the system, the power resources that are needed will
also change, causing OSPM to turn power resources on and off. To
determine the initial power resource settings the \_STA method can be
used. \_RST is required in cases where reset of devices is controlled
through a shared Power Resource (see :ref:`rst-device-reset`).

.. list-table:: Power Resource Methods
   :name: power-resource-methods
   :widths: 10 90
			   
   - 
      - **Object**
      - **Description**
   - 
      - \_OFF
      - Set the resource off.
   - 
      - \_ON
      - Set the resource on.
   - 
      - \_RST
      - Object that executes a platform level reset of all devices that list this resource in their \_PRR object. (See :ref:`rst-device-reset` for a description of this object.)
   - 
      - \_STA
      - Object that evaluates to the current on or off state of the Power Resource. 0-OFF, 1-ON
		 

.. _off:

\_OFF
#######

This power resource control method puts the power resource into the OFF
state. The control method must not complete until the power resource is
off, including any required sequencing delays between, or after,
operations on the power resource. OSPM is required to turn on or off
only one resource at a time. The AML code can use Stall or Sleep within
the method to cause the proper sequencing delays. OSPM is not required
to run the \_STA method to confirm that the resource has been
successfully turned off, and may run the \_OFF method repeatedly, even
if the resource is already off.

**Arguments:**

  None

**Return Value:**

  None


.. _on:

\_ON
######

This power resource control method puts the power resource into the ON
state. The control method must not complete until the power resource is
on, including any required sequencing delays between, or after,
operations on the power resource. OSPM is required to turn on or off
only one resource at a time. The AML code can use Stall or Sleep within
the method to cause the proper sequencing delays. OSPM is not required
to run the \_STA method to confirm that the resource has been
successfully turned on, and may run the \_ON method repeatedly, even if
the resource is already on.

**Arguments:**

None

**Return Value:**

None


.. _sta-status:

\_STA (Status)
###############

Returns the current ON or OFF status for the power resource.

**Arguments:**

None

**Return Value:**

An Integer containing the current power status of the device:

* 0 - The power resource is currently off
* 1 - The power resource is currently on


.. _passive-power-resources:

Passive Power Resources
########################

In some platforms, certain power resources may be shared between devices
and processors, requiring both to be in specific idle states before they
can be turned off. Direct OSPM control of such resources is not possible
while the OS is running because the processors depend on the resources
being enabled whilst they are running. It is only when processors go
idle that it may be possible to turn off these shared resources. For a
given resource of this type this is only possible if, in addition to the
processors being idle, any other devices that depend on the resource are
in a state that allows powering it down. In these cases, the platform
can manage the power resource as part of entry/exit from a Low Power
Idle (LPI) state and OSPM can guide the decision on whether or not to
turn off the resources with its LPI state request. In those cases the
power resource \_ON/_OFF/_STA methods are completely redundant.

Passive power resources, which are just like traditional power resources
except they do not include \_ON, \_OFF, or \_STA, are introduced to
support this case. Omission of these methods reduces overhead by
avoiding redundant evaluations and saves the platform from having to
supply (working) methods which it does not need. Since OSPM cannot
manage passive power resources directly via \_ON/_OFF, passive power
resources must be listed as a dependency of at least one LPI state where
the platform will manipulate them. The dependencies between LPI states
and power resources are described in the \_RDI object. See :ref:`rdi-resource-dependencies-for-idle` 
for additional details.
