.. highlight:: none

.. _control-methods-and-the-acpi-source-language-asl:

Control Methods and the ACPI Source Language (ASL)
---------------------------------------------------

OEMs and platform firmware vendors write definition blocks using the
ACPI Source Language (ASL) and use a translator to produce the byte
stream encoding described in :ref:`definition-block-encoding` . For example, the ASL statements that
produce the example byte stream shown in that earlier section are shown
in the following ASL example. For a full specification of the ASL
statements, see :ref:`asl-reference`.

.. code-block-asl:: 

    DefinitionBlock (
     "forbook.aml",                    // Output Filename
     "DSDT",                           // Signature
     0x02,                             // DSDT Compliance Revision
     "OEM",                            // OEMID
     "forbook",                        // TABLE ID
     0x1000                            // OEM Revision
    )
    {                                  // start of definition block
         OperationRegion(\GIO, SystemIO, 0x125, 0x1)
         Field(\GIO, ByteAcc, NoLock, Preserve)
         {
             CT01, 1,
         }

         Scope(\_SB)
         { // start of scope
             Device(PCI0)
             { // start of device
                 PowerResource(FET0, 0, 0)
                 { // start of pwr
                     Method (_ON)
                     {
                         CT01 = Ones   // assert power
                         Sleep (30)    // wait 30ms
                     }

                     Method (_OFF)
                     {
                         CT01 = Zero   // assert reset#
                     }

                     Method (_STA)
                     {
                         Return (CT01)
                     }
                 }                     // end of power
             }                         // end of device
         }                             // end of scope
    }                                  // end of definition block
 

.. _asl-statements:

ASL Statements
###############

ASL is principally a declarative language. ASL statements declare
objects. Each object has three parts, two of which can be null::

  Object := ObjectType FixedList VariableList

FixedList refers to a list of known length that supplies data that all
instances of a given ObjectType must have. It is written as (a, b, c,),
where the number of arguments depends on the specific ObjectType, and
some elements can be nested objects, that is (a, b, (q, r, s, t), d).
Arguments to a FixedList can have default values, in which case they can
be skipped. Some ObjectTypes can have a null FixedList.

VariableList refers to a list, not of predetermined length, of child
objects that help define the parent. It is written as {x, y, z, aa, bb,
cc}, where any argument can be a nested object. ObjectType determines
what terms are legal elements of the VariableList. Some ObjectTypes can
have a null variable list.

For a detailed specification of the ASL language, see :ref:`asl-reference` 


.. _control-method-execution:

Control Method Execution
##########################

OSPM evaluates control method objects as necessary to either interrogate
or adjust the system-level hardware state. This is called an invocation.

A control method can use other internal, or well defined, control
methods to accomplish the task at hand, which can include defined
control methods provided by the operating software. Control Methods can
reference any objects anywhere in the Namespace. Interpretation of a
Control Method is not preemptive, but it can block. When a control
method does block, OSPM can initiate or continue the execution of a
different control method. A control method can only assume that access
to global objects is exclusive for any period the control method does
not block.

Global objects are those NameSpace objects created at table load time.

Arguments
$$$$$$$$$$

Up to seven arguments can be passed to a control method. Each argument
is an object that in turn could be a "package" style object that refers
to other objects. Access to the argument objects is provided via the ASL
ArgTerm (ArgX) language elements. The number of arguments passed to any
control method is fixed and is defined when the control method package
is created.

Method arguments can take one of the following forms:

-  An ACPI name or namepath that refers to a named object. This includes
   the LocalX and ArgX names. In this case, the object associated with
   the name is passed as the argument.
-  An ACPI name or namepath that refers to another control method. In
   this case, the method is invoked and the return value of the method
   is passed as the argument. A fatal error occurs if no object is
   returned from the method. If the object is not used after the method
   invocation it is automatically deleted.
-  A valid ASL expression. In the case, the expression is evaluated and
   the object that results from this evaluation is passed as the
   argument. If this object is not used after the method invocation it
   is automatically deleted.


.. _method-calling-convention:

Method Calling Convention
$$$$$$$$$$$$$$$$$$$$$$$$$$$$

The calling convention for control methods can best be described as
call-by-reference-constant. In this convention, objects passed as
arguments are passed by "reference", meaning that they are not copied to
new objects as they are passed to the called control method (A calling
convention that copies objects or object wrappers during a call is known
as call-by-value or call-by-copy).

This call-by-reference-constant convention allows internal objects to be
shared across each method invocation, therefore reducing the number of
object copies that must be performed as well as the number of buffers
that must be copied. This calling convention is appropriate to the
low-level nature of the ACPI subsystem within the kernel of the host
operating system where non-paged dynamic memory is typically at a
premium. The ASL programmer must be aware of the calling convention and
the related side effects.

However, unlike a pure call-by-reference convention, the ability of the
called control method to modify arguments is extremely limited. This
reduces aliasing issues such as when a called method unexpectedly
modifies a object or variable that has been passed as an argument by the
caller. In effect, the arguments that are passed to control methods are
passed as constants that cannot be modified except under specific
controlled circumstances.

Generally, the objects passed to a control method via the ArgX terms
cannot be directly written or modified by the called method. In other
words, when an ArgX term is used as a target operand in an ASL
statement, the existing ArgX object is not modified. Instead, the new
object replaces the existing object and the ArgX term effectively
becomes a LocalX term.

The only exception to the read-only argument rule is if an ArgX term
contains an Object Reference created via the RefOf ASL operator. In this
case, the use of the ArgX term as a target operand will cause any
existing object stored at the ACPI name referred to by the RefOf
operation to be overwritten.

In some limited cases, a new, writable object may be created that will
allow a control method to change the value of an ArgX object. These
cases are limited to Buffer and Package objects where the "value" of the
object is represented indirectly. For Buffers, a writable Index or Field
can be created that refers to the original buffer data and will allow
the called method to read or modify the data. For Packages, a writable
Index can be created to allow the called method to modify the contents
of individual elements of the Package.

.. _local-variables-and-locally-created-data-objects:

Local Variables and Locally Created Data Objects
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

Control methods can access up to eight local data objects. Access to the
local data objects have shorthand encodings. On initial control method
execution, the local data objects are NULL. Access to local objects is
via the ASL LocalTerm language elements.

Upon control method execution completion, one object can be returned
that can be used as the result of the execution of the method. The
"caller" must either use the result or save it to a different object if
it wants to preserve it. See the description of the Return ASL operator
for additional details

NameSpace objects created within the scope of a method are dynamic. They
exist only for the duration of the method execution. They are created
when specified by the code and are destroyed on exit. A method may
create dynamic objects outside of the current scope in the NameSpace
using the scope operator or using full path names. These objects will
still be destroyed on method exit. Objects created at load time outside
of the scope of the method are static. For example:

.. code-block-asl::

    Scope (\XYZ)
    {
        Name (BAR, 5)            // Creates \\XYZ.BAR
        Method (FOO, 1)
        { 
            CREG = BAR           // same effect as CREG = \XYZ.BAR
            Name (BAR, 7)        // Creates \\XYZ.FOO.BAR
            DREG = BAR           // same effect as DREG = \XYZ.FOO.BAR
            Name (\XYZ.FOOB, 3)  // Creates \\XYZ.FOOB
        }                        // end method
    }                            // end scope
 

The object \\XYZ.BAR is a static object created when the table that
contains the above ASL is loaded. The object \\XYZ.FOO.BAR is a dynamic
object that is created when the Name (BAR, 7) statement in the FOO
method is executed. The object \\XYZ.FOOB is a dynamic object created by
the \\XYZ.FOO method when the Name (\XYZ.FOOB, 3) statement is executed.
Notice that the \\XYZ.FOOB object is destroyed after the \\XYZ.FOO
method exits.

.. _access-to-operation-regions:

Access to Operation Regions
$$$$$$$$$$$$$$$$$$$$$$$$$$$$

.. _operation-regions:

Operation Regions
%%%%%%%%%%%%%%%%%%

Control Methods read and write data to locations in address spaces (for
example, System memory and System I/O) by using the Field operator (see
Declare Field Objects) to declare a data element within an entity
known as an "Operation Region" and then performing accesses using the
data element name. An Operation Region is a specific region of operation
within an address space that is declared as a subset of the entire
address space using a starting address (offset) and a length 
(see :ref:`operationregion-declare-operation-region`. Control methods must have
exclusive access to any address accessed via fields declared in
Operation Regions. Control methods may not directly access any other
hardware registers, including the ACPI-defined register blocks. Some of
the ACPI registers, in the defined ACPI registers blocks, are maintained
on behalf of control method execution. For example, the GPEx_BLK is not
directly accessed by a control method but is used to provide an
extensible interrupt handling model for control method invocation.

-  Accessing an OpRegion may block, even if the OpRegion is not
   protected by a mutex. For example, because of the slow nature of the
   embedded controller, an embedded controller OpRegion field access may
   block.


The following table defines Operation Region spaces.

.. list-table:: Operation Region Address Space Identifiers
   :name: operation-region-address-space-identifiers
   :widths: 20 40 40 
         
   - 
      - **Value**
      - **Name (RegionSpace Keyword)**
      - **Reference**
   - 
      - 0
      - SystemMemory
      -  
   - 
      - 1
      - SystemIO
      -  
   - 
      - 2
      - PCI_Config
      -  
   - 
      - 3
      - EmbeddedControl
      - See ACPI Embedded Controller Interface Specification
   - 
      - 4
      - SMBus
      - See ACPI System Management Bus Interface Specification
   - 
      - 5
      - SystemCMOS
      - See CMOS Protocols
   - 
      - 6
      - PciBarTarget
      - See PCI Device BAR Target Protocols
   - 
      - 7
      - IPMI
      - See Declaring IPMI Operation Regions
   - 
      - 8
      - GeneralPurposeIO
      - See Declaring GeneralPurposeIO Operation Regions
   - 
      - 9
      - GenericSerialBus
      - See Declaring GenericSerialBus Operation Regions
   - 
      - 0x0A
      - PCC
      - See Declaring PCC Operation Regions
   - 
      - 0x0B-0x7F
      - *Reserved*
      -  
   - 
      - 0x80 to 0xFF
      - OEM defined
      - 


.. _cmos-protocols:

CMOS Protocols
%%%%%%%%%%%%%%%

This section describes how CMOS battery-backed non-volatile memory can
be accessed from ASL. Most computers contain an RTC/CMOS device that can
be represented as a linear array of bytes of non-volatile memory. There
is a standard mechanism for accessing the first 64 bytes of non-volatile
RAM in devices that are compatible with the Motorola RTC/CMOS device
used in the original IBM PC/AT. Existing RTC/CMOS devices typically
contain more than 64 bytes of non-volatile RAM, and no standard
mechanism exists for access to this additional storage area. To provide
access to all of the non-volatile memory in these devices from AML, PnP
IDs exist for each type of extension. These are PNP0B00, PNP0B01, and
PNP0B02. The specific devices that these PnP IDs support are described
in :ref:`pcat-rtccmos-devices`, along with field definition ASL example code.
The drivers corresponding to these device handle operation region
accesses to the SystemCMOS operation region for their respective device
types.

All bytes of CMOS that are related to the current time, day, date,
month, year and century are read-only.


.. _pci-device-bar-target-protocols:

PCI Device BAR Target Protocols
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%

This section describes how PCI devices' control registers can be
accessed from ASL. PCI devices each have an address space associated
with them called the Configuration Space. At offset 0x10 through offset
0x27, there are as many as six Base Address Registers, (BARs). These
BARs contain the base address of a series of control registers (in I/O
or Memory space) for the PCI device. Since a Plug and Play OS may change
the values of these BARs at any time, ASL cannot read and write from
these deterministically using I/O or Memory operation regions.
Furthermore, a Plug and Play OS will automatically assign ownership of
the I/O and Memory regions associated with these BARs to a device driver
associated with the PCI device. An ACPI OS (which must also be a Plug
and Play operating system) will not allow ASL to read and write regions
that are owned by native device drivers.

If a platform uses a PCI BAR Target operation region, an ACPI OS will
not load a native device driver for the associated PCI function. For
example, if any of the BARs in a PCI function are associated with a PCI
BAR Target operation region, then the OS will assume that the PCI
function is to be entirely under the control of the ACPI system
firmware. No driver will be loaded. Thus, a PCI function can be used as
a platform controller for some task (hot-plug PCI, and so on) that the
ACPI system firmware performs.


.. _declaring-a-pci-bar-target-operation-region:

Declaring a PCI BAR Target Operation Region
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

PCI BARs contain the base address of an I/O or Memory region that a PCI
device's control registers lie within. Each BAR implements a protocol
for determining whether those control registers are within I/O or Memory
space and how much address space the PCI device decodes. (See the PCI
Specification for more details.)

PCI BAR Target operation regions are declared by providing the offset of
the BAR within the PCI device's PCI configuration space. The BAR
determines whether the actual access to the device occurs through an I/O
or Memory cycle, not by the declaration of the operation region. The
length of the region is similarly implied.

In the term OperationRegion(PBAR, PciBarTarget, 0x10, 0x4), the offset
is the offset of the BAR within the configuration space of the device.
This would be an example of an operation region that uses the first BAR
in the device.


.. _pci-header-types-and-pci-bar-target-operation-regions:

PCI Header Types and PCI BAR Target Operation Regions
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

PCI BAR Target operation regions may only be declared in the scope of
PCI devices that have a PCI Header Type of 0. PCI devices with other
header types are bridges. The control of PCI bridges is beyond the scope
of ASL.


.. _declaring-ipmi-operation-regions:

Declaring IPMI Operation Regions
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%

This section describes the Intelligent Platform Management Interface
(IPMI) address space and the use of this address space to communicate
with the Baseboard Management Controller (BMC) hardware from AML.

Similar to SMBus, IPMI operation regions are command based, where each
offset within an IPMI address space represent an IPMI command and
response pair. Given this uniqueness, IPMI operation regions include
restrictions on their field definitions and require the use of an
IPMI-specific data buffer for all transactions. The IPMI interface
presented in this section is intended for use with any hardware
implementation compatible with the IPMI specification, regardless of the
system interface type.

Support of the IPMI generic address space by ACPI-compatible operating
systems is optional, and is contingent on the existence of an ACPI IPMI
device, i.e. a device with the "IPI0001" plug and play ID. If present,
OSPM should load the necessary driver software based on the system
interface type as specified by the \_IFT (IPMI Interface Type) control
method under the device, and register handlers for accesses into the
IPMI operation region space.

For more information, refer to the IPMI specification.

Each IPMI operation region definition identifies a single IPMI network
function. Operation regions are defined only for those IPMI network
functions that need to be accessed from AML. As with other regions, IPMI
operation regions are only accessible via the Field term (see :ref:`declaring-ipmi-fields` ).

This interface models each IPMI network function as having a 256-byte
linear address range. Each byte offset within this range corresponds to
a single command value (for example, byte offset 0xC1 equates to command
value 0xC1), with a maximum of 256 command values. By doing this, IPMI
address spaces appear linear and can be processed in a manner similar to
the other address space types.

The syntax for the OperationRegion term (from :ref:`operationregion-declare-operation-region` ) is described below::

  OperationRegion (
    RegionName,   // NameString
    RegionSpace,  // RegionSpaceKeyword
    Offset,       // TermArg=>Integer
    Length        // TermArg=>Integer
  )

Where:

-  RegionName specifies a name for this IPMI network function (for
   example, "POWR").
-  RegionSpace must be set to IPMI (operation region type value 0x07).
-  Offset is a word-sized value specifying the network function and
   initial command value offset for the target device. The network
   function address is stored in the high byte and the command value
   offset is stored in the low byte. For example, the value 0x3000 would
   be used for a device with the network function of 0x06, and an
   initial command value offset of zero (0).
-  Length is set to the 0x100 (256), representing the maximum number of
   possible command values, for regions with an initial command value
   offset of zero (0). The difference of these two values is used for
   regions with non-zero offsets. For example, a region with an Offset
   value of 0x3010 would have a corresponding Length of 0xF0 (0x100
   minus 0x10).

For example, a Baseboard Management Controller will support power
metering capabilities at the network function 0x30, and IPMI commands to
query the BMC device information at the network function 0x06.

The following ASL code shows the use of the OperationRegion term to
describe these IPMI functions:

.. code-block:: 

    Device (IPMI)
    {
        Name (_HID, "IPI0001")                       // IPMI device
        Name (_IFT, 0x1)                             // KCS system interface type
        OperationRegion (DEVC, IPMI, 0x0600, 0x100)  // Device info network function
        OperationRegion (POWR, IPMI, 0x3000, 0x100)  // Power network function
    }

Notice that these operation regions in this example are defined within
the immediate context of the 'owning' IPMI device. This ensures the
correct operation region handler will be used, based on the value
returned by the \_IFT object. Each definition corresponds to a separate
network function, and happens to use an initial command value offset of
zero (0).

.. _declaring-ipmi-fields:

Declaring IPMI Fields
^^^^^^^^^^^^^^^^^^^^^^^

As with other regions, IPMI operation regions are only accessible via
the Field term. Each field element is assigned a unique command value
and represents a virtual command for the targeted network function.

The syntax for the Field term (from :ref:`event-declare-event-synchronization-object` ) is described below::

  Field(
    RegionName,       // NameString=>OperationRegion
    AccessType,       // AccessTypeKeyword - BufferAcc
    LockRule,         // LockRuleKeyword
    UpdateRule        // UpdateRuleKeyword - ignored
  ) {FieldUnitList}

Where:

-  RegionName specifies the operation region name previously defined for
   the network function.
-  AccessType must be set to BufferAcc. This indicates that access to
   field elements will be done using a region-specific data buffer. For
   this access type, the field handler is not aware of the data buffer's
   contents which may be of any size. When a field of this type is used
   as the source argument in an operation it simply evaluates to a
   buffer. When used as the destination, however, the buffer is passed
   bi-directionally to allow data to be returned from write operations.
   The modified buffer then becomes the response message of that
   command. This is slightly different than the normal case in which the
   execution result is the same as the value written to the destination.
   Note that the source is never changed, since it only represents a
   virtual register for a particular IPMI command.
-  LockRule indicates if access to this operation region requires
   acquisition of the Global Lock for synchronization. This field should
   be set to Lock on system with firmware that may access the BMC via
   IPMI, and NoLock otherwise.
-  UpdateRule is not applicable to IPMI operation regions since each
   virtual register is accessed in its entirety. This field is ignored
   for all IPMI field definitions.

IPMI operation regions require that all field elements be declared at
command value granularity. This means that each virtual register cannot
be broken down to its individual bits within the field definition.

Access to sub-portions of virtual registers can be done only outside of
the field definition. This limitation is imposed both to simplify the
IPMI interface and to maintain consistency with the physical model
defined by the IPMI specification.

Since the system interface used for IPMI communication is determined by
the \_IFT object under the IPMI device, there is no need for using of
the AccessAs term within the field definition. In fact its usage will be
ignored by the operation handler.

For example, the register at command value 0xC1 for the power meter
network function might represent the command to set a BMC enforced power
limit, while the register at command value 0xC2 for the same network
function might represent the current configured power limit. At the same
time, the register at command value 0xC8 might represent the latest
power meter measurement.

The following ASL code shows the use of the OperationRegion, Field, and
Offset terms to represent these virtual registers:

.. code-block:: 

    OperationRegion(POWR, IPMI, 0x3000, 0x100) // Power network function
    Field(POWR, BufferAcc, NoLock, Preserve)
    {
        Offset(0xC1),             // Skip to command value 0xC1
        SPWL, 8,                  // Set power limit [command value 0xC1]
        GPWL, 8,                  // Get power limit [command value 0xC2]
        Offset(0xC8),             // Skip to command value 0xC8
        GPMM, 8                   // Get power meter measurement [command value 0xC8]
    }

Notice that command values are equivalent to the field element's byte
offset (for example, SPWL=0xC1, GPWL=0xC2, GPMM=0xC8).


.. _declaring-and-using-ipmi-request-and-response-buffer:

Declaring and Using IPMI Request and Response Buffer
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Since each virtual register in the IPMI operation region represents an
individual IPMI command, and the operation relies on use of
bi-directional buffer, a common buffer structure is required to
represent the request and response messages. The use of a data buffer
for IPMI transactions allows AML to receive status and data length
values.

The IPMI data buffer is defined as a fixed-length 66-byte buffer that,
if represented using a 'C'-styled declaration, would be modeled as
follows::

  typedef struct
  {
    BYTE Status;    // Byte 0 of the data buffer
    BYTE Length;    // Byte 1 of the data buffer
    BYTE[64] Data;  // Bytes 2 through 65 of the data buffer
  }

Where:

-  Status (byte 0) indicates the status code of a given IPMI command.
   See :ref:`ipmi-status-code`  for more information.
-  Length (byte 1) specifies the number of bytes of valid data that
   exists in the data buffer. Valid Length values are 0 through 64.
   Before the operation is carried out, this value represents the length
   of the request data buffer. Afterwards, this value represents the
   length of the result response data buffer.
-  Data (bytes 65-2) represents a 64-byte buffer, and is the location
   where actual data is stored. Before the operation is carried out,
   this represents the actual request message payload. Afterwards, this
   represents the response message payload as returned by the IPMI
   command.

For example, the following ASL shows the use of the IPMI data buffer to
carry out a command for a power function. This code is based on the
example ASL presented in :ref:`declaring-ipmi-fields`  which lists the operation region and field definitions for
relevant IPMI power metering commands.

 
.. code-block:: 

    /* Create the IPMI data buffer */
    Name(BUFF, Buffer(66){})            // Create IPMI data buffer as BUFF
    CreateByteField(BUFF, 0x00, STAT)   // STAT = Status (Byte)
    CreateByteField(BUFF, 0x01, LENG)   // LENG = Length (Byte)
    CreateByteField(BUFF, 0x02, MODE)   // MODE = Mode (Byte)
    CreateByteField(BUFF, 0x03, RESV)   // RESV = Reserved (Byte)

    LENG = 0x2                          // Request message is 2 bytes long
    MODE = 0x1                          // Set Mode to 1

    BUFF = (GPMM = BUFF)                // Write the request into the GPMM command,
                                        // then read the results

    CreateByteField (BUFF, 0x02, CMPC)  // CMPC = Completion code (Byte)
    CreateWordField (BUFF, 0x03, APOW)  // APOW = Average power measurement (Word)

    If ((STAT == 0x0) && (CMPC == 0x0)) // Successful?
    {
        Return (APOW)                   // Return the average power measurement
    }
    Else
    {
        Return (Ones)                   // Return invalid
    }

Notice the use of the CreateField primitives to access the data buffer's
sub-elements (Status, Length, and Data), where Data (bytes 65-2) is
'typecast' into different fields (including the result completion code).

The example above demonstrates the use of the Store() operator and the
bi-directional data buffer to invoke the actual IPMI command represented
by the virtual register. The inner Store() writes the request message
data buffer to the IPMI operation region handler, and invokes the
command. The outer Store() takes the result of that command and writes
it back into the data buffer, this time representing the response
message.

.. _ipmi-status-code:

IPMI Status Code
^^^^^^^^^^^^^^^^^

Every IPMI command results in a status code returned as the first byte
of the response message, contained in the bi-directional data buffer.
This status code can indicate success, various errors, and possibly
timeout from the IPMI operation handler. This is necessary because it is
possible for certain IPMI commands to take up to 5 seconds to carry out,
and since an AML Store() operation is synchronous by nature, it is
essential to make sure the IPMI operation returns in a timely fashion so
as not to block the AML interpreter in the OSPM.

-  This status code is different than the IPMI completion code, which is
   returned as the first byte of the response message in the data buffer
   payload. The completion code is described in the complete IPMI
   specification.

.. list-table:: IPMI Status Codes
   :name: ipmi-status-codes
   :widths: 10 20 70
         
   - 
      - **Status Code**
      - **Name**
      - **Description**
   - 
      - 00h
      - IPMI OK
      - Indicates the command has been successfully completed.
   - 
      - 07h
      - IPMI Unknown Failure
      - Indicates failure because of an unknown IPMI error.
   - 
      - 10h
      - IPMI Command Operation Timeout
      - Indicates the operation timed out.


.. _declaring-generalpurposeio-operation-regions:

Declaring GeneralPurposeIO Operation Regions
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%

For GeneralPurposeIO Operation Regions, the syntax for the OperationRegion term (from section :ref:`operationregion-declare-operation-region`) is described below::

  OperationRegion (
    RegionName,         // NameString
    RegionSpace,        // RegionSpaceKeyword
    Offset,             // TermArg=>Integer
    Length              // TermArg=>Integer
  )

Where:

-  *RegionName* specifies a name for this GeneralPurposeIO region (for
   example, "GPI1").
-  *RegionSpace* must be set to GeneralPurposeIO (operation region type
   value 0x08).
-  *Offset* is ignored for the GeneralPurposeIO RegionSpace.
-  *Length* is the maximum number of GPIO IO pins to be included in the
   Operation Region, rounded up to the next byte.

GeneralPurposeIO OpRegions must be declared within the scope of the GPIO
controller device being accessed.


.. _declaring-generalpurposeio-fields:

Declaring GeneralPurposeIO Fields
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

As with other regions, GeneralPurposeIO operation regions are only
accessible via the Field term. Each field element represents a subset of
the *length* bits declared in the OpRegion declaration. The pins within
the OpRegion that are accessed via a given field name are defined by a
Connection descriptor. The total number of defined field bits following
a connection descriptor must equal the number of pins listed in the
descriptor.

The syntax for the Field term (from :ref:`field-declare-field-objects`) is described below::

   Field(
     RegionName,  // NameString=>OperationRegion
     AccessType,  // AccessTypeKeyword
     LockRule,    // LockRuleKeyword
     UpdateRule   // UpdateRuleKeyword - ignored
   ) {FieldUnitList}

Where:

-  *RegionName* specifies the operation region name previously
   declared.
-  *AccessType* must be set to ByteAcc.
-  *LockRule* indicates if access to this operation region requires
   acquisition of the Global Lock for synchronization. Note that, on
   HW-reduced ACPI platforms, this field must be set to NoLock.
-  *UpdateRule* is not applicable to GeneralPurposeIO operation regions
   since Preserve is always required. This field is ignored for all
   GeneralPurposeIO field definitions.

The following ASL code shows the use of the OperationRegion, Field, and
Offset terms as they apply to GeneralPurposeIO space.

.. code-block::

    Device(DEVA) //An Arbitrary Device Scope
    {
        // Other required stuff for this device
        Name (GMOD, ResourceTemplate () 
          //An existing GPIO Connection (to be used later)
        {
            //2 Outputs that define the Power mode of the device
            GpioIo (Exclusive, PullDown, , , , "\\_SB.GPI2") {10, 12}
        })
    } //End DEVA

    Device (GPI2) //The OpRegion declaration, and the \_REG method, 
                  //must be in the controller's namespace scope
    {
        //Other required stuff for the GPIO controller
        OperationRegion(GPO2, GeneralPurposeIO, 0, 1) 
            // Note: length of 1 means region is less than 1 byte (8 pins) long
        Method(_REG,2)
        { 
            // Track availability of GeneralPurposeIO space
        }
    }
     
    Device (DEVB) //Access some GPIO Pins from this device scope 
                  //to change the device's power mode
    {
        //.. Other required stuff for this device

        Name(_DEP, Package() {"\\_SB.GPI2"}) //OpRegion Dependency hint for OSPM
        Field(\_SB.GPI2.GPO2, ByteAcc, NoLock, Preserve)
        {
            Connection (GMOD), // Re-Use an existing connection (defined elsewhere)
            MODE, 2,           // Power Mode
            Connection (GpioIo(Exclusive, PullUp, , , , "\\_SB.GPI2") {7}),
            STAT, 1,           // e.g. Status signal from the device
            Connection (GpioIo (Exclusive, PullUp, , , , "\\_SB.GPI2") {9}),
            RSET, 1            // e.g. Reset signal to the device
        }

        Method(_PS3)
        {
            If (1)            // Make sure GeneralPurposeIO OpRegion is available
            {
                MODE = 0x03   //Set both MODE bits. Power Mode 3
            }
        }
    } //End DEVB


.. _declaring-genericserialbus-operation-regions:

Declaring GenericSerialBus Operation Regions
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%

For GenericSerialBus Operation Regions, the syntax for the
OperationRegion term (from :ref:`operationregion-declare-operation-region` ) is described below::

  OperationRegion (
    RegionName,     // NameString
    RegionSpace,    // RegionSpaceKeyword
    Offset,         // TermArg=>Integer
    Length          // TermArg=>Integer
  )

Where:

-  RegionName specifies a name for this region (for example, TOP1).
-  RegionSpace must be set to GenericSerialBus (operation region type
   value 0x09).
-  Offset specifies the initial command value offset for the target
   device. For example, the value 0x00 refers to a command value offset
   of zero (0). Raw protocols ignore this value.
-  Length is set to the 0x100 (256), representing the maximum number of
   possible command values.
-  The Operation Region must be declared within the scope of the Serial
   Bus controller device.

The following ASL code shows the use of the OperationRegion, Field, and
Offset terms as they apply to SPB space.

.. code-block-asl-snippet::

    Scope(\_SB.I2C)
    {
        Name (SDB0, ResourceTemplate()
        {
            I2CSerialBusV2(0x4a,,100000,," 
                \\_SB.I2C",,,,,RawDataBuffer(){1,2,3,4,5,6})
        })

        OperationRegion(TOP1, GenericSerialBus, 0x00, 0x100) 
           // GenericSerialBus device at command offset 0x00
        Field(TOP1, BufferAcc, NoLock, Preserve)
        {
            Connection(SDB0), 
              // Use the Resource Descriptor defined above
            AccessAs(BufferAcc, AttribWord), 
              // Use the GenericSerialBus Read/Write Word protocol
            FLD0, 8,  // Virtual register at command value 0.
            FLD1, 8   // Virtual register at command value 1.
        }

        Field(TOP1, BufferAcc, NoLock, Preserve)
        {
            Connection(I2CSerialBusV2(0x5a,,100000,," 
                \\_SB.I2C",,,,,RawDataBuffer(){1,6})),
            AccessAs(BufferAcc, AttribBytes (16)),
            FLD2, 8   // Virtual register at command value 0.
        }

        // Create the GenericSerialBus data buffer

        Name(BUFF, Buffer(34){})  // Create GenericSerialBus data buffer as BUFF

        CreateByteField(BUFF, 0x00, STAT)  // STAT = Status (Byte)
        CreateWordField(BUFF, 0x02, DATA)  // DATA = Data (Word)
    }

The Operation Region in this example is defined within the scope of the target controller device, I2C.

GenericSerialBus regions are only accessible via the Field term (see Declare Field Objects). GenericSerialBus protocols are assigned to field elements using the AccessAs term (see "ASL Macros") within the field definition. 

.. list-table:: Accsessor Type Values
   :name: accsessor-type-values
   :widths: 20 10 20
   
   - 
      - Accessor Type
      - Value
      - Description
   - 
      - AttribQuick
      - 0x02
      - Read/Write Quick Protocol
   - 
      - AttribSendReceive
      - 0x04
      - Send/Receive Byte Protocol
   - 
      - AttribByte
      - 0x06
      - Read/Write Byte Protocol
   - 
      - AttribWord
      - 0x08
      - Read/Write Word Protocol
   - 
      - AttribBlock
      - 0x0A
      - Read/Write Block Protocol
   - 
      - AttribBytes
      - 0x0B
      - Read/Write N-Bytes Protocol
   - 
      - AttribProcessCall
      - 0x0C
      - Process Call Protocol
   - 
      - AttribBlockProcessCall
      - 0x0D
      - Write Block-Read Block Process Call Protocol
   - 
      - AttribRawBytes
      - 0x0E
      - Raw Read/Write N-Bytes Protocol
   - 
      - AttribRawProcessBytes
      - 0x0F
      - Raw Process Call Protocol


.. _declaring-genericserialbus-fields:

Declaring GenericSerialBus Fields
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

As with other regions, GenericSerialBus operation regions are only
accessible via the Field term. Each field element is assigned a unique
command value and represents a virtual register on the targeted
GenericSerialBus device.

The syntax for the Field term (see :numref:`field-declare-field-objects`) is described below::

  Field(
    RegionName,    // NameString=>OperationRegion
    AccessType,    // AccessTypeKeyword
    LockRule,      // LockRuleKeyword - ignored for Hardware-reduced ACPI platforms
    UpdateRule     // UpdateRuleKeyword - ignored
  ) {FieldUnitList}

Where:

-  RegionName specifies the operation region name previously defined for
   the device.
-  AccessType must be set to BufferAcc. This indicates that access to
   field elements will be done using a region-specific data buffer. For
   this access type, the field handler is not aware of the data buffer's
   contents which may be of any size. When a field of this type is used
   as the source argument in an operation it simply evaluates to a
   buffer. When used as the destination, however, the buffer is passed
   bi-directionally to allow data to be returned from write operations.
   The modified buffer then becomes the execution result of that
   operation. This is slightly different than the normal case in which
   the execution result is the same as the value written to the
   destination. Note that the source is never changed, since it could be
   a read only object (see :ref:`declaring-and-using-a-genericserialbus-data-buffer`).
-  LockRule indicates if access to this operation region requires
   acquisition of the Global Lock for synchronization. This field should
   be set to Lock on system with firmware that may access the
   GenericSerialBus, and NoLock otherwise. On Hardware-reduced ACPI
   platforms, there is not a global lock so this parameter is ignored.
-  UpdateRule is not applicable to GenericSerialBus operation regions
   since each virtual register is accessed in its entirety. This field
   is ignored for all GenericSerialBus field definitions.

GenericSerialBus operation regions require that all field elements be
declared at command value granularity. This means that each virtual
register cannot be broken down to its individual bits within the field
definition.

Access to sub-portions of virtual registers can be done only outside of
the field definition. This limitation is imposed to simplify the
GenericSerialBus interface.

GenericSerialBus protocols are assigned to field elements using the
AccessAs term within the field definition. The syntax for this term
(from :ref:`asl-root-and-secondary-terms`) is described below::

  AccessAs(
    AccessType, //AccessTypeKeyword
    AccessAttribute //Nothing \| ByteConst \| AccessAttribKeyword
  )

Where:

-  AccessType must be set to BufferAcc.
-  AccessAttribute indicates the GenericSerialBus protocol to assign to
   command values that follow this term. See:ref:`using-the-genericserialbus-protocols` for a listing of the GenericSerialBus
   protocols.

An AccessAs term must appear in a field definition to set the initial
GenericSerialBus protocol for the field elements that follow. A maximum
of one GenericSerialBus protocol may be defined for each field element.
Devices supporting multiple protocols for a single command value can be
modeled by specifying multiple field elements with the same offset
(command value), where each field element is preceded by an AccessAs
term specifying an alternate protocol.

For GenericSerialBus operation regions, connection attributes must be
defined for each set of field elements. GenericSerialBus resources are
assigned to field elements using the Connection term within the field
definition. The syntax for this term (from :ref:`connection-declare-field-connection-attributes`  "Connection
(Declare Field Connection Attributes)") is described below::

  *Connection* ( *ConnectionResourceObj* )

Where:

-  ConnectionResourceObj points to a Serial Bus Resource Connection
   Descriptor (see :ref:`genericserialbus-connection-descriptors`  for valid types), or a named object
   that specifies a buffer field containing the connection resource
   information.

Each Field definition references the initial command offset specified in
the operation region definition. The offset is iterated for each
subsequent field element defined in that respective Field. If a new
connection is described in the same Field definition, the offset will
not be returned to its initial value and a new Field must be defined to
inherit the initial command value offset from the operation region
definition. The following example illustrates this point.

.. code-block-asl-snippet::

    OperationRegion (TOP1, GenericSerialBus, 0x00, 0x100)  //Initial offset is 0
    Field (TOP1, BufferAcc, NoLock, Preserve)
    {
        Connection (I2CSerialBusV2 (0x5a,,100000,,"\\_SB.I2C",,,,,RawDataBuffer(){1,6})),
        Offset (0x0),
        AccessAs(BufferAcc, AttribBytes (4)),
        TFK1, 8, //TFK1 at command value offset 0
        TFK2, 8, //TFK2 at command value offset 1
        Connection(I2CSerialBusV2(0x5c,,100000,,"\\_SB.I2C",,,,,RawDataBuffer(){3,1})),
        AccessAs(BufferAcc, AttribBytes (12)),
        TS1, 8 //TS1 at command value offset 2
    }

    Field (TOP1, BufferAcc, NoLock, Preserve)
    {
        Connection(I2CSerialBusV2(0x5b,,100000,,"\\_SB.I2C",,,,,RawDataBuffer(){2,9})),
        AccessAs(BufferAcc, AttribByte),
        TM1, 8 //TM1 at command value offset 0
    }


.. _declaring-and-using-a-genericserialbus-data-buffer:

Declaring and Using a GenericSerialBus Data Buffer
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The use of a data buffer for GenericSerialBus transactions allows AML to
receive status and data length values, as well as making it possible to
implement the Process Call protocol. The BufferAcc access type is used
to indicate to the field handler that a region-specific data buffer will
be used.

 

For GenericSerialBus operation regions, this data buffer is defined as
an arbitrary length buffer that, if represented using a 'C'-styled
declaration, would be modeled as follows::

  typedef struct
  {
     BYTE Status;      // Byte 0 of the data buffer
     BYTE Length;      // Byte 1 of the data buffer
     BYTE[x-1] Data;   // Bytes 2-x of the arbitrary length data buffer,
  }                    // where x is the last index of the overall buffer

Where:

-  Status (byte 0) indicates the status code of a given GenericSerialBus
   transaction.
-  Length (byte 1) specifies the number of bytes of valid data that
   exists in the data buffer (bytes 2-x). Use of this field is only defined
   for the Read/Write Block protocol. For other protocols--where the data
   length is implied by the protocol--this field is reserved. Since this field
   is one byte, the maximum length of the data buffer is 255.
-  Data (bytes 2-x) represents an arbitrary length buffer, and is the
   location where actual data is stored.

For example, the following ASL shows the use of the GenericSerialBus
data buffer for performing transactions to a Smart Battery device.
 
.. code-block-asl-snippet::

    /* Create the GenericSerialBus data buffer */

    Name (BUFF, Buffer (34){})          // Create GenericSerialBus data buffer as BUFF
    CreateByteField (BUFF, 0x00, STAT)  // STAT = Status (Byte)
    CreateByteField (BUFF, 0x01, LEN)   // LEN = Length (Byte)
    CreateWordField (BUFF, 0x02, DATW)  // DATW = Data (Word - Bytes 2 & 3)
    CreateField (BUFF, 0x10, 256, DBUF) // DBUF = Data (Block - Bytes 2-33)

    /* Read the battery temperature */

    BUFF = BTMP // Invoke Read Word transaction

    If (STAT == 0x00)    // Successful?
    {
        // DATW = Battery temperature in 1/10th degrees Kelvin
    }
     
    /* Read the battery manufacturer name */

    BUFF = MFGN          // Invoke Read Blocktransaction

    If (STAT == 0x00)    // Successful?
    {
        // LEN = Length of the manufacturer name
        // DBUF = Manufacturer name (as a counted string)
    }

Notice the use of the CreateField primitives to access the data buffer's
sub-elements (Status, Length, and Data), where Data (bytes 2-33) is
'typecast' as both word (DATW) and block (DBUF) data.

The example above demonstrates the use of the Store() operator to invoke
a Read Block transaction to obtain the name of the battery manufacturer.
Evaluation of the source operand (MFGN) results in a 34-byte buffer that
gets copied by Store() to the destination buffer (BUFF).

Capturing the results of a write operation, for example to check the
status code, requires an additional Store() operator, as shown below::

  BUFF = (MFGN = BUFF)
  If (STAT == 0x00)      // Transaction successful?
  {
      ...
  }

Note that the outer Store() copies the results of the Write Block
transaction back into BUFF. This is the nature of BufferAcc's
bi-directionality. It should be noted that storing (or parsing) the
result of a GenericSerialBus Write transaction is not required although
useful for ascertaining the outcome of a transaction.

GenericSerialBus Process Call protocols require similar semantics due to
the fact that only destination operands are passed bi-directionally.
These transactions require the use of the double-Store() semantics to
properly capture the return results.


.. _using-the-genericserialbus-protocols:

Using the GenericSerialBus Protocols
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

This section provides information and examples on how each of the
GenericSerialBus protocols can be used to access GenericSerialBus
devices from AML.

**Read/Write Quick (AttribQuick)**

The GenericSerialBus Read/Write Quick protocol (AttribQuick) is
typically used to control simple devices using a device-specific binary
command (for example, ON and OFF). Command values are not used by this
protocol and thus only a single element (at offset 0) can be specified
in the field definition. This protocol transfers no data.

The following ASL code illustrates how a device supporting the
Read/Write Quick protocol should be accessed:

.. code-block-asl-snippet::

    OperationRegion (TOP1, GenericSerialBus, 0x00, 0x100) 
      // GenericSerialBus device at command value offset 0
    Field (TOP1, BufferAcc, NoLock, Preserve)
    {
        Connection (I2CSerialBusV2 (0x5a,,100000,,"\\_SB.I2C",,,,,RawDataBuffer (){1,6})),
        AccessAs (BufferAcc, AttribQuick), 
                                   // Use the GenericSerialBus Read/Write Quick protocol
        FLD0, 8                    // Virtual register at command value 0.
    }

    /* Create the GenericSerialBus data buffer */

    Name (BUFF, Buffer (2){})          // Create GenericSerialBus data buffer as BUFF
    CreateByteField (BUFF, 0x00, STAT) // STAT = Status (Byte)

    /* Signal device (e.g. OFF) */

    BUFF = FLD0                        // Invoke Read Quick transaction
    If (STAT == 0x00)                  // Was the transactions successful?
    {
        ...
    }
     
    /* Signal device (e.g. ON) */

    FLD0 = FLD0 // Invoke Write Quick transaction

In this example, a single field element (FLD0) at offset 0 is defined to
represent the protocol's read/write bit. Access to FLD0 will cause a
GenericSerialBus transaction to occur to the device. Reading the field
results in a Read Quick, and writing to the field results in a Write
Quick. In either case data is not transferred--access to the register is
simply used as a mechanism to invoke the transaction.

**Send/Receive Byte (AttribSendReceive)**

The GenericSerialBus Send/Receive Byte protocol (AttribSendReceive)
transfers a single byte of data. Like Read/Write Quick, command values
are not used by this protocol and thus only a single element (at offset
0) can be specified in the field definition.

The following ASL code illustrates how a device supporting the
Send/Receive Byte protocol should be accessed:

.. code-block-asl-snippet::

    OperationRegion (TOP1, GenericSerialBus, 0x00, 0x100) 
        // GenericSerialBus device at command value offset 0
    Field (TOP1, BufferAcc, NoLock, Preserve)
    {
        Connection (I2CSerialBusV2 (0x5a,,100000,,"\\_SB.I2C",,,,,RawDataBuffer (){1,6})),
        AccessAs(BufferAcc, AttribSendReceive),  
            // Use the GenericSerialBus Send/Receive Byte protocol
        FLD0, 8 // Virtual register at command value 0.
    }

    // Create the GenericSerialBus data buffer

    Name (BUFF, Buffer (3){})              // Create GenericSerialBus data buffer as BUFF
    CreateByteField (BUFF, 0x00, STAT)     // STAT = Status (Byte)
    CreateByteField (BUFF, 0x02, DATA)     // DATA = Data (Byte)

    // Receive a byte of data from the device

    BUFF = FLD0 // Invoke a Receive Byte transaction
    If (STAT == 0x00)                      // Successful?
    {
                                           // DATA = Received byte...
    }

    // Send the byte '0x16' to the device

    DATA = 0x16                            // Save 0x16 into the data buffer
    FLD0 = BUFF                            //Invoke a Send Byte transaction

In this example, a single field element (FLD0) at offset 0 is defined to
represent the protocol's data byte. Access to FLD0 will cause a
GenericSerialBus transaction to occur to the device. Reading the field
results in a Receive Byte, and writing to the field results in a Send
Byte.

**Read/Write Byte (AttribByte)**

The GenericSerialBus Read/Write Byte protocol (AttribByte) also
transfers a single byte of data. But unlike Send/Receive Byte, this
protocol uses a command value to reference up to 256 byte-sized virtual
registers.

The following ASL code illustrates how a device supporting the
Read/Write Byte protocol should be accessed:

.. code-block-asl-snippet::

    OperationRegion (TOP1, GenericSerialBus, 0x00, 0x100) 
        // GenericSerialBus device at command value offset
    Field (TOP1, BufferAcc, NoLock, Preserve)
    {
        Connection (I2CSerialBusV2 (0x5a,,100000,,"\\_SB.I2C",,,,,RawDataBuffer (){1,6})),
        AccessAs(BufferAcc, AttribByte), // Use the GenericSerialBus Read/Write Byte protocol
        FLD0, 8,                         // Virtual register at command value 0.
        FLD1, 8,                         // Virtual register at command value 1.
        FLD2, 8                          // Virtual register at command value 2.
    }

    // Create the GenericSerialBus data buffer

    Name (BUFF, Buffer (3){})

    // Create GenericSerialBus data buffer as BUFF

    CreateByteField (BUFF, 0x00, STAT)   // STAT = Status (Byte)
    CreateByteField (BUFF, 0x02, DATA)   // DATA = Data (Byte)

    // Read a byte of data from the device using command value 1

    BUFF = FLD1                          // Invoke a Read Byte transaction
    If (STAT == 0x00)                    // Successful?
    {
                                         // DATA = Byte read from FLD1...
    }

    // Write the byte '0x16' to the device using command value 2

    DATA = 0x16                          // Save 0x16 into the data buffer
    FLD2 = BUFF                          // Invoke a Write Byte transaction

In this example, three field elements (FLD0, FLD1, and FLD2) are defined
to represent the virtual registers for command values 0, 1, and 2.
Access to any of the field elements will cause a GenericSerialBus
transaction to occur to the device. Reading FLD1 results in a Read Byte
with a command value of 1, and writing to FLD2 results in a Write Byte
with command value 2.

**Read/Write Word (AttribWord)**

The GenericSerialBus Read/Write Word protocol (AttribWord) transfers 2
bytes of data. This protocol also uses a command value to reference up
to 256 word-sized virtual device registers.

The following ASL code illustrates how a device supporting the
Read/Write Word protocol should be accessed:

.. code-block-asl-snippet::

    OperationRegion (TOP1, GenericSerialBus, 0x00, 0x100) 
        // GenericSerialBus device at command value offset 0
    Field (TOP1, BufferAcc, NoLock, Preserve)
    {
        Connection (I2CSerialBusV2 (0x5a,,100000,,"\\_SB.I2C",,,,,RawDataBuffer (){1,6})),
        AccessAs (BufferAcc, AttribWord),   
                   // Use the GenericSerialBus Read/Write Word protocol
        FLD0, 8,   // Virtual register at command value 0.
        FLD1, 8,   // Virtual register at command value 1.
        FLD2, 8    // Virtual register at command value 2.
    }

    // Create the GenericSerialBus data buffer

    Name(BUFF, Buffer(6){})            // Create GenericSerialBus data buffer as BUFF
    CreateByteField(BUFF, 0x00, STAT)  // STAT = Status (Byte)
    CreateWordField(BUFF, 0x02, DATA)  // DATA = Data (Word)

    /* Read two bytes of data from the device using command value 1 */

    BUFF = FLD1                        // Invoke a Read Word transaction
    If (STAT == 0x00)                  // Was the transaction successful?
    {
                                       // DATA = Word read from FLD1...
    }

    /* Write the word '0x5416' to the device using command value 2 */

    DATA = 0x5416                      // Save 0x5416 into the data buffer
    FLD2 = BUFF                        // Invoke a Write Word transaction

In this example, three field elements (FLD0, FLD1, and FLD2) are defined
to represent the virtual registers for command values 0, 1, and 2.
Access to any of the field elements will cause a GenericSerialBus
transaction to occur to the device. Reading FLD1 results in a Read Word
with a command value of 1, and writing to FLD2 results in a Write Word
with command value 2.

Notice that although accessing each field element transmits a word (16
bits) of data, the fields are listed as 8 bits each. The actual data
size is determined by the protocol. Every field element is declared with
a length of 8 bits so that command values and byte offsets are
equivalent.

**Read/Write Block (AttribBlock)**

The GenericSerialBus Read/Write Block protocol (AttribBlock) transfers
variable-sized data. This protocol uses a command value to reference up
to 256 block-sized virtual registers.

The following ASL code illustrates how a device supporting the
Read/Write Block protocol should be accessed:

.. code-block-asl-snippet::

    OperationRegion (TOP1, GenericSerialBus, 0x00, 0x100)
    Field (TOP1, BufferAcc, NoLock, Preserve)
    {
        Connection (I2CSerialBusV2 (0x5a,,100000,,"\\_SB.I2C",,,,,RawDataBuffer(){1,6})),
        Offset(0x0),
        AccessAs(BufferAcc, AttribBlock),
        TFK1, 8,
        TFK2, 8
    }

    // Create the GenericSerialBus data buffer

    Name (BUFF, Buffer (34){})         // Create SerialBus buf as BUFF
    CreateByteField (BUFF, 0x00, STAT) // STAT = Status (Byte)
    CreateBytefield (BUFF, 0x01, LEN)  // LEN = Length (Byte)
    CreateWordField (BUFF, 0x03, DATW) // DATW = Data (Word - Bytes 2 & 3, or 16 bits)
    CreateField (BUFF, 16, 256, DBUF)  // DBUF = Data (Bytes 2-33)
    CreateField (BUFF, 16, 32, DATD)   // DATD = Data (DWord)

    /* Read block of data from the device using command value 0 */

    BUFF = TFK1
    If (STAT != 0x00)
    {
        Return (0)
    }

    /* Read block of data from the device using command value 1 */

    BUFF = TFK2
    If (STAT != 0x00)
    {
        Return (0)
    }


In this example, two field elements (TFK1, and TFK2) are defined to
represent the virtual registers for command values 0 and 1. Access to
any of the field elements will cause a GenericSerialBus transaction to
occur to the device.

Writing blocks of data requires similar semantics, such as in the
following example::

    Store (16, LEN)       // In bits, so 4 bytes
    LEN = 16
    BUFF = (TFK1 = BUFF)
    If (STAT == 0x00)     // Was the transaction successful?
    {
        ...
    }

This accessor is not viable for some SPBs because the bus may not
support the appropriate functionality. In cases that variable length
buffers are desired but the bus does not support block accessors, refer
to the SerialBytes protocol.

**Word Process Call (AttribProcessCall)**

The GenericSerialBus Process Call protocol (AttribProcessCall) transfers
2 bytes of data bi-directionally (performs a Write Word followed by a
Read Word as an atomic transaction). This protocol uses a command value
to reference up to 256 word-sized virtual registers.

The following ASL code illustrates how a device supporting the Process
Call protocol should be accessed:

.. code-block-asl-snippet::

    OperationRegion (TOP1, GenericSerialBus, 0x00, 0x100) 
        // GenericSerialBus device at slave address 0x42
    Field (TOP1, BufferAcc, NoLock, Preserve)
    {
        Connection (I2CSerialBusV2 (0x5a,,100000,,"\\_SB.I2C",,,,,RawDataBuffer(){1,6})),
        AccessAs (BufferAcc, AttribProcessCall),   
           // Use the GenericSerialBus Process Call protocol
        FLD0, 8,                          // Virtual register at command value 0.
        FLD1, 8,                          // Virtual register at command value 1.
        FLD2, 8                           // Virtual register at command value 2.
    }

    // Create the GenericSerialBus data buffer

    Name (BUFF, Buffer (6){})             // Create GenericSerialBus data buffer as BUFF
    CreateByteField (BUFF, 0x00, STAT)    // STAT = Status (Byte)
    CreateWordField (BUFF, 0x02, DATA)    // DATA = Data (Word)

    /* Process Call with input value '0x5416' to the device using command value 1 */

    DATA = 0x5416                         // Save 0x5416 into the data buffer

    BUFF = (FLD1 = BUFF)                  // Invoke a Process Call transaction
    If (STAT == 0x00)                     // Was the transaction successful?
    {
        // DATA = Word returned from FLD1...
    }

In this example, three field elements (FLD0, FLD1, and FLD2) are defined
to represent the virtual registers for command values 0, 1, and 2.
Access to any of the field elements will cause a GenericSerialBus
transaction to occur to the device. Reading or writing FLD1 results in a
Process Call with a command value of 1. Notice that unlike other
protocols, Process Call involves both a write and read operation in a
single atomic transaction. This means that the Data element of the
GenericSerialBus data buffer is set with an input value before the
transaction is invoked, and holds the output value following the
successful completion of the transaction.

**Block Process Call (AttribBlockProcessCall)**

The GenericSerialBus Block Write-Read Block Process Call protocol
(AttribBlockProcessCall) transfers a block of data bi-directionally
(performs a Write Block followed by a Read Block as an atomic
transaction). This protocol uses a command value to reference up to 256
block-sized virtual registers.

The following ASL code illustrates how a device supporting the Process
Call protocol should be accessed:

.. code-block-asl-snippet::

    OperationRegion (TOP1, GenericSerialBus, 0x00, 0x100)
        // GenericSerialBus device at slave address 0x42
    Field (TOP1, BufferAcc, NoLock, Preserve)
    {
        Connection (I2CSerialBusV2 (0x5a,,100000,,"\\_SB.I2C",,,,,RawDataBuffer(){1,6})),
        AccessAs (BufferAcc, AttribBlockProcessCall), 
            // Use the Block Process Call protocol
        FLD0, 8,                   // Virtual register representing a command value of 0
        FLD1, 8                    // Virtual register representing a command value of 1
    }

    // Create the GenericSerialBus data buffer as BUFF

    Name (BUFF, Buffer (35){})          // Create GenericSerialBus data buffer as BUFF
    CreateByteField (BUFF, 0x00, STAT)  // STAT = Status (Byte)
    CreateByteField (BUFF, 0x01, LEN)   // LEN = Length (Byte)
    CreateField (BUFF, 0x10, 256, DATA) // Data (Block)

    /* Process Call with input value "ACPI" to the device using command value 1 */

    DATA = "ACPI"    // Fill in outgoing data
    LEN = 4          // Length of the valid data not including status (STAT) 
                     // and length (LEN) bytes.
    BUFF = (FLD1 = BUFF)

    If (STAT == 0x00) // Test the status
    {
       // BUFF now contains information returned from PC
       // LEN now equals size of data returned
    }

**Read/Write N Bytes (AttribBytes)**

The GenericSerialBus Read/Write N Bytes protocol (AttribBytes) transfers
variable-sized data. The read transfer byte length of the bi-directional call
specified as a part of the AccessAs attribute.

The following ASL code illustrates how a device supporting the
Read/Write N Bytes protocol should be accessed:

.. code-block-asl-snippet::

    OperationRegion (TOP1, GenericSerialBus, 0x00, 0x100)
    Field (TOP1, BufferAcc, NoLock, Preserve)
    {
        Connection (I2CSerialBusV2 (0x5a,,100000,,"\\_SB.I2C",,,,,RawDataBuffer(){1,6})),
        AccessAs (BufferAcc, AttribBytes (4)),
        TFK1, 8, //TFK1 at command value 0
        TFK2, 8, //TFK2 at command value 1
        Connection (I2CSerialBus (0x5b,,100000,,"\\_SB.I2C",,,,RawDataBuffer (){2,9})),
            // same connection attribute, but different vendor data passed to driver
        AccessAs (BufferAcc, AttribByte),
        TM1, 8 //TM1 at command value 2
    }

    // Create the GenericSerialBus data buffer

    Name (BUFF, Buffer(34) {})          // Create SerialBus buf as BUFF
    CreateByteField (BUFF, 0x00, STAT)  // STAT = Status (Byte)
    CreateBytefield (BUFF, 0x01, LEN)   // LEN = Length (Byte)
    CreateWordField (BUFF, 0x02, DATW)  // DATW = Data (Word - Bytes 2 & 3, or 16 bits)
    CreateField (BUFF, 16, 256, DBUF)   // DBUF = Data (Bytes 2-34)
    CreateField (BUFF, 16, 32, DATD)    // DATD = Data (DWord)

    // Read block of data from the device using command value 0

    BUFF = TFK1
    If (STAT != 0x00)
    {
        Return (0)
    }

    // Write block of data to the device using command value 1

    BUFF = (TFK2 = BUFF)
    If (STAT != 0x00)
    {
        Return (0)
    }

In this example, two field elements (TFK1, and TFK2) are defined to
represent the virtual registers for command values 0 and 1. Access to
any of the field elements will cause a GenericSerialBus transaction to
occur to the device of the length specified in the AccessAttributes.

**Raw Read/Write N Bytes (AttribRawBytes)**

The GenericSerialBus Raw Read/Write N Bytes protocol (AttribRawBytes)
transfers variable-sized data. The read transfer byte length of the bi-
directional transaction specified as a part of the AccessAs attribute.
The initial command value specified in the operation region definition
is ignored by Raw accesses.

The following ASL code illustrates how a device supporting the
Read/Write N Bytes protocol should be accessed:

.. code-block::

    OperationRegion (TOP1, GenericSerialBus, 0x00, 0x100)
    Field (TOP1, BufferAcc, NoLock, Preserve)
    {
        Connection (I2CSerialBusV2 (0x5a,,100000,,"\\_SB.I2C",,,,,RawDataBuffer(){1,6})),
        AccessAs(BufferAcc, AttribRawBytes (4)),
        TFK1, 8
    }

    /* Create the GenericSerialBus data buffer */

    Name(BUFF, Buffer (34){})           // Create SerialBus buf as BUFF
    CreateByteField (BUFF, 0x00, STAT)  // STAT = Status (Byte)
    CreateByteField (BUFF, 0x01, LEN)   // LEN = Length (Byte)
    CreateWordField (BUFF, 0x02, DATW)  // DATW = Data (Word - Bytes 2 & 3, or 16 bits)
    CreateField (BUFF, 16, 256, DBUF)   // DBUF = Data (Bytes 2-34)
    CreateField (BUFF, 16, 32, DATD)    // DATD = Data (DWord)
     
    DATW = 0x0B // Store appropriate reference data for driver to interpret

    /* Read from TFK1 */

    BUFF = TFK1
    If (STAT != 0x00)
    {
        Return (0)
    }

    /* Write to TFK1 */

    BUFF = (TFK1 = BUFF)
    If (STAT != 0x00)
    {
        Return(0)
    }

Access to any field elements will cause a GenericSerialBus transaction
to occur to the device of the length specified in the AccessAttributes.

Raw accesses assume that the writer has knowledge of the bus that the
access is made over and the device that is being accessed. The protocol
may only ensure that the buffer is transmitted to the appropriate
driver, but the driver must be able to interpret the buffer to
communicate to a register.

**Raw Block Process Call (AttribRawProcessBytes)**

The GenericSerialBus Raw Write-Read Block Process Call protocol
(AttribRawProcessBytes) transfers a block of data bi-directionally
(performs a Write Block followed by a Read Block as an atomic
transaction). The read transfer byte length of the bi-directional
transaction specified as a part of the AccessAs attribute. The initial
command value specified in the operation region definition is ignored by
Raw accesses.

The following ASL code illustrates how a device supporting the Process
Call protocol should be accessed:

.. code-block-asl-snippet::

    OperationRegion (TOP1, GenericSerialBus, 0x00, 0x100) 
        // GenericSerialBus device at slave address 0x42
    Field (TOP1, BufferAcc, NoLock, Preserve)
    {
        Connection (I2CSerialBusV2 (0x5a,,100000,,"\\_SB.I2C",,,,,RawDataBuffer (){1,6})),
        AccessAs (BufferAcc, AttribRawProcessBytes (2)), 
            // Use the Raw Bytes Process Call protocol
        FLD0, 8
    }

    // Create the GenericSerialBus data buffer as BUFF

    Name (BUFF, Buffer (34){})          // Create GenericSerialBus data buffer as BUFF
    CreateByteField (BUFF, 0x00, STAT)  // STAT = Status (Byte)
    CreateByteField (BUFF, 0x01, LEN)   // LEN = Length (Byte)
    CreateWordField (BUFF,0x02, DATW)   // Data (Bytes 2 and 3)
    CreateField (BUFF, 0x10, 256, DATA) // Data (Block)

    DATW = 0x0B              //Store appropriate reference data for driver to interpret

    /* Process Call with input value "ACPI" to the device */

    DATA = "ACPI"                      // Fill in outgoing data
    LEN = 4                            // Length of the valid data

    BUFF = (FLD0 = BUFF)               // Execute the PC
    If (STAT == 0x00)                  // Test the status
    {
        // BUFF now contains information returned from PC
        // LEN now equals size of data returned
    }

Raw accesses assume that the writer has knowledge of the bus that the
access is made over and the device that is being accessed. The protocol
may only ensure that the buffer is transmitted to the appropriate
driver, but the driver must be able to interpret the buffer to
communicate to a register.

.. _declaring-pcc-operation-regions:

Declaring PCC Operation Regions
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%

The Platform Communication Channel (PCC) is described in Chapter 14. The
PCC table, described in :ref:`platform-communications-channel-table` , contains information about
PCC subspaces implemented in a given platform, where each subspace is a
unique channel.

Overview
^^^^^^^^^

The PCC Operation Region works in conjunction with the PCC Table (:ref:`platform-communications-channel-table` ). The PCC Operation Region
is associated with the region of the shared memory that follows the PCC
signature. PCC Operation Region must not be used for extended subspaces
of Type 4 (Slave subspaces). PCC subspaces that are earmarked for use as
PCC Operation Regions must not be used as PCC subspaces for standard
ACPI features such as CPPC, RASF, PDTT and MPST. These standard features
must always use the PCC Table instead.


.. _declaring-a-pcc-operationregion:

Declaring a PCC OperationRegion
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The syntax for the *OperationRegion* term (:ref:`operationregion-declare-operation-region`) is described below::

  OperationRegion (
    RegionName,   // NameString
    RegionSpace,  // RegionSpaceKeyword
    Offset,       // TermArg=>Integer
    Length        // TermArg=>Integer
  )

The PCC Operation Region term in ACPI namespace will be defined as follows::

  OperationRegion ([subspace-name], PCC, [subspace-id], Length)

Where:

-  RegionName is set to *[subspace-name]* , which is a unique name for
   this PCC subspace.
-  RegionSpace must be set to *PCC* , operation region type 0x0A
-  Offset must be set to *[subspace-id]* , the subspace ID of this
   channel, as defined in the PCC table (PCCT).
-  Length is the total size of the operation region, and is equal to the
   total size of the fields that succeed the PCC signature in the shared
   memory.


.. _declaring-message-fields-within-a-pcc-operationregion:

Declaring message fields within a PCC OperationRegion
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

For all PCC subspace types, the PCC Operation Region pertains to the
region of PCC subspace that succeeds the PCC signature. The layout of
the Shared Memory Regions is specific to the PCC subspace. The Operation
Region handler must therefore obtain the subspace type first before it
can comprehend and access individual fields within the subspace.

Fields within an Operation region are accessed using the *Field*
keyword, and correspond to the fields that succeed the PCC signature in
the subspace shared memory. The syntax for the *Field* term 
(from :ref:`field-declare-field-objects` ) is as follows::

  Field (
    RegionName,
    AccessType,
    LockRule,
    UpdateRule
  ) {FieldUnitList}

For PCC Operation Regions:

-  RegionName specifies the name of the operation region, declared above
   the field term.
-  AccessType must be set to *ByteAcc* .
-  LockRule indicates if access to this operation region requires
   acquisition of the Global lock for synchronization. This field must
   be set to *NoLock* .
-  UpdateRule is not applicable to PCC operation regions, since each
   command region is accessed in its entirety.

The *FieldUnitList* specifies individual fields within the Shared Memory
Region of the subspace, which depends on the type of subspace. The
declaration of the fields must match the layout of the subspace.
Accordingly, for the Generic Communications subspaces (Types 0-2), the
*FieldUnitList* may be declared as follows::

  Field(NAME, ByteAcc, NoLock, Preserve)
    {
    CMD, 16,      // Command field
    STAT, 16,     // Status field, to be read on completion of the command
    DATA, [Size]  // Communication space of size [Size] bits
  }

Likewise, for the Extended Communication subspaces (Type 3), the
*FieldUnitList* may be declared as follows::

  Field(NAME, ByteAcc, NoLock, Preserve)
  {
    FLGS, 32,     // Command Flags field
    LEN, 32,      // Length field
    CMD, 32,      // Command field
    DATA, [Size]  // Communication space of size [Size] bits
  }

.. _an-example-of-pcc-operation-region-declaration:

An Example of PCC Operation Region Declaration
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

As an example, if a platform feature uses PCC subspace with subspace ID
of 0x02 of subspace Type 3 (Extended PCC communication channel), then
the caller may declare the operation region as follows:

.. code-block::

    OperationRegion(PFRM, PCC, 0x02, 0x10C)
    Field(PFRM, ByteAcc, NoLock, Preserve)
    {
        Offset (4),   // Flags start at offset 4 from beginning of shared memory
        FLGS, 32,     // Command Flags field
        LGTH, 32,     // Length field
        COMD, 32,     // Command field
        COSP, 0x800   // Communication space of size 256 bytes
    }

In this example, PFRM is the name of the subspace dedicated to the
platform feature, and the size of the shared memory region is 0x10C
bytes (256 bytes of communication space and 16 bytes of fields excluding
the PCC Signature).


.. _using-a-pcc-operationregion:

Using a PCC OperationRegion
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The PCC Operation Region handler begins transmission of the message on
the channel when it detects a write to the *CMD* field. The caller must
therefore update all other fields relevant to the operation region
first, and then in the final step, write the command itself. As
explained in :ref:`declaring-message-fields-within-a-pcc-operationregion`, 
the fields to be updated are specific to the subspace type.

For the Generic Communication subspace type (Types 0, 1 and 2), the
order of Operation Region writes would be as follows:

#. Write the command payload into the *DATA* field. StepNumList-1 Write the command payload into the *DATA* field.

#. Write the command into the *CMD* field. 

For the Extended Communication subspace type (Type 3), the order of
Operation Region writes would be as follows:

#. Write the command payload, length and flags into the *CMD* , *LEN* and *FLGS* fields, respectively, in any order of preference. StepNumList-1 Write the command payload, length and flags into the *CMD* , *LEN* and *FLGS* fields, respectively, in any order of preference.

#. Write the command into the *CMD* field.

In the above steps, the fields are as described in :numref:`an-example-of-pcc-operation-region-declaration`. When the
platform completes processing the command, it uses the same subspace
Shared Memory Region to return the response data. The caller can thus
read the Operation Region to retrieve the response data.

If channel errors are encountered during transmission of the command or
its response, the channel reports an error status in the Channel Status
register. The caller must therefore first check the Channel Status
register before processing the return data. For the Generic PCC
Communication Subspaces, the Channel Status register is located in the
Shared Memory Region itself, as described in :ref:`generic-communications-channel-status-field`. The caller
must thus check the *STAT* field in the Operation Region for the
purpose. For the Extended PCC Communication Subspaces, the Channel
Status register is located anywhere in system memory or IO, and pointed
to by the Error Status register field within the Type 3 PCC Subspace
structure, as described in :ref:`extended-pcc-subspaces-types-3-and-4`.


.. _using-the-_reg-method-for-pcc-operation-regions:

Using the \_REG Method for PCC Operation Regions
**********************************************************

It is possible for the OS to include PCC operation region handlers that
only comprehend and support a subset of the possible subspaces defined
in this specification. The OS can provide supplementary information in
the \_REG method in order to indicate which exact subspaces(s) are
supported. To accomplish this, the Arg0 parameter passed to the \_REG
method must include both the Address Space ID (PCC) and a qualifying
Address Space sub-type in Byte 1, as follows:

  Arg0, Byte 0 = PCC = 0x0A
  Arg0, Byte 1 = subspace type as defined in :numref:`platform-communications-channel-subspace-structures`.

The OS may now indicate support for handling PCC operation region subspace Type 3 by invoking the \_REG method with Arg0=0x030A and Arg1 = 0x01.


.. _example-use-of-a-pcc-operationregion:

Example Use of a PCC OperationRegion
**************************************

The following sample ACPI Power Meter (:ref:`power-meters` )
implementation describes how a PCC Operation Region can be used to read
a platform power sensor that is exposed through a platform services
channel. In this sample system, the platform services channel is
implemented as an Extended PCC Communication Channel (Type 3), and
assigned a PCC subspace ID of 0x07 in the PCCT. The sample platform
implements three sensors - two power sensors, associated with CPU
cluster 0 and cluster 1 respectively, and a SoC-level thermal sensor.
The power sensors are read using command 0x15 (READ_POWER_SENSOR), while
the thermal sensor is read using command 0x16 (READ_THERMAL_SENSOR),
both on the platform services channel. The READ_POWER_SENSOR command
take two input parameters called *SensorInstance* and
*MeasurementFormat* , which are appended together to the command as the
payload. *SensorInstance* specifies which power sensor is being
referenced. *MeasurementFormat* specifies the measurement unit (watts or
milliwatts) in which the power consumption is expressed. The command
payload is thus formatted as follows::

  typedef struct
  {
    BYTE SensorInstance;    // Which instance of the sensor is being read
    BYTE MeasurementFormat; // 0 = mW, 1 = W
  } COMMAND_PAYLOAD;

The power sensor for CPU cluster 0 is read by setting SensorInstance to
0x01, while the power sensor for CPU cluster 1 is read by setting
SensorInstance to 0x02.

The response to the command from the platform is of the form::

  typedef struct
  {
    DWORD Reading;   // The sensor value read
    DWORD Status;    // Status of the operation - 0: success, non-zero: error
  } SENSOR_RESPONSE;

Here, the field *Status* pertains to the success or failure of the
requested service. Channel errors can occur independent of the service,
during transmission of the request. A generic placeholder register,
*CHANNEL_STATUS_REG* , and an associated error status field,
*ERROR_STATUS_BIT* , is used as an illustration of how the channel
status register may be read to detect channel errors during transit.

The ACPI Power Meter object may now be implemented for this example platform as follows::

    Device (PMT0)  // ACPI Power Meter object for CPU Cluster 0 Power Sensor
    {
        Name (_HID, "ACPI000D")  // ACPI Power Meter device

        // The Operation Region declaration, based on "An Example of PCC Operation  
        // Region Declaration" described earlier in this chapter.

        OperationRegion (PFRM, PCC, 0x07, 0x8C)
        Field(PFRM, ByteAcc, NoLock, Preserve)
        {
        FLGS, 32,                // Command Flags field
        LEN, 32,                 // Length field
        CMD, 32,                 // Command field
        DATA, 0x400              // Communication space of size 128 bytes
        }

        Method (_REG, 2)         // Check if OS Op region handler is available
        {
            /*
             * Check if Arg0.Byte0 = 0xA, PCC Operation Region Supported?
             * Check if Arg0.Byte1 = 0x3, subchannel type 3 as defined in Table 14-357
             * Disallow further processing until support for Type 3 becomes available
             */
        }

        // Read a Power sensor
        Method (_PMM, 0, Serialized)
        {
            // Create the command buffer

            Name(BUFF, Buffer(0x80){})         // Create PCC data buffer as BUFF
            Name(PAYL, Buffer(2) {0x02, 0x01}) // Instance = CPU cluster 1

            // Read power in units of Watts

            DATA = PAYL    // Only first two bytes written, the rest default to 0

            // Update the length and status fields

            LEN = 0x06    // 4B (command) + 2B (payload)
            FLGS = 0x01   // Set Notify on Completion

            /*
             * All done. Now write to the command field to begin transmission of
             * the message over the PCC subspace. On receipt, the platform will
             * read power sensor of CPU cluster 0 and return the power consumption
             * reading in the Operation Region itself
             */
            CMD = 0x15          // READ_POWER_SENSOR command = 0x15

            If(LEqual( LAnd (CHANNEL_STATUS_REG, ERROR_STATUS_BIT), 0x01)
            {
                Return (Ones).  // Return invalid, so that the caller can take remedial steps
            }

            BUFF = DATA
            CreateDWordField(BUFF, 0x00, PCL1) // Power consumed by CPU cluster 1
            CreateDWordField(BUFF, 0x01, STAT) // Return status
            If (STAT == 0x0))                  // Successful?
            {
                Return (PCL1)  // Return the power measurement for CPU cluster 1
            }
            Else
            {
                Return (Ones)  // Return invalid
            }
        }
    }
