.. highlight:: none

.. _nvdimm-devices:

NVDIMM Devices
---------------

.. _nvdimm-devices-overview:

Overview
#########

In order to handle NVDIMMs, the OS must first be able to detect and
enumerate the NVDIMMs. To facilitate the plug and play discovery of
NVDIMM and driver loading, ACPI namespace devices are used.


.. _nvdimm-root-device:

NVDIMM Root Device
####################

The NVDIMM root device is represented by an ACPI namespace device with an _HID of "ACPI0012" (see :numref:`hid-hardware-id` and :numref:`acpi-device-ids`). If the platform supports NVDIMMs, then platform firmware shall report one NVDIMM root device in the \SB scope (see :numref:`predefined-root-namespaces`). This device allows the OS to trigger enumeration of NVDIMMs through NFIT (see :numref:`nvdimm-firmware-interface-table-nfit-table`) at boot time and re-enumeration at root level via the :numref:`fit-firmware-interface-table` during runtime.

For each NVDIMM present or intended to be supported by platform,
platform firmware also exposes an NVDIMM device (see :numref:`nvdimm-device`)
under the NVDIMM root device.


.. _nvdimm-device:

NVDIMM Device
###############

Each NVDIMM is represented by an ACPI namespace device under the NVDIMM root device (see :numref:`nvdimm-root-device`) with an \_ADR (see :numref:`adr-address`) containing the NFIT Device Handle.

The NFIT Device Handle is constructed as follows:

-  Bits [3:0] DIMM number within the memory channel
-  Bits [7:4] memory channel number within the memory controller
-  Bits [11:8] memory controller ID within the socket
-  Bits [15:12] socket ID within the node controller, if any
-  Bits [27:16] node controller ID, if any
-  Bits [31:28] Reserved

:numref:`nvdimm-device-notification-values` defines NVDIMM Device Notification Values for an NVDIMM device.

Information about the Label Storage Area on the NVDIMM is provided by the _LSI (see :numref:`lsi-label-storage-information`) method. The OSPM uses the methods _LSR (see :numref:`lsr-label-storage-read`) and _LSW (see :numref:`lsw-label-storage-write`) to read and write to the Label Storage Area. The format of the Label Storage Area data is defined in UEFI.


.. _nvdimm-devices-example:

Example
#########

An example name space is shown below for a platform containing one
NVDIMM:

.. Code-block::

   Scope (\_SB){
   Device (NVDR)                    // NVDIMM root device
   {
      Name (_HID, "ACPI0012")
      Method (_STA) {...}
      Method (_FIT) {...}
      Method (_DSM, ...) {
      ...
      }
      Device (NVD)                  // NVDIMM device
      {
         Name(_ADR, h)              //where h is NFIT Device Handle for this NVDIMM
         Method (_DSM, ...) {
         ...
         }
      }
   }
   }

.. _loading-nvdimm-drivers:

Loading NVDIMM drivers
########################

While using ACPI namespace devices allows for OS handling of NVDIMMs in
a standard manner, the format of the address ranges described by this
scheme may still vary depending on the vendor (or even different NVDIMM
version of the vendor). For example, the command and status values
supported by a Block Control Window are vendor specific and possibly
even vary for a given vendor.

The NVDIMM Control Region Structure (see :numref:`nvdimm-control-region-structure`) includes a Vendor ID, Device ID, and Revision ID. Because an NVDIMM could be a combination device consisting of different region types (e.g. Persistent Memory and Block), a Region Format Interface Code is also included to indicate the region type as well as the specific implementation within that type. This allows for variability across vendors as well as within vendor offerings.

These fields enable loading of drivers for managing the NVDIMM as well
as for handling the address ranges supported by the NVDIMM. The Region
Format Interface Code is used to load generic drivers for the following:
management driver, persistent memory driver and block driver. A vendor
specific driver for each of the above can be loaded by matching on
Vendor ID, Device ID and Revision ID (in addition to the Region Format
Interface Code).

Region Format Interface Code requirements shall be met by all compliant
NVDIMMs. Any Vendor specific extensions are only allowed to extend on
top of the Region Format Interface Code requirements.

It is assumed that the OSPM is capable of loading the Region Format
Interface Code specific driver or vendor specific drivers based on such
discovery. This scheme is as shown in the following figure.


.. figure:: Images/ACPIdefined_Devices_and_DeviceSpecificObjects-9.png
   :name: vendordevice-specific-driver-loading
   :scale: 80 %

   **Vendor/Device Specific Driver Loading**
   

The Subsystem Vendor ID, Subsystem Device ID and Subsystem Revision ID
fields allow selection of specific solution provider drivers that may
span across devices from multiple vendors.


.. _hot-plug-support:

Hot Plug Support
##################

The NVDIMM memory hot plug representation of the ACPI Name Space is
described in this section. The NVDR device is the NVDIMM root device,
the NVD1 and NVD2 are NVDIMM devices, the MEM0 is memory module device
corresponding to the NVD1 and NVD2 devices. The \_FIT method under NVDR
device returns all NFIT entries including the hot added devices.

.. Code-block::

   Device (NVDR)                       // Root device
   {
      Name (_HID, "ACPI0012")
      Method (_STA) {...}
      Method (_FIT) {...}
      Method (_DSM, ...) {
      ...
      }
         Device (NVD1)                 // NVDIMM1
         {
            Name(_ADR, h1)             // where h1 is NFIT Device Handle for this NVDIMM1
            Method (_DSM, ...) {
            ...
            }
      }
      Device (NVD2)                    // NVDIMM2
      {
            Name(_ADR, h2)             // where h2 is NFIT Device Handle for this NVDIMM2
            Method (_DSM, ...) {
            ...
            }
      }
   }
   
   Device (MEM0)                       // Memory module
   {
      Name (_HID, EISAID ("PNP0C80"))
      Method (_STA) {...}
      Method (_CRS) {...}
   }
   
   Scope (\_GPE)
   {
      Method (_L00) {
         Notify (\_SB.NVDR, 0x80)      // Notify to NVDIMM root device
         Notify (\_SB.MEM0, 1)         // Device Check to Memory Module
      }
   }

Hot Plugged memory is indicated to OS using ACPI Name Space device with
PNPID of PNP0C80. The NFIT entries created by the hot plug NVDIMM are
communicated by the ACPI Name Space device with ACPI0012.

NVDIMM hot add flow:

1. Prior to hot add of the NVDIMM, the corresponding ACPI Name Space
   devices, NVD1, NVD2 return an address from \_ADR object (NFIT Device
   handle) which does not match any entries present in NFIT (either the
   static or from \_FIT) indicating that the corresponding NVDIMM is not
   present. Further ACPI Name Space Device MEM0 returns \_STA status of
   0 indicating that the devices are not present, not enabled and not
   functioning.
2. On hot add:

      a.  Send Notify 0x80 to NVDR to cause NVDIMM bus driver to enumerate all
      the devices under the root hierarchy

      b.  NVDIMM bus driver evaluates the \_FIT method under the NVDR device
      and identifies the changes to the NVDIMM devices present (by
      identifying new NFIT Device handles that have been added).

      c.  NVDIMM bus driver now finds matching entries for addresses returned
      by _ADR objects of NVD1 and NVD2 and loads the corresponding
      drivers.

      d.  Send Notify Device Check to MEM0 to cause re-enumeration of device
      causing the memory manager to add \_CRS range to the memory pool.

3. MEM0 will now report all the memory ranges now created and made visible.


.. _nvdimm-root-device-_dsms:

NVDIMM Root Device _DSMs
##########################

A device specific method (_DSM) for an NVDIMM root device is described below.


.. _input-parameters:

Input Parameters:
$$$$$$$$$$$$$$$$$$$

Arg0 - *UUID* (set to 2f10e7a4-9e91-11e4-89d3-123b93f75cba)

Arg1 - *Revision ID* (set to 1)

Arg2 - *Function Index*


.. list-table:: **NVDIMM Root Device Function Index**
   :name: nvdimm-root-device-function-index
   :widths: auto
   
   *
     - **Function Index**
     - **Description**
   *
     - 0
     - Query command implemented (see :numref:`dsm-device-specific-method`)
   *
     - 1
     - Query Address Range Scrub (ARS) Capabilities (see :numref:`function-index-1-query-ars-capabilities`)
   *
     - 2
     - Start Address Range Scrub (ARS) (see :numref:`function-index-2-start-ars`)
   *
     - 3
     - Query Address Range Scrub (ARS) Status (see :numref:`function-index-3-query-ars-status`)
   *
     - 4
     - Clear Uncorrectable Error (see :numref:`function-index-4-clear-uncorrectable-error`)
   *
     - 5
     - Translate SPA
   *
     - 6
     - Reserved
   *
     - 7
     - ARS Error Inject
   *
     - 8
     - ARS Error Inject Clear
   *
     - 9
     - ARS Error Inject Status Query
   *
     - 0xA
     - Query ARS Error Inject Capabilities
   *
     - 0xB - 0xFFFF
     - Reserved


Arg3 - a package containing parameters for the function specified by the
*UUID*, *Revision ID*, and *Function Index*. The layout of the package for each
command along with the corresponding output is illustrated in the
following tables. The input and output package are a list of bytes (Buffer).


.. _address-range-scrubbing-ars-overview:

Address Range Scrubbing (ARS) Overview
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

ARS allows the platform to communicate memory errors to system software.
This capability allows system software to prevent accesses to addresses
with uncorrectable errors in memory.

The ARS functions are system scope and are not specific to a single
NVDIMM, i.e., they manage all NVDIMMs present in the system.

The **Query ARS Capabilities** function indicates if ARS is supported for an
address range and to discover system-wide attributes, such as the
maximum amount of data that can be returned from a **Query ARS Status**
function and whether the platform provides an asynchronous ACPI
notification that a new uncorrectable error has been discovered.

Only one scrub can be in progress system wide at any given time. OSPM
should first issue a **Query ARS Status** function and ensure no ARS is in
progress before issuing a **Start ARS** function. If a successful status is
returned, the extended status of the **Query ARS Status** function indicates
to OSPM one of the following:

-  An ARS has been completed and ARS results are returned. These results
   should be processed by OSPM before issuing another **Start ARS**
   function. When a new address range scrub operation is started, the
   previous ARS results are lost.
-  An ARS is in progress and no ARS results are returned. A **Start ARS**
   function fails while an ARS is in progress. OSPM should periodically
   issue **Query ARS Status** functions until the ARS is no longer in
   progress.
-  There has been no ARS since the platform was booted so there are no
   ARS results returned. A new **Start ARS** function may be issued.
-  An ARS stopped prematurely and partial results are returned. If the
   platform has more data to return than will fit in the Max Query ARS
   Status Output Buffer Size (see :numref:`function-index-1-query-ars-capabilities`). 
   OSPM may issue **Start ARS** and **Query ARS Status** functions in a loop and
   retrieve all of the ARS Error Records, modifying the ARS Start SPA
   Address and length with each iteration.

If a **Start ARS** function is issued, the OSPM provides the ARS Start SPA
Address and ARS Length for the range to be scrubbed. If the previous ARS
stopped prematurely, these fields should be set to the values from the
Restart ARS Start SPA Address and Restart ARS Length from the previous
**Query ARS Status** output buffer. For any **Start ARS** function, OSPM may
optionally set the Flags Bit[0] to indicate to the platform that the ARS
is a priority and may cause delays in other processing, such as when
booting. The output from a successful **Start ARS** function provides an
estimated time for the scrub to complete as a hint to the OSPM regarding
when to issue a **Query ARS Status** function.

As indicated in the **Query ARS Capabilities** function output, a platform
may issue the asynchronous event notification 0x81 (Unconsumed
Uncorrectable Memory Error Detected Notification) when new uncorrectable
errors are detected. Upon receiving the notification, the OSPM may
decide to issue a **Start ARS** with Flags Bit [1] set to prepare for the
retrieval of existing records and issue the **Query ARS Status** function to
retrieve the records. The OSPM can pass the entire range of persistent
memory as 'ARS Start SPA Address' and 'ARS Length' for **Start ARS**, even
if the persistent memory range is not contiguous. Alternatively, the
OSPM may decide to ignore event notification 0x81. If the memory range
is accessed before OSPM can process the ARS data, default platform error
handing sequences, such as Machine Check, may occur.

Platforms may support the ability for OSPM to clear an error previously
reported from an ARS. OSPM should only issue the **Clear Uncorrectable Error** 
function for a memory address range if that the address range has
been retired from further use or if valid error-free data is written to
the range before those locations are read. If the **Clear Uncorrectable Error** 
function is not supported by the platform or if a **Clear Uncorrectable Error** 
function for an address range fails, the OSPM should
continue to prevent accesses to the address ranges.

The ARS related functions use the following convention for the Status
and Extended Status fields.


.. _address-range-scrub-ars-error-injection-overview:

Address Range Scrub (ARS) Error Injection Overview
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

The expected OSPM ARS Error Injection flow is:

#. Inject an error with ARS Error Inject.
#. Optionally and if ARS Unconsumed Uncorrectable Memory Error Detected
   Notification is supported by the host, system firmware triggers an
   ACPI NVDIMM root device notification 0x81 for the OSPM.
#. Use Start ARS with Flags Bit[1] set for OSPM acknowledgment of the
   notification to system firmware and use ARS Query Status to query ARS
   status.
#. Optionally, use ARS Error Inject Status Query to query the error
   injected ranges.
#. Use ARS Error Inject Clear to clear the ARS error injected ranges.
   Until the error is cleared, system firmware will report the error in
   the ARS Query Status output buffer.


.. list-table:: **Status and Extended Status Field Generic Interpretations**
   :name: status-and-extended-status-field-generic-interpretations
   :widths: 10 20 70

   *
     - **Bytes**
     - **Field Name**
     - **Description**
   *
     - 1-0
     - Status
     - 
	   | 0 - Success  
	   | 1 - Function Not Supported  
	   | 2 - Invalid Input Parameters  
	   | 3 - Hardware Error  
	   | 4 - Retry Suggested; it is up to the OSPM regarding the number of retries to perform.  
	   | 5 - Error - Unknown Reason  
	   | 6 - Function-Specific Error Code  
	   | 7 - FFFFh Reserved for errors
   *
     - 3-2
     - Extended Status
     - Function Specific

.. Note:: If Status is nonzero, the Output Buffer for all the functions in the :ref:`dsm-device-specific-method` is limited to only the Status and Extended Status fields.


.. _function-index-1-query-ars-capabilities:

Function Index 1 - Query ARS Capabilities
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

This function provides ARS capabilities for a given address range. The
format of the input and output for this function is given below.

.. _function-input:

Function Input
%%%%%%%%%%%%%%%

.. list-table:: **Query ARS Capabilities - Input Buffer**
   :name: query-ars-capabilities-input-buffer
   :widths: 20 10 10 60

   *
     - **Field**
     - **Byte Length**
     - **Byte Offset**
     - **Description**
   *
     - ARS Start SPA Address
     - 8
     - 0
     - Starting of System Physical Address of ARS
   *
     - ARS Length
     - 8
     - 8
     - 


.. _function-output:

Function Output
%%%%%%%%%%%%%%%%%

.. list-table:: **Query ARS Capabilities - Output Buffer**
   :name: query-ars-capabilities-output-buffer
   :class: longtable
   :widths: 20 10 10 60

   *
     - **Field**
     - **Byte Length**
     - **Byte Offset**
     - **Description**
   *
     - Status
     - 2
     - 0
     - Defined in :ref:`status-and-extended-status-field-generic-interpretations`. All other fields in this structure are Reserved if Status is not set to 0 (i.e., Success).
   *
     - Extended Status
     - 2
     - 2
     - | Bit[0] - If set to 1, indicates scrub of Volatile Memory is supported. Volatile memory is any region that is not marked as Persistent Memory in UEFI or in an ACPI Address Range Type.
       | Bit[1] - If set to 1, indicates scrub of Persistent Memory is supported. Persistent Memory is any region that has one of the following memory range types:  -  UEFI memory type of EfiPersisten tMemory -  Any UEFI memory type that has the EFI_MEMORY_N V memory attribute set -  ACPI Address Range Type of AddressRange PersistentMemory
       | Bits[15:2] - Reserved
   *
     - Max Query ARS Status Output Buffer Size
     - 4
     - 4
     - In bytes.  Maximum size of buffer (including the Status and Extended Status fields) returned by the Query ARS Status function. This can be used to calculate the maximum number of ARS Error Records that are supported.  This value shall be a constant for the platform, independent of the input SPA range. As long as a valid input SPA range is specified, the value returned for this shall always be the same.
   *
     - Clear Uncorrectable Error Range Length Unit Size
     - 4
     - 8
     - In bytes.  This field describes the uncorrectable error clearing unit  size. This value shall be a power of two.  The Clear Uncorrectable Error Range Length argument to the Clear Uncorrectable Errors LSM function shall be an integer multiple of this unit size.  The Query ARS Status ARS Error Record Format "Length" field shall be an integer multiple of this unit size.  This value shall be a constant for the platform, independent of the input SPA range.
   *
     - Flags
     - 2
     - 12
     - | Bit[0] - Unconsumed Uncorrectable Memory Error Detected Notification flag. If set to 1, indicates platform supports the ACPI NVDIMM Root Device Unconsumed Error Notification (0x81) as described in nvdimm-root-device-notification-values. If set to 0, the platform doesn't support this notification mechanism.
       | Bit[1] - ARS Stopped Notification flag. If set to 1, indicates the platform supports ARS Stopped Notification (0x82) as described in :ref:`nvdimm-root-device-notification-values`. If set to 0, the platform does not support this notification.
       | Bit[15-2] - Reserved.
   *
     - Reserved
     - 2
     - 14
     - 


.. _function-index-2-start-ars:

Function Index 2 - Start ARS
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

The Start ARS function triggers an Address Range Scrub for the given
range of memory. Address scrubbing can be done for volatile memory,
persistent memory, or both. For the given input ARS Start SPA and
length, there may be one or more ranges, including gaps between them for
the given Type parameter.

.. _function-input-1:

Function Input
%%%%%%%%%%%%%%%%

.. list-table:: **Start ARS - Input Buffer**
   :name: start-ars-input-buffer
   :widths: 20 10 10 60

   *
     - **Field**
     - **Byte Length**
     - **Byte Offset**
     - **Description**
   *
     - ARS Start SPA Address
     - 8
     - 0
     - In bytes
   *
     - ARS Length
     - 8
     - 8
     - In bytes
   *
     - Type
     - 2
     - 16
     - | Bit[0] - If set to 1, Scrub Volatile Memory
       | Bit[1] - If set to 1, Scrub Persistent Memory
       | Bits[15:2] Reserved - Note: If the range provided includes both volatile and persistent sub-ranges, only the types indicated here will be scrubbed.
   *
     - Flags
     - 1
     - 18
     - | Bit[0] - If set to 1 specifies that the platform may cause delays in processing other operations while performing the ARS (e.g., for use during system boot). If set to 0 specifies that the platform shall not cause delays in processing other operations while performing the ARS (e.g., for use during run time).
       | Bit[1]: If set to 1 the firmware shall return data from a previous scrub, if any, without starting a new scrub. If set to 0 firmware shall start a new ARS.
   *
     - Reserved
     - 5
     - 19
     - 

.. _function-output-1:

Function Output
%%%%%%%%%%%%%%%%%

.. list-table:: **Start ARS - Output Buffer**
   :name: start-ars-output-buffer
   :widths: 20 10 10 60

   *
     - **Field**
     - **Byte Length**
     - **Byte Offset**
     - **Description**
   *
     - Status
     - 2
     - 0
     - 6 - ARS already in progress  All other values defined in :ref:`status-and-extended-status-field-generic-interpretations`
   *
     - Extended Status
     - 2
     - 2
     - Reserved
   *
     - Estimated Time for Scrub
     - 4
     - 4
     - In seconds  Estimated time to scrub the given address range.


.. _function-index-3-query-ars-status:

Function Index 3 - Query ARS Status
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

The *Query ARS Status* command allows software to get the status of ARS.

If the platform supports ARS error injection, then it shall also include
injected errors as part of its payload.

Function Input
%%%%%%%%%%%%%%%

None

Function Output
%%%%%%%%%%%%%%%

.. list-table:: **Query ARS Status - Output Buffer**
   :name: query-ars-status-output-buffer
   :widths: 20 10 10 60

   *
     - **Field**
     - **Byte Length**
     - **Byte Offset**
     - **Interpretation**
   *
     - Status
     - 2
     - 0
     - Defined in :ref:`status-and-extended-status-field-generic-interpretations`
   *
     - Extended Status
     - 2
     - 2
     - | 0 - ARS complete
       | 1 - ARS in progress. Any returned ARS data shall be all zeros.
       | 2 - No ARS performed for current boot. Any returned ARS data shall be all zeros.
       | 3 - ARS Stopped Prematurely - This may occur when the implementation reaches the maximum number of errors that can be reported.
       | 4 ..0xFFFF- Reserved. Any returned ARS Data shall be all zeros.
   *
     - ARS Data
     - Varies
     - 4
     - See *ARS Data*. 


The output SPA range return indicates the scope of the ARS scrub for the specified type.

.. list-table:: **ARS Data**
   :name: ars-data
   :widths: 20 10 10 60

   *
     - **Field**
     - **Byte Length**
     - **Byte Offset**
     - **Interpretation**
   *
     - Output (Size)
     - 4
     - 0
     - Size of Output Buffer in bytes, including this field.
   *
     - Start SPA
     - 8
     - 4
     - In bytes
   *
     - Length
     - 8
     - 12
     - In bytes  ARS performed range is from Start SPA to Start SPA + Length
   *
     - Restart ARS Start SPA Address
     - 8
     - 20
     - Starting SPA to restart the ARS if Status is Success and Extended Status was reported as ARS Stopped Prematurely. The value specified here is used without modification as the ARS Start SPA Address when calling Start ARS to continue an ARS that stopped prematurely before completing the requested ARS Length.  Note: It is not required to continue an ARS that has stopped prematurely.
   *
     - Restart ARS Length
     - 8
     - 28
     - SPA Length to restart the ARS if Status is Success and Extended Status was reported as ARS Stopped Prematurely. The value specified here is used without modification as the ARS Length when calling Start ARS to continue an ARS that stopped prematurely before completing the requested ARS Length.
   *
     - Type
     - 2
     - 36
     - | Bit[0] - Volatile Memory range if set to 1
       | Bit[1] - Persistent Memory range if set to 1. If both bit[0] and bit[1] are set, both Persistent Memory and volatile memory are in this range.
       | Bits[15:2] - Reserved
   *
     - Flags
     - 2
     - 38
     - | Bit[0] - If set to 1, indicates an overflow condition has occurred. This means that more errors were reported in the error log than will fit in the maximum total buffer size of Max Query ARS Status Data Size from the Query ARS Capabilities. The returned Extended Status should be ARS Stopped Prematurely when this bit is set to 1.
       | Bits[15:1] Reserved
   *
     - Number of Error Records
     - 4
     - 40
     - Number of ARS Error Record structures reported
   *
     - ARS Error Records
     - Varies
     - 44
     - See the next table below for the the format of the ARS error record.


.. list-table:: **ARS Error Record Format**
   :name: ars-error-record-format
   :widths: 20 10 10 60

   *
     - **Field**
     - **Byte Length**
     - **Byte Offset**
     - **Description**
   *
     - NFIT Handle
     - 4
     - 0
     - NFIT Handle indicates the specific NVDIMM at Start SPA of Error Location (offset 8)
   *
     - Reserved
     - 4
     - 4
     - Reserved
   *
     - Start SPA of Error Location
     - 8
     - 8
     - Start of System Physical Address of the error.
   *
     - Length
     - 8
     - 16
     - Length indicates the consecutive bytes from Start SPA of Error Location that are in error. Due to interleaving, the range covered by Start SPA of Error Location and Length may include addresses that are present in other NVDIMMs in an interleave set.  In case of overflow, the address range indicated by Start SPA of Error Location and Length will cover the NVDIMM interleave set that is impacted by the error.  The range covered by Start SPA of Error Location and Length may exceed the requested scrub range due to platform limitations.


.. _function-index-4-clear-uncorrectable-error:

Function Index 4 - Clear Uncorrectable Error
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

The Clear Uncorrectable Error Function allows system software to clear
uncorrectable errors from the NVDIMM based on System Physical Address
(SPA). Uncorrectable errors reported by the Query ARS Status function
can be cleared utilizing this mechanism.

For each uncorrectable error range length covered by the specified SPA
range that contains an uncorrectable error, platform software shall
clear the error and may modify the data at those addresses. For each
uncorrectable error range length covered by the specified SPA range that
does not contain an uncorrectable error, platform software shall do
nothing.

The Clear Uncorrectable Error SPA Range Base shall be aligned to the
Clear Uncorrectable Error Range Length Unit Size and the Clear
Uncorrectable Error Range Length must be an integer multiple of the
Clear Uncorrectable Error Range Length Unit Size. The Clear
Uncorrectable Error request shall result in an Invalid Parameter error
status if these rules are not followed.

Attempting to clear an error with a range length that overruns the end
of a region shall result in an Invalid Parameter error status.

Attempting to clear an error with a range length that is greater than
the range of uncorrectable errors is not considered a failure.

Attempting to clear an error from an address that does not currently
have an uncorrectable error is not considered a failure.

.. Note:: The data contained in the locations that are cleared with this 
   command are indeterminate. Care must be taken when using this command
   since once the error has been cleared, subsequent reads of those
   cleared locations will cause silent data corruption if software is
   unaware that the original contents were lost. Software should only
   utilize this command if it can guarantee that the locations have been
   retired from further use or will be written with valid data before
   the locations are read.

OSPM may call **Clear Uncorrectable Error** on an ARS error range that was
injected via the ARS Error Inject function. If the platform supports
this, it should ultimately treat it as if the **ARS Error Inject Clear**
function was called. If the platform does not support this, it should
fail with an Invalid Input Parameter error.


.. _function-input-3:

Function Input
%%%%%%%%%%%%%%%%

.. list-table:: **Clear Uncorrectable Error - Input Buffer**
   :name: clear-uncorrectable-error-input-buffer
   :widths: 20 10 10 60

   *
     - **Field**
     - **Byte Length**
     - **Byte Offset**
     - **Description**
   *
     - Clear Uncorrectable Error SPA Range Base
     - 8
     - 0
     - In bytes  Starting location from which to clear the uncorrectable error. This address should be aligned to the Clear Uncorrectable Error Range Length Unit Size reported in the Query ARS Capabilities function (see *Function Index 1 - Query ARS Capabilities*.
   *
     - Clear Uncorrectable Error Range Length
     - 8
     - 8
     - In bytes  Length of the region to clear the uncorrectable error from. This length should be an integer multiple of the Clear Uncorrectable Error Range Length Unit Size reported in the Query ARS Capabilities function (see *Function Index 1 - Query ARS Capabilities*).


.. _function-output-3:

Function Output
%%%%%%%%%%%%%%%%

.. list-table:: **Clear Uncorrectable Error - Output Buffer**
   :name: clear-uncorrectable-error-output-buffer
   :widths: 20 10 10 60

   *
     - **Field**
     - **Byte Length**
     - **Byte Offset**
     - **Description**
   *
     - Status
     - 2
     - 0
     - Defined in :ref:`status-and-extended-status-field-generic-interpretations`. 
   *
     - Extended Status
     - 2
     - 2
     - Reserved
   *
     - Reserved
     - 4
     - 4
     - Reserved
   *
     - Cleared Uncorrectable Error Range Length
     - 8
     - 8
     - The range of errors actually cleared by the platform, starting from the requested Clear Uncorrectable Error SPA Range Base. This length shall be an integer multiple of the Clear Uncorrectable Error Range Length Unit Size reported in the Query ARS Capabilities function (see *Function Index 1 - Query ARS Capabilities* Note: This range length may be smaller than the length requested by the input range length.


.. _function-index-5-translate-spa:

Function Index 5 - Translate SPA
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

This command instructs the platform to translate the requested System
Physical Address (SPA) in to one or more NVDIMM devices consisting of an
NFIT Device Handle and Device Physical Address (DPA) on that device.

-  The SPA address to translate must lie within one of the SPA ranges
   described in the NFIT System Physical Address Range table.
-  For non-mirrored interleave sets, the SPA address will translate to a
   single NVDIMM and single DPA.
-  For a HW mirrored interleave set, the Flags Bit[0] - Mirrored SPA
   Location bit is set and all NVDIMM Devices the SPA translates to are
   included in the returned NVDIMM Device List.


Function Input
%%%%%%%%%%%%%%%

The following table outlines the expected input payload for this
command.

.. list-table:: **Translate SPA - Input Payload Format**
   :name: translate-spa-input-payload-format
   :widths: 20 10 10 60

   *
     - **Field**
     - **Byte Length**
     - **Byte Offset**
     - **Description**
   *
     - SPA
     - 8
     - 0
     - System Physical Address to translate. This is a byte aligned address and all bits are considered valid. No masking or shifting occurs.


Function Output
%%%%%%%%%%%%%%%%%

The following tables outline the expected output payload for this command.

.. list-table:: **Translate SPA - Output Payload Format**
   :name: translate-spa-output-payload-format
   :widths: 20 10 10 60

   *
     - **Field**
     - **Byte Length**
     - **Byte Offset**
     - **Description**
   *
     - Status
     - 2
     - 0
     - Defined in :ref:`status-and-extended-status-field-generic-interpretations`. If the SPA does not lie within one of the SPA ranges described in the NFIT System Physical Address Range table, a status of 2, Invalid Input Parameter, is returned. All other fields in this structure are Reserved if Status is not set to 0 (i.e., Success).
   *
     - Extended Status
     - 2
     - 2
     - Extended Status Field (Vendor Defined)
   *
     - Flags
     - 1
     - 4
     - Bit[0] - Mirrored SPA Location - If set to 1, indicates the SPA location maps to one or more NVDIMMs that are mirrored together and contributing to a single SPA range.  All NVDIMMs currently contributing to the HW Mirror shall be reported and the Number of NVDIMMs shall report all of the devices in the Mirrored SPA range.
   *
     - Reserved
     - 3
     - 5
     - Must be 0
   *
     - Translated Length
     - 8
     - 8
     - The number of bytes the returned SPA translation applies to. The SPA range defined by the input SPA + output Translated Length -1 will yield an address translation with a constant Translated NVDIMM Device List containing a constant set of NFIT Device Handles.
   *
     - Number of NVDIMMs
     - 4
     - 16
     - The number of NVDIMM devices being returned in the list of Translated NVDIMM Devices. This is typically 1 for a given SPA location but for Mirrored SPA Locations, it is possible to have multiple NVDIMMs that provide the same SPA.
   *
     - Translated NVDIMM Device List
     - Varies
     - 20
     - List of one or more Translated NVDIMM Devices

.. _translated-nvdimm-device:

Translated NVDIMM Device
%%%%%%%%%%%%%%%%%%%%%%%%%%

.. list-table:: **Translate SPA - Translated NVDIMM Device List Output Payload Format**
   :name: translate-spa-translated-nvdimm-device-list-output-payload-format
   :widths: 20 10 10 60

   *
     - **Field**
     - **Byte Length**
     - **Byte Offset**
     - **Description**
   *
     - NFIT Device Handle
     - 4
     - 0
     - Handle to physical NVDIMM that the SPA maps to. This handle can be utilized to retrieve other NFIT table data that further describes the physical device.
   *
     - Reserved
     - 4
     - 4
     - Returned as zero
   *
     - DPA
     - 8
     - 8
     - Device Physical Address that the SPA translates to.


.. _function-index-7---ars-error-inject:

Function Index 7 - ARS Error Inject
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

ARS Error Inject allows the injection of an error for the memory range
in the defined input payload. Input is a package containing a single
buffer, where the buffer is formatted as shown in :ref:`ars-error-inject-input-format`.

Input (Arg3)
%%%%%%%%%%%%%

.. list-table:: **ARS Error Inject - Input Format**
   :name: ars-error-inject-input-format
   :widths: 20 10 10 60

   *
     - **Field**
     - **Byte Length**
     - **Byte Offset**
     - **Description**
   *
     - ARS Error Inject SPA Range Base
     - 8
     - 0
     - Starting location from which to inject the error.
   *
     - ARS Error Inject SPA Range Length
     - 8
     - 8
     - In bytes  Length of the region to inject the error from.  If Length makes the range cross NVDIMM SPA ranges, the system firmware implementation may report more than one ARS error record in the output buffer of the ARS Query Status \_DSM function.
   *
     - ARS Error Inject Options
     - 1
     - 16
     - | Bit 0: Unconsumed Uncorrectable Memory Error Detected Notification. Set to 1 Firmware shall notify the OSPM. Set to 0 the notification will not occur.
       | Bit 1: Force Overflow. Set to 1 to trigger a Query ARS Status overflow condition with this range. A value of 0 is ignored. See below for details.
       | Bit 2: Persistent Error. Set to 1 to persist this error across reboots. These are uncorrectable errors injected to specified memory locations. Set to 0 to ensure this error is cleared on reboot.
       | Bits 7-3: Reserved.

OSPM can trigger a Query ARS Status overflow condition by setting the
Force Overflow bit (bit 1) in the ARS Error Inject Options in the input
structure.

If the Force Overflow bit is set to 0 then the platform may still
trigger an overflow condition if necessary (e.g. the number of error
records to return from Query ARS Status exceeds Query ARS Status Data
Size).

The typical sequence to force an overflow condition is as follows:

   1. OSPM calls ARS Error Inject to inject an error for a particular range
   and sets the following fields in the input structure:

         a. ARS Error Inject Options bit 0 to 0 so that the Unconsumed
         Uncorrectable Memory Error Detected notification does not occur for this
         range.

         b. ARS Error Inject Options bit 1 set to 1 to indicate system firmware
         should force an overflow condition when it encounters this range.

   2. OSPM injects a second error with ARS Error inject, setting ARS Error
   Inject Options bit 0 to 1 and clearing bit 1 to 0.

   3. System firmware notifies the OSPM of the new errors with the
   Unconsumed Uncorrectable Memory Error Detected notification.
   
   4. OSPM calls Query ARS Status in response to the notification.

   5. When system firmware encounters the first injected range, it sees
   that ARS Error Inject Options bit 1 was set and sets Flags bit 0 to 1 in
   the output ARS Data to indicate an overflow condition. System firmware
   also sets the Restart ARS Start SPA Address and Restart ARS Length
   accordingly.

   6. OSPM calls Start ARS with the following fields set in the input
   structure:

         a. Flags bit 1 set to 1 to indicate it does not want to initiate a new
         scrub.

         b. ARS Start SPA Address set to the Restart ARS Start SPA Address from
         the Query ARS Status output.

         c. ARS Length set to the Restart ARS Length from the Query ARS Status
         output.

   7. OSPM calls Query ARS Status.

   8. System firmware returns the second injected range.

When the Persistent Error bit is set, the error range and the ARS Error
Inject Options bits should persist across reboots.

.. _output:

Output
%%%%%%%%

Return Value for this function is a buffer formatted as shown in 
the table below.

.. list-table:: **ARS Error Inject - Output Format**
   :name: ars-error-inject-output-format
   :widths: 20 10 10 60
   
   *
     - **Field**
     - **Byte Length**
     - **Byte Offset**
     - **Description**
   *
     - Status
     - 2
     - 0
     - | Bytes[1-0]
       | 0 - Success
       | 1 - Not Supported. The ARS Error Inject method is not supported by the platform.
       | 2 - Invalid Input Parameters. Platform reports that the SPA range parameters passed to the ARS Error Inject method are invalid or if notification is not supported.
   *
     - Extended Status
     - 2
     - 2
     - Reserved


.. _function-index-8-ars-error-inject-clear:

Function Index 8 - ARS Error Inject Clear
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

ARS Error Clear allows the clearing of the injected error state in the
persistent memory range in the defined input payload.

Input (Arg3)
%%%%%%%%%%%%%

Input is a package containing a single buffer, where the buffer is
formatted as shown in the table below.

.. list-table:: **ARS Error Inject Clear - Input Format**
   :name: ars-error-inject-clear-input-format
   :widths: 40 10 10 20

   *
     - **Field**
     - **Byte Length**
     - **Byte Offset**
     - **Description**
   *
     - ARS Error Inject Clear SPA Range Base
     - 8
     - 0
     - 
   *
     - ARS Error Inject Clear SPA Range Length
     - 8
     - 8
     - In bytes

Output
%%%%%%%

Return Value for this function is a buffer formatted as shown 
in the table below.

.. list-table:: **ARS Error Inject Clear - Output Format**
   :name: ars-error-inject-clear-output-format
   :widths: 20 10 10 60

   *
     - **Field**
     - **Byte Length**
     - **Byte Offset**
     - **Description**
   *
     - Status
     - 2
     - 0
     - | Bytes[1-0]
       | 0 - Success
       | 1 - Not Supported. The ARS Error Inject Clear method is not supported by the platform.
       | 2 - Invalid Input Parameters. Platform reports that the SPA range parameters passed to the ARS Error Inject method are invalid or the specified range does not have an injected error.
   *
     - Extended Status
     - 2
     - 2
     - Reserved


.. _function-index-9-ars-error-inject-status-query:

Function Index 9 - ARS Error Inject Status Query
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

The maximum buffer size returned by the ARS Error Inject Status Query
function is the same as the Max Query ARS Status Output Buffer Size
reported by the Query ARS Capabilities function.

This ARS Error Inject Status Query allows the OSPM to list the currently
active injected errors in the persistent memory ranges presented in the
output buffer payload.

Input (Arg3)
%%%%%%%%%%%%%%

None.

Output
%%%%%%%%

Return Value for this function is a buffer, formatted as shown below.

.. list-table:: **ARS Error Inject Status Query - Output Format**
   :name: ars-error-inject-status-query-output-format
   :widths: 20 10 10 60

   *
     - **Field**
     - **Byte Length**
     - **Byte Offset**
     - **Description**
   *
     - Status
     - 2
     - 0
     - | Bytes[1-0]
       | 0 - Success.
       | 1 - Not Supported. The ARS Error Inject Status Query method is not supported by the platform.
   *
     - Extended Status
     - 2
     - 2
     - Reserved
   *
     - Injected Error Record Count
     - 4
     - 4
     - Number of Error Records in the following array of Error Records. If no ARS injected error, the Injected Error Count field is 0.
   *
     - ARS Error Inject Status Query Error Records
     - Varies
     - 8
     - See the next table below for the format of the ARS Error Inject Status Query Error Record.

.. list-table:: **ARS Error Inject Status Query - Error Record Format**
   :name: ars-error-inject-status-query-error-record-format
   :widths: 20 10 10 60

   *
     - **Field**
     - **Byte Length**
     - **Byte Offset**
     - **Description**
   *
     - ARS Error Inject Status Query Error Record SPA Range Base
     - 8
     - 0
     - Starting SPA range of an injected error.
   *
     - ARS Error Inject Status Query Error Record SPA Range Length
     - 8
     - 8
     - Length in bytes of the injected error starting at the SPA range.


.. _function-index-0xa-query-ars-error-inject-capabilities:

Function Index 0xA - Query ARS Error Inject Capabilities
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

Query ARS Error Inject Capabilities is used by software to detect the
system platforms capabilities related to injecting ARS errors.

Function Input (Arg3)
%%%%%%%%%%%%%%%%%%%%%%

None.

Function Output
%%%%%%%%%%%%%%%%%

.. list-table:: **ARS Error Inject Options Support**
   :name: ars-error-inject-options-support
   :widths: 20 10 10 60

   *
     - **Field**
     - **Byte Length**
     - **Byte Offset**
     - **Description**
   *
     - Status
     - 2
     - 0
     - Defined in :ref:`nvdimm-root-device-function-index`
   *
     - Extended Status
     - 2
     - 2
     - Reserved
   *
     - Platform Support
     - 4
     - 4
     - | Bit 0: Injected ARS Error Persistence. This bit only applies if Bit 2 of the ARS Error Inject Options Support, Persistent Error Support, is 0. If set to 1, all injected ARS errors persist across reboots and the OSPM must explicitly clear them. These are uncorrectable errors injected to specified memory locations. If set to 0, all injected ARS errors are cleared on reboot.  
       | Bits 31-1: Reserved
   *
     - ARS Error Inject Options Support
     - 1
     - 8
     - | Bit 0: Unconsumed Uncorrectable Memory Error Detected Notification Support. If set to 1, indicates system platform supports Bit 0 in the ARS Error Inject Options field in the ARS Error Inject input structure. 
       | Bit 1: Force Overflow Support. If set to 1, indicates system platform supports Bit 1 in the ARS Error Inject Options field in the ARS Error Inject input structure. 
       | Bit 2: Persistent Error Support. If set to 1, indicates system platform supports Bit 2 in the ARS Error Inject Options field in the ARS Error Inject input structure.
       | Bits 7-3: Reserved


.. _nvdimm-device-methods:

NVDIMM Device Methods
######################

The return status codes for NVDIMM device methods is described in the
following table.

.. list-table:: **NVDIMM Device Method Return Status Code**
   :name: nvdimm-device-method-return-status-code
   :widths: 20 10 10 60

   *
     - Field
     - Byte Length
     - Byte Offset
     - Description
   *
     - Status
     - 2
     - 0
     - | 0 - Success
       | 1 - Not Implemented
       | 2 - Invalid Input Parameters
       | 3 - Hardware Error
       | 4 - Retry Suggested
       | 5 - Error - Unknown Reason
       | 6 - Method Specific Error Code
       | 7 - FFFFh Reserved
   *
     - Extended Status
     - 2
     - 2
     - Method Specific


.. _nch-get-nvdimm-current-health-information:

\_NCH (Get NVDIMM Current Health Information)
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

This method provides current health information of the NVDIMM device. The platform notifies OSPM by NVDIMM Device NFIT Health Event Notification (see :numref:`nvdimm-device-notification-values`) whenever anything happens that can impact health of NVDIMM device (see :numref:`nch-return-value`). When OSPM receives the notification, it can get the current health information by calling this method. Regardless of health notification, OSPM can call this method at any time to get the current health of the NVDIMM device.

During boot time, the OSPM can call this method to get the current health of NVDIMM device and take appropriate action. During OSPM runtime, if a health problem gets corrected then also the platform shall notify OSPM by the NVDIMM Device NFIT Health Event Notification.

**Arguments:**

   None

**Return Value:**

   A buffer containing the current health information as described below

**Return Value Information:**

.. list-table:: **NCH Return Value**
   :name: nch-return-value
   :class: longtable
   :widths: 14 8 8 70

   *
     - **Field**
     - **Byte Length**
     - **Byte Offset**
     - **Description**
   *
     - Status
     - 2
     - 0
     - See *NVDIMM Device Method Return Status Code*
   *
     - Extended Status
     - 2
     - 2
     - Reserved
   *
     - Validation Flags
     - 2
     - 4
     - | Bit [0] - Set to 1 to indicate that the Overall Health Status Flags field is valid. This bit is set to 1.
       | Bit [1] - Set to 1 to indicate that the Overall Health Status Attributes field is valid.
       | Bit [2-15] - Reserved
   *
     - Overall Health Status Flags
     - 4
     - 6
     - | Multiple bits may be set as appropriate. A bit set to 0 means the respective health problem does not exist or the bit is not applicable to the NVDIMM. If all bits are 0, the NVDIMM is healthy.
       | Bit [0] - MAINTENANCE NEEDED. This bit is set to 1 to indicate that maintenance is required - e.g. temperature alarm tripped, energy source lifetime alarm tripped.
       | Bit [1] - PERFORMANCE DEGRADED. This bit is set to 1 to indicate that performance is degraded.
       | Bits [2-7] - Reserved  Following bits indicate situations where the OSPM should assume write persistency loss but reads still function properly.
       | Bit [8] - WRITE PERSISTENCY LOSS IN EVENT OF POWER LOSS. This bit is set to 1 to indicate that the OSPM should assume that all the writes since last time the NVDIMM was brought online may be lost in event of power loss.
       | Bit [9] - WRITE PERSISTENCY LOSS IN EVENT OF OFFLINE. This bit is set to 1 to indicate that the OSPM should assume that all the writes since last time the NVDIMM was brought online may be lost when any subsequent offline operation is attempted.
       | Bit [10] - WRITE PERSISTENCY LOSS IMMINENT. This bit is set to 1 to indicate that the OSPM should assume that subsequent writes may not persist.
       | Bit [11-15] - Reserved  The gollowing bits indicate situations where the OSPM should assume all data loss.
       | Bit [16] - ALL DATA LOSS IN THE EVENT OF POWER LOSS. This bit is set to 1 to indicate that the OSPM should assume that all data may be lost in the event of power loss.  
       | Bit [17] - ALL DATA LOSS IN THE EVENT OF OFFLINE. This bit is set to 1 to indicate that the OSPM should assume that all data may be lost when any subsequent offline operation is attempted.  
       | Bit [18] - ALL DATA LOSS IMMINENT. This bit is set to 1 to indicate that the OSPM should assume that subsequent reads may fail or return invalid data and subsequent writes may not persist.  
       | Bit [19-31] - Reserved
   *
     - Overall Health Status Attributes
     - 4
     - 10
     - | Bit [0] - PERMANENT HEALTH CONDITION - This bit is set to 1 to indicate that the health problem(s) reported in Overall Health Status Flags are permanent. If all the bits of Overall Health Status Flags are 0's, then NVDIMM is healthy and this bit shall be ignored by OSPM.
       | Bit [1-31] - Reserved
   *
     - Reserved
     - 50
     - 14
     - Reserved

.. Note:: These fields do not track data loss during the previous shutdown or any failures during boot time. If the condition that caused those failures still exists when _NCH method is called, then platform shall reflect appropriately in the fields of this method.


.. _nbs-get-nvdimm-boot-status:

\_NBS (Get NVDIMM Boot Status)
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

This method provides information about NVDIMM device's status at boot
time. The information provided by this method is updated by the platform
during boot and remains unchanged during runtime.

**Arguments:**

   None

**Return Value:**

   A buffer containing device boot status information as described below

**Return Value Information:**

.. list-table:: **\_NBS Return Value**
   :name: nbs-return-value
   :class: longtable
   :widths: 20 10 10 60

   *
     - **Field**
     - **Byte Length**
     - **Byte Offset**
     - **Description**
   *
     - Status
     - 2
     - 0
     - See :numref:`nvdimm-device-method-return-status-code`
   *
     - Extended Status
     - 2
     - 2
     - Reserved
   *
     - Validation Flags
     - 2
     - 4
     - | Bit [0] - Set to 1 to indicate that Data Loss Count field is valid. This bit is set to 1.
       | Bit [1-15] - Reserved
   *
     - Data Loss Count
     - 4
     - 6
     - A monotonically increasing counter which is incremented whenever the NVDIMM device fails to save and/or flush data to the persistent media. This also includes any data corruption or loss which is not signaled to the OSPM by any other architected means.  This counter is intended for the OSPM to compare against one previously saved by the OSPM in determining the possibility of catastrophic data loss. For example, since data loss counter is monotonically increasing, OSPM can detect data loss if another OSPM was booted on the machine between the shutdown and boot of the original OSPM.
   *
     - Reserved
     - 54
     - 10
     - Reserved


.. _nic-get-nvdimm-health-error-injection-capabilities:

\_NIC (Get NVDIMM Health Error Injection Capabilities)
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

This method reports health error injection capabilities that are
supported by the platform. The health errors mentioned in table 9-320
are same as those mentioned in the :ref:`\_NCH method <nch-get-nvdimm-current-health-information>`. 

**Arguments:**

   None

**Return Value:**

   See :numref:`nic-output-buffer` below.

.. list-table:: **\_NIC Output Buffer**
   :name: nic-output-buffer
   :class: longtable
   :widths: 20 10 10 60

   *
     - **Field**
     - **Byte Length**
     - **Byte Offset**
     - **Description**
   *
     - Status
     - 2
     - 0
     - See :numref:`nvdimm-device-method-return-status-code`
   *
     - Extended Status
     - 2
     - 2
     - Reserved
   *
     - Health Error Injection Capabilities
     - 4
     - 4
     - | A bit is set to 1 if the respective health error injection is supported, otherwise the bit is set to 0:
       | Bit [0] - MAINTENANCE NEEDED  
       | Bit [1] - PERFORMANCE DEGRADED  
       | Bits [2-7] - Reserved  
       | Bit [8] - WRITE PERSISTENCY LOSS IN EVENT OF POWER LOSS  
       | Bit [9] - WRITE PERSISTENCY LOSS IN EVENT OF OFFLINE  
       | Bit [10] - WRITE PERSISTENCY LOSS IMMINENT  
       | Bit [11-15] - Reserved  
       | Bit [16] - ALL DATA LOSS IN THE EVENT OF POWER LOSS  
       | Bit [17] - ALL DATA LOSS IN THE EVENT OF OFFLINE  
       | Bit [18] - ALL DATA LOSS IMMINENT  
       | Bits [19-31] - Reserved
   *
     - Overall Health Status Attributes Capabilities
     - 4
     - 8
     - | Bit [0] - PERMANENT HEALTH CONDITION. This bit is set to 1 if permanent health errors can be injected, otherwise the bit is set to 0.
       | Bit [1-31] - Reserved
   *
     - Reserved
     - 52
     - 12
     - 


.. _nih-nvdimm-injectclear-health-errors:

_NIH (NVDIMM Inject/Clear Health Errors)
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

This method has two modes: Inject mode and Clear mode. The OSPM should
use this method for health error injection only after verifying that the
NVDIMM device has no real health errors.

In Inject mode, the OSPM can request the platform to:

   -  inject one or more health errors
   -  set one or more "Overall Health Status Attributes"

The OSPM can request either or both the items mentioned above in a
single call. Unless errors are cleared, the platform shall accumulate
the injected errors and attributes through subsequent calls of this
method.

If a platform can inject at least one error or set at least one attribute, then the platform shall send NVDIMM Device Health Event Notification if supported (see :numref:`NVDIMM-Device-Notification-Values`). The OSPM can call _NCH (see :numref:`nch-return-value`) and the platform shall report the currently injected errors and attributes in the return buffer.

If a platform can inject only a subset of OSPM requested errors or set only a subset of OSPM requested attributes, then the platform shall return an output buffer with Status set to 6 (see :numref:`nvdimm-device-method-return-status-code`) and Extended Status set to 1 (see :numref:`nih-output-buffer`). At that time, the OSPM can call the _NIG method (see :numref:`nig-get-nvdimm-inject-health-error-status`) to get currently injected errors. If the OPSM requests to inject errors which is already injected, then the platform shall return Success. If the OSPM requests to inject an error or set an attribute which is not supported by method _NIC, then that method shall return output buffer with Status set to 2 (see :numref:`nvdimm-device-method-return-status-code`).

The impact of the injected errors on fields reported by the method _NCH, NVDIMM State Flags of NVDIMM Region Mapping Structure (see :numref:`nvdimm-region-mapping-structure`) and on fields reported by NVDIMM device method _NBS (see :numref:`nbs-get-nvdimm-boot-status`) after a reset is implementation specific.

In Clear mode, the OSPM can request the platform to:

-  clear one or more currently injected errors
-  clear one or more "Overall Health Status Attributes" of currently injected error(s)
-  The OSPM can request either or both the items mentioned above in a single call.

If platform can clear at least one error or one attribute, then it shall send NVDIMM Device Health Event Notification (see :numref:`NVDIMM-Device-Notification-Values`) if supported. The OSPM can call _NCH (see :numref:`nch-return-value`) and the platform shall report any remaining injected errors and the attributes in the return buffer.

If a platform can clear only a subset of OSPM requested errors and attributes, then the platform shall return an output buffer with Status set to 6 (see :numref:`nvdimm-device-method-return-status-code`) and Extended Status set to 1 (see:numref:`nih-output-buffer`). At that time, the OSPM can call _NIG method (see :numref:`nig-get-nvdimm-inject-health-error-status`) to get currently injected errors. If the OPSM requests to clear error(s) which are not currently injected or requests to clear attribute(s) which are not currently set, then the platform shall return Success. If the OSPM requests to clear an error or clear an attribute which is not supported by method _NIC, then this method shall return output buffer with Status set to 2 (see :numref:`nvdimm-device-method-return-status-code`).

One implementation of the health error injection is to emulate at firmware level without injecting any errors in real hardware.


**Arguments:**

.. list-table:: **\_NIH Input Buffer**
   :name: nih-input-buffer
   :class: longtable
   :widths: 20 10 10 60

   *
     - **Field**
     - **Byte Length**
     - **Byte Offset**
     - **Description**
   *
     - Mode
     - 1
     - 0
     - | 0 - Reserved
       | 1 - Inject error(s)
       | 2 - Clear error(s)
       | 3 - 255 - Reserved
   *
     - Reserved
     - 3
     - 1
     - Reserved
   *
     - Overall Health Status Errors
     - 4
     - 4
     - | These bits are used to inject/clear health error(s) reported by \_NIC method (see :numref:`nih-nvdimm-injectclear-health-errors`). If Mode is set to 1, a bit is set to 1 to inject the respective error. OSPM can set one or more error bits to 1.  If Mode is set to 2, a bit is set to 1 to clear the respective error. OSPM can set one or more error bits to 1 (see below).
       | Bit [0] - MAINTENANCE NEEDED  
       | Bit [1] - PERFORMANCE DEGRADED  
       | Bit [2-7] - Reserved  
       | Bit [8] - WRITE PERSISTENCY LOSS IN EVENT OF POWER LOSS  
       | Bit [9] - WRITE PERSISTENCY LOSS IN EVENT OF OFFLINE  
       | Bit [10] - WRITE PERSISTENCY LOSS IMMINENT  
       | Bit [11-15] - Reserved  
       | Bit [16] - ALL DATA LOSS IN THE EVENT OF POWER LOSS  
       | Bit [17] - ALL DATA LOSS IN THE EVENT OF OFFLINE  
       | Bit [18] - ALL DATA LOSS IMMINENT
       | Bit [19-31] - Reserved

   *
     - Overall Health Status Attributes
     - 4
     - 8
     - | Bit [0] - PERMANENT HEALTH CONDITION. If Mode is set to 1, this bit is set to 1 to inject health errors as permanent errors, otherwise the bit is set to 0. If Mode is set to 2, this bit is set to 1 to clear the "Permanent Health Condition" of the injected errors.
       | Bit [1-31] - Reserved
   *
     - Reserved
     - 52
     - 12
     - Reserved


Return Value:

.. list-table:: **\_NIH Output Buffer**
   :name: nih-output-buffer
   :class: longtable
   :widths: 20 10 10 60

   *
     - **Field**
     - **Byte Length**
     - **Byte Offset**
     - **Description**
   *
     - Status
     - 2
     - 0
     - Set :ref: `nvdimm-device-method-return-status-code`
   *
     - Extended Status
     - 2
     - 2
     - | 0 - Reserved  
       | 1 - If Mode is 1, only a subset of requested errors is injected or only a subset of requested attributes is set. If Mode is 2, only a subset of requested errors is cleared or only a subset of requested attributes is cleared.  
       | 2 - FFFFh Reserved


.. _nig-get-nvdimm-inject-health-error-status:

\_NIG (Get NVDIMM Inject Health Error Status)
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

This method reports currently active health errors and their error
attributes that are injected by NVDIMM device method \_NIH. 

**Arguments:**

   None

**Return Value:**

.. list-table:: **\_NIG Output Buffer**
   :name: nig-output-buffer
   :class: longtable
   :widths: 20 10 10 60

   - 
      - **Field**
      - **Byte Length**
      - **Byte Offset**
      - **Description**
   - 
      - Status
      - 2
      - 0
      - See *NVDIMM Device Method Return Status Code*
   - 
      - Extended Status
      - 2
      - 2
      - Reserved
   - 
      - Validation Flags
      - 2
      - 4
      - | Bit [0] - Set to 1 to indicate that the Injected Overall Health Status Flags field is valid. This bit is set to 1.
        | Bit [1] - Set to 1 to indicate that the *Overall Health Status Attributes of Injected Errors* field is valid.
        | Bit [2-15] - Reserved
   - 
      - Injected Overall Health Status Errors
      - 4
      - 6
      - | If a bit is set to 1 then the respective error is currently injected:
        | Bit [0] - MAINTENANCE NEEDED
        | Bit [1] - PERFORMANCE DEGRADED
        | Bit [2-7] - Reserved
        | Bit [8] - WRITE PERSISTENCY LOSS IN EVENT OF POWER LOSS
        | Bit [9] - WRITE PERSISTENCY LOSS IN EVENT OF OFFLINE
        | Bit [10] - WRITE PERSISTENCY LOSS IMMINENT
        | Bit [11-15] - Reserved
        | Bit [16] - ALL DATA LOSS IN THE EVENT OF POWER LOSS
        | Bit [17] - ALL DATA LOSS IN THE EVENT OF OFFLINE
        | Bit [18] - ALL DATA LOSS IMMINENT
        | Bit [19-31] - Reserved
   - 
      - Overall Health Status Attributes of Injected Errors
      - 4
      - 10
      - | Bit [0] - PERMANENT HEALTH CONDITION. This bit is set to 1 to indicate that the injected error(s) are permanent health error(s), otherwise the bit is set to 0.
        | Bit [1-31] - Reserved
   - 
      - Reserved
      - 50
      - 14
      - Reserved
