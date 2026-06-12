.. highlight:: none

.. _generic-buttons-device:

Generic Buttons Device
-----------------------

The-Generic-Button device is a standard device for reporting button events via hardware
interrupts, and mapping those interrupts to specific usages defined in
the Human Interface Device (HID) specification. In order to express the
functionality of a button to the OS, two pieces of information are
required: Usage of the HID Control, and Usage of the HID Collection that
the Control belongs to. A Usage is a combination of a Usage Page and
Usage ID. For example, the Volume Up button is identified as the Volume
Up Usage (Usage Page 0x0C, Usage Id 0xE9) in the Consumer Control Collection 
(Usage Page 0x0C, Usage Id 0x01).

The Plug and Play ID of the Generic Button device is ACPI0011.

.. Note:: If the Power button is described using this device, it must also support the Power Button Override feature defined in :numref:`power-button-override`.


.. list-table:: **Generic Buttons Device Child Objects**
   :name: generic-buttons-device-child-objects
   :widths: 15 85

   *
     - **Object**
     - **Description**
   *
     - \_CRS
     - Lists the resources consumed by the Generic Button device. Only interrupt resources (GpioInt() and Interrupt() ) are valid for this device. Each interrupt listed must signal one distinct button event.
   *
     - \_DSD
     - Provides a list of HID Button Descriptors, as defined by UUID FA6BD625-9CE8-470D-A2C7-B3CA36C4282E. Only HID 2-state button usages are valid for the descriptors returned for this device.

.. Note:: If there are more HID Button Descriptors returned by \_DSD than there are interrupts listed in \_CRS, behavior is OS-specific.


.. _button-interrupts:

Button Interrupts
###################

Interrupts for the Generic Buttons Device are required to be
edge-triggered and not level-triggered since there is no interface
defined for the driver to quiesce the interrupt line once the interrupt
is received. The polarity (ActiveLow/High vs. ActiveBoth) of the
interrupt is determined by the Usage Type of the HID Usage associated
with the interrupt, as described in the table below.

.. list-table:: **Usage Types and Interrupt Polarity**
   :name: usage-types-and-interrupt-polarity
   :widths: 25 25 50

   *
     - Usage Type
     - Interrupt Polarity
     - Explanation
   *
     - OSC - One Shot Control
     - ActiveHigh/ ActiveLow
     - An interrupt should be triggered on a button press. This is for a toggle button. On every such event (interrupt), the Operating System will toggle the internal property of the entity that it controls. Example: Mute button
   *
     - MC - Momentary Control
     - ActiveBoth
     - An interrupt should be triggered on both the button press and release. Example: Left mouse button.
   *
     - RTC - Re-trigger Control
     - ActiveBoth
     - An interrupt should be triggered on both the button press and release. While the button is pressed, the Operating System will repeatedly re-execute the action that it would take when the button is pressed. Example: A Volume Up button when pressed and held, will repeatedly increment the Volume.
   *
     - OOC - On/Off Control
     - ActiveHigh/ ActiveLow OR ActiveBoth
     - ActiveHigh/ActiveLow polarity should be specified if implemented as a button that goes back to its initial state automatically. E.g. A Push Button or a spring-loaded Slider switch. Only one interrupt should be fired for press/release pair.  Example: A spring-loaded Wireless Radio Slider Switch. ActiveBoth polarity should be specified if implemented as a button that stays in its state until the user moves it again. E.g. A button that stays in pressed state, or a Slider switch that sticks to its position. Example: Wireless Radio Slider Switch.


.. _button-usages-and-collections:

Button Usages and Collections
###############################

The HID Usage tables have an extensive list of Standardized Usages for
various kinds of buttons. Some of the common buttons found on Computing
devices and their Usages are listed in the table below.

For the full list, see "HID Usage Tables", available from "Links to
ACPI-Related Documents" (http://uefi.org/acpi) under the heading
"HID Usage Tables".

.. Text:  Please check link to URL noted above

Buttons are grouped under an HID Collection. Several HID Collections are
commonly understood by Operating Systems, e.g., Keyboard Collection,
Consumer Controls Collection, Wireless Radio Controls Collection, etc.


.. list-table:: **Common HID Button Usages**
   :name: common-hid-button-usages
   :class: longtable
   :widths: 15 30 10 15 35

   *
     - **Button**
     - **Usage Page / Usage**
     - **Usage Type**
     - **Interrupt Polarity**
     - **Spec Reference**
   *
     - Power
     - Generic Desktop Page (0x01) System Power Down (0x01)
     - OSC
     - ActiveBoth :sup:`1`
     - USB HID Usage Tables, version 1.2: see https://www.usb.org/hid, under the heading *HID Usage Tables*
   *
     - Volume Up
     - Consumer Page (0x0C) Volume Increment (0xE9)
     - RTC
     - ActiveBoth
     - USB HID Usage Tables, version 1.2: see https://www.usb.org/hid, under the heading *HID Usage Tables*
   *
     - Volume Down
     - Consumer Page (0x0C) Volume Decrement (0xEA)
     - RTC
     - ActiveBoth
     - USB HID Usage Tables, version 1.2: see https://www.usb.org/hid, under the heading *HID Usage Tables*
   *
     - Camera Shutter
     - Camera Control Page (0x90) Camera Shutter (0x21)
     - OSC
     - Active High/ Active Low
     - USB Review Request 49: Camera Controls - see https://www.usb.org/hid, under the heading *Approved Usage Table Review Requests*
   *
     - Display Brightness Up
     - Consumer Page (0x0C) Display Brightnes s Increment (0x6F)
     - RTC
     - ActiveBoth
     - USB Review Request 41: Display Brigtness Controls - see https://www.usb.org/hid, under the heading *Approved Usage Table Review Requests*
   *
     - Display Brightness Down
     - Consumer Page (0x0C) Display Brightnes s Decrement (0x6F)
     - RTC
     - ActiveBoth
     - USB Review Request 41: Display Brigtness Controls - see https://www.usb.org/hid, under the heading *Approved Usage Table Review Requests*
   *
     - Wireless Radio Button
     - Generic Desktop Page (0x01) Wireless Radio Button (0xC6)
     - OOC
     - ActiveHigh/ ActiveLow
     - USB Review Request 40: HID Radio On/Off Usages - see https://www.usb.org/hid, under the heading *Approved Usage Table Review Requests*
   *
     - Wireless Radio Slider Switch
     - Generic Desktop Page (0x01) Wireless Radio Slider Switch (0xC8)
     - OOC
     - ActiveBoth
     - USB Review Request 40: HID Radio On/Off Usages - see https://www.usb.org/hid, under the heading *Approved Usage Table Review Requests*

.. Note:: (1) The System Power Down Usage (Page:01, ID: 81) has Type OSC, although its interrupt must be ActiveBoth in order to allow drivers to perform functions based on "hold-down" timing. This is an exception to the Usage Type Rules for Interrupt Polarity (see :numref:`usage-types-and-interrupt-polarity`).


.. _generic-buttons-device-example:

Generic Buttons Device Example
################################

.. code-block::

   Device(BTNS)
   {
   Name(_HID, "ACPI0011")
   Name(_CRS, ResourceTemplate() {
               GpioInt(Edge, ActiveBoth...) {pin}   //Vol Down
               GpioInt(Edge, ActiveBoth...) {pin}   //Vol Up
               GpioInt(Edge, ActiveBoth,...) {pin}  //Power (MUST BE ACTIVEBOTH!)
         })
   Name(_DSD, Package(2) {
         //UUID for HID Button Descriptors: 
         //ToUUID("FA6BD625-9CE8-470D-A2C7-B3CA36C4282E"), 
         //Data structure for this UUID:
   Package() {
         Package(5) {
            0,         //Declare a Collection
            1,         //Unique ID for this collection
            0,         //It is a top-level collection
            0x0c,      //Usage Page ("Consumer")
            0x01       //Usage ("Consumer Control")
         },
         Package(5) {
            0,         //Declare another Collection
            2,         //Unique ID for this collection
            0,         //Also a top-level collection
            0x01,      // Usage Page ("Generic Desktop")
            0x80       //Usage ("System Control")
         },
   Package(5) {
            1,         //Declare a Control
            0,         //Interrupt index in \_CRS for Vol Down
            1,         //In the "Consumer Control" collection
            0x0c,      //Usage Page ("Consumer")
            0xEA       //Usage ("Volume Decrement")
         },
         Package(5) {
            1,         //Declare another Control
            2,         //Interrupt index for the Power Button
            2,         //In the "System Control" collection
            0x01,      //Usage Page ("Generic Desktop")
            0x81       //Usage ("System Power Down")
         },
         Package(5) {
            1,         //Declare another Control
            1,         //Interrupt index for the Vol Up button
            1,         //In the "Consumer Control" collection
            0x0c,      //Usage Page ("Consumer")
            0xE9       //Usage ("Volume Increment")
         },
         Package(5) {
            1,         //Another Control
         0xFF,         //No Interrupt for this one... e.g. OS-
                       // specific signaling for Rotation Lock
            1,         //In the "Consumer Control" collection
            0x0C,      //Usage Page ("Consumer")
            0x245      //Usage ("AC Rotate")
         }
            }
   })
   }// End Device
