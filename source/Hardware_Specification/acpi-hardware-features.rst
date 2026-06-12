.. highlight:: none

.. _acpi-hardware-features:

ACPI Hardware Features
--------------------------------

This section describes the different hardware features defined by the
ACPI interface. These features are categorized as the following:

-  Fixed Hardware Features
-  Generic Hardware Features

Fixed hardware features reside in a number of the ACPI-defined address
spaces at the locations described by the ACPI programming model. Generic
hardware features reside in one of four address spaces (system I/O,
system memory, PCI configuration, embedded controller, or serial device
I/O space) and are described by the ACPI Namespace through the
declaration of AML control methods.

Fixed hardware features have exact definitions for their implementation.
Although many fixed hardware features are optional, if implemented they
must be implemented as described since OSPM manipulates the registers of
fixed hardware devices and expects the defined behavior. Functional
fixed hardware provides functional equivalents of the fixed hardware
feature interfaces as described in :ref:`generic-hardware-programming-model`

Generic hardware feature implementation is flexible. This logic is
controlled by OEM-supplied AML code (for more information, see :ref:`acpi-software-programming-model` ), which can be written to support a wide variety of
hardware. Also, ACPI provides specialized control methods that provide
capabilities for specialized devices. For example, the Notify command
can be used to notify OSPM from a generic hardware event handler
(control method) that a docking or thermal event has taken place. A good
understanding of this section and :ref:`acpi-software-programming-model`  of this
specification will give designers a good understanding of how to design
hardware to take full advantage of an ACPI-compatible OS.

Notice that the generic features are listed for illustration only, the
ACPI specification can support many types of hardware not listed.

.. list-table:: **Feature-Programming Model Summary**
   :name: feature-programming-model-summary
   :widths: 20 40 40

   * - **Feature Name**
     - **Description**
     - **Programming Model**
   * - Power Management Timer
     - 24-bit or 32-bit free running timer.
     - Fixed Hardware Feature Control Logic
   * - Power Button
     - User pushes button to switch the system between the working and sleeping/soft-off states.
     - Fixed Hardware Event and Control Logic or Generic Hardware Event and Logic
   * - Sleep Button
     - User pushes button to switch the system between the working and sleeping/soft-off states.
     - Fixed Hardware Event and Control Logic or Generic Hardware Event and Logic
   * - Power Button Override
     - User sequence (press the power button for 4 seconds) to turn off a hung system.
     - 
   * - Real Time Clock Alarm
     - Programmed time to wake the system.
     - Optional Fixed Hardware\*
   * - Sleep/Wake Control Logic
     - Logic used to transition the system between the sleeping and working states.
     - Fixed Hardware Control and Event Logic
   * - Embedded Controller Interface
     - ACPI Embedded Controller protocol and interface, as described in the :ref:`acpi-embedded-controller-interface-specification`.
     - Generic Hardware Event Logic, must reside in the general-purpose register block
   * - Legacy/ACPI Select
     - Status bit that indicates the system is using the legacy or ACPI power management model (SCI_EN).
     - Fixed Hardware Control Logic
   * - Lid switch
     - Button used to indicate whether the system's lid is open or closed (mobile systems only)
     - Generic Hardware Event Feature
   * - C1 Power State
     - Processor instruction to place the processor into a low-power state.
     - Processor ISA
   * - C2 Power Control
     - Logic to place the processor into a C2 power state.
     - Fixed Hardware Control Logic
   * - C3 Power Control
     - Logic to place the processor into a C3 power state.
     - Fixed Hardware Control Logic
   * - Thermal Control
     - Logic to generate thermal events at specified trip points.
     - Generic Hardware Event and Control Logic (See description of thermal logic in :ref:`acpi-concepts-thermal-management`)
   * - Device Power Management
     - Control logic for switching between different device power states.
     - Generic Hardware control logic
   * - AC Adapter
     - Logic to detect the insertion and removal of the AC adapter.
     - Generic Hardware event logic
   * - Docking/device insertion and removal
     - Logic to detect device insertion and removal events.
     - Generic Hardware event logic

\* RTC wakeup alarm is required; the fixed hardware feature status bit is optional.
