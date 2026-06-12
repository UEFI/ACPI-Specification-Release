.. _platform-notification:

Platform Notification
-------------------------------

The following sections describe platform notifications on subspace types
0-2 and types 3-4.


.. _platform-notification-for-subspace-types-0-1-and-2:

Platform Notification for Subspace Types 0, 1 and 2
####################################################

The doorbell protocol is a synchronous notification from OSPM to the
platform to process a command. If the platform wants to notify OSPM of
an event asynchronously, it may set the Platform Interrupt and Platform
Notification status bits and issue a Platform Interrupt. OSPM will
service the Interrupt, clear the Platform Interrupt and Platform
Notification bits, and service the platform notification. The meaning of
the platform notification and the steps required to service it are
defined by the individual components utilizing the PCC interface.

The platform must wait until OSPM has issued a consumer defined command
that serves to notify the platform that OSPM is ready to service
Platform Notifications. The command is subspace specific and may not be
supported by all subspaces. Platform Notifications must be used in
conjunction with an interrupt. Polling for Platform Notifications is not
supported.

The platform may not modify any portion of the shared memory region
other than the status field when issuing a platform notification.

Platform notifications for subspace types 0, 1, and 2 will be deprecated
in a future revision of the specification. Implementers requiring the
platform be able to send asynchronous notifications to OSPM should use
master/slave subspaces.

*Note: All accesses to the Status Field must be made using interlocked
operations, by both entities sharing the subspace. This requirement
will be removed for subspace types 0 to 2 as part of deprecation of
platform async notifications in a future spec revision*.


.. _platform-notification-for-slave-pcc-subspaces-type-4:

Platform Notification for slave PCC subspaces (type 4)
#######################################################

Master and subspaces only allow synchronous communication from the OSPM
to the platform, and do not use the platform notification mechanism
provided for subspaces of types 0 to 2. Instead a master subspace can be
paired with a slave subspace, type 4, which is specifically provided for
platform to OSPM communications.


.. figure:: Platform_Comm_Channel-3.png
   :name: communication-flow-for-notifications-on-slave-subspaces
   :scale: 75 %

   **Communication flow for notifications on slave subspaces**


Like type 3 master subspaces, type 4 slave subspaces include a command
complete bit. Slave subspaces are owned by the OSPM by default, and
therefore it must set the set the command complete bit when it is ready
to receive notifications from the platform.

The flow of communications for a notification is illustrated in 
the figure :ref:`communication-flow-for-notifications-on-slave-subspaces` above. 
As can be seen the communication flow is very similar to that of a master subspace, 
shown in the figure :ref:`communication-flow-of-the-doorbell-protocol` above, except that the roles of
the platform and the OSPM are reversed. The steps are as follows:

1. First, the platform checks that there no command pending completion
   on the subspace, indicating that the subspace is free for use. This
   is done by checking that the command complete bit is set in the
   status field of the subspace. If the bit is set the subspace is free
   for use, and the shared memory associated with the subspace is
   exclusively owned by the platform.
#. The platform places a notification command into the shared memory in
   the subspace, updating the flags, length, command and payload fields
   (See :ref:`master-slave-communications-channel-shared-memory-region`)
   The platform can request the OSPM rings the doorbell once it has 
   completed processing the notification command by setting the 
   Generate Signal bit in the flags (see :numref:`master-slave-communications-channel-flags`).
#. The platform then clears the command complete bit. This transfers
   ownership of the shared memory to the OSPM.
#. The platform raises the platform interrupt indicated by the GSIV of
   the slave subspace.

When the OSPM receives the interrupt it executes the following steps:

5. Clears the platform interrupt. This is required if the interrupt is
   described as being a level triggered through the Platform Interrupt
   flags, and Platform Interrupt Ack register address, and associated
   masks are provided by the subspace PCCT entry 
   (see :numref:`pcc-subspace-structure-type-3-and-type-4-master-and-slave-respectively`).
#. Optionally checks the command complete bit is clear.
#. Processes the notification command.
#. Sets the command complete bit using the command complete update
   register and masks.
#. Rings the doorbell. This is required if the doorbell ring was
   requested by the platform in step 2 above. This also requires that
   the PCCT entry for the subspace has a non-zero doorbell register
   address.

The platform can check whether a notification has been processed by the
OSPM either by polling the command complete bit, or where supported
through receiving a doorbell interrupt from the OSPM. When the platform
detects that the notification has been processed by the OSPM, the
platform takes the following steps:

10. If polling check command complete is set. If using a doorbell this step is optional.
#. Processes the command response

The platform must ensure that any writes in step 2, are observable by
the OSPM application processors before writes in step 3. Similarly, the
OSPM must ensure that any writes in step 7 are observable by the
platform before step 8 completes.

Individual protocols that use PCC define the meaning of notifications.

