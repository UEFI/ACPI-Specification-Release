.. _memory-devices:

Memory Devices
---------------

Memory devices allow a platform to convey dynamic properties of memory to OSPM and are required when a platform supports the addition or removal of memory while the system is active or when the platform supports memory bandwidth monitoring and reporting (see Section 9.13.2, Memory Bandwidth Monitoring and Reporting). Memory devices may describe exactly the same physical memory that the System Address Map interfaces describe (see chapter 15, System Address Map Interfaces). They do not describe how that memory is, or has been, used. If a region of physical memory is marked in the System Address Map interface as AddressRangeReserved or AddressRangeNVS and it is also described in a memory device, then it is the responsibility of the OS to guarantee that the memory device is never disabled.

.. todo: replace section numbers with links above

It is not necessary to describe all memory in the system with memory
devices if there is some memory in the system that is static in nature. If, for instance, the
memory that is used for the first 16 MB of system RAM cannot be ejected,
inserted, or disabled, that memory may only be represented by the System
Address Map interfaces. But if memory can be ejected, inserted, or
disabled, or if the platform supports memory bandwidth monitoring and
reporting, the memory must be represented by a memory device.


.. _address-decoding:

Address Decoding
##################

Memory devices must provide a \_CRS object that describes the physical
address space that the memory decodes. If the memory can decode
alternative ranges in physical address space, the devices may also
provide \_PRS, \_SRS and \_DIS objects. Other device objects may also
apply if the device can be ejected.


.. _memory-bandwidth-monitoring-and-reporting:

Memory Bandwidth Monitoring and Reporting
###########################################

During platform operation, an adverse condition external to the platform
may arise whose remedy requires a reduction in the platform's available
memory bandwidth. For example, a server management controller's
detection of an adverse thermal condition or the need to reduce the
total power consumption of platforms in the data center to stay within
acceptable limits. Providing OSPM with knowledge of a platform induced
reduction of memory bandwidth enables OSPM to provide more robust
handling of the condition. The following sections describe objects OSPM
uses to configure platform-based memory bandwidth monitoring and to
ascertain available memory bandwidth when the platform performs memory
bandwidth throttling.


.. _mbm-memory-bandwidth-monitoring-data:

\_MBM (Memory Bandwidth Monitoring Data)
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

The optional \_MBM object provides memory bandwidth monitoring
information for the memory device.

**Arguments:**

None

**Return Value:**

A Package containing memory device status information as described in the :ref:`mbm-package-details` below. 

**Return Value Information:**

\_MBM evaluation returns a package of the following format::

  Package (){
    Revision, // Integer
    WindowSize, // Integer DWORD
    SamplingInterval, // Integer DWORD
    MaximumBandwidth, // Integer DWORD
    AverageBandwidth, // Integer DWORD
    LowBandwidth, // Integer DWORD
    LowNotficationThreshold, // Integer DWORD
    HighNotificationThreshold // Integer DWORD
  }

.. list-table:: **MBM Package Details**
   :name: mbm-package-details
   :widths: auto

   *
     - **Field**
     - **Format**
     - **Description**
   *
     - Revision
     - Integer
     - Current revision is: 0
   *
     - Window Size
     - Integer (DWORD)
     - This field indicates the size of the averaging window (in seconds) that the platform uses to report average bandwidth.
   *
     - Sampling Interval
     - Integer (DWORD)
     - This field indicates the sampling interval (in seconds) that the platform uses to record bandwidth during the averaging window.
   *
     - Maximum Bandwidth
     - Integer (DWORD)
     - This field indicates the maximum memory bandwidth (in megabytes per second) for the memory described by this memory device.
   *
     - Average Bandwidth
     - Integer (DWORD)
     - This field indicates the moving average memory bandwidth (in percent) for the averaging window.
   *
     - Low Bandwidth
     - Integer (DWORD)
     - This field indicates the lowest memory bandwidth (in percent) recorded for the averaging window.
   *
     - Low Notification Threshold
     - Integer (DWORD)
     - The platform to issues a Notify (0x80) on the memory device when the moving average memory bandwidth value (in percent) falls below the value indicated by this field.
   *
     - High Notification Threshold
     - Integer (DWORD)
     - The platform to issues a Notify (0x81) on the memory device when the moving average memory bandwidth value (in percent) increases to or exceeds the value indicated by this field.


.. _msm-memory-set-monitoring:

_MSM (Memory Set Monitoring)
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

This optional object sets the memory bandwidth monitoring parameters described in :numref:`mbm-memory-bandwidth-monitoring-data` above. 

**Arguments(4)**

    Arg0 - WindowSize (Integer(DWORD)): indicates the window size in seconds.

    Arg1 - SamplingInterval (Integer(DWORD)): indicates the sampling interval in seconds.

    Arg2 - LowNotificationThreshold (Integer(DWORD)): indicates the low notification threshold in percent. Must be <= HighNotificationThreshold.

    Arg3 - HighNotificationThreshold (Integer(DWORD)): indicates the high notification threshold in percent. Must be >= LowNotificationThreshold.

**Return Value**

    An Integer (DWORD) containing a bit encoded result code as follows:

        0x00000000 - Succeeded to set all memory bandwidth monitoring
        parameters.

        Non-Zero - At least one memory bandwith monitoring parameter value could
        not be set as follows:


.. list-table:: **MSM Result Encoding**
   :name: `msm-result-encoding`
   :widths: auto

   *
     - **Bits**
     - **Definition**
   *
     - 0
     - If clear indicates WindowSize was set successfully. If set, indicates invalid WindowSize argument.
   *
     - 1
     - If clear indicates SamplingInterval was set successfully. If set, indicates invalid SamplingInterval argument.
   *
     - 2
     - If clear indicates LowNotificationThreshold was set successfully. If set, indicates invalid LowNotificationThreshold argument.
   *
     - 3
     - If clear indicates HighNotificationThreshold was set successfully. If set, indicates invalid HighNotificationThreshold argument.
   *
     - 31:4
     - Reserved (must be 0)
	 

.. _osc-definition-for-memory-device:

\_OSC Definition for Memory Device
####################################

OSPM evaluates \_OSC under the Memory Device to convey OSPM capabilities
to the platform. Argument definitions are as follows

**Arguments(4)**

    Arg0 - UUID (Buffer): 03B19910-F473-11DD-87AF-0800200C9A66

    Arg1 - Revision ID (Integer): 1

    Arg2 - Count of Entries in Arg3 (Integer): 2

    Arg3 - DWORD capabilities (Buffer):

       -  First DWORD: Described in MAT (Multiple APIC Table Entry) 

       -  Second DWORD: See *DWORD address space descriptor definition*.
	   
.. todo: check link in ARG3: MAT (Multiple APIC Table Entry) above previously Section 6.2.10
    and second link: Table 6-231 found on page 435 of May 16th edition of ACPI specs V 6.3	   
    
**Return Value**
    
    A Buffer containing platform capabilities


.. list-table:: **Memory Device \_OSC Capabilities DWORD number 2**
   :name: memory-device-_osc-capabilities-dword-number-2
   :widths: auto

   *
     - **Bits**
     - **Field Name**
     - **Definition**
   *
     - 0
     - Memory Bandwidth Change Notifications
     - This bit is set if OSPM supports the processing of memory bandwidth change notifications. If the platform supports the ability to issue a notification when Memory Bandwidth changes, it may only do so after \_OSC has been evaluated with this bit set. \_OSC evaluation with this bit clear will cause the platform to cease issuing notifications if previously enabled.
   *
     - 31:1
     - 
     - Reserved (must be 0)

**Return Value Information**

    Capabilities Buffer (Buffer) - The platform acknowledges the
    Capabilities Buffer by returning a buffer of DWORDs of the same length.
    Set bits indicate acknowledgement and cleared bits indicate that the
    platform does not support the capability.


Example: Memory Device
#######################

.. code-block-asl::

    Scope (\_SB){
        Device (MEM0) {
            Name (_HID, EISAID ("PNP0C80"))
            Name (_CRS, ResourceTemplate () {
                QWordMemory
                    ResourceConsumer,
                    ,
                    MinFixed,
                    MaxFixed,
                    Cacheable,
                    ReadWrite,
                    0xFFFFFFF,
                    0x10000000,
                    0x30000000,
                    0,
                    ,,)
                }
            }
        }

