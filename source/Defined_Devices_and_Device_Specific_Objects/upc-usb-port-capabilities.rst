.. highlight:: none

.. _upc-usb-port-capabilities:

\_UPC (USB Port Capabilities)
-------------------------------

This optional object is a method that allows the platform to communicate
to the operating system, certain USB port capabilities that are not
provided for through current USB host bus adaptor specifications (e.g.
UHCI, OHCI and EHCI). If implemented by the platform, this object will
be present for each USB port (child) on a given USB host bus adaptor;
operating system software can examine these characteristics at boot time
in order to gain knowledge about the system's USB topology, available
USB ports, etc. This method is applicable to USB root hub ports as well
as ports that are implemented through integrated USB hubs.

**Arguments**

   None

**Return Value**

   A Package as described below

**Return Value Information**

.. Code-block::

   Package {
      Connectable             // Integer (BYTE)
      Type                    // Integer (BYTE)
      Reserved0               // Integer
      Reserved1               // Integer)
   }


.. list-table:: **UPC Return Package Values**
   :name: upc-return-package-values
   :widths: 15 15 70

   *
     - **Element**
     - **Object Type**
     - **Description**
   *
     - Connectable
     - Integer (BYTE)
     - If this value is non-zero, then the port is connectable. If this value is zero, then the port is not connectable.
   *
     - Type
     - Integer (BYTE)
     - Specifies the host connector type. It is ignored by OSPM if the port is not user visible:  0x00: Type 'A' connector  0x01: Mini-AB connector  0x02: ExpressCard  0x03: USB 3 Standard-A connector  0x04: USB 3 Standard-B connector  0x05: USB 3 Micro-B connector  0x06: USB 3 Micro-AB connector  0x07: USB 3 Power-B connector  0x08: Type C connector - USB2-only  0x09: Type C connector - USB2 and SS with Switch  0x0A: Type C connector - USB2 and SS without Switch  0x0B- 0xFE: Reserved  0xFF: Proprietary connector
   *
     - Reserved0
     - Integer
     - This value is reserved for future use and must be zero.
   *
     - Reserved1
     - Integer
     - This value is reserved for future use and must be zero.
	 

**Additional Notes:**

The definition of a connectable port is dependent on the implementation of the USB port within a particular platform. For example:

-  If a USB port is user visible (as indicated by the \_PLD object)
   and connectable, then an end user can freely connect and disconnect
   USB devices to the USB port.
-  If a USB port is not user visible and is connectable, then an end
   user cannot freely connect and disconnect USB devices to the USB
   port. A USB device that is directly "hard-wired" to a USB port is an
   example of a USB port that is not user visible and is connectable.
-  If a USB port is not user visible and is not connectable, then the
   USB port is physically implemented by the USB host controller, but is
   not being used by the platform and therefore cannot be accessed by an
   end user.

A USB port cannot be specified as both visible and not connectable.

The pins of a Type-C connector support one USB2 signal pair (D+/D-) and
two SuperSpeed signal pairs (SSTXp1/SSTXn1 and SSRXp2/SSRXn2). The use
of two SS signal pairs allows the CC wire and USB SuperSpeed data bus
wires to be used for signaling within the cable track without regard to
the orientation and twist of the cable.

**Type C connector - USB2 USB2-only receptacles**

These only implement the USB2 signal pair, and do not implement the SS
signal pairs.

**Type C connector - USB2 and SS with Switch receptacles**

These implement the USB2 signal pair, and a Functional Switch with a
physical Multiplexer that is used to dynamically connect one of the two
receptacle SuperSpeed signal pairs to a single USB Host Controller port
as function of the Type-C plug orientation.

**Type C connector - USB2 and SS *without* Switch receptacles**

These implement the USB2 signal pair and a Functional Switch by
connecting each receptacle SuperSpeed signal pair to a separate USB Host
Controller port.

.. Note:: See the USB Type-C Specification at https://www.usb.org/documents for more information.


**Example**

The following is an example of a port characteristics object implemented
for a USB host controller's root hub where:

-  Three Ports are implemented; Port 1 is not user visible/not
   connectable and Ports 2 and 3 are user visible and connectable.
-  Port 2 is located on the back panel
-  Port 3 has an integrated 2 port hub. Note that because this port
   hosts an integrated hub, it is therefore not sharable with another
   host controller (e.g. If the integrated hub is a USB2.0 hub, the port
   can never be shared with a USB1.1 companion controller).
-  The ports available through the embedded hub are located on the front
   panel and are adjacent to one another.


.. figure:: Images/ACPIdefined_Devices_and_DeviceSpecificObjects-5.png
   :name: usb-ports

   **USB ports**

.. Code-block::

   //
   // Root hub device for this host controller. 
   // This controller implements 3 root hub ports.
   //
   Device( RHUB) {
      Name( \_ADR, 0x00000000)         // Value of 0 is reserved for root HUB
      //
      // Root hub, port 1
      //
      Device( PRT1) {
         // Address object for port 1. This value must be 1.
         Name( \_ADR, 0x00000001)
         // USB port capabilities object. This object returns the system
         // specific USB port configuration information for port number 1
         // Because this port is not connectable it is assumed to be not visible.
         // Therefore a \_PLD descriptor is not required.
         Name( \_UPC, Package(){
            0x00,                      // Port is not connectable
            0xFF,                      // Connector type (N/A for non-visible ports)
            0x00000000,                // Reserved 0 - must be zero
            0x00000000})               // Reserved 1 - must be zero
      }                                // Device( PRT1)
      //
      // Root Hub, Port 2
      //
      Device( PRT2) {
         // Address object for port 2. This value must be 2
         Name(_ADR, 0x00000002)
         Name( \_UPC, Package(){
            0xFF,                      // Port is connectable
            0x00,                      // Connector type - Type 'A'
            0x00000000,                // Reserved 0 - must be zero
            0x00000000})               // Reserved 1 - must be zero
                                       // provide physical port location info
         Name( \_PLD, Package(1) {
            Buffer(0x14) {
               0x82,0x00,0x00,0x00,    // Revision 2, Ignore color
                                       // Color (ignored), width and height not
               0x00,0x00,0x00,0x00,    // required as this is a standard USB 'A' type
                                       // connector
               0x69,0x0c,0x00,0x00,    // User visible, Back panel, Vertical
                                       // Center, shape = vert. rectangle
               0x03,0x00,0x00,0x00,    // ejectable, requires OPSM eject assistance
               0xFF,0xFF,0xFF,0xFF})}  // Vert. and Horiz. Offsets not supplied
      }                                // Device( PRT2)
      //
      // Root Hub, Port 3
      //
      Device( PRT3) {                  // This device is the integrated USB hub.
                                       // Address object for port 3. This value must be 3
         Name(_ADR, 0x00000003)
         // Because this port is not connectable it is assumed to be not visible.
         // Therefore a \_PLD descriptor is not required.
         Name( \_UPC, Package(){
            0xFF,                      // Port is connectable
            0xFF,                      // Connector type (N/A for non-visible ports)
            0x00000000,                // Reserved 0 - must be zero
            0x00000000})               // Reserved 1 - must be zero
            //
            // Integrated hub, port 1
            //
            Device( PRT1) {
            // Address object for the port. Because the port is implemented on
            // integrated hub port #1, this value must be 1
            Name( \_ADR, 0x00000001)
            // USB port characteristics object. This object returns the system
            // specific USB port configuration information for integrated hub port
            // number 1
            Name( \_UPC, Package(){
               0xFF,                   // Port is connectable
               0x00,                   // Connector type - Type 'A'
               0x00000000,             // Reserved 0 - must be zero
               0x00000000})            // Reserved 1 - must be zero
                                       // provide physical port location info
            Name( \_PLD, Package(1) {
               Buffer(0x14) {
               0x82,0x00,0x00,0x00,,   // Revision 2, Ignore color
                                       // Color (ignored), width and height not
               0x00,0x00,0x00,0x00,    // required as this is a standard USB 'A' type
                                       // connector
               0xa1,0x10,0x00,0x00,    // User visible, front panel, Vertical
                                       // lower, horz. Left, shape = horz. rectangle
               0x03,0x00,0x00,0x00,    // ejectable, requires OPSM eject assistance
               0xFF,0xFF,0xFF,0xFF})}  // Vert. and Horiz. Offsets not supplied
            }                          // Device( PRT1)
            //
            // Integrated hub, port 2
            //
            Device( PRT2) {            // Address object for the port. Because the port
                                       // is implemented on integrated hub port #2,
                                       // this value must be 2
               Name( \_ADR, 0x00000002)
                                       // USB port characteristics object. This object 
                                       // returns the system-specific USB port configuration 
                                       // information for integrated hub port number 2
               Name( \_UPC, Package(){
                  0xFF,                // Port is connectable
                  0x00,                // Connector type - Type 'A'
                  0x00000000,          // Reserved 0 - must be zero
                  0x00000000})         // Reserved 1 - must be zero
               Name( \_PLD, Package(1) {
                  Buffer(0x14) {
                  0x82,0x00,0x00,0x00, // Revision 2, Ignore color
                                       // Color (ignored), width and height not
                  0x00,0x00,0x00,0x00, // required as this is a standard USB 'A' type
                                       // connector
                  0xa1,0x12,0x00,0x00, // User visible, front panel, Vertical
                                       // lower, horz. right, shape = horz. rectangle
                  0x03,0x00,0x00,0x00, // ejectable, requires OPSM eject assistance
                  0xFF,0xFF,0xFF,0xFF}) // Vert. and Horiz. Offsets not supplied
         }                             // Device( PRT2)
      }                                // Device( PRT3)
   }                                   // Device( RHUB)


.. _usb-2.0-host-controllers-and-_upc-and-_pld:

USB 2.0 Host Controllers and \_UPC and \_PLD
#############################################

Platforms implementing USB2.0 host controllers that consist of one or
more USB1.1 compliant companion controllers (e.g. UHCI or OHCI) must
implement a \_UPC and a \_PLD object for each port USB port that can be
routed between the EHCI host controller and its associated companion
controller. This is required because a USB Port Capabilities object
implemented for a port that is a child of an EHCI host controller may
not be available if the OSPM disables the parent host controller. For
example, if root port 1 on an EHCI host controller is routable to root
port 1 on its companion controller, then the namespace must provide a
\_UPC and a \_PLD object under each host controller's associated port 1
child object.

**Example**

.. Code-block-asl:: 

   Scope(\_SB) {
   ...
   Device(PCI0) {
   ...
                        // Host controller (EHCI)
   Device( USB0) {
                        // PCI device#/Function# for this HC. Encoded as specified in the ACPI
                        // specification
   Name(_ADR, 0xyyyyzzzz)
                        // Root hub device for this HC #1.
   Device(RHUB) {
   Name(_ADR, 0x00000000) // must be zero for USB root hub
                        // Root hub, port 1
   Device(PRT1) {

   Name(_ADR, 0x00000001)
                        // USB port configuration object. This object returns the system
                        // specific USB port configuration information for port number 1
                        // Must match the \_UPC declaration for USB1.RHUB.PRT1 as it is this
                        // host controller's companion
   Name( \_UPC, Package(){
      0xFF,             // Port is connectable
      0x00,             // Connector type - Type 'A'
      0x00000000,       // Reserved 0 - must be zero
      0x00000000})      // Reserved 1 - must be zero

                        // provide physical port location info for port 1
                        // Must match the \_UPC declaration for USB1.RHUB.PRT1 as it is this
                        // host controller's companion
      Name( \_PLD, Package(1) {
         Buffer(0x14) {
         0x82,0x00,0x00,0x00, // Revision 2, Ignore color
                        // Color (ignored), width and height not
         0x00,0x00,0x00,0x00, // required as this is a standard USB 'A'
                        // type connector

         0xa1,0x10,0x00,0x00, // User visible, front panel, Vertical
                        // lower, horz. Left, shape = horz. Rect.
         0x03,0x00,0x00,0x00, // ejectable, needs OPSM eject assistance
               0xFF,0xFF,0xFF,0xFF})} // Vert. and Horiz. Offsets not supplied

      }                 // Device( PRT1)
                        //
                        // Define other ports, control methods, etc
      ...
      ...
      }                 // Device( RHUB)
      }                 // Device( USB0)

                        // Companion Host controller (OHCI or UHCI)
      Device( USB1) {
                        // PCI device#/Function# for this HC. Encoded as specified in the ACPI
                        // specification
      Name(_ADR, 0xyyyyzzzz)
                        // Root hub device for this HC #1.
      Device(RHUB) {
      Name(_ADR, 0x00000000) // must be zero for USB root hub
                        // Root hub, port 1
      Device(PRT1) {
      Name(_ADR, 0x00000001)
                        // USB port configuration object. This object returns the system
                        // specific USB port configuration information for port number 1
                        // Must match the \_UPC declaration for USB0.RHUB.PRT1 as this host
                        // controller is a companion to the EHCI host controller
                        // provide physical port location info for port 1
      Name( \_UPC, Package(){
      0xFF,             // Port is connectable
      0x00,             // Connector type - Type 'A'
      0x00000000,       // Reserved 0 - must be zero
      0x00000000})      // Reserved 1 - must be zero

                        // Must match the \_PLD declaration for USB0.RHUB.PRT1 as this host
                        // controller is a companion to the EHCI host controller
      Name( \_PLD, Package(1) {
         Buffer( 0x14) {
         0x82,0x00,0x00,0x00, // Revision 2, Ignore color
                        // Color (ignored), width and height not
         0x00,0x00,0x00,0x00, // required as this is a standard USB 'A'
                        // type connector

         0xa1,0x10,0x00,0x00, // User visible, front panel, Vertical
                        // lower, horz. Left, shape = horz. Rect.
         0x03,0x00,0x00,0x00, // ejectable, requires OPSM eject assistance
               0xFF,0xFF,0xFF,0xFF})} // Vert. and Horiz. Offsets not supplied
      }                 // Device( PRT1)
                        //
                        // Define other ports, control methods, etc
      ...
      ...
      }                // Device( RHUB)
      }                // Device( USB1)
      }                // Device( PCI0)
      }                // Scope( \_\SB)
