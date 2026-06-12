.. _platform-communications-channel-pcc:

Platform Communications Channel (PCC)
===============================================

The platform communication channel (PCC) is a generic mechanism for OSPM to
communicate with an entity in the platform (e.g. a platform controller,
or a Baseboard Management Controller (BMC)). Neither the entity that
OSPM communicates with, nor any aspects of the information passed back
and forth is defined in this section. That information is defined by the
actual interface that that employs PCC register address space as the
communication channel.

PCC defines a new address space type (PCC Space, 0xA), which is implemented as one or more independent communications channels, or subspaces.

This chapter is arranged as follows:

   -  The :ref:`platform-communications-channel-table` and :ref:`generic-communications-channel-shared-memory-region` 
      provide reference information about the PCCT, and expected data structures used for the Platform Communications Channel.
   -  :ref:`Doorbell-Protocol`, :ref:`Platform-Notification`, and :ref:`Referencing-the-PCC-Address-Space` describe 
      how communications takes place between the OSPM and the platform over PCC.

The PCC interface is described in the following ACPI system description table.


.. toctree::
   :titlesonly:

   platform-communications-channel-table
   generic-communications-channel-shared-memory-region
   extended-pcc-subspace-shared-memory-region
   doorbell-protocol
   platform-notification
   referencing-the-pcc-address-space
