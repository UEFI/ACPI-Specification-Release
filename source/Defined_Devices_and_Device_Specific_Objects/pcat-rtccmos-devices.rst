.. highlight:: none

.. _pcat-rtccmos-devices:

PC/AT RTC/CMOS Devices
-----------------------

Most computers contain an RTC device which also contains battery-backed
RAM represented as a linear array of bytes. There is a standard
mechanism for accessing the first 64 bytes of non-volatile RAM in
devices that are compatible with the Motorola RTC/CMOS device that was
in the IBM PC/AT. Newer devices usually contain at least 128 bytes of
battery-backed RAM. New PNP IDs were assigned for these devices.

Certain bytes within the battery-backed RAM have pre-defined values. In
particular, the time, date, month, year, century, alarm time and RTC
periodic interrupt are read-only.


.. _pcat-compatible-rtccmos-devices-pnp0b00:

PC/AT-compatible RTC/CMOS Devices (PNP0B00)
#############################################

The standard PC/AT-compatible RTC/CMOS device is denoted by the PnP ID
PNP0B00. If an ACPI platform uses a device that is compatible with this
device, it may describe this in its ACPI namespace. ASL may then read
and write this as a linear 64-byte array. If PNP0B00 is used, ASL and
ACPI operating systems may not assume that any extensions to the CMOS
exist.

.. Note:: This means that the CENTURY field in the *Fixed ACPI Description Table* may only contain values between 0 and 63.

**Example:**

The following is an example of how this device could be described:

.. Code-block::

   Device (RTC0) {
      Name(_HID, EISAID("PNP0B00"))
   Name (_FIX, Package(1) {
   EISAID("PNP0B00") }
   )
   Name(_CRS, ResourceTemplate() {
      IO(Decode16, 0x70, 0x70, 0x1, 0x2)
   }

         OperationRegion(CMS1, SystemCMOS, 0, 0x40)

         Field(CMS1, ByteAcc, NoLock, Preserve) {
            AccessAs(ByteAcc, 0),
            CM00, 8,
            ,256,
            CM01, 8,
            CM02, 16,
            , 216,
            CM03, 8
   }


.. _intel-piix4-compatible-rtccmos-devices-pnp0b01:

Intel PIIX4-compatible RTC/CMOS Devices (PNP0B01)
###################################################

The Intel PIIX4 contains an RTC/CMOS device that is compatible with the
one in the PC/AT. But it contains 256 bytes of non-volatile RAM. The
first 64 bytes are accessed via the same mechanism as the 64 bytes in
the PC/AT. The upper 192 bytes are accessed through an interface that is
only used on Intel chips. 
(See the `Intel® 82371AB PIIX4 specification <https://www.intel.com/Assets/PDF/specupdate/297738.pdf>`_ for details.)

Any platform containing this device or one that is compatible with it
may use the PNP ID PNP0B01. This will allow an ACPI-compatible OS to
recognize the RTC/CMOS device as using the programming interface of the
PIIX4. Thus, the array of bytes that ASL can read and write with this
device is 256 bytes long.

.. Note:: This also means that the CENTURY field in the *Fixed ACPI Description Table* may contain values between 0 and 255.

**Example:**

This is an example of how this device could be described:

.. Code-block::

   Device (RTC0) {
      Name(_HID, EISAID("PNP0B01"))

   Name (_FIX, Package(1) {
   EISAID("PNP0B01") }
   )
      Name(_CRS, ResourceTemplate() {
         IO(Decode16, 0x70, 0x70, 0x1, 0x2)
         IO(Decode16, 0x72, 0x72, 0x1, 0x2)
      }
      OperationRegion(CMS1, SystemCMOS, 0, 0x100)

      Field(CMS1, ByteAcc, NoLock, Preserve) {
         AccessAs(ByteAcc, 0),
         CM00, 8,
         ,256,
         CM01, 8,
         CM02, 16,
         , 224,
         CM03, 8,
         , 184,
         CENT, 8
   }

 

.. _dallas-semiconductor-compatible-rtccmos-devices-pnp0b02:

Dallas Semiconductor-compatible RTC/CMOS Devices (PNP0B02)
###########################################################

Dallas Semiconductor RTC/CMOS devices are compatible with the one in the
PC/AT, but they contain 256 bytes of non-volatile RAM or more. The first
64 bytes are accessed via the same mechanism as the 64 bytes in the
PC/AT. The upper bytes are accessed through an interface that is only
used on Dallas Semiconductor chips.

Any platform containing this device or one that is compatible with it
may use the PNP ID PNP0B02. This will allow an ACPI-compatible OS to
recognize the RTC/CMOS device as using the Dallas Semiconductor
programming interface. Thus, the array of bytes that ASL can read and
write with this device is 256 bytes long.

Description of these devices is similar to the PIIX4 example above, and
the CENTURY field of the FADT may also contain values between 0 and 255.

