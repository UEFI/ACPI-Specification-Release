.. _embedded-controller-command-set:

Embedded Controller Command Set
-----------------------------------------

The embedded controller command set allows OSPM to communicate with the
embedded controllers. ACPI defines the commands and their byte encodings
for use with the embedded controller that are shown in the following
table.

Embedded Controller Commands

+-----------------------------------+-----------------------------------+
| Embedded Controller Command       | Command Byte Encoding             |
+-----------------------------------+-----------------------------------+
| Read Embedded Controller (RD_EC)  | 0x80                              |
+-----------------------------------+-----------------------------------+
| Write Embedded Controller (WR_EC) | 0x81                              |
+-----------------------------------+-----------------------------------+
| Burst Enable Embedded Controller  | 0x82                              |
| (BE_EC)                           |                                   |
+-----------------------------------+-----------------------------------+
| Burst Disable Embedded Controller | 0x83                              |
| (BD_EC)                           |                                   |
+-----------------------------------+-----------------------------------+
| Query Embedded Controller (QR_EC) | 0x84                              |
+-----------------------------------+-----------------------------------+

.. _read-embedded-controller-rd_ec-0x80:

Read Embedded Controller, RD_EC (0x80)
############################################

This command byte allows OSPM to read a byte in the address space of the
embedded controller. This command byte is reserved for exclusive use by
OSPM, and it indicates to the embedded controller to generate SCIs in
response to related transactions (that is, IBF=0 or OBF=1 in the EC
Status Register), rather than SMIs. This command consists of a command
byte written to the Embedded Controller Command register (EC_SC),
followed by an address byte written to the Embedded Controller Data
register (EC_DATA). The embedded controller then returns the byte at the
addressed location. The data is read at the data port after the OBF flag
is set.

.. _write-embedded-controller-wr_ec-0x81:

Write Embedded Controller, WR_EC (0x81)
#############################################

This command byte allows OSPM to write a byte in the address space of
the embedded controller. This command byte is reserved for exclusive use
by OSPM, and it indicates to the embedded controller to generate SCIs in
response to related transactions (that is, IBF=0 or OBF=1 in the EC
Status Register), rather than SMIs. This command allows OSPM to write a
byte in the address space of the embedded controller. It consists of a
command byte written to the Embedded Controller Command register
(EC_SC), followed by an address byte written to the Embedded Controller
Data register (EC_DATA), followed by a data byte written to the Embedded
Controller Data Register (EC_DATA); this is the data byte written at the
addressed location.

.. _burst-enable-embedded-controller-be_ec-0x82:

Burst Enable Embedded Controller, BE_EC (0x82)
##################################################

This command byte allows OSPM to request dedicated attention from the
embedded controller and (except for critical events) prevents the
embedded controller from doing tasks other than receiving command and
data from the host processor (either the system management interrupt
handler or OSPM). This command is an optimization that allows the host
processor to issue several commands back to back, in order to reduce
latency at the embedded controller interface. When the controller is in
the burst mode, it should transition to the burst disable state if the
host does not issue a command within the following guidelines:

-  First Access - 400 microseconds
-  Subsequent Accesses - 50 microseconds each
-  Total Burst Time - 1 millisecond

In addition, the embedded controller can disengage the burst mode at any
time to process a critical event. If the embedded controller disables
burst mode for any reason other than the burst disable command, it
should generate an SCI to OSPM to indicate the change.

While in burst mode, the embedded controller follows these guidelines
for OSPM driver:

SCIs are generated as normal, including IBF=0 and OBF=1.

Accesses should be responded to within 50 microseconds.

Burst mode is entered in the following manner:

OSPM driver writes the Burst Enable Embedded Controller, BE_EC (0x82)
command byte and then the Embedded Controller will prepare to enter the
Burst mode. This includes processing any routine activities such that it
should be able to remain dedicated to OSPM interface for ~ 1
microsecond.

The Embedded Controller sets the Burst bit of the Embedded Controller
Status Register, puts the Burst Acknowledge byte (0x90) into the SCI
output buffer, sets the OBF bit, and generates an SCI to signal OSPM
that it is in Burst mode.

Burst mode is exited the following manner:

OSPM driver writes the Burst Disable Embedded Controller, BD_EC (0x83)
command byte and then the Embedded Controller will exit Burst mode by
clearing the Burst bit in the Embedded Controller Status register and
generating an SCI signal (due to IBF=0).

The Embedded Controller clears the Burst bit of the Embedded Controller
Status Register.

.. _burst-disable-embedded-controller-bd_ec-0x83:

Burst Disable Embedded Controller, BD_EC (0x83)
###################################################

This command byte releases the embedded controller from a previous burst
enable command and allows it to resume normal processing. This command
is sent by OSPM or system management interrupt handler after it has
completed its entire queued command sequence to the embedded controller.

.. _query-embedded-controller-qr_ec-0x84:

Query Embedded Controller, QR_EC (0x84)
###############################################

OSPM driver sends this command when the SCI_EVT flag in the EC_SC
register is set. When the embedded controller has detected a system
event that must be communicated to OSPM, it first sets the SCI_EVT flag
in the EC_SC register, generates an SCI, and then waits for OSPM to send
the query (QR_EC) command. OSPM detects the embedded controller SCI,
sees the SCI_EVT flag set, and sends the query command to the embedded
controller. Upon receipt of the QR_EC command byte, the embedded
controller places a notification byte with a value between 0-255,
indicating the cause of the notification. The notification byte
indicates which interrupt handler operation should be executed by OSPM
to process the embedded controller SCI. The query value of zero is
reserved for a spurious query result and indicates "no outstanding
event."

