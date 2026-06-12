.. _processor-power-management:

Processor Power Management
------------------------------------

To further save power in the Working state, the OS puts the CPU into
low-power states (C1, C2, and C3) when the OS is idle. In these
low-power states, the CPU does not run any instructions, and wakes when
an interrupt, such as the OS scheduler's timer interrupt, occurs.

The OS determines how much time is being spent in its idle loop by
reading the ACPI Power Management Timer. This timer runs at a known,
fixed frequency and allows the OS to precisely determine idle time.
Depending on this idle time estimate, the OS will put the CPU into
different quality low-power states (which vary in power and latency)
when it enters its idle loop.

The CPU states are defined in detail in :ref:`processor-configuration-and-control` 

