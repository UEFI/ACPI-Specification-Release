.. _device-object-name-collision:

Device Object Name Collision
--------------------------------------

Devices containing both \_HID and \_CID may have device specific control
methods pertaining to both the device ID in the \_HID and the device ID
in the \_CID. These device specific control methods are defined by the
device owner (a standard body or a vendor or a group of vendor
partners). Since these object names are not controlled by a central
authority, there is a likelihood that the names of objects will conflict
between two defining parties. The \_DSM object described in the next
section solves this conflict.


.. _dsm-device-specific-method:

\_DSM (Device Specific Method)
################################

This optional object is a control method that enables devices to provide
device specific control functions that are consumed by the device
driver.

**Arguments: (4)**

      Arg0 - A Buffer containing a UUID

      Arg1 - An Integer containing the Revision ID

      Arg2 - An Integer containing the Function Index

      Arg3 - A Package that contains function-specific arguments

**Return Value:**

      If Function Index = 0, a Buffer containing a function index bitfield.
      Otherwise, the return value and type depends on the UUID and revision ID
      (see below).

**Argument Information:**

      Arg0: UUID - A Buffer containing the UUID (see Universally Unique Identifiers: Section 5.2.4) (16 Bytes)

      Arg1: Revision ID - the function's revision. This revision is specific to the UUID.

      Arg2: Function Index - Represents a specific function whose meaning is
      specific to the UUID and Revision ID. Function indices should start with
      1. Function number zero is a query function (see the special return code
      defined below).

      Arg3: *Function Argum* ents - a package containing the parameters for
      the function specified by the UUID, Revision ID and Function Index.

.. todo: Check link in Arg0

Successive revisions of Function Arguments must be backward compatible
with earlier revisions. New UUIDs may also be created by OEMs and IHVs
for custom devices and other interface or device governing bodies (e.g.
the PCI SIG), as long as the UUID is different from other published
UUIDs. Only the issuer of a UUID can authorize a new Function Index,
Revision ID or Function Argument for that UUID.

**Return Value Information:**

If Function Index is zero, the return is a buffer containing one bit for
each function index, starting with zero. Bit 0 indicates whether there
is support for any functions other than function 0 for the specified
UUID and Revision ID. If set to zero, no functions are supported (other
than function zero) for the specified UUID and Revision ID. If set to
one, at least one additional function is supported. For all other bits
in the buffer, a bit is set to zero to indicate if that function index
is not supported for the specific UUID and Revision ID. (For example,
bit 1 set to 0 indicates that function index 1 is not supported for the
specific UUID and Revision ID.)

If the bit representing a particular function index would lie outside of
the buffer, it should be assumed to be 0 (that is, not supported).

If Function Index is non-zero, the return is any data object. The type
and meaning of the returned data object depends on the UUID, Revision
ID, Function Index, and Function Arguments.

.. Note:: For backward compatibility \_DSM requires that each Revision ID
   support all of the functions defined by all previous Revision IDs for
   the same UUID.*


.. _implementation-note:

**Implementation Note**

Since the purpose of the \_DSM method is to avoid the namespace
collision, the implementation of this method shall not use any other
method or data object which is not defined in this specification unless
its driver and usage is completely under the control of the platform
vendor.

**Example:**

.. Code-block::
 
   // _DSM - Device Specific Method
   //
   // Arg0: UUID Unique function identifier
   // Arg1: Integer Revision Level
   // Arg2: Integer Function Index (0 = Return Supported Functions)
   // Arg3: Package Parameters
   Function(_DSM,{IntObj,BuffObj},{BuffObj, IntObj, IntObj, PkgObj})
   {
      //
      // Switch based on which unique function identifier was passed in
      //
    switch(Arg0)
    {
      //
      // First function identifier
      //
     case(ToUUID("893f00a6-660c-494e-bcfd-3043f4fb67c0"))
     {
      switch(Arg2)
      {
       //
       // Function 0: Return supported functions, based on revision
       //
       case(0)
       {
       switch(Arg1)
       {
        // revision 0: functions 1-4 are supported
        case(0) {return (Buffer() {0x1F})}
        // revision 1: functions 1-5 are supported
        case(1) {return (Buffer() {0x3F})}
       }
       // revision 2+: functions 1-7 are supported
       return (Buffer() {0xFF})
      }
      //
      // Function 1:
      //
      case(1)
      {
       ... function 1 code ...
       Return(Zero)
      }
      //
      // Function 2:
      //
      case(2)
      {
       ... function 2 code ...
       Return(Buffer(){0x00})
      }
      case(3) { ... function 3 code ...}
      case(4) { ... function 4 code ...}
      case(5) { if (LLess(Arg1,1) BreakPoint; ... function 5 code ... }
      case(6) { if (LLess(Arg1,2) BreakPoint; ... function 6 code ... )
      case(7) { if (LLess(Arg1,3) BreakPoint; ... function 7 code ... )
      default {BreakPoint }
     }
    }
    //
    // Second function identifier
    //
    case(ToUUID("107ededd-d381-4fd7-8da9-08e9a6c79644"))
    {
     //
     // Function 0: Return supported functions (there is only one revision)
     //
     if (LEqual(Arg2,Zero))
       return (Buffer() {0x3}) // only one function supported
     //
     // Function 1
     //
     if (LEqual(Arg2,One))
     {
      ... function 1 code ...
      Return(Unicode("text"))
      }
      //
      // Function 2+: Runtime Error
      //
       else
        BreakPoint;
      }
     }
     //
     // If not one of the UUIDs we recognize, then return a buffer
     // with bit 0 set to 0 indicating no functions supported.
     //
     return(Buffer(){0})
    }

