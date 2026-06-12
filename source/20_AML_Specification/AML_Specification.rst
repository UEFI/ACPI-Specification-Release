.. highlight:: none

.. _aml-specification:

ACPI Machine Language (AML) Specification
==========================================

This chapter formally defines the ACPI Machine Language (AML), which is 
the virtual machine language for ACPI control methods on an ACPI-compatible OS. 
ACPI control methods can be written directly in AML, but people usually write 
them in ASL and then compile to AML.

AML is the language processed by the ACPI AML interpreter. It is
primarily a declarative language. It's best not to think of it as a
stream of code, but rather as a set of declarations that the ACPI AML
interpreter will compile into the ACPI Namespace at definition block
load time. For example, notice that DefByte allocates an anonymous
integer variable with a byte-size initial value in ACPI namespace, and
passes in an initial value. The byte in the AML stream that defines the
initial value is not the address of the variable's storage location.

An OEM or platform firmware vendor needs to write ASL and be able to
single-step AML for debugging. (Debuggers and other ACPI control method
language tools are expected to be AML-level tools, not source-level
tools.) An ASL translator implementer must understand how to read ASL
and generate AML. An AML interpreter author must understand how to
execute AML.

AML and ASL are different languages, though they are closely related.

All ACPI-compatible operating systems must support AML. A given user can
define some arbitrary source language (to replace ASL) and write a tool
to translate it to AML. However, the ACPI group will support a single
translator for a single language, ASL.


.. _notation-conventions:

Notation Conventions
--------------------

The notation conventions in the table below help the reader to interpret
the AML formal grammar.

.. list-table:: **AML Grammar Notation Conventions**
   :name: aml-grammar-notation-conventions
   :class: longtable
   :header-rows: 1
   :widths: 25 25 50

   *
     - **Notation Convention**
     - **Description**
     - **Example**
   *
     - 0xdd
     - Refers to a byte value expressed as 2 hexadecimal digits.
     - 0x21
   *
     - Number in bold.
     - Denotes the encoding of the AML term.
     - 
   *
     - Term => Evaluated Type
     - Shows the resulting type of the evaluation of Term.
     - 
   *
     - Single quotes (' ')
     - Indicate constant characters.
     - 'A' => 0x41
   *
     - Term := Term Term ...
     - The term to the left of := can be expanded into the sequence of terms on the right.
     - aterm := bterm cterm means that aterm can be expanded into the two-term sequence of bterm followed by cterm.
   *
     - Term Term Term ...
     - Terms separated from each other by spaces form an ordered list.
     - 
   *
     - Angle brackets (< > )
     - used to group items.
     - <a b> \| <c d> means either a b or c d.
   *
     - Bar symbol ( \| )
     - Separates alternatives.
     - | aterm := bterm \| [cterm dterm] means the following constructs are possible:  
       |   bterm cterm dterm  
       | aterm := [bterm \| cterm] dterm means the following constructs are possible:  
       |   bterm dterm cterm dterm
   *
     - Dash character ( - )
     - Indicates a range.
     - 1-9 means a single digit in the range 1 to 9 inclusive.
   *
     - Parenthesized term following another term.
     - The parenthesized term is the repeat count of the previous term.
     - aterm(3) means aterm aterm aterm.  bterm(n) means n number of bterms.


.. _aml-grammar-definition:

AML Grammar Definition
--------------------------------

This section defines the byte values that make up an AML byte stream.

The AML encoding can be categorized into the following groups:

 -  Table and Table Header encoding
 -  Name objects encoding
 -  Data objects encoding
 -  Package length encoding
 -  Term objects encoding
 -  Miscellaneous objects encoding

.. _table-and-table-header-encoding:

Table and Table Header Encoding
###############################

.. _AMLCode:

  AMLCode 
     := DefBlockHeader_ TermList_

.. _DefBlockHeader:

  DefBlockHeader   := 
     TableSignature_ TableLength_ SpecCompliance_ CheckSum_ OemID_ OemTableID_ OemRevision_ CreatorID_ CreatorRevision_

.. _TableSignature:

  TableSignature   := 
     DWordData   // As defined in section 5.2.3.

.. _TableLength:

  TableLength      := 
     DWordData   // Length of the table in bytes including the block header.

.. _SpecCompliance:

  SpecCompliance   := 
     ByteData_    // The revision of the structure.

.. _CheckSum:

  CheckSum :=
     ByteData_    // Byte checksum of the entire table.

.. _OemID:

  OemID :=
     | ByteData(6)  // OEM ID of up to 6 characters. If the OEM ID is shorter than 6 characters, 
     | it can be terminated with a NULL character.

.. _OemTableID:

  OemTableID := 
     | ByteData(8) // OEM Table ID of up to 8 characters. If the OEM Table ID is shorter than 8 characters, 
     | it can be terminated with a NULL character.

.. _OemRevision:

  OemRevision :=
    DWordData   // OEM Table Revision.

.. _CreatorID:

  CreatorID :=
    DWordData   // Vendor ID of the ASL compiler.

.. _CreatorRevision:

  CreatorRevision :=
    DWordData   // Revision of the ASL compiler.


.. _name-objects-encoding:

Name Objects Encoding
#####################

.. _LeadNameChar:

  LeadNameChar      := 'A'-'Z' | '_'

.. _DigitChar:

  DigitChar         := '0' - '9'

.. _NameChar:

  NameChar          := DigitChar_ | LeadNameChar_

.. _RootChar:

  RootChar          := '\'

.. _ParentPrefixChar:

  ParentPrefixChar  := '^'

  'A'-'Z'           := 0x41 - 0x5A
  
  '_'               := 0x5F
  
  '0'-'9'           := 0x30 - 0x39
  
  '\'               := 0x5C
  
  '^'               := 0x5E

.. _NameSeg:

  NameSeg           := 
    | <leadnamechar_ namechar_ namechar_ namechar_>
    | // Notice that NameSegs shorter than 4 characters are filled with trailing underscores ('_'s).


.. _NameString:

  NameString        := <rootchar_ namepath_> | <prefixpath_ namepath_>

.. _PrefixPath:

  PrefixPath        := Nothing | <'^' prefixpath_>

.. _NamePath:

  NamePath          := NameSeg | DualNamePath_ | MultiNamePath_ | NullName_

.. _DualNamePath:

  DualNamePath      := DualNamePrefix_ NameSeg_ NameSeg_

.. _DualNamePrefix:

  DualNamePrefix    := 0x2E

.. _MultiNamePath:

  MultiNamePath     := MultiNamePrefix_ SegCount_ :ref:`NameSeg(SegCount) <NameSeg>`

.. _MultiNamePrefix:

  MultiNamePrefix   := 0x2F

.. _SegCount:

  SegCount := ByteData
    | // SegCount can be from 1 to 255. For example: MultiNamePrefix(35) is
    | // encoded as 0x2f 0x23 and followed by 35 NameSegs. So, the total		   
    | // encoding length will be 1 + 1 + 35\*4 = 142. Notice that:
    | // DualNamePrefix NameSeg NameSeg has a smaller encoding than the
    | // encoding of: MultiNamePrefix(2) NameSeg NameSeg			   

.. _SimpleName:

  SimpleName := NameString_ | ArgObj_ | LocalObj_

.. _SuperName:

  SuperName := SimpleName_ | DebugObj_ | ReferenceTypeOpcode_

.. _NullName:

  NullName := 0x00

.. _Target:

  Target := SuperName_ | NullName_


.. _data-objects-encoding:

Data Objects Encoding
######################

.. _ComputationalData:

  ComputationalData   := ByteConst_ | WordConst_ | DWordConst_ | QWordConst_ | :ref:`String <AML-string>` | ConstObj_ | RevisionOp_ | DefBuffer_

.. _DataObject:

  DataObject          := ComputationalData_ | DefPackage_ | DefVarPackage_


.. _DataRefObject:

  DataRefObject       := DataObject_ | :ref:`ObjectReference <ObjectReference>`


.. _ByteConst:

  ByteConst           := BytePrefix_ ByteData_

.. _BytePrefix:

  BytePrefix          := 0x0A

.. _WordConst:

  WordConst           := WordPrefix_ WordData_

.. _WordPrefix:

  WordPrefix          := 0x0B

.. _DWordConst:

  DWordConst          := DWordPrefix_ DWordData_

.. _DWordPrefix:

  DWordPrefix         := 0x0C

.. _QWordConst:

  QWordConst          := QWordPrefix_ QWordData_

.. _QWordPrefix:

  QWordPrefix         := 0x0E

.. _AML-String:

  String              := StringPrefix_ AsciiCharList_ NullChar_

.. _StringPrefix:

  StringPrefix        := 0x0D

.. _ConstObj:

  ConstObj            := ZeroOp_ | OneOp_ | OnesOp_

.. _ByteList:

  ByteList            := Nothing | <bytedata_ bytelist_>

.. _ByteData:

  ByteData            := 0x00 - 0xFF

.. _WordData:

  WordData            := ByteData[0:7] ByteData[8:15]
                         // 0x0000-0xFFFF

.. _DWordData:

  DWordData           := WordData[0:15] WordData[16:31]
                         // 0x00000000-0xFFFFFFFF

.. _QWordData:

  QWordData           := DWordData[0:31] DWordData[32:63]
                         // 0x0000000000000000-0xFFFFFFFFFFFFFFFF

.. _AsciiCharList:

  AsciiCharList       := Nothing | <asciichar_ asciicharlist_>

.. _AsciiChar:

  AsciiChar           := 0x01 - 0x7F

.. _NullChar:

  NullChar            := 0x00

.. _ZeroOp:

  ZeroOp              := 0x00

.. _OneOp:

  OneOp               := 0x01

.. _OnesOp:

  OnesOp              := 0xFF

.. _RevisionOp:

  RevisionOp          := ExtOpPrefix_ 0x30

.. _ExtOpPrefix:

  ExtOpPrefix         := 0x5B


.. _package-length-encoding:

Package Length Encoding
#########################

.. _PkgLength:

  PkgLength := 
    | PkgLeadByte_ |
    | <pkgleadbyte_ bytedata_> |
    | <pkgleadbyte_ bytedata_ bytedata> |
    | <pkgleadbyte_ bytedata_ bytedata bytedata>

.. _PkgLeadByte:

  PkgLeadByte := 
    | <bit 7-6: bytedata count that follows (0-3)>
    | <bit 5-4: only used if pkglength < 63>
    | <bit 3-0: least significant package length nybble>

.. Note::

   The high 2 bits of the first byte reveal how many follow bytes are
   in the PkgLength. If the PkgLength has only one byte, bit 0 through 5
   are used to encode the package length (in other words, values 0-63).
   If the package length value is more than 63, more than one byte must
   be used for the encoding in which case bit 4 and 5 of the PkgLeadByte
   are reserved and must be zero. If the multiple bytes encoding is
   used, bits 0-3 of the PkgLeadByte become the least significant 4 bits
   of the resulting package length value. The next ByteData will become
   the next least significant 8 bits of the resulting value and so on,
   up to 3 ByteData bytes. Thus, the maximum package length is 2\*28.


.. _term-objects-encoding:

Term Objects Encoding
######################

.. _Object:

  Object := NameSpaceModifierObj_ | NamedObj_

.. _TermObj:

  TermObj := Object_ | StatementOpcode_ | ExpressionOpcode_

.. _TermList:

  TermList := Nothing | <termobj_ termlist_>

.. _TermArg:

  TermArg := ExpressionOpcode_ | DataObject_ | ArgObj_ | LocalObj_

.. _MethodInvocation:

  MethodInvocation := NameString_ TermArgList_

.. _TermArgList:

  TermArgList := Nothing | <termarg_ termarglist_>


.. _namespace-modifier-objects-encoding:

Namespace Modifier Objects Encoding
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$

.. _NameSpaceModifierObj:

  NameSpaceModifierObj := DefAlias_ | DefName_ | DefScope_

.. _DefAlias:

  DefAlias := AliasOp_ NameString_ NameString_

.. _AliasOp:

  AliasOp := 0x06

.. _DefName:

  DefName := NameOp_ NameString_ DataRefObject_

.. _NameOp:

  NameOp := 0x08

.. _DefScope:

  DefScope := ScopeOp_ PkgLength_ NameString_ TermList_

.. _ScopeOp:

  ScopeOp := 0x10


.. _named-objects-encoding:

Named Objects Encoding
$$$$$$$$$$$$$$$$$$$$$$$

.. _NamedObj:

  NamedObj := 
     DefBankField_ | DefCreateBitField_ | DefCreateByteField_ | DefCreateDWordField_ | DefCreateField_ | DefCreateQWordField_ | DefCreateWordField_ | DefDataRegion_ | DefExternal_ | DefOpRegion_ | DefPowerRes_ | DefThermalZone_

.. _DefBankField:

  DefBankField := 
    BankFieldOp_ PkgLength_ NameString_ NameString_ BankValue_ FieldFlags_ FieldList_

.. _BankFieldOp:

  BankFieldOp := 
    ExtOpPrefix_ 0x87

.. _BankValue:

  BankValue := 
    TermArg_ => Integer

.. _FieldFlags:

  FieldFlags :=
    | ByteData // bit 0-3: AccessType
    |          // 0 AnyAcc
    |          // 1 ByteAcc
    |          // 2 WordAcc
    |          // 3 DWordAcc
    |          // 4 QWordAcc
    |          // 5 BufferAcc
    |          // 6 Reserved
    |          // 7-15 Reserved
    |          // bit 4: LockRule
    |          // 0 NoLock
    |          // 1 Lock
    |          // bit 5-6: UpdateRule
    |          // 0 Preserve
    |          // 1 WriteAsOnes
    |          // 2 WriteAsZeros
    |          // bit 7: Reserved (must be 0)

.. _FieldList:

  FieldList := Nothing | <fieldelement_ fieldlist_>

.. _NamedField:

  NamedField := NameSeg_ PkgLength_

.. _ReservedField:

  ReservedField := 0x00 PkgLength_

.. _AccessField:

  AccessField := 
    0x01 AccessType_ AccessAttrib_

.. _AccessType:

AccessType := 
    | ByteData // Bits 0:3 - Same as AccessType bits of FieldFlags.
    | // Bits 4:5 - Reserved
    | // Bits 7:6 - 0 = AccessAttrib = Normal Access Attributes
    | // 1 = AccessAttrib = AttribBytes (x)
    | // 2 = AccessAttrib = AttribRawBytes (x)
    | // 3 = AccessAttrib = AttribRawProcessBytes (x)
    | //
    | // x' is encoded as bits 0:7 of the AccessAttrib byte.

.. _AccessAttrib:

  AccessAttrib := 
    | ByteData // If AccessType is BufferAcc for the SMB or
    | // GPIO OpRegions, AccessAttrib can be one of
    | // the following values:
    | // 0x02 AttribQuick
    | // 0x04 AttribSendReceive
    | // 0x06 AttribByte
    | // 0x08 AttribWord
    | // 0x0A AttribBlock
    | // 0x0C Attrib ProcessCall
    | // 0x0D AttribBlockProcessCall

.. _ConnectField:

  ConnectField := 
    <0x02 NameString_> | <0x02 :ref:`BufferData <BufferData>`

.. _DefCreateBitField:

  DefCreateBitField := 
    CreateBitFieldOp_ SourceBuff_ BitIndex_ NameString_

.. _CreateBitFieldOp:

  CreateBitFieldOp := 0x8D

.. _SourceBuff:

  SourceBuff := 
    TermArg_ => :ref:`Buffer <Buffer>`

.. _BitIndex:

  BitIndex := 
    TermArg_ => Integer

.. _DefCreateByteField:

  DefCreateByteField := 
    CreateByteFieldOp_ SourceBuff_ ByteIndex_ NameString_

.. _CreateByteFieldOp:

  CreateByteFieldOp := 0x8C

.. _ByteIndex:

  ByteIndex := 
    TermArg_ => Integer

.. _DefCreateDWordField:

  DefCreateDWordField := 
    CreateDWordFieldOp_ SourceBuff_ ByteIndex_ NameString_

.. _CreateDWordFieldOp:

  CreateDWordFieldOp := 0x8A

.. _DefCreateField:

  DefCreateField := 
    CreateFieldOp_ SourceBuff_ BitIndex_ NumBits_ NameString_

.. _CreateFieldOp:

  CreateFieldOp := 
    ExtOpPrefix_ 0x13

.. _NumBits:

  NumBits := 
    TermArg_ => Integer

.. _DefCreateQWordField:

  DefCreateQWordField :=  \
    CreateQWordFieldOp_ SourceBuff_ ByteIndex_ NameString_

.. _CreateQWordFieldOp:

  CreateQWordFieldOp := 0x8F

.. _DefCreateWordField:

  DefCreateWordField := CreateWordFieldOp_ SourceBuff_ ByteIndex_ NameString_

.. _CreateWordFieldOp:

  CreateWordFieldOp := 0x8B

.. _DefDataRegion:

  DefDataRegion := DataRegionOp_ NameString_ TermArg_ TermArg_ TermArg

.. _DataRegionOp:

  DataRegionOp := ExOpPrefix 0x88

.. _DefDevice:

  DefDevice := DeviceOp_ PkgLength_ NameString_ TermList_

.. _DeviceOp:

  DeviceOp := ExtOpPrefix_ 0x82

.. _DefEvent:

  DefEvent := EventOp_ NameString_

.. _EventOp:

  EventOp := ExtOpPrefix_ 0x02

.. _DefExternal:

  DefExternal := ExternalOp_ NameString_ ObjectType_ ArgumentCount_

.. _ExternalOp:

  ExternalOp := 0x15

.. _ObjectType:

  ObjectType := ByteData_

.. _ArgumentCount:

  ArgumentCount := ByteData_ (0 - 7)

.. _DefField:

  DefField := FieldOp_ PkgLength_ NameString_ FieldFlags_ FieldList_

.. _FieldOp:

  FieldOp := ExtOpPrefix_ 0x81

.. _DefIndexField:

  DefIndexField := IndexFieldOp_ PkgLength_ NameString_ NameString_ FieldFlags_ FieldList_

.. _IndexFieldOp:

  IndexFieldOp := ExtOpPrefix_ 0x86

.. _DefMethod:

  DefMethod := MethodOp_ PkgLength_ NameString_ MethodFlags_ TermList_

.. _MethodOp:

  MethodOp := 0x14

.. _MethodFlags:

  MethodFlags := 
    | ByteData // bit 0-2: ArgCount (0-7)
    | // bit 3: SerializeFlag
    | // 0 NotSerialized
    | // 1 Serialized
    | // bit 4-7: SyncLevel (0x00-0x0f)

.. _DefMutex:

  DefMutex := MutexOp_ NameString_ SyncFlags_

.. _MutexOp:

  MutexOp := ExtOpPrefix_ 0x01

.. _SyncFlags:

  SyncFlags := ByteData // bits 0-3: SyncLevel (0x00-0x0f), bits 4-7: Reserved (must be 0)

.. _DefOpRegion:

  DefOpRegion := OpRegionOp_ NameString_ RegionSpace_ RegionOffset_ RegionLen_

.. _OpRegionOp:

  OpRegionOp := ExtOpPrefix_ 0x80

.. _RegionSpace:

  RegionSpace := 
    | ByteData // 0x00 SystemMemory
    |          // 0x01 SystemIO
    |          // 0x02 PCI_Config
    |          // 0x03 EmbeddedControl
    |          // 0x04 SMBus
    |          // 0x05 System CMOS
    |          // 0x06 PciBarTarget
    |          // 0x07 IPMI
    |          // 0x08 GeneralPurposeIO
    |          // 0x09 GenericSerialBus
    |          // 0x0A PCC
    |          // 0x80-0xFF: OEM Defined

.. _RegionOffset:

  RegionOffset := TermArg_ => Integer

.. _RegionLen:

  RegionLen := TermArg_ => Integer

.. _DefPowerRes:

  DefPowerRes := PowerResOp_ PkgLength_ NameString_ SystemLevel_ ResourceOrder_ TermList_

.. _PowerResOp:

  PowerResOp := ExtOpPrefix_ 0x84

.. _SystemLevel:

  SystemLevel := ByteData_

.. _ResourceOrder:

  ResourceOrder := WordData_

.. _ProcID:
  
  ProcID := ByteData_

.. _PblkAddr:

  PblkAddr := DWordData_

.. _PblkLen:

  PblkLen := ByteData_

.. _DefThermalZone:

  DefThermalZone := ThermalZoneOp_ PkgLength_ NameString_ TermList_

.. _ThermalZoneOp:

  ThermalZoneOp := ExtOpPrefix_ 0x85

.. _ExtendedAccessField:

  ExtendedAccessField := 0x03 AccessType_ ExtendedAccessAttrib_ AccessLength

.. _ExtendedAccessAttrib:

  ExtendedAccessAttrib := 
    ByteData // 0x0B AttribBytes, 0x0E AttribRawBytes, 0x0F AttribRawProcess

.. _FieldElement:

  FieldElement := NamedField_ | ReservedField_ | AccessField_ | ExtendedAccessField_ |  ConnectField_


.. _statement-opcodes-encoding:

Statement Opcodes Encoding
$$$$$$$$$$$$$$$$$$$$$$$$$$$$

.. _StatementOpcode:

  StatementOpcode := 
    DefBreak_ | DefBreakPoint_ | DefContinue_ | DefFatal_ | DefIfElse_ |  DefNoop_ | DefNotify_ | DefRelease_ | DefReset_ | DefReturn_ | DefSignal_ | DefSleep_ | DefStall_ | DefWhile_

.. _DefBreak:

  DefBreak := BreakOp_

.. _BreakOp:

  BreakOp := 0xA5

.. _DefBreakPoint:

  DefBreakPoint := BreakPointOp_

.. _BreakPointOp:

  BreakPointOp := 0xCC

.. _DefContinue:

  DefContinue := ContinueOp_

.. _ContinueOp:

  ContinueOp := 0x9F

.. _DefElse:

  DefElse := Nothing | <elseop_ pkglength_ termlist_>

.. _ElseOp:

  ElseOp := 0xA1

.. _DefFatal:

  DefFatal := FatalOp_ FatalType_ FatalCode_ FatalArg_

.. _FatalOp:

  FatalOp := ExtOpPrefix_ 0x32

.. _FatalType:

  FatalType := ByteData_

.. _FatalCode:

  FatalCode := DWordData_

.. _FatalArg:

  FatalArg := TermArg_ => Integer

.. _DefIfElse:

  DefIfElse := IfOp_ PkgLength_ Predicate_ TermList_ DefElse_

.. _IfOp:

  IfOp := 0xA0

.. _Predicate:

  Predicate := TermArg_ => Integer

.. _DefNoop:

  DefNoop := NoopOp_

.. _NoopOp:

  NoopOp := 0xA3

.. _DefNotify:

  DefNotify := NotifyOp_ NotifyObject_ NotifyValue_

.. _NotifyOp:

  NotifyOp := 0x86

.. _NotifyObject:

  NotifyObject := SuperName_ => ThermalZone | Processor | Device

.. _NotifyValue:

  NotifyValue := TermArg_ => Integer

.. _DefRelease:

  DefRelease := ReleaseOp_ MutexObject_

.. _ReleaseOp:

  ReleaseOp := ExtOpPrefix_ 0x27

.. _MutexObject:

  MutexObject := SuperName_

.. _DefReset:

  DefReset := ResetOp_ EventObject_

.. _ResetOp:

  ResetOp := ExtOpPrefix_ 0x26

.. _EventObject:

  EventObject := SuperName_

.. _DefReturn:

  DefReturn := ReturnOp_ ArgObject_

.. _ReturnOp:

  ReturnOp := 0xA4

.. _ArgObject:

  ArgObject := TermArg_ => DataRefObject_

.. _DefSignal:

  DefSignal := SignalOp_ EventObject_

.. _SignalOp:

  SignalOp := ExtOpPrefix_ 0x24

.. _DefSleep:

  DefSleep := SleepOp_ MsecTime_

.. _SleepOp:

  SleepOp := ExtOpPrefix_ 0x22

.. _MsecTime:

  MsecTime := TermArg_ => Integer

.. _DefStall:

  DefStall := StallOp_ UsecTime_

.. _StallOp:

  StallOp := ExtOpPrefix_ 0x21

.. _UsecTime:

  UsecTime := TermArg_ => ByteData_

.. _DefWhile:

  DefWhile := WhileOp_ PkgLength_ Predicate_ TermList_

.. _WhileOp:

  WhileOp := 0xA2
 

.. _expression-opcodes-encoding:

Expression Opcodes Encoding
$$$$$$$$$$$$$$$$$$$$$$$$$$$$

.. _ExpressionOpcode:

  ExpressionOpcode := 
     DefAcquire_ | DefAdd_ | DefAnd_ | DefBuffer_ | DefConcat_ | DefConcatRes_ | DefCondRefOf_ | DefCopyObject_ | DefDecrement_ | DefDerefOf_ | DefDivide_ | DefFindSetLeftBit_ | DefFindSetRightBit_ | DefFromBCD_ | DefIncrement_ | DefIndex_ | DefLAnd_ | DefLEqual_ | DefLGreater_ | DefLGreaterEqual_ | DefLLess_ | DefLLessEqual_ | DefMid_ | DefLNot_ | DefLNotEqual_ | DefLoadTable_ | DefLOr_ | DefMatch_ | DefMod_ | DefMultiply_ | DefNAnd_ | DefNOr_ | DefNot_ | DefObjectType_ | DefOr_ | DefPackage_ | DefVarPackage_ | DefRefOf_ | DefShiftLeft_ | DefShiftRight_ | DefSizeOf_ | DefStore_ | DefSubtract_ | DefTimer_ | DefToBCD_ | DefToBuffer_ | DefToDecimalString_ | DefToHexString_ | DefToInteger | DefToString_ | DefWait_ | DefXOr_ | MethodInvocation_

.. _ReferenceTypeOpcode:

  ReferenceTypeOpcode := DefRefOf_ | DefDerefOf_ | DefIndex_ | UserTermObj

.. _DefAcquire:

  DefAcquire := AcquireOp_ MutexObject_ Timeout_

.. _AcquireOp:

  AcquireOp := ExtOpPrefix_ 0x23

.. _Timeout:

  Timeout := WordData_

.. _DefAdd:

  DefAdd := AddOp_ Operand_ Operand_ Target_

.. _AddOp:

  AddOp := 0x72

.. _Operand:

  Operand := TermArg_ => Integer

.. _DefAnd:

  DefAnd := AndOp_ Operand_ Operand_ Target_

.. _AndOp:

  AndOp := 0x7B

.. _DefBuffer:

  DefBuffer := BufferOp_ PkgLength_ BufferSize_ ByteList_

.. _BufferOp:

  BufferOp := 0x11

.. _BufferSize:

  BufferSize := TermArg_ => Integer

.. _DefConcat:

  DefConcat := ConcatOp_ Data_ Data_ Target_

.. _ConcatOp:

  ConcatOp := 0x73

.. _Data:

  Data := TermArg => ComputationalData_

.. _DefConcatRes:

  DefConcatRes := ConcatResOp_ BufData_ BufData_ Target_

.. _ConcatResOp:

  ConcatResOp := 0x84

.. _BufData:

  BufData := TermArg_ => :ref:`Buffer <Buffer>`

.. _DefCondRefOf:

  DefCondRefOf := CondRefOfOp_ SuperName_ Target_

.. _CondRefOfOp:

  CondRefOfOp := ExtOpPrefix_ 0x12

.. _DefCopyObject:

  DefCopyObject := CopyObjectOp_ TermArg_ SimpleName_

.. _CopyObjectOp:

  CopyObjectOp := 0x9D

.. _DefDecrement:

  DefDecrement := DecrementOp_ SuperName_

.. _DecrementOp:

  DecrementOp := 0x76

.. _DefDerefOf:

  DefDerefOf := DerefOfOp_ ObjReference_

.. _DerefOfOp:

  DerefOfOp := 0x83

.. _ObjReference:

  ObjReference := TermArg_ => :ref:`ObjectReference <ObjectReference>` | String

.. _DefDivide:

  DefDivide := DivideOp_ Dividend_ Divisor_ Remainder_ Quotient_

.. _DivideOp:

  DivideOp := 0x78

.. _Dividend:

  Dividend := TermArg_ => Integer

.. _Divisor:

  Divisor := TermArg_ => Integer

.. _Remainder:

  Remainder := Target_

.. _Quotient:

  Quotient := Target_

.. _DefFindSetLeftBit:

  DefFindSetLeftBit := FindSetLeftBitOp_ Operand Target_

.. _FindSetLeftBitOp:

  FindSetLeftBitOp := 0x81

.. _DefFindSetRightBit:

  DefFindSetRightBit := FindSetRightBitOp_ Operand Target_

.. _FindSetRightBitOp:

  FindSetRightBitOp := 0x82

.. _DefFromBCD:

  DefFromBCD := FromBCDOp_ BCDValue_ Target_

.. _FromBCDOp:

  FromBCDOp := ExtOpPrefix_ 0x28

.. _BCDValue:

  BCDValue := TermArg_ => Integer

.. _DefIncrement:

  DefIncrement := IncrementOp_ SuperName_

.. _IncrementOp:

  IncrementOp := 0x75

.. _DefIndex:

  DefIndex := IndexOp_ BuffPkgStrObj_ IndexValue_ Target_

.. _IndexOp:

  IndexOp := 0x88

.. _BuffPkgStrObj:

  BuffPkgStrObj := TermArg_ => :ref:`Buffer <Buffer>`, Package, or String

.. _IndexValue:

  IndexValue := TermArg_ => Integer

.. _DefLAnd:

  DefLAnd := LandOp_ Operand_ Operand_

.. _LandOp:

  LandOp := 0x90

.. _DefLEqual:

  DefLEqual := LequalOp_ Operand_ Operand_

.. _LequalOp:

  LequalOp := 0x93

.. _DefLGreater:

  DefLGreater := LgreaterOp_ Operand_ Operand_

.. _LgreaterOp:

  LgreaterOp := 0x94

.. _DefLGreaterEqual:

  DefLGreaterEqual := LgreaterEqualOp_ Operand_ Operand_

.. _LgreaterEqualOp:

  LgreaterEqualOp := LnotOp_ LlessOp_

.. _DefLLess:

  DefLLess := LlessOp_ Operand_ Operand_

.. _LlessOp:

  LlessOp := 0x95

.. _DefLLessEqual:

  DefLLessEqual := LlessEqualOp_ Operand_ Operand_

.. _LlessEqualOp:

  LlessEqualOp := LnotOp_ LgreaterOp_

.. _DefLNot:

  DefLNot := LnotOp_ Operand_

.. _LnotOp:

  LnotOp := 0x92

.. _DefLNotEqual:

  DefLNotEqual := LnotEqualOp_ Operand_ Operand_

.. _LnotEqualOp:

  LnotEqualOp := LnotOp_ LequalOp_

.. _DefLoad:

  DefLoad := LoadOp_ NameString_ Target_

.. _LoadOp:

  LoadOp := ExtOpPrefix_ 0x20

.. _DefLoadTable:

  DefLoadTable := LoadTableOp_ TermArg_ TermArg_ TermArg_ TermArg_ TermArg_ TermArg_

.. _LoadTableOp:

  LoadTableOp := ExtOpPrefix_ 0x1F

.. _DefLOr:

  DefLOr := LorOp_ Operand_ Operand_

.. _LorOp:

  LorOp := 0x91

.. _DefMatch:

  DefMatch := MatchOp_ SearchPkg_ MatchOpcode_ Operand_ MatchOpcode_ Operand_ StartIndex_

.. _MatchOp:

  MatchOp := 0x89

.. _SearchPkg:

  SearchPkg := TermArg_ => Package

.. _MatchOpcode:

  MatchOpcode := 
    | ByteData // 0 MTR
    | // 1 MEQ
    | // 2 MLE
    | // 3 MLT
    | // 4 MGE
    | // 5 MGT

.. _StartIndex:

  StartIndex := TermArg_ => Integer

.. _DefMid:

  DefMid := MidOp_ MidObj_ TermArg_ TermArg_ Target_

.. _MidOp:

  MidOp := 0x9E

.. _MidObj:

  MidObj := TermArg_ => :ref:`Buffer <Buffer>` | String

.. _DefMod:

  DefMod := ModOp_ Dividend_ Divisor_ Target_

.. _ModOp:

  ModOp := 0x85

.. _DefMultiply:

  DefMultiply := MultiplyOp_ Operand_ Operand_ Target_

.. _MultiplyOp:

  MultiplyOp := 0x77

.. _DefNAnd:

  DefNAnd := NandOp_ Operand_ Operand_ Target_

.. _NandOp:

  NandOp := 0x7C

.. _DefNOr:

  DefNOr := NorOp_ Operand_ Operand_ Target_

.. _NorOp:

  NorOp := 0x7E

.. _DefNot:

  DefNot := NotOp_ Operand_ Target_

.. _NotOp:

  NotOp := 0x80

.. _DefObjectType:

  DefObjectType := ObjectTypeOp_ <SimpleName_ | DebugObj_ |  DefRefOf_ | DefDerefOf_ | DefIndex_>

.. _ObjectTypeOp:

  ObjectTypeOp := 0x8E

.. _DefOr:

  DefOr := OrOp Operand_ Operand_ Target_

.. _OrOp:

  OrOp := 0x7D

.. _DefPackage:

  DefPackage := PackageOp_ PkgLength_ NumElements_ PackageElementList_

.. _PackageOp:

  PackageOp := 0x12

.. _DefVarPackage:

  DefVarPackage := VarPackageOp_ PkgLength_ VarNumElements_ PackageElementList_

.. _VarPackageOp:

  VarPackageOp := 0x13

.. _NumElements:

  NumElements := ByteData_

.. _VarNumElements:

  VarNumElements := TermArg_ => Integer

.. _PackageElementList:

  PackageElementList := Nothing | <packageelement_ packageelementlist_>

.. _PackageElement:

  PackageElement := DataRefObject_ | NameString_

.. _DefRefOf:

  DefRefOf := RefOfOp_ SuperName_

.. _RefOfOp:

  RefOfOp := 0x71

.. _DefShiftLeft:

  DefShiftLeft := ShiftLeftOp_ Operand_ ShiftCount_ Target_

.. _ShiftLeftOp:

  ShiftLeftOp := 0x79

.. _ShiftCount:

  ShiftCount := TermArg_ => Integer

.. _DefShiftRight:

  DefShiftRight := ShiftRightOp_ Operand_ ShiftCount_ Target_

.. _ShiftRightOp:

  ShiftRightOp := 0x7A

.. _DefSizeOf:

  DefSizeOf := SizeOfOp_ SuperName_

.. _SizeOfOp:

  SizeOfOp := 0x87

.. _DefStore:

  DefStore := StoreOp_ TermArg_ SuperName_

.. _StoreOp:

  StoreOp := 0x70

.. _DefSubtract:

  DefSubtract := SubtractOp_ Operand_ Operand_ Target_

.. _SubtractOp:

  SubtractOp := 0x74

.. _DefTimer:

  DefTimer := TimerOp_

.. _TimerOp:

  TimerOp := 0x5B 0x33

.. _DefToBCD:

  DefToBCD := ToBCDOp_ Operand_ Target_

.. _ToBCDOp:

  ToBCDOp := ExtOpPrefix_ 0x29

.. _DefToBuffer:

  DefToBuffer := ToBufferOp_ Operand_ Target_

.. _ToBufferOp:

  ToBufferOp := 0x96

.. _DefToDecimalString:

  DefToDecimalString := ToDecimalStringOp_ Operand_ Target_

.. _ToDecimalStringOp:

  ToDecimalStringOp := 0x97

.. _DefToHexString:

  DefToHexString := ToHexStringOp_ Operand_ Target_

.. _ToHexStringOp:

  ToHexStringOp := 0x98

.. _DefToInteger:

  DefToInteger := ToIntegerOp_ Operand_ Target_

.. _ToIntegerOp:

  ToIntegerOp := 0x99

.. _DefToString:

  DefToString := ToStringOp_ TermArg_ LengthArg_ Target_

.. _LengthArg:

  LengthArg := TermArg_ => Integer

.. _ToStringOp:

  ToStringOp := 0x9C

.. _DefWait:

  DefWait := WaitOp_ EventObject_ Operand_

.. _WaitOp:

  WaitOp := ExtOpPrefix_ 0x25

.. _DefXOr:

  DefXOr := XorOp_ Operand_ Operand_ Target_

.. _XorOp:

  XorOp := 0x7F


.. _miscellaneous-objects-encoding:

Miscellaneous Objects Encoding
##############################

Miscellaneous objects include:

  -  Arg objects
  -  Local objects
  -  Debug objects


.. _arg-objects-encoding:

Arg Objects Encoding
$$$$$$$$$$$$$$$$$$$$$

.. _ArgObj:

  ArgObj := Arg0Op | Arg1Op | Arg2Op | Arg3Op | Arg4Op | Arg5Op | Arg6Op
  
  Arg0Op := 0x68
  
  Arg1Op := 0x69
  
  Arg2Op := 0x6A
  
  Arg3Op := 0x6B
  
  Arg4Op := 0x6C
  
  Arg5Op := 0x6D
  
  Arg6Op := 0x6E


.. _local-objects-encoding:

Local Objects Encoding
$$$$$$$$$$$$$$$$$$$$$$$$

.. _LocalObj:

  LocalObj := Local0Op | Local1Op | Local2Op | Local3Op | Local4Op | Local5Op | Local6Op | Local7Op
  
  Local0Op := 0x60
  
  Local1Op := 0x61
  
  Local2Op := 0x62
  
  Local3Op := 0x63
  
  Local4Op := 0x64
  
  Local5Op := 0x65
  
  Local6Op := 0x66
  
  Local7Op := 0x67


.. _debug-objects-encoding:

Debug Objects Encoding
$$$$$$$$$$$$$$$$$$$$$$$$

.. _DebugObj:

  DebugObj := DebugOp_

.. _DebugOp:

  DebugOp := ExtOpPrefix_ 0x31


.. _aml-byte-stream-byte-values:

AML Byte Stream Byte Values
----------------------------

The following table lists all  byte values that can be found in an AML byte stream, and the meaning of each byte value. This table is useful for debugging AML code.

.. list-table:: **AML Byte Stream Byte Values**
   :name: aml-byte-stream-byte-values-table
   :class: longtable
   :header-rows: 1
   :widths: 15 25 15 30 15

   * - **Encoding Value**
     - **Encoding Name**
     - **Encoding Group**
     - **Fixed List Arguments**
     - **Variable List Arguments**
   * - 0x00
     - ZeroOp
     - Data Object
     - —
     - —
   * - 0x01
     - OneOp
     - Data Object
     - —
     - —
   * - 0x02-0x05
     - —
     - —
     - —
     - —
   * - 0x06
     - AliasOp
     - Term Object
     - NameString NameString
     - —
   * - 0x07
     - —
     - —
     - —
     - —
   * - 0x08
     - NameOp
     - Term Object
     - NameString DataRefObject
     - —
   * - 0x09
     - —
     - —
     - —
     - —
   * - 0x0A
     - BytePrefix
     - Data Object
     - ByteData
     - —
   * - 0x0B
     - WordPrefix
     - Data Object
     - WordData
     - —
   * - 0x0C
     - DWordPrefix
     - Data Object
     - DWordData
     - —
   * - 0x0D
     - StringPrefix
     - Data Object
     - AsciiCharList NullChar
     - —
   * - 0x0E
     - QWordPrefix
     - Data Object
     - QWordData
     - —
   * - 0x0F
     - —
     - —
     - —
     - —
   * - 0x10
     - ScopeOp
     - Term Object
     - NameString
     - TermList
   * - 0x11
     - BufferOp
     - Term Object
     - TermArg
     - ByteList
   * - 0x12
     - PackageOp
     - Term Object
     - ByteData
     - Package TermList
   * - 0x13
     - VarPackageOp
     - Term Object
     - TermArg
     - Package TermList
   * - 0x14
     - MethodOp
     - Term Object
     - NameString ByteData
     - TermList
   * - 0x15
     - ExternalOp
     - Name Object
     - NameString ByteData ByteData
     - —
   * - 0x16-0x2D
     - —
     - —
     - —
     - —
   * - 0x2E ('.')
     - DualNamePrefix
     - Name Object
     - NameSeg NameSeg
     - —
   * - 0x2F ('/')
     - MultiNamePrefix
     - Name Object
     - ByteData NameSeg(N)
     - —
   * - 0x30-0x39 ('0'-'9')
     - DigitChar
     - Name Object
     - —
     - —
   * - 0x3A-0x40
     - —
     - —
     - —
     - —
   * - 0x41-0x5A ('A'-'Z')
     - NameChar
     - Name Object
     - —
     - —
   * - 0x5B ('[')
     - ExtOpPrefix
     - —
     - ByteData
     - —
   * - 0x5B 0x00
     - —
     - —
     - —
     - —
   * - 0x5B 0x01
     - MutexOp
     - Term Object
     - NameString ByteData
     - —
   * - 0x5B 0x02
     - EventOp
     - Term Object
     - NameString
     - —
   * - 0x5B 0x12
     - CondRefOfOp
     - Term Object
     - SuperName SuperName
     - —
   * - 0x5B 0x13
     - CreateFieldOp
     - Term Object
     - TermArg TermArg TermArg NameString
     - —
   * - 0x5B 0x1F
     - LoadTableOp
     - Term Object
     - TermArg TermArg TermArg TermArg TermArg TermArg
     - —
   * - 0x5B 0x20
     - LoadOp
     - Term Object
     - NameString SuperName
     - —
   * - 0x5B 0x21
     - StallOp
     - Term Object
     - TermArg
     - —
   * - 0x5B 0x22
     - SleepOp
     - Term Object
     - TermArg
     - —
   * - 0x5B 0x23
     - AcquireOp
     - Term Object
     - SuperName WordData
     - —
   * - 0x5B 0x24
     - SignalOp
     - Term Object
     - SuperName
     - —
   * - 0x5B 0x25
     - WaitOp
     - Term Object
     - SuperName TermArg
     - —
   * - 0x5B 0x26
     - ResetOp
     - Term Object
     - SuperName
     - —
   * - 0x5B 0x27
     - ReleaseOp
     - Term Object
     - SuperName
     - —
   * - 0x5B 0x28
     - FromBCDOp
     - Term Object
     - TermArg Target
     - —
   * - 0x5B 0x29
     - ToBCD
     - Term Object
     - TermArg Target
     - —
   * - 0x5B 0x2A
     - Reserved
     - —
     - —
     - —
   * - 0x5B 0x30
     - RevisionOp
     - Data Object
     - —
     - —
   * - 0x5B 0x31
     - DebugOp
     - Debug Object
     - —
     - —
   * - 0x5B 0x32
     - FatalOp
     - Term Object
     - ByteData DWordData TermArg
     - —
   * - 0x5B 0x33
     - TimerOp
     - Term Object
     - —
     - —
   * - 0x5B 0x80
     - OpRegionOp
     - Term Object
     - NameString ByteData TermArg TermArg
     - —
   * - 0x5B 0x81
     - FieldOp
     - Term Object
     - NameString ByteData
     - FieldList
   * - 0x5B 0x82
     - DeviceOp
     - Term Object
     - NameString
     - TermList
   * - 0x5B 0x83
     - *Permanently Reserved*
     - ---
     - Use of this opcode for ProcessorOp has been deprecated in ACPI 6.4, and is not to be reused.
     - ---
   * - 0x5B 0x84
     - PowerResOp
     - Term Object
     - NameString ByteData WordData
     - TermList
   * - 0x5B 0x85
     - ThermalZoneOp
     - Term Object
     - NameString
     - TermList
   * - 0x5B 0x86
     - IndexFieldOp
     - Term Object
     - NameString NameString ByteData
     - FieldList
   * - 0x5B 0x87
     - BankFieldOp
     - Term Object
     - NameString NameString TermArg ByteData
     - FieldList
   * - 0x5B 0x88
     - DataRegionOp
     - Term Object
     - NameString TermArg TermArg TermArg
     - —
   * - 0x5B 0x80 - 0x5B 0xFF
     - —
     - —
     - —
     - —
   * - 0x5C ('\\')
     - RootChar
     - Name Object
     - —
     - —
   * - 0x5D
     - —
     - —
     - —
     - —
   * - 0x5E ('^')
     - ParentPrefixChar
     - Name Object
     - —
     - —
   * - 0x5F('\_')
     - NameChar—
     - Name Object
     - —
     - —
   * - 0x60 ('\`')
     - Local0Op
     - Local Object
     - —
     - —
   * - 0x61 ('a')
     - Local1Op
     - Local Object
     - —
     - —
   * - 0x62 ('b')
     - Local2Op
     - Local Object
     - —
     - —
   * - 0x63 ('c')
     - Local3Op
     - Local Object
     - —
     - —
   * - 0x64 ('d')
     - Local4Op
     - Local Object
     - —
     - —
   * - 0x65 ('e')
     - Local5Op
     - Local Object
     - —
     - —
   * - 0x66 ('f')
     - Local6Op
     - Local Object
     - —
     - —
   * - 0x67 ('g')
     - Local7Op
     - Local Object
     - —
     - —
   * - 0x68 ('h')
     - Arg0Op
     - Arg Object
     - —
     - —
   * - 0x69 ('i')
     - Arg1Op
     - Arg Object
     - —
     - —
   * - 0x6A ('j')
     - Arg2Op
     - Arg Object
     - —
     - —
   * - 0x6B ('k')
     - Arg3Op
     - Arg Object
     - —
     - —
   * - 0x6C ('l')
     - Arg4Op
     - Arg Object
     - —
     - —
   * - 0x6D ('m')
     - Arg5Op
     - Arg Object
     - —
     - —
   * - 0x6E ('n')
     - Arg6Op
     - Arg Object
     - —
     - —
   * - 0x6F
     - —
     - —
     - —
     - —
   * - 0x70
     - StoreOp
     - Term Object
     - TermArg SuperName
     - —
   * - 0x71
     - RefOfOp
     - Term Object
     - SuperName
     - —
   * - 0x72
     - AddOp
     - Term Object
     - TermArg TermArg Target
     - —
   * - 0x73
     - ConcatOp
     - Term Object
     - TermArg TermArg Target
     - —
   * - 0x74
     - SubtractOp
     - Term Object
     - TermArg TermArg Target
     - —
   * - 0x75
     - IncrementOp
     - Term Object
     - SuperName
     - —
   * - 0x76
     - DecrementOp
     - Term Object
     - SuperName
     - —
   * - 0x77
     - MultiplyOp
     - Term Object
     - TermArg TermArg Target
     - —
   * - 0x78
     - DivideOp
     - Term Object
     - TermArg TermArg Target Target
     - —
   * - 0x79
     - ShiftLeftOp
     - Term Object
     - TermArg TermArg Target
     - —
   * - 0x7A
     - ShiftRightOp
     - Term Object
     - TermArg TermArg Target
     - —
   * - 0x7B
     - AndOp
     - Term Object
     - TermArg TermArg Target
     - —
   * - 0x7C
     - NandOp
     - Term Object
     - TermArg TermArg Target
     - —
   * - 0x7D
     - OrOp
     - Term Object
     - TermArg TermArg Target
     - —
   * - 0x7E
     - NorOp
     - Term Object
     - TermArg TermArg Target
     - —
   * - 0x7F
     - XorOp
     - Term Object
     - TermArg TermArg Target
     - —
   * - 0x80
     - NotOp
     - Term Object
     - TermArg Target
     - —
   * - 0x81
     - FindSetLeftBitOp
     - Term Object
     - TermArg Target
     - —
   * - 0x82
     - FindSetRightBitOp
     - Term Object
     - TermArg Target
     - —
   * - 0x83
     - DerefOfOp
     - Term Object
     - TermArg
     - —
   * - 0x84
     - ConcatResOp
     - Term Object
     - TermArg TermArg Target
     - —
   * - 0x85
     - ModOp
     - Term Object
     - TermArg TermArg Target
     - —
   * - 0x86
     - NotifyOp
     - Term Object
     - SuperName TermArg
     - —
   * - 0x87
     - SizeOfOp
     - Term Object
     - SuperName
     - —
   * - 0x88
     - IndexOp
     - Term Object
     - TermArg TermArg Target
     - —
   * - 0x89
     - MatchOp
     - Term Object
     - TermArg ByteData TermArg ByteData TermArg TermArg
     - —
   * - 0x8A
     - CreateDWordFieldOp
     - Term Object
     - TermArg TermArg NameString
     - —
   * - 0x8B
     - CreateWordFieldOp
     - Term Object
     - TermArg TermArg NameString
     - —
   * - 0x8C
     - CreateByteFieldOp
     - Term Object
     - TermArg TermArg NameString
     - —
   * - 0x8D
     - CreateBitFieldOp
     - Term Object
     - TermArg TermArg NameString
     - —
   * - 0x8E
     - ObjectTypeOp
     - Term Object
     - SuperName
     - —
   * - 0x8F
     - CreateQWordFieldOp
     - Term Object
     - TermArg TermArg NameString
     - —
   * - 0x90
     - LandOp
     - Term Object
     - TermArg TermArg
     - —
   * - 0x91
     - LorOp
     - Term Object
     - TermArg TermArg
     - —
   * - 0x92
     - LnotOp
     - Term Object
     - TermArg
     - —
   * - 0x92 0x93
     - LNotEqualOp
     - Term Object
     - TermArg TermArg
     - —
   * - 0x92 0x94
     - LLessEqualOp
     - Term Object
     - TermArg TermArg
     - —
   * - 0x92 0x95
     - LGreaterEqualOp
     - Term Object
     - TermArg TermArg
     - —
   * - 0x93
     - LEqualOp
     - Term Object
     - TermArg TermArg
     - —
   * - 0x94
     - LGreaterOp
     - Term Object
     - TermArg TermArg
     - —
   * - 0x95
     - LLessOp
     - Term Object
     - TermArg TermArg
     - —
   * - 0x96
     - ToBufferOp
     - Term Object
     - TermArg Target
     - —
   * - 0x97
     - ToDecimalStringOp
     - Term Object
     - TermArg Target
     - —
   * - 0x98
     - ToHexStringOp
     - Term Object
     - TermArg Target
     - —
   * - 0x99
     - ToIntegerOp
     - Term Object
     - TermArg Target
     - —
   * - 0x9A-0x9B
     - —
     - —
     - —
     - —
   * - 0x9C
     - ToStringOp
     - Term Object
     - TermArg TermArg Target
     - —
   * - 0x9D
     - CopyObjectOp
     - Term Object
     - TermArg SimpleName
     - —
   * - 0x9E
     - MidOp
     - Term Object
     - TermArg TermArg TermArg Target
     - —
   * - 0x9F
     - ContinueOp
     - Term Object
     - —
     - —
   * - 0xA0
     - IfOp
     - Term Object
     - TermArg
     - TermList
   * - 0xA1
     - ElseOp
     - Term Object
     - —
     - TermList
   * - 0xA2
     - WhileOp
     - Term Object
     - TermArg
     - TermList
   * - 0xA3
     - NoopOp
     - Term Object
     - —
     - —
   * - 0xA4
     - ReturnOp
     - Term Object
     - TermArg
     - —
   * - 0xA5
     - BreakOp
     - Term Object
     - —
     - —
   * - 0xA6-0xCB
     - —
     - —
     - —
     - —
   * - 0xCC
     - BreakPointOp
     - Term Object
     - —
     - —
   * - 0xCD-0xFE
     - —
     - —
     - —
     - —
   * - 0xFF
     - OnesOp
     - Data Object
     - —
     - —



.. _aml-encoding-of-names-in-the-namespace:

AML Encoding of Names in the Namespace
------------------------------------------------

Assume the following namespace exists::

 \\
 S0
   MEM
     SET
     GET
 S1
   MEM
     SET
     GET
   CPU
     SET
     GET

Assume further that a definition block is loaded that creates a node
\\S0.CPU.SET, and loads a block using it as a root. Assume the loaded
block contains the following names::

 STP1
 ^GET
 ^^PCI0
 ^^PCI0.SBS
 \\S2
 \\S2.ISA.COM1
 ^^^S3
 ^^^S2.MEM
 ^^^S2.MEM.SET
 Scope(\S0.CPU.SET.STP1) {
   XYZ
   ^ABC
   ^ABC.DEF
 }

This will be encoded in AML as::

  'STP1'
  ParentPrefixChar 'GET_'
  ParentPrefixChar ParentPrefixChar 'PCI0'
  ParentPrefixChar ParentPrefixChar DualNamePrefix 'PCI0' 'SBS_'
  RootChar 'S2__'
  RootChar MultiNamePrefix 3 'S2__' 'ISA_' 'COM1'
  ParentPrefixChar ParentPrefixChar ParentPrefixChar 'S3__'
  ParentPrefixChar ParentPrefixChar ParentPrefixChar DualNamePrefix 'S2__' 'MEM_'
  ParentPrefixChar ParentPrefixChar ParentPrefixChar MultiNamePrefix 3 'S2__' 'MEM_' 'SET_'

After the block is loaded, the namespace will look like this (names
added to the namespace by the loading operation are shown in bold)::

 \\
   S0
     MEM
       SET
       GET
     CPU
       SET
         STP1
           XYZ
         ABC
           DEF
       GET
     PCI0
       SBS
   S1
     MEM
       SET
       GET
     CPU
       SET
       GET
   S2
     ISA
       COM1
     MEM
       SET
   S3

