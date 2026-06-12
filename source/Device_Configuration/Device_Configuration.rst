.. highlight:: none

.. _device-configuration:

Device Configuration
=====================

This section specifies the objects OSPM uses to configure devices. There
are three types of configuration objects:

  - Device identification objects associate platform devices with Plug and Play IDs.
  - Device configuration objects declare and configure hardware resources and characteristics for devices enumerated via ACPI.
  - Device insertion and removal objects provide mechanisms for handling dynamic insertion and removal of devices.

There are two types of Device objects:

  - A Full Device Descriptor, which contains the complete description of a devices that cannot be discovered through any other standard Bus enumeration mechanism. This type of Device object is enumerated by the ACPI subsystem (OSPM), and contains a Hardware ID object (_HID).
  - An Agumented Device Descriptor, which contains additional device information that is not provided from the Device itself, yet is needed by the Device or Bus driver in order to properly configure and use the device. This type of device is enumerated by a bus-specific enumeration mechanism, and OSPM uses the Address (_ADR) to match the ACPI Device object in the Namespace to the device discovered through bus enumeration.

This section also defines the ACPI device-resource descriptor formats.
Device-resource descriptors are used as parameters by some of the device
configuration objects.

.. toctree::
   :titlesonly:

   device-identification-objects
   device-configuration-objects
   device-insertion-removal-and-status-objects
   resource-data-types-for-acpi
   other-objects-and-control-methods
