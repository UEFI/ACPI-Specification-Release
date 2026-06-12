.. _doorbell-protocol:

Doorbell Protocol
---------------------------

Other than on slave subspaces, the doorbell is used by OSPM to notify
the platform that the shared memory region contains a valid command that
is ready to be processed. A doorbell consists of a hardware register
that is accessed via I/O or memory mapped I/O, abstracted in the
doorbell field of the PCC subspace structure. OSPM rings the doorbell by
performing a read/modify/write cycle on the specified register,
preserving and setting the bits specified in the preserve and write mask
of the PCC subspace structure.


.. figure:: Platform_Comm_Channel-2.png
   :name: communication-flow-of-the-doorbell-protocol

   **Communication flow of the doorbell protocol**


The figure above illustrates the steps that the OPSM takes to send message to the platform over a PCC subspace.

#. First the OSPM checks that there is no command pending completion
   on the subspace, indicating that the subspace is free for use. This
   is done by checking that the command complete bit is set in the
   status field of the subspace. If the bit is set the subspace is free
   for use, and the shared memory associated with the subspace is
   exclusively owned by the OSPM.
#. The OSPM places a command into the shared memory of the subspace to
   update the flags, length, command and payload fields 
   (See :ref:`Generic-Communications-Channel-Shared-Memory-Region`). If the
   platform indicates support for platform interrupts in the PCCT 
   (See :ref:`Platform-Communications-Channel-Global-Flags`), then the OSPM can
   request that the platform generate an interrupt once it has completed
   processing the command. This is requested by setting the Notify on
   completion bit in the flags (See :ref:`Platform-Communications-Channel-Global-Flags` and 
   :ref:`Master-Slave-Communications-Channel-Flags`).
#. The OSPM then clears the command complete bit. This step transfers
   ownership of the shared memory to the platform.
#. OSPM rings the doorbell by performing a read/modify/write cycle on
   the specified register, preserving and setting the bits specified in
   the preserve and write mask of the PCC subspace structure.

The management of the command complete bit differs slightly between
subspaces of types 0-2 and those of type 3. For the former, the command
complete bit is in a status register which follows a specific format
described in :ref:`Generic-Communications-Channel-Status-Field`. Type 3 subspaces still use
a single command complete bit, however allow the platform to dictate the
location and format of the register holding it. Therefore, PCCT
structures describing type 3 subspaces use masks and an address to
describe how to set the bit. Equally, masks are used for describing how
to clear the bit. For these subspaces to check if the command complete
bit is set, the OSPM combines the content of command complete check
register, through a bitwise AND, with the command complete check mask. A
non-zero value indicates the command complete bit is set. 

Clearing the command complete bit is done through the command complete update
register, which can differ in address from the command complete check
register. In this case the content of the update register is combined
through a bitwise AND with the preserve mask, the result is then
combined through a bitwise inclusive OR with the set mask, and that
result is written back to the update register.

For subspaces of type 1-3, the command complete bit must be initialized
to one, command complete set, prior to OSPM sending a command. On type 0
channels, whether the platform sets command complete when the subspace
is initialized is implementation defined. On these subspaces, the OSPM
does not have to check for command complete to be set before sending the
first command.

The figure :ref:`communication-flow-of-the-doorbell-protocol` above illustrates the steps the platform takes when it receives the command:

5.  For robustness the platform might optionally check that command complete bit is clear
#. Processes the command 
#. Sets the command complete bit
#. Triggers the platform interrupt indicated by the GSIV of the subspace's PCCT entry, 
   (See Table :ref:`pcc-subspace-structure-type-3-and-type-4-master-and-slave-respectively`)
   This will only occur if an interrupt has been requested in step 2, and interrupts are 
   supported by the platform. A platform can indicate support for interrupts through 
   the Platform interrupt flag (See Table :ref:`platform-communications-channel-global-flags-table`)

OSPM can detect command completion either by polling on the command
complete bit or via a platform interrupts. When the OSPM detects that
the command has completed it proceeds with the following steps:

9. If necessary clears platform interrupt. This step applies if:

   -  Platform interrupts are supported by the platform on command completion 
      (See Table :ref:`platform-communications-channel-global-flags-table`)
   -  The interrupt was requested by the OSPM through the Notify on completion 
      flag (See Table :ref:`generic-communications-channel-shared-memory-region-table` 
      and Table :ref:`master-slave-communications-channel-flags`).
   -  The interrupt is described as being a level triggered through the
      Platform Interrupt flags, and Platform Interrupt Ack register
      address, and associated masks are provided by the subspace PCCT entry
      (see table entries for types 2 and 3).

10. If detecting command completion via interrupt, optionally checks command is complete
11. Processes the command response

To ensure correct operation, it is necessary to ensure that all memory
updates performed by the OSPM in step 2 are observable by the platform
before step 3 completes. Equally all memory updates performed by the
platform in step 6 must be observable by the OSPM before step 7
completes.

.. Note:: For subspace types 0 to 2, all accesses to the Status Field must be
   made using interlocked operations, by both entities sharing the
   subspace. Types 3-4 avoid this requirement. This requirement will be
   removed for subspace types 0 to 2 as part of deprecation of platform
   async notifications in a future spec revision (See the :ref:`platform-notification` section below).
