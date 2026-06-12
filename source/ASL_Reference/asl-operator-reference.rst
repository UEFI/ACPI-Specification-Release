.. highlight:: none

.. _asl-operator-reference:

ASL Operator Reference
-----------------------

This section describes each of the ASL operators. The syntax for each
operator is given, with a description of each argument and an overall
description of the operator behavior. Example ASL code is provided for
the more complex operators.

ASL operators can be categorized as follows:

-  Named Object creation
-  Method execution control (If, Else, While, etc.)
-  Integer math
-  Logical operators
-  Resource Descriptor macros
-  Object conversion
-  Utility/Miscellaneous


.. _accessas-change-field-unit-access:

AccessAs (Change Field Unit Access)
####################################

**Syntax**::

  AccessAs (AccessType, AccessAttribute)
  AccessAs (AccessType, AccessAttribute (AccessLength))

**Arguments**

*AccessType* is an AccessTypeKeyword that specifies the type of access
desired (**ByteAcc**, **WordAcc**, etc.). *AccessAttribute* is an optional
argument of type *AccessAttributeKeyword* that specifies additional
protocols to be used, such as **AttribQuick**, **AttribSendReceive**, etc.
*AccessLength* is a required argument for some of the Access Attributes.

**Description**

The **AccessAs** operator is used within a *FieldList* to specify the Access
Type, Access Attributes, and Access Length for the remaining *FieldUnits*
within the list (or until another **AccessAs** operator is encountered.) It
allows FieldUnits to have different access types within a single Field
definition.

Supported *AccessTypes*:

   -  AnyAcc
   -  ByteAcc
   -  WordAcc
   -  DwordAcc
   -  QWordAcc
   -  BufferAcc

Supported simple *AccessAttributes* (with SMBus synonyms):

   -  AttribQuick (*SMBQuick*)
   -  AttribSendReceive (*SMBSendReceive*)
   -  AttribByte (*SMBByte*)
   -  AttribWord (*SMBWord*)
   -  AttribBlock (*SMBBlock*)
   -  AttribProcessCall (*SMBProcessCall*)
   -  AttribBlockProcessCall (*SMBBlockProcessCall*)

Access Attributes that require an *AccessLength* argument:

   -  AttribBytes (*AccessLength*)
   -  AttribRawBytes (*AccessLength*)
   -  AttribRawProcessBytes (*AccessLength*)


.. _acquire-acquire-a-mutex:

Acquire (Acquire a Mutex)
##########################

**Syntax**::

  Acquire (SyncObject, TimeoutValue) => Boolean

**Arguments**

*SynchObject* must be a mutex synchronization object. *TimeoutValue* is
evaluated as an Integer.

**Description**

Ownership of the Mutex is obtained. If the Mutex is already owned by a
different invocation, the current execution thread is suspended until
the owner of the Mutex releases it or until at least TimeoutValue
milliseconds have elapsed. A Mutex can be acquired more than once by the
same invocation.

.. Note:: For Mutex objects referenced by a \_DLM object, the host OS may also contend for ownership.

This operation returns **True** if a timeout occurred and the mutex
ownership was not acquired. A *TimeoutValue* of 0xFFFF (or greater)
indicates that there is no timeout and the operation will wait
indefinitely.


.. _add-integer-add:

Add (Integer Add)
#################

**Syntax**::

  Add (Addend1, Addend2, Result) => Integer
  Result = Addend1 + Addend2 => Integer
  Result += Addend => Integer

**Arguments**

*Addend1* and *Addend2* are evaluated as Integers.

**Description**

The operands are added and the result is optionally stored into Result.
Overflow conditions are ignored and the result of overflows simply loses
the most significant bits.


.. _alias:

Alias (Declare Name Alias)
###########################

**Syntax**::

  Alias (SourceObject, AliasObject)

**Arguments**

*SourceObject* is any named object. *AliasObject* is a NameString.

**Description**

Creates a new object named *AliasObject* that refers to and acts exactly
the same as *SourceObject*.

*AliasObject* is created as an alias of SourceObject in the namespace. The
SourceObject name must already exist in the namespace. If the alias is
to a name within the same definition block, the *SourceObject* name must
be logically ahead of this definition in the block.

**Example**:

The following example shows the use of an **Alias** term::

   Alias (\SUS.SET.EVEN, SSE)


.. _and-integer-bitwise-and:

And (Integer Bitwise And)
##########################

**Syntax**::

  And (Source1, Source2, Result)  => Integer
  Result = Source1 & Source2 => Integer
  Result &= Source => Integer

**Arguments**

*Source1* and *Source2* are evaluated as Integers.

**Description**

A bitwise AND is performed and the result is optionally stored into
Result.


.. _argx-method-argument-data-objects:

Argx (Method Argument Data Objects)
####################################

**Syntax**::

  Arg0 | Arg1 | Arg2 | Arg3 | Arg4 | Arg5 | Arg6

**Description**

Up to 7 argument-object references can be passed to a control method. On
entry to a control method, only the argument objects that are passed are
usable.


.. _bankfield-declare-bankdata-field:

BankField (Declare Bank/Data Field)
####################################

**Syntax**::

  BankField (RegionName, BankName, BankValue, AccessType, LockRule, 
  UpdateRule) {FieldUnitList}

**Arguments**

*RegionName* is evaluated as a Namestring, and is the name of the host
Operation Region.

*BankName* is evaluated as a Namestring, and is the name of the bank
selection register.

*BankValue* is the bank selection ID (Integer) that is written to the
BankName register before the FieldUnitList is accessed.

The *AccessType, LockRule, UpdateRule*, and *FieldUnitList* are the same
format as the Field operator.

**Description**

Accessing the contents of a banked field data object will occur
automatically through the proper bank setting, with synchronization
occurring on the operation region that contains the BankName data
variable, and on the Global Lock if specified by the LockRule.

This operator creates data field objects. The contents of the created
objects are obtained by a reference to a bank selection register.

This encoding is used to define named data field objects whose data
values are fields within a larger object selected by a bank-selected
register.

**Example**

The following is a block of ASL sample code using BankField:

-  Creates a 4-bit bank-selected register in system I/O space.
-  Creates overlapping fields in the same system I/O space that are
   selected via the bank register.

::
 
   //
   // Define a 256-byte operational region in SystemIO space
   // and name it GIO0

   OperationRegion (GIO0, SystemIO, 0x125, 0x100)

   // Create some fields in GIO including a 4-bit bank select register

   Field (GIO0, ByteAcc, NoLock, Preserve) {
      GLB1, 1,
      GLB2, 1,
      Offset (1),             // Move to offset for byte 1
      BNK1, 4
   }

   // Create FET0 & FET1 in bank 0 at byte offset 0x30

   BankField (GIO0, BNK1, 0, ByteAcc, NoLock, Preserve) {
      Offset (0x30),
      FET0, 1,
      FET1, 1
   }

      // Create BLVL & BAC in bank 1 at the same offset

   BankField (GIO0, BNK1, 1, ByteAcc, NoLock, Preserve) {
      Offset (0x30),
      BLVL, 7,
      BAC, 1
   }


.. _break-break-from-while:

Break (Break from While)
#########################

**Syntax**::

  Break

**Description**

**Break** causes execution to continue immediately following the innermost
enclosing **While** or **Switch** scope, in the current Method. If there is no
enclosing **While** or **Switch** within the current Method, a fatal error is
generated.

**Compatibility Note:** In ACPI 1.0, the Break operator continued
immediately following the innermost "code package." Starting in ACPI
2.0, the Break operator was changed to exit the innermost "While" or
"Switch" package. This should have no impact on existing code, since the
ACPI 1.0 definition was, in practice, useless.


.. _breakpoint-execution-break-point:

BreakPoint (Execution Break Point)
###################################

**Syntax**::

  BreakPoint

**Description**

Used for debugging, the **Breakpoint** opcode stops the execution and enters
the AML debugger. In the non-debug version of the AML interpreter,
**BreakPoint** is equivalent to **Noop**.


.. _buffer-declare-buffer-object:

Buffer (Declare Buffer Object)
###############################

**Syntax**::

  Buffer (BufferSize) {Initializer} => Buffer

**Arguments**

Declares a Buffer of optional size BufferSize and an optional initial
value of Initializer. The Initializer is must be either a ByteList or a
String.

**Description**

The optional *BufferSize* argument specifies the size of the buffer and an
optional initial value of the buffer is specified via the *Initializer*.
The initial value can be either an ASCII String or a list of byte values
separated by commas. Strings are automatically null terminated with a
single zero byte.

The relationship between the BufferSize and the Initializer is
summarized by the rules below.

In the typical case, the BufferSize is identical to the length of the
Initializer::

   Name (BUF0, Buffer(4) {0x01,0x02,0x03,0x04}) // Length = 4

If the BufferSize is not specified, the length of the Initializer is
used as the buffer size::

   Name (BUF1, Buffer() {0,1,2,3,4,5}) // Length = 6
   Name (BUF2, Buffer() {"abcde"}) // Length = 6

If the BufferSize is larger than the length of the Initializer, the
BufferSize is used as the final buffer size. At runtime, the AML
interpreter will automatically pad zeros to the Initializer to match the
BufferSize::

   Name (BUF3, Buffer(1024) {4,5,6,7,8}) // Length = 1024
   Name (BUF4, Buffer(1024) {"abcde"}) // Length = 1024

If the BufferSize is smaller than the length of the Initializer, the
length of the Initializer is used as the buffer size::

   Name (BUF5, Buffer(1) {5,4,3,2,1}) // Length = 5

If the Initializer is not specified, the AML interpreter creates a
buffer containing all zeros, the length of which matches the BufferSize::

   Name (BUF6, Buffer(32} {}) // Length = 32

If neither the BufferSize nor the Initializer are specified, a buffer of
zero length is created::

   Name (BUF7, Buffer() {}) // Length = 0

 
.. _case-expression-for-conditional-execution:

Case (Expression for Conditional Execution)
############################################

**Syntax**::

  Case ( Value ) {TermList}

**Arguments**

Value specifies an Integer, Buffer, String or Package object. TermList
is a sequence of executable ASL expressions.

**Description**

Execute code based upon the value of a Switch statement.

If the Case Value is an Integer, Buffer or String, then control passes
to the statement that matches the value of the enclosing Switch (Value).
If the Case value is a Package, then control passes if any member of the
package matches the Switch (Value). The Switch CaseTermList can include
any number of Case instances, but no two Case Values (or members of a
Value, if Value is a Package) within the same Switch statement can
contain the same value.

Execution of the statement body begins at the start of the TermList and
proceeds until the end of the TermList body or until a Break or Continue
operator transfers control out of the body.


.. _concatenate-concatenate-data:

Concatenate (Concatenate Data)
###############################

**Syntax**::

  Concatenate ( Source1, Source2, Result )  => Buffer or String

**Arguments**

Source1 and Source2 must each evaluate to any valid ACPI object. For the
basic data object types (Integer, String, or Buffer), the value of the
object is used in the concatenation. For all other object types (see
table below), a string object is created that contains the name
(type) of the object. This string object is then concatenated according
to the rules in :ref:`concatenate-data-types`.

The data type of *Source1* dictates the required type of *Source2* and
the type of the result object. *Source2* is implicitly converted if
necessary (and possible) to match the type of *Source1* .

**Description**

Source2 is concatenated to Source1 and the result data is optionally
stored into Result.

.. list-table:: **Concatenate Data Types**
   :name: concatenate-data-types
   :widths: 20 60 20

   *
     - **Source1 Data Type**
     - **Source2 Data Type (Converted Type)**
     - **Result Data Type**
   *
     - Integer
     - Integer/String/Buffer :math:`\rightarrow` Integer
     - Buffer
   *
     - String
     - Integer/String/Buffer /All other types :math:`\rightarrow` String
     - String
   *
     - Buffer
     - Integer/String/Buffer /All other types :math:`\rightarrow` Buffer
     - Buffer
   *
     - All other types :math:`\rightarrow` String
     - Integer/String/Buffer /All other types :math:`\rightarrow` String
     - String

For the *Source1* /Integer case, a String or Buffer that cannot be
implicitly converted to an Integer will generate a fatal error.

.. list-table:: **Concatenate Object Types**
   :name: concatenate-object-types
   :widths: 20 20 60

   *
     - **Data Object Type**
     - **Name**
     - **Resolved to Value**
   *
     - 1
     - Integer
     - Integer value of the object
   *
     - 2
     - String
     - String value of the object
   *
     - 3
     - Buffer
     - Buffer value of the object
   *
     - 
     - 
     - 
   *
     - Other Object Types
     - Name
     - Resolved to String
   *
     - 0
     - Uninitialized
     - "[Uninitialized Object]"
   *
     - 4
     - Package
     - "[Package]"
   *
     - 5
     - Field Unit
     - "[Field]"
   *
     - 6
     - Device
     - "[Device]"
   *
     - 7
     - Event
     - "[Event]"
   *
     - 8
     - Control Method
     - "[Control Method]"
   *
     - 9
     - Mutex
     - "[Mutex]"
   *
     - 10
     - Operation Region
     - "[Operation Region]"
   *
     - 11
     - Power Resource
     - "[Power Resource]"
   *
     - 12
     - Processor
     - "[Processor]"
   *
     - 13
     - Thermal Zone
     - "[Thermal Zone]"
   *
     - 14
     - Buffer Field
     - "[Buffer Field]"
   *
     - 15
     - DDB Handle
     - "[DDB Handle]"
   *
     - 16
     - Debug Object
     - "[Debug Object]"

**Examples**::

   Device (DEVX) {}
   Name (PKGX, Package () {1,2,3,"Battery1"})

   Method (MTHX, 2)
   {

      Concatenate ("My Object: ", DEVX, Debug) // MyObject: Device

      Printf ("PKGX %o contains %o elements\n", PKGX, SizeOf (PKGX))

      Printf ("Arg0: %o\n", Arg0)
   }


.. _concatenaterestemplate-concatenate-resource-templates:

ConcatenateResTemplate (Concatenate Resource Templates)
########################################################

**Syntax**::

  ConcatenateResTemplate (Source1, Source2, Result) => Buffer

**Arguments**

*Source1* and *Source2* are evaluated as Resource Template buffers.

**Description**

The resource descriptors from Source2 are appended to the resource
descriptors from Source1. Then a new end tag and checksum are appended
and the result is stored in Result, if specified. If either Source1 or
Source2 is exactly 1 byte in length, a run-time error occurs. An empty
buffer is treated as a resource template with only an end tag.


.. _condrefof-create-object-reference-conditionally:

CondRefOf (Create Object Reference Conditionally)
##################################################

**Syntax**::

  CondRefOf (Source, Result) => Boolean

**Arguments**

Attempts to create a reference to the Source object. The Source of this
operation can be any object type (for example, data package, device
object, and so on), and the result data is optionally stored into
Result.

**Description**

On success, the Destination object is set to refer to Source and the
execution result of this operation is the value True. On failure,
Destination is unchanged and the execution result of this operation is
the value False. This can be used to reference items in the namespace
that may appear dynamically (for example, from a dynamically loaded
definition block).

CondRefOf is equivalent to RefOf except that if the Source object does
not exist, it is fatal for RefOf but not for CondRefOf.


.. _connection-declare-field-connection-attributes:

Connection (Declare Field Connection Attributes)
#################################################

**Syntax**::

  Connection (ConnectionResourceObj)

**Arguments**

*ConnectionResourceObj* is a GPIO or Serial Bus Connection Descriptor depending on the Operation Region type, or a named object containing the Descriptor.

See :numref:`GenericSerialBus-Connection-Descriptors` and :ref:`Field-Declare-Field-Objects` for more information.

**Examples**::

   OperationRegion(TOP1, GenericSerialBus, 0x00, 0x100)
                                                // GenericSerialBus device at command value offset zero

   Name (I2C, ResourceTemplate(){
      I2CSerialBusV2(0x5a,,100000,, "\_SB.I2C",,,,,RawDataBuffer(){1,6})
   })

   Field(TOP1, BufferAcc, NoLock, Preserve)
   {
      Connection(I2C)                           // Specify connection resource information
      AccessAs(BufferAcc, AttribWord)           // Use the GenericSerialBus
                                                // Read/Write Word protocol
      FLD0, 8,                                  // Virtual register at command value 0.
      FLD1, 8,                                  // Virtual register at command value 1.

   Field(TOP1, BufferAcc, NoLock, Preserve)
   {
      Connection(I2CSerialBusV2(0x5b,,100000,, "\_SB.I2C",,,,,RawDataBuffer(){3,9}))
      AccessAs(BufferAcc, AttribBytes (16))
      FLD2, 8                                   // Virtual register at command value 0.
   }

   // Create the GenericSerialBus data buffer
   Name(BUFF, Buffer(34){})                     // Create GenericSerialBus data buffer as BUFF
   CreateByteField(BUFF, 0x00, STAT)            // STAT = Status (Byte)
   CreateWordField(BUFF, 0x02, DATA)            // DATA = Data (Word)

**Description**

The Connection macro declares the connection attributes for subsequent
fields defined within the Field declaration.


.. _continue-continue-innermost-enclosing-while:

Continue (Continue Innermost Enclosing While)
##############################################

**Syntax**::

  Continue

**Description**

Continue causes execution to continue at the start of the innermost
enclosing While scope, in the currently executing Control Method, at the
point where the condition is evaluated. If there is no enclosing While
within the current Method, a fatal error is generated.


.. _copyobject-copy-and-store-object:

CopyObject (Copy and Store Object)
###################################

**Syntax**::

  CopyObject (Source, Destination) => DataRefObject

**Arguments**

Converts the contents of the Source to a DataRefObject using the
conversion rules in 18.2.5 and then copies the results without
conversion to the object referred to by Destination.

**Description**

If Destination is already an initialized object of type DataRefObject,
the original contents of Destination are discarded and replaced with
Source. Otherwise, a fatal error is generated.

.. Note:: **Compatibility Note:** The CopyObject operator was first introduced new in ACPI 2.0.


.. _createbitfield-create-1-bit-buffer-field:

CreateBitField (Create 1-Bit Buffer Field)
###########################################

**Syntax**::

  CreateBitField (SourceBuffer, BitIndex, BitFieldName)

**Arguments**

*SourceBuffer* is evaluated as a buffer. BitIndex is evaluated as an
integer. BitFieldName is a NameString.

**Description**

A new buffer field object named BitFieldName is created for the bit of
SourceBuffer at the bit index of BitIndex. The bit-defined field within
SourceBuffer must exist.BitFieldName is created for the bit of
SourceBuffer at the bit index of BitIndex. The bit-defined field within
SourceBuffer must exist.


.. _createbytefield-create-8-bit-buffer-field:

CreateByteField (Create 8-Bit Buffer Field)
############################################

**Syntax**::

  CreateByteField ( SourceBuffer, ByteIndex, ByteFieldName )

**Arguments**

*SourceBuffer* is evaluated as a buffer. ByteIndex is evaluated as an
integer. ByteFieldName is a NameString.

**Description**

A new buffer field object named ByteFieldName is created for the byte of
SourceBuffer at the byte index of ByteIndex. The byte-defined field
within SourceBuffer must exist.


.. _createdwordfield-create-32-bit-buffer-field:

CreateDWordField (Create 32-Bit Buffer Field)
##############################################

**Syntax**::

  CreateDWordField ( SourceBuffer, ByteIndex, DWordFieldName )

**Arguments**

*SourceBuffer* is evaluated as a buffer. ByteIndex is evaluated as an
integer. DWordFieldName is a NameString.

**Description**

A new buffer field object named DWordFieldName is created for the DWord
of SourceBuffer at the byte index of ByteIndex. The DWord-defined field
within SourceBuffer must exist.


.. _createfield-create-arbitrary-length-buffer-field:

CreateField (Create Arbitrary Length Buffer Field)
####################################################

**Syntax**::

  CreateField ( SourceBuffer, BitIndex, NumBits, FieldName )

**Arguments**

*SourceBuffer* is evaluated as a buffer. BitIndex and NumBits are
evaluated as integers. FieldName is a NameString.

**Description**

A new buffer field object named FieldName is created for the bits of
SourceBuffer at BitIndex for NumBits. The entire bit range of the
defined field within SourceBuffer must exist. If NumBits evaluates to
zero, a fatal exception is generated.


.. _createqwordfield-create-64-bit-buffer-field:

CreateQWordField (Create 64-Bit Buffer Field)
##############################################

**Syntax**::

  CreateQWordField ( SourceBuffer, ByteIndex, QWordFieldName )

**Arguments**

*SourceBuffer* is evaluated as a buffer. ByteIndex is evaluated as an
integer. QWordFieldName is a NameString.

**Description**

A new buffer field object named QWordFieldName is created for the QWord
of SourceBuffer at the byte index of ByteIndex. The QWord-defined field
within SourceBuffer must exist.


.. _createwordfield-create-16-bit-buffer-field:

CreateWordField (Create 16-Bit Buffer Field)
############################################

**Syntax**::

  CreateWordField ( SourceBuffer, ByteIndex, WordFieldName )

**Arguments**

*SourceBuffer* is evaluated as a buffer. ByteIndex is evaluated as an
integer. WordFieldName is a NameString.

**Description**

A new bufferfield object named WordFieldName is created for the word of
SourceBuffer at the byte index of ByteIndex. The word-defined field
within SourceBuffer must exist.


.. _datatableregion-create-data-table-operation-region:

DataTableRegion (Create Data Table Operation Region)
#####################################################

**Syntax**::

  DataTableRegion ( RegionName, SignatureString, OemIDString, OemTableIDString )

**Arguments**

Creates a new region named RegionName. SignatureString, OemIDString and
OemTableIDString are evaluated as strings.

**Description**

A Data Table Region is a special Operation Region whose RegionSpace is
SystemMemory. Any table referenced by a Data Table Region must be in
memory marked by AddressRangeReserved or AddressRangeNVS.

The memory referred to by the Data Table Region is the memory that is
occupied by the table referenced in XSDT that is identified by
SignatureString, OemIDString and OemTableIDString. Any Field object can
reference RegionName

The base address of a Data Table region is the address of the first byte
of the header of the table identified by SignatureString, OemIDString
and OemTableIDString. The length of the region is the length of the
table.


.. _debug-debugger-output:

Debug (Debugger Output)
########################

**Syntax**::

  Debug

**Description**

The debug data object is a virtual data object. Writes to this object
provide debugging information. On at least debug versions of the
interpreter, any writes into this object are appropriately displayed on
the system's native kernel debugger. All writes to the debug object are
otherwise benign. If the system is in use without a kernel debugger,
then writes to the debug object are ignored. The following table relates
the ASL term types that can be written to the Debug object to the format
of the information on the kernel debugger display.

.. table:: **Debug Object Display Formats**
   :name: debug-object-display-formats
   :widths: 25 75

   +-----------------------------------+-----------------------------------+
   | **ASL Term Type**                 | **Display Format**                |
   +-----------------------------------+-----------------------------------+
   | Numeric data object               | All digits displayed in           |
   |                                   | hexadecimal format.               |
   +-----------------------------------+-----------------------------------+
   | String data object                | String is displayed.              |
   +-----------------------------------+-----------------------------------+
   | Object reference                  | Information about the object is   |
   |                                   | displayed (for example, object    |
   |                                   | type and object name), but the    |
   |                                   | object is not evaluated.          |
   +-----------------------------------+-----------------------------------+

The Debug object is a write-only object; attempting to read from the debug object is not supported.


.. _decrement-integer-decrement:

Decrement (Integer Decrement)
##############################

**Syntax**::

  Decrement (Minuend) => Integer
  Minuend -- => Integer

**Arguments**

*Minuend* is evaluated as an Integer.

**Description**

This operation decrements the Minuend by one and the result is stored
back to Minuend. Equivalent to Subtract (Minuend, 1, Minuend). Underflow
conditions are ignored and the result is Ones.


.. _default-default-execution-path-in-switch:

Default (Default Execution Path in Switch)
###########################################

**Syntax**::

  Default {TermList}

**Arguments**

*TermList* is a sequence of executable ASL expressions.

**Description**

Within the body of a :ref:`switch-select-code-to-execute-based-on-expression` statement, the statements specified by TermList will be executed if no :ref:`case-expression-for-conditional-execution` statement value matches the 
Switch statement value. If Default is omitted and no Case match is found, none 
of the statements in the Switch body are executed. There can be at most one Default 
statement in the immediate scope of the parent Switch statement. The Default statement 
can appear anywhere in the body of the Switch statement.


.. _definitionblock-declare-definition-block:

DefinitionBlock (Declare Definition Block)
############################################

**Syntax**::

  DefinitionBlock ( AMLFileName, TableSignature, ComplianceRevision, OEMID, TableID, OEMRevision) {TermList}

**Arguments**

*AMLFileName* is a string that specifies the desired name of the
translated output AML file. If the AMLFileName is a NULL (zero length)
string, the ASL compiler will automatically create the filename
(typically generated from the input filename/pathname).TableSignature is
a string that contains the 4-character ACPI signature.
ComplianceRevision is an 8-bit value. OEMID is a 6-character string,
TableId is an 8-character string, and OEMRevision is a 32-bit value.
TermList is a sequence of executable ASL expressions.

If multiple DefinitionBlocks are defined in the same ASL file, the first
DefinitionBlock defines the output *AMLFileName* as per the rule above.

**Description**

The DefinitionBlock term specifies the unit of data and/or AML code that
the OS will load as part of the Differentiated Definition Block or as
part of an additional Definition Block.

This unit of data and/or AML code describes either the base system or
some large extension (such as a docking station). The entire
DefinitionBlock will be loaded and compiled by the OS as a single unit.

System software loads a definition block by referencing the objects in
the TermList package in order. The object list is encoded as TermList,
so that rather than describing a static object list, it is possible to
describe a dynamic object list according to the system settings. See :numref:`definition-block-loading`.

Note: For compatibility with ACPI versions before ACPI 2.0, the bit
width of Integer objects is dependent on the ComplianceRevision of the
DSDT. If the ComplianceRevision is less than 2, all integers are
restricted to 32 bits. Otherwise, full 64-bit integers are used. The
version of the DSDT sets the global integer width for all integers,
including integers in SSDTs.


.. _derefof-dereference-an-object-reference:

DerefOf (Dereference an Object Reference)
##########################################

**Syntax**::

  DerefOf (Source) => Object

**Arguments**

Returns the object referred by the Source object reference.

**Description**

If the Source evaluates to an object reference, the actual contents of
the object referred to are returned. If the Source evaluates to a
string, the string is evaluated as an ASL name (relative to the current
scope) and the contents of that object are returned. If the object
specified by Source does not exist then a fatal error is generated. If
the object specified is a reference generated by the Index() operator
and refers to an uninitialized package element, then a fatal error is
generated.

.. Note:: **Compatibility Note:** The use of a String with DerefOf was first introduced in ACPI 2.0*.


.. _device-declare-device-package:

Device (Declare Device Package)
################################

**Syntax**::

  Device (DeviceName) {TermList}

**Arguments**

Creates a Device object of name DeviceName, which represents a
processor, a bus or a device, or any other similar hardware. Device
opens a name scope.

**Description**

A Device Package is one of the basic ways the Differentiated Definition
Block describes the hardware devices in the system to the operating
software. Each Device Package is defined somewhere in the hierarchical
namespace corresponding to that device's location in the system. Within
the namespace of the device are other names that provide information and
control of the device, along with any sub-devices that in turn describe
sub-devices, and so on.

For any device, the platform runtime firmware provides only information
that is added to the device in a non-hardware standard manner. This type
of value-added function is expressible in the ACPI Definition Block such
that operating software can use the function.

The platform runtime firmware supplies Device Objects only for devices
that are obtaining some system-added function outside the device's
normal capabilities and for any Device Object required to fill in the
tree for such a device. For example, if the system includes a PCI device
(integrated or otherwise) with no additional functions such as power
management, the platform runtime firmware would not report such a
device; however, if the system included an integrated ISA device below
the integrated PCI device (device is an IS bridge), then the system
would include a Device Package for the ISA device with the minimum
feature being added being the ISA device's ID and configuration
information and the parent PCI device, because it is required to get the
ISA Device Package placement in the namespace correct.

The device object list is encoded as *TermList* , so that rather than
describing a static device object list, it is possible to describe a
dynamic device object list according to the system settings. see :numref:`definition-block-loading`.

**Example**

The following block of ASL sample code shows a nested use of Device
objects to describe an IDE controller connected to the root PCI bus:

.. code-block-asl::

   Device (IDE0) { // primary controller
      Name (_ADR, 0) // put PCI Address (device/function) here
   
      // define region for IDE mode register
   
      OperationRegion (PCIC, PCI_Config, 0x50, 0x10)
      Field (PCIC, AnyAcc, NoLock, Preserve) {
      ...
      }
      Device (PRIM) { // Primary adapter
         Name (_ADR, 0) // Primary adapter = 0
            ...
         Method (_STM, 2) {
            ...
         }
         Method (_GTM) {
            ...
   }
         Device (MSTR) { // master channel
            Name (_ADR, 0)
            Name (_PR0, Package () {0, PIDE})

            Name (_GTF) {
               ...
            }
         }
         Device (SLAV) {
            Name (_ADR, 1)
            Name (_PR0, Package () {0, PIDE})
            Name (_GTF) {
               ...
            }
         }
      }
   }

 
.. _divide-integer-divide:

Divide (Integer Divide)
########################

**Syntax**::

  Divide (Dividend, Divisor, Remainder, Result) => Integer
  Result = Dividend / Divisor=> Integer
  Result /= Divisor => Integer

**Arguments**

*Dividend* and *Divisor* are evaluated as Integers.

**Description**

Dividend is divided by Divisor, then the resulting remainder is
optionally stored into Remainder and the resulting quotient is
optionally stored into Result. Divide-by-zero exceptions are fatal.

The function return value is the Result (quotient).


.. _dma-dma-resource-descriptor-macro:

DMA (DMA Resource Descriptor Macro)
####################################

**Syntax**::

  DMA ( DmaType , IsBusMaster , DmaTransferSize, DescriptorName ) 
  { DmaChannelList } => Buffer

**Arguments**

*DmaType* specifies the type of DMA cycle: ISA compatible (Compatibility),
EISA Type A (TypeA), EISA Type B (TypeB) or EISA Type F (TypeF). The
2-bit field DescriptorName._TYP is automatically created to refer to
this portion of the resource descriptor, where '0' is Compatibility, '1'
is TypeA, '2' is TypeB and '3' is TypeF.

*IsBusMaster* specifies whether this device can generate DMA bus master
cycles (BusMaster) or not (NotBusMaster). If nothing is specified, then
BusMaster is assumed. The 1-bit field DescriptorName._BM is
automatically created to refer to this portion of the resource
descriptor, where '0' is NotBusMaster and '1' is BusMaster.

*DmaTransferSize* specifies the size of DMA cycles the device is capable
of generating: 8-bit (Transfer8), 16-bit (Transfer16) or both 8 and
16-bit (Transfer8_16). The 2-bit field DescriptorName._SIZ is
automatically created to refer to this portion of the resource
descriptor, where '0' is Transfer8, '1' is Transfer8_16 and '2' is
Transfer16.

*DescriptorName* is an optional argument that specifies a name for an
integer constant that will be created in the current scope that contains
the offset of this resource descriptor within the current resource
template buffer. The predefined descriptor field names may be appended
to this name to access individual fields within the descriptor via the
Buffer Field operators.

*DmaChannelList* is a comma-delimited list of integers in the range 0
through 7 that specify the DMA channels used by the device. There may be
no duplicates in the list.

**Description**

The DMA macro evaluates to a buffer that contains a DMA resource descriptor. 
The format of this resource descriptor can be found in :ref:`DMA-Descriptor`. 
This macro is designed to be used inside of a :ref:`resourcetemplate-resource-to-buffer-conversion-macro`.


.. _dwordio-dword-io-resource-descriptor-macro:

DWordIO (DWord IO Resource Descriptor Macro)
#############################################

**Syntax**::

  DWordIO ( ResourceUsage, IsMinFixed, IsMaxFixed, Decode, ISARanges,
  AddressGranularity, AddressMinimum, AddressMaximum, AddressTranslation,
  RangeLength, ResourceSourceIndex, ResourceSource, DescriptorName,
  TranslationType, TranslationDensity)

**Arguments**

*ResourceUsage* specifies whether the I/O range is consumed by this device
(ResourceConsumer) or passed on to child devices (ResourceProducer). If
nothing is specified, then ResourceConsumer is assumed.

*IsMinFixed* specifies whether the minimum address of this I/O range is
fixed (MinFixed) or can be changed (MinNotFixed). If nothing is
specified, then MinNotFixed is assumed. The 1-bit field
DescriptorName._MIF is automatically created to refer to this portion of
the resource descriptor, where '1' is MinFixed and '0' is MinNotFixed.

*IsMaxFixed* specifies whether the maximum address of this I/O range is
fixed (MaxFixed) or can be changed (MaxNotFixed). If nothing is
specified, then MaxNotFixed is assumed. The 1-bit field
*DescriptorName*._MAF is automatically created to refer to this portion of
the resource descriptor, where '1' is MaxFixed and '0' is MaxNotFixed.

*Decode* specifies whether or not the device decodes the I/O range using
positive (PosDecode) or subtractive (SubDecode) decode. If nothing is
specified, then PosDecode is assumed. The 1-bit field
DescriptorName._DEC is automatically created to refer to this portion of
the resource descriptor, where '1' is SubDecode and '0' is PosDecode.

*ISARanges* specifies whether the I/O ranges specifies are limited to
valid ISA I/O ranges (ISAOnly), valid non-ISA I/O ranges (NonISAOnly) or
encompass the whole range without limitation (EntireRange). The 2-bit
field DescriptorName._RNG is automatically created to refer to this
portion of the resource descriptor, where '1' is NonISAOnly, '2' is
ISAOnly and '0' is EntireRange.

*AddressGranularity* evaluates to a 32-bit integer that specifies the
power-of-two boundary (- 1) on which the I/O range must be aligned. The
32-bit field DescriptorName._GRA is automatically created to refer to
this portion of the resource descriptor.

*AddressMinimum* evaluates to a 32-bit integer that specifies the lowest
possible base address of the I/O range. The value must have '0' in all
bits where the corresponding bit in AddressGranularity is '1'. For
bridge devices which translate addresses, this is the address on the
secondary bus. The 32-bit field DescriptorName._MIN is automatically
created to refer to this portion of the resource descriptor.

*AddressMaximum* evaluates to a 32-bit integer that specifies the highest
possible base address of the I/O range. The value must have '0' in all
bits where the corresponding bit in AddressGranularity is '1'. For
bridge devices which translate addresses, this is the address on the
secondary bus. The 32-bit field DescriptorName._MAX is automatically
created to refer to this portion of the resource descriptor.

*AddressTranslation* evaluates to a 32-bit integer that specifies the
offset to be added to a secondary bus I/O address which results in the
corresponding primary bus I/O address. For all non-bridge devices or
bridges which do not perform translation, this must be '0'. The 32-bit
field DescriptorName._TRA is automatically created to refer to this
portion of the resource descriptor.

*RangeLength* evaluates to a 32-bit integer that specifies the total
number of bytes decoded in the I/O range. The 32-bit field
DescriptorName._LEN is automatically created to refer to this portion of
the resource descriptor.

*ResourceSourceIndex* is an optional argument which evaluates to an 8-bit
integer that specifies the resource descriptor within the object
specified by ResourceSource. If this argument is specified, the
ResourceSource argument must also be specified.

*ResourceSource* is an optional argument which evaluates to a string
containing the path of a device which produces the pool of resources
from which this I/O range is allocated. If this argument is specified,
but the ResourceSourceIndex argument is not specified, a value of zero
is assumed.

*DescriptorName* is an optional argument that specifies a name for an
integer constant that will be created in the current scope that contains
the offset of this resource descriptor within the current resource
template buffer. The predefined descriptor field names may be appended
to this name to access individual fields within the descriptor via the
Buffer Field operators.

*TranslationType* is an optional argument that specifies whether the
resource type on the secondary side of the bus is different
(TypeTranslation) from that on the primary side of the bus or the same
(TypeStatic). If TypeTranslation is specified, then the primary side of
the bus is Memory. If TypeStatic is specified, then the primary side of
the bus is I/O. If nothing is specified, then TypeStatic is assumed. The
1-bit field DescriptorName._TTP is automatically created to refer to
this portion of the resource descriptor, where '1' is TypeTranslation
and '0' is TypeStatic. see :numref:`memory-resource-flag-resource-type-0-definitions` for more information.

*TranslationDensity* is an optional argument that specifies whether or not
the translation from the primary to secondary bus is sparse
(SparseTranslation) or dense (DenseTranslation). It is only used when
TranslationType is TypeTranslation. If nothing is specified, then
DenseTranslation is assumed. The 1-bit field DescriptorName._TRS is
automatically created to refer to this portion of the resource
descriptor, where '1' is *SparseTranslation and* '0' is *DenseTranslation*.
see :numref:`io-resource-flag-resource-type-1-definitions` for more information.

**Description**

The DWordIO macro evaluates to a buffer that contains a 32-bit I/O range resource descriptor. 
The format of the 32-bit I/O range resource descriptor can be found in :numref:`dword-address-space-descriptor-definition`. 
This macro is designed to be used inside of a :ref:`resourcetemplate-resource-to-buffer-conversion-macro`.


.. _dwordmemory-dword-memory-resource-descriptor-macro:

DWordMemory (DWord Memory Resource Descriptor Macro)
#####################################################

**Syntax**::

  DWordMemory (ResourceUsage, Decode, IsMinFixed, IsMaxFixed, Cacheable, 
  ReadAndWrite, AddressGranularity, AddressMinimum, AddressMaximum, 
  AddressTranslation, RangeLength, ResourceSourceIndex, ResourceSource, 
  DescriptorName, MemoryRangeType, TranslationType)

**Arguments**

*ResourceUsage* specifies whether the Memory range is consumed by this
device (ResourceConsumer) or passed on to child devices
(ResourceProducer). If nothing is specified, then ResourceConsumer is
assumed.

*Decode* specifies whether or not the device decodes the Memory range
using positive (PosDecode) or subtractive (SubDecode) decode. If nothing
is specified, then PosDecode is assumed. The 1-bit field
DescriptorName._DEC is automatically created to refer to this portion of
the resource descriptor, where '1' is SubDecode and '0' is PosDecode.

*IsMinFixed* specifies whether the minimum address of this Memory range is
fixed (MinFixed) or can be changed (MinNotFixed). If nothing is
specified, then MinNotFixed is assumed. The 1-bit field
DescriptorName._MIF is automatically created to refer to this portion of
the resource descriptor, where '1' is MinFixed and '0' is MinNotFixed.

*IsMaxFixed* specifies whether the maximum address of this Memory range is
fixed (MaxFixed) or can be changed (MaxNotFixed). If nothing is
specified, then MaxNotFixed is assumed. The 1-bit field
DescriptorName._MAF is automatically created to refer to this portion of
the resource descriptor, where '1' is MaxFixed and '0' is MaxNotFixed.

*Cacheable* specifies whether or not the memory region is cacheable
(Cacheable), cacheable and write-combining (WriteCombining), cacheable
and prefetchable (Prefetchable) or uncacheable (NonCacheable). If
nothing is specified, then NonCacheable is assumed. The 2-bit field
DescriptorName._MEM is automatically created to refer to this portion of
the resource descriptor, where '1' is Cacheable, '2' is WriteCombining,
'3' is Prefetchable and '0' is NonCacheable.

*ReadAndWrite* specifies whether or not the memory region is read-only
(ReadOnly) or read/write (ReadWrite). If nothing is specified, then
ReadWrite is assumed. The 1-bit field DescriptorName._RW is
automatically created to refer to this portion of the resource
descriptor, where '1' is ReadWrite and '0' is ReadOnly.

*AddressGranularity* evaluates to a 32-bit integer that specifies the
power-of-two boundary (- 1) on which the Memory range must be aligned.
The 32-bit field DescriptorName._GRA is automatically created to refer
to this portion of the resource descriptor.

*AddressMinimum* evaluates to a 32-bit integer that specifies the lowest
possible base address of the Memory range. The value must have '0' in
all bits where the corresponding bit in AddressGranularity is '1'. For
bridge devices which translate addresses, this is the address on the
secondary bus. The 32-bit field DescriptorName._MIN is automatically
created to refer to this portion of the resource descriptor.

*AddressMaximum* evaluates to a 32-bit integer that specifies the highest
possible base address of the Memory range. The value must have '0' in
all bits where the corresponding bit in AddressGranularity is '1'. For
bridge devices which translate addresses, this is the address on the
secondary bus. The 32-bit field DescriptorName._MAX is automatically
created to refer to this portion of the resource descriptor.

*AddressTranslation* evaluates to a 32-bit integer that specifies the
offset to be added to a secondary bus I/O address which results in the
corresponding primary bus I/O address. For all non-bridge devices or
bridges which do not perform translation, this must be '0'. The 32-bit
field DescriptorName._TRA is automatically created to refer to this
portion of the resource descriptor.

*RangeLength* evaluates to a 32-bit integer that specifies the total
number of bytes decoded in the Memory range. The 32-bit field
DescriptorName._LEN is automatically created to refer to this portion of
the resource descriptor.

*ResourceSourceIndex* is an optional argument which evaluates to an 8-bit
integer that specifies the resource descriptor within the object
specified by ResourceSource. If this argument is specified, the
ResourceSource argument must also be specified.

*ResourceSource* is an optional argument which evaluates to a string
containing the path of a device which produces the pool of resources
from which this Memory range is allocated. If this argument is
specified, but the ResourceSourceIndex argument is not specified, a zero
value is assumed.

*DescriptorName* is an optional argument that specifies a name for an
integer constant that will be created in the current scope that contains
the offset of this resource descriptor within the current resource
template buffer. The predefined descriptor field names may be appended
to this name to access individual fields within the descriptor via the
Buffer Field operators.

*MemoryRangeType* is an optional argument that specifies the memory usage.
The memory can be marked as normal (AddressRangeMemory), used as ACPI
NVS space (AddressRangeNVS), used as ACPI reclaimable space
(AddressRangeACPI) or as system reserved (AddressRangeReserved). If
nothing is specified, then AddressRangeMemory is assumed. The 2-bit
field DescriptorName._MTP is automatically created in order to refer to
this portion of the resource descriptor, where '0' is
AddressRangeMemory, '1' is AddressRangeReserved, '2' is AddressRangeACPI
and '3' is AddressRangeNVS.

*TranslationType* is an optional argument that specifies whether the
resource type on the secondary side of the bus is different
(TypeTranslation) from that on the primary side of the bus or the same
(TypeStatic). If TypeTranslation is specified, then the primary side of
the bus is I/O. If TypeStatic is specified, then the primary side of the
bus is Memory. If nothing is specified, then TypeStatic is assumed. The
1-bit field DescriptorName._TTP is automatically created to refer to
this portion of the resource descriptor, where '1' is TypeTranslation
and-'0'-is-TypeStatic. see :numref:`io-resource-flag-resource-type-1-definitions` for more information.

**Description**

The DWordMemory macro evaluates to a buffer which contains a 32-bit memory resource descriptor. 
The format of the 32-bit memory resource descriptor can be found in :ref:`dword-address-space-descriptor-definition`. 
This macro is designed to be used inside of a :ref:`resourcetemplate-resource-to-buffer-conversion-macro`.


.. _dwordspace-dword-space-resource-descriptor-macro:

DWordSpace (DWord Space Resource Descriptor Macro)
###################################################

**Syntax**::

  DWordSpace (ResourceType, ResourceUsage, Decode, IsMinFixed, IsMaxFixed, 
  TypeSpecificFlags, AddressGranularity, AddressMinimum, AddressMaximum, 
  AddressTranslation, RangeLength, ResourceSourceIndex, ResourceSource, 
  DescriptorName)

**Arguments**

*ResourceType* evaluates to an 8-bit integer that specifies the type of
this resource. Acceptable values are 0xC0 through 0xFF.

*ResourceUsage* specifies whether the Memory range is consumed by this
device (ResourceConsumer) or passed on to child devices
(ResourceProducer). If nothing is specified, then ResourceConsumer is
assumed.

*Decode* specifies whether or not the device decodes the Memory range
using positive (PosDecode) or subtractive (SubDecode) decode. If nothing
is specified, then PosDecode is assumed. The 1-bit field
DescriptorName._DEC is automatically created to refer to this portion of
the resource descriptor, where '1' is SubDecode and '0' is PosDecode.

*IsMinFixed* specifies whether the minimum address of this Memory range is
fixed (MinFixed) or can be changed (MinNotFixed). If nothing is
specified, then MinNotFixed is assumed. The 1-bit field
DescriptorName._MIF is automatically created to refer to this portion of
the resource descriptor, where '1' is MinFixed and '0' is MinNotFixed.

*IsMaxFixed* specifies whether the maximum address of this Memory range is
fixed (MaxFixed) or can be changed (MaxNotFixed). If nothing is
specified, then MaxNotFixed is assumed. The 1-bit field
DescriptorName._MAF is automatically created to refer to this portion of
the resource descriptor, where '1' is MaxFixed and '0' is MaxNotFixed.

*TypeSpecificFlags* evaluates to an 8-bit integer. The flags are specific
to the ResourceType.

*AddressGranularity* evaluates to a 32-bit integer that specifies the
power-of-two boundary (- 1) on which the Memory range must be aligned.
The 32-bit field DescriptorName._GRA is automatically created to refer
to this portion of the resource descriptor.

*AddressMinimum* evaluates to a 32-bit integer that specifies the lowest
possible base address of the Memory range. The value must have '0' in
all bits where the corresponding bit in AddressGranularity is '1'. For
bridge devices which translate addresses, this is the address on the
secondary bus. The 32-bit field DescriptorName._MIN is automatically
created to refer to this portion of the resource descriptor.

*AddressMaximum* evaluates to a 32-bit integer that specifies the highest
possible base address of the Memory range. The value must have '0' in
all bits where the corresponding bit in AddressGranularity is '1'. For
bridge devices which translate addresses, this is the address on the
secondary bus. The 32-bit field DescriptorName._MAX is automatically
created to refer to this portion of the resource descriptor.

*AddressTranslation* evaluates to a 32-bit integer that specifies the
offset to be added to a secondary bus I/O address which results in the
corresponding primary bus I/O address. For all non-bridge devices or
bridges which do not perform translation, this must be '0'. The 32-bit
field DescriptorName._TRA is automatically created to refer to this
portion of the resource descriptor.

*RangeLength* evaluates to a 32-bit integer that specifies the total
number of bytes decoded in the Memory range. The 32-bit field
DescriptorName._LEN is automatically created to refer to this portion of
the resource descriptor.

*ResourceSourceIndex* is an optional argument which evaluates to an 8-bit
integer that specifies the resource descriptor within the object
specified by ResourceSource. If this argument is specified, the
ResourceSource argument must also be specified.

*ResourceSource* is an optional argument which evaluates to a string
containing the path of a device which produces the pool of resources
from which this Memory range is allocated. If this argument is
specified, but the ResourceSourceIndex argument is not specified, a zero
value is assumed.

*DescriptorName* is an optional argument that specifies a name for an
integer constant that will be created in the current scope that contains
the offset of this resource descriptor within the current resource
template buffer. The predefined descriptor field names may be appended
to this name to access individual fields within the descriptor via the
Buffer Field operators.

**Description**

The DWordSpace macro evaluates to a buffer which contains a 32-bit Address Space resource descriptor. 
The format of this resource descriptor can be found in :ref:`DWORD Address Space Descriptor <dword-address-space-descriptor>`. 
This macro is designed to be used inside of a :ref:`resourcetemplate-resource-to-buffer-conversion-macro`.


.. _eisaid-eisa-id-string-to-integer-conversion-macro:

EISAID (EISA ID String To Integer Conversion Macro)
####################################################

**Syntax**::

  EISAID ( EisaIdString ) => DWordConst

**Arguments**

The EisaIdString must be a String object of the form "UUUNNNN", where
"U" is an uppercase letter and "N" is a hexadecimal digit. No asterisks
or other characters are allowed in the string.

**Description**

Converts EisaIdString, a 7-character text string argument, into its
corresponding 4-byte numeric EISA ID encoding. It can be used when
declaring IDs for devices that have EISA IDs.

**Example** ::

   EISAID ("PNP0C09") // This is a valid invocation of the macro.


.. _else-alternate-execution:

Else (Alternate Execution)
###########################

**Syntax**::

  Else {TermList}

**Arguments**

TermList is a sequence of executable ASL statements.

**Description**

If Predicate evaluates to 0 in an If statement, then control is
transferred to the Else portion, which can consist of zero or more
ElseIf statements followed by zero or one Else statements. If the
Predicate of any ElseIf statement evaluates to non-zero, the statements
in its term list are executed and then control is transferred past the
end of the final Else term. If no Predicate evaluates to non-zero, then
the statements in the Else term list are executed.

**Example** 

The following example checks Local0 to be zero or non-zero. On non-zero,
CNT is incremented; otherwise, CNT is decremented::

   If (LGreater (Local0, 5)
   {
      Increment (CNT)
   } 
   Else If (Local0) {
     Add (CNT, 5, CNT)
   }
   Else
   {
      Decrement (CNT)
   }


.. _elseif-alternateconditional-execution:

ElseIf (Alternate/Conditional Execution)
#########################################

**Syntax**::

  ElseIf ( Predicate ) {TermList}

**Arguments**

Predicate is evaluated as an Integer.

**Description**

If the Predicate of any ElseIf statement evaluates to non-zero, the
statements in its term list are executed and then control is transferred
past the end of the final Else. If no Predicate evaluates to non-zero,
then the statements in the Else term list are executed.

.. Note:: **Compatibility Note:** The ElseIf operator was first introduced in ACPI
   2.0, but is backward compatible with the ACPI 1.0 specification. An
   ACPI 2.0 and later ASL compiler must synthesize ElseIf from the If 
   and Else opcodes available in 1.0. For example::

     If (predicate1)
     {
        ...statements1...
     }
     ElseIf (predicate2)
     {
        ...statements2...
     }
     Else
     {
        ...statements3...
     }

   is translated to the following::

     If (predicate1)
     {
        ...statements1...
     }
     Else
     {
        If (predicate2)
        {
           ...statements2...
        }
        Else
        {
           ...statements3...
        }
     }


.. _enddependentfn-end-dependent-function-resource-descriptor-macro:

EndDependentFn (End Dependent Function Resource Descriptor Macro)
###################################################################

**Syntax**::

  EndDependentFn () => Buffer

**Description**

The EndDependentFn macro generates an end-of-dependent-function resource descriptor buffer 
inside of a :ref:`resourcetemplate-resource-to-buffer-conversion-macro`. 
This descriptor must be matched with a :ref:`startdependentfn-start-dependent-function-resource-descriptor-macro` or 
a :ref:`startdependentfnnopri-start-dependent-function-resource-descriptor-macro`.


.. _event-declare-event-synchronization-object:

Event (Declare Event Synchronization Object)
#############################################

**Syntax**::

  Event ( EventName )

**Arguments**

Creates an event synchronization object named EventName.

**Description**

For more information about the uses of an event synchronization object,
see the ASL definitions for the Wait, Signal, and Reset function
operators.


.. _extendedio-extended-io-resource-descriptor-macro:

ExtendedIO (Extended IO Resource Descriptor Macro)
###################################################

**Syntax**::

  ExtendedIO ( ResourceUsage, IsMinFixed , IsMaxFixed , Decode ,
  ISARanges , AddressGranularity, AddressMinimum, AddressMaximum ,
  AddressTranslation , RangeLength , TypeSpecificAttributes,
  DescriptorName, TranslationType, TranslationDensity)

**Arguments**

*ResourceUsage* specifies whether the Memory range is consumed by this
device (ResourceConsumer) or passed on to child devices
(ResourceProducer). If nothing is specified, then ResourceConsumer is
assumed.

*IsMinFixed* specifies whether the minimum address of this I/O range is
fixed (MinFixed) or can be changed (MinNotFixed). If nothing is
specified, then MinNotFixed is assumed. The 1-bit field
DescriptorName._MIF is automatically created to refer to this portion of
the resource descriptor, where '1' is MinFixed and '0' is MinNotFixed.

*IsMaxFixed* specifies whether the maximum address of this I/O range is
fixed (MaxFixed) or can be changed (MaxNotFixed). If nothing is
specified, then MaxNotFixed is assumed. The 1-bit field
DescriptorName._MAF is automatically created to refer to this portion of
the resource descriptor, where '1' is MaxFixed and '0' is MaxNotFixed.

*Decode* specifies whether or not the device decodes the I/O range using
positive (PosDecode) or subtractive (SubDecode) decode. If nothing is
specified, then PosDecode is assumed. The 1-bit field
DescriptorName._DEC is automatically created to refer to this portion of
the resource descriptor, where '1' is SubDecode and '0' is PosDecode.

*ISARanges* specifies whether the I/O ranges specifies are limited to
valid ISA I/O ranges (ISAOnly), valid non-ISA I/O ranges (NonISAOnly) or
encompass the whole range without limitation (EntireRange). The 2-bit
field DescriptorName._RNG is automatically created to refer to this
portion of the resource descriptor, where '1' is NonISAOnly, '2' is
ISAOnly and '0' is EntireRange.

*AddressGranularity* evaluates to a 64-bit integer that specifies the
power-of-two boundary (- 1) on which the I/O range must be aligned. The
64-bit field DescriptorName._GRA is automatically created to refer to
this portion of the resource descriptor.

*AddressMinimum* evaluates to a 64-bit integer that specifies the lowest
possible base address of the I/O range. The value must have '0' in all
bits where the corresponding bit in AddressGranularity is '1'. For
bridge devices which translate addresses, this is the address on the
secondary bus. The 64-bit field DescriptorName._MIN is automatically
created to refer to this portion of the resource descriptor.

*AddressMaximum* evaluates to a 64-bit integer that specifies the highest
possible base address of the I/O range. The value must have '0' in all
bits where the corresponding bit in AddressGranularity is '1'. For
bridge devices which translate addresses, this is the address on the
secondary bus. The 64-bit field DescriptorName._MAX is automatically
created to refer to this portion of the resource descriptor.

*AddressTranslation* evaluates to a 64-bit integer that specifies the
offset to be added to a secondary bus I/O address which results in the
corresponding primary bus I/O address. For all non-bridge devices or
bridges which do not perform translation, this must be '0'. The 64-bit
field DescriptorName._TRA is automatically created to refer to this
portion of the resource descriptor.

*RangeLength* evaluates to a 64-bit integer that specifies the total
number of bytes decoded in the I/O range. The 64-bit field
DescriptorName._LEN is automatically created to refer to this portion of
the resource descriptor.

:ref:`Type Specific Attributes <type-specific-attributes>` is an optional argument that specifies attributes specific to this resource type. 

*DescriptorName* is an optional argument that specifies a name for an
integer constant that will be created in the current scope that contains
the offset of this resource descriptor within the current resource
template buffer. The predefined descriptor field names may be appended
to this name to access individual fields within the descriptor via the
Buffer Field operatorsDescription

The ExtendedIO macro evaluates to a buffer that contains a 64-bit I/O resource descriptor, which describes a range of I/O addresses. 
The format of this resource descriptor can be found in :numref:`extended-address-space-descriptor`. 
This macro is designed to be used inside of a :ref:`resourcetemplate-resource-to-buffer-conversion-macro`.

*TranslationType* is an optional argument that specifies whether the
resource type on the secondary side of the bus is different
(TypeTranslation) from that on the primary side of the bus or the same
(TypeStatic). If TypeTranslation is specified, then the primary side of
the bus is Memory. If TypeStatic is specified, then the primary side of
the bus is I/O. If nothing is specified, then TypeStatic is assumed. The
1-bit field DescriptorName. \_TTP is automatically created to refer to
this portion of the resource descriptor, where '1' is TypeTranslation and -'0'-is-TypeStatic.
See :numref:`predefined-acpi-names-for-objects-methods-and-resources` for more information.

*TranslationDensity* is an optional argument that specifies whether or not
the translation from the primary to secondary bus is sparse
(SparseTranslation) or dense (DenseTranslation). It is only used when
TranslationType is TypeTranslation. If nothing is specified, then
DenseTranslation is assumed. The 1-bit field DescriptorName._TRS is
automatically created to refer to this portion of the resource
descriptor, where '1' is SparseTranslation and '0' is DenseTranslation.
See :numref:`predefined-acpi-names-for-objects-methods-and-resources` for more information.


.. _extendedmemory-extended-memory-resource-descriptor-macro:

ExtendedMemory (Extended Memory Resource Descriptor Macro)
###########################################################

**Syntax**::

  ExtendedMemory ( ResourceUsage, Decode, IsMinFixed, IsMaxFixed,
  Cacheable, ReadAndWrite, AddressGranularity, AddressMinimum,
  AddressMaximum, AddressTranslation, RangeLength, TypeSpecificAttributes,
  DescriptorName, MemoryRangeType, TranslationType)

**Arguments**

*ResourceUsage* specifies whether the Memory range is consumed by this
device (ResourceConsumer) or passed on to child devices
(ResourceProducer). If nothing is specified, then ResourceConsumer is
assumed.

*Decode* specifies whether or not the device decodes the Memory range
using positive (PosDecode) or subtractive (SubDecode) decode. If nothing
is specified, then PosDecode is assumed. The 1-bit field
DescriptorName._DEC is automatically created to refer to this portion of
the resource descriptor, where '1' is SubDecode and '0' is PosDecode.

*IsMinFixed* specifies whether the minimum address of this Memory range is
fixed (MinFixed) or can be changed (MinNotFixed). If nothing is
specified, then MinNotFixed is assumed. The 1-bit field *DescriptorName*.
\_MIF is automatically created to refer to this portion of the resource
descriptor, where '1' is MinFixed and '0' is MinNotFixed.

*IsMaxFixed* specifies whether the maximum address of this Memory range is
fixed (MaxFixed) or can be changed (MaxNotFixed). If nothing is
specified, then MaxNotFixed is assumed. The 1-bit field DescriptorName.
\_MAF is automatically created to refer to this portion of the resource
descriptor, where '1' is MaxFixed and '0' is MaxNotFixed.

*Cacheable* specifies whether or not the memory region is cacheable
(Cacheable), cacheable and write-combining (WriteCombining), cacheable
and prefetchable (Prefetchable) or uncacheable (NonCacheable). If
nothing is specified, then NonCacheable is assumed. The 2-bit field
DescriptorName._MEM is automatically created to refer to this portion of
the resource descriptor, where '1' is Cacheable, '2' is WriteCombining,
'3' is Prefetchable and '0' is NonCacheable.

*ReadAndWrite* specifies whether or not the memory region is read-only
(ReadOnly) or read/write (ReadWrite). If nothing is specified, then
ReadWrite is assumed. The 1-bit field DescriptorName._RW is
automatically created to refer to this portion of the resource
descriptor, where '1' is ReadWrite and '0' is ReadOnly.

*AddressGranularity* evaluates to a 64-bit integer that specifies the
power-of-two boundary (- 1) on which the Memory range must be aligned.
The 64-bit field DescriptorName._GRA is automatically created to refer
to this portion of the resource descriptor.

*AddressMinimum* evaluates to a 64-bit integer that specifies the lowest
possible base address of the Memory range. The value must have '0' in
all bits where the corresponding bit in AddressGranularity is '1'. For
bridge devices which translate addresses, this is the address on the
secondary bus. The 64-bit field DescriptorName ._MIN is automatically
created to refer to this portion of the resource descriptor.

*AddressMaximum* evaluates to a 64-bit integer that specifies the highest
possible base address of the Memory range. The value must have '0' in
all bits where the corresponding bit in AddressGranularity is '1'. For
bridge devices which translate addresses, this is the address on the
secondary bus. The 64-bit field DescriptorName ._MAX is automatically
created to refer to this portion of the resource descriptor.

*AddressTranslation* evaluates to a 64-bit integer that specifies the
offset to be added to a secondary bus I/O address which results in the
corresponding primary bus I/O address. For all non-bridge devices or
bridges which do not perform translation, this must be '0'. The 64-bit
field DescriptorName. \_TRA is automatically created to refer to this
portion of the resource descriptor.

*RangeLength* evaluates to a 64-bit integer that specifies the total
number of bytes decoded in the Memory range. The 64-bit field
DescriptorName. \_LEN is automatically created to refer to this portion
of the resource descriptor.

:ref:`Type Specific Attributes <type-specific-attributes>` is an optional argument that specifies attributes specific to this resource type. 

*DescriptorName* is an optional argument that specifies a name for an
integer constant that will be created in the current scope that contains
the offset of this resource descriptor within the current resource
template buffer. The predefined descriptor field names may be appended
to this name to access individual fields within the descriptor via the
Buffer Field operators.

*MemoryRangeType* is an optional argument that specifies the memory usage.
The memory can be marked as normal (AddressRangeMemory), used as ACPI
NVS space (AddressRangeNVS), used as ACPI reclaimable space
(AddressRangeACPI) or as system reserved (AddressRangeReserved). If
nothing is specified, then AddressRangeMemory is assumed. The 2-bit
field DescriptorName. \_MTP is automatically created in order to refer
to this portion of the resource descriptor, where '0' is
AddressRangeMemory, '1' is AddressRangeReserved, '2' is AddressRangeACPI
and '3' is AddressRangeNVS.

*TranslationType* is an optional argument that specifies whether the
resource type on the secondary side of the bus is different
(TypeTranslation) from that on the primary side of the bus or the same
(TypeStatic). If TypeTranslation is specified, then the primary side of
the bus is I/O. If TypeStatic is specified, then the primary side of the
bus is Memory. If nothing is specified, then TypeStatic is assumed. The
1-bit field DescriptorName. \_TTP is automatically created to refer to
this portion of the resource descriptor, where '1' is TypeTranslation
and-'0'-is-TypeStatic. See :numref:`predefined-acpi-names-for-objects-methods-and-resources` for more information.

**Description**

The ExtendedMemory macro evaluates to a buffer that contains a 64-bit memory resource descriptor, which describes a range of memory addresses.
The format of this resource descriptor can be found in :numref:`extended-address-space-descriptor`. 
This macro is designed to be used inside of a :ref:`resourcetemplate-resource-to-buffer-conversion-macro`.


.. _extendedspace-extended-address-space-resource-descriptor-macro:

ExtendedSpace (Extended Address Space Resource Descriptor Macro)
#################################################################

**Syntax**::

  ExtendedSpace (ResourceType, ResourceUsage, Decode, IsMinFixed,
  IsMaxFixed, TypeSpecificFlags, AddressGranularity, AddressMinimum,
  AddressMaximum, AddressTranslation, RangeLength, TypeSpecificAttributes,
  DescriptorName)

**Arguments**

*ResourceType* evaluates to an 8-bit integer that specifies the type of
this resource. Acceptable values are 0xC0 through 0xFF.

*ResourceUsage* specifies whether the Memory range is consumed by this
device (ResourceConsumer) or passed on to child devices
(ResourceProducer). If nothing is specified, then ResourceConsumer is
assumed.

*Decode* specifies whether or not the device decodes the Memory range
using positive (PosDecode) or subtractive (SubDecode) decode. If nothing
is specified, then PosDecode is assumed. The 1-bit field DescriptorName.
\_DEC is automatically created to refer to this portion of the resource
descriptor, where '1' is SubDecode and '0' is PosDecode.

*IsMinFixed* specifies whether the minimum address of this Memory range is
fixed (MinFixed) or can be changed (MinNotFixed). If nothing is
specified, then MinNotFixed is assumed. The 1-bit field DescriptorName.
\_MIF is automatically created to refer to this portion of the resource
descriptor, where '1' is MinFixed and '0' is MinNotFixed.

*IsMaxFixed* specifies whether the maximum address of this Memory range is
fixed (MaxFixed) or can be changed (MaxNotFixed). If nothing is
specified, then MaxNotFixed is assumed. The 1-bit field DescriptorName.
\_MAF is automatically created to refer to this portion of the resource
descriptor, where '1' is MaxFixed and '0' is MaxNotFixed.

*TypeSpecificFlags* evaluates to an 8-bit integer. The flags are specific
to the ResourceType.

*AddressGranularity* evaluates to a 64-bit integer that specifies the
power-of-two boundary (- 1) on which the Memory range must be aligned.
The 64-bit field DescriptorName. \_GRA is automatically created to refer
to this portion of the resource descriptor.

*AddressMinimum* evaluates to a 64-bit integer that specifies the lowest
possible base address of the Memory range. The value must have '0' in
all bits where the corresponding bit in AddressGranularity is '1'. For
bridge devices which translate addresses, this is the address on the
secondary bus. The 64-bit field DescriptorName._MIN is automatically
created to refer to this portion of the resource descriptor.

*AddressMaximum* evaluates to a 64-bit integer that specifies the highest
possible base address of the Memory range. The value must have '0' in
all bits where the corresponding bit in AddressGranularity is '1'. For
bridge devices which translate addresses, this is the address on the
secondary bus. The 64-bit field DescriptorName._MAX is automatically
created to refer to this portion of the resource descriptor.

*AddressTranslation* evaluates to a 64-bit integer that specifies the
offset to be added to a secondary bus I/O address which results in the
corresponding primary bus I/O address. For all non-bridge devices or
bridges which do not perform translation, this must be '0'. The 64-bit
field DescriptorName._TRA is automatically created to refer to this
portion of the resource descriptor.

*RangeLength* evaluates to a 64-bit integer that specifies the total
number of bytes decoded in the Memory range. The 64-bit field
DescriptorName. \_LEN is automatically created to refer to this portion
of the resource descriptor.

:ref:`Type Specific Attributes <type-specific-attributes>` is an optional argument that specifies attributes specific to this resource type. 

*DescriptorName* is an optional argument that specifies a name for an
integer constant that will be created in the current scope that contains
the offset of this resource descriptor within the current resource
template buffer. The predefined descriptor field names may be appended
to this name to access individual fields within the descriptor via the
Buffer Field operators.

**Description**

The ExtendedSpace macro evaluates to a buffer that contains a 64-bit Address Space resource descriptor, which describes a range of addresses.
The format of the 64-bit AddressSpace descriptor can be found in :numref:`extended-address-space-descriptor`. 
This macro is designed to be used inside of a :ref:`resourcetemplate-resource-to-buffer-conversion-macro`.


.. _external-declare-external-objects:

External (Declare External Objects)
####################################

**Syntax**::

  External ( ObjectName, ObjectType, ReturnType, ParameterTypes )

**Arguments**

*ObjectName* is a NameString.

*ObjectType* is an optional ObjectTypeKeyword (e.g. IntObj, PkgObj, etc.).
If not specified, "UnknownObj" type is assumed.

*ReturnType* is optional. If the specified ObjectType is MethodObj, then
this specifies the type or types of object returned by the method. If
the method does not return an object, then nothing is specified or
UnknownObj is specified. To specify a single return type, simply use the
ObjectTypeKeyword. To specify multiple possible return types, enclose
the comma-separated ObjectTypeKeywords with braces. For example:
{IntObj, BuffObj}.

*ParameterTypes* is optional. If the specified ObjectType is MethodObj,
this specifies both the number and type of the method parameters. It is
a comma-separated, variable-length list of the expected object type or
types for each of the method parameters, enclosed in braces. For each
parameter, the parameter type consists of either an ObjectTypeKeyword or
a comma-separated sub-list of *ObjectTypeKeywords* enclosed in braces.
There can be no more than seven parameters in total.Description

The External directive informs the ASL compiler that the object is
declared external to this table so that no errors will be generated for
an undeclared object. The ASL compiler will create the external object
at the specified place in the namespace (if a full path of the object is
specified), or the object will be created at the current scope of the
External term.

For external control methods, the ASL compiler can emit an External AML
opcode that contains the name of the method and the number of required
arguments. This information may be used by AML disassemblers to properly
disassemble the AML to the correct ASL code.

External is especially useful for use in secondary SSDTs, when the
required scopes and objects are declared in the main DSDT.

**Example**

This example shows the use of External in conjunction with Scope within
an SSDT::

   DefinitionBlock ("ssdt.aml", "SSDT", 2, "X", "Y", 0x00000001)
   {
      External (\_SB.PCI0, DeviceObj)

      Scope (\_SB.PCI0)
      {
      }
   }

 
.. _fatal-fatal-error-check:

Fatal (Fatal Error Check)
##########################

**Syntax**::

  Fatal ( Type, Code, Arg )

**Arguments**

This operation is used to inform the OS that there has been an
OEM-defined fatal error.

**Description**

In response, the OS must log the fatal event and perform a controlled OS
shutdown in a timely fashion.


.. _field-declare-field-objects:

Field (Declare Field Objects)
##############################

**Syntax**::

  Field ( RegionName, AccessType, LockRule, UpdateRule ) {FieldUnitList}

**Arguments**

*RegionName* is evaluated as a Namestring that refers to the host operation region.

*AccessType* is optional and defines the default access width of the field
definition and is any one of the following: AnyAcc, ByteAcc, WordAcc,
DWordAcc, or QWordAcc. In general, accesses within the parent object are
performed naturally aligned. If desired, AccessType set to a value other
than AnyAcc can be used to force minimum access width. Notice that the
parent object must be able to accommodate the AccessType width. For
example, an access type of WordAcc cannot read the last byte of an
odd-length operation region. The exceptions to natural alignment are the
access types used for a non-linear SMBus device. These will be discussed
in detail below. Not all access types are meaningful for every type of
operational region. If not specified, the default is AnyAcc.

*LockRule* is optional and indicates whether the Global Lock is to be used
when accessing this field and is one of the following: Lock or NoLock.
If LockRule is set to Lock, accesses to modify the component data
objects will acquire and release the Global Lock. If both types of
locking occur, the Global Lock is acquired after the parent object
Mutex. On Hardware-reduced ACPI platforms, Lock is not supported. If not
specified, the default is NoLock.

*UpdateRule* is optional and specifieas how the unmodified bits of a field
are treated, and can be any one of the following: Preserve, WriteAsOnes,
or WriteAsZeros. For example, if a field defines a component data object
of 4 bits in the middle of a WordAcc region, when those 4 bits are
modified the UpdateRule specifies how the other 12 bits are treated. If
not specified, the default is Preserve.

*FieldUnitList* is a variable-length list of individual field unit
definitions, separated by commas. Each entry in the field unit list is
one of the following:

.. list-table:: **Field Unit List Entries**
   :name: field-unit-list-entries
   :widths: 60

   *
     - **FieldUnitName (BitLength)**
   *
     - Offset (*ByteOffset*)
   *
     - AccessAs (*AccessType, AccessAttribute*)
   *
     - Connection (*ConnectionResourceObj*)

FieldUnitName is the ACPI name for the field unit (1 to 4 characters),
and BitLength is the length of the field unit in bits. Offset is used to
specify the byte offset of the next defined field unit. This can be used
instead of defining the bit lengths that need to be skipped. AccessAs is
used to define the access type and attributes for the remaining field
units within the list. Connection is used to identify the connection
resource of the field access. This is necessary for GenericSerialBus and
GeneralPurposeIO operation region address spaces only.

**Description**

Declares a series of named data objects whose data values are fields
within a larger object. The fields are parts of the object named by
RegionName, but their names appear in the same scope as the Field term.

For example, the field operator allows a larger operation region that
represents a hardware register to be broken down into individual bit
fields that can then be accessed by the bit field names. Extracting and
combining the component field from its parent is done automatically when
the field is accessed.

When reading from a FieldUnit, returned values are normalized (shifted
and masked to the proper length.) The data type of an individual
FieldUnit can be either a Buffer or an Integer, depending on the bit
length of the FieldUnit. If the FieldUnit is smaller than or equal to
the size of an Integer (in bits), it will be treated as an Integer. If
the FieldUnit is larger than the size of an Integer, it will be treated
as a Buffer. The size of an Integer is indicated by the DSDT header's
Revision field. A revision less than 2 indicates that the size of an
Integer is 32 bits. A value greater than or equal to 2 signifies that
the size of an Integer is 64 bits. For more information about data types
and FieldUnit type conversion rules, see :numref:`data-type-conversion-rules` .

Accessing the contents of a field data object provides access to the
corresponding field within the parent object. If the parent object
supports Mutex synchronization, accesses to modify the component data
objects will acquire and release ownership of the parent object around
the modification.

The following table relates region types declared with an
OperationRegion term to the different access types supported for each
region.


.. list-table:: **OperationRegion Address Spaces and Access Types**
   :name: operationregion-address-spaces-and-access-types
   :class: longtable
   :widths: 20 30 50

   *
     - **Address Space**
     - **Permitted Access Type(s)**
     - **Description**
   *
     - SystemMemory
     - ByteAcc, WordAcc, DWordAcc, QWordAcc, or AnyAcc
     - All access allowed
   *
     - SystemIO
     - ByteAcc, WordAcc, DWordAcc, QWordAcc, or AnyAcc
     - All access allowed
   *
     - PCI_Config
     - ByteAcc, WordAcc, DWordAcc, QWordAcc, or AnyAcc
     - All access allowed
   *
     - EmbeddedControl
     - ByteAcc
     - Byte access only
   *
     - SMBus
     - BufferAcc
     - Reads and writes to this operation region involve the use of a region specific data buffer. (See below.)
   *
     - SystemCMOS
     - ByteAcc
     - Byte access only
   *
     - PciBarTarget
     - ByteAcc, WordAcc, DWordAcc, QWordAcc, or AnyAcc
     - All access allowed
   *
     - IPMI
     - BufferAcc
     - Reads and writes to this operation region involve the use of a region specific data buffer. (See below.)
   *
     - GeneralPurposeIO
     - ByteAcc
     - Byte access only
   *
     - GenericSerialBus
     - BufferAcc
     - Reads and writes to this operation region involve the use of a region-specific data buffer. (See below.)
   *
     - PCC
     - ByteAcc
     - Reads and writes to this operation region are performed in units of bytes.

The named FieldUnit data objects are provided in the FieldList as a
series of names and bit widths. Bits assigned no name (or NULL) are
skipped. The ASL compiler supports the Offset (ByteOffset) macro within
a FieldList to skip to the bit position of the supplied byte offset, and
the AccessAs macro to change access within the field list.

GenericSerialBus, SMBus and IPMI regions are inherently non-linear, where 
each offset within the respective address space represents a variable 
sized (0 to 32 bytes) field. Given this uniqueness, these operation regions 
include restrictions on their field definitions and require the use of a 
region-specific data buffer when initiating transactions. 
For more information on the SMBus data buffer format see :numref:`declaring-and-using-an-smbus-data-buffer`. 
For more information on the IPMI data buffer format, see :numref:`declaring-ipmi-operation-regions`. 
For more information on the GenericSerialBus data buffer format, see :numref:`declaring-genericserialbus-operation-regions`.

For restrictions on the use of Fields with GeneralPurposeIO OpRegions, see 
:numref:`declaring-generalpurposeio-operation-regions`.

**Example**::

   OperationRegion (MIOC, PCI_Config, Zero, 0xFF)
   Field (MIOC, AnyAcc, NoLock, Preserve)
   {
      Offset (0x58),
      HXGB, 32,
      HXGT, 32,
      GAPE, 8,
      MR0A, 4,
      MR0B, 4
   }


.. _findsetleftbit-find-first-set-left-bit:

FindSetLeftBit (Find First Set Left Bit)
#########################################

**Syntax**::

  FindSetLeftBit ( Source, Result ) => Integer

**Arguments**

Source is evaluated as an Integer.

**Description**

The one-based bit location of the first MSb (most significant set bit)
is optionally stored into Result. The result of 0 means no bit was set,
1 means the left-most bit set is the first bit, 2 means the left-most
bit set is the second bit, and so on.


.. _findsetrightbit-find-first-set-right-bit:

FindSetRightBit (Find First Set Right Bit)
###########################################

**Syntax**::

  FindSetRightBit ( Source, Result ) => Integer

**Arguments**

Source is evaluated as an Integer.

**Description**

The one-based bit location of the most LSb (least significant set bit)
is optionally stored in Result. The result of 0 means no bit was set, 32
means the first bit set is the thirty-second bit, 31 means the first bit
set is the thirty-first bit, and so on.


.. _fixeddma-dma-resource-descriptor-macro:

FixedDMA (DMA Resource Descriptor Macro)
#########################################

**Syntax**::

  FixedDMA ( DmaRequestLine, Channel, DmaTransferWidth, DescriptorName ) => Buffer

**Arguments**

*DmaRequestLine* is a system-relative number uniquely identifying the
request line statically assigned to the device.. The bit field name
\_DMA is automatically created to refer to this portion of the resource
descriptor.

*Channel* is a controller-relative number uniquely identifying the channel
statically assigned to this DMARequestLine. Channels can be shared by
reusing Channel numbers across descriptors. The bit field name \_TYP is
automatically created to refer to this portion of the resource
descriptor.

*DmaTransferWidth* is an optional argument specifying the width of data
transfer for which the device is configured. Valid values are Width8Bit,
Width16Bit, Width32Bit,Width64Bit, Width 128Bit or Width256Bit. If not
specified, Width32Bit is assumed. The bit field name \_SIZ is
automatically created to refer to this portion of the resource
descriptor.

*DescriptorName* is an optional argument that specifies a name for an
integer constant that will be created in the current scope that contains
the offset of this resource descriptor within the current resource
template buffer. The predefined descriptor field names may be appended
to this name to access individual fields within the descriptor via the
Buffer Field operators.

**Description**

The FixedDMA macro evaluates to a buffer that contains a :ref:`fixed-dma-descriptor`. 
This macro is designed to be used inside of a :ref:`resourcetemplate-resource-to-buffer-conversion-macro`.


.. _fixedio-fixed-io-resource-descriptor-macro:

FixedIO (Fixed IO Resource Descriptor Macro)
#############################################

**Syntax**::

  FixedIO ( AddressBase, RangeLength, DescriptorName ) => Buffer

**Arguments**

*AddressBase* evaluates to a 16-bit integer. It describes the starting
address of the fixed I/O range. The field DescriptorName. \_BAS is
automatically created to refer to this portion of the resource
descriptor.

*RangeLength* evaluates to an 8-bit integer. It describes the length of
the fixed I/O range. The field DescriptorName. \_LEN is automatically
created to refer to this portion of the resource descriptor.

*DescriptorName* evaluates to a name string which refers to the entire
resource descriptor.

**Description**

The FixedIO macro evaluates to a buffer that contains a fixed I/O resource descriptor. 
The format of this resource descriptor can be found in :numref:`fixed-location-io-port-descriptor`. 
This macro is designed to be used inside of a :ref:`resourcetemplate-resource-to-buffer-conversion-macro`.


.. _for-conditional-loop:

For (Conditional Loop)
#######################

**Syntax**::

  For ( Initialize, Predicate, Update ) {TermList}

**Arguments**

*Initialize*. This optional expression is evaluated once before the loop
is entered. If not specified, no initialization takes place.

*Predicate*. The list of terms within the TermList are executed until the
predicate evaluates to zero (FALSE). If this argument is not specified,
the For macro is equivalent to *While(1)* .

*Update*. This optional expression is evaluated once per execution of the
loop, after all other terms within the TermList have been executed.

**Description**

*For* is a macro that creates a loop by converting the input arguments
to the equivalent ASL *While* loop.

*Note:* Creation of a named object more than once in a given scope is
not allowed. As such, unconditionally creating named objects within a
For loop must be avoided. A fatal error will be generated on the second
iteration of the loop, during the attempt to create the same named
object a second time.

**Example**

The following example shows the use of the *For* macro to create a loop,
followed by the equivalent *While* loop that is actually emitted by the
ASL compiler::

   for (local0 = 0, local0 < 8, local0++)
   {
   }

   Local0 = 0
   While (Local0 < 8)
   {
      Local0++
   }


.. _fprintf-create-and-store-formatted-string:

Fprintf (Create and Store formatted string)
############################################

**Syntax**::

  Fprintf ( Destination, FormatString, FormatArgs ) => String

**Arguments**

*Fprintf* is a macro that converts the evaluated *FormatString* into a
series of string *Concatenate* operations, storing the result in
*Destination* .

*FormatString* is a string literal which may contain one or more uses
of the format specifier, %o, to indicate locations in the string where
an object may be inserted. %o is the only format specifier supported
since the resulting object is a string and type conversion is handled
automatically by Concatenate.

*FormatArgs* is a comma separated list of Named Objects, Locals, or
Args that can be evaluated to a string. Each argument is added to the
*FormatString* using the *Concatenate* operation at the location
specified by %o in order of appearance.

**Description**

Fprintf is a macro that converts the evaluated FormatString into a
series of string Concatenate operations, storing the result in
Destination

**Example**

The following ASL example uses *Fprintf* to write a formatted string of
Arg0 and Arg1 to the Named Object STR1::

   Fprintf (STR1, "%o: %o Successful", Arg1, Arg0)

This Fprintf macro expression evaluates to the following ASL operation. ::

   Store (Concatenate (Concatenate (Concatenate (Concatenate ("", Arg1), ": "), Arg0), " Successful"), STR1)


.. _frombcd-convert-bcd-to-integer:

FromBCD (Convert BCD To Integer)
#################################

**Syntax**::

  FromBCD ( BCDValue, Result ) => Integer

**Arguments**

*BCDValue* is evaluated as an Integer in Binary Coded Decimal format.

**Description**

The FromBCD operation *converts BCDValue to a numeric format, and
optionally stores the numeric value* *into Result.*


.. _function-declare-control-method:

Function (Declare Control Method)
##################################

**Syntax**::

  Function ( FunctionName, ReturnType, ParameterTypes ) {TermList}

**Arguments**

*ReturnType* is optional and specifies the type(s) of the object(s)
returned by the method. If the method does not return an object, then
nothing is specified or UnknownObj is specified. To specify a single
return type, simply use the ObjectTypeKeyword (e.g. IntObj, PkgObj,
etc.). To specify multiple possible return types, enclose the
comma-separated ObjectTypeKeywords with braces. For example::

  {IntObj, BuffObj}.

*ParameterTypes* is optional and specifies both the number and type of the
method parameters. It is a comma-separated, variable-length list of the
expected object type or types for each of the method parameters,
enclosed in braces. For each parameter, the parameter type consists of
either an *ObjectTypeKeyword* or a comma-separated sub-list of
*ObjectTypeKeywords* enclosed in braces. There can be no more than seven
parameters in total.

**Description**

Function declares a named package containing a series of terms that
collectively represent a control method. A control method is a procedure
that can be invoked to perform computation. Function opens a name scope.

System software executes a control method by executing the terms in the
package in order. For more information on method execution, see :numref:`control-method-execution`.

The current namespace location used during name creation is adjusted to
be the current location on the namespace tree. Any names created within
this scope are "below" the name of this package. The current namespace
location is assigned to the method package, and all namespace references
that occur during control method execution for this package are relative
to that location.

Functions are equivalent to a Method that specifies NotSerialized. As
such, a function should not create any named objects, since a second
thread that might re-enter the function will cause a fatal error if an
attempt is made to create the same named object twice.

.. Note:: **Compatibility Note:** New for ACPI 3.0

**Example**

The following block of ASL sample code shows the use of Function for
defining a control method::

   Function (EXAM, IntObj, {StrObj, {IntObj, StrObj}})
   {
      Name (Temp,"")
      Store (Arg0, Temp)                  // could have used Arg1
      Return (SizeOf (Concatenate (Arg1, Temp)))
   }

 
This declaration is equivalent to::

   Method (EXAM, 2, NotSerialized, 0, IntObj, {StrObj, {IntObj, StrObj}})
   {
     ...
   }


.. _gpioint-gpio-interrupt-connection-resource-descriptor-macro:

GpioInt (GPIO Interrupt Connection Resource Descriptor Macro)
##############################################################

**Syntax**::

  GpioInt (EdgeLevel, ActiveLevel, Shared, PinConfig, DebounceTimeout,
  ResourceSource, ResourceSourceIndex, ResourceUsage, DescriptorName,
  VendorData) {PinList}

**Arguments**

*EdgeLevel* can be either Edge or Level. The bit field name \_MOD is
automatically created to refer to this portion of the resource
descriptor.

*ActiveLevel* can be one of ActiveHigh, ActiveLow or ActiveBoth.
ActiveBoth can be specified only if EdgeLevel is Edge. The bit field
name \_POL is automatically created to refer to this portion of the
resource descriptor.

*Shared* is an optional argument and can be one of Shared, Exclusive,
SharedAndWake or ExclusiveAndWake. If not specified, Exclusive is
assumed. The "Wake" designation indicates that the interrupt is capable
of waking the system from a low-power idle state or a system sleep
state. The bit field name \_SHR is automatically created to refer to
this portion of the resource descriptor.

*PinConfig* can be one of PullDefault, PullUp, PullDown, PullNone or a
vendor-supplied value in the range 128-255. The bit field name \_PPI is
automatically created to refer to this portion of the resource
descriptor.

*DebounceTimeout* is an optional argument specifying the debounce wait
time, in hundredths of milliseconds. The bit field name \_DBT is
automatically created to refer to this portion of the resource
descriptor.

*ResourceSource* is a string which uniquely identifies the GPIO controller
referred to by this descriptor. ResourceSource can be a fully-qualified
name, a relative name or a name segment that utilizes the namespace
search rules.

*ResourceSourceIndex* is an optional argument and is assumed to be 0 for
this revision.

*ResourceUsage* is an optional argument and is assumed to be
ResourceConsumer for this revision.

*DescriptorName* is an optional argument that specifies a name for an
integer constant that will be created in the current scope that contains
the offset of this resource descriptor within the current resource
template buffer. The predefined descriptor field names may be appended
to this name to access individual fields within the descriptor via the
Buffer Field operators.

*VendorData* is an optional argument that specifies a RawDataBuffer
containing vendor-defined byte data to be decoded by the OS driver. The
bit field name \_VEN is automatically created to refer to this portion
of the resource descriptor.

*PinList* is a list of (zero-based) pin numbers on the ResourceSource that
are described by this descriptor. For interrupt pin descriptors, only
one pin is allowed. The bit field name \_PIN is automatically created to
refer to this portion of the resource descriptor.

**Description**

The *GpioInt* macro evaluates to a buffer that contains a GPIO Interrupt Connection resource descriptor. 
The format of this resource descriptor can be found in :numref:`gpio-connection-descriptor`. 
This macro is designed to be used inside of a :ref:`resourcetemplate-resource-to-buffer-conversion-macro`.


.. _gpioio-gpio-connection-io-resource-descriptor-macro:

GpioIo (GPIO Connection IO Resource Descriptor Macro)
######################################################

**Syntax**::

  GpioIo (Shared, PinConfig, DebounceTimeout, DriveStrength,
  IORestriction, ResourceSource, ResourceSourceIndex, ResourceUsage,
  DescriptorName, VendorData) {PinList}

**Arguments**

*Shared* is an optional argument and can be either Shared or Exclusive. If
not specified, Exclusive is assumed. The bit field name \_SHR is
automatically created to refer to this portion of the resource
descriptor.

*PinConfig* can be one of PullDefault, PullUp, PullDown, PullNone or a
vendor-supplied value in the range 128-255. The bit field name \_PPI is
automatically created to refer to this portion of the resource
descriptor.

*DebounceTimeout* is an optional argument specifying the hardware debounce
wait time, in hundredths of milliseconds. The bit field name \_DBT is
automatically created to refer to this portion of the resource
descriptor.

*DriveStrength* is an optional argument specifying the output drive
capability of the pin, in hundredths of milliamperes. The bit field name
\_DRS is automatically created to refer to this portion of the resource
descriptor.

*IORestriction* is an optional argument and can be IoRestrictionInputOnly,
IoRestrictionOutputOnly, IoRestrictionNone, or
IORestrictionNoneAndPreserve. IORestrictions limit the mode in which the
pin can be accessed (Input or Output). They also ensure that the pin
configuration is preserved during periods when the driver is unloaded or
the resource has been disconnected by the driver. If not specified,
IoRestrictionNone is assumed. The bit field name \_IOR is automatically
created to refer to this portion of the resource descriptor.

*ResourceSource* is a string which uniquely identifies the GPIO controller
referred to by this descriptor. ResourceSource can be a fully-qualified
name, a relative name or a name segment that utilizes the namespace
search rules.

*ResourceSourceIndex* is an optional argument and is always 0 for this
revision.

*ResourceUsage* is an optional argument and is always ResourceConsumer for
this revision.

*DescriptorName* is an optional argument that specifies a name for an
integer constant that will be created in the current scope that contains
the offset of this resource descriptor within the current resource
template buffer. The predefined descriptor field names may be appended
to this name to access individual fields within the descriptor via the
Buffer Field operators.

*VendorData* is an optional argument that specifies a RawDataBuffer
containing vendor-defined byte data to be decoded by the OS driver. The
bit field name \_VEN is automatically created to refer to this portion
of the resource descriptor.

*PinList* is a list of pin numbers on the ResourceSource that are
described by this descriptor. The bit field name \_PIN is automatically
created to refer to this portion of the resource descriptor.

**Description**

The GpioIo macro evaluates to a buffer that contains a GPIO IO Connection resource descriptor. 
The format of this resource descriptor can be found in :ref:`gpio-connection-descriptor`. 
This macro is designed to be used inside of a :ref:`resourcetemplate-resource-to-buffer-conversion-macro`


.. _i2cserialbusv2-i2c-serial-bus-connection-resource-descriptor-version-2-macro:

I2CSerialBusV2 (I2C Serial Bus Connection Resource Descriptor (Version 2) Macro)
#################################################################################

**Syntax**::

  I2CSerialBusV2 (SlaveAddress, SlaveMode, ConnectionSpeed,
  AddressingMode, ResourceSource, ResourceSourceIndex, ResourceUsage,
  DescriptorName, Shared, VendorData)

**Arguments**

*SlaveAddress* is the I2C bus address for this connection. The bit field
name \_ADR is automatically created to refer to this portion of the
resource descriptor.

*SlaveMode* is an optional argument and can be either ControllerInitiated
or DeviceInitiated. ControllerInitiated is the default. The bit field
name \_SLV is automatically created to refer to this portion of the
resource descriptor.

*ConnectionSpeed* is the maximum connection speed supported by this
connection, in hertz. The bit field name \_SPE is automatically created
to refer to this portion of the resource descriptor.

*AddressingMode* is an optional argument and can be either
AddressingMode7Bit or AddressingMode10Bit. AddressingMode7Bit is the
default. The bit field name \_MOD is automatically created to refer to
this portion of the resource descriptor.

*ResourceSource* is a string which uniquely identifies the I2C bus
controller referred to by this descriptor. ResourceSource can be a
fully-qualified name, a relative name or a name segment that utilizes
the namespace search rules.

*ResourceSourceIndex* is an optional argument and is assumed to be 0 for
this revision.

*ResourceUsage* is an optional argument and is assumed to be
ResourceConsumer for this revision.

*DescriptorName* is an optional argument that specifies a name for an
integer constant that will be created in the current scope that contains
the offset of this resource descriptor within the current resource
template buffer. The predefined descriptor field names may be appended
to this name to access individual fields within the descriptor via the
Buffer Field operators.

*Shared* is an optional argument and can be either **Shared** or **Exclusive**. 
If not specified, **Exclusive** is assumed. The bit field name \_SHR is
automatically created to refer to this portion of the resource
descriptor.

*VendorData* is an optional argument that specifies an object to be
decoded by the OS driver. It is a RawDataBuffer. The bit field name
\_VEN is automatically created to refer to this portion of the resource
descriptor.

**Description**

The I2CSerialBusV2 macro evaluates to a buffer that contains an :ref:`i2c-serial-bus-connection-resource-descriptor`. 
This macro is designed to be used inside of a :ref:`resourcetemplate-resource-to-buffer-conversion-macro`.


.. _if-conditional-execution:

If (Conditional Execution)
###########################

**Syntax**::

  If ( Predicate ) {TermList}

**Arguments**

*Predicate* is evaluated as an Integer.

**Description**

If the Predicate is non-zero, the term list of the If term is executed.

**Example**

The following examples all check for bit 3 in Local0 being set, and
clear it if set::

   // example 1

   If (And (Local0, 4))
   {
      XOr (Local0, 4, Local0)
   }

   // example 2

   Store (4, Local2)
   If (And (Local0, Local2))
   {
      XOr (Local0, Local2, Local0)
   }


.. _include-include-additional-asl-file:

Include (Include Additional ASL File)
#######################################

**Syntax**::

  Include (FilePathName)

**Arguments**

*FilePathname* is a StringData data type that contains the full OS file
system path.

**Description**

Include another file that contains ASL terms to be inserted in the
current file of ASL terms. The file must contain elements that are
grammatically correct in the current scope.

**Example**::

   Include ("dataobj.asl")

.. _increment-integer-increment:


Increment (Integer Increment)
##############################

**Syntax**::

  Increment (Addend)  => Integer

Destination = Source [Index] => ObjectReference

*Addend* ++ => Integer

**Arguments**

*Addend* is evaluated as an Integer.

**Description**

Add one to the Addend and place the result back in Addend. Equivalent to
Add (Addend, 1, Addend). Overflow conditions are ignored and the result
of an overflow is zero.


.. _index-indexed-reference-to-member-object:

Index (Indexed Reference To Member Object)
###########################################

**Syntax**::

  Index (Source, Index, Destination) => ObjectReference

*Destination* = *Source* [ *Index* ] => ObjectReference

**Arguments**

*Source* is evaluated to a buffer, string, or package data type. Index is
evaluated to an integer. The reference to the nth object (where n =
Index) within Source is optionally stored as a reference into
Destination.

**Description**

When Source evaluates to a Buffer, Index returns a reference to a Buffer
Field containing the nth byte in the buffer. When Source evaluates to a
String, Index returns a reference to a Buffer Field containing the nth
character in the string. When Source evaluates to a Package, Index
returns a reference to the nth object in the package.


.. _index-with-packages:

Index with Packages
$$$$$$$$$$$$$$$$$$$$

The following example ASL code shows a way to use the Index term to
store into a local variable the sixth element of the first package of a
set of nested packages::

   Name (IO0D, Package () {
      Package () {
         0x01, 0x03F8, 0x03F8, 0x01, 0x08, 0x01, 0x25, 0xFF, 0xFE, 0x00, 0x00
      },
      Package () {
         0x01, 0x02F8, 0x02F8, 0x01, 0x08, 0x01, 0x25, 0xFF, 0xBE, 0x00, 0x00
      },
      Package () {
         0x01, 0x03E8, 0x03E8, 0x01, 0x08, 0x01, 0x25, 0xFF, 0xFA, 0x00, 0x00
      },
      Package () {
         x01, 0x02E8, 0x02E8, 0x01, 0x08, 0x01, 0x25, 0xFF, 0xBA, 0x00, 0x00
      },
      Package() {
         0x01, 0x0100, 0x03F8, 0x08, 0x08, 0x02, 0x25, 0x20, 0x7F, 0x00, 0x00
      }
   })

   // Get the 6th element of the first package

   Store (DeRefOf (Index (DeRefOf (Index (IO0D, 0)), 5)), Local0)

.. Note:: DeRefOf is necessary in the first operand of the Store operator in
   order to get the actual object, rather than just a reference to the
   object. If DeRefOf were not used, then Local0 would contain an object
   reference to the sixth element in the first package rather than the number 1.*


.. _index-with-buffers:

Index with Buffers
$$$$$$$$$$$$$$$$$$$

The following example ASL code shows a way to store into the third byte
of a buffer::

   Name (BUFF, Buffer () {0x01, 0x02, 0x03, 0x04, 0x05})
   // Store 0x55 into the third byte of the buffer
   Store (0x55, Index (BUFF, 2))

The Index operator returns a reference to an 8-bit Buffer Field (similar
to that created using CreateByteField).

If Source is evaluated to a buffer data type, the ObjectReference refers
to the byte at Index within Source. If Source is evaluated to a buffer
data type, a Store operation will only change the byte at Index within
Source.

The following example ASL code shows the results of a series of Store
operations::

   Name (SRCB, Buffer () {0x10, 0x20, 0x30, 0x40})
   Name (BUFF, Buffer () {0x1, 0x2, 0x3, 0x4})

The following will store 0x78 into the 3rd byte of the destination
buffer::

   Store (0x12345678, Index (BUFF, 2))

The following will store 0x10 into the 2nd byte of the destination
buffer::

   Store (SRCB, Index (BUFF, 1))

The following will store 0x41 (an 'A') into the 4th byte of the
destination buffer::

   Store ("ABCDEFGH", Index (BUFF, 3))

.. Note:: **Compatibility Note:** First introduced in ACPI 2.0. In ACPI 1.0, the
   behavior of storing data larger than 8-bits into a buffer using Index
   was undefined.


.. _index-with-strings:

Index with Strings
$$$$$$$$$$$$$$$$$$$

The following example ASL code shows a way to store into the 3rd
character in a string::

   Name (STR, "ABCDEFGHIJKL")
   // Store 'H' (0x48) into the third character to the string
   Store ("H", Index (STR, 2))

The Index operator returns a reference to an 8-bit Buffer Field (similar
to that created using CreateByteField).

.. Note:: **Compatibility Note:** First introduced in ACPI 2.0.


.. _indexfield-declare-indexdata-fields:

IndexField (Declare Index/Data Fields)
#######################################

**Syntax**::

  IndexField (IndexName, DataName, AccessType, LockRule, UpdateRule) {FieldUnitList}

**Arguments**

*IndexName* is evaluated as a Namestring and refers to a Field Unit
object.

*DataName* is evaluated as a Namestring and refers to a Field Unit object.

*AccessType*, LockRule, UpdateRule, and FieldList are the same format as
the Field term.

**Description**

Creates a series of named data objects whose data values are fields
within a larger object accessed by an index/data-style reference to
IndexName and DataName.

This encoding is used to define named data objects whose data values are
fields within an index/data register pair. This provides a simple way to
declare register variables that occur behind a typical index and data
register pair.

Accessing the contents of an indexed field data object will
automatically occur through the DataName object by using an IndexName
object aligned on an AccessType boundary, with synchronization occurring
on the operation region that contains the index data variable, and on
the Global Lock if specified by LockRule.

The value written to the IndexName register is defined to be a byte
offset that is aligned on an AccessType boundary. For example, if
AccessType is DWordAcc, valid index values are 0, 4, 8, etc. This value
is always a byte offset and is independent of the width or access type
of the DataName register.

**Example**

The following example contains a block of ASL sample code using IndexField, that: 

(a) Creates an index/data register in system I/O space made up of 8-bit registers.
(b) Creates a FET0 field within the indexed range.

.. code-block-asl::

   Method (EX1) {
      // Define a 256-byte operational region in SystemIO space
      // and name it GIO0

      OperationRegion (GIO0, 1, 0x125, 0x100)

      // Create a field named Preserve structured as a sequence
      // of index and data bytes

      Field (GIO0, ByteAcc, NoLock, WriteAsZeros) {
         IDX0, 8,
         DAT0, 8,
            .
            .
            .
      }
      // Create an IndexField within IDX0 & DAT0 which has
      // FETs in the first two bits of indexed offset 0,
      // and another 2 FETs in the high bit on indexed
      // 2F and the low bit of indexed offset 30

      IndexField (IDX0, DAT0, ByteAcc, NoLock, Preserve) {
         FET0, 1,
         FET1, 1,
         Offset (0x2f),                      // skip to byte offset 2f
         , 7,                                // skip another 7 bits
         FET3, 1,
         FET4, 1
      }
      
      // Clear FET3 (index 2F, bit 7)
      
      Store (Zero, FET3)

   } // End EX1


.. _interrupt-interrupt-resource-descriptor-macro:

Interrupt (Interrupt Resource Descriptor Macro)
################################################

**Syntax**:: 

  Interrupt ( ResourceUsage, EdgeLevel, ActiveLevel, Shared,
  ResourceSourceIndex, ResourceSource, DescriptorName ) { InterruptList
  } => Buffer

**Arguments**

*ResourceUsage* describes whether the device consumes the specified
interrupt (ResourceConsumer) or produces it for use by a child device
(ResourceProducer). If nothing is specified, then ResourceConsumer is
assumed.

*EdgeLevel* describes whether the interrupt is edge triggered (Edge) or
level triggered (Level). The field *DescriptorName*.\_HE is automatically
created to refer to this portion of the resource descriptor, where '1'
is Edge and '0' is Level.

*ActiveLevel* describes whether the interrupt is active-high (ActiveHigh) or active-low (ActiveLow). 
The field *DescriptorName*.\_LL is automatically created to refer to this portion of the resource descriptor, where '1' is ActiveLow and '0' is ActiveHigh.

*Shared* describes whether the interrupt can be shared with other devices
(Shared) or not (Exclusive), and whether it is capable of waking the
system from a low-power idle or system sleep state (SharedAndWake or
ExclusiveAndWake). The field *DescriptorName*.\_SHR is automatically
created to refer to this portion of the resource descriptor, where '1'
is Shared and '0' is Exclusive. If nothing is specified, then Exclusive
is assumed.

*ResourceSourceIndex* evaluates to an integer between 0x00 and 0xFF and
describes the resource source index. If it is not specified, then it is
not generated. If this argument is specified, the ResourceSource
argument must also be specified.

*ResourceSource* evaluates to a string which uniquely identifies the
resource source. If it is not specified, it is not generated. If this
argument is specified, but the ResourceSourceIndex argument is not
specified, a zero value is assumed.

*DescriptorName* evaluates to a name string which refers to the entire
resource descriptor.

*InterruptList* is a comma-delimited list on integers, at least one value
is required. Each integer represents a 32-bit interrupt number. At least
one interrupt must be defined, and there may be no duplicates in the
list. The field "DescriptorName. \_INT" is automatically created to
refer to this portion of the resource descriptor.

**Description**

The Interrupt macro evaluates to a buffer that contains an interrupt resource descriptor. 
The format of this descriptor can be found in :numref:`extended-interrupt-descriptor`. 
This macro is designed to be used inside of a :ref:`resourcetemplate-resource-to-buffer-conversion-macro`.

The interrupt macro uses the *ResourceUsage* field to distinguish two types of devices, a *ResourceProducer* and a *ResourceConsumer*.

A **ResourceProducer** represents a device that can forward interrupts from one or more devices to processors under the OSPM. Usage of ResourceProducer within interrupt macros is undefined and will be ignored by the OSPM.  Declaring interrupt macros as ResourceProducer is not recommended.

A **ResourceConsumer** is a device that consumes the interrupts declared in the InterruptList. Most devices fall under this category and use this method to declare the interrupts that can be generated by that device. The interrupt descriptors declared as ResourceConsumer, are generated by either the main interrupt controller described in the MADT or by a device that acts as an “interrupt producer”. The *ResourceSource* field is used to make this distinction. If this is omitted, the interrupt numbers in the InterruptList identify global system interrupts, GSIVs, and these interrupts target the main interrupt controller described in the MADT (see :numref:`Multiple-APIC-Description-Table-MADT`). The ResourceSource field may also provide the name of a device that is an “interrupt producer”. In this case the interrupt numbers in the InterruptList refer to the private interrupt number space of the indicated an interrupt set of the “interrupt producer” device.

The **ResourceSourceIndex** parameter is reserved.  If a platform specifies “Interrupt ResourceSource support” in the Platform-Wide \_OSC (bit 13 in :numref:`platform-wide-osc-capabilities-dword-2`), the ResourceSourceIndex parameter must be zero.

The following example illustrates how to specify consumption of a “secondary interrupt”.  In this example, the device SDC0 consumes a secondary interrupt from MUX0, which multiplexes a group of secondary interrupts lines and generates a single summary interrupt (also referred to as an “interrupt producer”).  The device driver for MUX0 is expected to generate a specific software based secondary interrupt based on implementation defined details of that device::

  Scope(\_SB) {

    Device(MUX0){
      Name(_HID, EISAID("ACME0F0F")) // vendor specific interrupt combiner
      Name(_UID, 0)
      Name(_CRS, ResourceTemplate () {
        //Register Interface
        MEMORY32FIXED(ReadWrite, 0x30000000, 0x200, )
        //Summary Interrupt line (GSIV 51)
        Interrupt(ResourceConsumer, Level, ActiveHigh, Exclusive) {51}
      })
    }

    Device(SDC0){
      Name(_HID, EISAID("PNP0D40")) // SDA Standard Compliant SD Host Controller
      Name(_UID, 0)
      Name(_CRS, ResourceTemplate() {
        //Register Interface
        MEMORY32FIXED(ReadWrite, 0xFF000000, 0x200, )
        // Secondary Interrupt 10 from interrupt combiner MUX0
        Interrupt(ResourceConsumer, Edge, ActiveHigh, Exclusive, 0, “\\_SB.MUX0”){10}
        }
      )
    }
  }


.. _io-io-resource-descriptor-macro:

IO (IO Resource Descriptor Macro)
##################################

**Syntax**::

  IO (Decode , AddressMin, AddressMax, AddressAlignment, RangeLength, DescriptorName) => Buffer

**Argument**

*Decode* describes whether the I/O range uses 10-bit decode (Decode10) or
16-bit decode (Decode16). The field DescriptorName. \_DEC is
automatically created to refer to this portion of the resource
descriptor, where '1' is Decode16 and '0' is Decode10.

*AddressMin* evaluates to a 16-bit integer that specifies the minimum
acceptable starting address for the I/O range. It must be an even
multiple of AddressAlignment. The field DescriptorName._MIN is
automatically created to refer to this portion of the resource
descriptor.

*AddressMax* evaluates to a 16-bit integer that specifies the maximum
acceptable starting address for the I/O range. It must be an even
multiple of AddressAlignment. The field DescriptorName._MAX is
automatically created to refer to this portion of the resource
descriptor.

*AddressAlignment* evaluates to an 8-bit integer that specifies the
alignment granularity for the I/O address assigned. The field
DescriptorName. \_ALN is automatically created to refer to this portion
of the resource descriptor.

*RangeLength* evaluates to an 8-bit integer that specifies the number of
bytes in the I/O range. The field DescriptorName. \_LEN is automatically
created to refer to this portion of the resource descriptor.

*DescriptorName* is an optional argument that specifies a name for an
integer constant that will be created in the current scope that contains
the offset of this resource descriptor within the current resource
template buffer. The predefined descriptor field names may be appended
to this name to access individual fields within the descriptor via the
Buffer Field operators.

**Description**

The IO macro evaluates to a buffer that contains an IO resource descriptor. 
The format of the IO descriptor can be found in :numref:`io-port-descriptor`. 
This macro is designed to be used inside of a :ref:`resourcetemplate-resource-to-buffer-conversion-macro`.


.. _irq-interrupt-resource-descriptor-macro:

IRQ (Interrupt Resource Descriptor Macro)
##########################################

**Syntax**::

  IRQ ( EdgeLevel, ActiveLevel, Shared, DescriptorName ) {InterruptList} => Buffer

**Arguments**

*EdgeLevel* describes whether the interrupt is edge triggered (Edge) or level triggered (Level). 
The field *DescriptorName*.\_HE is automatically created to refer to this portion of the resource descriptor, where '1' is Edge and '0' is Level.

*ActiveLevel* describes whether the interrupt is active-high (ActiveHigh) or active-low (ActiveLow). 
The field *DescriptorName*.\_LL is automatically created to refer to this portion of the resource descriptor, where '1' is ActiveLow and '0' is ActiveHigh.

*Shared* describes whether the interrupt can be shared with other devices
(Shared) or not (Exclusive), and whether it is capable of waking the
system from a low-power idle or system sleep state (SharedAndWake or
ExclusiveAndWake). The field *DescriptorName*.\_SHR is automatically
created to refer to this portion of the resource descriptor, where '1'
is Shared and '0' is Exclusive. If nothing is specified, then Exclusive
is assumed.

*DescriptorName* is an optional argument that specifies a name for an
integer constant that will be created in the current scope that contains
the offset of this resource descriptor within the current resource
template buffer. The predefined descriptor field names may be appended
to this name to access individual fields within the descriptor via the
Buffer Field operators.

*InterruptList* is a comma-delimited list of integers in the range 0
through 15, at least one value is required. There may be no duplicates
in the list.

**Description**

The IO macro evaluates to a buffer that contains an IO resource descriptor. 
The format of the IO descriptor can be found in :numref:`io-port-descriptor`. 
This macro is designed to be used inside of a :ref:`resourcetemplate-resource-to-buffer-conversion-macro`.


.. _irqnoflags-interrupt-resource-descriptor-macro:

IRQNoFlags (Interrupt Resource Descriptor Macro)
#################################################

**Syntax**::

  IRQNoFlags ( DescriptorName ) { InterruptList } => Buffer

**Arguments**

*DescriptorName* is an optional argument that specifies a name for an
integer constant that will be created in the current scope that contains
the offset of this resource descriptor within the current resource
template buffer.

*InterruptList* is a comma-delimited list of integers in the range 0
through 15, at least one value is required. There may be no duplicates
in the list Description

The IRQNoFlags macro evaluates to a buffer that contains an active-high, edge-triggered IRQ resource descriptor. 
The format of the IRQ descriptor can be found in :numref:`irq-descriptor`. 
This macro is designed to be used inside of a :ref:`resourcetemplate-resource-to-buffer-conversion-macro`.


.. _land-logical-and:

LAnd (Logical And)
###################

**Syntax**::

  LAnd ( Source1, Source2 )  => Boolean

*Source1* && *Source2* => Boolean

**Arguments**

*Source1* and *Source2* are evaluated as integers.

**Description**

If both values are non-zero, True is returned: otherwise, False is
returned.


.. _lequal-logical-equal:

LEqual (Logical Equal)
#######################

**Syntax**::

  LEqual (Source1, Source2) => Boolean

*Source1* == *Source2* => Boolean

**Arguments**

*Source1* and *Source2* must each evaluate to an integer, a string, or a
buffer. The data type of Source1 dictates the required type of Source2.
Source2 is implicitly converted if necessary to match the type of
Source1.

**Description**

If the values are equal, True is returned; otherwise, False is returned.
For integers, a numeric compare is performed. For strings and buffers,
True is returned only if both lengths are the same and the result of a
byte-wise compare indicates exact equality.


.. _lgreater-logical-greater:

LGreater (Logical Greater)
###########################

**Syntax**::

  LGreater (Source1, Source2) => Boolean

*Source1* > *Source2* => Boolean

**Arguments**

*Source1* and *Source2* must each evaluate to an integer, a string, or a
buffer. The data type of Source1 dictates the required type of Source2.
Source2 is implicitly converted if necessary to match the type of
Source1.

**Description**

If Source1 is greater than Source2, True is returned; otherwise, False
is returned. For integers, a numeric comparison is performed. For
strings and buffers, a lexicographic comparison is performed. True is
returned if a byte-wise (unsigned) compare discovers at least one byte
in Source1 that is numerically greater than the corresponding byte in
Source2. False is returned if at least one byte in Source1 is
numerically less than the corresponding byte in Source2. In the case of
byte-wise equality, True is returned if the length of Source1 is greater
than Source2, False is returned if the length of Source1 is less than or
equal to Source2.


.. _lgreaterequal-logical-greater-than-or-equal:

LGreaterEqual (Logical Greater Than Or Equal)
###############################################

**Syntax**::

  LGreaterEqual (Source1, Source2) => Boolean

*Source1* >= *Source2* => Boolean

**Arguments**

*Source1* and *Source2* must each evaluate to an integer, a string, or a
buffer. The data type of Source1 dictates the required type of Source2.
Source2 is implicitly converted if necessary to match the type of
Source1.

**Description**

If Source1 is greater than or equal to Source2, True is returned;
otherwise, False is returned. Equivalent to LNot(LLess()). See the
description of the LLess operator.


.. _lless-logical-less:

LLess (Logical Less)
#####################

**Syntax**::

  LLess (Source1, Source2) => Boolean
  Source1 < source2 => Boolean

**Arguments**

*Source1* and *Source2* must each evaluate to an integer, a string, or a
buffer. The data type of Source1 dictates the required type of Source2.
Source2 is implicitly converted if necessary to match the type of
Source1.

**Description**

If Source1 is less than Source2, True is returned; otherwise, False is
returned. For integers, a numeric comparison is performed. For strings
and buffers, a lexicographic comparison is performed. True is returned
if a byte-wise (unsigned) compare discovers at least one byte in Source1
that is numerically less than the corresponding byte in Source2. False
is returned if at least one byte in Source1 is numerically greater than
the corresponding byte in Source2. In the case of byte-wise equality,
True is returned if the length of Source1 is less than Source2, False is
returned if the length of Source1 is greater than or equal to Source2.


.. _llessequal-logical-less-than-or-equal:

LLessEqual (Logical Less Than Or Equal)
########################################

**Syntax**::

  LLessEqual (Source1, Source2) => Boolean
  Source1 <= source2 => Boolean

**Arguments**

*Source1* and *Source2* must each evaluate to an integer, a string, or a
buffer. The data type of Source1 dictates the required type of Source2.
Source2 is implicitly converted if necessary to match the type of
Source1.

**Description**

If Source1 is less than or equal to Source2, True is returned; otherwise
False is returned. Equivalent to LNot(LGreater()). See the description
of the LGreater operator.


.. _lnot-logical-not:

LNot (Logical Not)
###################

**Syntax**::

  LNot (Source) => Boolean

! *Source* => Boolean

**Arguments**

*Source* is evaluated as an integer.

**Description**

If the value is zero True is returned; otherwise, False is returned.


.. _lnotequal-logical-not-equal:

LNotEqual (Logical Not Equal)
##############################

**Syntax**::

  LNotEqual ( Source1, Source2 )  => Boolean
  Source1 != Source2 => Boolean

**Arguments**

Source1 and Source2 must each evaluate to an integer, a string, or a
buffer. The data type of Source1 dictates the required type of Source2.
Source2 is implicitly converted if necessary to match the type of
Source1.

**Description**

If Source1 is not equal to Source2, True is returned; otherwise False is
returned. Equivalent to LNot(LEqual()).See the description of the LEqual
operator.
 
 
.. _load-load-definition-block:

Load (Load Definition Block)
#############################

**Syntax**::

  Load (Object, DDBHandle)

**Arguments**

The Object parameter can refer to one of the following object types:

#. An operation region field
#. An operation region directly
#. An ASL Buffer object

If the object is an operation region, the operation region must be in
SystemMemory space. The Definition Block should contain an ACPI
DESCRIPTION_HEADER of type SSDT.

The Definition Block must be totally contained within the supplied
operation region, operation region field, or Buffer object. OSPM reads
this table into memory, the checksum is verified, and then it is loaded
into the ACPI namespace.

**Description**

Performs a run-time load of a Definition Block. Any table loaded via an
operation region must be in memory marked as AddressRangeReserved or
AddressRangeNVS. The OS can also check the OEM Table ID and Revision ID
against a database for a newer revision Definition Block of the same OEM
Table ID and load it instead.

The default namespace location to load the Definition Block is relative
to the root of the namespace. The new Definition Block can override this
by specifying absolute names or by adjusting the namespace location
using the Scope operator.

Loading a Definition Block is a synchronous operation. Upon completion
of the operation, the Definition Block has been loaded. The control
methods defined in the Definition Block are not executed during load
time.


.. _loadtable-load-definition-block-from-xsdt:

LoadTable (Load Definition Block From XSDT)
############################################

**Syntax**::

  LoadTable ( SignatureString, OEMIDString, OEMTableIDString,
  RootPathString, ParameterPathString, ParameterData )  => DDBHandle

**Arguments**

The XSDT is searched for a table where the Signature field matches
SignatureString, the OEM ID field matches OEMIDString, and the OEM Table
ID matches OEMTableIDString. All comparisons are case sensitive. If the
SignatureString is greater than four characters, the OEMIDString is
greater than six characters, or the OEMTableID is greater than eight
characters, a run-time error is generated. The OS can also check the OEM
Table ID and Revision ID against a database for a newer revision
Definition Block of the same OEM Table ID and load it instead.

The RootPathString specifies the root of the Definition Block. It is
evaluated using normal scoping rules, assuming that the scope of the
LoadTable instruction is the current scope. The new Definition Block can
override this by specifying absolute names or by adjusting the namespace
location using the Scope operator. If RootPathString is not specified,
"\" is assumed

If ParameterPathString and ParameterData are specified, the data object
specified by ParameterData is stored into the object specified by
ParameterPathString after the table has been added into the namespace.
If the first character of ParameterPathString is a backslash ('\') or
caret ('^') character, then the path of the object is
ParameterPathString. Otherwise, it is
RootPathString.ParameterPathString. If the specified object does not
exist, a run-time error is generated.

The handle of the loaded table is returned. If no table matches the
specified signature, then 0 is returned.

**Description**

Performs a run-time load of a Definition Block from the XSDT. Any table
referenced by LoadTable must be in memory marked by AddressRangeReserved
or AddressRangeNVS.

*Note:  OSPM loads the DSDT and all SSDTs during initialization. As such,
Definition Blocks to be conditionally loaded via LoadTable must
contain signatures other than "SSDT"*.

Loading a Definition Block is a synchronous operation. Upon completion
of the operation, the Definition Block has been loaded. The control
methods defined in the Definition Block are not executed during load
time.

**Example**::

   Store (LoadTable ("OEM1", "MYOEM", "TABLE1", "\\_SB.PCI0","MYD", Package () {0,"\\_SB.PCI0"}), Local0)

This operation would search through the RSDT or XSDT for a table with
the signature "OEM1," the OEM ID of "MYOEM," and the table ID of
"TABLE1." If not found, it would store Zero in Local0. Otherwise, it
will store a package containing 0 and "\\_SB.PCI0" into the variable at
\\_SB.PCI0.MYD.


.. _localx-method-local-data-objects:

Localx (Method Local Data Objects)
###################################

**Syntax**::

  Local0 | Local1 | Local2 | Local3 | Local4 | Local5 | Local6 | Local7

**Description**

Up to 8 local objects can be referenced in a control method. On entry to
a control method, these objects are uninitialized and cannot be used
until some value or reference is stored into the object. Once
initialized, these objects are preserved in the scope of execution for
that control method.


.. _lor-logical-or:

LOr (Logical Or)
#################

**Syntax**::

  LOr ( Source1, Source2 ) => Boolean
  Source1 || Source2 => Boolean

**Arguments**

*Source1* and *Source2* are evaluated as integers.

**Description**

If either value is non-zero, True is returned; otherwise, False is
returned.


.. _match-find-object-match:

Match (Find Object Match)
##########################

**Syntax**::

  Match ( SearchPackage, Op1, MatchObject1, Op2, MatchObject2, StartIndex ) => Ones \| Integer

**Arguments**

*SearchPackage* is evaluated to a package object and is treated as a
one-dimension array. Each package element must evaluate to either an
integer, a string, or a buffer. Uninitialized package elements and
elements that do not evaluate to integers, strings, or buffers are
ignored. Op1 and Op2 are match operators. MatchObject1 and MatchObject2
are the objects to be matched and must each evaluate to either an
integer, a string, or a buffer. StartIndex is the starting index within
the SearchPackage.

**Description**

A comparison is performed for each element of the package, starting with
the index value indicated by StartIndex (0 is the first element). If the
element of SearchPackage being compared against is called P[i], then the
comparison is::

   If (P[i] Op1 MatchObject1) and (P[i] Op2 MatchObject2) then Match => i is returned.

If the comparison succeeds, the index of the element that succeeded is
returned; otherwise, the constant object Ones is returned. The data type
of the MatchObject dictates the required type of the package element. If
necessary, the package element is implicitly converted to match the type
of the MatchObject. If the implicit conversion fails for any reason, the
package element is ignored (no match.)

Op1 and Op2 have the values and meanings listed in the following table.

.. list-table:: **Match Term Operator Meanings**
   :name: match-term-operator-meanings
   :widths: 70 15 15

   *
     - **Operator**
     - **Encoding**
     - **Macro**
   *
     - TRUE - A don't care, always returns TRUE
     - 0
     - MTR
   *
     - EQ - Returns TRUE if P[i] == MatchObject
     - 1
     - MEQ
   *
     - LE - Returns TRUE if P[i] <= MatchObject
     - 2
     - MLE
   *
     - LT - Returns TRUE if P[i] < MatchObject
     - 3
     - MLT
   *
     - GE - Returns TRUE if P[i] >= MatchObject
     - 4
     - MGE
   *
     - GT - Returns TRUE if P[i] > MatchObject
     - 5
     - MGT


**Example**

Following are some example uses of Match::

   Name (P1,
   Package () {1981, 1983, 1985, 1987, 1989, 1990, 1991, 1993, 1995, 1997, 1999, 2001}
   )

   // match 1993 == P1[i]
   Match (P1, MEQ, 1993, MTR, 0, 0) // -> 7, since P1[7] == 1993

   // match 1984 == P1[i]
   Match (P1, MEQ, 1984, MTR, 0, 0) // -> ONES (not found)

   // match P1[i] > 1984 and P1[i] <= 2000
   Match (P1, MGT, 1984, MLE, 2000, 0) // -> 2, since P1[2]>1984 and P1[2]<=2000

   // match P1[i] > 1984 and P1[i] <= 2000, starting with 3rd element
   Match (P1, MGT, 1984, MLE, 2000, 3) // -> 3, first match at or past Start


.. _memory24-memory-resource-descriptor-macro:

Memory24 (Memory Resource Descriptor Macro)
############################################

**Syntax**::

  Memory24 (ReadAndWrite, AddressMinimu, AddressMaximum, AddressAlignment, RangeLength, DescriptorName)

**Arguments**

*ReadAndWrite* specifies whether or not the memory region is read-only
(ReadOnly) or read/write (ReadWrite). If nothing is specified, then
ReadWrite is assumed. The 1-bit field DescriptorName._RW is
automatically created to refer to this portion of the resource
descriptor, where '1' is ReadWrite and '0' is ReadOnly.

*AddressMinimum* evaluates to a 16-bit integer that specifies bits [8:23]
of the lowest possible base address of the memory range. All other bits
are assumed to be zero. The value must be an even multiple of
AddressAlignment. The 16-bit field DescriptorName._MIN is automatically
created to refer to this portion of the resource descriptor.

*AddressMaximum* evaluates to a 16-bit integer that specifies bits [8:23]
of the highest possible base address of the memory range. All other bits
are assumed to be zero. The value must be an even multiple of
AddressAlignment. The 16-bit field DescriptorName._MAX is automatically
created to refer to this portion of the resource descriptor.

*AddressAlignment* evaluates to a 16-bit integer that specifies bits
[0:15] of the required alignment for the memory range. All other bits
are assumed to be zero. The address selected must be an even multiple of
this value. The 16-bit field DescriptorName. \_ALN is automatically
created to refer to this portion of the resource descriptor.

*RangeLength* evaluates to a 16-bit integer that specifies the total
number of bytes decoded in the memory range. The 16-bit field
DescriptorName. \_LEN is automatically created to refer to this portion
of the resource descriptor. The range length provides the length of the
memory range in 256 byte blocks.

*DescriptorName* is an optional argument that specifies a name for an
integer constant that will be created in the current scope that contains
the offset of this resource descriptor within the current resource
template buffer. The predefined descriptor field names may be appended
to this name to access individual fields within the descriptor via the
Buffer Field operators.

**Description**

The Memory24 macro evaluates to a buffer that contains an 24-bit memory descriptor. 
The format of this descriptor can be found in :numref:`24-bit-memory-range-descriptor-definition`. 
This macro is designed to be used inside of a :ref:`resourcetemplate-resource-to-buffer-conversion-macro`.

.. Note:: The use of Memory24 is deprecated and should not be used in new designs*.


.. _memory32-memory-resource-descriptor-macro:

Memory32 (Memory Resource Descriptor Macro)
############################################

**Syntax**::

  Memory32 (ReadAndWrite, AddressMinimum, AddressMaximum, AddressAlignment, RangeLength, DescriptorName)

**Arguments**

*ReadAndWrite* specifies whether or not the memory region is read-only
(ReadOnly) or read/write (ReadWrite). If nothing is specified, then
ReadWrite is assumed. The 1-bit field DescriptorName._RW is
automatically created to refer to this portion of the resource
descriptor, where '1' is ReadWrite and '0' is ReadOnly.

*AddressMinimum* evaluates to a 32-bit integer that specifies the lowest
possible base address of the memory range. The value must be an even
multiple of AddressAlignment. The 32-bit field DescriptorName._MIN is
automatically created to refer to this portion of the resource
descriptor.

*AddressMaximum* evaluates to a 32-bit integer that specifies the highest
possible base address of the memory range. The value must be an even
multiple of AddressAlignment. The 32-bit field DescriptorName._MAX is
automatically created to refer to this portion of the resource
descriptor.

*AddressAlignment* evaluates to a 32-bit integer that specifies the
required alignment for the memory range. The address selected must be an
even multiple of this value. The 32-bit field DescriptorName. \_ALN is
automatically created to refer to this portion of the resource
descriptor.

*RangeLength* evaluates to a 32-bit integer that specifies the total
number of bytes decoded in the memory range. The 32-bit field
DescriptorName. \_LEN is automatically created to refer to this portion
of the resource descriptor. The range length provides the length of the
memory range in 1 byte blocks.

*DescriptorName* is an optional argument that specifies a name for an
integer constant that will be created in the current scope that contains
the offset of this resource descriptor within the current resource
template buffer. The predefined descriptor field names may be appended
to this name to access individual fields within the descriptor via the
Buffer Field operators.

**Description**

The Memory32 macro evaluates to a buffer that contains a 32-bit memory descriptor, 
which describes a memory range with a minimum, a maximum and an alignment. 
The format of this descriptor can be found in :numref:`32-bit-memory-range-descriptor`. 
This macro is designed to be used inside of a :ref:`resourcetemplate-resource-to-buffer-conversion-macro`.


.. _memory32fixed-memory-resource-descriptor-macro:

Memory32Fixed (Memory Resource Descriptor Macro)
#################################################

**Syntax**::

  Memory32Fixed (ReadAndWrite, AddressBase, RangeLength, DescriptorName)

**Arguments**

*ReadAndWrite* specifies whether or not the memory region is read-only
(ReadOnly) or read/write (ReadWrite). If nothing is specified, then
ReadWrite is assumed. The 1-bit field DescriptorName._RW is
automatically created to refer to this portion of the resource
descriptor, where '1' is ReadWrite and '0' is ReadOnly.

*AddressBase* evaluates to a 32-bit integer that specifies the base
address of the memory range. The 32-bit field DescriptorName. \_BAS is
automatically created to refer to this portion of the resource
descriptor.

*RangeLength* evaluates to a 32-bit integer that specifies the total
number of bytes decoded in the memory range. The 32-bit field
DescriptorName. \_LEN is automatically created to refer to this portion
of the resource descriptor.

*DescriptorName* is an optional argument that specifies a name for an
integer constant that will be created in the current scope that contains
the offset of this resource descriptor within the current resource
template buffer. The predefined descriptor field names may be appended
to this name to access individual fields within the descriptor via the
Buffer Field operators.

**Description**

The Memory32Fixed macro evaluates to a buffer that contains a 32-bit memory descriptor, which describes a fixed range of memory addresses. 
The format of this memory descriptor can be found in :numref:`32-bit-fixed-memory-range-descriptor`. 
This macro is designed to be used inside of a :ref:`resourcetemplate-resource-to-buffer-conversion-macro`.


.. _method-declare-control-method:

Method (Declare Control Method)
#################################

**Syntax**::

  Method ( MethodName, NumArgs, SerializeRule, SyncLevel, ReturnType, ParameterTypes ) {TermList}

**Arguments**

*MethodName* is evaluated as a Namestring data type.

*NumArgs* is optional and is the required number of arguments to be passed
to the method, evaluated as an Integer data type. If not specified, the
default value is zero arguments. Up to 7 arguments may be passed to a
method. These arguments may be referenced from within the method as Arg0
through Arg6.

*SerializeRule* is optional and is a flag that defines whether the method
is serialized or not and is one of the following: Serialized or
NotSerialized. A method that is serialized cannot be reentered by
additional threads. If not specified, the default is NotSerialized.

*SyncLevel* is optional and specifies the synchronization level for the
method (0 - 15). If not specified, the default sync level is zero.

*ReturnType* is optional and specifies the type(s) of the object(s)
returned by the method. If the method does not return an object, then
nothing is specified or UnknownObj is specified. To specify a single
return type, simply use the ObjectTypeKeyword (e.g. IntObj, PkgObj,
etc.). To specify multiple possible return types, enclose the
comma-separated ObjectTypeKeywords with braces. For example: {IntObj,
BuffObj}.

*ParameterTypes* is optional and specifies the type of the method
parameters. It is a comma-separated, variable-length list of the
expected object type or types for each of the method parameters,
enclosed in braces. For each parameter, the parameter type consists of
either an ObjectTypeKeyword or a comma-separated sub-list of
ObjectTypeKeywords enclosed in braces. If ParameterTypes is specified,
the number of parameters must match NumArgs.

*TermList* is a variable-length list of executable ASL statements
representing the body of the control method.

**Description**

Creates a new control method of name MethodName. This is a named package
containing a series of object references that collectively represent a
control method, which is a procedure that can be invoked to perform
computation. Method opens a name scope.

System software executes a control method by referencing the objects in
the package in order. For more information on method execution, see :numref:`control-method-execution`

The current namespace location used during name creation is adjusted to
be the current location on the namespace tree. Any names created within
this scope are "below" the name of this package. The current namespace
location is assigned to the method package, and all namespace references
that occur during control method execution for this package are relative
to that location.

If a method is declared as Serialized, an implicit mutex associated with
the method object is acquired at the specified SyncLevel. If no
SyncLevel is specified, SyncLevel 0 is assumed. The serialize rule can
be used to prevent reentering of a method. This is especially useful if
the method creates namespace objects. Without the serialize rule, the
reentering of a method will fail when it attempts to create the same
namespace object.

There are eight local variables automatically available for each method,
referenced as Local0 through Local7. These locals may be used to store
any type of ASL object.

Also notice that all namespace objects created by a method have
temporary lifetime. When method execution exits, the created objects
will be destroyed.

**Examples**

The following block of ASL sample code shows a use of Method for
defining a control method that turns on a power resource. ::

   Method (_ON) {
      Store (One, GIO.IDEP) // assert power
      Sleep (10) // wait 10ms
      Store (One, GIO.IDER) // de-assert reset#
      Stall (10) // wait 10us
      Store (Zero, GIO.IDEI) // de-assert isolation
   }

This method is an implementation of \_SRS (Set Resources). It shows the
use of a method argument and two method locals::

   Method (_SRS, 1, NotSerialized)
   {
      CreateWordField (Arg0, One, IRQW)
      Store (\_SB.PCI0.PID1.IENA, Local1)
      Or (IRQW, Local1, Local1)
      Store (Local1, \\_SB.PCI0.PID1.IENA)
      FindSetRightBit (IRQW, Local0)
      If (Local0)
      {
         Decrement (Local0)
         Store (Local0, \\_SB.PCI0.PID1.IN01)
      }
   }

 
.. _mid-extract-portion-of-buffer-or-string:

Mid (Extract Portion of Buffer or String)
##########################################

**Syntax**::

  Mid ( Source, Index, Length, Result ) => Buffer or String

**Arguments**

*Source* is evaluated as either a Buffer or String. Index and Length are
evaluated as Integers.

**Description**

If Source is a buffer, then Length bytes, starting with the Indexth byte
(zero-based) are optionally copied into Result. If Index is greater than
or equal to the length of the buffer, then the result is an empty
buffer. Otherwise, if Index + Length is greater than or equal to the
length of the buffer, then only bytes up to and including the last byte
are included in the result.

If Source is a string, then Length characters, starting with the Indexth
character (zero-based) are optionally copied into Result. If Index is
greater than or equal to the length of the buffer, then the result is an
empty string. Otherwise, if Index + Length is greater than or equal to
the length of the string, then only bytes up to an including the last
character are included in the result.


.. _mod-integer-modulo:

Mod (Integer Modulo)
#####################

**Syntax**::

  Mod ( Dividend, Divisor, Result ) => Integer
  Result = Dividend % Divisor => Integer
  Result %= Divisor => Integer

**Arguments**

*Dividend* and *Divisor* are evaluated as Integers.

**Description**

The Dividend is divided by Divisor, and then the resulting remainder is
optionally stored into Result. If Divisor evaluates to zero, a fatal
exception is generated.


.. _multiply-integer-multiply:

Multiply (Integer Multiply)
############################

**Syntax**::

  Multiply ( Multiplicand, Multiplier, Result ) => Integer
  Result = Multiplicand \ Multiplier => Integer
  Result \= Multiplier => Integer

**Arguments**

*Multiplicand* and *Multiplier* are evaluated as Integers.

**Description**

The Multiplicand is multiplied by Multiplier and the result is
optionally stored into Result. Overflow conditions are ignored and
results are undefined.


.. _mutex-declare-synchronizationmutex-object:

Mutex (Declare Synchronization/Mutex Object)
#############################################

**Syntax**::

  Mutex ( MutexName, SyncLevel )

**Arguments**

The MutexName is evaluated as a Namestring data type.

The SyncLevel is optional and specifies the logical nesting level of the
Mutex synchronization object. The current sync level is maintained
internally for a thread, and represents the greatest SyncLevel among
mutex objects that are currently acquired by the thread. The SyncLevel
of a thread, before acquiring any mutexes, is zero. The SyncLevel of the
Global Lock (\_GL) is zero. If not specified, the default sync level
value is zero.

**Description**

Creates a data mutex synchronization object named MutexName, with a
synchronization level from 0 to 15 as specified by the Integer
SyncLevel.

A mutex synchronization object provides a control method with a
mechanism for waiting for certain events. To prevent deadlocks, wherever
more than one synchronization object must be owned, the synchronization
objects must always be released in the order opposite the order in which
they were acquired.

The SyncLevel parameter declares the logical nesting level of the
synchronization object. The current sync level is maintained internally
for a thread, and represents the greatest SyncLevel among mutex objects
that are currently acquired by the thread. The SyncLevel of a thread
before acquiring any mutexes is zero. The SyncLevel of the Global Lock
(\_GL) is zero.

All Acquire terms must refer to a synchronization object with a
SyncLevel that is equal or greater than the current level, and all
Release terms must refer to a synchronization object with a SyncLevel
that is equal to the current level.

Mutex synchronization provides the means for mutually exclusive
ownership. Ownership is acquired using an Acquire term and is released
using a Release term. Ownership of a Mutex must be relinquished before
completion of any invocation. For example, the top-level control method
cannot exit while still holding ownership of a Mutex. Acquiring
ownership of a Mutex can be nested (can be acquired multiple times by
the same thread).


.. _name-declare-named-object:

Name (Declare Named Object)
############################

**Syntax**::

  Name ( ObjectName, Object )

**Arguments**

Creates a new object named ObjectName. Attaches Object to ObjectName
in the Global ACPI namespace.

**Description**

Creates ObjectName in the namespace, which references the Object.

**Example**

The following example creates the name PTTX in the root of the namespace
that references a package. ::

   Name (\PTTX,                     // Port to Port Translate Table
      Package () {Package () {0x43, 0x59}, Package) {0x90, 0xFF}}
   )

The following example creates the name CNT in the root of the namespace
that references an integer data object with the value 5::

   Name (\CNT, 5)


.. _nand-integer-bitwise-nand:

NAnd (Integer Bitwise Nand)
############################

**Syntax**::

  NAnd  (Source1, Source2, Result) => Integer

**Arguments**

*Source1* and *Source2* are evaluated as Integers.

**Description**

A bitwise NAND is performed and the result is optionally stored in Result.


.. _noop-code-no-operation:

NoOp Code (No Operation)
#########################

**Syntax**::

  NoOp

**Description**

This operation has no effect.


.. _nor-integer-bitwise-nor:

NOr (Integer Bitwise Nor)
##########################

**Syntax**::

  NOr (Source1, Source2, Result) => Integer

**Arguments**

*Source1* and *Source2* are evaluated as Integers.

**Description**

A bitwise NOR is performed and the result is optionally stored in Result.


.. _not-integer-bitwise-not:

Not (Integer Bitwise Not)
##########################

**Syntax**::

  Not (Source, Result) => Integer

*Result* = ~ *Source* => Integer

**Arguments**

*Source* is evaluated as an integer data type.

**Description**

A bitwise NOT is performed and the result is optionally stored in
Result.


.. _notify-notify-object-of-event:

Notify (Notify Object of Event)
################################

**Syntax**::

  Notify (Object, NotificationValue)

**Arguments**

Notifies the OS that the NotificationValue for the Object has occurred.
Object must be a reference to a device, processor, or thermal zone
object.

**Description**

Object type determines the notification values. For example, the
notification values for a thermal zone object are different from the
notification values used for a device object. Undefined notification
values are treated as reserved and are ignored by the OS.

For lists of defined Notification values, see :numref:`device-object-notifications`


.. _offset-change-current-field-unit-offset:

Offset (Change Current Field Unit Offset)
##########################################

**Syntax**::

  Offset (ByteOffset)

**Arguments**

ByteOffset is the new offset (in bytes) for the next FieldUnit within a
FieldList.

**Description**

The Offset operator is used within a FieldList to specify the byteOffset
of the next defined field within its parent operation region. This can
be used instead of defining the bit lengths that need to be skipped. All
offsets are defined starting from zero, based at the starting address of
the parent region.


.. _objecttype-get-object-type:

ObjectType (Get Object Type)
#############################

**Syntax**::

  ObjectType (Object) => Integer

**Arguments**

*Object* is any valid object.

**Description**

The execution result of this operation is an integer that has the
numeric value of the object type for Object.

The object type codes are listed in the following table. Note that if this
operation is performed on an object reference such as one produced by
the Alias, Index, or RefOf statements, the object type of the base
object is returned. For typeless objects such as predefined scope names
(in other words, \\_SB, \\_GPE, etc.), the type value 0 (Uninitialized)
is returned.

.. list-table:: **TValues Returned By the ObjectType Operator**
   :name: tvalues-returned-by-the-objecttype-operator
   :widths: 10 40

   *
     - **Value**
     - **Object**
   *
     - 0
     - Uninitialized
   *
     - 1
     - Integer
   *
     - 2
     - String
   *
     - 3
     - Buffer
   *
     - 4
     - Package
   *
     - 5
     - Field Unit
   *
     - 6
     - Device
   *
     - 7
     - Event
   *
     - 8
     - Method
   *
     - 9
     - Mutex
   *
     - 10
     - Operation Region
   *
     - 11
     - Power Resource
   *
     - 12
     - Processor
   *
     - 13
     - Thermal Zone
   *
     - 14
     - Buffer Field
   *
     - 15
     - DDB Handle
   *
     - 16
     - Debug Object
   *
     - >16
     - *Reserved*


.. _one-constant-one-integer:

One (Constant One Integer)
###########################

**Syntax**::

  One => Integer

**Description**

The One operator returns an Integer with the value 1. Writes to this
object are not allowed. The use of this operator can reduce AML code
size, since it is represented by a one-byte AML opcode.


.. _ones-constant-ones-integer:

Ones (Constant Ones Integer)
#############################

**Syntax**::

  Ones => Integer

**Description**

The Ones operator returns an Integer with all bits set to 1. Writes to
this object are not allowed. The use of this operator can reduce AML
code size, since it is represented by a one-byte AML opcode.

*Note: The actual value of the integer returned by the Ones operator depends
on the integer width of the DSDT. If the revision of the DSDT is 1 or
less, the integer width is 32 bits and Ones returns 0xFFFFFFFF. If
the revision of the DSDT is 2 or greater, the integer width is 64
bits and Ones returns 0xFFFFFFFFFFFFFFFF. This difference must be
considered when performing comparisons against the Ones Integer.*


.. _operationregion-declare-operation-region:

OperationRegion (Declare Operation Region)
############################################

**Syntax**::

  OperationRegion (RegionName, RegionSpace, Offset, Length)

**Arguments**

Declares an operation region named RegionName. Offset is the offset
within the selected RegionSpace at which the region starts
(byte-granular), and Length is the length of the region in bytes.

**Description**

An Operation Region is a type of data object where read or write
operations to the data object are performed in some hardware space. For
example, the Definition Block can define an Operation Region within a
bus, or system I/O space. Any reads or writes to the named object will
result in accesses to the I/O space.

Operation regions are regions in some space that contain hardware
registers for exclusive use by ACPI control methods. In general, no
hardware register (at least byte-granular) within the operation region
accessed by an ACPI control method can be shared with any accesses from
any other source, with the exception of using the Global Lock to share a
region with the firmware. The entire Operation Region can be allocated
for exclusive use to the ACPI subsystem in the host OS.

Operation Regions that are defined within the scope of a method are the
exception to this rule. These Operation Regions are known as "Dynamic"
since the OS has no idea that they exist or what registers they use
until the control method is executed. Using a Dynamic SystemIO or
SystemMemory Operation Region is not recommended since the OS cannot
guarantee exclusive access. All other types of Operation Regions may be
Dynamic.

Operation Regions define the overall base address and length of a
hardware region, but they cannot be accessed directly by AML code. A
Field object containing one or more FieldUnits is used to overlay the
Operation Region in order to access individual areas of the Region. An
individual FieldUnit within an Operation Region may be as small as one
bit, or as large as the length of the entire Region. FieldUnit values
are normalized (shifted and masked to the proper length.) The data type
of a FieldUnit can be either a Buffer or an Integer, depending on the
bit length of the FieldUnit. If the FieldUnit is smaller than or equal
to the size of an Integer (in bits), it will be treated as an Integer.
If the FieldUnit is larger than the size of an Integer, it will be
treated as a Buffer. The size of an Integer is indicated by the DSDT
header's Revision field. A revision less than 2 indicates that the size
of an Integer is 32 bits. A value greater than or equal to 2 signifies
that the size of an Integer is 64 bits. For more information about data
types and FieldUnit type conversion rules, see :numref:`data-type-conversion-rules` .

An Operation Region object implicitly supports Mutex synchronization.
Updates to the object, or a Field data object for the region, will
automatically synchronize on the Operation Region object; however, a
control method may also explicitly synchronize to a region to prevent
other accesses to the region (from other control methods). Notice that
according to the control method execution model, control method
execution is non-preemptive. Because of this, explicit synchronization
to an Operation Region needs to be done only in cases where a control
method blocks or yields execution and where the type of register usage
requires such synchronization.

The predefined Operation Region types specified in ACPI are shown in :numref:`operation-region-address-space-identifiers`

**Example**

The following example ASL code shows the use of OperationRegion combined
with Field to describe IDE 0 and 1 controlled through general I/O space,
using one FET::

   OperationRegion (GIO, SystemIO, 0x125, 0x1)
   Field (GIO, ByteAcc, NoLock, Preserve) {
      IDEI, 1,                // IDEISO_EN - isolation buffer
      IDEP, 1,                // IDE_PWR_EN - power
      IDER, 1                 // IDERST#_EN - reset#
   }


.. _or-integer-bitwise-or:

Or (Integer Bitwise Or)
########################

**Syntax**::

  Or (Source1, Source2, Result) => Integer

*Result* = *Source1* \| *Source2* => Integer

*Result* \|= *Source1* => Integer

**Arguments**

*Source1* and *Source2* are evaluated as Integers.

**Description**

A bitwise OR is performed and the result is optionally stored in Result.


.. _package-declare-package-object:

Package (Declare Package Object)
#################################

**Syntax**::

  Package (NumElements) {PackageList} => Package

**Arguments**

*NumElements* is evaluated as an Integer. PackageList is an initializer
list of objects.

**Description**

Declares an unnamed aggregation of named data items, constants, and/or
references to non-data namespace objects. The size of the package is
*NumElements* . The *PackageList* contains the data items, constants,
and/or object references used to initialize the package.

If *NumElements* is absent, it is automatically set by the ASL compiler
to match the number of elements in the PackageList. If *NumElements* is
present and greater than the number of elements in the *PackageList* ,
the default entry of type Uninitialized (see ObjectType) is used to
initialize the package elements beyond those initialized from the
*PackageList* .

There are three types of package elements allowed in the PackageList:
ConstantData Objects(Integers, Strings, Buffers, and Packages), named
references that resolve to Data Objects (Integers, Strings, Buffers, and
Packages), and named references to objects other than Data Objects.

These constant terms are resolved at ASL compile time:

-  Integer Constant
-  String Constant
-  Buffer Constant
-  Package Constant

These Named References to Data Objects are resolved to actual data by
the AML Interpreter at runtime:

-  Integer reference
-  String reference
-  Buffer reference
-  Buffer Field reference
-  Field Unit reference
-  Package reference

These Named References to non-Data Objects cannot be resolved to values.
They are instead returned in the package as references:

-  Device reference
-  Event reference
-  Method reference
-  Mutex reference
-  Operation Region reference
-  Power Resource reference
-  Processor reference
-  Thermal Zone reference

.. Note:: For Package elements of type Package (defining a subpackage),
   individual elements of the subpackage are resolved according to the
   rules above, both compile-time and runtime.*

Evaluating an uninitialized element will yield a runtime error, but
elements can be assigned values at runtime to define them (via the Index
operator). It is a compile time error for *NumElements* to be less than
the number of elements defined in the *PackageList* .

The ASL compiler can emit two different AML opcodes for a Package
declaration, either *PackageOp* or *VarPackageOp* . For small,
fixed-length packages, the *PackageOp* is used and this opcode is
compatible with ACPI 1.0. A *VarPackageOp* will be emitted if any of the
following conditions are true:

-  The *NumElements* argument is a TermArg that can only be resolved at
   runtime.
-  At compile time, *NumElements* resolves to a constant that is larger
   than 255.
-  The *PackageList* contains more than 255 initializer elements.

**Example**::

   Name (INT1, 0x1234)
   Processor (CPU0, 0, 0x1010, 6) {}
   PowerResource (PWR1, 0, 0) {}

   Name (PKG1, Package () {
      0x3400,              // Integer Constant, resolved at compile time
      "Processor "         // String Constant, resolved at compile time
      \INT1                // Integer Reference, resolved to value at
                           // runtime
      \CPU0                // Object Reference, returned as a reference
                           // object
      Package () {         // Package Constant. Elements are resolved at
                           // both compile time and runtime
         0x4321,           // Integer Constant, resolved at compile time
         \INT1,            // Integer Reference, resolved to value at
                           // runtime
         \PWR1
      })

The runtime values of the parent package and subpackages are::

   Package [Contains 0x05 Elements] {
      (00) Integer 0x0000000000003400
      (01) String [0x09] "Processor"
      (02) Integer 0x0000000000001234
      (03) Reference [Named Object] [CPU0] Processor
      (04) Package [Contains 0x03 Elements]
         (00) Integer 0x0000000000004321
         (01) Integer 0x0000000000001234
         (02) Reference [Named Object] [PWR1] Power
   }


.. _pin-configuration:

Pin Configuration
##################

**Syntax**::

  Macro:
  
  PinConfig (Shared/Exclusive, PinConfigType, PinConfigValue, ResourceSource,
  ResourceSourceIndex, ResourceUsage, DescriptorName, VendorData) {Pin List}

**Arguments**

-  *Shared* is an optional argument and can be either Shared or Exclusive.
   If not specified, Exclusive is assumed. The bit field name \_SHR is
   automatically created to refer to this portion of the resource
   descriptor.
-  *PinConfigType* can be one of the configuration types described below
   in :ref:`pin-configuration-types-and-values` . The bit field
   \_TYP is automatically created to refer to this portion of the
   resource descriptor.
-  *PinConfigValue* is one of the configurations values described below in
   :ref:`pin-configuration-types-and-values` . The bit field
   \_VAL is automatically created to refer to this portion of the
   resource descriptor.
-  *ResourceSource* is a string which uniquely identifies the pin
   controller referred to by this descriptor. ResourceSource can be a
   fully-qualified name, a relative name or a name segment that utilizes
   the namespace search rules.
-  *ResourceSourceIndex* is an optional argument and is assumed to be 0
   for this revision.
-  *ResourceUsage* is an optional argument and is assumed to be
   ResourceConsumer for this revision.
-  *DescriptorName* is an optional argument that specifies a name for an
   integer constant that will be created in the current scope that
   contains the offset of this resource descriptor within the current
   resource template buffer. The predefined descriptor field names may
   be appended to this name to access individual fields within the
   descriptor via the Buffer Field operators.
-  *VendorData* is an optional argument that specifies a RawDataBuffer
   containing vendor-defined byte data to be decoded by the OS driver.
   The bit field name \_VEN is automatically created to refer to this
   portion of the resource descriptor.
-  *PinList* is a list of pin numbers on the ResourceSource that are
   described by this descriptor. The bit field name \_PIN is
   automatically created to refer to this portion of the resource
   descriptor.

.. list-table:: **Pin Configuration Types and Values**
   :name: pin-configuration-types-and-values
   :class: longtable
   :widths: 25 25 50

   *
     - **Pin Configuration Type**
     - **Pin Configuration Value**
     - **Description**
   *
     - 0x00 = Default
     - N/A
     - Default configuration. No configuration is applied.
   *
     - 0x01 = Bias Pull-Up
     - Pull up resistance, in Ohms.
     - This means the pin is pulled up with a certain number of Ohms to an implicitly supplied VDD rail.
   *
     - 0x02 = Bias Pull-down
     - Pull down resistance, in Ohms.
     - This means the pin is pulled down with a certain number of Ohms, toward the GND rail.
   *
     - 0x03 = Bias Default
     - N/A
     - If the silicon has a default biasing mode, reset the pin to this mode.
   *
     - 0x04 = Bias Disable
     - N/A
     - Any software-selectable bias settings on the pin will be disabled.
   *
     - 0x05 = Bias High Impedance
     - N/A
     - This means that the pin is configured into a high impedance mode and essentially shut off from the outside world. It will not influence the signal state if a rail is connected to the pin, hence a good default mode.
   *
     - 0x06 = Bias Bus Hold
     - N/A
     - This will make the pin in a weak latch state where it weakly drives the last value on a tristate bus.
   *
     - 0x07 = Drive Open Drain
     - N/A
     - This will configure the pin into open drain (open collector) state.
   *
     - 0x08 = Drive Open Source
     - N/A
     - This will configure the pin into open source (open emitter) state.
   *
     - 0x09 = Drive Push Pull
     - N/A
     - This will configure the pin into explicit push-pull state. This is useful if the power-on default state is e.g. open drain or high impedance state.
   *
     - 0x0A = Drive Strength
     - Drive strength in milliamperes
     - This will set the output driver of the pin to supply a certain number of milliamperes, usually by activating several driver stages.
   *
     - 0x0B = Slew Rate
     - Custom format
     - This controls the slew rate of the pin, affecting speed but also sharpness of edges and thus noisiness on the board. The hardware-specific argument tells what slew rate to configure
   *
     - 0x0C = Input Debounce
     - Debounce time in microseconds.
     - This will enable debouncing (for e.g. key inputs) of the pin signal.
   *
     - 0x0D = Input Schmitt Trigger
     - Enabled = 1, Disabled = 0
     - This will enable Schmitt trigger support for the line.
   *
     - 0x0E - 0x7F = Reserved
     - Reserved
     - Reserved
   *
     - 0x80 - 0xFF = Vendor defined values
     - Custom base
     - From this point, vendor and Hardware-specific configurations are listed.

**Description**

The PinConfig macro evaluates to a buffer that contains a Pin Configuration resource descriptor, as described in :numref:`pin-configuration-descriptor`. 
This macro is designed to be used inside of a :ref:`resourcetemplate-resource-to-buffer-conversion-macro`.

*Note*: There is some overlap between the properties set by
GpioIo/GpioInt/ PinFunction and PinConfig descriptors. For example, both
are setting properties such as pull-ups. If the same property is
specified by multiple descriptors for the same pins, the order in which
these properties are applied is undetermined. To avoid any conflicts,
GpioInt/GpioIo/PinFunction should provide a default value for these
properties when PinConfig is used. If PinConfig is used to set pin bias,
PullDefault should be used for GpioIo/GpioInt/ PinFunction. If PinConfig
is used to set debounce timeout, 0 should be used for GpioIo/GpioInt. If
PinConfig is used to set drive strength, 0 should be used for GpioIo.*

**Example**::

   //
   // Description: GPIO
   //
   Device (GPI0)
   {
      Name (_HID, "PNPFFFE")
      Name (_UID, 0x0)
      Method (_STA)
      {
         Return(0xf)
      }
      Method (_CRS, 0x0, NotSerialized)
      {
         Name (RBUF, ResourceTemplate()
         {
            Memory32Fixed(ReadWrite, 0x4FE00000, 0x20)
            Interrupt(ResourceConsumer, Level, ActiveHigh, Shared) {0x54}
         })
         Return(RBUF)
   }
   }

   //
   // Description: I2C controller 1
   //
   Device (I2C1)
   {
      Name (_HID, "PNPFFFF")
      Name (_UID, 0x0)
      Method (_STA)
      {
         Return(0xf)
      }
      Method (_CRS, 0x0, NotSerialized)
      {
         Name (RBUF, ResourceTemplate()
         {
            Memory32Fixed(ReadWrite, 0x4F800000, 0x20)
            Interrupt(ResourceConsumer, Level, ActiveHigh, Shared) {0x55}
            PinFunction(Exclusive, PullDefault, 0x5, "\\_SB.GPI0", 0, ResourceConsumer, ) {2, 3}
            // Configure 10k Pull up for I2C SDA/SCL pins
            PinConfig(Exclusive, 0x01, 10000, "\\_SB.GPI0", 0, ResourceConsumer, ) {2, 3}
         })
         Return(RBUF)
      }
   }
   //
   // Description: Physical display panel
   //

   Device (SDIO)
   {
      Name (_HID, "PNPFFFD")
      Name (_UID, 0x0)
      Method (_STA)
      {
         Return(0xf)
      }
      Method (_CRS, 0x0, NotSerialized)
      {
         Name (RBUF, ResourceTemplate()
         {
            Memory32Fixed(ReadWrite, 0x4F900000, 0x20)
            Interrupt(ResourceConsumer, Level, ActiveHigh, Shared) {0x57}
            GpioIo(Shared, PullDefault, 0, 0, IoRestrictionNone, "\\_SB.GPI0",) {2, 3}
            // Configure 20k Pull down
            PinConfig(Exclusive, 0x02, 20000, "\\_SB.GPI0", 0, ResourceConsumer, ) {2, 3}
            // Enable Schmitt-trigger
            PinConfig(Exclusive, 0x0D, 1, "\\_SB.GPI0", 0, ResourceConsumer, ) {2, 3}
            // Set slew rate to custom value 3
            PinConfig(Exclusive, 0x0B, 3, "\\_SB.GPI0", 0, ResourceConsumer, ) {2, 3}
         })
         Return(RBUF)
   }
   }


.. _pin-function:

Pin Function
#############

**Syntax**::

  Macro:

  PinFunction (Shared/Exclusive, PinPullConfiguration, FunctionNumber, ResourceSource, 
  ResourceSourceIndex, ResourceUsage, DescriptorName, VendorData) {Pin List}

**Arguments**

-  *Shared* is an optional argument and can be one of Shared, Exclusive.
   If not specified, Exclusive is assumed. The bit field name \_SHR is
   automatically created to refer to this portion of the resource
   descriptor.
-  *PinPullConfiguration* can be one of PullDefault, PullUp, PullDown,
   PullNone or a vendor-supplied value in the range 128-255.
-  *FunctionNumber* is a provider-specific integer that designates which
   function is being described.
-  *ResourceSource* is a string which uniquely identifies the GPIO
   controller referred to by this descriptor. ResourceSource can be a
   fully-qualified name, a relative name or a name segment that utilizes
   the namespace search rules.
-  *ResourceSourceIndex* is an optional argument and is assumed to be 0
   for this revision.
-  *ResourceUsage* is an optional argument and is assumed to be
   ResourceConsumer for this revision.
-  *DescriptorName* is an optional argument that specifies a name for an
   integer constant that will be created in the current scope that
   contains the offset of this resource descriptor within the current
   resource template buffer. The predefined descriptor field names may
   be appended to this name to access individual fields within the
   descriptor via the Buffer Field operators.
-  *VendorData* is an optional argument that specifies a RawDataBuffer
   containing vendor-defined byte data to be decoded by the OS driver.
   The bit field name \_VEN is automatically created to refer to this
   portion of the resource descriptor.
-  *PinList* is a non-empty list of (zero-based) pin numbers on the
   ResourceSource that are described by this descriptor. The bit field
   name \_PIN is automatically created to refer to this portion of the
   resource descriptor.

**Description**

The PinFunction macro evaluates to a buffer that contains a Pin Function resource descriptor, as described in this section. 
This macro is designed to be used inside of a :ref:`resourcetemplate-resource-to-buffer-conversion-macro`.

*Note: PinFunction macro allows for maximum flexibility to define the
desired function of each pin individually. It is the responsibility of
the firmware writer to take into account any platform-level restrictions
where pin function must be applied at a coarser granularity. Thus, if
the platform design requires the functions for a set of pins to be
configured as group, the firmware writer must ensure this is done in the
corresponding PinFunction description by specifying all relevant pins in
a single PinFunction. In the multi-pin scenario, the OSPM must honor the
PinFunction requirements for all of the specified pins on an
"all-or-nothing" basis.*

*Note: The Pin Function descriptor is intended for scenarios where
non-GPIO functions are desired. For GPIO-based functionalities, the
firmware should always specify the appropriate GpioIo or Gpioint*
descriptor.

**Example**::

   //
   // Description: GPIO
   //

   Device (GPI0)
   {
      Name (_HID, "PNPFFFE")
      Name (_UID, 0x0)
      Method (_STA)
      {
         Return(0xf)
      }
      Method (_CRS, 0x0, NotSerialized)
      {
         Name (RBUF, ResourceTemplate()
         {
            Memory32Fixed(ReadWrite, 0x4FE00000, 0x20)
            Interrupt(ResourceConsumer, Level, ActiveHigh, Shared) {0x54}
         })
         Return(RBUF)
   }

   //
   // Description: I2C controller 1
   //

   Device (I2C1)
   {
      Name (_HID, "PNPFFFF")
      Name (_UID, 0x0)
      Method (_STA)
      {
         Return(0xf)
      }
      Method (_CRS, 0x0, NotSerialized)
      {
         Name (RBUF, ResourceTemplate()
         {
            Memory32Fixed(ReadWrite, 0x4F800000, 0x20)
            Interrupt(ResourceConsumer, Level, ActiveHigh, Shared) {0x55}
            PinFunction(Exclusive, PullUp, 0x5, "\\_SB.GPI0", 0, ResourceConsumer,) {2, 3}
         })
         Return(RBUF)
      }
   }

   //
   // Description: I2C controller 2
   //

   Device (I2C2)
   {
      Name (_HID, "PNPFFFF")
      Name (_UID, 0x1)
      Method (_STA)
      {
         Return(0xf)
      }
      Method (_CRS, 0x0, NotSerialized)
      {
         Name (RBUF, ResourceTemplate()
         {
            Memory32Fixed(ReadWrite, 0x4F900000, 0x20)
            Interrupt(ResourceConsumer, Level, ActiveHigh, Shared) {0x56}
            PinFunction(Exclusive, PullUp, 0x0, 0x4, "\\_SB.GPI0", 0, ResourceConsumer, ) {2, 3}
         })
         Return(RBUF)
   }
   }

   //
   // Description: Physical display panel
   //

   Device (DISP)
   {
      Name (_HID, "PNPFFFD")
      Name (_UID, 0x0)
      Method (_STA)
      {
         Return(0xf)
      }
      Method (_CRS, 0x0, NotSerialized)
      {
         Name (RBUF, ResourceTemplate()
         {
            Memory32Fixed(ReadWrite, 0x4F900000, 0x20)
            Interrupt(ResourceConsumer, Level, ActiveHigh, Shared) {0x57}
            GpioIo(Shared, PullDefault, 0, 0, IoRestrictionNone, "\\_SB.GPI0",) {2, 3}
         })
         Return(RBUF)
   }
   }


.. _pin-group:

Pin Group
##########

**Syntax**::

  Macro:
  PinGroup (ResourceLabel, ResourceUsage, DescriptorName, VendorData) {Pin List }

**Arguments**

-  *ResourceUsage* is an optional argument and is assumed to be
   ResourceProducer for this revision.
-  *ResourceLabel* is an arbitrary, non-empty string that uniquely
   identifies this particular PinGroup resource from others within a
   resource template buffer. This label is used by resource consumers to
   refer to this resource.
-  *DescriptorName* is an optional argument that specifies a name for an
   integer constant that will be created in the current scope that
   contains the offset of this resource descriptor within the current
   resource template buffer. The predefined descriptor field names may
   be appended to this name to access individual fields within the
   descriptor via the Buffer Field operators.
-  *VendorData* is an optional argument that specifies a RawDataBuffer
   containing vendor-defined byte data to be decoded by the OS driver.
   The bit field name \_VEN is automatically created to refer to this
   portion of the resource descriptor.
-  *PinList* is a non-empty list of (zero-based) pin numbers on the
   ResourceSource that are described by this descriptor. The bit field
   name \_PIN is automatically created to refer to this portion of the
   resource descriptor.

**Description**

The PinGroup macro evaluates to a buffer that contains a Pin Group Configuration resource descriptor. 
The format of the Pin Group Configuration resource descriptor can be found in :numref:`pin-group-configuration-descriptor`. 
This macro is designed to be used inside of a :ref:`resourcetemplate-resource-to-buffer-conversion-macro`.

PinGroup resource descriptors must be declared within the scope of the pin controller device to which the pins belong.


.. _pin-group-configuration:

Pin Group Configuration
########################

**Syntax**::

  Macro:
  PinGroupConfig (Shared/Exclusive, PinConfigType, PinConfigValue, ResourceSource, 
  ResourceSourceIndex, ResourceSourceLabel, ResourceUsage, DesriptorName, VendorData)

Arguments:

-  *Shared* is an optional argument and can be either Shared or Exclusive.
   If not specified, Exclusive is assumed. The bit field name \_SHR is
   automatically created to refer to this portion of the resource
   descriptor.
-  *PinConfigType* can be one of the configuration types described below
   in :ref:`pin-group-configuration-types-and-values` . The bit field
   name \_TYP is automatically created to refer to this portion of the
   resource descriptor.
-  *PinConfigValue* is one of the configurations values described below in
   :ref:`pin-group-configuration-types-and-values` . The bit field
   name \_VAL is automatically created to refer to this portion of the
   resource descriptor.
-  *ResourceSource* is a string that uniquely identifies the GPIO
   controller which includes the PinGroup resource referenced by this
   descriptor. ResourceSource can be a fully-qualified name, a relative
   name or a name segment that utilizes the namespace search rules.
-  *ResourceSourceLabel* is a non-empty string argument that matches
   ResourceLabel of the PinGroup resource in the current resource
   template buffer of the GPIO controller referenced in ResourceSource.
-  *DescriptorName* is an optional argument that specifies a name for an
   integer constant that will be created in the current scope that
   contains the offset of this resource descriptor within the current
   resource template buffer. The predefined descriptor field names may
   be appended to this name to access individual fields within the
   descriptor via the Buffer Field operators.
-  *ResourceSourceIndex* is an optional argument and is assumed to be 0
   for this revision.
-  *ResourceUsage* is an optional argument and is assumed to be
   ResourceConsumer for this revision.
-  *VendorData* is an optional argument that specifies a RawDataBuffer 
   containing vendor-defined byte data to be decoded by the OS driver. 
   The bit field name _VEN is automatically created to refer to this portion of 
   the resource descriptor.

.. list-table:: **Pin Group Configuration Types and Values**
   :name: pin-group-configuration-types-and-values
   :class: longtable
   :widths: 25 25 50

   *
     - **Pin Configuration Type**
     - **Pin Configuration Value**
     - **Description**
   *
     - 0x00 = Default
     - N/A
     - Default configuration. No configuration is applied).
   *
     - 0x01 = Bias Pull-Up
     - Pull up resistance, in Ohms.
     - This means the pin is pulled up with a certain number of Ohms to an implicitly supplied VDD rail.
   *
     - 0x02 = Bias Pull-down
     - Pull down resistance, in Ohms.
     - This means the pin is pulled down with a certain number of Ohms, toward the GND rail.
   *
     - 0x03 = Bias Default
     - N/A
     - If the silicon has a default biasing mode, reset the pin to this mode.
   *
     - 0x04 = Bias Disable
     - N/A
     - Any software-selectable bias settings on the pin will be disabled.
   *
     - 0x05 = Bias High Impedance
     - N/A
     - This means that the pin is configured into a high impedance mode and essentially shut off from the outside world. It will not influence the signal state if a rail is connected to the pin, hence a good default mode.
   *
     - 0x06 = Bias Bus Hold
     - N/A
     - This will make the pin in a weak latch state where it weakly drives the last value on a tristate bus.
   *
     - 0x07 = Drive Open Drain
     - N/A
     - This will configure the pin into open drain (open collector) state.
   *
     - 0x08 = Drive Open Source
     - N/A
     - This will configure the pin into open source (open emitter) state.
   *
     - 0x09 = Drive Push Pull
     - N/A
     - This will configure the pin into explicit push-pull state. This is useful if the power-on default state is e.g. open drain or high impedance state.
   *
     - 0x0A = Drive Strength
     - Drive strength in milliamperes
     - This will set the output driver of the pin to supply a certain number of milliamperes, usually by activating several driver stages.
   *
     - 0x0B = Slew Rate
     - Custom format
     - This controls the slew rate of the pin, affecting speed but also sharpness of edges and thus noisiness on the board. The hardware-specific argument tells what slew rate to configure
   *
     - 0x0C = Input Debounce
     - Debounce time in microseconds.
     - This will enable debouncing (for e.g. key inputs) of the pin signal.
   *
     - 0x0D = Input Schmitt Trigger
     - Enabled = 1, Disabled = 0
     - This will enable Schmitt trigger support for the line.
   *
     - 0x0E - 0x7F = Reserved
     - Reserved
     - Reserved
   *
     - 0x80 - 0xFF = Vendor defined values
     - Custom base
     - From this point, vendor and Hardware-specific configurations are listed.

**Description**

The PinGroupConfig macro evaluates to a buffer that contains a Pin Group Configuration resource descriptor. 
The format of the Pin Group Configuration resource descriptor can be found in :numref:`pin-group-configuration-descriptor`. 
This macro is designed to be used inside of a :ref:`resourcetemplate-resource-to-buffer-conversion-macro`.

**Example**::

   //
   // Description: GPIO
   //

   Device (GPI0)
   {
      Name (_HID, "PNPFFFE")
      Name (_UID, 0x0)
      Method (_STA)
      {
         Return(0xf)
      }
      Method (_CRS, 0x0, NotSerialized)
      {
      Name (RBUF, ResourceTemplate()
      {
         Memory32Fixed(ReadWrite, 0x4FE00000, 0x20)
         Interrupt(ResourceConsumer, Level, ActiveHigh, Shared) {0x54}
         PinGroup("group1", ResourceProducer) {2, 3}
      })
      Return(RBUF)
   }

   //
   // Description: I2C controller 1
   //

   Device (I2C1)
   {
      Name (_HID, "PNPFFFF")
      Name (_UID, 0x0)
      Method (_STA)
      {
         Return(0xf)
      }
      Method (_CRS, 0x0, NotSerialized)
      {
         Name (RBUF, ResourceTemplate()
         {
            Memory32Fixed(ReadWrite, 0x4F800000, 0x20)
            Interrupt(ResourceConsumer, Level, ActiveHigh, Shared) {0x55}
            // Set function I2C1 for SDA/SCL pins
            PinGroupFunction(Exclusive, 0x5, "\\_SB.GPI0, 0, "group1", ResourceConsumer, )
            // Configure 10k Pull up for SDA/SCL pins
            PinGroupConfig(Exclusive, 0x01, 10000, "\\_SB.GPI0 ", 0, "group1", ResourceConsumer, )
         })
         Return(RBUF)
      }
   }

   //
   // Description: I2C controller 2
   //

   Device (I2C2)
   {
      Name (_HID, "PNPFFFF")
      Name (_UID, 0x1)
      Method (_STA)
      {
         Return(0xf)
      }
      Method (_CRS, 0x0, NotSerialized)
      {
         Name (RBUF, ResourceTemplate()
         {
            Memory32Fixed(ReadWrite, 0x4F900000, 0x20)
            Interrupt(ResourceConsumer, Level, ActiveHigh, Shared) {0x56}
            // Set function I2C2 for SDA/SCL pins
            PinGroupFunction(Exclusive, 0x4, "\\_SB.GPI0 ", 0, "group1", ResourceConsumer, )
            // Configure 10k Pull up for SDA/SCL pins
            PinGroupConfig(Exclusive, 0x01, 10000, "\\_SB.GPI0 ", 0, "group1", ResourceConsumer,)
         })
         Return(RBUF)
   }
   }

   //
   // Description: Physical display panel
   //

   Device (DISP)
   {
      Name (_HID, "PNPFFFD")
      Name (_UID, 0x0)
      Method (_STA)
      {
         Return(0xf)
      }
      Method (_CRS, 0x0, NotSerialized)
      {
         Name (RBUF, ResourceTemplate()
         {
            Memory32Fixed(ReadWrite, 0x4F900000, 0x20)
            Interrupt(ResourceConsumer, Level, ActiveHigh, Shared) {0x57}
            // Set function GPIO for pin group group1
            PinGroupFunction(Exclusive, 0x1, "\\_SB.GPI0 ", 0, "group1", ResourceConsumer, )
            // Configure 20k Pull down
            PinGroupConfig (Exclusive, 0x02, 20000, "\\_SB.GPI0 ", 0, "group1", ResourceConsumer, )
            //Enable Schmitt-trigger
            PinGroupConfig (Exclusive, 0x0D, 1, "\\_SB.GPI0 ", 0, "group1", ResourceConsumer, )
            //Set slew rate to custom value 3
            PinGroupConfig (Exclusive, 0x0B, 3, "\\_SB.GPI0 ", 0, "group1", ResourceConsumer, )
         })
         Return(RBUF)}
      }
   }


.. _pin-group-function:

Pin Group Function
###################

**Syntax**::

  Macro:

  PinGroupFunction (Shared/Exclusive, FunctionNumber, ResourceSource, ResourceSourceIndex, 
  ResourceSourceLabel, ResourceUsage, DescriptorName, VendorData)

**Arguments**

-  *Shared* is an optional argument and can be one of Shared, Exclusive.
   If not specified, Exclusive is assumed. The bit field name \_SHR is
   automatically created to refer to this portion of the resource
   descriptor.
-  *FunctionNumber* is a provider-specific integer which designates which
   function is being described. The bit field name \_FUN is
   automatically created to refere to this portion of the resource
   descriptor.
-  *ResourceSource* is a string that uniquely identifies the GPIO
   controller which includes the PinGroup resource referenced by this
   descriptor. ResourceSource can be a fully-qualified name, a relative
   name or a name segment that utilizes the namespace search rules.
-  *ResourceSourceLabel* is a non-empty string argument that matches
   ResourceLabel of a PinGroup resource in the current resource template
   buffer of the GPIO controller referenced in ResourceSource.
-  DescriptorName is an optional argument that specifies a name for an
   integer constant that will be created in the current scope that
   contains the offset of this resource descriptor within the current
   resource template buffer. The predefined descriptor field names may
   be appended to this name to access individual fields within the
   descriptor via the Buffer Field operators.
-  *ResourceSourceIndex* is an optional argument and is assumed to be 0
   for this revision.
-  ResourceUsage is an optional argument and is assumed to be
   ResourceConsumer for this revision.
-  *VendorData* is an optional argument that specifies a RawDataBuffer
   containing vendor-defined byte data to be decoded by the OS driver.
   The bit field name \_VEN is automatically created to refer to this
   portion of the resource descriptor.

**Description**

The PinGroupFunction macro evaluates to a buffer that contains a Pin Function resource descriptor. 
The format of the Pin Function resource descriptor can be found in :ref:`pin-function-descriptor`. 
This macro is designed to be used inside of a :ref:`resourcetemplate-resource-to-buffer-conversion-macro`.


.. _powerresource-declare-power-resource:

PowerResource (Declare Power Resource)
########################################

**Syntax**::

  PowerResource (ResourceName, SystemLevel, ResourceOrder) {TermList}

**Arguments**

Declares a power resource named ResourceName. PowerResource opens a name
scope.

**Description**

For a definition of the PowerResource term, see :numref:`declaring-a-power-resource-object`

The power management object list is encoded as TermList, so that rather
than describing a static power management object list, it is possible to
describe a dynamic power management object list according to the system
settings. See ":ref:`definition-block-loading`: 


.. _printf-create-and-store-formatted-string:

Printf (Create and Store formatted string)
###########################################

**Syntax**::

  Printf (FormatString, FormatArgs) => String

**Arguments**

*Printf* is a macro that converts the evaluated *FormatString* into a
series of string *Concatenate* operations, storing the result in the
Debug object.

*FormatString* is a string literal which may contain one or more uses of
the format specifier, %o, to indicate locations in the string where an
object may be inserted. %o is the only format specifier supported since
the resulting object is a string and type conversion is handled
automatically by *Concatenate* .

*FormatArgs* is a comma separated list of Named Objects, Locals, or
Args that can be evaluated to a string. Each argument is added to the
*FormatString* using the *Concatenate* operation at the location
specified by %o in order of appearance.

**Description**

The *Printf* macro converts a format string into a series of cascading
string *Concatenate* operations, and stores the result in the Debug
object

**Example**

The following ASL example uses *Printf* to write a formatted string with
the values of Arg0, Arg1, Arg2, and Arg3 to the Debug Object:: 

  Printf ("%o: Unexpected value for %o, %o at line %o", Arg0, Arg1, Arg2, Arg3)

This *Printf* macro expression evaluates to the following ASL operation::

   Store (Concatenate (Concatenate (Concatenate (Concatenate
         (Concatenate (Concatenate (Concatenate ("", Arg0),
         ": Unexpected value for "), Arg1), ", "), Arg2),
         " at line "), Arg3), Debug)


.. _processor-declare-processor:

Processor (Declare Processor)
##############################

**This Operator is deprecated.**

Declare Processors using the Device operator. see :numref:`device-declare-device-package` ,
"Device (Declare Device Package)".

Note that this Operator may be required for compatibility with some
legacy OSes, and can be used for that purpose.

**Syntax**

**Processor** ( *ProcessorName, ProcessorID, PBlockAddress, PblockLength*
) {TermList}

**Arguments**

Declares a named processor object named ProcessorName. Processor opens a
name scope. Each processor is required to have a unique ProcessorID
value that is unique from any other ProcessorID value.

For each processor in the system, the ACPI system firmware declares one
processor object in the namespace anywhere within the \\_SB scope. For
compatibility with operating systems implementing ACPI 1.0, the
processor object may also be declared under the \\_PR scope. An
ACPI-compatible namespace may define Processor objects in either the
\\_SB or \\_PR scope but not both.

PBlockAddress provides the system I/O address for the processors
register block. Each processor can supply a different such address.
PBlockLength is the length of the processor register block, in bytes and
is either 0 (for no P_BLK) or 6. With one exception, all processors are
required to have the same PBlockLength. The exception is that the boot
processor can have a non-zero PBlockLength when all other processors
have a zero PBlockLength. It is valid for every processor to have a
PBlockLength of 0.

**Description**

The following block of ASL sample code shows a use of the Processor
term::

  Processor (
    \_PR.CPU0,   // Namespace name
    1,
    0x120,       // PBlk system IO address
    6            // PBlkLen
  ) {ObjectList}

The TermList is an optional list that may contain an arbitrary number of
ASL Objects. Processor-specific objects that may be included in the
TermList include \_PTC, \_CST, \_PCT, \_PSS, \_PPC, \_PSD, \_TSD, \_CSD,
\_PDC, \_TPC, \_TSS, and \_OSC. These processor-specific objects can
only be specified when the processor object is declared within the \\_SB
scope. For a full definition of these objects, see :numref:`processor-configuration-and-control`

The optional processor object list is encoded as TermList, so that
rather than describing a static processor object list, it is possible to
describe a dynamic processor object list according to the system
settings. see :numref:`definition-block-loading`.


.. _qwordio-qword-io-resource-descriptor-macro:

QWordIO (QWord IO Resource Descriptor Macro)
#############################################

**Syntax**::

  QWordIO ( ResourceUsage, IsMinFixed, IsMaxFixed, Decode, ISARanges, AddressGranularity, AddressMinimum, AddressMaximum,
  AddressTranslation, RangeLength, ResourceSourceIndex, ResourceSource, DescriptorName, TranslationType, TranslationDensity)

**Arguments**

*ResourceUsage* specifies whether the I/O range is consumed by this device
(ResourceConsumer) or passed on to child devices (ResourceProducer). If
nothing is specified, then ResourceConsumer is assumed.

*IsMinFixed* specifies whether the minimum address of this I/O range is
fixed (MinFixed) or can be changed (MinNotFixed). If nothing is
specified, then MinNotFixed is assumed. The 1-bit field DescriptorName.
\_MIF is automatically created to refer to this portion of the resource
descriptor, where '1' is MinFixed and '0' is MinNotFixed.

*IsMaxFixed* specifies whether the maximum address of this I/O range is
fixed (MaxFixed) or can be changed (MaxNotFixed). If nothing is
specified, then MaxNotFixed is assumed. The 1-bit field DescriptorName.
\_MAF is automatically created to refer to this portion of the resource
descriptor, where '1' is MaxFixed and '0' is MaxNotFixed.

*Decode* specifies whether or not the device decodes the I/O range using
positive (PosDecode) or subtractive (SubDecode) decode. If nothing is
specified, then PosDecode is assumed. The 1-bit field DescriptorName.
\_DEC is automatically created to refer to this portion of the resource
descriptor, where '1' is SubDecode and '0' is PosDecode.

*ISARanges* specifies whether the I/O ranges specifies are limited to
valid ISA I/O ranges (ISAOnly), valid non-ISA I/O ranges (NonISAOnly) or
encompass the whole range without limitation (EntireRange). The 2-bit
field DescriptorName._RNG is automatically created to refer to this
portion of the resource descriptor, where '1' is NonISAOnly, '2' is
ISAOnly and '0' is EntireRange.

*AddressGranularity* evaluates to a 64-bit integer that specifies the
power-of-two boundary (- 1) on which the I/O range must be aligned. The
64-bit field DescriptorName. \_GRA is automatically created to refer to
this portion of the resource descriptor.

*AddressMinimum* evaluates to a 64-bit integer that specifies the lowest
possible base address of the I/O range. The value must have '0' in all
bits where the corresponding bit in AddressGranularity is '1'. For
bridge devices which translate addresses, this is the address on the
secondary bus. The 64-bit field DescriptorName._MIN is automatically
created to refer to this portion of the resource descriptor.

*AddressMaximum* evaluates to a 64-bit integer that specifies the highest
possible base address of the I/O range. The value must have '0' in all
bits where the corresponding bit in AddressGranularity is '1'. For
bridge devices which translate addresses, this is the address on the
secondary bus. The 64-bit field DescriptorName._MAX is automatically
created to refer to this portion of the resource descriptor.

*AddressTranslation* evaluates to a 64-bit integer that specifies the
offset to be added to a secondary bus I/O address which results in the
corresponding primary bus I/O address. For all non-bridge devices or
bridges which do not perform translation, this must be '0'. The 64-bit
field DescriptorName._TRA is automatically created to refer to this
portion of the resource descriptor.

*RangeLength* evaluates to a 64-bit integer that specifies the total
number of bytes decoded in the I/O range. The 64-bit field
DescriptorName. \_LEN is automatically created to refer to this portion
of the resource descriptor.

*ResourceSourceIndex* is an optional argument which evaluates to an 8-bit
integer that specifies the resource descriptor within the object
specified by ResourceSource. If this argument is specified, the
ResourceSource argument must also be specified.

*ResourceSource* is an optional argument which evaluates to a string
containing the path of a device which produces the pool of resources
from which this I/O range is allocated. If this argument is specified,
but the ResourceSourceIndex argument is not specified, a zero value is
assumed.

*DescriptorName* is an optional argument that specifies a name for an
integer constant that will be created in the current scope that contains
the offset of this resource descriptor within the current resource
template buffer. The predefined descriptor field names may be appended
to this name to access individual fields within the descriptor via the
Buffer Field operators.

*TranslationType* is an optional argument that specifies whether the resource 
type on the secondary side of the bus is different (TypeTranslation) from 
that on the primary side of the bus or the same (TypeStatic). If TypeTranslation 
is specified, then the primary side of the bus is Memory. If TypeStatic is 
specified, then the primary side of the bus is I/O. If nothing is specified, 
then TypeStatic is assumed. The 1-bit field DescriptorName. _TTP is automatically 
created to refer to this portion of the resource descriptor, where '1' is 
TypeTranslation and '0' is TypeStatic. See *_TTP* for more information

*TranslationDensity* is an optional argument that specifies whether or 
not the translation from the primary to secondary bus is sparse (SparseTranslation) 
or dense (DenseTranslation). It is only used when TranslationType is TypeTranslation. 
If nothing is specified, then DenseTranslation is assumed. The 1-bit field DescriptorName.
_TRS is automatically created to refer to this portion of the resource descriptor, 
where '1' is SparseTranslation and '0' is DenseTranslation. 
*See _TRS* for more information.


**Description**

The QWordIO macro evaluates to a buffer that contains a 64-bit I/O resource descriptor, which describes a range of I/O addresses. 
The format of the 64-bit I/O resource descriptor can be found in :numref:`qword-address-space-descriptor`. 
This macro is designed to be used inside of a :ref:`resourcetemplate-resource-to-buffer-conversion-macro`.


.. _qwordmemory-qword-memory-resource-descriptor-macro:

QWordMemory (QWord Memory Resource Descriptor Macro)
#####################################################

**Syntax**::

  QWordMemory (ResourceUsage, Decode, IsMinFixed, IsMaxFixed, Cacheable, ReadAndWrite, AddressGranularity, AddressMinimum,
  AddressMaximum, AddressTranslation, RangeLength, ResourceSourceIndex, ResourceSource, DescriptorName, MemoryRangeType, TranslationType)

**Arguments**

*ResourceUsage* specifies whether the Memory range is consumed by this device (ResourceConsumer) or passed on to child devices
(ResourceProducer). If nothing is specified, then ResourceConsumer is assumed.

*Decode* specifies whether or not the device decodes the Memory range
using positive (PosDecode) or subtractive (SubDecode) decode. If nothing
is specified, then PosDecode is assumed. The 1-bit field DescriptorName.
\_DEC is automatically created to refer to this portion of the resource
descriptor, where '1' is SubDecode and '0' is PosDecode.

*IsMinFixed* specifies whether the minimum address of this Memory range is
fixed (MinFixed) or can be changed (MinNotFixed). If nothing is
specified, then MinNotFixed is assumed. The 1-bit field DescriptorName.
\_MIF is automatically created to refer to this portion of the resource
descriptor, where '1' is MinFixed and '0' is MinNotFixed.

*IsMaxFixed* specifies whether the maximum address of this Memory range is
fixed (MaxFixed) or can be changed (MaxNotFixed). If nothing is
specified, then MaxNotFixed is assumed. The 1-bit field DescriptorName.
\_MAF is automatically created to refer to this portion of the resource
descriptor, where '1' is MaxFixed and '0' is MaxNotFixed.

*Cacheable* specifies whether or not the memory region is cacheable
(Cacheable), cacheable and write-combining (WriteCombining), cacheable
and prefetchable (Prefetchable) or uncacheable (NonCacheable). If
nothing is specified, then NonCacheable is assumed. The 2-bit field
DescriptorName. \_MEM is automatically created to refer to this portion
of the resource descriptor, where '1' is Cacheable, '2' is
WriteCombining, '3' is Prefetchable and '0' is NonCacheable.

*ReadAndWrite* specifies whether or not the memory region is read-only
(ReadOnly) or read/write (ReadWrite). If nothing is specified, then
ReadWrite is assumed. The 1-bit field DescriptorName._RW is
automatically created to refer to this portion of the resource
descriptor, where '1' is ReadWrite and '0' is ReadOnly.

*AddressGranularity* evaluates to a 64-bit integer that specifies the
power-of-two boundary (- 1) on which the Memory range must be aligned.
The 64-bit field DescriptorName. \_GRA is automatically created to refer
to this portion of the resource descriptor.

*AddressMinimum* evaluates to a 64-bit integer that specifies the lowest
possible base address of the Memory range. The value must have '0' in
all bits where the corresponding bit in AddressGranularity is '1'. For
bridge devices which translate addresses, this is the address on the
secondary bus. The 64-bit field DescriptorName._MIN is automatically
created to refer to this portion of the resource descriptor.

*AddressMaximum* evaluates to a 64-bit integer that specifies the highest
possible base address of the Memory range. The value must have '0' in
all bits where the corresponding bit in AddressGranularity is '1'. For
bridge devices which translate addresses, this is the address on the
secondary bus. The 64-bit field DescriptorName._MAX is automatically
created to refer to this portion of the resource descriptor.

*AddressTranslation* evaluates to a 64-bit integer that specifies the
offset to be added to a secondary bus I/O address which results in the
corresponding primary bus I/O address. For all non-bridge devices or
bridges which do not perform translation, this must be '0'. The 64-bit
field DescriptorName._TRA is automatically created to refer to this
portion of the resource descriptor.

*RangeLength* evaluates to a 64-bit integer that specifies the total
number of bytes decoded in the Memory range. The 64-bit field
DescriptorName. \_LEN is automatically created to refer to this portion
of the resource descriptor.

*ResourceSourceIndex* is an optional argument which evaluates to an 8-bit
integer that specifies the resource descriptor within the object
specified by ResourceSource. If this argument is specified, the
ResourceSource argument must also be specified.

*ResourceSource* is an optional argument which evaluates to a string
containing the path of a device which produces the pool of resources
from which this Memory range is allocated. If this argument is
specified, but the ResourceSourceIndex argument is not specified, a zero
value is assumed.

*DescriptorName* is an optional argument that specifies a name for an
integer constant that will be created in the current scope that contains
the offset of this resource descriptor within the current resource
template buffer. The predefined descriptor field names may be appended
to this name to access individual fields within the descriptor via the
Buffer Field operators.

*MemoryRangeType* is an optional argument that specifies the memory usage.
The memory can be marked as normal (AddressRangeMemory), used as ACPI
NVS space (AddressRangeNVS), used as ACPI reclaimable space
(AddressRangeACPI) or as system reserved (AddressRangeReserved). If
nothing is specified, then AddressRangeMemory is assumed. The 2-bit
field DescriptorName. \_MTP is automatically created in order to refer
to this portion of the resource descriptor, where '0' is
AddressRangeMemory, '1' is AddressRangeReserved, '2' is AddressRangeACPI
and '3' is AddressRangeNVS.

*TranslationType* is an optional argument that specifies whether the 
resource type on the secondary side of the bus is different (TypeTranslation) 
from that on the primary side of the bus or the same (TypeStatic). If 
TypeTranslation is specified, then the primary side of the bus is I/O. 
If TypeStatic is specified, then the primary side of the bus is Memory. 
If nothing is specified, then TypeStatic is assumed. The 1-bit field 
DescriptorName. _TTP is automatically created to refer to this portion 
of the resource descriptor, where '1' is TypeTranslation and '0' is TypeStatic. 
See *_TTP* for more information.

**Description**

The QWordMemory macro evaluates to a buffer that contains a 64-bit memory resource descriptor, which describes a range of memory addresses. 
The format of the 64-bit memory resource descriptor can be found in :numref:`QWORD-Address-Space-Descriptor-Definition`. 
This macro is designed to be used inside of a :ref:`resourcetemplate-resource-to-buffer-conversion-macro`.


.. _qwordspace-qword-space-resource-descriptor-macro:

QWordSpace (QWord Space Resource Descriptor Macro)
###################################################

**Syntax**::

  QWordSpace (ResourceType, ResourceUsage, Decode, IsMinFixed, IsMaxFixed, TypeSpecificFlags, AddressGranularity, AddressMinimum,
  AddressMaximum, AddressTranslation, RangeLength, ResourceSourceIndex, ResourceSource, DescriptorName)*

**Arguments**

*ResourceType* evaluates to an 8-bit integer that specifies the type of
this resource. Acceptable values are 0xC0 through 0xFF.

*ResourceUsage* specifies whether the Memory range is consumed by this
device (ResourceConsumer) or passed on to child devices
(ResourceProducer). If nothing is specified, then ResourceConsumer is
assumed.

*Decode* specifies whether or not the device decodes the Memory range
using positive (PosDecode) or subtractive (SubDecode) decode. If nothing
is specified, then PosDecode is assumed. The 1-bit field DescriptorName.
\_DEC is automatically created to refer to this portion of the resource
descriptor, where '1' is SubDecode and '0' is PosDecode.

*IsMinFixed* specifies whether the minimum address of this Memory range is
fixed (MinFixed) or can be changed (MinNotFixed). If nothing is
specified, then MinNotFixed is assumed. The 1-bit field DescriptorName.
\_MIF is automatically created to refer to this portion of the resource
descriptor, where '1' is MinFixed and '0' is MinNotFixed.

*IsMaxFixed* specifies whether the maximum address of this Memory range is
fixed (MaxFixed) or can be changed (MaxNotFixed). If nothing is
specified, then MaxNotFixed is assumed. The 1-bit field DescriptorName.
\_MAF is automatically created to refer to this portion of the resource
descriptor, where '1' is MaxFixed and '0' is MaxNotFixed.

*TypeSpecificFlags* evaluates to an 8-bit integer. The flags are specific
to the ResourceType.

*AddressGranularity* evaluates to a 64-bit integer that specifies the
power-of-two boundary (- 1) on which the Memory range must be aligned.
The 64-bit field DescriptorName. \_GRA is automatically created to refer
to this portion of the resource descriptor.

*AddressMinimum* evaluates to a 64-bit integer that specifies the lowest
possible base address of the Memory range. The value must have '0' in
all bits where the corresponding bit in AddressGranularity is '1'. For
bridge devices which translate addresses, this is the address on the
secondary bus. The 64-bit field DescriptorName._MIN is automatically
created to refer to this portion of the resource descriptor.

*AddressMaximum* evaluates to a 64-bit integer that specifies the highest
possible base address of the Memory range. The value must have '0' in
all bits where the corresponding bit in AddressGranularity is '1'. For
bridge devices which translate addresses, this is the address on the
secondary bus. The 64-bit field DescriptorName._MAX is automatically
created to refer to this portion of the resource descriptor.

*AddressTranslation* evaluates to a 64-bit integer that specifies the
offset to be added to a secondary bus I/O address which results in the
corresponding primary bus I/O address. For all non-bridge devices or
bridges which do not perform translation, this must be '0'. The 64-bit
field DescriptorName._TRA is automatically created to refer to this
portion of the resource descriptor.

*RangeLength* evaluates to a 64-bit integer that specifies the total
number of bytes decoded in the Memory range. The 64-bit field
DescriptorName. \_LEN is automatically created to refer to this portion
of the resource descriptor.

*ResourceSourceIndex* is an optional argument which evaluates to an 8-bit
integer that specifies the resource descriptor within the object
specified by ResourceSource. If this argument is specified, the
ResourceSource argument must also be specified.

*ResourceSource* is an optional argument which evaluates to a string
containing the path of a device which produces the pool of resources
from which this Memory range is allocated. If this argument is
specified, but the ResourceSourceIndex argument is not specified, a zero
value is assumed.

*DescriptorName* is an optional argument that specifies a name for an
integer constant that will be created in the current scope that contains
the offset of this resource descriptor within the current resource
template buffer. The predefined descriptor field names may be appended
to this name to access individual fields within the descriptor via the
Buffer Field operators.

**Description**

The QWordSpace macro evaluates to a buffer which contains a 64-bit Address Space resource descriptor, which describes a range of addresses. 
The format of the 64-bit AddressSpace descriptor can be found in :numref:`QWORD-Address-Space-Descriptor-Definition`. 
This macro is designed to be used inside of a :ref:`resourcetemplate-resource-to-buffer-conversion-macro`.


.. _RawDataBuffer:

RawDataBuffer
##############

**Syntax**::

  RawDataBuffer (RDBufferSize) {ByteList} => RawDataBuffer

**Arguments**

Declares a RawDataBuffer of size RDBufferSize and optional initial value
of ByteList.

**Description**

The optional RDBufferSize parameter specifies the size of the buffer and
must be a word constant. The initial value is specified in Initializer
ByteList. If RDBufferSize is not specified, it defaults to the size of
initializer. If the count is too small to hold the value specified by
initializer, the initializer size is used.

Note that a RawDataBuffer is not encoded as a Buffer (Opcode, Package
length bytes, etc), but rather contains only the raw bytes specified.


.. _refof-create-object-reference:

RefOf (Create Object Reference)
################################

**Syntax**::

  RefOf (Object) => ObjectReference

**Arguments**

Object can be any object type (for example, a package, a device object, and so on).

**Description**

Returns an object reference to Object. If the Object does not exist, the
result of a RefOf operation is fatal. Use the CondRefOf term in cases
where the Object might not exist.

The primary purpose of RefOf() is to allow an object to be passed to a
method as an argument to the method without the object being evaluated
at the time the method was loaded.


.. _register-generic-register-resource-descriptor-macro:

Register (Generic Register Resource Descriptor Macro)
######################################################

**Syntax**::

  Register (AddressSpaceKeyword, RegisterBitWidth, RegisterBitOffset, RegisterAddress, AccessSize, DescriptorName)

**Arguments**

*AddressSpaceKeyword* specifies the address space where the register
exists. The register can be one of the following:

-  I/O space (SystemIO)
-  System Memory (SystemMemory)
-  PCI configuration space (PCI_Config)
-  Embedded controller space (EmbeddedControl)
-  SMBus (SMBus)
-  CMOS (SystemCMOS)
-  PCI Bar target (PciBarTarget)
-  IPMI (IPMI)
-  General purpose I/O (GeneralPurposeIO)
-  Generic serial bus (GenericSerialBus)
-  Platform Communications Channel (PCC)
-  Fixed-feature hardware (FFixedHW)

The 8-bit field *DescriptorName*. \_ASI is automatically created in order
to refer to this portion of the resource descriptor. See the Address
Space ID definition in 
*Table: Generic Register Descriptor Definition* 
for more information, including a list of valid values and their meanings.

*RegisterBitWidth* evaluates to an 8-bit integer that specifies the number
of bits in the register. The 8-bit field DescriptorName. \_RBW is
automatically created in order to refer to this portion of the resource
descriptor. See the \_RBW definition in 
*Table: Generic Register Descriptor Definition* for more information.

*RegisterBitOffset* evaluates to an 8-bit integer that specifies the
offset in bits from the start of the register indicated by
RegisterAddress. The 8-bit field DescriptorName. \_RBO is automatically
created in order to refer to this portion of the resource descriptor.
See the \_RBO definition in 
*Table: Generic Register Descriptor Definition* for more information.

*RegisterAddress* evaluates to a 64-bit integer that specifies the
register address. The 64-bit field DescriptorName. \_ADR is
automatically created in order to refer to this portion of the resource
descriptor. See the \_ADR definition in 
*Table: Generic Register Descriptor Definition* for more information.

*AccessSize* evaluates to an 8-bit integer that specifies the size of data
values used when accessing the address space as follows::

  0 - Undefined (legacy)
  1 - Byte access
  2 - Word access
  3 - DWord access  
  4 - QWord access

The 8-bit field DescriptorName. \_ASZ is automatically created in order
to refer to this portion of the resource descriptor. See the \_ASZ
definition in the 
*Generic Register Resource Descriptor* for more information.
For backwards compatibility, the AccesSize parameter is optional when
invoking the Register macro. If the AccessSize parameter is not supplied
then the AccessSize field will be set to zero. In this case, OSPM will
assume the access size.

*DescriptorName* is an optional argument that specifies a name for an
integer constant that will be created in the current scope that contains
the offset of this resource descriptor within the current resource
template buffer. The predefined descriptor field names may be appended
to this name to access individual fields within the descriptor via the
Buffer Field operators.

**Description**

The Register macro evaluates to a buffer that contains a generic register resource descriptor. 
For the format of the buffer see :numref:`register-generic-register-resource-descriptor-macro`. 
This macro is designed to be used inside of a :ref:`resourcetemplate-resource-to-buffer-conversion-macro`.


.. _release-release-a-mutex-synchronization-object:

Release (Release a Mutex Synchronization Object)
##################################################

**Syntax**::

  Release (SyncObject)

**Arguments**

*SynchObject* must be a mutex synchronization object.

**Description**

If the mutex object is owned by the current invocation, ownership for
the Mutex is released once. It is fatal to release ownership on a Mutex
unless it is currently owned. A Mutex must be totally released before an
invocation completes.


.. _reset-reset-an-event-synchronization-object:

Reset (Reset an Event Synchronization Object)
##############################################

**Syntax**::

  Reset (SyncObject)

**Arguments**

*SynchObject* must be an Event synchronization object.

**Description**

This operator is used to reset an event synchronization object to a
non-signaled state. See also the Wait and Signal function operator
definitions.


.. _resourcetemplate-resource-to-buffer-conversion-macro:

ResourceTemplate (Resource To Buffer Conversion Macro)
#######################################################

**Syntax**::

  ResourceTemplate() {ResourceMacroList} => Buffer

**Description**

For a full definition of the ResourceTemplateTerm macro, see :numref:`asl-resource-templates`.


.. _return-return-from-method-execution:

Return (Return from Method Execution)
#######################################

**Syntax**::

  Return
  Return ()
  Return (Arg)

**Arguments**

Arg is optional and can be any valid object or reference.

**Description**

Returns control to the invoking control method, optionally returning a
copy of the object named in Arg. If no Arg object is specified, a
Return(Zero) is generated by the ASL compiler.

.. Note:: In the absence of an explicit Return () statement, the return value to the caller is undefined.


.. _revision-constant-revision-integer:

Revision (Constant Revision Integer)
#####################################

**Syntax**::

  Revision => Integer

**Description**

The Revision operator returns an Integer containing the current revision
of the AML interpreter. Writes to this object are not allowed.


.. _scope-open-named-scope:

Scope (Open Named Scope)
#########################

**Syntax**::

  Scope (Location) {ObjectList}

**Arguments**

Opens and assigns a base namespace scope to a collection of objects. All
object names defined within the scope are created relative to Location.
Note that Location does not have to be below the surrounding scope, but
can refer to any location within the namespace. The Scope term itself
does not create objects, but only locates objects within the namespace;
the actual objects are created by other ASL terms.

**Description**

The object referred to by Location must already exist in the namespace
and be one of the following object types that has a namespace scope
associated with it:

-  A predefined scope such as: **\ (root), \_SB, \GPE, \_PR, \_TZ,** etc.
-  Device
-  Processor
-  Thermal Zone
-  Power Resource

The Scope term alters the current namespace location to the existing
Location. This causes the defined objects within TermList to be created
relative to this new location in the namespace.

The object list is encoded as TermList, so that rather than describing a
static object list, it is possible to describe a dynamic object list
according to the system settings. See ":ref:`definition-block-loading` .

.. Note:: When creating secondary SSDTs, it is often required to use the
   Scope operator to change the namespace location in order create objects
   within some part of the namespace that has been defined by the main
   DSDT. Use the External operator to declare the scope location so that
   the ASL compiler will not issue an error for an undefined Location.*

**Examples**

The following example ASL code uses the Scope operator and creates
several objects::

    Scope (\PCI0)
   {
      Name (X, 3)
      Scope (\)
      {
        Method (RQ) {Return (0)}
      }
      Name (^Y, 4)
   }
 
The created objects are placed in the ACPI namespace as shown::

   \\PCI0.X
   \\RQ
   \\Y

The following example shows the use of External in conjunction with Scope within an SSDT::
 
   DefinitionBlock ("ssdt.aml", "SSDT", 2, "X", "Y", 0x00000001)
   {
      External (\_SB.PCI0, DeviceObj)
      Scope (\_SB.PCI0)
      {
      }
   }


.. _shiftleft-integer-shift-left:

ShiftLeft (Integer Shift Left)
#################################

**Syntax**::

  ShiftLeft (Source, ShiftCount, Result) => Integer
  Result = Source << shiftcount => Integer
  Result <<= shiftcount => Integer

**Arguments**

*Source* and *ShiftCount* are evaluated as Integers.

**Description**

Source is shifted left with the least significant bit zeroed ShiftCount
times. The result is optionally stored into Result.


.. _shiftright-integer-shift-right:

ShiftRight (Integer Shift Right)
#################################

**Syntax**::

  ShiftRight (Source, ShiftCount, Result) => Integer
  Result = Source >> ShiftCount => Integer
  Result >>= ShiftCount => Integer

**Arguments**

*Source* and *ShiftCount* are evaluated as Integers.

**Description**

Source is shifted right with the most significant bit zeroed ShiftCount
times. The result is optionally stored into Result.


.. _signal-signal-a-synchronization-event:

Signal (Signal a Synchronization Event)
########################################

**Syntax**::

  Signal (SyncObject)

**Arguments**

*SynchObject* must be an Event synchronization object.

**Description**

The Event object is signaled once, allowing one invocation to acquire
the event.


.. _sizeof-get-data-object-size:

SizeOf (Get Data Object Size)
##############################

**Syntax**::

  SizeOf (ObjectName) => Integer

Arguments

*ObjectName* must be a buffer, string or package object.

**Description**

Returns the size of a buffer, string, or package data object.

For a buffer, it returns the size in bytes of the data. For a string, it
returns the size in bytes of the string, not counting the trailing NULL.
For a package, it returns the number of elements. For an object
reference, the size of the referenced object is returned. Other data
types cause a fatal run-time error.


.. _sleep-milliseconds-sleep:

Sleep (Milliseconds Sleep)
###########################

**Syntax**::

  Sleep (MilliSeconds)

**Arguments**

The Sleep term is used to implement long-term timing requirements.
Execution is delayed for at least the required number of milliseconds.

**Description**

The implementation of Sleep is to round the request up to the closest
sleep time supported by the OS and relinquish the processor.


.. _spiserialbusv2-spi-serial-bus-connection-resource-descriptor-version-2-macro:

SPISerialBusV2 (SPI Serial Bus Connection Resource Descriptor (Version 2) Macro)
#################################################################################

**Syntax**::

  SPISerialBusV2 (DeviceSelection, DeviceSelectionPolarity, WireMode, DataBitLength, SlaveMode, ConnectionSpeed, 
  ClockPolarity, ClockPhase,   ResourceSource, ResourceSourceIndex, ResourceUsage, DescriptorName, Shared, VendorData)

**Arguments**

*DeviceSelection* is the device selection value. This value may refer to a
chip-select line, GPIO line or other line selection mechanism. \_ADR is
automatically created to refer to this portion of the resource
descriptor.

*DeviceSelectionPolarity* is an optional argument and can be either
PolarityHigh or PolarityLow to indicate that the device is active.
PolarityLow is the default. The bit field \_DPL is automatically created
to refer to this portion of the resource descriptor.

*WireMode* is an optional argument and can be either ThreeWireMode or
FourWireMode. FourWireMode is the default. The bit field name \_MOD is
automatically created to refer to this portion of the resource
descriptor.

*DataBitLength* is the size, in bits, of the smallest transfer unit for
this connection. \_LEN is automatically created to refer to this portion
of the resource descriptor.

*SlaveMode* is an optional argument and can be either ControllerInitiated
or DeviceInitiated. ControllerInitiated is the default. The bit field
name \_SLV is automatically created to refer to this portion of the
resource descriptor.

*ConnectionSpeed* is the maximum connection speed supported by this
connection, in hertz. The bit field name \_SPE is automatically created
to refer to this portion of the resource descriptor.

*ClockPolarity* can be either ClockPolarityLow or ClockPolarityHigh. \_POL
is automatically created to refer to this portion of the resource
descriptor.

*ClockPhase* can be either ClockPhaseFirst or ClockPhaseSecond. \_PHA is
automatically created to refer to this portion of the resource
descriptor.

*ResourceSource* is a string which uniquely identifies the SPI bus
controller referred to by this descriptor. ResourceSource can be a
fully-qualified name, a relative name or a name segment that utilizes
the namespace search rules.

*ResourceSourceIndex* is an optional argument and is assumed to be 0 for
this revision.

*ResourceUsage* is an optional argument and is assumed to be
ResourceConsumer for this revision.DescriptorName is an optional
argument that specifies a name for an integer constant that will be
created in the current scope that contains the offset of this resource
descriptor within the current resource template buffer. The predefined
descriptor field names may be appended to this name to access individual
fields within the descriptor via the Buffer Field operators.

*Shared* is an optional argument and can be either *Shared* or
*Exclusive* . If not specified, *Exclusive* is assumed. The bit field
name \_SHR is automatically created to refer to this portion of the
resource descriptor.

*VendorData* is an optional argument that specifies an object to be
decoded by the OS driver. It is a RawDataBuffer. The bit field name
\_VEN is automatically created to refer to this portion of the resource
descriptor.

**Description**

The *SPISerialBusV2* macro evaluates to a buffer that contains an :ref:`spi-serial-bus-connection-resource-descriptor`. 
This macro is designed to be used inside of a :ref:`resourcetemplate-resource-to-buffer-conversion-macro`.


.. _stall-stall-for-a-short-time:

Stall (Stall for a Short Time)
###############################

**Syntax**::

  Stall (MicroSeconds)

**Arguments**

The Stall term is used to implement short-term timing requirements.
Execution is delayed for at least the required number of microseconds.

**Description**

The implementation of Stall is OS-specific, but must not relinquish
control of the processor. Because of this, delays longer than 100
microseconds must use Sleep instead of Stall.


.. _startdependentfn-start-dependent-function-resource-descriptor-macro:

StartDependentFn (Start Dependent Function Resource Descriptor Macro)
######################################################################

**Syntax**::

  StartDependentFn (CompatibilityPriority, PerformancePriority) {ResourceList}

**Arguments**

*CompatibilityPriority* indicates the relative compatibility of the
configuration specified by ResourceList relative to the PC/AT. 0 = Good,
1 = Acceptable, 2 = Sub-optimal.

*PerformancePriority* indicates the relative performance of the
configuration specified by ResourceList relative to the other
configurations. 0 = Good, 1 = Acceptable, 2 = Sub-optimal.

*ResourceList* is a list of resources descriptors which must be selected
together for this configuration.

**Description**

The StartDependentFn macro evaluates to a buffer that contains a start 
dependent function resource descriptor, which describes a group of resources 
which must be selected together. Each subsequent StartDependentFn or 
StartDependentFnNoPri resource descriptor introduces a new choice of resources 
for configuring the device, with the last choice terminated with an EndDependentFn 
resource descriptor. The format of the start dependent function resource descriptor 
can be found in :numref:`start-dependent-functions-descriptor`. This macro generates the 
two-byte form of the resource descriptor, and is designed to be used inside of a :ref:`resourcetemplate-resource-to-buffer-conversion-macro`.


.. _startdependentfnnopri-start-dependent-function-resource-descriptor-macro:

StartDependentFnNoPri (Start Dependent Function Resource Descriptor Macro)
###########################################################################

**Syntax**::

  StartDependentFnNoPri() {ResourceList}

**Description**

The StartDependentFnNoPri macro evaluates to a buffer that contains a start 
dependent function resource descriptor, which describes a group of resources 
which must be selected together. Each subsequent StartDependentFn or 
StartDependentFnNoPri resource descriptor introduces a new choice of resources 
for configuring the device, with the last choice terminated with an EndDependentFn 
resource descriptor. The format of the start dependent function resource descriptor 
can be found in :numref:`start-dependent-functions-descriptor`. This macro generates the one-byte form of 
the resource descriptor, and is designed to be used inside of a :ref:`resourcetemplate-resource-to-buffer-conversion-macro`.

This is similar to *StartDependentFn* with both CompatibilityPriority 
and PerformancePriority set to 1, but is one byte shorter.


.. _store-store-an-object:

Store (Store an Object)
########################

**Syntax**::

  Store (Source, Destination) => DataRefObject Destination = Source => DataRefObject

**Arguments**

This operation evaluates Source, converts it to the data type of
Destination, and writes the result into Destination. For information on
automatic data-type conversion, see :numref:`asl-data-types`

**Description**

Stores to OperationRegion Field data types may relinquish the processor
depending on the address space.

All stores (of any type) to the constant Zero, constant One, or constant
Ones object are not allowed. Stores to read-only objects are fatal. The
execution result of the operation depends on the type of Destination.
For any type other than an operation region field, the execution result
is the same as the data written to Destination. For operation region
fields with an AccessType of ByteAcc, WordAcc, DWordAcc, QWordAcc or
AnyAcc, the execution result is the same as the data written to
Destination as in the normal case, but when the AccessType is BufferAcc,
the operation region handler may modify the data when it is written to
the Destination so that the execution result contains modified data.

**Example**

The following example creates the name CNT that references an integer
data object with the value 5 and then stores CNT to Local0. After the
Store operation, Local0 is an integer object with the value 5::

   Name (CNT, 5)
   Store (CNT, Local0)


.. _subtract-integer-subtract:

Subtract (Integer Subtract)
############################

**Syntax**::

  Subtract ( Minuend, Subtrahend, Result ) => Integer
  Result = Minuend - Subtrahend => Integer
  Result -= Subtrahend => Integer

**Arguments**

Minuend and Subtrahend are evaluated as Integers.

**Description**

Subtrahend is subtracted from Minuend, and the result is optionally
stored into Result. Underflow conditions are ignored and the result
simply loses the most significant bits.


.. _switch-select-code-to-execute-based-on-expression:

Switch (Select Code To Execute Based On Expression)
####################################################

**Syntax**::

  Switch (Expression) {CaseTermList}

**Arguments**

Expression is an ASL expression that evaluates to an Integer, String or
Buffer.

**Description**

The Switch, Case and Default statements help simplify the creation of
conditional and branching code. The Switch statement transfers control
to a statement within the enclosed body of executable ASL code

If the Case Value is an Integer, Buffer or String, then control passes
to the statement that matches the value of Switch (Expression). If the
Case value is a Package, then control passes if any member of the
package matches the Switch (Value) The Switch CaseTermList can include
any number of Case instances, but no two Case Values (or members of a
Value, if Value is a Package) within the same Switch statement can have
the same value.

Execution of the statement body begins at the selected TermList and
proceeds until the TermList end of body or until a Break or Continue
statement transfers control out of the body.

The Default statement is executed if no Case Value matches the value of
Switch (expression). If the Default statement is omitted, and no Case
match is found, none of the statements in the Switch body are executed.
There can be at most one Default statement. The Default statement can
appear anywhere in the body of the Switch statement.

A Case or Default term can only appear inside a Switch statement. Switch
statements can be nested. (Compatibility Note) The Switch, Case, and
Default terms were first introduced in ACPI 2.0. However, their
implementation is backward compatible with ACPI 1.0 AML interpreters.

**Example**

Use of the Switch statement usually looks something like this::

   Switch (expression)
   {
      Case (value) {
         Statements executed if Lequal (expression, value)
      }
      Case (Package () {value, value, value}) {
         Statements executed if Lequal (expression, any value in package)
      }
      Default {
         Statements executed if expression does not equal any case constant-expression
   }
   }

.. Note:: **Compiler Note:** The following example demonstrates how the Switch statement should be translated into ACPI 1.0-compatible AML::

     Switch (Add (ABCD( ),1)
     {
        Case (1) {
           ...statements1...
        }
        Case (Package () {4,5,6}) {
           ...statements2...
        }
        Default {
           ...statements3...
        }
     }

   is translated as::

     Name (_T_I, 0) // Create Integer temporary variable for result
     While (One)
     {
        Store (Add (ABCD (), 1), \_T_I)
        If (LEqual (_T_I, 1)) {
           ...statements1...
        }
        Else {
        If (LNotEqual (Match (Package () {4, 5, 6}, MEQ, \_T_I, MTR, 0, 0), Ones)) {
           ...statements2...
        }
        Else {
           ...statements3...
        }
        Break
     }

The While (One) is emitted to enable the use of Break and Continue
within the Switch statement. Temporary names emitted by the ASL compiler
should appear at the top level of the method, since the Switch statement
could appear within a loop and thus attempt to create the name more than
once.

Note: If the ASL compiler is unable to determine the type of the
expression, then it will generate a warning and assume a type of
Integer. The warning will indicate that the code should use one of the
type conversion operators (Such as ToInteger, ToBuffer, ToDecimalString
or ToHexString). Caution: Some of these operators are defined starting
with ACPI 2.0 and as such may not be supported by ACPI 1.0b compatible
interpreters.

For example::

   Switch (ABCD ()) // Cannot determine the type because methods can return anything.
   {
      ...case statements...
   }

will generate a warning and the following code::

   Name (_T_I, 0)
   Store (ABCD (), \_T_I)

To remove the warning, the code should be::

   Switch (ToInteger (ABCD ()))
   {
      ...case statements...
   }


.. _thermalzone-declare-thermal-zone:

ThermalZone (Declare Thermal Zone)
###################################

**Syntax**::

  ThermalZone (ThermalZoneName) {TermList}

**Arguments**

Declares a Thermal Zone object named ThermalZoneName. ThermalZone opens
a name scope.

Each use of a ThermalZone term declares one thermal zone in the system.
Each thermal zone in a system is required to have a unique
ThermalZoneName.

**Description**

A thermal zone may be declared in the namespace anywhere within the
\\_SB scope. For compatibility with operating systems implementing ACPI
1.0, a thermal zone may also be declared under the \\_TZ scope. An
ACPI-compatible namespace may define Thermal Zone objects in either the
\\_SB or \\_TZ scope but not both.

For example ASL code that uses a ThermalZone statement, see :numref:`thermal-management`

The thermal object list is encoded as TermList, so that rather than
describing a static thermal object list, it is possible to describe a
dynamic thermal object list according to the system settings. 
See ":ref:`definition-block-loading`".


.. _timer-get-64-bit-timer-value:

Timer (Get 64-Bit Timer Value)
###############################

**Syntax**::

  Timer => Integer

**Description**

The timer opcode returns a monotonically increasing value that can be
used by ACPI methods to measure time passing, this enables speed
optimization by allowing AML code to mark the passage of time
independent of OS ACPI interpreter implementation.

The Sleep opcode can only indicate waiting for longer than the time
specified.

The value resulting from this opcode is 64 bits. It is monotonically
increasing, but it is not guaranteed that every result will be unique,
i.e. two subsequent instructions may return the same value. The only
guarantee is that each subsequent evaluation will be greater-than or
equal to the previous ones.

The period of this timer is 100 nanoseconds. While the underlying
hardware may not support this granularity, the interpreter will do the
conversion from the actual timer hardware frequency into 100 nanosecond
units.

Users of this opcode should realize that a value returned only
represents the time at which the opcode itself executed. There is no
guarantee that the next opcode in the instruction stream will execute in
any particular time bound.

The OSPM can implement this using the ACPI Timer and keep track of
overrun. Other implementations are possible. This provides abstraction
away from chipset differences

.. Note:: **Compatibility Note** New for ACPI 3.0


.. _tobcd-convert-integer-to-bcd:

ToBCD (Convert Integer to BCD)
###############################

**Syntax**::

  ToBCD (Value, Result) => Integer

**Arguments**

*Value* is evaluated as an integer

**Description**

The ToBCD operator is used to convert Value from a numeric (Integer)
format to a BCD format and optionally store the numeric value into
Result.


.. _tobuffer-convert-data-to-buffer:

ToBuffer (Convert Data to Buffer)
##################################

**Syntax**::

  ToBuffer (Data, Result)  => Buffer

**Arguments**

*Data* must be an Integer, String, or Buffer data type.

**Description**

Data is converted to buffer type and the result is optionally stored
into Result. If Data is an integer, it is converted into n bytes of
buffer (where n is 4 if the definition block has defined integers as 32
bits or 8 if the definition block has defined integers as 64 bits as
indicated by the Definition Block table header's Revision field), taking
the least significant byte of integer as the first byte of buffer. If
Data is a buffer, no conversion is performed. If Data is a string, each
ASCII string character is copied to one buffer byte, including the
string null terminator. A null (zero-length) string will be converted to
a zero-length buffer.


.. _todecimalstring-convert-data-to-decimal-string:

ToDecimalString (Convert Data to Decimal String)
#################################################

**Syntax**::

  ToDecimalString (Data, Result) => String

**Arguments**

Data must be an Integer, String, or Buffer data type.

**Description**

Data is converted to a decimal string, and the result is optionally
stored into Result. If Data is already a string, no action is performed.
If Data is a buffer, it is converted to a string of decimal values
separated by commas. (Each byte of the buffer is converted to a single
decimal value.) A zero-length buffer will be converted to a null
(zero-length) string.


.. _tohexstring-convert-data-to-hexadecimal-string:

ToHexString (Convert Data to Hexadecimal String)
##################################################

**Syntax**::

  ToHexString (Data, Result) => String

**Arguments**

Data must be an Integer, String, or Buffer data type.

**Description**

Data is converted to a hexadecimal string, and the result is optionally
stored into Result. If Data is already a string, no action is performed.
If Data is a buffer, it is converted to a string of hexadecimal values
separated by commas. A zero-length buffer will be converted to a null
(zero-length) string.


.. _tointeger-convert-data-to-integer:

ToInteger (Convert Data to Integer)
####################################

**Syntax**::

  ToInteger (Data, Result) => Integer

**Arguments**

Data must be an Integer, String, or Buffer data type.

**Description**

Data is converted to integer type and the result is optionally stored
into Result. If Data is a string, it must be either a decimal or
hexadecimal numeric string (in other words, prefixed by "0x") and the
value must not exceed the maximum of an integer value. If the value is
exceeding the maximum, the result of the conversion is unpredictable. A
null (zero-length) string is illegal. If Data is a Buffer, the first 8
bytes of the buffer are converted to an integer, taking the first byte
as the least significant byte of the integer. A zero-length buffer is
illegal. If Data is an integer, no action is performed.


.. _topld-creates-a-_pld-buffer-object:

ToPLD (Creates a \_PLD Buffer Object)
######################################

**Syntax**::

  ToPLD (PLDKeywordList) => \_PLD Buffer Object

**Arguments**

*PLDKeywordList* is a list of *PLDKeyword* types that describe elements
of a Physical Layer Description (_PLD) buffer that can be assigned
values. The table below shows the available *PLDKeyword* types and their
assignable types. Refer to the \_PLD section for a description of the
\_PLD method object.


.. list-table:: **PLD Keywords and Assignment Types**
   :name: pld-keywords-and-assignment-types
   :class: longtable
   :widths: 30 30

   *
     - **PLDKeyword**
     - **Assignment Type**
   *
     - PLD_Revision
     - Integer
   *
     - PLD_IgnoreColor
     - Integer
   *
     - PLD_Red
     - Integer
   *
     - PLD_Green
     - Integer
   *
     - PLD_Blue
     - Integer
   *
     - PLD_Width
     - Integer
   *
     - PLD_Height
     - Integer
   *
     - PLD_UserVisible
     - Integer
   *
     - PLD_Dock
     - Integer
   *
     - PLD_Lid
     - Integer
   *
     - PLD_Panel
     - Integer or String
   *
     - PLD_VerticalPosition
     - Integer or String
   *
     - PLD_HorizontalPosition
     - Integer or String
   *
     - PLD_Shape
     - Integer or String
   *
     - PLD_GroupOrientation
     - Integer
   *
     - PLD_GroupToken
     - Integer
   *
     - PLD_GroupPosition
     - Integer
   *
     - PLD_Bay
     - Integer
   *
     - PLD_Ejectable
     - Integer
   *
     - PLD_EjectRequired
     - Integer
   *
     - PLD_CabinetNumber
     - Integer
   *
     - PLD_CardCageNumber
     - Integer
   *
     - PLD_Reference
     - Integer
   *
     - PLD_Rotation
     - Integer
   *
     - PLD_Order
     - Integer
   *
     - PLD_VeriticalOffset
     - Integer
   *
     - PLD_HorizontalOffset
     - Integer

A subset of PLDKeyword types can be assigned string values for improved
readability. Those types and their assignable values are shown in the
table below.

.. list-table:: **PLD Keywords and assignable String Values**
   :name: pld-keywords-and-assignable-string-values
   :class: longtable
   :widths: 25 75
   
   *
     - **PLDKeyword**
     - **Assignable String Values**
   *
     - PLD_Panel
     - "TOP", "BOTTOM","LEFT", "RIGHT","FRONT","BACK","UNKNOWN"
   *
     - PLD_VerticalPosition
     - "UPPER","CENTER","LOWER"
   *
     - PLD_HorizontalPosition
     - "LEFT","CENTER","RIGHT"
   *
     - PLD_Shape
     - "ROUND","OVAL","SQUARE",  "VERTICALRECTANGLE",  "HORIZONTALRECTANGLE",  "VERTICALTRAPEZOID",  "HORIZONTALTRAPEZOID",  "UNKNOWN"

**Description**

The ToPLD macro converts a list of PLDKeyword types into a \_PLD buffer
object.

**Example**

The following ASL shows an example using ToPLDto construct a \_PLD
buffer/package object::

   Name (_PLD, Package (0x01) // \_PLD: Physical Location of Device
      {
         ToPLD (
            PLD_Revision = 0x2,
            PLD_IgnoreColor = 0x1,
            PLD_Red = 0x37,
            PLD_Green = 0x44,
            PLD_Blue = 0xFF,
            PLD_Width = 0x4,
            PLD_Height = 0x19,
            PLD_UserVisible = 0x1,
            PLD_Dock = 0x0,
            PLD_Lid = 0x1,
            PLD_Panel = "TOP",
            PLD_VerticalPosition = "CENTER",
            PLD_HorizontalPosition = "RIGHT",
            PLD_Shape = "VERTICALRECTANGLE",
            PLD_GroupOrientation = 0x1,
            PLD_GroupToken = 0xA,
            PLD_GroupPosition = 0x21,
            PLD_Bay = 0x1,
            PLD_Ejectable = 0x0,
            PLD_EjectRequired = 0x1,
            PLD_CabinetNumber = 0x1E,
            PLD_CardCageNumber = 0x17,
            PLD_Reference = 0x0,
            PLD_Rotation = 0x7,
            PLD_Order = 0x3,
            PLD_VerticalOffset = 0x141,
            PLD_HorizontalOffset = 0x2C
         )
      }
   )


.. _tostring-convert-buffer-to-string:

ToString (Convert Buffer To String)
####################################

**Syntax**::

  ToString (Source, Length,*Result) => String

**Arguments**

*Source* is evaluated as a buffer. Length is evaluated as an integer data
type.

**Description**

Starting with the first byte, the contents of the buffer are copied into
the string until the number of characters specified by Length is reached
or a null (0) character is found. If Length is not specified or is Ones,
then the contents of the buffer are copied until a null (0) character is
found. If the source buffer has a length of zero, a zero length (null
terminator only) string will be created. The result is copied into the
Result.


.. _touuid-convert-string-to-uuid-macro:

ToUUID (Convert String to UUID Macro)
######################################

**Syntax**::

  ToUUID (AsciiString)  => Buffer

**Arguments**

*AsciiString* is evaluated as a String data type.

**Description**

This macro will convert an ASCII string to a 128-bit buffer. The string
must have the following format::

  aabbccdd-eeff-gghh-iijj-kkllmmnnoopp

where aa - pp are one byte hexadecimal numbers, made up of hexadecimal digits. The resulting buffer has the format shown in the following table:

.. list-table:: **UUID Buffer Format**
   :name: uuid-buffer-format
   :class: longtable
   :widths: 15 25

   *
     - **String**
     - **Offset In Buffer**
   *
     - aa
     - 3
   *
     - bb
     - 2
   *
     - cc
     - 1
   *
     - dd
     - 0
   *
     - ee
     - 5
   *
     - ff
     - 4
   *
     - gg
     - 7
   *
     - hh
     - 6
   *
     - ii
     - 8
   *
     - jj
     - 9
   *
     - kk
     - 10
   *
     - ll
     - 11
   *
     - mm
     - 12
   *
     - nn
     - 13
   *
     - oo
     - 14
   *
     - pp
     - 15

.. Note:: **Compatibility Note:** New for ACPI 3.0


.. _uartserialbusv2-uart-serial-bus-connection-resource-descriptor-version-2-macro:

UARTSerialBusV2 (UART Serial Bus Connection Resource Descriptor Version 2 Macro)
###################################################################################

**Syntax**::

  UARTSerialBusV2 (InitialBaudRate, BitsPerByte, StopBits, LinesInUse, IsBigEndian, Parity, FlowControl, ReceiveBufferSize, 
  TransmitBufferSize, ResourceSource, ResourceSourceIndex, ResourceUsage, DescriptorName, Shared, VendorData)

**Arguments**

*InitialBaudRate* evaluates to a 32-bit integer that specifies the default
or initial connection speed in bytes per second that the device
supports. The bit field \_SPE is automatically created to refer to this
portion of the resource descriptor.

*BitsPerByte* is an optional argument that specifies whether five bits
(DataBitsFive), six bits (DataBitsSix), seven bits (DataBitsSeven),
eight bits (DataBitsEight) or nine bits (DataBitsNine) contain data
during transfer of a single packet or character. DataBitsEight is the
default. The bit field DescriptorName._LEN is automatically created to
refer to this portion of the resource descriptor.

*StopBits* is an optional argument that specifies whether there are two
bits (StopBitsTwo), one and a half bits (StopBitsOnePlusHalf), one bit
(StopBitsOne) or no bits (StopBitsZero) used to signal the end of a
packet or character. StopBitsOne is the default. The bit field \_STB is
automatically created to refer to this portion of the resource
descriptor.

*LinesInUse* evaluates to an integer representing 8 1-bit flags
representing the presence ('1') or absence ('0') of a particular line.
The bit field \_LIN is automatically created to refer to this portion of
the resource descriptor.

.. list-table:: **UART Serial Bus Connection Resource Descriptor - Version 2 Macro**
   :name: UARTSerialBusV2-table
   :class: longtable
   :widths: 20 40

   *
     - **Bit Mask**
     - **UART Line**
   *
     - Bit 7 (0x80)
     - Request To Send (RTS)
   *
     - Bit 6 (0x40)
     - Clear To Send (CTS)
   *
     - Bit 5 (0x20)
     - Data Terminal Ready (DTR)
   *
     - Bit 4 (0x10)
     - Data Set Ready (DSR)
   *
     - Bit 3 (0x08)
     - Ring Indicator (RI)
   *
     - Bit 2 (0x04)
     - Data Carrier Detect (DTD)
   *
     - Bit 1 (0x02)
     - Reserved. Must be 0.
   *
     - Bit 0 (0x01)
     - Reserved. Must be 0.

*IsBigEndian* is an optional argument that specifies whether the device is
expecting big endian (BigEndian) or little endian (LittleEndian) data
formats. LittleEndian is the default. The bit field \_END is
automatically created to refer to this portion of the resource
descriptor.

*Parity* is an optional argument that specifies whether the type of parity
bits included after the data in a packet are to be interpreted as space
parity (ParityTypeSpace), mark parity (ParityTypeMark), odd parity
(ParityTypeOdd), even parity (ParityTypeEven) or no parity
(ParityTypeNone). ParityTypeNone is the default. The bit field PAR is
automatically created to refer to this portion of the resource
descriptor.

*FlowControl* is an optional argument that specifies whether there is
hardware-based flow control (FlowControlHardware), software-based flow
control (FlowControlXON) or no flow control (FlowControlNone) used when
communicating with the device. FlowControlNone is the default. The bit
field_FLC is automatically created to refer to this portion of the
resource descriptor.

*ReceiveBufferSize* evaluates to a 16-bit integer that specifies the upper
limit in bytes of the receive buffer that can be optimally utilized
while communicating with this device. The bit field_RXL is automatically
created to refer to this portion of the resource descriptor.

*TransmitBufferSize* evaluates to a 16-bit integer that specifies the
upper limit in bytes of the transmit buffer that can be optimally
utilized while communicating with this device. The bit field \_TXL is
automatically created to refer to this portion of the resource
descriptor.

*ResourceSource* is a string which uniquely identifies the UART bus
controller referred to by this descriptor. ResourceSource can be a
fully-qualified name, a relative name or a name segment that utilizes
the namespace search rules.

*ResourceSourceIndex* is an optional argument and is assumed to be 0 for
this revision.

*ResourceUsage* is an optional argument and is assumed to be
ResourceConsumer for this revision.

*DescriptorName* is an optional argument that specifies a name for an
integer constant that will be created in the current scope that contains
the offset of this resource descriptor within the current resource
template buffer. The predefined descriptor field names may be appended
to this name to access individual fields within the descriptor via the
Buffer Field operators.

*Shared* is an optional argument and can be either Shared or Exclusive.
If not specified, Exclusive is assumed. The bit field name \_SHR is
automatically created to refer to this portion of the resource
descriptor.

*VendorData* is an optional argument that specifies an object to be
decoded by the OS driver. It is a RawDataBuffer. The bit field name
\_VEN is automatically created to refer to this portion of the resource
descriptor.

**Description**

The UARTSerialBusV2 macro evaluates to a buffer that contains a :ref:`UARTSerialBusV2-table`. 
This macro is designed to be used inside of a :ref:`resourcetemplate-resource-to-buffer-conversion-macro`.


.. _unicode-string-to-unicode-conversion-macro:

Unicode (String To Unicode Conversion Macro)
#############################################

**Syntax**::

  Unicode (String)  => Buffer

**Arguments**

This macro will convert a string to a Unicode (UTF-16) string contained
in a buffer. The format of the Unicode string is 16 bits per character,
with a 16-bit null terminator.


.. _vendorlong-long-vendor-resource-descriptor:

VendorLong (Long Vendor Resource Descriptor)
#############################################

**Syntax**::

  VendorLong (DescriptorName) {VendorByteList}

**Arguments**

*DescriptorName* is an optional argument that specifies a name for an
integer constant that will be created in the current scope that contains
the offset of this resource descriptor within the current resource
template buffer.

*VendorByteList* evaluates to a comma-separated list of 8-bit integer
constants, where each byte is added verbatim to the body of the
VendorLong resource descriptor. A maximum of n bytes can be specified.
UUID and UUID specific descriptor subtype are part of the
VendorByteList.

**Description**

The VendorLong macro evaluates to a buffer that contains a vendor-defined resource descriptor. 
The long form of the vendor-defined resource descriptor can be found in :numref:`vendor-defined-descriptor-type1`. 
This macro is designed to be used inside of a :ref:`resourcetemplate-resource-to-buffer-conversion-macro`.

This is similar to *VendorShort*, except that the number of allowed bytes in VendorByteList is 65,533 (instead of 7).


.. _vendorshort-short-vendor-resource-descriptor:

VendorShort (Short Vendor Resource Descriptor)
###############################################

**Syntax**::

  VendorShort (DescriptorName) {VendorByteList}

**Arguments**

*DescriptorName* is an optional argument that specifies a name for an
integer constant that will be created in the current scope that contains
the offset of this resource descriptor within the current resource
template buffer.

**Description**

The VendorShort macro evaluates to a buffer that contains a vendor-defined resource descriptor. \
The short form of the vendor-defined resource descriptor can be found in :numref:`vendor-defined-descriptor-type0`. 
This macro is designed to be used inside of a :ref:`resourcetemplate-resource-to-buffer-conversion-macro`.

This is similar to *VendorLong*, except that the number of allowed bytes in VendorByteList is 7 (instead of 65,533).


.. _wait-wait-for-a-synchronization-event:

Wait (Wait for a Synchronization Event)
########################################

**Syntax**::

  Wait (SyncObject, TimeoutValue) => Boolean

**Arguments**

*SynchObject* must be an event synchronization object. TimeoutValue is
evaluated as an Integer. The calling method blocks while waiting for the
event to be signaled.

**Description**

The pending signal count is decremented. If there is no pending signal
count, the processor is relinquished until a signal count is posted to
the Event or until at least TimeoutValue milliseconds have elapsed.

This operation returns a non-zero value if a timeout occurred and a
signal was not acquired. A TimeoutValue of 0xFFFF (or greater) indicates
that there is no time out and the operation will wait indefinitely.


.. _while-conditional-loop:

While (Conditional Loop)
#########################

**Syntax**::

  While (Predicate) {TermList}

**Arguments**

*Predicate* is evaluated as an integer.

**Description**

If the Predicate is non-zero, the list of terms in TermList is executed.
The operation repeats until the Predicate evaluates to zero.

Note: Creation of a named object more than once in a given scope is not
allowed. As such, unconditionally creating named objects within a
While loop must be avoided. A fatal error will be generated on the
second iteration of the loop, during the attempt to create the same
named object a second time.


.. _wordbusnumber-word-bus-number-resource-descriptor-macro:

WordBusNumber (Word Bus Number Resource Descriptor Macro)
##########################################################

**Syntax**::

  WordBusNumber (ResourceUsage, IsMinFixed, IsMaxFixed, Decode, AddressGranularity, AddressMinimum, AddressMaximum,
  AddressTranslation, RangeLength, ResourceSourceIndex, ResourceSource, DescriptorName)

**Arguments**

*ResourceUsage* specifies whether the bus range is consumed by this device
(ResourceConsumer) or passed on to child devices (ResourceProducer). If
nothing is specified, then ResourceConsumer is assumed.

*IsMinFixed* specifies whether the minimum address of this bus number
range is fixed (MinFixed) or can be changed (MinNotFixed). If nothing is
specified, then MinNotFixed is assumed. The 1-bit field DescriptorName.
\_MIF is automatically created to refer to this portion of the resource
descriptor, where '1' is MinFixed and '0' is MinNotFixed.

*IsMaxFixed* specifies whether the maximum address of this bus number
range is fixed (MaxFixed) or can be changed (MaxNotFixed). If nothing is
specified, then MaxNotFixed is assumed. The 1-bit field DescriptorName.
\_MAF is automatically created to refer to this portion of the resource
descriptor, where '1' is MaxFixed and '0' is MaxNotFixed.

*Decode* specifies whether or not the device decodes the bus number range
using positive (PosDecode) or subtractive (SubDecode) decode. If nothing
is specified, then PosDecode is assumed. The 1-bit field DescriptorName.
\_DEC is automatically created to refer to this portion of the resource
descriptor, where '1' is SubDecode and '0' is PosDecode.

*AddressGranularity* evaluates to a 16-bit integer that specifies the
power-of-two boundary (- 1) on which the bus number range must be
aligned. The 16-bit field DescriptorName. \_GRA is automatically created
to refer to this portion of the resource descriptor.

*AddressMinimum* evaluates to a 16-bit integer that specifies the lowest
possible bus number for the bus number range. The value must have '0' in
all bits where the corresponding bit in AddressGranularity is '1'. For
bridge devices which translate addresses, this is the address on the
secondary bus. The 16-bit field DescriptorName._MIN is automatically
created to refer to this portion of the resource descriptor.

*AddressMaximum* evaluates to a 16-bit integer that specifies the highest
possible bus number for the bus number range. The value must have '0' in
all bits where the corresponding bit in AddressGranularity is '1'. For
bridge devices which translate addresses, this is the address on the
secondary bus. The 16-bit field DescriptorName._MAX is automatically
created to refer to this portion of the resource descriptor.

*AddressTranslation* evaluates to a 16-bit integer that specifies the
offset to be added to a secondary bus bus number which results in the
corresponding primary bus bus number. For all non-bridge devices or
bridges which do not perform translation, this must be '0'. The 16-bit
field DescriptorName._TRA is automatically created to refer to this
portion of the resource descriptor.

*RangeLength* evaluates to a 16-bit integer that specifies the total
number of bus numbers decoded in the bus number range. The 16-bit field
DescriptorName. \_LEN is automatically created to refer to this portion
of the resource descriptor.

*ResourceSourceIndex* is an optional argument which evaluates to an 8-bit
integer that specifies the resource descriptor within the object
specified by ResourceSource. If this argument is specified, the
ResourceSource argument must also be specified.

*ResourceSource* is an optional argument which evaluates to a string
containing the path of a device which produces the pool of resources
from which this I/O range is allocated. If this argument is specified,
but the ResourceSourceIndex argument is not specified, a zero value is
assumed.

*DescriptorName* is an optional argument that specifies a name for an
integer constant that will be created in the current scope that contains
the offset of this resource descriptor within the current resource
template buffer. The predefined descriptor field names may be appended
to this name to access individual fields within the descriptor via the
Buffer Field operators.

**Description**

The WordBusNumber macro evaluates to a buffer that contains a 16-bit 
bus-number resource descriptor. The format of the 16-bit bus number 
resource descriptor can be found in :numref:`word-address-space-descriptor`. 
This macro is designed to be used inside of a :ref:`resourcetemplate-resource-to-buffer-conversion-macro`.


.. _wordio-word-io-resource-descriptor-macro:

WordIO (Word IO Resource Descriptor Macro)
###########################################

**Syntax**::

  WordIO (ResourceUsage, IsMinFixed, IsMaxFixed, Decode, ISARanges, AddressGranularity, AddressMinimum, AddressMaximum,
  AddressTranslation, RangeLength, ResourceSourceIndex, ResourceSource, DescriptorName, TranslationType, TranslationDensity)

**Arguments**

*ResourceUsage* specifies whether the I/O range is consumed by this device
(ResourceConsumer) or passed on to child devices (ResourceProducer). If
nothing is specified, then ResourceConsumer is assumed.

*IsMinFixed* specifies whether the minimum address of this I/O range is
fixed (MinFixed) or can be changed (MinNotFixed). If nothing is
specified, then MinNotFixed is assumed. The 1-bit field DescriptorName.
\_MIF is automatically created to refer to this portion of the resource
descriptor, where '1' is MinFixed and '0' is MinNotFixed.

*IsMaxFixed* specifies whether the maximum address of this I/O range is
fixed (MaxFixed) or can be changed (MaxNotFixed). If nothing is
specified, then MaxNotFixed is assumed. The 1-bit field DescriptorName.
\_MAF is automatically created to refer to this portion of the resource
descriptor, where '1' is MaxFixed and '0' is MaxNotFixed.

*Decode* specifies whether or not the device decodes the I/O range using
positive (PosDecode) or subtractive (SubDecode) decode. If nothing is
specified, then PosDecode is assumed. The 1-bit field DescriptorName.
\_DEC is automatically created to refer to this portion of the resource
descriptor, where '1' is SubDecode and '0' is PosDecode.

*ISARanges* specifies whether the I/O ranges specifies are limited to
valid ISA I/O ranges (ISAOnly), valid non-ISA I/O ranges (NonISAOnly) or
encompass the whole range without limitation (EntireRange). The 2-bit
field DescriptorName._RNG is automatically created to refer to this
portion of the resource descriptor, where '1' is NonISAOnly, '2' is
ISAOnly and '0' is EntireRange.

*AddressGranularity* evaluates to a 16-bit integer that specifies the
power-of-two boundary (- 1) on which the I/O range must be aligned. The
16-bit field DescriptorName. \_GRA is automatically created to refer to
this portion of the resource descriptor.

*AddressMinimum* evaluates to a 16-bit integer that specifies the lowest
possible base address of the I/O range. The value must have '0' in all
bits where the corresponding bit in AddressGranularity is '1'. For
bridge devices which translate addresses, this is the address on the
secondary bus. The 16-bit field DescriptorName._MIN is automatically
created to refer to this portion of the resource descriptor.

*AddressMaximum* evaluates to a 16-bit integer that specifies the highest
possible base address of the I/O range. The value must have '0' in all
bits where the corresponding bit in AddressGranularity is '1'. For
bridge devices which translate addresses, this is the address on the
secondary bus. The 16-bit field DescriptorName._MAX is automatically
created to refer to this portion of the resource descriptor.

*AddressTranslation* evaluates to a 16-bit integer that specifies the
offset to be added to a secondary bus I/O address which results in the
corresponding primary bus I/O address. For all non-bridge devices or
bridges which do not perform translation, this must be '0'. The 16-bit
field DescriptorName._TRA is automatically created to refer to this
portion of the resource descriptor.

*RangeLength* evaluates to a 16-bit integer that specifies the total
number of bytes decoded in the I/O range. The 16-bit field
DescriptorName. \_LEN is automatically created to refer to this portion
of the resource descriptor.

*ResourceSourceIndex* is an optional argument which evaluates to an 8-bit
integer that specifies the resource descriptor within the object
specified by ResourceSource. If this argument is specified, the
ResourceSource argument must also be specified.

*ResourceSource* is an optional argument which evaluates to a string
containing the path of a device which produces the pool of resources
from which this I/O range is allocated. If this argument is specified,
but the ResourceSourceIndex argument is not specified, a zero value is
assumed.

*DescriptorName* is an optional argument that specifies a name for an
integer constant that will be created in the current scope that contains
the offset of this resource descriptor within the current resource
template buffer. The predefined descriptor field names may be appended
to this name to access individual fields within the descriptor via the
Buffer Field operators.

*TranslationType* is an optional argument that specifies whether the resource 
type on the secondary side of the bus is different (TypeTranslation) 
from that on the primary side of the bus or the same (TypeStatic). If 
TypeTranslation is specified, then the primary side of the bus is Memory. 
If TypeStatic is specified, then the primary side of the bus is I/O. 
If nothing is specified, then TypeStatic is assumed. The 1-bit field DescriptorName.
_TTP is automatically created to refer to this portion of the resource descriptor, 
where '1' is TypeTranslation and '0' is TypeStatic. 
*See _TTP* for more information

*TranslationDensity* is an optional argument that specifies whether or 
not the translation from the primary to secondary bus is sparse (SparseTranslation) or 
dense (DenseTranslation). It is only used when TranslationType is TypeTranslation. 
If nothing is specified, then DenseTranslation is assumed. The 1-bit field DescriptorName. 
_TRS is automatically created to refer to this portion of the resource descriptor, 
where '1' is SparseTranslation and '0' is DenseTranslation. 
*See _TRS* for more information.

**Description**

The WordIO macro evaluates to a buffer that contains a 16-bit I/O 
range resource descriptor. The format of the 16-bit I/O range resource 
descriptor can be found in :numref:`word-address-space-descriptor`. 
This macro is designed to be used inside of a :ref:`resourcetemplate-resource-to-buffer-conversion-macro`.


.. _wordspace-word-space-resource-descriptor-macro:

WordSpace (Word Space Resource Descriptor Macro) 
#################################################

**Syntax**::

  WordSpace (ResourceType, ResourceUsage, Decode, IsMinFixed, IsMaxFixed, TypeSpecificFlags, AddressGranularity, AddressMinimum,
  AddressMaximum, AddressTranslation, RangeLength, ResourceSourceIndex, ResourceSource, DescriptorName)

**Arguments**

*ResourceType* evaluates to an 8-bit integer that specifies the type of
this resource. Acceptable values are 0xC0 through 0xFF.

*ResourceUsage* specifies whether the bus range is consumed by this device
(ResourceConsumer) or passed on to child devices (ResourceProducer). If
nothing is specified, then ResourceConsumer is assumed.

*Decode* specifies whether or not the device decodes the bus number range
using positive (PosDecode) or subtractive (SubDecode) decode. If nothing
is specified, then PosDecode is assumed. The 1-bit field DescriptorName.
\_DEC is automatically created to refer to this portion of the resource
descriptor, where '1' is SubDecode and '0' is PosDecode.

*IsMinFixed* specifies whether the minimum address of this bus number
range is fixed (MinFixed) or can be changed (MinNotFixed). If nothing is
specified, then MinNotFixed is assumed. The 1-bit field DescriptorName.
\_MIF is automatically created to refer to this portion of the resource
descriptor, where '1' is MinFixed and '0' is MinNotFixed.

*IsMaxFixed* specifies whether the maximum address of this bus number
range is fixed (MaxFixed) or can be changed (MaxNotFixed). If nothing is
specified, then MaxNotFixed is assumed. The 1-bit field DescriptorName.
\_MAF is automatically created to refer to this portion of the resource
descriptor, where '1' is MaxFixed and '0' is MaxNotFixed.

*TypeSpecificFlags* evaluates to an 8-bit integer. The flags are specific
to the ResourceType.

*AddressGranularity* evaluates to a 16-bit integer that specifies the
power-of-two boundary (- 1) on which the bus number range must be
aligned. The 16-bit field DescriptorName. \_GRA is automatically created
to refer to this portion of the resource descriptor.

*AddressMinimum* evaluates to a 16-bit integer that specifies the lowest
possible bus number for the bus number range. The value must have '0' in
all bits where the corresponding bit in AddressGranularity is '1'. For
bridge devices which translate addresses, this is the address on the
secondary bus. The 16-bit field DescriptorName._MIN is automatically
created to refer to this portion of the resource descriptor.

*AddressMaximum* evaluates to a 16-bit integer that specifies the highest
possible bus number for the bus number range. The value must have '0' in
all bits where the corresponding bit in AddressGranularity is '1'. For
bridge devices which translate addresses, this is the address on the
secondary bus. The 16-bit field DescriptorName._MAX is automatically
created to refer to this portion of the resource descriptor.

*AddressTranslation* evaluates to a 16-bit integer that specifies the
offset to be added to a secondary bus bus number which results in the
corresponding primary bus bus number. For all non-bridge devices or
bridges which do not perform translation, this must be '0'. The 16-bit
field DescriptorName._TRA is automatically created to refer to this
portion of the resource descriptor.

*RangeLength* evaluates to a 16-bit integer that specifies the total
number of bus numbers decoded in the bus number range. The 16-bit field
DescriptorName. \_LEN is automatically created to refer to this portion
of the resource descriptor.

*ResourceSourceIndex* is an optional argument which evaluates to an 8-bit
integer that specifies the resource descriptor within the object
specified by ResourceSource. If this argument is specified, the
ResourceSource argument must also be specified.

*ResourceSource* is an optional argument which evaluates to a string
containing the path of a device which produces the pool of resources
from which this I/O range is allocated. If this argument is specified,
but the ResourceSourceIndex argument is not specified, a zero value is
assumed.

*DescriptorName* is an optional argument that specifies a name for an
integer constant that will be created in the current scope that contains
the offset of this resource descriptor within the current resource
template buffer. The predefined descriptor field names may be appended
to this name to access individual fields within the descriptor via the
Buffer Field operators.

**Description**

The WordSpace macro evaluates to a buffer that contains a 16-bit 
Address Space resource descriptor. The format of the 16-bit Address 
Space resource descriptor can be found in :numref:`word-address-space-descriptor`. 
This macro is designed to be used inside of a :ref:`resourcetemplate-resource-to-buffer-conversion-macro`.


.. _xor-integer-bitwise-xor:

XOr (Integer Bitwise Xor)
##########################

**Syntax**::

  XOr ( Source1, Source2, Result ) => Integer
  Result = Source1 ^ Source2 => Integer
  Result ^= Source => Integer

**Arguments**

Source1 and Source2 are evaluated as Integers.

**Description**

A bitwise XOR is performed and the result is optionally stored into
Result.


.. _zero-constant-zero-integer:

Zero (Constant Zero Integer)
#############################

**Syntax**::

  Zero => Integer

**Description**

The Zero operator returns an Integer with the value 0. Writes to this
object are not allowed. The use of this operator can reduce AML code
size, since it is represented by a one-byte AML opcode.
