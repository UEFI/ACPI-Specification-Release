.. _hardware-errors-and-error-sources:

Hardware Errors and Error Sources
-------------------------------------------

A hardware error is a recorded event related to a malfunction of a
hardware component in a computer platform. The hardware components
contain error detection mechanisms that detect when a hardware error
condition exists. Hardware errors can be classified as either corrected
errors or uncorrected errors as follows:

-  A corrected error is a hardware error condition that has been
   corrected by the hardware or by the firmware by the time the OSPM is
   notified about the existence of the error condition.
-  An uncorrected error is a hardware error condition that cannot be
   corrected by the hardware or by the firmware. Uncorrected errors are
   either fatal or non-fatal.
-  A fatal hardware error is an uncorrected or uncontained error
   condition that is determined to be unrecoverable by the hardware.
   When a fatal uncorrected error occurs, the system is restarted to
   prevent propagation of the error.
-  A non-fatal hardware error is an uncorrected error condition from
   which OSPM can attempt recovery by trying to correct the error. These
   are also referred to as correctable or recoverable errors.

Central to APEI is the concept of a hardware error source. A hardware
error source is any hardware unit that alerts OSPM to the presence of an
error condition. Examples of hardware error sources include the
following:

-  Processor machine check exception (for example, MC#)
-  Chipset error message signals (for example, SCI, SMI, SERR#, MCERR#)
-  I/O bus error reporting (for example, PCI Express root port error
   interrupt)
-  I/O device errors

A single hardware error source might handle aggregate error reporting
for more than one type of hardware error condition. For example, a
processor's machine check exception typically reports processor errors,
cache and memory errors, and system bus errors.

A hardware error source is typically represented by the following:

-  One or more hardware error status registers.
-  One or more hardware error configuration or control registers.
-  A signaling mechanism to alert OSPM to the existence of an error
   condition.

In some situations, there is not an explicit signaling mechanism and
OSPM must poll the error status registers to test for an error
condition. However, polling can only be used for corrected error
conditions since uncorrected errors require immediate attention by OSPM.

