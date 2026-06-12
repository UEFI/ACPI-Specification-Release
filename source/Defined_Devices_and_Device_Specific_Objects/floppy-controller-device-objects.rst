.. highlight:: none

.. _floppy-controller-device-objects:

Floppy Controller Device Objects
---------------------------------

.. _fde-floppy-disk-enumerate:

\_FDE (Floppy Disk Enumerate)
##############################

Enumerating devices attached to a floppy disk controller is a
time-consuming function. In order to speed up the process of floppy
enumeration, ACPI defines an optional enumeration object that is defined
directly under the device object for the floppy disk controller. It
returns a buffer of five 32-bit values. The first four values are
Boolean values indicating the presence or absence of the four floppy
drives that are potentially attached to the controller. A non-zero value
indicates that the floppy device is present. The fifth value returned
indicates the presence or absence of a tape controller. Definitions of
the tape presence value can be found in :ref:`tape-presence`.

**Arguments:**

None

**Return Value:**

A Buffer containing a floppy drive information block, as decribed below:: 

  Buffer (){
    Floppy 0 // Boolean DWORD
    Floppy 1 // Boolean DWORD
    Floppy 2 // Boolean DWORD
    Floppy 3 // Boolean DWORD
    Tape // DWORD - See :numref:`tape-presence` below
  }


.. list-table:: **Tape Presence**
   :name: tape-presence
   :widths: 10 40

   *
     - **Value**
     - **Description**
   *
     - 0
     - Device presence is unknown or unavailable
   *
     - 1
     - Device is present
   *
     - 2
     - Device is never present
   *
     - >2
     - *Reserved*


.. _fdi-floppy-disk-information:

\_FDI (Floppy Disk Information)
################################

This object returns information about a floppy disk drive. This
information is the same as that returned by the INT 13 Function 08H on
IA-PCs.

**Arguments:**

None

**Return Value:**

A Package containing the floppy disk information as a list of Integers:: 

  Package {
    Drive Number // Integer (BYTE)
    Device Type // Integer (BYTE)
    Maximum Cylinder Number // Integer (WORD)
    Maximum Sector Number // Integer (WORD)
    Maximum Head Number // Integer (WORD)
    disk_specify_1 // Integer (BYTE)
    disk_specify_2 // Integer (BYTE)
    disk_motor_wait // Integer (BYTE)
    disk_sector_siz // Integer (BYTE)
    disk_eot // Integer (BYTE)
    disk_rw_gap // Integer (BYTE)
    disk_dtl // Integer (BYTE)
    disk_formt_gap // Integer (BYTE)
    disk_fill // Integer (BYTE)
    disk_head_sttl // Integer (BYTE)
    disk_motor_strt // Integer (BYTE)
  }


.. list-table:: **ACPI Floppy Drive Information**
   :name: acpi-floppy-drive-information
   :widths: 30 20 20

   *
     - **Package Element**
     - **Element Object Type**
     - **Actual Valid Data Width**
   *
     - 00 - Drive Number
     - Integer
     - BYTE
   *
     - 01 - Device Type
     - Integer
     - BYTE
   *
     - 02 - Maximum Cylinder Number
     - Integer
     - WORD
   *
     - 03 - Maximum Sector Number
     - Integer
     - WORD
   *
     - 04 - Maximum Head Number
     - Integer
     - WORD
   *
     - 05 - Disk_specify_1
     - Integer
     - BYTE
   *
     - 06 - Disk_specify_2
     - Integer
     - BYTE
   *
     - 07 - Disk_motor_wait
     - Integer
     - BYTE
   *
     - 08 - Disk_sector_siz
     - Integer
     - BYTE
   *
     - 09 - Disk_eot
     - Integer
     - BYTE
   *
     - 10 - Disk_rw_gap
     - Integer
     - BYTE
   *
     - 11 - Disk_dtl
     - Integer
     - BYTE
   *
     - 12 - Disk_formt_gap
     - Integer
     - BYTE
   *
     - 13 - Disk_fill
     - Integer
     - BYTE
   *
     - 14 - Disk_head_sttl
     - Integer
     - BYTE
   *
     - 15 - Disk_motor_strt
     - Integer
     - BYTE


.. _fdm-floppy-disk-drive-mode:

\_FDM (Floppy Disk Drive Mode)
###############################

This control method switches the mode (300 RPM or 360 RPM) of all floppy
disk drives attached to this controller. If this control method is
implemented, the platform must reset the mode of all drives to 300RPM
mode after a Dx to D0 transition of the controller.

**Arguments:(1)**

    Arg0 - An Integer containing the new drive mode

    0 - Set the mode of all drives to 300 RPM mode

    1 - Set the mode of all drives to 360 RPM mode

**Return Value:**

    None
