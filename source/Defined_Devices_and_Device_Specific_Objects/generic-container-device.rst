.. highlight:: none

.. _generic-container-device:

Generic Container Device
-------------------------

A generic container device is a bridge that does not require a special
OS driver because the bridge does not provide or require any features
not described within the normal ACPI device functions. The resources the
bridge requires are specified via normal ACPI resource mechanisms.
Device enumeration for child devices is supported via ACPI namespace
device enumeration and OS drivers require no other features of the bus.
Such a bridge device is identified with the Plug and Play ID of PNP0A05
or PNP0A06.

A generic bus bridge device is typically used for integrated bridges
that have no other means of controlling them and that have a set of
well-known devices behind them. For example, a portable computer can
have a "generic bus bridge" known as an EIO bus that bridges to some
number of Super-I/O devices. The bridged resources are likely to be
positively decoded as either a function of the bridge or the integrated
devices. In this example, a generic bus bridge device would be used to
declare the bridge then child devices would be declared below the
bridge; representing the integrated Super-I/O devices.

