.. _ata-controller-devices:

ATA Controller Devices
--------------------------------

There are two types of ATA Controllers: IDE controllers (also known as
ATA controllers) and Serial ATA (SATA) controllers. IDE controllers are
those using the traditional IDE programming interface, and may support
Parallel ATA (P-ATA) or SATA connections. SATA controllers may be
designed to operate in emulation mode only, native mode only, or they
may be designed to support both native and non-native SATA modes.
Regardless of the mode supported, SATA controllers are designed to work
solely with drives supporting the Serial ATA physical interface. As
described below, SATA controllers are treated similarly but not
identically to traditional IDE controllers.

Platforms that contain controllers that support native and non-native
SATA modes must take steps to ensure the proper objects are placed in
the namespace for the mode in which they are operating.

.. list-table:: **ATA Specific Objects**
   :name: ata-specific-objects
   :widths: auto

   *
     - **Object**
     - **Description**
     - **Controller Type**
   *
     - \_GTF
     - Optional object that returns the ATA task file needed to re-initialize the drive to boot up defaults.
     - Both
   *
     - \_GTM
     - Optional object that returns the IDE controller timing information.
     - IDE-only
   *
     - \_STM
     - Optional control method that sets the IDE controller's transfer timing settings.
     - IDE-only
   *
     - \_SDD
     - Optional control method that informs the platform of the type of device attached to a port.
     - SATA-only


.. _objects-for-both-ata-and-sata-controllers:

Objects for Both ATA and SATA Controllers
###########################################

.. _gtf-get-task-file:

\_GTF (Get Task File)
$$$$$$$$$$$$$$$$$$$$$$$

This optional object returns a buffer containing the ATA commands used
to restore the drive to boot up defaults (that is, the state of the
drive after POST). The returned buffer is an array with each element in
the array consisting of seven 8-bit register values (56 bits)
corresponding to ATA task registers 1F1 thru 1F7. Each entry in the
array defines a command to the drive.

**Arguments:**

None

**Return Value:**

A Buffer containing a byte stream of ATA commands for the drive

This object may appear under SATA port device objects or under IDE
channel objects.

ATA task file array definition:

  * Seven register values for command 1

    - Reg values: (1F1, 1F2, 1F3, 1F4, 1F5, 1F6, 1F7)

  * Seven register values for command 2

    - Reg values: (1F1, 1F2, 1F3, 1F4, 1F5, 1F6, 1F7)

  * Seven register values for command 3

    - Reg values: (1F1, 1F2, 1F3, 1F4, 1F5, 1F6, 1F7)

  * Etc.


After powering up the drive, OSPM will send these commands to the drive,
in the order specified. On SATA HBAs, OSPM evaluates \_SDD before
evaluating \_GTF. The IDE driver may modify some of the feature commands
or append its own to better tune the drive for OSPM features before
sending the commands to the drive.

This Control Method is listed under each drive device object. OSPM must
evaluate the \_STM object or the \_SDD object before evaluating the
\_GTF object.

Example of the return from \_GTF:

.. Code-block::

   Method(_GTF, 0x0, NotSerialized)
   {
      Return(GTF0)
   }
   Name(GTF0, Buffer(0x1c)
   {
      0x03, 0x00, 0x00, 0x00, 0x00, 0xa0, 0xef, 0x03, 0x00, 0x00, 0x00, 0x00,
      0xa0, 0xef, 0x00, 0x10, 0x00, 0x00, 0x00, 0xa0, 0xc6, 0x00, 0x00, 0x00,
      0x00, 0x00, 0xa0, 0x91
   }


.. _ide-controller-device:

IDE Controller Device
######################

Most device drivers can save and restore the registers of their device.
For IDE controllers and drives, this is not true because there are
several drive settings for which ATA does not provide mechanisms to
read. Further, there is no industry standard for setting timing
information for IDE controllers. Because of this, ACPI interface
mechanisms are necessary to provide the operating system information
about the current settings for the drive and channel, and for setting
the timing for the channel.

OSPM and the IDE driver will follow these steps when powering off the
IDE subsystem:

1. The IDE driver will call the \_GTM control method to get the current
   transfer timing settings for the IDE channel. This includes
   information about DMA and PIO modes.
#. The IDE driver will call the standard OS services to power down the
   drives and channel.
#. As a result, OSPM will execute the appropriate \_PS3 methods and turn
   off unneeded power resources.

To power on the IDE subsystem, OSPM and the IDE driver will follow these
steps:

1. The IDE driver will call the standard OS services to turn on the
   drives and channel.
#. As a result, OSPM will execute the appropriate \_PS0 methods and turn
   on required power resources.
#. The IDE driver will call the \_STM control method passing in transfer
   timing settings for the channel, as well as the ATA drive ID block
   for each drive on the channel. The \_STM control method will
   configure the IDE channel based on this information.
#. For each drive on the IDE channel, the IDE driver will run the \_GTF
   to determine the ATA commands required to reinitialize each drive to
   boot up defaults.
#. The IDE driver will finish initializing the drives by sending these
   ATA commands to the drives, possibly modifying or adding commands to
   suit the features supported by the operating system.

The following shows the namespace for these objects:

.. Code-block::

   \_SB                                                  // System bus
      PCI0                                               // PCI bus
         IDE1                                            // First IDE channel
            _ADR                                         // Indicates address of the channel on the PCI bus
            _GTM                                         // Control method to get current IDE channel settings
            _STM                                         // Control method to set current IDE channel settings
            _PR0                                         // Power resources needed for D0 power state
            DRV1                                         // Drive 0
               _ADR                                      // Indicates address of master IDE device
               _GTF                                      // Control method to get task file
            DRV2                                         // Drive 1
               _ADR                                      // Indicates address of slave IDE device
               _GTF                                      // Control method to get task file
         IDE2                                            // Second IDE channel
            _ADR                                         // Indicates address of the channel on the PCI bus
            _GTM                                         // Control method to get current IDE channel settings
            _STM                                         // Control method to set current IDE channel settings
            _PR0                                         // Power resources needed for D0 power state
            DRV1                                         // Drive 0
               _ADR                                      // Indicates address of master IDE device
               _GTF                                      // Control method to get task file
            DRV2                                         // Drive 1
               _ADR                                      // Indicates address of slave IDE device
               _GTF                                      // Control method to get task file


The sequential order of operations is as follows:

**Powering down**

-  Call \_GTM.
-  Power down drive (calls \_PS3 method and turns off power planes).

**Powering up**

-  Power up drive (calls \_PS0 method if present and turns on power planes).
-  Call \_STM passing info from \_GTM (possibly modified), with ID data from each drive.
-  Initialize the channel.
-  May modify the results of \_GTF.
-  For each drive:

   –  Call \_GTF.
   
   –  Execute task file (possibly modified).


.. _ide-controller-specific-objects:

IDE Controller-specific Objects
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

.. _gtm-get-timing-mode:

\_GTM (Get Timing Mode)
%%%%%%%%%%%%%%%%%%%%%%%%

This Control Method exists under each channel device object and returns
the current settings for the IDE channel.

**Arguments:**

   None

**Return Value:**

   A Buffer containing the current IDE channel timing information block as
   described in the :ref:`gtm-method-result-codes` table below.

\_GTM returns a buffer with the following format

.. Code-block::

   Buffer (){
      PIO Speed 0                                     //DWORD
      DMA Speed 0                                     //DWORD
      PIO Speed 1                                     //DWORD
      DMA Speed 1                                     //DWORD
      Flags                                           //DWORD
   }


.. list-table:: **GTM Method Result Codes**
   :name: gtm-method-result-codes
   :widths: 10 10 80

   *
     - **Field**
     - **Format**
     - **Description**
   *
     - PIO Speed 0
     - DWORD
     - The PIO bus-cycle timing for drive 0 in nanoseconds. 0xFFFFFFFF indicates that this mode is not supported by the channel. If the chipset cannot set timing parameters independently for each drive, this field represents the timing for both drives.
   *
     - DMA Speed 0
     - DWORD
     - The DMA bus-cycle for drive 0 timing in nanoseconds. If bit 0 of the Flags register is set, this DMA timing is for UltraDMA mode, otherwise the timing is for multi-word DMA mode. 0xFFFFFFFF indicates that this mode is not supported by the channel. If the chipset cannot set timing parameters independently for each drive, this field represents the timing for both drives.
   *
     - PIO Speed 1
     - DWORD
     - The PIO bus-cycle timing for drive 1 in nanoseconds. 0xFFFFFFFF indicates that this mode is not supported by the channel. If the chipset cannot set timing parameters independently for each drive, this field must be 0xFFFFFFFF.
   *
     - DMA Speed 1
     - DWORD
     - The DMA bus-cycle timing for drive 1 in nanoseconds. If bit 0 of the Flags register is set, this DMA timing is for UltraDMA mode, otherwise the timing is for multi-word DMA mode. 0xFFFFFFFF indicates that this mode is not supported by the channel. If the chipset cannot set timing parameters independently for each drive, this field must be 0xFFFFFFFF.
   *
     - Flags
     - DWORD
     - Mode flags Bit [0]: 1 indicates using UltraDMA on drive 0 Bit [1]: 1 indicates IOChannelReady is used on drive 0  Bit [2]: 1 indicates using UltraDMA on drive 1 Bit [3]: 1 indicates IOChannelReady is used on drive 1  Bit [4]: 1 indicates chipset can set timing independently for each drive  Bits [31:5]: reserved (must be 0)


.. _stm-set-timing-mode:

\_STM (Set Timing Mode)
%%%%%%%%%%%%%%%%%%%%%%%%%

This Control Method sets the IDE channel's transfer timings to the
setting requested. The AML code is required to convert and set the
nanoseconds timing to the appropriate transfer mode settings for the IDE
controller. \_STM may also make adjustments so that \_GTF control
methods return the correct commands for the current channel settings.

This control method takes three arguments: Channel timing information
(as described in Table 9-6), and the ATA drive ID block for each drive
on the channel. The channel timing information is not guaranteed to be
the same values as returned by \_GTM; the OS may tune these values as
needed.

**Arguments:(3)**

   Arg0 - A Buffer containing a channel timing information block (described
   in Table 9-6)

   Arg1 - A Buffer containing the ATA drive ID block for channel 0

   Arg2 - A Buffer containing the ATA drive ID block for channel 1

**Return Value:**

   None

The ATA drive ID block is the raw data returned by the Identify Drive
ATA command, which has the command code "0ECh." The \_STM control method
is responsible for correcting for drives that misreport their timing
information.


.. _serial-ata-sata-controller-device:

Serial ATA (SATA) Controller Device
######################################

.. _definitions:

Definitions
$$$$$$$$$$$$$

.. glossary::

   HBA 
         Host Bus Adapter

   Native SATA aware
         Refers to system software (platform firmware, option
         ROM, operating system, etc) that comprehends a particular SATA HBA
         implementation and understands its programming interface and power
         management behavior.

   Non-native SATA aware 
      Refers to system software (platform firmware,
      option ROM, operating system, etc) that does not comprehend a particular
      SATA HBA implementation and does not understand its programming
      interface or power management behavior. Typically, non-native SATA aware
      software will use a SATA HBA's emulation interface (e.g. task file
      registers) to control the HBA and access its devices.

   Emulation mode 
      Optional mode supported by a SATA HBA. Allows non-native
      SATA aware software to access SATA devices via traditional task file
      registers.

   Native mode 
      Optional mode supported by a SATA HBA. Allows native SATA
      aware software to access SATA devices via registers that are specific to
      the HBA.

   Hybrid Device 
      Refers to a SATA HBA that implements both an emulation and
      a native programming interface.

.. _sata-controller-device-overview:

Overview
$$$$$$$$$

A SATA HBA differs from an IDE controller in a number of ways. First, it
can save its complete device context. Second, it replaces IDE channels,
which may support up to 2 attached devices, with ports, which support
only a single attached device, unless a port multiplier is present. See
the SATA spec at "Links to ACPI-Related Documents" (
*http://uefi.org/acpi* ) under the heading "SATA Specification"for more
information. Finally, SATA does not require timing information from the
platform, allowing a simplification in how SATA controllers are
represented in ACPI. (_GTM and \_STM are replaced by the simpler \_SDD
method.)

All ports, even those attached off a port multiplier, are represented as
children directly under the SATA controller device. This is practical
because the SATA specification does not allow a port multiplier to be
attached to a port multiplier. Each port's \_ADR indicates to which root
port they are connected, as well as the port multiplier location, if
applicable. (See *ADR Object Address Encodings  for \_ADR format*.]

.. TODO: Reference above is Table 6-190

Since this specification only covers the configuration of motherboard
devices, it is also the case that the control methods defined in this
section cannot be used to send taskfiles to devices attached via either
an add-in SATA HBA, or attached via a motherboard SATA HBA, if used with
a port multiplier that is not also on the motherboard.

The following shows an example SATA namespace:

.. Code-block::

   \_SB - System bus
      PCI0 - PCI bus
         SATA - SATA Controller device
            ADR - Indicates address of the controller on the PCI bus
            PR0 - Power resources needed for D0 power state
            PRT0 - Port 0 device
               _ADR - Indicates physical port and port multiplier topology
               _SDD - Identify information for drive attached to this port
               _GTF - Control method to get task file
            PRTn - Port n device
               _ADR - Indicates physical port and port multiplier topology
               _SDD - Identify information for drive attached to this port
               _GTF - Control method to get task file


.. _sata-controller-specific-control-methods:

SATA controller-specific control methods
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

In order to ensure proper interaction between OSPM, the firmware, and
devices attached to the SATA controller, it is a requirement that OSPM
execute the \_SDD and \_GTF control methods when certain events occur.
OSPM's response to events must be as follows:

**COMRESET, Initial OS load, device insertion, HBA D3 to D0 transition, asynchronous loss of signal:**

   1. OSPM sends IDENTIFY DEVICE or IDENTIFY PACKET DEVICE command to the
      attached device.
   #. OS executes \_SDD. \_SDD control method requires 1 argument that
      consists of the data block received from an attached device as a
      result of a host issued IDENTIFY DEVICE or IDENTIFY PACKET DEVICE
      command.
   #. After the \_SDD method completes, the OS executes the \_GTF method.
      Using the task file information provided by \_GTF, the OS then sends
      the \_GTF taskfiles to the attached device.

**Device removal and HBA D0 to D3 transition:**

   1. No OSPM action required.


.. _sdd-set-device-data:

\_SDD (Set Device Data)
%%%%%%%%%%%%%%%%%%%%%%%%

This optional object is a control method that conveys to the platform
the type of device connected to the port. The \_SDD object may exist
under a SATA port device object. The platform typically uses the
information conveyed by the \_SDD object to construct the values
returned by the \_GTF object.

OSPM conveys to the platform the ATA drive ID block, which is the raw
data returned by the Identify (Packet) Device, ATA command (command code
"0ech."). Please see the ATA/ATAPI-6 specification for more details.

**Arguments:(1)**

   Arg0 - A Buffer containing an ATA drive identify block, contents
   described by the ATA specification

**Return Value:**

   None
