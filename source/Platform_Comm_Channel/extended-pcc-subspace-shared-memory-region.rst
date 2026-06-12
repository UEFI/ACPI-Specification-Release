.. _extended-pcc-subspace-shared-memory-region:

Extended PCC Subspace Shared Memory Region
----------------------------------------------------

.. list-table:: Master Slave Communications Channel Shared Memory Region
   :name: master-slave-communications-channel-shared-memory-region
   :class: longtable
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
     - Flags
     - 4
     - 4
     - See :ref:`master-slave-communications-channel-flags` below.
   *
     - Length
     - 4
     - 8
     - Length of payload being transmitted including command field.
   *
     - Command
     - 4
     - 12
     - Command being sent over the subspace.
   *
     - Communication subspace
     - --
     - 16
     - Memory region for reading/writing PCC data. The maximum size of this region is 16 bytes smaller than the size of the shared memory region (specified in the Master slave Communications Subspace structure). When a command is sent to or received from the platform, the size of the data in this space will be Length (expressed above) minus the 4 bytes taken up by the command.

The 32-bit command field is used to select one of the defined commands
for the platform to perform. On master subspaces the OSPM is responsible
for populating this field, alongside the command's payload, length and
flags. For slave subspaces, the OSPM is responsible for interpreting the
command and payload fields to ascertain the nature of the notification
that was sent. The format for the flags field is shown in the table below. 

.. list-table:: Master Slave Communications Channel Flags
   :name: master-slave-communications-channel-flags
   :class: longtable
   :widths: 20 10 10 60

   *
     - **Field**
     - **Bit Length**
     - **Bit Offset**
     - **Description**
   *
     - Notify on completion
     - 1
     - 0
     - For master subspaces this field indicates to the platform that it must generate an interrupt when the command has completed.  -  Setting this bit to 1 when sending a command, requests that completion of the command is signaled via the platform interrupt. -  Setting it to 0 when sending a command, requests that no interrupt is asserted when the command is completed.  For slave subspaces, if the doorbell field of the slave subspace is non zero, and this flag is set, the OSPM must access the doorbell once it has processed the notification.  This bit is ignored by the platform if the Platform Interrupt field of the PCC flags (:ref:`Platform-Communications-Channel-Global-Flags`) is set to zero.
   *
     - Reserved
     - 31
     - 1
     - 