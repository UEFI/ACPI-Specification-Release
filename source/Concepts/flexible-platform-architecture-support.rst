.. _flexible-platform-architecture-support:

Flexible Platform Architecture Support
------------------------------------------------

ACPI defines mechanisms and models to accommodate platform architectures
that deviate from the traditional PC. ACPI provides support for platform
technologies that enable lower-power, lower cost, more design
flexibility and more device diversity. This support is described in the
following sections, and detailed in later chapters.

.. _fpas-hardware-reduced-acpi:

Hardware-reduced ACPI
######################

ACPI offers an alternative platform interface model that removes ACPI
hardware requirements for platforms that do not implement the PC
Architecture. In the Hardware-reduced ACPI model, the Fixed hardware
interface requirements of Chapter 4 are removed, and Generic hardware
interfaces are used instead. This provides the level of flexibility
needed to innovate and differentiate in low-power hardware designs while
enabling support by multiple Operating Systems.

Hardware-reduced ACPI has the following requirements:

-  UEFI firmware interface for boot (Legacy BIOS is not supported).
-  Boot in ACPI mode only (ACPI Enable, ACPI Disable, SMI_CMD and Legacy
   mode are not supported)
-  No hardware resource sharing between OSPM and other asynchronous
   operating environments, such as UEFI Runtime Services or System
   Management Mode. (The Global Lock is not supported)
-  No dependence on OS-support for maintaining cache coherency across
   processor sleep states (Bus Master Reload and Arbiter Disable are not
   supported)
-  GPE block devices are not supported

Systems that do not meet the above requirements must implement the ACPI
Fixed Hardware interface.

.. _interrupt-based-wake-events:

Interrupt-based Wake Events
$$$$$$$$$$$$$$$$$$$$$$$$$$$$

On HW-reduced ACPI platforms, wakeup is an attribute of connected
interrupts. Interrupts that are designed to wake the processor or the
entire platform are defined as wake-capable. Wake-capable interrupts,
when enabled by OSPM, wake the system when they assert.

.. _low-power-idle:

Low-Power Idle
###############

Platform architectures may support hardware power management models
other than the traditional ACPI Sleep/Resume model. These are typically
implemented in proprietary hardware and are capable of delivering
low-latency, connected idle while saving as much energy as ACPI Sleep
states. To support the diversity of hardware implementations, ACPI
provides a mechanism for the platform to indicate to OSPM that such
capability is available.

.. _low-power-s0-idle-capable-flag:

Low Power S0 Idle Capable Flag
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

This flag in the FADT informs OSPM whether a platform has advanced idle
power capabilities such that S0 idle achieves savings similar to or
better than those typically achieved in S3. With this flag, OSPM can
keep the system in S0 idle for its low-latency response and its
connectedness rather than transitioning to a system sleep state which
has neither. The flag enables support for a diversity of platform
implementations: traditional Sleep/Resume systems, systems with advanced
idle power, systems that support neither, and systems that can support
both, depending on the capabilities of the installed OS.

.. _connection-resources:

Connection Resources
#####################

General-purpose I/O (GPIO) and Simple Peripheral Bus (SPB) controllers
are hardware resources provided in silicon solutions to enable flexible
configuration of a broad range of system designs. These controllers can
provide input, output, interrupt and serial communication connections to
arbitrary devices in a system. The function to which one of these
connections is put depends on the specific device involved and the needs
of the platform design. In order to support these platform technologies,
ACPI defines a general abstraction for flexible connections.

In order to maintain compatibility with existing software models, ACPI
abstracts these connections as hardware resources.

The Connection Resource abstraction mirrors the hardware functionality
of GPIO and SPB controllers. Like other resources, these connections are
allocated and configured before use. With the resources described by the
platform, OSPM abstracts the underlying configuration from device
drivers. Drivers, then, can be written for the device's function only,
and reused with that functional hardware regardless of how it is
integrated into a given system.

The key aspects of the Connection Resource abstraction are:

-  GPIO and SPB controllers are enumerated as devices in the ACPI
   Namespace.
-  GPIO Connection and SPB Connection resource types are defined.
-  Namespace devices that are connected to GPIO or SPB controllers use
   Resource Template Macros to add Connection Resources to their
   resource methods (_CRS, \_SRS, etc.).
-  GPIO Connection Resources can be designated by the platform for use
   as :ref:`gpio-signaled-acpi-events`.
-  Connection Resources can be used by AML methods to access pins and
   peripherals through GPIO and SPB operation regions.

.. _supported-platforms:

Supported Platforms
$$$$$$$$$$$$$$$$$$$$

The HW-reduced ACPI and Low power S0 Idle Capable flags combine to
represent 4 platform types that can be implemented. The following table
enumerates these, as well as the intended OSPM behavior and specific
platform requirements.


.. list-table:: **Implementable Platform Types**
   :name: implementable-platform-types
   :widths: 10 10 40 40

   - 
      - Low Power S0 Idle Capable
      - Hardware-reduced ACPI
      - OSPM Behavior
      - Platform Implementation
   - 
      - 0
      - 0
      - Fixed hardware interface accessed for features, events and system power management. Optionally accesses GPIO-signaled ACPI events if implemented in ACPI FW. Traditional Sleep/Resume power management. 
      - Implement Fixed-feature hardware interface. Optionally implements GPIO-signaled ACPI events.
   - 
      - 0
      - 1
      - Fixed-feature hardware interface not accessed. Sleep/Resume Power Management using FADT SLEEP\_\*\_REG fields and Interrupt-based wake signaling.
      - Implement GPIO-signaled ACPI Events; Implement software alternatives to any ACPI fixed features, including the Sleep registers. Implement wake-capable interrupts for wake events.
   - 
      - 1
      - 0
      - Fixed hardware interface accessed for features and events. Platform-specific Low-power Idle power management. Optionally accesses GPIO-signaled ACPI events if implemented in ACPI FW.
      - Implement Fixed-feature hardware interface. Optionally implements GPIO-signaled ACPI events. Implement low-power hardware such that the platform achieves power savings in S0 similar to or better than those typically achieved in S3.
   - 
      - 1
      - 1
      - Fixed-feature hardware interface not accessed. Platform-specific Low-power Idle power management.
      - Implement :ref:`gpio-signaled-acpi-events`; Implement software alternatives to any ACPI fixed features desired; Implement wake-capable interrupts for any wake events. Implement low-power hardware such that the platform achieves power savings in S0 similar to or better than those typically achieved in S3.
	  
