.. _platform-communications-channel-table:

Platform Communications Channel Table
--------------------------------------

.. list-table:: **Platform Communications Channel Table (PCCT)**
   :name: platform-communications-channel-table-pcct
   :widths: auto

   *
     - **Field**
     - **Byte Length**
     - **Byte Offset**
     - **Description**
   *
     - Header
     - 
     - 
     - 
   *
     - Signature
     - 4
     - 0
     - 'PCCT' Signature for the Platform Communications Channel Table.
   *
     - Length
     - 4
     - 4
     - Length, in bytes, of the entire PCCT.
   *
     - Revision
     - 1
     - 8
     - 2
   *
     - Checksum
     - 1
     - 9
     - Entire table must sum to zero.
   *
     - OEMID
     - 6
     - 10
     - OEM ID
   *
     - OEM Table ID
     - 8
     - 16
     - For the PCCT, the table ID is the manufacturer model ID.
   *
     - OEM Revision
     - 4
     - 24
     - OEM revision of PCCT for supplied OEM Table ID.
   *
     - Creator ID
     - 4
     - 28
     - Vendor ID of utility that created the table. For tables containing Definition Blocks, this is the ID for the ASL Compiler.
   *
     - Creator Revision
     - 4
     - 32
     - Revision of utility that created the table. For tables containing Definition Blocks, this is the revision for the ASL Compiler.
   *
     - Flags
     - 4
     - 36
     - Platform Communications Channel Global flags, described in :ref:`Platform-Communications-Channel-Global-Flags`. 
   *
     - *Reserved*
     - 8
     - 40
     - Reserved
   *
     - PCC Subspace Structure[n]  (n = subspace ID)
     - --
     - 48
     - A list of Platform Communications Channel Subspace structures for this platform. This structure is described in the following section. At most 256 subspaces are supported.


.. _platform-communications-channel-global-flags:

Platform Communications Channel Global Flags
#############################################

.. list-table:: **Platform Communications Channel Global Flags**
   :name: platform-communications-channel-global-flags-table
   :widths: auto

   *
     - **PCC Global Flags**
     - **Bit Length**
     - **Bit Offset**
     - **Description**
   *
     - Platform Interrupt
     - 1
     - 0
     - If set, the platform is capable of generating an interrupt to indicate completion of a command.
   *
     - *Reserved*
     - 31
     - 1
     - Must be zero.


.. _platform-communications-channel-subspace-structures:

Platform Communications Channel Subspace Structures
####################################################

PCC Subspaces are described by the PCC Subspace structure in the PCCT
table. The subspace ID of a PCC subspace is its index in the array of
subspace structures, starting with subspace 0. All subspaces have a
common header, followed by a set of type-specific fields:

.. list-table:: **Generic PCC Subspace Structure**
   :name: generic-pcc-subspace-structure
   :widths: auto
   
   *
     - **Field**
     - **Byte Length**
     - **Byte Offset**
     - **Description**
   *
     - Type
     - 1
     - 0
     - The type of subspace.
   *
     - Length
     - 1
     - 1
     - Length of the subspace structure, in bytes. The next subspace structure begins length bytes after the start of this one.
   *
     - Type specific fields
     - variable
     - 2
     - See specific subspace types for more details

This specification defines the following subspaces:

-  Type 0, the Generic Communications Subspace,
-  Types 1 to 2, HW-Reduced Communications Subspaces,
-  Types 3 and 4 are extended PCC subspaces.

All other subspace types are reserved.


.. _generic-communications-subspace-structure-type-0:

Generic Communications Subspace Structure (type 0)
####################################################

.. list-table:: **PCC Subspace Structure type 0 (Generic Communications Subspace)**
   :name: pcc-subspace-structure-type-0-generic-communications-subspace
   :widths: auto

   *
     - **Field**
     - **Byte Length**
     - **Byte Offset**
     - **Description**
   *
     - Type
     - 1
     - 0
     - 0 (Generic Communications Subspace)
   *
     - Length
     - 1
     - 1
     - 62
   *
     - *Reserved*
     - 6
     - 2
     - Reserved
   *
     - Base Address
     - 8
     - 8
     - Base Address of the shared memory range, described in :ref:`generic-communications-channel-shared-memory-region-table`.
   *
     - Length
     - 8
     - 16
     - Length of the memory range. Must be > 8.
   *
     - Doorbell Register
     - 12
     - 24
     - Contains the processor relative address, represented in Generic Address Structure format, of the PCC doorbell.  Note: Only System I/O space and System Memory space are valid for values for Address_Space_I D.
   *
     - Doorbell Preserve
     - 8
     - 36
     - Contains a mask of bits to preserve when writing the doorbell register.
   *
     - Doorbell Write
     - 8
     - 44
     - Contains a mask of bits to set when writing the doorbell register.
   *
     - Nominal Latency
     - 4
     - 52
     - Expected latency to process a command, in microseconds.
   *
     - Maximum Periodic Access Rate
     - 4
     - 56
     - The maximum number of periodic requests that the subspace channel can support, reported in commands per minute. 0 indicates no limitation.
   *
     - Minimum Request Turnaround Time
     - 2
     - 60
     - The minimum amount of time that OSPM must wait after the completion of a command before issuing the next command, in microseconds.

.. Note:: Inaccurate values for the Maximum Periodic Access Rate and Minimum
   Request Turnaround Time fields can result in punitive side effects
   for features that rely on the PCC interface. The Platform should
   report accurate values that allow for maximum channel efficiency
   while maintaining maximum channel stability.

   The Maximum Periodic Access Rate is used by OSPM to determine the
   maximum rate for periodic evaluation of commands. Infrequent, event
   driven commands are not restricted by the maximum periodic access
   rate.


.. _hw-reduced-communications-subspace-structure-type-1:

HW-Reduced Communications Subspace Structure (type 1)
######################################################

The HW-Reduced Communications Subspace is defined in 
*PCC Subspace Structure type 1 (HW-Reduced Communications Subspace)*. It is intended for use
on HW-Reduced ACPI Platforms, which do not support the SCI. Aside from
the interrupt change, and the allowed use of the Functional Fixed HW
address space for the Doorbell Register, this subspace is identical to
the Generic Communications Subspace described in 
*Generic Communications Channel Shared Memory Region* and *Doorbell Protocol*.

.. TODO: First reference above (PCC Subspace Structure type 1 
   (HW-Reduced Communications Subspace)) is Table 14-366
   Second reference (Generic Communications Channel Shared Memory Region) is Sectio 14.2
   Third reference (Doorbell Protocol) is Section 14.4


.. list-table:: **PCC Subspace Structure type 1 (HW-Reduced Communications Subspace)**
   :name: pcc-subspace-structure-type-1-hw-reduced-communications-subspace
   :widths: auto

   *
     - **Field**
     - **Byte Length**
     - **Byte Offset**
     - **Description**
   *
     - Type
     - 1
     - 0
     - 1 (HW-Reduced Communications Subspace)
   *
     - Length
     - 1
     - 1
     - 62
   *
     - Platform Interrupt
     - 4
     - 2
     - GSIV of the interrupt used for the PCC platform interrupt for this Subspace.
   *
     - Platform Interrupt Flags
     - 1
     - 6
     - Bit [2-7] Reserved  Bit [1] Platform interrupt mode  1: Interrupt is Edge triggered  0: Interrupt is Level triggered  Bit [0] Platform interrupt polarity  1: Interrupt is Active low  0: Interrupt is Active high
   *
     - Reserved
     - 1
     - 7
     - Reserved
   *
     - Base Address
     - 8
     - 8
     - Base Address of the shared memory range, described in :ref:`generic-communications-channel-shared-memory-region-table`.
   *
     - Length
     - 8
     - 16
     - Length of the memory range. Must be > 8.
   *
     - Doorbell Register
     - 12
     - 24
     - Contains the processor relative address, represented in Generic Address Structure format, of the PCC doorbell.  Note: Only the System I/O, System Memory, and Functional Fixed Hardware spaces are valid for values for Address_Space_I D.
   *
     - Doorbell Preserve
     - 8
     - 36
     - Contains a mask of bits to preserve when writing the doorbell register.
   *
     - Doorbell Write
     - 8
     - 44
     - Contains a mask of bits to set when writing the doorbell register.
   *
     - Nominal Latency
     - 4
     - 52
     - Expected latency to process a command, in microseconds.
   *
     - Maximum Periodic Access Rate
     - 4
     - 56
     - The maximum number of periodic requests that the subspace channel can support, reported in commands per minute. 0 indicates no limitation.
   *
     - Minimum Request Turnaround Time
     - 2
     - 60
     - The minimum amount of time that OSPM must wait after the completion of a command before issuing the next command, in microseconds.

.. Note:: Inaccurate values for the Maximum Periodic Access Rate and Minimum Request Turnaround Time fields can result in punitive side effects for features that rely on the PCC interface. The Platform should report accurate values that allow for maximum channel efficiency while maintaining maximum channel stability.

   The Maximum Periodic Access Rate is used by OSPM to determine the maximum rate for periodic evaluation of commands. Infrequent, event driven commands are not restricted by the maximum periodic access rate.

   Type 1 subspaces do not support a level triggered platform interrupt as no method is provided to clear the interrupt. Where level interrupts are required, type 2 or type 3 subspaces should be used.


.. _hw-reduced-communications-subspace-structure-type-2:

HW-Reduced Communications Subspace Structure (type 2)
######################################################

The HW-Reduced Communications Subspace is defined in *PCC Subspace 
Structure type 2 (HW-Reduced Communications Subspace)* (See below). It is intended for use
on HW-Reduced ACPI Platforms, which require read-modify-write sequence
to acknowledge Platform Interrupt. Aside from three Platform Ack fields
at the bottom of the table, this subspace is identical to the HW-Reduced
Communications Subspace Structure (type 1) described above.

.. TODO: reference above is for Table 14-367

.. list-table:: **PCC Subspace Structure type 2 (HW-Reduced Communications Subspace)**
   :name: pcc-subspace-structure-type-2-hw-reduced-communications-subspace
   :widths: auto

   *
     - **Field**
     - **Byte Length**
     - **Byte Offset**
     - **Description**
   *
     - Type
     - 1
     - 0
     - 2 (HW-Reduced Communications Subspace)
   *
     - Length
     - 1
     - 1
     - 90
   *
     - Platform Interrupt
     - 4
     - 2
     - GSIV of the interrupt used for the PCC platform interrupt for this Subspace.
   *
     - Platform Interrupt Flags
     - 1
     - 6
     - Bit [2-7] Reserved  Bit [1] Platform interrupt mode  1: Interrupt is Edge triggered  0: Interrupt is Level triggered  Bit [0] Platform interrupt polarity  1: Interrupt is Active low  0: Interrupt is Active high
   *
     - Reserved
     - 1
     - 7
     - Reserved
   *
     - Base Address
     - 8
     - 8
     - Base Address of the shared memory range, described in :ref:`generic-communications-channel-shared-memory-region-table`. 
   *
     - Length
     - 8
     - 16
     - Length of the memory range. Must be > 8.
   *
     - Doorbell Register
     - 12
     - 24
     - Contains the processor relative address, represented in Generic Address Structure format, of the PCC doorbell.  Note: Only the System I/O, System Memory, and Functional Fixed Hardware spaces are valid for values for Address_Space_I D.
   *
     - Doorbell Preserve
     - 8
     - 36
     - Contains a mask of bits to preserve when writing the doorbell register.
   *
     - Doorbell Write
     - 8
     - 44
     - Contains a mask of bits to set when writing the doorbell register.
   *
     - Nominal Latency
     - 4
     - 52
     - Expected latency to process a command, in microseconds.
   *
     - Maximum Periodic Access Rate
     - 4
     - 56
     - The maximum number of periodic requests that the subspace channel can support, reported in commands per minute. 0 indicates no limitation.
   *
     - Minimum Request Turnaround Time
     - 2
     - 60
     - The minimum amount of time that OSPM must wait after the completion of a command before issuing the next command, in microseconds.
   *
     - Platform Interrupt Ack Register
     - 12
     - 62
     - Contains the processor relative address, represented in Generic Address Structure format, of the platform interrupt ack register.  Note: Only the System I/O, System Memory, and Functional Fixed Hardware spaces are valid for values for Address_Space_I D.
   *
     - Platform Interrupt Ack Preserve
     - 8
     - 74
     - Contains a mask of bits to preserve when writing the platform interrupt ack register.
   *
     - Platform Interrupt Ack Write
     - 8
     - 82
     - Contains a mask of bits to set when writing the platform interrupt ack register.

.. Note:: Inaccurate values for the Maximum Periodic Access Rate and Minimum
   Request Turnaround Time fields can result in punitive side effects
   for features that rely on the PCC interface. The Platform should
   report accurate values that allow for maximum channel efficiency
   while maintaining maximum channel stability.

   The Maximum Periodic Access Rate is used by OSPM to determine the
   maximum rate for periodic evaluation of commands. Infrequent, event
   driven commands are not restricted by the maximum periodic access rate.


.. _extended-pcc-subspaces-types-3-and-4:

Extended PCC subspaces (types 3 and 4)
#######################################

Extended PCC communication subspaces are of two types:

Type 3 Master subspace: used by the OSPM to communicate with the
platform.

Type 4 Slave subspace: Used by the platform to send asynchronous
notifications to the OSPM.

Master subspaces are not substantially different to type 0,1, or 2
subspaces, the most notable difference is that a type 3 master subspace
does not support asynchronous notifications. Slave subspaces, type 4,
provide those notifications, and cannot be used by the OSPM to send
messages to the platform. Together a master and slave pair create a
bidirectional interface between the OSPM and the platform.

The format for PCCT entries describing master (type 3), and slave (type
4) subspaces is shown in the following table.

.. list-table:: **PCC Subspace Structure type 3 and type 4, master and slave respectively**
   :name: pcc-subspace-structure-type-3-and-type-4-master-and-slave-respectively
   :widths: auto

   *
     - **Field**
     - **Byte Length**
     - **Byte Offset**
     - **Description**
   *
     - Type
     - 1
     - 0
     - 3 - Master subspace  4 - Slave subspace
   *
     - Length
     - 1
     - 1
     - 170
   *
     - Platform Interrupt
     - 4
     - 2
     - GSIV of an interrupt triggered by the platform: For master subspaces (type 3) this is raised when a command is completed on this subspace. For slave subspaces (type 4) this is raised when platform sends a notification. For a master subspace, this field is ignored if the platform interrupt flag of the :ref:`Platform-Communications-Channel-Global-Flags` is set to zero. If a slave-subspace is present in the PCCT, then the platform interrupt flag must be set to 1. Note that if interrupts are edge triggered, then each subspace must have its own unique interrupt. If interrupts are level, a GSIV may be shared by multiple subspaces, but each one must have unique Platform interrupt Ack preserve and Ack Set masks. 
   *
     - Platform Interrupt Flags
     - 1
     - 6
     - Bit 7:2 Reserved  Bit 1: Platform interrupt mode  -  Set to 1 if interrupt is Edge triggered -  Set to 0 if interrupt Level triggered -  Bit 0: Platform interrupt polarity -  Set to 1 if interrupt is Active low -  Set to 0 if interrupt is Active high
   *
     - Reserved
     - 1
     - 7
     - Reserved must be zero
   *
     - Base Address
     - 8
     - 16
     - Base Address of the shared memory range, described in *Master Slave Communications Channel Shared Memory Region*.
   *
     - Length
     - 4
     - 24
     - Length of the memory range. Must be >= 16.
   *
     - Doorbell Register
     - 12
     - 28
     - Contains the processor relative address, represented in Generic Address Structure (GAS) format, of the PCC doorbell.  Note: Only the System I/O, System Memory, and Functional Fixed Hardware spaces are valid values for Address_Space_I D  For slave subspaces this field is optional, if not present the field should just contain zeros.
   *
     - Doorbell Preserve
     - 8
     - 40
     - Contains a mask of bits to preserve when writing the doorbell register.
   *
     - Doorbell Write
     - 8
     - 48
     - Contains a mask of bits to set when writing the doorbell register.
   *
     - Nominal Latency
     - 4
     - 56
     - Expected latency to process a command, in microseconds. This field is only relevant for master subspaces.
   *
     - Maximum Periodic Access Rate
     - 4
     - 60
     - The maximum number of periodic requests that the subspace subspace can support, reported in commands per minute. 0 indicates no limitation. This field is only relevant for master subspaces.
   *
     - Minimum Request Turnaround Time
     - 4
     - 64
     - The minimum amount of time that OSPM must wait after the completion of a command before issuing the next command, in microseconds. This field is only relevant for master subspaces.
   *
     - Platform interrupt Ack Register
     - 12
     - 68
     - Contains the processor relative address, represented in Generic Address Structure (GAS) format, of the platform interrupt acknowledge register.  Note: Only the System I/O, System Memory, and Functional Fixed Hardware spaces are valid for values for Address_Space_I D.  If the subspace does not support interrupts or the interrupt is edge driven the register may be omitted. A value of 0x0 on all 12 bytes of the GAS structure indicates the register is not present.  If the subspace does support interrupts, and these are level, this register must be supplied. And is used to clear the interrupt by using a read, modify, write sequence.
   *
     - Platform interrupt Ack Preserve
     - 8
     - 80
     - Contains a mask of bits to preserve when writing the platform interrupt ack register.
   *
     - Platform interrupt Ack Set
     - 8
     - 88
     - Contains a mask of bits to set when writing the platform interrupt ack register.
   *
     - Reserved
     - 8
     - 96
     - Reserved must be zero
   *
     - Command complete check register address
     - 12
     - 104
     - Contains the processor relative address, represented in Generic Address Structure (GAS) format, of the Command complete check register.  Note: Only the System I/O, System Memory, and Functional Fixed Hardware spaces are valid for values for Address_Space_I D
   *
     - Command complete check mask
     - 8
     - 116
     - Mask to determine whether a command is complete, using the command complete check register. A command is complete if the value of the register when combined through a logical AND with this mask, yields a non-zero value
   *
     - Command complete update register address
     - 12
     - 128
     - Contains the processor relative address, represented in Generic Address Structure (GAS) format, of the command complete update register.  Note: Only the System I/O, System Memory, and Functional Fixed Hardware spaces are valid for values for Address_Space_I D
   *
     - Command complete update preserve mask
     - 8
     - 136
     - Mask of bits to preserve in the command complete update register, when updating command complete in this subspace.
   *
     - Command complete update set mask
     - 8
     - 142
     - Mask of bits to set in the command complete update register, when updating command complete in this subspace.  For master subspaces the mask must indicate how to clear the command complete bit.  For slave subspaces the mask must indicate how set the command complete bit
   *
     - Error status register
     - 12
     - 150
     - Contains the processor relative address, represented in Generic Address Structure (GAS) format, of the Error status register.  This field is ignored by the OSPM on slave channels  Note: Only the System I/O, System Memory, and Functional Fixed Hardware spaces are valid for values for Address_Space_I D  Note: this register can be the same as the command complete check register.
   *
     - Error status mask
     - 8
     - 162
     - The mask contained here can be combined through a logical AND with content of the Error status register to ascertain whether an error occurred in the transmission of the command through the subspace.  The logical NOT of this mask is be used to clear the error. The inverted mask is combined through a logical AND with the content of the Error status register, and the result is written back into said register.  This field is ignored for slave channels.

.. Note:: Inaccurate values for the Maximum Periodic Access Rate and Minimum
   Request Turnaround Time fields can result in punitive side effects for
   features that rely on the PCC interface. The Platform should report
   accurate values that allow for maximum channel efficiency while
   maintaining maximum channel stability.

Slave subspaces may be used by the platform to send asynchronous
notifications to the OSPM. Slave subspace entries in the PCCT share the
same format as master subspaces, with the following modifications:

-  Type is set to 4 - slave subspace
-  The doorbell may be zero and if so must be ignored by the OSM. If
   present, the platform can request that the OSPM writes to the
   doorbell after it has processed a notification.

A slave subspace is associated with a master, that is both a
master/slave pair will connect the OSPM to the same processing entity in
the platform.

If a slave subspace is included in the PCCT then the global Plaform
Interrupt flag (See Table: *Platform Communications Channel Global Flags*) must be set to 1.

