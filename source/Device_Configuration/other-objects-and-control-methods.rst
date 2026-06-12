.. highlight:: none

.. _other-objects-and-control-methods:

Other Objects and Control Methods
-------------------------------------------

.. list-table:: **Other Objects and Methods**
   :name: other-objects-and-methods
   :class: longtable
   :widths: 15 85

   *
     - Object
     - Description
   *
     - \_BBN
     - PCI bus number set up by the platform boot firmware.
   *
     - \_BDN
     - Correlates a docking station between ACPI and legacy interfaces.
   *
     - \_DCK
     - Indicates that the device is a docking station.
   *
     - \_DEP
     - Indicates device objects that OSPM should assign a higher priority in start ordering due to future operation region accesses.
   *
     - \_FIT
     - Object that evaluates to a buffer of NFIT Structures.
   *
     - \_GLK
     - Indicates the Global Lock must be acquired when accessing a device.
   *
     - \_INI
     - Device initialization method that is run shortly after ACPI has been enabled.
   *
     - \_LSI
     - Label Storage Information - Returns information about the Label Storage Area associated with the NVDIMM object, including its size.
   *
     - \_LSR
     - Label Storage Read - Returns label data from the Label Storage Area of the NVDIMM object.
   *
     - \_LSW
     - Label Storage Write - Writes label data in to the Label Storage Area of the NVDIMM object.
   *
     - \_REG
     - Notifies AML code of a change in the availability of an operation region.
   *
     - \_SEG
     - Indicates a bus segment location.
	 

.. _ini-init:

\_INI (Init)
##############

\_INI is a device initialization object that performs device specific
initialization. This control method is located under a device object and
is run only when OSPM loads a description table. There are restrictions
related to when this method is called and governing writing code for
this method. The \_INI method must only access Operation Regions that
have been indicated to available as defined by the \_REG method. The
\_REG method is described in :ref:`reg-region`.
This control method is run before \_ADR, \_CID, \_HID, \_SUN, and \_UID
are run.

**Arguments:**

   None

**Return Value:**

   None

Before evaluating the \_INI object, OSPM evaluates the \_STA object for
the device. If the \_STA object does not exist for the device, the
device is assumed to be both present and functional. If the \_STA method
indicates that the device is present, OSPM will evaluate the \_INI for
the device (if the \_INI method exists) and will examine each of the
children of the device for \_INI methods. If the \_STA method indicates
that the device is not present and is not functional, OSPM will not run
the \_INI and will not examine the children of the device for \_INI
methods. If the \_STA object evaluation indicates that the device is not
present but is functional, OSPM will not evaluate the \_INI object, but
will examine each of the children of the device for \_INI objects (see
the description of \_STA for the explanation of this special case.) If
the device becomes present after the table has already been loaded, OSPM
will not evaluate the \_INI method, nor examine the children for \_INI
methods.

The OSPM performed \_INI object actions based upon the \_STA Present and
Functional bits are summarized in the table below.

.. list-table:: **OSPM \_INI Object Actions**
   :name: ospm-ini-object-actions
   :widths: 25 25 50

   *
     - **\_STA Present Bit**
     - **\_STA Functional Bit**
     - **Actions**
   *
     - 0
     - 0
     - Do not run \_INI, do not examine device children
   *
     - 0
     - 1
     - Do not run \_INI, examine device children
   *
     - 1
     - 0
     - Run \_INI, examine device children
   *
     - 1
     - 1
     - Run \_INI, examine device children

The \_INI control method is generally used to switch devices out of a
legacy operating mode. For example, platform boot firmware often
configures CardBus controllers in a legacy mode to support legacy
operating systems. Before enumerating the device with an ACPI operating
system, the CardBus controllers must be initialized to CardBus mode. For
such systems, the vendor can include an \_INI control method under the
CardBus controller to switch the device into CardBus mode.

In addition to device initialization, OSPM unconditionally evaluates an
\_INI object under the \\_SB namespace, if present, at the beginning of
namespace initialization.

.. _dck-dock:

\_DCK (Dock)
#############

This control method is located in the device object that represents the
docking station (that is, the device object with all the \_EJx control
methods for the docking station). The presence of \_DCK indicates to the
OS that the device is really a docking station.

\_DCK also controls the isolation logic on the docking connector. This
allows an OS to prepare for docking before the bus is activated and
devices appear on the bus.

**Arguments: (1)**

   Arg0 - An **Integer** containing a docking action code

      0 - Undock (isolate from connector)

      1 - Dock (remove isolation from connector)

**Return Value:**

   An Integer containing the docking status code

      1 - Successful

      0 - Failed

.. NOTE:: When \_DCK is called with 0, OSPM will ignore the return value. The \_STA object that follows the \_EJx control method will notify whether or not the portable has been ejected.


.. _bdn-bios-dock-name:

\_BDN (BIOS Dock Name)
########################

\_BDN is used to correlate a docking station reported via ACPI and the
same docking station reported via legacy interfaces. It is primarily
used for upgrading over non-ACPI environments.

**Arguments:**

   None

**Return Value:**

   An **Integer** that contains the EISA Dock ID

   \_BDN must appear under a device object that represents the dock, that
   is, the device object with \_Ejx methods. This object must return a
   DWORD that is the EISA-packed DockID returned by the Plug and Play BIOS
   Function 5 (Get Docking Station Identifier) for a dock.

.. NOTE:: If the machine does not support PNPBIOS, this object is not required.


.. _reg-region:

\_REG (Region)
################

The OS runs \_REG control methods to inform AML code of a change in the
availability of an operation region. When an operation region handler is
unavailable, AML cannot access data fields in that region. (Operation
region writes will be ignored and reads will return indeterminate data.)

**Arguments: (2)**

   Arg0 – An Integer containing the Operation Region address space ID and optional supplementary qualifier (See :numref:`access-to-operation-regions` and :numref:`operation-region-address-space-identifiers`.)

   Arg1 - An Integer containing the handler connection code::

      0 – disconnect the handler
      1 – connect the handler

**Return Value:**

   None

Except for the cases shown below, control methods must assume all
operation regions are inaccessible until the \_REG(RegionSpace, 1)
method is executed, where RegionSpace is the address space ID, or the
address space ID with an additional qualifier, depending on the
operation region. For more information on which operation regions have
address space qualifiers, see :ref:`access-to-operation-regions`. Once \_REG has
been executed for a particular operation region, indicating that the
operation region handler is ready, a control method can access fields in
the operation region. Conversely, control methods must not access fields
in operation regions when \_REG method execution has not indicated that
the operation region handler is ready.

For example, until the Embedded Controller driver is ready, the control
methods cannot access the Embedded Controller. Once OSPM has run
\_REG(EmbeddedControl, 1), the control methods can then access operation
regions in Embedded Controller address space. Furthermore, if OSPM
executes \_REG(EmbeddedControl, 0), control methods must stop accessing
operation regions in the Embedded Controller address space.

The exceptions for the above rule are:

   1. OSPM must guarantee that the following operation regions are always accessible:
      StepNumList-1 OSPM must guarantee that the following operation regions are always accessible:

      -  PCI_Config operation regions on a PCI root bus containing a \_BBN
         object.
      -  SystemIO operation regions.
      -  SystemMemory operation regions when accessing memory returned by the :ref:`system-address-map-interfaces`.


   .. Note:: Since the region types above are permanently available, no \_REG
      methods are required, nor will OSPM evaluate any \_REG methods that
      appear in the same scope as the operation region declaration(s) of these types.


   2. OSPM must make Embedded Controller operation regions, accessed via
      the Embedded Controllers described in ECDT, available before
      executing any control method. These operation regions may become
      inaccessible after OSPM runs \_REG(EmbeddedControl, 0).

Place \_REG in the same scope as operation region declarations. The OS
will run the \_REG in a given scope when the operation regions declared
in that scope are available for use.

**Example:**

.. Code-block::

      Scope(\_SB.PCI0) {
         OperationRegion(OPR1, PCI_Config, ...)
         Method(_REG, 2) {...}        // OSPM executes this when PCIO operation region handler
                                      // status changes
         Device(PCI1) {
            Method(2) {...}
            Device(ETH0) {
               OperationRegion(OPR2, PCI_Config, ...)
               Method(_REG,2) {...}
            }
         }
            Device(EC0) {
               Name(_HID, EISAID("PNP0C09"))
               OperationRegion(OPR4, EmbeddedControl, ...)
               Method(_REG, 2) {...}  // OSPM executes this when EC operation region
                                      // handler status changes
            }
         }
      }

 
When the PCI0 operation region handler is ready, OSPM will run the \_REG
method declared in PCI0 scope to indicate that PCI Config space
operation region access is available within the PCI0 scope (in other
words, OPR1 access is allowed). Finally, when the Embedded Controller
operation region handler is ready, OSPM will run the \_REG method in the
EC0 scope to indicate that EC space operation region access is available
within the EC0 scope (in other words, OPR4 access is allowed). It should
be noted that PCI Config Space Operation Regions are ready as soon the
host controller or bridge controller has been programmed with a bus
number. PCI1's \_REG method would not be run until the PCI-PCI bridge
has been properly configured. At the same time, the OS will also run
ETH0's \_REG method since its PCI Config Space would be also available.
The OS will again run ETH0's \_REG method when the ETH0 device is
started. Also, when the host controller or bridge controller is turned
off or disabled, PCI Config Space Operation Regions for child devices
are no longer available. As such, ETH0's \_REG method will be run when
it is turned off and will again be run when PCI1 is turned off.

.. NOTE:: The OS only runs \_REG methods that appear in the same scope as
   operation region declarations that use the operation region type that
   has just been made available. For example, \_REG in the EC device
   would not be run when the PCI bus driver is loaded since the
   operation regions declared under EC do not use any of the operation
   region types made available by the PCI driver (namely, config space,
   I/O, and memory).


.. _bbn-base-bus-number:

\_BBN (Base Bus Number)
########################

For multi-root PCI platforms, the \_BBN object evaluates to the PCI bus
number that the platform boot firmware assigns. This is needed to access
a PCI_Config operation region for the specific bus. The \_BBN object is
located under a PCI host bridge and must be unique for every host bridge
within a segment since it is the PCI bus number.

**Arguments:**

   None

**Return Value:**

   An Integer that contains the PCI bus number. The lower 8 bits of \_BBN
   returned integer is the PCI Base Bus number. Other bits are reserved.


.. _seg-segment:

\_SEG (Segment)
################

The optional \_SEG object is located under a PCI host bridge and
evaluates to an integer that describes the PCI Segment Group (see PCI
Firmware Specification v3.0). If \_SEG does not exist, OSPM assumes that
all PCI bus segments are in PCI Segment Group 0.

**Arguments:**

   None

**Return Value:**

PCI Segment Group is purely a software concept managed by system
firmware and used by OSPM. It is a logical collection of PCI buses (or
bus segments). There is no tie to any physical entities. It is a way to
logically group the PCI bus segments and PCI Express Hierarchies. \_SEG
is a level higher than \_BBN.

PCI Segment Group supports more than 256 buses in a system by allowing
the reuse of the PCI bus numbers. Within each PCI Segment Group, the bus
numbers for the PCI buses must be unique. PCI buses in different PCI
Segment Group are permitted to have the same bus number.

A PCI Segment Group contains one or more PCI host bridges.

The lower 16 bits of \_SEG returned integer is the PCI Segment Group
number. Other bits are reserved.

**Example:**

.. Code-block::

   Device(ND0) {           // this is a node 0
      Name(_HID, "ACPI0004")
                           // Returns the "Current Resources"
      Name(_CRS,
         ResourceTemplate() {
            ...
         }
    )
    Device(PCI0) {
         Name(_HID, EISAID("PNP0A03"))
         Name(_ADR, 0x00000000)
         Name(_SEG, 0)     // The buses below the host bridge belong to PCI segment 0
            ...
         Name(_BBN, 0)
         ...
     }
     Device(PCI1) {
         ...
         Name(_SEG, 0)     // The buses below the host bridge belong to PCI segment 0
         ...
         Name(_BBN, 16)
         ...
      }
      ...
    }
    Device(ND1) { // this is a node 1
      Name(_HID, "ACPI0004")
                           // Returns the "Current Resources"
      Name(_CRS,
         ResourceTemplate() {
            ...
         }
      )
     Device(PCI0) {
      Name(_HID, EISAID("PNP0A03"))
      Name(_ADR, 0x00000000)
      Name(_SEG, 1)        // The buses below the host bridge belong to PCI segment 1
         ...
      Name(_BBN, 0)
      ...
   }
   Device(PCI1) {
      ...
      Name(_SEG, 1)        // The buses below the host bridge belong to PCI segment 1
      ...
      Name(_BBN, 16)
      ...
     }
   }


.. _glk-global-lock:

\_GLK (Global Lock)
#####################

This optional named object is located within the scope of a device
object. This object returns a value that indicates to any entity that
accesses this device (in other words, OSPM or any device driver) whether
the Global Lock must be acquired when accessing the device. OS-based
device accesses must be performed while in acquisition of the Global
Lock when potentially contentious accesses to device resources are
performed by non-OS code, such as System Management Mode (SMM)-based
code in Intel architecture-based systems.

.. NOTE:: Default behavior: if \_GLK is not present within the scope of a given
      device, then the Global Lock is not required for that device.

**Arguments:**

   None

**Return Value:**

   An **Integer** that contains the Global Lock requirement code::

      0 - The Global Lock is not required for this device
      1 - The Global lock is required for this device

An example of device resource contention is a device driver for an
SMBus-based device contending with SMM-based code for access to the
Embedded Controller, SMB-HC, and SMBus target device. In this case, the
device driver must acquire and release the Global Lock when accessing
the device to avoid resource contention with SMM-based code that
accesses any of the listed resources.


.. _dep-operation-region-dependencies:

\_DEP (Operation Region Dependencies)
######################################

\_DEP evaluates to a package and designates device objects that OSPM
should assign a higher priority in start ordering due to future
operation region accesses.

To increase the likelihood that an SPB operation region handler is
available when needed, OSPM needs to know in advance which methods will
access it -- \_DEP provides OSPM with this information. While the \_DEP
keyword may be used to determine start ordering, only the \_REG method
(:ref:`reg-region`) callbacks can be relied upon to determine whether a
region is accessible at a given point in time.

**Arguments:**

   None.

**Return Value:**

   A variable-length **Package** containing object references.


**Example:**

.. Code-block::

   Device(\_SB.TC3) {
      ...
      OperationRegion(OPRG,
         GenericSerialBus,
         0x00,
         0x100)
      ...
   }
   Device(\_SB.TP1) {
      ...
      Name (_DEP, Package() {\_SB.TC3})
      ...
   }


.. _fit-firmware-interface-table:

\_FIT (Firmware Interface Table)
#################################

This method evaluates to a buffer returning data in the format of a
series of NFIT Structures (See :ref:`nvdimm-firmware-interface-table-nfit`). This method may
appear under the NVDIMM root device (see :ref:`nvdimm-root-device`).
The \_FIT method, when present, is always evaluated by OSPM.

\_FIT returns all the entries in the NFIT.

The NFIT Update Notification notification value for the NVDIMM root
device (see :ref:`nvdimm-root-device-notification-values`) notifies OSPM
that it needs to re-evaluate the \_FIT method.

.. NOTE:: NFIT is an ACPI table enumerated at OS boot. In case of hot plug of
   NVDIMMs, the corresponding NFIT structures will not be present in
   NFIT. \_FIT method is also used to provide these structures
   dynamically during hot plug.

**Arguments:**

   None

**Return Value:**

   A Buffer containing a list of NFIT Structures

**Example ASL for \_FIT usage:**

.. Code-block::

   Scope (\_SB) {
      Device (NVDR) {
         Name(_HID, "ACPI0012")
         OperationRegion (OPRN, SystemMemory,
            Offset in system memory of NFIT Structures, Length in bytes)
         Field (OPRN, ByteAcc, NoLock, Preserve) {
            FITD, Length in bits
         }
         Method (_FIT, 0) {
            Return (FITD)
         }
         ...
      }                                  // end NVDR
      ...   
   }                                     // end scope \\_SB

 
.. _nvdimm-label-methods:

NVDIMM Label Methods
#####################

The following table outlines the NVDIMM Label methods that are attached
to the NVDIMM object.

.. list-table:: **NVDIMM Label Methods**
   :name: nvdimm-label-methods-table
   :widths: 15 85

   *
     - Object
     - Description
   *
     - \_LSI
     - Label Storage Information - Returns information about the Label Storage Area associated with the NVDIMM object, including its size.
   *
     - \_LSR
     - Label Storage Read - Returns label data from the Label Storage Area of the NVDIMM object.
   *
     - \_LSW
     - Label Storage Write - Writes label data in to the Label Storage Area of the NVDIMM object.


.. _lsi-label-storage-information:

\_LSI (Label Storage Information)
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

This optional object returns information about the Label Storage Area
for the requested device.

**Arguments:**

   None.

**Return Value:**

   A **Package** containing the Label Storage Area information as described
   below

**Return Value Information:**

\_LSI returns a package in the format below:

.. Code-block::

   Package {
      Status // Integer (DWORD)
      SizeOfLabelStorageArea // Integer (DWORD)
      MaxTransferLength // Integer (DWORD)
   }


.. list-table:: **\_LSI Return Package Values**
   :name: lsi-return-package-values
   :class: longtable
   :widths: 15 15 70

   *
     - Field
     - Format
     - Description
   *
     - Status
     - Integer (DWORD)
     - | Indicates the status of the \_LSI request. 
       | 0x00000000 - Success - Returned package is valid 
       | 0x00000001 - Failure - The rest of the returned package is not valid
   *
     - SizeOfLabelStorageAre a
     - Integer (DWORD)
     - Size of the Label Storage Area in bytes
   *
     - MaxTransferLength
     - Integer (DWORD)
     - | Maximum amount of data in bytes supported by a single call to the \_LSR and \_LSW methods. This is the minimum of the platform supported transfer size and the transfer size supported by the NVDIMM.
       | 0x00000000 - the NVDIMM does not support label storage.  
       | A non-zero value - the NVDIMM supports label storage.


.. _lsr-label-storage-read:

\_LSR (Label Storage Read)
$$$$$$$$$$$$$$$$$$$$$$$$$$$$

This optional object returns label data from the Label Storage Area
starting at the specified offset.

**Arguments:**

   Arg0 - Offset (Integer(DWORD) the byte offset in the Label Storage Area to start reading from
   Arg1 - TransferLength (Integer(DWORD) the number of bytes to transfer from the Label Storage Area. A TransferLength of 0 reads no data. 

**Return Value:**

   A Package containing label data from the Label Storage Area as described below

**Return Value Information:**

\_LSR returns a package in the format below:

.. Code-block::

   Package {
      Status       // Integer (DWORD)
      LabelData    // Buffer
   }


.. list-table:: **\_LSR Return Package Values**
   :name: lsr-return-package-values
   :class: longtable
   :widths: 12 13 75

   *
     - Field
     - Format
     - Description
   *
     - Status
     - Integer (DWORD)
     - | Indicates the status of the \_LSR request:
       | 0x00000000 - Success 
       | 0x00000001 - Failure 
       | 0x00000002 - Invalid Input Parameters 
       |   - Offset > SizeOfLabelStorageArea reported with \_LSI 
       |   - Offset + TransferLength > SizeOfLabelStorageArea reported with \_LSI 
       |   - TransferLength > MaxTransferLength reported with \_LSI 
       | 0x00000003 - Label Storage Area is locked and cannot be accessed 
       | 0x00000004 - HW failure prevented data from being read 
       | Note: Any other non-zero values reflect a failure.
   *
     - LabelData
     - Buffer
     - Contains the returned label storage data. The size of the output is equal to TransferLength if Status is Success; otherwise, the contents of the output buffer shall be 0. The format of the Label Storage Area data is defined in UEFI.

.. _lsw-label-storage-write:

\_LSW (Label Storage Write)
$$$$$$$$$$$$$$$$$$$$$$$$$$$$

This optional object writes label data to the Label Storage Area
starting at the specified offset.

**Arguments**:

   -  Arg0 - Offset (Integer(DWORD) the byte offset in the Label Storage Area to which the Label Data is to be written to the target NVDIMM
   -  Arg1 - TransferLength (Integer(DWORD) the number of bytes to transfer to the Label Storage Area. A TransferLength of 0 writes no data.
   -  Arg2 - LabelData (Buffer) the label data to write in to the Label Storage Area. The size of the LabelData is as indicated by   TransferLength field above. The format of the Label Storage Area data is defined in UEFI.

**Return Value**:

An Integer (DWORD) containing the status of the \_LSW as follows:

- 0x00000000 - Success
- 0x00000001 - Failure
- 0x00000002 - Invalid Input Parameters: 

  - Offset > SizeOfLabelStorageArea reported with \_LSI
  - Offset + TransferLength > SizeOfLabelStorageArea reported with \_LSI
  - TransferLength > MaxTransferLength reported with \_LSI

- 0x00000003 - Label Storage Area is locked and cannot be accessed
- 0x00000004 - HW failure prevented data from being written

Note: Any other non-zero values indicate a failure. 

