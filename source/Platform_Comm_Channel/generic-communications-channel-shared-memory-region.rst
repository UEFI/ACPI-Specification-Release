.. _generic-communications-channel-shared-memory-region:

Generic Communications Channel Shared Memory Region
-------------------------------------------------------------

.. list-table:: Generic Communications Channel Shared Memory Region
   :name: generic-communications-channel-shared-memory-region-table
   :widths: 15 10 10 65

   *
     - **Field**
     - **Byte Length**
     - **Byte Offset**
     - **Description**
   *
     - Signature
     - 4
     - 0
     - The PCC signature. The signature of a subspace is computed by a bitwise-or of the value 0x50434300 with the subspace ID. For example, subspace 3 has the signature 0x50434303.
   *
     - Command
     - 2
     - 4
     - PCC command field, described in the :ref:`generic-communications-channel-command-field-table`.
   *
     - Status
     - 2
     - 6
     - PCC status field, described in the :ref:`generic-communications-channel-status-field-table`.
   *
     - Communication Space
     - --
     - 8
     - Memory region for reading/writing PCC data. The size of this region is 8 bytes smaller than the size of the shared memory region (specified in the General Communications Subspace structure). The first byte of this field represents PCC address 0.


.. _generic-communications-channel-command-field:

Generic Communications Channel Command Field
#############################################

For channels of type 0 to 2, this 16-bit field is used to select one of
the defined commands for the platform to perform. OSPM is responsible
for populating this field before each command invocation.

.. list-table:: Generic Communications Channel Command Field
   :name: generic-communications-channel-command-field-table
   :widths: 15 10 10 65

   *
     - **Field**
     - **Bit Length**
     - **Bit Offset**
     - **Description**
   *
     - Command
     - 8
     - 0
     - Command code to execute. Command codes are application specific and defined by the consumer of this interface.
   *
     - *Reserved*
     - 7
     - 8
     - Reserved.
   *
     - Notify on completion
     - 1
     - 15
     - If set, the platform should generate a Doorbell interrupt at the completion of this command. The interrupt is an SCI for a Type 0 subspace structure, or as described by the Doorbell Interrupt field for Type 1 and Type 2 subspace structures. If the Doorbell bit is not set in the PCC global flags, this bit must be cleared.


.. _generic-communications-channel-status-field:

Generic Communications Channel Status Field
############################################

.. list-table:: Generic Communications Channel Status Field
   :name: generic-communications-channel-status-field-table
   :widths: 20 10 10 60

   *
     - **Field**
     - **Bit Length**
     - **Bit Offset**
     - **Description**
   *
     - Command Complete
     - 1
     - 0
     - If set, the platform has completed processing the last command.
   *
     - Platform interrupt
     - 1
     - 1
     - If set, the platform has issued a Platform Interrupt to this subspace. OSPM must check the Command Complete and Platform Notification fields to determine the cause of the Interrupt.
   *
     - Error
     - 1
     - 2
     - If set, an error occurred executing the last command.
   *
     - Platform Notification
     - 1
     - 3
     - If set, indicates the platform is issuing an asynchronous notification to OSPM.
   *
     - *Reserved*
     - 12
     - 4
     - Reserved.

.. Note:: OSPM (either in an Interrupt handler or via polling) is required to
   detect that the Command Complete bit has been set and to clear it
   before issuing another command. While waiting for this bit to be set,
   OSPM must not modify any portion of the shared memory region.

.. Note:: The Platform Interrupt bit is required to be cleared in OSPM's
   Interrupt handler so that a new event can be detected.
