.. _device-configuration:

Device Configuration
=====================

This section specifies the objects OSPM uses to configure devices. There
are three types of configuration objects::

- Device identification objects associate platform devices with Plug and Play IDs.
- Device configuration objects declare and configure hardware resources and characteristics for devices enumerated via ACPI.
- Device insertion and removal objects provide mechanisms for handling dynamic insertion and removal of devices.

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
