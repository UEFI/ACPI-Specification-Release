.. _smbus-host-controller-notification-header-optional-os_smb_evt:

SMBus Host Controller Notification Header (Optional), OS_SMB_EVT
--------------------------------------------------------------------------

This query command notification header is the special return code that
indicates events with an SMBus controller implemented within an embedded
controller. These events include:

-  Command completion
-  Command error
-  Alarm reception

The actual notification value is declared in the EC-SMB-HC device object
in the ACPI Namespace.

