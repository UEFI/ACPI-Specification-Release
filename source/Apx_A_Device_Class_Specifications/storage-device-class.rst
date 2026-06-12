.. sectnum:: 
   :prefix: A-
   :start: 11

.. _storage-device-class:

Storage Device Class
---------------------------

The requirements expressed in this section apply to ATA hard disks,
floppy disks, ATAPI and SCSI CD-ROMs, and the IDE channel.

.. _storage-device-power-state-definitions:

Storage Device Power State Definitions
########################################

**Table A-22: Hard Disk, CD-ROM and IDE/ATAPI Removable Storage Devices Power State Definitions**

.. list-table::
   :widths: 15 15 70
  
   *
     - **State**
     - **Status**
     - **Definition**
   *
     - D0
     - Required
     - Drive controller (for example, interface and control electronics) is functional.  Interface mode context (for example, communications timings) is programmed.
   *
     - D1
     - Optional
     - Drive controller (for example, interface and control electronics) is functional.  Interface mode context (for example, communications timings) is preserved.  Drive motor (for example, spindle) is stopped, with fast-start mode enabled, if available.  Laser (if any) is off.  Recommended latency to return to D0 is less than 5 seconds.  Power consumption in D1 should be no more than 80% of power consumed in D0.  Note: For ATA devices, this state is invoked by the Standby Immediate command.
   *
     - D2
     - N/A
     - This state is not defined for storage devices.
   *
     - D3
     - Required
     - Drive controller (for example, interface and control electronics) is not functional; context is lost.  Interface mode (for example, communications timings) is not preserved.  Drive motor (for example, spindle) is stopped.  Laser (if any) is off.  Power consumption in D3 is no more than 10% of power consumed in D0.  Note: For ATA devices, this state is invoked by the "sleep" command.

**Table A-23: Floppy Disk Devices Power State Definitions**

.. list-table::
   :widths: 15 15 70
   
   *
     - State
     - Status
     - Definition
   *
     - D0
     - Required
     - Drive controller (for example, interface and control electronics) is functional.  Drive motor (for example, spindle) is turning.
   *
     - D1
     - N/A
     - This state is not defined for floppy disk drives.
   *
     - D2
     - N/A
     - This state is not defined for floppy disk drives.
   *
     - D3
     - Required
     - Drive controller (for example, interface and control electronics) is not functional; context is lost.  Drive motor (for example, spindle) is stopped.

**Table A-24: IDE Channel Devices Power State Definitions**

.. list-table::
   :widths: 15 15 70
   
   *
     - State
     - Status
     - Definition
   *
     - D0
     - Required
     - Adapter is functional.  Adapter interface mode (for example, communications timings) is programmed.  Power is applied to the bus (and all devices connected to it).
   *
     - D1
     - N/A
     - This state is not defined for the IDE Channel.
   *
     - D2
     - N/A
     - This state is not defined for the IDE Channel.
   *
     - D3
     - Required
     - Adapter is non-functional.  Adapter interface mode (for example, communications timings) is not preserved.  Power to the bus (and all devices connected to it) may be off.


.. _storage-device-power-management-policy:

Storage Device Power Management Policy
########################################

**Table A-25: Hard Disk, Floppy Disk, CD-ROM and IDE/ATAPI Removable Storage Devices Power Management Policy**

.. list-table::
   :widths: 15 15 70

   *
     - Present State
     - Next State
     - Cause
   *
     - D3
     - D0
     - Device usage (high-priority I/O).
   *
     - D0
     - D1\*
     - Device inactivity (no high-priority I/O) for some period of time (T1).
   *
     - D0
     - D3
     - Device inactivity (no high-priority I/O) for a period of time (T2=>T1).  System enters sleeping state.
   *
     - D1 (if supported)
     - D0
     - Device usage (High-priority I/O).

.. Note:: For ATA, the D3-to-D0 transition requires a reset of the IDE
   channel. This means that both devices on a channel must be placed
   into D3 at the same time.

**Table A-26: IDE Channel Devices Power Management Policy**

.. list-table::
   :widths: 15 15 70
   
   *
     - **Present State**
     - **Next State**
     - **Cause**
   *
     - D3
     - D0
     - Any device on the channel needing to transition to a state other than state D3.
   *
     - D0
     - D3
     - All devices on the channel in state D3.


Storage Device Wake Events
###########################

Storage devices with removable media can, optionally, signal wake upon
insertion of media using their bus-specific notification mechanism.
There are no other wake events defined for Storage devices.


Storage Device Minimum Power Capabilities
##########################################

A hard disk, CD-ROM or IDE/ATAPI removable storage device conforming to
this specification must support the D0 and D3 states. Support for the D1
state is optional.

A floppy disk and IDE channel device conforming to this specification
must support the D0 and D3 states.
