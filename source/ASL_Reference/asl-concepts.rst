.. _asl-concepts:

ASL Concepts
-------------

This reference section is for developers who are writing ASL code while developing definition blocks for platforms.


.. _asl-names:

ASL Names
##########

This section describes how to encode object names using ASL.

The following table lists the characters legal in any position in an ASL
object name. ASL names are not case-sensitive and will be converted to
upper case.

.. list-table:: **Named Object Reference Encodings**
   :name: named-object-reference-encodings
   :widths: 30 50 20

   *
     - **Value**
     - **Description**
     - **Title**
   *
     - 0x41-0x5A, 0x5F, 0x61-0x7A
     - Lead character of name  ('A'-'Z', '_' , 'a'-'z')
     - LeadNameChar
   *
     - 0x30-0x39, 0x41-0x5A, 0x5F, 0x61-0x7A
     - Non-lead (trailing) character of name ('A'-'Z', '_', 'a'-'z', '0'-'9')
     - NameChar

The following table lists the name modifiers that can be prefixed to an
ASL name.

.. list-table:: **Definition Block Name Modifier Encodings**
   :name: definition-block-name-modifier-encodings
   :widths: 10 30 30 30
   
   *
     - **Value**
     - **Description**
     - **NamePrefix :=**
     - **Follows by...**
   *
     - 0x5C
     - Namespace root ('\')
     - RootPrefix
     - Name
   *
     - 0x5E
     - Parent namespace ('^')
     - ParentPrefix
     - ParentPrefix or Name


.. _t_x-reserved-object-names:

\_T_x Reserved Object Names
$$$$$$$$$$$$$$$$$$$$$$$$$$$$

The ACPI specification reserves object names with the prefix \_T\_ for
internal use by the ASL compiler. The ASL compiler may, for example, use
these objects to store temporary values when implementing translation of
complicated control structures into AML. The ASL compiler must declare
\_T_x objects normally (using Name) and must not define them more than
once within the same scope.


.. _asl-literal-constants:

ASL Literal Constants
######################

This section describes how to encode integer and string constants using
ASL.


.. _asl-concepts-integers:

Integers
$$$$$$$$$

.. code-block::

   DigitChar       := ' *0* '-' *9* '
   LeadDigitChar   := ' *1* '-' *9* '
   OctalDigitChar  := ' *0* '-' *7* '
   HexDigitChar    := DigitChar \| ' *A* '-' *F* ' \| ' *a* '-' *f* '

.. code-block::

   Integer         := DecimalConst \| OctalConst \| HexConst
   DecimalConst    := LeadDigitChar \| <decimalconst digitchar>
   OctalConst      := ' *0* ' \| <octalconst octaldigitchar>
   HexConst        := < *0x* hexdigitchar> \| < *0x* hexdigitchar> \| <HexConst HexDigitChar>
   ByteConst       := Integer => *0x00-0xFF*
   WordConst       := Integer => *0x0000-0xFFFF*
   DWordConst      := Integer => *0x00000000-0xFFFFFFFF*
   QWordConst      := Integer => 0x0000000000000000-0xFFFFFFFFFFFFFFFF

Numeric constants can be specified in decimal, octal, or hexadecimal.
Octal constants are preceded by a leading zero (0), and hexadecimal
constants are preceded by a leading zero and either a lower or upper
case 'x'. In some cases, the grammar specifies that the number must
evaluate to an integer within a limited range, such as 0x00-0xFF, and so
on.


.. _asl-concepts-strings:

Strings
$$$$$$$$

.. code-block::

   String          := '"' Utf8CharList '"'
   Utf8CharList    := Nothing | <escapesequence utf8charlist> | <Utf8Char Utf8CharList>
   Utf8Char        := 0x01-0x21 |
                      0x23-0x5B |
                      0x5D-0x7F |
                      0xC2-0xDF 0x80-0xBF |
                      0xE0 0xA0-0xBF 0x80-0xBF |
                      0xE1-0xEC 0x80-0xBF 0x80-0xBF |
                      0xED 0x80-0x9F 0x80-0xBF |
                      0xEE-0xEF 0x80-0xBF 0x80-0xBF |
                      0xF0 0x90-0xBF 0x80-0xBF 0x80-0xBF |
                      0xF1-0xF3 0x80-0xBF 0x80-0xBF 0x80-0xBF |
                      0xF4 0x80-0x8F 0x80-0xBF 0x80-0xBF
   EscapeSeq       := SimpleEscapeSeq | OctalEscapeSeq | HexEscapeSeq
   SimpleEscapeSeq := \' | \" | \a | \b | \f | \n | \r | \t | \v | \\
   OctalEscapeSeq  := \ OctalDigitChar | 
                      \ OctalDigitChar OctalDigitChar | 
                      \ OctalDigitChar OctalDigitChar OctalDigitChar
   HexEscapeSeq    := \x HexDigitChar | 
                      \x HexDigitChar HexDigitChar
   NullChar        := 0x00

String literals consist of zero or more ASCII characters surrounded by
double quotation marks ("). A string literal represents a sequence of
characters that, taken together, form a null-terminated string. After
all adjacent strings in the constant have been concatenated, a null
character is appended.

Strings in the source file may be encoded using the UTF-8 encoding
scheme as defined in the Unicode 4.0 specification. UTF-8 is a
byte-oriented encoding scheme, where some characters take a single byte
and others take multiple bytes. The ASCII character values 0x01-0x7F
take up exactly one byte.

However, only one operator currently supports UTF-8 strings: Unicode.
Since string literals are defined to contain only non-null character
values, both Hex and Octal escape sequence values must be non-null
values in the ASCII range 0x01 through 0xFF. For arbitrary byte data
(outside the range of ASCII values), the **Buffer** object should be used
instead.

Since the backslash is used as the escape character and also the
namespace root prefix, any string literals that are to contain a fully
qualified namepath from the root of the namespace must use the double
backslash to indicate this::

   Name (_EJD, "\\_SB.PCI0.DOCK1")

The double backslash is only required within quoted string literals.

Since double quotation marks are used close a string, a special escape
sequence (\") is used to allow quotation marks within strings. Other
escape sequences are listed in the table below. 

.. list-table:: **ASL Escape Sequences**
   :name: asl-escape-sequences
   :widths: 15 30

   *
     - **Escape Sequence**
     - **ASCII Character**
   *
     - \\a
     - 0x07 (BEL)
   *
     - \\b
     - 0x08 (BS)
   *
     - \\f
     - 0x0C (FF)
   *
     - \\n
     - 0x0A (LF)
   *
     - \\r
     - 0x0D (CR)
   *
     - \\t
     - 0x09 (TAB)
   *
     - \\v
     - 0x0B (VT)
   *
     - \\"
     - 0x22 (")
   *
     - \\'
     - 0x27 (')
   *
     - \\ \\
     - 0x5C (\)

Since literal strings are read-only constants, the following ASL statement (for example) is not supported::

   Store ("ABC", "DEF")

However, the following sequence of statements is supported::

   Name (STR, "DEF")
   ...
   Store ("ABC", STR)


.. _asl-resource-templates:

ASL Resource Templates
#######################

ASL includes some macros for creating resource descriptors. The
ResourceTemplate macro creates a Buffer in which resource descriptor
macros can be listed. The ResourceTemplate macro automatically generates
an End descriptor and calculates the checksum for the resource template.
The format for the ResourceTemplate macro is as follows::

   ResourceTemplate ()
   {
      // List of resource macros
   }

The following is an example of how these macros can be used to create a
resource template that can be returned from a \_PRS control method:

.. code-block-asl:: 

   Name (PRS0, ResourceTemplate ()
   {
      StartDependentFn (1, 1)
      {
         IRQ (Level, ActiveLow, Shared) {10, 11}
         DMA (TypeF, NotBusMaster, Transfer16) {4}
         IO (Decode16, 0x1000, 0x2000, 0, 0x100)
         IO (Decode16, 0x5000, 0x6000, 0, 0x100, IO1)
      }
      StartDependentFn (1, 1)
      {
         IRQ (Level, ActiveLow, Shared) {}
         DMA (TypeF, NotBusMaster, Transfer16){5}
         IO (Decode16, 0x3000, 0x4000, 0, 0x100)
         IO (Decode16, 0x5000, 0x6000, 0, 0x100, IO2)
      }
      EndDependentFn ()
   })

Occasionally, it is necessary to change a parameter of a descriptor in
an existing resource template at run-time (i.e., during a method
execution.) To facilitate this, the descriptor macros optionally include
a name declaration that can be used later to refer to the descriptor.
When a name is declared with a descriptor, the ASL compiler will
automatically create field names under the given name to refer to
individual fields in the descriptor.

The offset returned by a reference to a resource descriptor field name
is either in units of bytes (for 8-, 16-, 32-, and 64-bit field widths)
or in bits (for all other field widths). In all cases, the returned
offset is the integer offset (in either bytes or bits) of the name from
the first byte (offset 0) of the parent resource template.

For example, given the above resource template, the following code
changes the minimum and maximum addresses for the I/O descriptor named IO2::

   CreateWordField (PRS0, IO2._MIN, IMIN)
   Store (0xA000, IMIN)

   CreateWordField (PRS0, IO2._MAX, IMAX)
   Store (0xB000, IMAX)

The resource template macros for each of the resource descriptors are
listed below, after the table that defines the resource descriptor. The
resource template macros are formally defined in :ref:`asl-macros-for-resource-descriptors` 

The reserved names (such as \_MIN and \_MAX) for the fields of each
resource descriptor are defined in the appropriate table entry of the
table that defines that resource descriptor.


.. _asl-macros:

ASL Macros
###########

ASL compilers support built in macros to assist in various ASL coding
operations. These macros do not have a corresponding AML opcode, but are
instead fully processed by the compiler itself, and may result in the
generation of AML opcodes for other ASL/AML operators. The following
table lists some of the supported directives and an explanation of their
function.

The ASL language provides a wide variety of data types and operators
that manipulate data. It also provides mechanisms for both explicit and
implicit conversion between the data types when used with ASL operators.

Each of the available ASL macros are described below.

**EISAID (TextID)**

  Converts and compresses the 7-character text argument into its corresponding 4-byte numeric EISA ID encoding (Integer). This can be used when declaring IDs for devices that are EISA IDs.

  The algorithm used to convert the TextID is as shown in the following example::

    Starting with a seven character input string "PNP0303", we want to create a DWordConst. 
    This string contains a three character manufacturer code "PNP", a three character hex 
    product identifier "030", and a one character revision identifier "3".

    The compressed manufacturer code is created as follows:

      1) Find hex ASCII value for each letter
      2) Subtract 40h from each ASCII value
      3) Retain 5 least significant bits for each letter and discard remaining 0's:
         Byte 0:
           Bit 7: reserved (0)
           Bit 6-2: 1st character of compressed mfg code "P"
           Bit 1-0: Upper 2 bits of 2nd character of mfg code "N"
         Byte 1:
           Bit 7-5: Lower 3 bits of 2nd character of mfg code "N"
           Bit 4-0: 3rd character of mfg code "P"
         Byte 2:
           Bit 7-4: 1st hex digit of product number "0"
           Bit 3-0: 2nd hex digit of product number "3"
         Byte 3:
           Bit 7-4: 3rd hex digit of product number "0"
           Bit 3-0: 4th hex digit of product number "3"

**For (Initialize, Predicate, Update) {TermList}**

  Implements a standard For() loop by converting the For() arguments and TermList into an AML While loop.

**Fprintf (Target, FormatString, FormatArgs)**

  Converts a format string to a series of string Concatenate operations and stores the result to a Named Object (Target).

**Printf (FormatString, FormatArgs)**

  Converts a format string to a series of string Concatenate operations and automatically stores the result to the Debug Object.

**ResourceTemplate ()**

  Used to supply Plug and Play resource descriptor information in human readable form, which is then translated into the appropriate binary Plug and Play resource descriptor encodings in a Resource Template Buffer object. For more information about resource descriptor encodings, (See: :ref:`Resource-Data-Types-for-ACPI`).

**ToPLD (PLDKeywordList)**

  Converts a PLD (Physical Location of Device) Keyword List into a \_PLD Buffer object.

**ToUUID (AsciiString)**

  Converts an ASCII UUID or GUID string to an encoded 128-bit Buffer object.

**Unicode (StringData)**

  Converts a standard ASCII string to a Unicode string returned in a Buffer object.


.. _asl-data-types:

ASL Data Types
###############

ASL provides a wide variety of data types and operators that manipulate
data. It also provides mechanisms for both explicit and implicit
conversion between the data types when used with ASL operators.

The table below describes each of the available ASL data types.


.. list-table:: **Summary of ASL Data Types**
   :name: summary-of-asl-data-types
   :class: longtable
   :widths: 20 80

   *
     - **ASL Data Type**
     - **Description**
   *
     - [Uninitialized]
     - No assigned type or value. This is the type of all control method LocalX variables and unused ArgX variables at the beginning of method execution, as well as all uninitialized Package elements. Uninitialized objects must be initialized (via Store or CopyObject) before they may be used as source operands in ASL expressions.
   *
     - Buffer
     - An array of bytes. Uninitialized elements are zero by default.
   *
     - Buffer Field
     - Portion of a buffer created using CreateBitField, CreateByteField, CreateWordField, CreateQWordField, CreateField, or returned by the Index operator.
   *
     - DDB Handle
     - Definition block handle returned by the Load operator
   *
     - Debug Object
     - Debug output object. Formats an object and prints it to the system debug port. Has no effect if debugging is not active.
   *
     - Device
     - Device or bus object
   *
     - Event
     - Event synchronization object
   *
     - Field Unit (within an Operation Region)
     - Portion of an address space, bit-aligned and of one-bit granularity. Created using Field, BankField, or IndexField.
   *
     - Integer
     - An *n* -bit little-endian unsigned integer. In ACPI 1.0 this was 32 bits. In ACPI 2.0 and later, this is 64 bits. The Integer (DWORD) designation indicates that only the lower 32 bits have meaning and the upper 32 bits of 64-bit integers must be zero (masking of upper bits is not required).
   *
     - Integer Constant
     - Created by the ASL terms "Zero", "One", "Ones", and "Revision".
   *
     - Method
     - Control Method (Executable AML function)
   *
     - Mutex
     - Mutex synchronization object
   *
     - Object Reference
     - Reference to an object created using the RefOf, Index, or CondRefOf operators
   *
     - Operation Region
     - Operation Region (A region within an Address Space)
   *
     - Package
     - Collection of ASL objects with a fixed number of elements (up to 255).
   *
     - Power Resource
     - Power Resource description object
   *
     - Processor
     - Processor description object
   *
     - RawDataBuffer
     - An array of bytes. Uninitialized elements are zero by default. RawDataBuffer does not contain any AML encoding bytes, only the raw bytes.
   *
     - String
     - Null-terminated ASCII string.
   *
     - Thermal Zone
     - Thermal Zone description object

.. Note:: **Compatibility Note:** The ability to store and manipulate object references was introduced in ACPI 2.0. In ACPI 1.0 references could not be stored in variables, passed as parameters or returned from functions.


.. _data-type-conversion-overview:

Data Type Conversion Overview
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

ASL provides two mechanisms to convert objects from one data type to
another data type at run-time (during execution of the AML interpreter).
The first mechanism, Explicit Data Type Conversion, allows the use of
explicit ASL operators to convert an object to a different data type.
The second mechanism, Implicit Data Type Conversion, is invoked by the
AML interpreter when it is necessary to convert a data object to an
expected data type before it is used or stored.

The following general rules apply to data type conversions:

-  Input parameters are always subject to implicit data type conversion
   (also known as implicit source operand conversion) whenever the
   operand type does not match the expected input type.
-  Output (target) parameters for all operators except the explicit data
   conversion operators are subject to implicit data type conversion
   (also known as implicit result object conversion) whenever the target
   is an existing named object or named field that is of a different
   type than the object to be stored.
-  Output parameters for the explicit data conversion operators, as well
   as output parameters that refer to a method local or argument (LocalX
   or ArgX) are not subject to implicit type conversion.

Both of these mechanisms (explicit and implicit conversion) are
described in detail in the sections that follow.


.. _explicit-data-type-conversions:

Explicit Data Type Conversions
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

The following ASL operators are provided to explicitly convert an object
from one data type to another:

**ToBuffer**

   Convert an Integer, String, or Buffer to an object of type Buffer

**ToDecimalString**

   Convert an Integer, String, or Buffer to an object of type String. The
   string contains the ASCII representation of the decimal value of the
   source operand.

**ToHexString**

   Convert an Integer, String, or Buffer to an object of type String. The
   string contains the ASCII representation of the hexadecimal value of the
   source operand.

**ToInteger**

   Convert an Integer, String, or Buffer to an object of type Integer.

**ToString**

   Copy directly and convert a Buffer to an object of type String.

The following ASL operator is provided to copy and transfer objects with
an explicit result conversion of the type of the target to match the
type of the source object:

**CopyObject**

   Explicitly store a copy of the operand object to the target name. No
   implicit type conversion is performed. (This operator is used to avoid
   the implicit conversion inherent in the ASL Store operator.)

 
.. _implicit-data-type-conversions:

Implicit Data Type Conversions
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

Automatic or Implicit type conversions can take place at two different
times during the execution of an ASL operator. First, it may be
necessary to convert one or more of the source operands to the data
type(s) expected by the ASL operator. Second, the result of the
operation may require conversion before it is stored into the
destination. (Many of the ASL operators can store their result
optionally into an object specified by the last parameter. In these
operators, if the destination is specified, the action is exactly as if
a Store operator had been used to place the result in the destination.)

Such data conversions are performed by an AML interpreter during
execution of AML code and are known collectively as Implicit Operand
Conversions. As described briefly above, there are two different types
of implicit operand conversion:

#. Conversion of a source operand from a mismatched data type to the
   correct data type required by an ASL operator, called Implicit Source
   Conversion. This conversion occurs when a source operand must be
   converted to the operand type expected by the operator. Any or all of
   the source operands may be converted in this manner before the
   execution of the ASL operator can proceed.
#. Conversion of the result of an operation to the existing type of a
   target operand before it is stored into the target operand, called
   Implicit Result Conversion. This conversion occurs when the target is
   a fixed type such as a named object or a field. When storing to a
   method Local or Arg, no conversion is performed or required because
   these data types are of variable type (the store simply overwrites
   any existing object and the existing type).

The following ASL operator is provided to copy and transfer objects with
an implicit result conversion to the existing type of the target object:

**Store**

   Store a copy of the operand object to the target name. Implicit result
   conversion is performed if the target name is of a fixed data type (see
   above). However, Stores to method locals and arguments do not perform
   implicit conversion and are therefore the same as using CopyObject.


.. _implicit-source-operand-conversion:

Implicit Source Operand Conversion
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

During the execution of an ASL operator, each source operand is
processed by the AML interpreter as follows:

-  If the operand is of the type expected by the operator, no conversion
   is necessary.
-  If the operand type is incorrect, attempt to convert it to the proper
   type.
-  For the Concatenate operator and logical operators (LEqual, LGreater,
   LGreaterEqual, LLess, LLessEqual, and LNotEqual), the data type of
   the first operand dictates the required type of the second operand,
   and for Concatenate only, the type of the result object. (The second
   operator is implicitly converted, if necessary, to match the type of
   the first operand.)
-  If conversion is impossible, abort the running control method and
   issue a fatal error.

An implicit source conversion will be attempted anytime a source operand
contains a data type that is different that the type expected by the
operator. For example::

   Store ("5678", Local1)
   Add (0x1234, Local1, BUF1)
 
In the Add statement above, Local1 contains a String object and must
undergo conversion to an Integer object before the Add operation can
proceed.

In some cases, the operator may take more than one type of operand (such
as Integer and String). In this case, depending on the type of the
operand, the highest priority conversion is applied. The table below
describes the source operand conversions available. For example::

   Store (Buffer (1) {}, Local0)
   Name (ABCD, Buffer (10) {1, 2, 3, 4, 5, 6, 7, 8, 9, 0})
   CreateDWordField (ABCD, 2, XYZ)
   Name (MNOP, "1234")
   Concatenate (XYZ, MNOP, Local0)

The Concatenate operator can take an Integer, Buffer or String for its
first two parameters and the type of the first parameter determines how
the second parameter will be converted. In this example, the first
parameter is of type Buffer Field (from the CreateDWordField operator).
What should it be converted to: Integer, Buffer or String? According to the table
:ref:`Object-Conversion-Rules` the highest priority conversion is to Integer. 
Therefore, both of the following objects will be converted to Integers::

   XYZ (0x05040302)
   MNOP (0x31, 0x32, 0x33, 0x34)

And will then be joined together and the resulting type and value will
be::

   Buffer (0x02, 0x03, 0x04, 0x05, 0x31, 0x32, 0x33, 0x34)

 
.. _implicit-result-object-conversion:

Implicit Result Object Conversion
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

For all ASL operators that generate and store a result value (including
the Store operator), the result object is processed and stored by the
AML interpreter as follows:

-  If the ASL operator is one of the explicit conversion operators
   (ToString, ToInteger, etc., and the CopyObject operator), no
   conversion is performed. (In other words, the result object is stored
   directly to the target and completely overwrites any existing object
   already stored at the target.)
-  If the target is a method local or argument (LocalX or ArgX), no
   conversion is performed and the result is stored directly to the
   target.
-  If the target is a fixed type such as a named object or field object,
   an attempt is made to convert the source to the existing target type
   before storing.
-  If conversion is impossible, abort the running control method and
   issue a fatal error.

An implicit result conversion can occur anytime the result of an
operator is stored into an object that is of a fixed type. For example::

   Name (BUF1, Buffer (10))
   Add (0x1234, 0x789A, BUF1)

Since BUF1 is a named object of fixed type *Buffer*, the Integer result of
the Add operation must be converted to a Buffer before it is stored into
BUF1.


.. _data-types-and-type-conversions:

Data Types and Type Conversions
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

The following table lists the available ASL data types and the available
data type conversions (if any) for each. The entry for each data type is
fully cross-referenced, showing both the types to which the object may
be converted as well as all other types that may be converted to the
data type.

The allowable conversions apply to both explicit and implicit
conversions.

.. table:: **Data Types and Type Conversions**
   :name: data-types-and-type-conversions-table
   :class: longtable
   :widths: 22 43 35

   +----------------------+----------------------+----------------------+
   | ASL Data Type:       | Can be implicitly or | Can be implicitly or |
   |                      | explicitly converted | explicitly converted |
   |                      | to these Data Types: | from these Data      |
   |                      | (In priority order): | Types:               |
   +======================+======================+======================+
   | [Uninitialized]      | None. Causes a fatal | Integer, String,     |
   |                      | error when used as a | Buffer, Package, DDB |
   |                      | source operand in    | Handle, Object       |
   |                      | any ASL statement.   | Reference            |
   +----------------------+----------------------+----------------------+
   | Buffer               | Integer, String,     | Integer, String      |
   |                      | Debug Object         |                      |
   +----------------------+----------------------+----------------------+
   | Buffer Field         | Integer, Buffer,     | Integer, Buffer,     |
   |                      | String, Debug Object | String               |
   +----------------------+----------------------+----------------------+
   | DDB Handle           | Integer, Debug       | Integer              |
   |                      | Object               |                      |
   +----------------------+----------------------+----------------------+
   | Debug Object         | None. Causes a fatal | Integer, String,     |
   |                      | error when used as a | Buffer, Package,     |
   |                      | source operand in    | Field Unit, Buffer   |
   |                      | any ASL statement.   | Field, DDB Handle    |
   +----------------------+----------------------+----------------------+
   | Device               | None                 | None                 |
   +----------------------+----------------------+----------------------+
   | Event                | None                 | None                 |
   +----------------------+----------------------+----------------------+
   | Field Unit (within   | Integer, Buffer,     | Integer, Buffer,     |
   | an Operation Region) | String, Debug Object | String               |
   +----------------------+----------------------+----------------------+
   | Integer              | Buffer, Buffer       | Buffer, String       |
   |                      | Field, DDB Handle,   |                      |
   |                      | Field Unit, String,  |                      |
   |                      | Debug Object         |                      |
   +----------------------+----------------------+----------------------+
   | Integer Constant     | Integer, Debug       | None. Also, storing  |
   |                      | Object               | any object to a      |
   |                      |                      | constant is a no-op, |
   |                      |                      | not an error.        |
   +----------------------+----------------------+----------------------+
   | Method               | None                 | None                 |
   +----------------------+----------------------+----------------------+
   | Mutex                | None                 | None                 |
   +----------------------+----------------------+----------------------+
   | Object Reference     | None                 | None                 |
   +----------------------+----------------------+----------------------+
   | Operation Region     | None                 | None                 |
   +----------------------+----------------------+----------------------+
   | Package              | Debug Object         | None                 |
   +----------------------+----------------------+----------------------+
   | String               | Integer, Buffer,     | Integer, Buffer      |
   |                      | Debug Object         |                      |
   +----------------------+----------------------+----------------------+
   | Power Resource       | None                 | None                 |
   +----------------------+----------------------+----------------------+
   | Processor            | None                 | None                 |
   +----------------------+----------------------+----------------------+
   | RawDataBuffer        | None                 | None                 |
   +----------------------+----------------------+----------------------+
   | Thermal Zone         | None                 | None                 |
   +----------------------+----------------------+----------------------+


.. _data-type-conversion-rules:

Data Type Conversion Rules
$$$$$$$$$$$$$$$$$$$$$$$$$$$

The following table presents the detailed data conversion rules for each
of the allowable data type conversions. These conversion rules are
implemented by the AML Interpreter and apply to all conversion types --
explicit conversions, implicit source conversions, and implicit result
conversions.

.. table:: **Object Conversion Rules**
   :name: object-conversion-rules
   :class: longtable
   :widths: 15 15 70

   +----------------------+----------------------+----------------------+
   | To convert from an   | To an object of this | This action is       |
   | object of this Data  | Data Type:           | performed by the AML |
   | Type:                |                      | Interpreter:         |
   +======================+======================+======================+
   | Buffer               | Buffer Field         | The contents of the  |
   |                      |                      | buffer are copied to |
   |                      |                      | the Buffer Field. If |
   |                      |                      | the buffer is        |
   |                      |                      | smaller than the     |
   |                      |                      | size of the buffer   |
   |                      |                      | field, it is zero    |
   |                      |                      | extended. If the     |
   |                      |                      | buffer is larger     |
   |                      |                      | than the size of the |
   |                      |                      | buffer field, the    |
   |                      |                      | upper bits are       |
   |                      |                      | truncated.           |
   |                      |                      |                      |
   |                      |                      | Compatibility Note:  |
   |                      |                      | This conversion was  |
   |                      |                      | first introduced in  |
   |                      |                      | ACPI 2.0. The        |
   |                      |                      | behavior in ACPI 1.0 |
   |                      |                      | was undefined.       |
   +----------------------+----------------------+----------------------+
   | Buffer               | Debug Object         | Each buffer byte is  |
   |                      |                      | displayed as a       |
   |                      |                      | hexadecimal integer, |
   |                      |                      | delimited by spaces  |
   |                      |                      | and/or commas.       |
   +----------------------+----------------------+----------------------+
   | Buffer               | Field Unit           | The entire contents  |
   |                      |                      | of the buffer are    |
   |                      |                      | copied to the Field  |
   |                      |                      | Unit. If the buffer  |
   |                      |                      | is larger (in bits)  |
   |                      |                      | than the size of the |
   |                      |                      | Field Unit, it is    |
   |                      |                      | broken into pieces   |
   |                      |                      | and completely       |
   |                      |                      | written to the Field |
   |                      |                      | Unit, lower chunks   |
   |                      |                      | first. If the buffer |
   |                      |                      | (or the last piece   |
   |                      |                      | of the buffer, if    |
   |                      |                      | broken up) is        |
   |                      |                      | smaller than the     |
   |                      |                      | size of the Field    |
   |                      |                      | Unit, it is zero     |
   |                      |                      | extended before      |
   |                      |                      | being written.       |
   +----------------------+----------------------+----------------------+
   | Buffer               | Integer              | If no integer object |
   |                      |                      | exists, a new        |
   |                      |                      | integer is created.  |
   |                      |                      | The contents of the  |
   |                      |                      | buffer are copied to |
   |                      |                      | the Integer,         |
   |                      |                      | starting with the    |
   |                      |                      | least-significant    |
   |                      |                      | bit and continuing   |
   |                      |                      | until the buffer has |
   |                      |                      | been completely      |
   |                      |                      | copied — up to the   |
   |                      |                      | maximum number of    |
   |                      |                      | bits in an Integer.  |
   |                      |                      | The size of an       |
   |                      |                      | Integer is indicated |
   |                      |                      | by the Definition    |
   |                      |                      | Block table header's |
   |                      |                      | Revision field. A    |
   |                      |                      | Revision field value |
   |                      |                      | less than 2          |
   |                      |                      | indicates that the   |
   |                      |                      | size of an Integer   |
   |                      |                      | is 32 bits. A value  |
   |                      |                      | greater than or      |
   |                      |                      | equal to 2 signifies |
   |                      |                      | that the size of an  |
   |                      |                      | Integer is 64 bits.  |
   |                      |                      | If the buffer is     |
   |                      |                      | smaller than the     |
   |                      |                      | size of an integer,  |
   |                      |                      | it is zero extended. |
   |                      |                      | If the buffer is     |
   |                      |                      | larger than the size |
   |                      |                      | of an integer, it is |
   |                      |                      | truncated.           |
   |                      |                      | Conversion of a      |
   |                      |                      | zero-length buffer   |
   |                      |                      | to an integer is not |
   |                      |                      | allowed.             |
   +----------------------+----------------------+----------------------+
   | Buffer               | String               | If no string object  |
   |                      |                      | exists, a new string |
   |                      |                      | is created. If the   |
   |                      |                      | string already       |
   |                      |                      | exists, it is        |
   |                      |                      | completely           |
   |                      |                      | overwritten and      |
   |                      |                      | truncated or         |
   |                      |                      | extended to          |
   |                      |                      | accommodate the      |
   |                      |                      | converted buffer     |
   |                      |                      | exactly. The entire  |
   |                      |                      | contents of the      |
   |                      |                      | buffer are converted |
   |                      |                      | to a string of       |
   |                      |                      | two-character        |
   |                      |                      | hexadecimal numbers, |
   |                      |                      | each separated by a  |
   |                      |                      | space. A zero-length |
   |                      |                      | buffer will be       |
   |                      |                      | converted to a null  |
   |                      |                      | (zero-length)        |
   |                      |                      | string.              |
   +----------------------+----------------------+----------------------+
   | Buffer Field         | [See the Integer and | If the Buffer Field  |
   |                      | Buffer Rules]        | is smaller than or   |
   |                      |                      | equal to the size of |
   |                      |                      | an Integer (in       |
   |                      |                      | bits), it will be    |
   |                      |                      | treated as an        |
   |                      |                      | Integer. Otherwise,  |
   |                      |                      | it will be treated   |
   |                      |                      | as a Buffer. The     |
   |                      |                      | size of an Integer   |
   |                      |                      | is indicated by the  |
   |                      |                      | Definition Block     |
   |                      |                      | table header's       |
   |                      |                      | Revision field. A    |
   |                      |                      | Revision field value |
   |                      |                      | less than 2          |
   |                      |                      | indicates that the   |
   |                      |                      | size of an Integer   |
   |                      |                      | is 32 bits. A value  |
   |                      |                      | greater than or      |
   |                      |                      | equal to 2 signifies |
   |                      |                      | that the size of an  |
   |                      |                      | Integer is 64 bits.  |
   |                      |                      | (See the conversion  |
   |                      |                      | rules for the        |
   |                      |                      | Integer and Buffer   |
   |                      |                      | data types.)         |
   +----------------------+----------------------+----------------------+
   | DDB Handle           | [See the Integer     | The object is        |
   |                      | Rule]                | treated as an        |
   |                      |                      | Integer (See         |
   |                      |                      | conversion rules for |
   |                      |                      | the Integer data     |
   |                      |                      | type.)               |
   +----------------------+----------------------+----------------------+
   | Field Unit           | [See the Integer and | If the Field Unit is |
   |                      | Buffer Rules]        | smaller than or      |
   |                      |                      | equal to the size of |
   |                      |                      | an Integer (in       |
   |                      |                      | bits), it will be    |
   |                      |                      | treated as an        |
   |                      |                      | Integer. If the      |
   |                      |                      | Field Unit is larger |
   |                      |                      | than the size of an  |
   |                      |                      | Integer, it will be  |
   |                      |                      | treated as a Buffer. |
   |                      |                      | The size of an       |
   |                      |                      | Integer is indicated |
   |                      |                      | by the Definition    |
   |                      |                      | Block table header's |
   |                      |                      | Revision field. A    |
   |                      |                      | Revision field value |
   |                      |                      | less than 2          |
   |                      |                      | indicates that the   |
   |                      |                      | size of an Integer   |
   |                      |                      | is 32 bits. A value  |
   |                      |                      | greater than or      |
   |                      |                      | equal to 2 signifies |
   |                      |                      | that the size of an  |
   |                      |                      | Integer is 64 bits.  |
   |                      |                      | (See the conversion  |
   |                      |                      | rules for the        |
   |                      |                      | Integer and Buffer   |
   |                      |                      | data types.)         |
   +----------------------+----------------------+----------------------+
   | Integer              | Buffer               | If no buffer object  |
   |                      |                      | exists, a new buffer |
   |                      |                      | object is created    |
   |                      |                      | based on the size of |
   |                      |                      | the integer (4 bytes |
   |                      |                      | for 32-bit integers  |
   |                      |                      | and 8 bytes for      |
   |                      |                      | 64-bit integers). If |
   |                      |                      | a buffer object      |
   |                      |                      | already exists, the  |
   |                      |                      | Integer overwrites   |
   |                      |                      | the entire Buffer    |
   |                      |                      | object. If the       |
   |                      |                      | integer requires     |
   |                      |                      | more bits than the   |
   |                      |                      | size of the Buffer,  |
   |                      |                      | then the integer is  |
   |                      |                      | truncated before     |
   |                      |                      | being copied to the  |
   |                      |                      | Buffer. If the       |
   |                      |                      | integer contains     |
   |                      |                      | fewer bits than the  |
   |                      |                      | size of the buffer,  |
   |                      |                      | the Integer is       |
   |                      |                      | zero-extended to     |
   |                      |                      | fill the entire      |
   |                      |                      | buffer.              |
   +----------------------+----------------------+----------------------+
   | Integer              | Buffer Field         | The Integer          |
   |                      |                      | overwrites the       |
   |                      |                      | entire Buffer Field. |
   |                      |                      | If the integer is    |
   |                      |                      | smaller than the     |
   |                      |                      | size of the buffer   |
   |                      |                      | field, it is         |
   |                      |                      | zero-extended. If    |
   |                      |                      | the integer is       |
   |                      |                      | larger than the size |
   |                      |                      | of the buffer field, |
   |                      |                      | the upper bits are   |
   |                      |                      | truncated.           |
   |                      |                      |                      |
   |                      |                      | Compatibility Note:  |
   |                      |                      | This conversion was  |
   |                      |                      | first introduced in  |
   |                      |                      | ACPI 2.0. The        |
   |                      |                      | behavior in ACPI 1.0 |
   |                      |                      | was undefined.       |
   +----------------------+----------------------+----------------------+
   | Integer              | Debug Object         | The integer is       |
   |                      |                      | displayed as a       |
   |                      |                      | hexadecimal value.   |
   +----------------------+----------------------+----------------------+
   | Integer              | Field Unit           | The Integer          |
   |                      |                      | overwrites the       |
   |                      |                      | entire Field Unit.   |
   |                      |                      | If the integer is    |
   |                      |                      | smaller than the     |
   |                      |                      | size of the buffer   |
   |                      |                      | field, it is         |
   |                      |                      | zero-extended. If    |
   |                      |                      | the integer is       |
   |                      |                      | larger than the size |
   |                      |                      | of the buffer field, |
   |                      |                      | the upper bits are   |
   |                      |                      | truncated.           |
   +----------------------+----------------------+----------------------+
   | Integer              | String               | If no string object  |
   |                      |                      | exists, a new string |
   |                      |                      | object is created    |
   |                      |                      | based on the size of |
   |                      |                      | the integer (8       |
   |                      |                      | characters for       |
   |                      |                      | 32-bit integers and  |
   |                      |                      | 16 characters for    |
   |                      |                      | 64-bit integers). If |
   |                      |                      | the string already   |
   |                      |                      | exists, it is        |
   |                      |                      | completely           |
   |                      |                      | overwritten and      |
   |                      |                      | truncated or         |
   |                      |                      | extended to          |
   |                      |                      | accommodate the      |
   |                      |                      | converted integer    |
   |                      |                      | exactly. In either   |
   |                      |                      | case, the entire     |
   |                      |                      | integer is converted |
   |                      |                      | to a string of       |
   |                      |                      | hexadecimal ASCII    |
   |                      |                      | characters.          |
   +----------------------+----------------------+----------------------+
   | Package              | Package              | If no package object |
   |                      |                      | exists, a new        |
   |                      |                      | package object is    |
   |                      |                      | created. If the      |
   |                      |                      | package already      |
   |                      |                      | exists, it is        |
   |                      |                      | completely           |
   |                      |                      | overwritten and      |
   |                      |                      | truncated or         |
   |                      |                      | extended to          |
   |                      |                      | accommodate the      |
   |                      |                      | source package       |
   |                      |                      | exactly. Any and all |
   |                      |                      | existing valid       |
   |                      |                      | (non-null) package   |
   |                      |                      | elements of the      |
   |                      |                      | target package are   |
   |                      |                      | deleted, and the     |
   |                      |                      | entire contents of   |
   |                      |                      | the source package   |
   |                      |                      | are copied into the  |
   |                      |                      | target package.      |
   +----------------------+----------------------+----------------------+
   | Package              | Debug Object         | Each element of the  |
   |                      |                      | package is displayed |
   |                      |                      | based on its type.   |
   +----------------------+----------------------+----------------------+
   | String               | Buffer               | If no buffer object  |
   |                      |                      | exists, a new buffer |
   |                      |                      | object is created.   |
   |                      |                      | If a buffer object   |
   |                      |                      | already exists, it   |
   |                      |                      | is completely        |
   |                      |                      | overwritten. If the  |
   |                      |                      | string is longer     |
   |                      |                      | than the buffer, the |
   |                      |                      | string is truncated  |
   |                      |                      | before copying. If   |
   |                      |                      | the string is        |
   |                      |                      | shorter than the     |
   |                      |                      | buffer, the          |
   |                      |                      | remaining buffer     |
   |                      |                      | bytes are set to     |
   |                      |                      | zero. In either      |
   |                      |                      | case, the string is  |
   |                      |                      | treated as a buffer, |
   |                      |                      | with each ASCII      |
   |                      |                      | string character     |
   |                      |                      | copied to one buffer |
   |                      |                      | byte, including the  |
   |                      |                      | null terminator. A   |
   |                      |                      | null (zero-length)   |
   |                      |                      | string will be       |
   |                      |                      | converted to a       |
   |                      |                      | zero-length buffer.  |
   +----------------------+----------------------+----------------------+
   | String               | Buffer Field         | The string is        |
   |                      |                      | treated as a buffer. |
   |                      |                      | If this buffer is    |
   |                      |                      | smaller than the     |
   |                      |                      | size of the buffer   |
   |                      |                      | field, it is zero    |
   |                      |                      | extended. If the     |
   |                      |                      | buffer is larger     |
   |                      |                      | than the size of the |
   |                      |                      | buffer field, the    |
   |                      |                      | upper bits are       |
   |                      |                      | truncated.           |
   |                      |                      |                      |
   |                      |                      | Compatibility Note:  |
   |                      |                      | This conversion was  |
   |                      |                      | first introduced in  |
   |                      |                      | ACPI 2.0. The        |
   |                      |                      | behavior in ACPI 1.0 |
   |                      |                      | was undefined.       |
   +----------------------+----------------------+----------------------+
   | String               | Debug Object         | Each string          |
   |                      |                      | character is         |
   |                      |                      | displayed as an      |
   |                      |                      | ASCII character.     |
   +----------------------+----------------------+----------------------+
   | String               | Field Unit           | Each character of    |
   |                      |                      | the string is        |
   |                      |                      | written, starting    |
   |                      |                      | with the first, to   |
   |                      |                      | the Field Unit. If   |
   |                      |                      | the Field Unit is    |
   |                      |                      | less than eight      |
   |                      |                      | bits, then the upper |
   |                      |                      | bits of each         |
   |                      |                      | character are lost.  |
   |                      |                      | If the Field Unit is |
   |                      |                      | greater than eight   |
   |                      |                      | bits, then the       |
   |                      |                      | additional bits are  |
   |                      |                      | zeroed.              |
   +----------------------+----------------------+----------------------+
   | String               | Integer              | If no integer object |
   |                      |                      | exists, a new        |
   |                      |                      | integer is created.  |
   |                      |                      | The integer is       |
   |                      |                      | initialized to the   |
   |                      |                      | value zero and the   |
   |                      |                      | ASCII string is      |
   |                      |                      | interpreted as a     |
   |                      |                      | hexadecimal          |
   |                      |                      | constant. Each       |
   |                      |                      | string character is  |
   |                      |                      | interpreted as a     |
   |                      |                      | hexadecimal value    |
   |                      |                      | ('0'-'9', 'A'-'F',   |
   |                      |                      | 'a'-'f'), starting   |
   |                      |                      | with the first       |
   |                      |                      | character as the     |
   |                      |                      | most significant     |
   |                      |                      | digit, and ending    |
   |                      |                      | with the first       |
   |                      |                      | non-hexadecimal      |
   |                      |                      | character,           |
   |                      |                      | end-of-string, or    |
   |                      |                      | when the size of an  |
   |                      |                      | integer is reached   |
   |                      |                      | (8 characters for    |
   |                      |                      | 32-bit integers and  |
   |                      |                      | 16 characters for    |
   |                      |                      | 64-bit integers).    |
   |                      |                      | Note: the first      |
   |                      |                      | non-hex character    |
   |                      |                      | terminates the       |
   |                      |                      | conversion without   |
   |                      |                      | error, and a "0x"    |
   |                      |                      | prefix is not        |
   |                      |                      | allowed. Conversion  |
   |                      |                      | of a null            |
   |                      |                      | (zero-length) string |
   |                      |                      | to an integer is not |
   |                      |                      | allowed.             |
   +----------------------+----------------------+----------------------+


.. _rules-for-storing-and-copying-objects:

Rules for Storing and Copying Objects
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

The table below lists the actions performed when storing objects to
different types of named targets. ASL provides the following types of
"store" operations:

-  The Store operator is used to explicitly store an object to a
   location, with implicit conversion support of the source object.
-  Many of the ASL operators can store their result optionally into an
   object specified by the last parameter. In these operators, if the
   destination is specified, the action is exactly as if a Store
   operator had been used to place the result in the destination.
-  The CopyObject operator is used to explicitly store a copy of an
   object to a location, with no implicit conversion support.

.. table:: **Object Storing and Copying Rules**
   :name: object-storing-and-copying-rules
   :widths: 20 40 40

   +----------------------+----------------------+----------------------+
   | When Storing an      | This action is       | This action is       |
   | object of any data   | performed by the     | performed by the     |
   | type to this type of | Store operator or    | CopyObject operator: |
   | Target location      | any ASL operator     |                      |
   |                      | with a Target        |                      |
   |                      | operand:             |                      |
   +======================+======================+======================+
   | Method ArgX variable | The object is copied | The object is copied |
   |                      | to the destination   | to the destination   |
   |                      | with no conversion   | with no conversion   |
   |                      | applied, with one    | applied, with one    |
   |                      | exception. If the    | exception. If the    |
   |                      | ArgX contains an     | ArgX contains an     |
   |                      | Object Reference, an | Object Reference, an |
   |                      | automatic            | automatic            |
   |                      | de-reference occurs  | de-reference occurs  |
   |                      | and the object is    | and the object is    |
   |                      | copied to the target | copied to the target |
   |                      | of the Object        | of the Object        |
   |                      | Reference instead of | Reference instead of |
   |                      | overwriting the      | overwriting the      |
   |                      | contents of ArgX.    | contents of ArgX.    |
   +----------------------+----------------------+----------------------+
   | Method LocalX        | The object is copied | The object is copied |
   | variable             | to the destination   | to the destination   |
   |                      | with no conversion   | with no conversion   |
   |                      | applied. Even if     | applied. Even if     |
   |                      | LocalX contains an   | LocalX contains an   |
   |                      | Object Reference, it | Object Reference, it |
   |                      | is overwritten.      | is overwritten.      |
   +----------------------+----------------------+----------------------+
   | Field Unit or Buffer | The object is copied | Fields permanently   |
   | Field                | to the destination   | retain their type    |
   |                      | after implicit       | and cannot be        |
   |                      | result conversion is | changed. Therefore,  |
   |                      | applied.             | CopyObject can only  |
   |                      |                      | be used to copy an   |
   |                      |                      | object of type       |
   |                      |                      | Integer or Buffer to |
   |                      |                      | fields.              |
   +----------------------+----------------------+----------------------+
   | Named data object    | The object is copied | The object and type  |
   |                      | to the destination   | are copied to the    |
   |                      | after implicit       | named location.      |
   |                      | result conversion is |                      |
   |                      | applied to match the |                      |
   |                      | existing type of the |                      |
   |                      | named location.      |                      |
   +----------------------+----------------------+----------------------+


.. _argx-objects:

ArgX Objects
%%%%%%%%%%%%%

#.  Read from ArgX parameters

   -  **ObjectReference** - Automatic dereference, return the target of the
      reference. Use of DeRefOf returns the same.
   -  **Buffer** - Return the Buffer. Can create an Index, Field, or Reference to the buffer.
   -  **Package** - Return the Package. Can create an Index or Reference to the package.
   -  **All other object types** - Return the object.

Example method invocation for the table below::

   MTHD (RefOf (Obj), Buf, Pkg, Obj)


.. table:: **Reading from ArgX Objects**
   :name: reading-from-argx-objects
   :widths: 15 35 35 15

   +-----------------+-----------------+-----------------+-----------------+
   | Parameter       | MTHD ArgX Type  | Read operation  | Result of read  |
   |                 |                 | on ArgX         |                 |
   +=================+=================+=================+=================+
   | RefOf (Obj),    | Reference to    | Store (Arg0,    | Obj             |
   |                 | object Obj      | ...)            |                 |
   |                 |                 |                 | Obj             |
   |                 |                 | CopyObject      |                 |
   |                 |                 | (Arg0, ...)     | Obj             |
   |                 |                 |                 |                 |
   |                 |                 | DeRefOf (Arg0)  |                 |
   +-----------------+-----------------+-----------------+-----------------+
   | Buf,            | Buffer          | Store (Arg1,    | Buf             |
   |                 |                 | ...)            |                 |
   |                 |                 |                 | Buf             |
   |                 |                 | CopyObject      |                 |
   |                 |                 | (Arg1, ...)     | Index (Buf)     |
   |                 |                 |                 |                 |
   |                 |                 | Index (Arg1,    | Field (Buf)     |
   |                 |                 | ...)            |                 |
   |                 |                 |                 |                 |
   |                 |                 | Field (Arg1,    |                 |
   |                 |                 | ...)            |                 |
   +-----------------+-----------------+-----------------+-----------------+
   | Pkg             | Package         | Store (Arg2,    | Pkg             |
   |                 |                 | ...)            |                 |
   |                 |                 |                 | Pkg             |
   |                 |                 | CopyObject      |                 |
   |                 |                 | (Arg2, ...)     | Index (Pkg)     |
   |                 |                 |                 |                 |
   |                 |                 | Index (Arg2,    |                 |
   |                 |                 | ...)            |                 |
   +-----------------+-----------------+-----------------+-----------------+
   | Obj             | All other       | Store (Arg3,    | Obj             |
   |                 | object types    | ...)            |                 |
   |                 |                 |                 | Obj             |
   |                 |                 | CopyObject      |                 |
   |                 |                 | (Arg3, ...)     |                 |
   +-----------------+-----------------+-----------------+-----------------+

2. Store to ArgX parameters

   *  **ObjectReference objects** - Automatic dereference, copy the object and
      overwrite the final target.
   *  **All other object types** - Copy the object and overwrite the ArgX
      variable. (Direct writes to buffer or package ArgX parameters will
      also simply overwrite ArgX)


.. table:: **Writing to ArgX Objects**
   :name: writing-to-argx-objects
   :widths: 20 20 30 30

   +-----------------+-----------------+-----------------+-----------------+
   | Current type of | Object to be    | Write operation | Result of write |
   | ArgX            | written         | on ArgX         | (in ArgX)       |
   +-----------------+-----------------+-----------------+-----------------+
   | RefOf (OldObj)  | Obj             | Store (...,     | RefOf (copy of  |
   |                 |                 | ArgX)           | Obj)            |
   |                 | (Any type)      |                 |                 |
   |                 |                 | CopyObject      | RefOf (copy of  |
   |                 |                 | (..., ArgX)     | Obj)            |
   +-----------------+-----------------+-----------------+-----------------+
   | All other       | Obj             | Store (...,     | Copy of Obj     |
   | object types    |                 | ArgX)           |                 |
   |                 | (Any type)      |                 | Copy of Obj     |
   |                 |                 | CopyObject      |                 |
   |                 |                 | (..., ArgX)     |                 |
   +-----------------+-----------------+-----------------+-----------------+

.. Note:: RefOf (ArgX) returns a reference to ArgX.


.. _localx-objects:

LocalX Objects
%%%%%%%%%%%%%%%

#.  Read from LocalX variables

   *  **ObjectReference** - If performing a DeRefOf return the target of the
      reference. Otherwise, return the reference.
   *  **All other object types** - Return a the object

.. table:: **Reading from LocalX Objects**
   :name: reading-from-localx-objects
   :widths: 25 50 25
   
   +-----------------------+-----------------------+-----------------------+
   | Current LocalX Type   | Read operation on     | Result of read        |
   |                       | LocalX                |                       |
   +-----------------------+-----------------------+-----------------------+
   | RefOf (Obj)           | Store (LocalX, ...)   | RefOf (Obj)           |
   |                       |                       |                       |
   |                       | CopyObject (LocalX,   | RefOf (Obj)           |
   |                       | ...)                  |                       |
   |                       |                       | Obj                   |
   |                       | DeRefOf (LocalX)      |                       |
   +-----------------------+-----------------------+-----------------------+
   | Obj (All other types) | Store (LocalX, ...)   | Obj                   |
   |                       |                       |                       |
   |                       | CopyObject (LocalX,   | Obj                   |
   |                       | ...)                  |                       |
   +-----------------------+-----------------------+-----------------------+

2.  Store to LocalX variables

   *  **All object types** - Delete any existing object in LocalX first, then store a copy of the object.

.. table:: **Writing to LocalX Objects**
   :name: writing-to-localx-objects
   :widths: 20 20 30 30

   +-----------------+-----------------+-----------------+-----------------+
   | Current LocalX  | Object to be    | Write operation | Result of write |
   | Type            | written         | on LocalX       | (in LocalX)     |
   +-----------------+-----------------+-----------------+-----------------+
   | All object      | Obj             | Store (...,     | Copy of Obj     |
   | types           |                 | LocalX)         |                 |
   |                 | (Any type)      |                 | Copy of Obj     |
   |                 |                 | CopyObject      |                 |
   |                 |                 | (..., LocalX)   |                 |
   +-----------------+-----------------+-----------------+-----------------+


.. _named-objects:

Named Objects
%%%%%%%%%%%%%%

#. Read from Named object

   *  **ObjectReference** - If performing a DeRefOf return the target of the reference. Otherwise, return the reference.
   *  **All other object types** - Return the object

.. table:: **Reading from Named Objects**
   :name: reading-from-named-objects
   :widths: 25 50 25
   
   +-----------------------+-----------------------+-----------------------+
   | Current NAME Type     | Read operation on     | Result of read        |
   |                       | NAME                  |                       |
   +-----------------------+-----------------------+-----------------------+
   | RefOf (Obj)           | Store (NAME, ...)     | RefOf (Obj)           |
   |                       |                       |                       |
   |                       | CopyObject (NAME,     | RefOf (Obj)           |
   |                       | ...)                  |                       |
   |                       |                       | Obj                   |
   |                       | DeRefOf (NAME)        |                       |
   +-----------------------+-----------------------+-----------------------+
   | Obj (All other types) | Store (NAME, ...)     | Obj                   |
   |                       |                       |                       |
   |                       | CopyObject (NAME,     | Obj                   |
   |                       | ...)                  |                       |
   +-----------------------+-----------------------+-----------------------+

2.  Store to Named object

   *  **All object types** - Delete any existing object in NAME first, then
      store a copy of the object. The Store operator will perform an
      implicit conversion to the existing type in NAME. CopyObject does not
      perform an implicit store.

.. table:: **Writing to Named Objects**
   :name: writing-to-named-objects
   :widths: 15 15 35 35

   +-----------------+-----------------+-----------------+-----------------+
   | Current NAME    | Object to be    | Write operation | Result of write |
   | Type            | written         | on NAME         | (in NAME)       |
   +-----------------+-----------------+-----------------+-----------------+
   | Any             | Obj             | Store (...,     | Copy of Obj     |
   |                 |                 | NAME)           | (converted to   |
   | (Any Type)      | (Any type)      |                 | match existing  |
   |                 |                 | CopyObject      | type of NAME)   |
   |                 |                 | (..., NAME)     |                 |
   |                 |                 |                 | Copy of Obj (No |
   |                 |                 |                 | conversion)     |
   +-----------------+-----------------+-----------------+-----------------+
