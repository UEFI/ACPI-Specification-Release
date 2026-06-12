.. _asl-language-grammar:

ASL Language Grammar
----------------------

The purpose of this section is to unambiguously state the grammar rules used by the syntax checker of an ASL compiler.

ASL statements declare objects. Each object has three parts, one of which is required and two of which are optional::

  Object := ObjectType FixedList VariableList

FixedList refers to a list, of known length, that supplies data that all
instances of a given ObjectType must have. A fixed list is written as (
a , b , c , ... ) where the number of arguments depends on the specific
ObjectType, and some elements can be nested objects, that is (a, b, (q,
r, s, t), d). Arguments to a FixedList can have default values, in which
case they can be skipped. Thus, (a,,c) will cause the default value for
the second argument to be used. Some ObjectTypes can have a null
FixedList, which is simply omitted. Trailing arguments of some object
types can be left out of a fixed list, in which case the default value
is used.

VariableList refers to a list, not of predetermined length, of child
objects that help define the parent. It is written as { x, y, z, aa, bb,
cc } where any argument can be a nested object. ObjectType determines
what terms are legal elements of the VariableList. Some ObjectTypes may
have a null variable list, which is simply omitted.

Other rules for writing ASL statements are the following:

-  Multiple blanks are the same as one. Blank, (, ), ',' and newline are
   all token separators.
-  // marks the beginning of a comment, which continues from the // to
   the end of the line.
-  /\* marks the beginning of a comment, which continues from the /\* to
   the next \*/.
-  "" (quotes) surround an ASCII string.
-  Numeric constants can be written in three ways: ordinary decimal,
   octal (using 0ddd) or hexadecimal, using the notation 0xdd.
-  Nothing indicates an empty item. For example, { Nothing } is
   equivalent to {}.


.. _asl-grammar-notation:

ASL Grammar Notation
#####################

The notation used to express ASL grammar is specified in the following table.

.. list-table:: **ASL Grammar Notation**
   :name: asl-grammar-notation-table
   :widths: 15 30 55

   *
     - **Notation Convention**
     - **Description**
     - **Example**
   *
     - Term := Term Term ...
     - The term to the left of := can be expanded into the sequence of terms on the right.
     - aterm := bterm cterm means that aterm can be expanded into the two-term sequence of bterm followed by cterm.
   *
     - Angle brackets (< > )
     - used to group items.
     - <a b> \| <c d> means either  a b or c d.
   *
     - Arrow (=>)
     - Indicates required run-time reduction of an ASL argument to an AML data type.  Means "reduces to" or "evaluates to" at run-time.
     - "TermArg => Integer" means that the argument must be an ASL TermArg that must resolve to an Integer data type when it is evaluated by an AML interpreter.
   *
     - Bar symbol ( \| )
     - Separates alternatives.
     - 
       | aterm := bterm \| <cterm dterm> means the following constructs are possible: 
       |   bterm 
       |   cterm dterm  
       | aterm := <bterm \| cterm> dterm means the following constructs are possible: 
       |   bterm dterm 
       |   cterm dterm
   *
     - Term Term Term
     - Terms separated from each other by spaces form an ordered list.
     - N/A
   *
     - Word in bold
     - Denotes the name of a term in the ASL grammar, representing any instance of such a term. ASL terms are not case-sensitive.
     - In the following ASL term definition:  ThermalZone (ZoneName) {TermList}  the item in bold is the name of the term.
   *
     - Word in italics
     - Names of arguments to objects that are replaced for a given instance.
     - In the following ASL term definition:  ThermalZone (ZoneName) {TermList}  the italicized item is an argument. The item that is not bolded or italicized is defined elsewhere in the ASL grammar.
   *
     - Single quotes (' ')
     - Indicate constant characters.
     - 'A'
   *
     - 0xdd
     - Refers to a byte value expressed as two hexadecimal digits.
     - 0x21 means a value of hexadecimal 21, or decimal 37. Notice that a value expressed in hexadecimal must start with a leading zero (0).
   *
     - Dash character ( - )
     - Indicates a range.
     - 1-9 means a single digit in the range 1 to 9 inclusive.


.. _asl-name-and-pathname-terms:

ASL Name and Pathname Terms
##############################

// Name and path characters supported

.. _LeadNameChar:

     LeadNameChar :=
       'A'-'Z' \| 'a'-'z' \| '_'

.. _DigitChar:

     DigitChar :=
       '0'-'9'

.. _NameChar:

     NameChar :=
       DigitChar_ \| LeadNameChar_

.. _RootChar:

     RootChar :=
       '\'

.. _ParentPrefixChar:

     ParentPrefixChar :=
       '^'

.. _PathSeparatorChar:

     PathSeparatorChar :=
       '.'

.. _CommaChar:

     CommaChar :=
       ','

.. _SemicolonDelimiter:

     SemicolonDelimiter :=
       Nothing \| ';'


// Names and paths

.. _NameSeg:

     NameSeg :=
        | <LeadNameChar_> \|
        | <LeadNameChar_ NameChar_> \|
        | <LeadNameChar NameChar NameChar> \|
        | <LeadNameChar NameChar NameChar NameChar>

.. _NameString:

     NameString :=
       <RootChar_ NamePath_> \| <ParentPrefixChar_ PrefixPath_ NamePath_> \| NonEmptyNamePath_

.. _NamePath:

     NamePath :=
       Nothing \| <NameSeg_ NamePathTail_>

.. _NamePathTail:

     NamePathTail :=
       Nothing \| <PathSeparatorChar_ NameSeg_ NamePathTail_>

.. _NonEmptyNamePath:

     NonEmptyNamePath :=
       NameSeg_ \| <NameSeg_ NamePathTail_>

.. _prefixpath:

     PrefixPath :=
       Nothing \| <ParentPrefixChar_ PrefixPath_>

 
.. _asl-root-and-secondary-terms:

ASL Root and Secondary Terms
##############################

// Root Terms

.. _ASLCode:

    ASLCode :=
       DefinitionBlockList_

.. _DefinitionBlockList:

    DefinitionBlockList :=
       DefinitionBlockTerm_ \| <DefinitionBlockTerm DefinitionBlockList>


// Major Terms

.. _SuperName:

    SuperName :=
         NameString_ \| ArgTerm_ \| LocalTerm_ \| DebugTerm_ \| ReferenceTypeOpcode_ \| MethodInvocationTerm_

.. _Target:

    Target :=
       Nothing \| SuperName_

.. _TermArg:

    TermArg :=
       ExpressionOpcode_ \| DataObject_ \| ArgTerm_ \| LocalTerm_ \| NameString_ \| SymbolicExpression

.. _MethodInvocationTerm:

    MethodInvocationTerm :=
       | NameString_ ( // NameString => Method
       |    ArgList_
       | ) => Nothing \| DataRefObject_


// List Terms

.. _ArgList:

     ArgList :=
       Nothing \| <TermArg_ ArgListTail_>

.. _ArgListTail:

     ArgListTail :=
       Nothing \| <CommaChar_ TermArg_ ArgListTail>

.. _ByteList:

     ByteList :=
       Nothing \| <ByteConstExpr_ ByteListTail_>

.. _ByteListTail:

     ByteListTail :=
       Nothing \| <CommaChar_ ByteConstExpr_ ByteListTail>

.. _DWordList:

     DWordList :=
       Nothing \| <DwordConstExpr_ DwordListTail_>

.. _DWordListTail:

     DWordListTail :=
       Nothing \| <CommaChar_ DwordConstExpr_ DwordListTail>

.. _ExtendedAccessAttribTerm:

     ExtendedAccessAttribTerm :=
       | ExtendedAccessAttribKeyword_ (
       |   AccessLength //ByteConst_
       | )

.. _FieldUnitList:

     FieldUnitList :=
       Nothing \| <FieldUnit_ FieldUnitListTail_>

.. _FieldUnitListTail:

     FieldUnitListTail :=
       Nothing \| <CommaChar_ FieldUnit_ FieldUnitListTail>

.. _FieldUnit:

     FieldUnit :=
       FieldUnitEntry \| OffsetTerm_ \| AccessAsTerm_ \| ConnectionTerm_

.. _FieldUnitEntry:

     FieldUnitEntry :=
       <Nothing \| NameSeg_> CommaChar_ Integer_

.. _PackageList:

     PackageList :=
       Nothing \| <PackageElement_ PackageListTail_>

.. _PackageListTail:

     PackageListTail :=
       Nothing \| <CommaChar_ PackageElement_ PackageListTail_>

.. _PackageElement:

     PackageElement :=
       DataObject_ \| NameString_

.. _ParameterTypePackage:

     ParameterTypePackage :=
       ObjectTypeKeyword_ \| {Nothing \| ParameterTypePackageList_}

.. _ParameterTypePackageList:

     ParameterTypePackageList :=
       ObjectTypeKeyword_ \| <ObjectTypeKeyword_ CommaChar_ ParameterTypePackageList>

.. _ParameterTypesPackage:

     ParameterTypesPackage :=
       ObjectTypeKeyword_ \| {Nothing \| ParameterTypesPackageList_}

.. _ParameterTypesPackageList:

     ParameterTypesPackageList :=
       ParameterTypePackage \| <ParameterTypePackage CommaChar ParameterTypesPackageList>

.. _TermList:

     TermList :=
       Nothing \| <Term_ SemiColonDelimiter_ TermList>

.. _Term:

     Term :=
       Object_ \| StatementOpcode_ \| ExpressionOpcode_ \| SymbolicExpression

.. _Object:

     Object :=
       CompilerDirective_ \| NamedObject_ \| NameSpaceModifier_


// Conditional Execution List Terms

.. _CaseTermList:

     CaseTermList :=
       Nothing \| CaseTerm_ \| DefaultTerm_ DefaultTermList_ \| CaseTerm_ CaseTermList

.. _DefaultTermList:

     DefaultTermList :=
       Nothing \| CaseTerm_ \| CaseTerm_ DefaultTermList

.. _IfElseTerm:

     IfElseTerm :=
       IfTerm_ ElseTerm_


.. _asl-data-and-constant-terms:

ASL Data and Constant Terms
###########################

// Numeric Value Terms

.. _LeadDigitChar:

     LeadDigitChar :=
       '1'-'9'

.. _HexDigitChar:

     HexDigitChar :=
       DigitChar \| 'A'-'F' \| 'a'-'f'

.. _OctalDigitChar:

     OctalDigitChar :=
       '0'-'7'

.. _NullChar:

     NullChar :=
       0x00


// Data Terms

.. _BufferData:

     BufferData :=
       BufferTypeOpcode_ \| BufferTerm_

.. _ComputationalData:

     ComputationalData :=
       BufferData_ \| IntegerData_ \| StringData_

.. _DataObject:

     DataObject :=
       BufferData_ \| PackageData_ \| IntegerData_ \| StringData_

.. _DataRefObject:

     DataRefObject :=
       DataObject_ \| ObjectReference_ \| DDBHandle_

.. _IntegerData:

     IntegerData :=
       IntegerTypeOpcode_ \| Integer \| ConstTerm_

.. _PackageData: 

     PackageData :=
       PackageTerm_

.. _StringData:

     StringData :=
       StringTypeOpcode_ \| :ref:`String <asl-string>`


// Integer Terms

.. _Integer:

     Integer :=
       DecimalConst_ \| OctalConst_ \| HexConst_

.. _DecimalConst:

     DecimalConst :=
       LeadDigitChar_ \| <DecimalConst DigitChar_>

.. _OctalConst:

     OctalConst :=
       '0' \| <OctalConst_ OctalDigitChar_>

.. _HexConst:

     HexConst :=
       <0x HexDigitChar_> \| <0X HexDigitChar_> \| <HexConst HexDigitChar_>

.. _ByteConst:

     ByteConst :=
       Integer => 0x00-0xFF

.. _WordConst:

     WordConst :=
       Integer => 0x0000-0xFFFF

.. _DWordConst:

     DWordConst :=
       Integer => 0x00000000-0xFFFFFFFF

.. _QWordConst:

     QWordConst :=
       Integer => 0x0000000000000000-0xFFFFFFFFFFFFFFFF

.. _ByteConstExpr:

     ByteConstExpr :=
       <IntegerTypeOpcode_ \| ConstExprTerm_ \| Integer> => ByteConst_

.. _WordConstExpr:

     WordConstExpr :=
       <IntegerTypeOpcode_ \| ConstExprTerm_ \| Integer> => WordConst_

.. _DWordConstExpr:

     DWordConstExpr :=
       <IntegerTypeOpcode_ \| ConstExprTerm_ \| Integer> => DWordConst_

.. _QWordConstExpr:

     QWordConstExpr :=
       <IntegerTypeOpcode_ \| ConstExprTerm_ \| Integer> => QWordConst_

.. _ConstTerm:

     ConstTerm :=
       ConstExprTerm_ \| Revision

.. _ConstExprTerm:

     ConstExprTerm :=
       Zero \| One \| Ones


// String Terms

.. _ASL-String:

     String :=
       '"' Utf8CharList_ '"'

.. _Utf8CharList:

     Utf8CharList :=
       Nothing \| <EscapeSequence_ Utf8CharList> \| <Utf8Char_ Utf8CharList>

.. _Utf8Char:

     Utf8Char :=
       0x01-0x21 \|
       0x23-0x5B \|
       0x5D-0x7F \|
       0xC2-0xDF 0x80-0xBF \|
       0xE0 0xA0-0xBF 0x80-0xBF \|
       0xE1-0xEC 0x80-0xBF 0x80-0xBF \|
       0xED 0x80-0x9F 0x80-0xBF \|
       0xEE-0xEF 0x80-0xBF 0x80-0xBF \|
       0xF0 0x90-0xBF 0x80-0xBF 0x80-0xBF \|
       0xF1-0xF3 0x80-0xBF 0x80-0xBF 0x80-0xBF

// Escape sequences

.. _EscapeSequence:

     EscapeSequence :=
       SimpleEscapeSequence_ \| OctalEscapeSequence_ \| HexEscapeSequence_

.. _HexEscapeSequence:

     HexEscapeSequence :=
       \\x HexDigitChar_ \|
       \\x HexDigitChar_ HexDigitChar_

.. _SimpleEscapeSequence:

     SimpleEscapeSequence :=
       \\' \| \\" \| \\a \| \\b \| \\f \| \\n \| \\r \| \\t \| \\v \| \\\\

.. _OctalEscapeSequence:

     OctalEscapeSequence :=
       \\ OctalDigitChar_ \| 
       \\ OctalDigitChar OctalDigitChar \|
       \\ OctalDigitChar OctalDigitChar OctalDigitChar


// Miscellaneous Data Type Terms

.. _DDBHandle:

   DDBHandle :=
     Integer

.. _ObjectReference:

   ObjectReference :=
     Integer

.. _Boolean:

     Boolean :=
       True \| False

.. _True:

     True :=
       Ones

.. _False:

     False :=
       Zero


// Symbolic Operator terms

.. _Operators:

     Operators :=
       '+' \| '-' \| '*' \| '/' \| '%' \| '&' \| '|' \| '^' \| '~' \| '<' \| '>' \| '!' \| '='

.. _CompoundOperators:

     CompoundOperators :=
       "<<" \| ">>" \| "++" \| "-" \| "==" \| "!=" \| "<=" \| ">=" \| "&&" \| "\|\|" \| "+=" \| 
       "-=" \| "\*=" \| "/=" \| "%=" \| "<<=" \| ">>=" \| "&=" \| "\|=" \| "^="


.. _asl-opcode-terms:

ASL Opcode Terms
####################

.. _CompilerDirective:

   CompilerDirective :=
     IncludeTerm_ \| ExternalTerm_
 
.. _NamedObject:

   NamedObject :=
     BankFieldTerm_ \| CreateBitFieldTerm_ \| CreateByteFieldTerm_ \| CreateDWordFieldTerm_ \|
     CreateFieldTerm_ \| CreateQWordFieldTerm_ \| CreateWordFieldTerm_ \| DataRegionTerm_ \|
     DeviceTerm_ \| EventTerm_ \| FieldTerm_ \| FunctionTerm_ \| IndexFieldTerm_ \| MethodTerm_ \|
     MutexTerm_ \| OpRegionTerm_ \| PowerResTerm_ \| ProcessorTerm_ \| ThermalZoneTerm_

.. _NameSpaceModifier:

     NameSpaceModifier := 
       AliasTerm_ \| NameTerm_ \| ScopeTerm_

.. _SymbolicExpressionTerm:

   SymbolicExpressionTerm :=
     ( TermArg_ ) \|
     AddSymbolicTerm_ \| AndSymbolicTerm_ \| DecSymbolicTerm_ \| DivideSymbolicTerm_ \| IncSymbolicTerm_ \|
     LAndSymbolicTerm_ \| LEqualSymbolicTerm_ \| LGreaterEqualSymbolicTerm_ \| LGreaterSymbolicTerm_ \|
     LLessEqualSymbolicTerm_ \| LLessSymbolicTerm_ \| LNotEqualSymbolicTerm_ \| LNotSymbolicTerm_ \|
     LOrSymbolicTerm_ \| ModSymbolicTerm_ \| MultiplySymbolicTerm_ \| NotSymbolicTerm_ \|
     OrSymbolicTerm_ \| ShiftLeftSymbolicTerm_ \| ShiftRightSymbolicTerm_ \| SubtractSymbolicTerm_ \| XorSymbolicTerm_

.. _SymbolicAssignmentTerm:

   SymbolicAssignmentTerm :=
     StoreSymbolicTerm_ \| AddCompoundTerm_ \| AndCompoundTerm_ \| DivideCompoundTerm_ \| ModCompoundTerm_ \| 
     MultiplyCompoundTerm_ \| OrCompoundTerm_ \| ShiftLeftCompoundTerm_ \| ShiftRightCompoundTerm_ \| 
     SubtractCompoundTerm_ \| XorCompoundTerm_

.. _StatementOpcode:

   StatementOpcode :=
	 BreakTerm_ \| BreakPointTerm_ \| ContinueTerm_ \| FatalTerm_ \| ForTerm_ \| IfElseTerm_ \| LoadTerm_ \| NoOpTerm_ \| 
	 NotifyTerm_ \| ReleaseTerm_ \| ResetTerm_ \| ReturnTerm_ \| SignalTerm_ \| SleepTerm_ \| StallTerm_ \| SwitchTerm_ \| 
	 UnloadTerm_ \| WhileTerm_

	 A statement opcode term does not return a value and can only be used standalone on a line of ASL code. 
	 Since these opcodes do not return a value, they cannot be used as a term in an expression.

.. _ExpressionOpcode:

   ExpressionOpcode :=
	 AcquireTerm_ \| AddTerm_ \| AndTerm_ \| ConcatTerm_ \| ConcatResTerm_ \| CondRefOfTerm_ \| CopyObjectTerm_ \| 
	 DecTerm_ \| DerefOfTerm_ \| DivideTerm_ \| FindSetLeftBitTerm_ \|  FindSetRightBitTerm_ \| FprintfTerm_ \| 
	 FromBCDTerm_ \| IncTerm_ \| IndexTerm_ \| LAndTerm_ \| LEqualTerm_ \| LGreaterTerm_ \| LGreaterEqualTerm_ \| 
	 LLessTerm_ \| LLessEqualTerm_ \| LNotTerm_ \| LNotEqualTerm_ \| LoadTableTerm_ \| LOrTerm_ \| MatchTerm_ \| 
	 MidTerm_ \| ModTerm_ \| MultiplyTerm_ \| NAndTerm_ \| NOrTerm_ \| NotTerm_ \| ObjectTypeTerm_ \| OrTerm_ \| 
	 PrintfTerm_ \| RefOfTerm_ \| ShiftLeftTerm_ \| ShiftRightTerm_ \| SizeOfTerm_ \| StoreTerm_ \| SubtractTerm_ \| 
	 TimerTerm_ \| ToBCDTerm_ \| ToBufferTerm_ \| ToDecimalStringTerm_ \| ToHexStringTerm_ \| ToIntegerTerm_ \| 
	 ToStringTerm_ \| WaitTerm_ \| XorTerm_ \| MethodInvocationTerm_ \| SymbolicExpressionTerm_ \| SymbolicAssignmentTerm_

	 An expression opcode returns a value and can be used in an expression.

.. _IntegerTypeOpcode:

   IntegerTypeOpcode :=
	 AddTerm_ \| AndTerm_ \| DecTerm_ \| DerefOfTerm_ \| DivideTerm_ \| EISAIDTerm_ \| FindSetLeftBitTerm_ \| 
	 FindSetRightBitTerm_ \| FromBCDTerm_ \| IncTerm_ \| LAndTerm_ \| LEqualTerm_ \| LGreaterTerm_ \| 
	 LGreaterEqualTerm_ \| LLessTerm_ \| LLessEqualTerm_ \| LNotTerm_ \| LNotEqualTerm_ \| LOrTerm_ \| MatchTerm_ \| 
	 ModTerm_ \| MultiplyTerm_ \| NAndTerm_ \| NOrTerm_ \| NotTerm_ \| OrTerm_ \| ShiftLeftTerm_ \| ShiftRightTerm_ \| 
	 SubtractTerm_ \| ToBCDTerm_ \| ToIntegerTerm_ \| XorTerm_ \| SymbolicExpressionTerm_

	 Integer opcodes are a subset of expression opcodes that return an Integer value and can be used in an expression 
	 that evaluates to a constant. These opcodes may be evaluated at ASL compile-time. To ensure that these opcodes 
	 will evaluate to a constant, the following rules apply: The term cannot have a destination (target) operand, and 
	 must have either an IntegerTypeOpcode, StringTypeOpcode, BufferTypeOpcode, ConstExprTerm, Integer, BufferTerm, 
	 Package, or String for all arguments.

.. _StringTypeOpcode:

   StringTypeOpcode :=
	 ConcatTerm_ \| DerefOfTerm_ \| FprintfTerm_ \| MidTerm_ \| PrintfTerm_ \| ToDecimalStringTerm_ \| ToHexStringTerm_ \| 
	 ToStringTerm_

	 String type opcodes are a subset of expression opcodes that return a String value and can be used in an expression 
	 that evaluates to a constant. These opcodes may be evaluated at ASL compile-time. To ensure that these opcodes 
	 will evaluate to a constant, the following rules apply: The term cannot have a destination (target) operand, and 
	 must have either an IntegerTypeOpcode, StringTypeOpcode, BufferTypeOpcode, ConstExprTerm, Integer, BufferTerm, 
	 Package, or String for all arguments.

.. _BufferTypeOpcode:

   BufferTypeOpcode :=
	 ConcatTerm_ \| ConcatResTerm_ \| DerefOfTerm_ \| MidTerm_ \| ResourceTemplateTerm \| ToBufferTerm_ \| ToPLDTerm_ \| 
	 ToUUIDTerm_ \| UnicodeTerm_

	 Buffer type opcodes are a subset of expression opcodes that return a Buffer value and can be used in an expression 
	 that evaluates to a constant. These opcodes may be evaluated at ASL compile-time. To ensure that these opcodes will 
	 evaluate to a constant, the following rules apply: The term cannot have a destination (target) operand, and must 
	 have either an IntegerTypeOpcode, StringTypeOpcode, BufferTypeOpcode, ConstExprTerm, Integer, BufferTerm, Package, 
	 or String for all arguments.

.. _ReferenceTypeOpcode:

   ReferenceTypeOpcode :=
	 RefOfTerm_ \| DerefOfTerm_ \| IndexTerm_ \| IndexSymbolicTerm_ \| UserTermObj

	 Reference type opcodes are a subset of expression opcodes that return a Reference value and can be used 
	 in an expression. They cannot be evaluated at compile time. Reference type also includes the UserTerm, 
	 which is a control method invocation.


.. _asl-primary-terminal-terms:

ASL Primary (Terminal) Terms
##############################

.. _AccessAsTerm:

   AccessAsTerm :=
     | AccessAs (
     |   AccessType,       // AccessTypeKeyword_
     |   AccessAttribute   // Nothing \| ByteConstExpr_ \| AccessAttribKeyword_ \| ExtendedAccessAttribTerm_
     | )

.. _AcquireTerm:

   AcquireTerm :=
     | Acquire (
     |   SyncObject,       // SuperName_ => Mutex
     |   TimeoutValue      // WordConstExpr_
     | ) => Boolean_        // True means the operation timed out and the Mutex was not acquired

.. _AddCompoundTerm:

   AddCompoundTerm :=
     Addend1-Result      // TermArg_ => Integer => Target_
     +=
     Addend2             // TermArg_ => Integer
     => Integer

.. _AddSymbolicTerm:

   AddSymbolicTerm :=
     Addend1             // TermArg => Integer
     +
     Addend2             // TermArg => Integer
     => Integer

.. _AddTerm:

   AddTerm :=
     | Add (
     |   Addend1,          // TermArg => Integer
     |   Addend2,          // TermArg => Integer
     |   Result            // Target
     | ) => Integer

.. _AliasTerm:

   AliasTerm :=
     | Alias (
     |   SourceObject,     // NameString
     |   AliasObject       // NameString
     | )

.. _AndCompoundTerm:

   AndCompoundTerm :=
     | Source1-Result      // TermArg => Integer => Target
     | &=
     | Source2             // TermArg => Integer
     | => Integer

.. _AndSymbolicTerm:

   AndSymbolicTerm :=
     | Source1             // TermArg => Integer
     | &
     | Source2             // TermArg => Integer
     | => Integer

.. _AndTerm:

   AndTerm :=
     | And (
     |   Source1,          // TermArg => Integer
     |   Source2,          // TermArg => Integer
     |   Result            // Target
     | ) => Integer

.. _ArgTerm:

   ArgTerm :=
     Arg0 \| Arg1 \| Arg2 \| Arg3 \| Arg4 \| Arg5 \| Arg6

.. _BankFieldTerm:

   BankFieldTerm :=
     | BankField (
     |   RegionName,       // NameString => OperationRegion
     |   BankName,         // NameString => FieldUnit
     |   BankValue,        // TermArg => Integer
     |   AccessType,       // AccessTypeKeyword
     |   LockRule,         // LockRuleKeyword
     |   UpdateRule        // UpdateRuleKeyword
     | ) {FieldUnitList_}

.. _BreakPointTerm:

   BreakPointTerm :=
     BreakPoint

.. _BreakTerm:

   BreakTerm :=
     Break
 
.. _BufferTerm:

   BufferTerm :=
     | Buffer (
     |   BuffSize            // Nothing \| TermArg => Integer
     | ) {StringData_ \| ByteList_} => Buffer

.. _CaseTerm:

   CaseTerm :=
     | Case (
     |   Value              // DataObject
     | ) {TermList_}

.. _ConcatResTerm:

   ConcatResTerm :=
     | ConcatenateResTemplate (
     |   Source1,           // TermArg => Buffer
     |   Source2,           // TermArg => Buffer
     |   Result             // Target_
     | ) => Buffer

.. _ConcatTerm:

   ConcatTerm :=
     | Concatenate (
     |   Source1, // TermArg => SuperName_
     |   Source2, // TermArg => SuperName_
     |   Result // Target_
     | ) => Buffer \| :ref:`String <asl-string>`

.. _ConnectionTerm:

   ConnectionTerm :=
     | Connection (
     |   ConnectionResource  // NameString_ \| ResourceMacroTerm_
     | )

.. _CondRefOfTerm:

   CondRefOfTerm :=
     | CondRefOf (
     |   Source              // NameString_ \| ArgTerm_ \| LocalTerm_ \| DerefOfTerm_
     |   Destination         // Target_
     | ) => Boolean

.. _ContinueTerm:

   ContinueTerm :=
     Continue

.. _CopyObjectTerm:

   CopyObjectTerm :=
     | CopyObject (
     |   Source,             // TermArg_ => DataRefObject_
     |   Result,             // NameString_ \| LocalTerm_ \| ArgTerm_
     | ) => DataRefObject

.. _CreateBitFieldTerm:

   CreateBitFieldTerm :=
     | CreateBitField (
     |   SourceBuffer,       // TermArg_ => Buffer
     |   BitIndex,           // TermArg_ => Integer
     |   BitFieldName        // NameString_
     | )

.. _CreateByteFieldTerm:

   CreateByteFieldTerm :=
     | CreateByteField (
     |   SourceBuffer,       // TermArg_ => Buffer
     |   ByteIndex,          // TermArg_ => Integer
     |   ByteFieldName       // NameString_
     | )

.. _CreateDWordFieldTerm:

   CreateDWordFieldTerm :=
     | CreateDWordField (
     |   SourceBuffer,       // TermArg_ => Buffer
     |   ByteIndex,          // TermArg_ => Integer
     |   DWordFieldName      // NameString_
     | )

.. _CreateFieldTerm:

   CreateFieldTerm :=
     | CreateField (
     |   SourceBuffer,       // TermArg_ => Buffer
     |   BitIndex,           // TermArg => Integer
     |   NumBits,            // TermArg => Integer
     |   FieldName           // NameString_
     | )

.. _CreateQWordFieldTerm:

   CreateQWordFieldTerm :=
     | CreateQWordField (
     |   SourceBuffer,       // TermArg_ => Buffer
     |   ByteIndex,          // TermArg => Integer
     |   QWordFieldName      // NameString_
     | )

.. _CreateWordFieldTerm:

   CreateWordFieldTerm :=
     | CreateWordField (
     |   SourceBuffer,       // TermArg_ => Buffer
     |   ByteIndex,          // TermArg => Integer
     |   WordFieldName       // NameString_
     | )

.. _DataRegionTerm:

   DataRegionTerm :=
     | DataTableRegion (
     |   RegionName,         // NameString_
     |   SignatureString,    // TermArg_ => :ref:`String <asl-string>`
     |   OemIDString,        // TermArg => String
     |   OemTableIDString    // TermArg => String
     | )

.. _DebugTerm:

   DebugTerm :=
     Debug

.. _DecSymbolicTerm:

   DecSymbolicTerm :=
     | Minuend               // SuperName_ => Integer
     | --
     | => Integer

.. _DecTerm:

   DecTerm :=
     | Decrement (
     |   Minuend             // SuperName_
     | ) => Integer

.. _DefaultTerm: 

   DefaultTerm :=
     Default {TermList_}

.. _DefinitionBlockTerm:

   DefinitionBlockTerm :=
   |  DefinitionBlock (
   |    AMLFileName,        // :ref:`String <asl-string>`
   |    TableSignature,     // String
   |    ComplianceRevision, // ByteConst_
   |    OEMID,              // String
   |    TableID,            // String
   |    OEMRevision         // DWordConst_
   |  ) {TermList}

.. _DerefOfTerm:

   DerefOfTerm :=
   |  DerefOf (
   |    Source              // NameString_ \| ArgTerm_ \| LocalTerm_ \| RefOfTerm_ \| CondRefOfTerm_
   |                        // IndexTerm_ \| MethodInvocationTerm_
   |  ) => DataRefObject

.. _DeviceTerm:

   DeviceTerm :=
   |  Device (
   |    DeviceName          // NameString_
   |  ) {TermList}

.. _DivideCompoundTerm:

   DivideCompoundTerm :=
   |  Dividend-Result       // TermArg_ => Integer => Target_
   |  /=
   |  Divisor               // TermArg => Integer
   |  => Integer

.. _DivideSymbolicTerm:

   DivideSymbolicTerm :=
     | Dividend              // TermArg_ => Integer
     | /
     | Divisor               // TermArg => Integer
     | => Integer

.. _DivideTerm:

   DivideTerm :=
     | Divide (
     |   Dividend,           // TermArg_ => Integer
     |   Divisor,            // TermArg => Integer
     |   Remainder,          // Target
     |   Result              // Target
     | ) => Integer          // Returns Result

.. _EISAIDTerm:

   EISAIDTerm :=
     | EISAID (
     |   EisaIdString        // StringData_
     | ) => DWordConst

.. _ElseIfTerm:

   ElseIfTerm :=
     | ElseIf (
     |   Predicate           // TermArg_ => Integer
     | ) {TermList} ElseTerm

.. _ElseTerm:

   ElseTerm :=
     Else {TermList_} \| ElseIfTerm_ \| Nothing

.. _EventTerm:

   EventTerm :=
     | Event (
     |   EventName           // NameString_
     | )

.. _ExternalTerm:

   ExternalTerm :=
     | External (
     |   ObjName,            // NameString_
     |   ObjType,            // Nothing \| ObjectTypeKeyword_
     |   ResultType,         // Nothing \| ParameterTypePackage_
     |   ParameterTypes      // Nothing \| ParameterTypesPackage_
     | )

.. _FatalTerm:

   FatalTerm :=
     | Fatal (
     |   Type,               // ByteConstExpr_
     |   Code,               // DWordConstExpr_
     |   Arg                 // TermArg_ => Integer
     | )

.. _FieldTerm:

   FieldTerm :=
     | Field (
     |   RegionName,         // NameString_ => OperationRegion
     |   AccessType,         // AccessTypeKeyword_
     |   LockRule,           // LockRuleKeyword_
     |   UpdateRule          // UpdateRuleKeyword_
     | ) {FieldUnitList}

.. _FindSetLeftBitTerm:

   FindSetLeftBitTerm :=
     | FindSetLeftBit (
     |   Source,             // TermArg_ => Integer
     |   Result              // Target_
     | ) => Integer

.. _FindSetRightBitTerm:

   FindSetRightBitTerm :=
     | FindSetRightBit (
     |   Source,             // TermArg_ => Integer
     |   Result              // Target_
     | ) => Integer

.. _ForTerm:

   ForTerm :=
     | For (
     |   Initialize,         // Nothing \| TermArg_ => ComputationalData_
     |   Predicate,          // Nothing \| TermArg => ComputationalData
     |   Update              // Nothing \| TermArg => ComputationalData
     | ) {TermList}

.. _FprintfTerm:

   FprintfTerm :=
     | Fprintf (
     |   TermArg_,
     |   :ref:`String <asl-string>`,
     |   PrintfArgList_
     | ) => String

.. _FromBCDTerm:

   FromBCDTerm :=
     | FromBCD (
     |   BCDValue,           // TermArg_ => Integer
     |   Result              // Target_
     | ) => Integer

.. _FunctionTerm:

   FunctionTerm :=
     | Function (
     |   FunctionName,       // NameString_
     |   ReturnType,         // Nothing \| ParameterTypePackage_
     |   ParameterTypes      // Nothing \| ParameterTypesPackage_
     | ) {TermList_}

.. _IfTerm:

   IfTerm :=
     | If (
     |   Predicate           // TermArg_ => Integer
     | ) {TermList_}

.. _IncludeTerm:

   IncludeTerm :=
     | Include (
     |   FilePathName        // StringData_
     | )

.. _IncSymbolicTerm:

   IncSymbolicTerm :=
     | Addend                // SuperName_ => Integer
     | ++
     | => Integer

.. _IncTerm:

   IncTerm :=
     | Increment (
     |   Addend // SuperName_
     | ) => Integer

.. _IndexFieldTerm:

   IndexFieldTerm :=
     | IndexField (
     |   IndexName,          // NameString_ => FieldUnit_
     |   DataName,           // NameString => FieldUnit
     |   AccessType,         // AccessTypeKeyword_
     |   LockRule,           // LockRuleKeyword_
     |   UpdateRule          // UpdateRuleKeyword_
     | ) {FieldUnitList}

.. _IndexSymbolicTerm:

   IndexSymbolicTerm :=
     | Source                // TermArg_ => <string \| buffer \| packageterm_>
     | [*Index*]             // TermArg => Integer
     | => ObjectReference

.. _IndexTerm:

   IndexTerm :=
     | Index (
     |   Source,             // TermArg_ => <string \| buffer \| packageterm_>
     |   Index,              // TermArg => Integer
     |   Destination         // Target_
     | ) => ObjectReference

.. _LAndSymbolicTerm:

   LAndSymbolicTerm :=
     | Source1               // TermArg_ => Integer
     | &&
     | Source2               // TermArg => Integer
     | => Boolean

.. _LAndTerm:

   LAndTerm :=
     | LAnd (
     |   Source1,            // TermArg_ => Integer
     |   Source2             // TermArg => Integer
     | ) => Boolean

.. _LEqualSymbolicTerm:

   LEqualSymbolicTerm :=
     | Source1               // TermArg_ => ComputationalData_
     | ==
     | Source2               // TermArg => ComputationalData
     | => Boolean

.. _LEqualTerm:

   LEqualTerm :=
     | LEqual (
     |   Source1,            // TermArg_ => ComputationalData_
     |   Source2             // TermArg => ComputationalData
     | ) => Boolean

.. _LGreaterEqualSymbolicTerm:

   LGreaterEqualSymbolicTerm :=
     | Source1               // TermArg_ => ComputationalData_
     | >=
     | Source2               // TermArg => ComputationalData
     | => Boolean

.. _LGreaterEqualTerm:

   LGreaterEqualTerm :=
     | LGreaterEqual (
     |   Source1,            // TermArg_ => ComputationalData_
     |   Source2             // TermArg => ComputationalData
     | ) => Boolean

.. _LGreaterSymbolicTerm:

   LGreaterSymbolicTerm :=
     | Source1               // TermArg_ => ComputationalData_
     | >
     | Source2               // TermArg => ComputationalData
     | => Boolean

.. _LGreaterTerm:

   LGreaterTerm :=
     | LGreater (
     |   Source1,            // TermArg_ => ComputationalData_
     |   Source2             // TermArg => ComputationalData
     | ) => Boolean

.. _LLessEqualSymbolicTerm:

   LLessEqualSymbolicTerm :=
     | Source1               // TermArg_ => ComputationalData_
     | <=
     | Source2               // TermArg => ComputationalData
     | => Boolean

.. _LLessEqualTerm:

   LLessEqualTerm :=
     | LLessEqual (
     |   Source1,            // TermArg_ => ComputationalData_
     |   Source2             // TermArg => ComputationalData
     | ) => Boolean

.. _LLessSymbolicTerm:

   LLessSymbolicTerm :=
     | Source1               // TermArg_ => ComputationalData_
     | <
     | Source2               // TermArg => ComputationalData
     | => Boolean

.. _LLessTerm:

   LLessTerm :=
     | LLess (
     |   Source1,            // TermArg_ => ComputationalData_
     |   Source2             // TermArg => ComputationalData
     | ) => Boolean

.. _LNotEqualTerm:

   LNotEqualTerm :=
     | LNotEqual (
     |   Source1,            // TermArg_ => ComputationalData_
     |   Source2             // TermArg => ComputationalData
     | ) => Boolean

.. _LNotEqualSymbolicTerm:

   LNotEqualSymbolicTerm :=
     | Source1               // TermArg_ => ComputationalData_
     | !=
     | Source2               // TermArg => ComputationalData
     | => Boolean

.. _LNotSymbolicTerm:

   LNotSymbolicTerm :=
     | !
     | Source                // TermArg_ => Integer
     | => Boolean

.. _LNotTerm:

   LNotTerm :=
     | LNot (
     |   Source,             // TermArg_ => Integer
     | ) => Boolean

.. _LOrSymbolicTerm:

   LOrSymbolicTerm :=
     | Source1               // TermArg_ => Integer
     | ||
     | Source2               // TermArg => Integer
     | => Boolean

.. _LoadTableTerm:

   LoadTableTerm :=
     | LoadTable (
     |   SignatureString,      // TermArg_ => :ref:`String <asl-string>`
     |   OemIDString,          // TermArg => String
     |   OemTableIDString,     // TermArg => String
     |   RootPathString,       // Nothing \| TermArg => String
     |   ParameterPathString,  // Nothing \| TermArg => String
     |   ParameterData         // Nothing \| TermArg => DataRefObject_
     | ) => DDBHandle

.. _LoadTerm:

   LoadTerm :=
     | Load (
     |   Object,               // NameString_
     |   DDBHandle             // SuperName_
     | )

.. _LocalTerm:

   LocalTerm :=
     Local0 \| Local1 \| Local2 \| Local3 \| Local4 \| Local5 \| Local6 \| Local7

.. _LOrTerm:

   LOrTerm :=
     | LOr (
     |   Source1,              // TermArg_ => Integer
     |   Source2               // TermArg => Integer
     | ) => Boolean

.. _MatchTerm:

   MatchTerm :=
     | Match (
     |   SearchPackage,        // TermArg_ => Package
     |   Op1,                  // MatchOpKeyword_
     |   MatchObject1,         // TermArg => ComputationalData_
     |   Op2,                  // MatchOpKeyword_
     |   MatchObject2,         // TermArg => ComputationalData
     |   StartIndex            // TermArg => Integer
     | ) => <ones \| integer>

.. _MethodTerm:

   MethodTerm :=
     | Method (
     |   MethodName,           // NameString_
     |   NumArgs,              // Nothing \| ByteConstExpr_
     |   SerializeRule,        // Nothing \| SerializeRuleKeyword_
     |   SyncLevel,            // Nothing \| ByteConstExpr_
     |   ReturnType,           // Nothing \| ParameterTypePackage_
     |  ParameterTypes         // Nothing \| ParameterTypesPackage_
     | ) {TermList}

.. _MidTerm:

   MidTerm :=
     | Mid (
     |   Source,               // TermArg_ => <buffer \| :ref:`String <asl-string>`>
     |   Index,                // TermArg => Integer
     |   Length,               // TermArg => Integer
     |   Result                // Target_
     | ) => <buffer \| string>

.. _ModCompoundTerm:
 
   ModCompoundTerm :=
     | Dividend-Result         // TermArg_ => Integer => Target_
     | %=
     | Divisor                 // TermArg => Integer
     | => Integer

.. _ModSymbolicTerm:

   ModSymbolicTerm :=
     | Dividend                // TermArg_ => Integer
     | %
     | Divisor                 // TermArg => Integer
     | => Integer

.. _ModTerm:

   ModTerm :=
     | Mod (
     |   Dividend,             // TermArg_ => Integer
     |   Divisor,              // TermArg => Integer
     |   Result                // Target_
     | ) => Integer            // Returns Result

.. _MultiplyCompoundTerm:

   MultiplyCompoundTerm :=
     | Multiplicand-Result     // TermArg_ => Integer => Target_
     | \*=
     | Multiplier              // TermArg => Integer
     | => Integer

.. _MultiplySymbolicTerm:

   MultiplySymbolicTerm :=
     | Multiplicand            // TermArg_ => Integer
     | \*
     | Multiplier              // TermArg => Integer
     | => Integer

.. _MultiplyTerm:

   MultiplyTerm :=
     | Multiply (
     |   Multiplicand,         // TermArg_ => Integer
     |   Multiplier,           // TermArg => Integer
     |   Result                // Target_
     | ) => Integer

.. _MutexTerm:

   MutexTerm :=
     | Mutex (
     |   MutexName,            // NameString_
     |   SyncLevel             // ByteConstExpr_
     | )

.. _NameTerm:

   NameTerm :=
     | Name (
     |   ObjectName,           // NameString_
     |   Object                // DataObject_
     | )

.. _NAndTerm:

   NAndTerm :=
     | NAnd (
     |   Source1,              // TermArg_ => Integer
     |   Source2,              // TermArg => Integer
     |   Result                // Target_
     | ) => Integer

.. _NoOpTerm:

   NoOpTerm :=
     NoOp

.. _NOrTerm:

   NOrTerm :=
     | NOr (
     |   Source1,              // TermArg_ => Integer
     |   Source2,              // TermArg => Integer
     |   Result                // Target_
     | ) => Integer

.. _NotifyTerm:

   NotifyTerm :=
     | Notify (
     |   Object,               // SuperName_ => <thermalzone \| processor \| device>
     |   NotificationValue     // TermArg_ => Integer
     | )

.. _NotSymbolicTerm:

   NotSymbolicTerm :=
     | ~
     | Source                  // TermArg_ => Integer
     | => Integer

.. _NotTerm:

   NotTerm :=
     | Not (
     |   Source,               // TermArg_ => Integer
     |   Result                // Target_
     | ) => Integer

.. _ObjectTypeTerm:

   ObjectTypeTerm :=
     | ObjectType (
     |   Object                // NameString_ \| ArgTerm_ \| LocalTerm_ \| DebugTerm_ \|
     |                         // RefOfTerm_ \| DerefOfTerm_ \| IndexTerm_
     | ) => Integer

.. _OffsetTerm:

   OffsetTerm :=
     | Offset (
     |   ByteOffset // IntegerData
     | )

.. _OpRegionTerm:

   OpRegionTerm :=
     | OperationRegion (
     |   RegionName,           // NameString_
     |   RegionSpace,          // RegionSpaceKeyword_
     |   Offset,               // TermArg_ => Integer
     |   Length                // TermArg => Integer
     | )

.. _OrCompoundTerm:

   OrCompoundTerm :=
     | Source1-Result          // TermArg_ => Integer => Target_
     | \|=
     | Source2                 // TermArg => Integer
     | => Integer

.. _OrSymbolicTerm:

   OrSymbolicTerm :=
     | Source1                 // TermArg_ => Integer
     | \|
     | Source2                 // TermArg => Integer
     | => Integer

.. _OrTerm:

   OrTerm :=
     | Or (
     |   Source1,              // TermArg_ => Integer
     |   Source2,              // TermArg => Integer
     |   Result                // Target_
     | ) => Integer

.. _PackageTerm:

   PackageTerm :=
     | Package (
     |   NumElements           // Nothing \| ByteConstExpr_ \| TermArg_ => Integer
     | ) {PackageList} => Package

.. _PLDKeyword:

   PLDKeyword :=
     PLD_Revision \| PLD_IgnoreColor \| PLD_Red \| PLD_Green \| PLD_Blue \|
     PLD_Width \| PLD_Height \| PLD_UserVisible \| PLD_Dock \| PLD_Lid \| PLD_Panel \|
     PLD_VerticalPosition \| PLD_HorizontalPosition \| PLD_Shape \|
     PLD_GroupOrientation \| PLD_GroupToken \| PLD_GroupPosition \| PLD_Bay
     PLD_Ejectable \| PLD_EjectRequired \| PLD_CabinetNumber

.. _PLDKeywordList:

   PLDKeywordList :=
     PLDKeyword = StringDataPLD_Revision \| PLDKeyword = IntegerDataPLD_Revision \|
     PLDKeyword = StringDataPLD_Revision, PLDKeywordListPLD_Revision, PLDKeyword = IntegerDataPLD_Revision, PLDKeywordListPLD_Revision

.. _PowerResTerm:

   PowerResTerm :=
     | PowerResource (
     |   ResourceName,         // NameString_
     |   SystemLevel,          // ByteConstExpr_
     |   ResourceOrder         // WordConstExpr_
     | ) {TermList}

.. _PrintfArgList:

   PrintfArgList :=
     TermArg_ \| TermArg_ , PrintfArgList_

.. _PrintfTerm:

   PrintfTerm :=
     | Printf (
     |   String,
     |   PrintfArgList
     | ) => String

.. _ProcessorTerm:

   ProcessorTerm :=
     | Processor (
     |   ProcessorName,        // NameString_
     |   ProcessorID,          // ByteConstExpr_
     |   PBlockAddress,        // DWordConstExpr_ \| Nothing (=0)
     |   PblockLength          // ByteConstExpr_ \| Nothing (=0)
     | ) {TermList}

.. _RawDataBufferTerm:

   RawDataBufferTerm :=
     | RawDataBuffer (
     |   BuffSize              // Nothing \| WordConst_
     | ) { ByteList} => RawDataBuffer

.. _RefOfTerm:

   RefOfTerm :=
     | RefOf (
     |   Source                // NameString_ \| ArgTerm_ \| LocalTerm_ \| DerefOfTerm_
     | ) => ObjectReference

.. _ReleaseTerm:

   ReleaseTerm :=
     | Release (
     |   SyncObject            // SuperName_
     | )

.. _ResetTerm:

   ResetTerm :=
     | Reset (
     |   SyncObject            // SuperName_
     | )

.. _ReturnTerm:

   ReturnTerm :=
     | Return (
     |   Arg                   // Nothing \| TermArg_ => DataRefObject_
     | )

.. _ScopeTerm:

   ScopeTerm :=
     | Scope (
     |   Location              // NameString_
     | ) {TermList_}

.. _ShiftLeftCompoundTerm:

   ShiftLeftCompoundTerm :=
     | Source-Result           // TermArg_ => Integer => Target_
     | <<=
     | ShiftCount              // TermArg => Integer
     | => Integer

.. _ShiftLeftSymbolicTerm:

   ShiftLeftSymbolicTerm :=
     | Source                  // TermArg_ => Integer
     | <<
     | ShiftCount              // TermArg => Integer
     | => Integer

.. _ShiftLeftTerm:

   ShiftLeftTerm :=
     | ShiftLeft (
     |   Source,               // TermArg_ => Integer
     |   ShiftCount,           // TermArg => Integer
     |   Result                // Target_
     | ) => Integer

.. _ShiftRightCompoundTerm:

   ShiftRightCompoundTerm :=
     | Source-Result           // TermArg_ => Integer => Target_
     | >>=
     | ShiftCount              // TermArg => Integer
     | => Integer

.. _ShiftRightSymbolicTerm:

   ShiftRightSymbolicTerm :=
     | Source                  // TermArg_ => Integer
     | >>
     | ShiftCount              // TermArg => Integer
     | => Integer

.. _ShiftRightTerm:

   ShiftRightTerm :=
     | ShiftRight (
     |   Source,               // TermArg_ => Integer
     |   ShiftCount,           // TermArg => Integer
     |   Result                // Target_
     | ) => Integer

.. _SignalTerm:

   SignalTerm :=
     | Signal (
     |   SyncObject            // SuperName_
     | )

.. _SizeOfTerm:

   SizeOfTerm :=
     | SizeOf (
     |   DataObject            // SuperName_ => <string \| buffer \| package>
     | ) => Integer

.. _SleepTerm:

   SleepTerm :=
     | Sleep (
     |   MilliSeconds          // TermArg_ => Integer
     | )

.. _StallTerm:

   StallTerm :=
     | Stall (
     |   MicroSeconds          // TermArg_ => Integer
     | )

.. _StoreSymbolicTerm:

   StoreSymbolicTerm :=
     | Destination             // SuperName_
     | =
     | Source                  // TermArg_ => DataRefObject_
     | => DataRefObject_

.. _StoreTerm:

   StoreTerm :=
     | Store (
     |   Source,               // TermArg_ => DataRefObject_
     |   Destination           // SuperName_
     | ) => DataRefObject_

.. _SubtractCompoundTerm:

   SubtractCompoundTerm :=
     | Minuend-Result          // TermArg_ => Integer => Target_
     | -=
     | Subtrahend              // TermArg => Integer
     | => Integer

.. _SubtractSymbolicTerm:

   SubtractSymbolicTerm :=
     | Minuend                 // TermArg_ => Integer
     | Subtrahend              // TermArg => Integer
     | => Integer

.. _SubtractTerm:

   SubtractTerm :=
     | Subtract (
     |   Minuend,              // TermArg_ => Integer
     |   Subtrahend,           // TermArg => Integer
     |   Result                // Target_
     | ) => Integer

.. _SwitchTerm:

   SwitchTerm :=
     | Switch (
     |   Predicate // TermArg_ => ComputationalData_
     | ) {CaseTermList_}

.. _ThermalZoneTerm:

   ThermalZoneTerm :=
     | ThermalZone (
     |   ThermalZoneName       // NameString_
     | ) {TermList_}

.. _TimerTerm:

   TimerTerm :=
     Timer => Integer

.. _ToBCDTerm:

   ToBCDTerm :=
     | ToBCD (
     |   Value,                // TermArg_ => Integer
     |   Result                // Target_
     | ) => Integer

.. _ToBufferTerm:

   ToBufferTerm :=
     | ToBuffer (
     |   Data,                 // TermArg_ => ComputationalData_
     |   Result                // Target_
     | ) => ComputationalData_

.. _ToDecimalStringTerm:

   ToDecimalStringTerm :=
     | ToDecimalString (
     |   Data,                 // TermArg_ => ComputationalData_
     |   Result                // Target_
     | ) => :ref:`String <asl-string>`

.. _ToHexStringTerm:

   ToHexStringTerm :=
     | ToHexString (
     |   Data,                 // TermArg_ => ComputationalData_
     |   Result                // Target_
     | ) => :ref:`String <asl-string>`

.. _ToIntegerTerm:

   ToIntegerTerm :=
     | ToInteger (
     |   Data,                 // TermArg_ => ComputationalData_
     |   Result                // Target_
     | ) => Integer

.. _ToPLDTerm:

   ToPLDTerm :=
     | ToPLD (
     |   PLDKeywordList
     | ) => Buffer

.. _ToStringTerm:

   ToStringTerm :=
     | ToString (
     |   Source,               // TermArg_ => Buffer
     |   Length,               // Nothing \| TermArg => Integer
     |   Result                // Target_
     | ) => :ref:`String <asl-string>`

.. _ToUUIDTerm:

   ToUUIDTerm :=
     | ToUUID (
     |   :ref:`String <ASL-String>`       // StringData_
     | ) => Buffer

.. _UnicodeTerm:

   UnicodeTerm :=
     | Unicode (
     |   :ref:`String <ASL-String>`       // StringData_
     | ) => Buffer

.. _UnloadTerm:

   UnloadTerm :=
     | Unload (
     |   DDBHandle             // SuperName_
     | )

.. _WaitTerm:

   WaitTerm :=
     | Wait (
     |   SyncObject,           // SuperName_ => Event
     |   TimeoutValue          // TermArg_ => Integer
     | ) => Boolean            // True means timed-out

.. _WhileTerm:

   WhileTerm :=
     | While (
     |   Predicate             // TermArg_ => Integer
     | ) {TermList}

.. _XorCompoundTerm:

   XorCompoundTerm :=
     | Source1-Result          // TermArg_ => Integer => Target_
     | ^=
     | Source2                 // TermArg => Integer
     | => Integer

.. _XorSymbolicTerm:

   XorSymbolicTerm :=
     | Source1                 // TermArg_ => Integer
     | ^
     | Source2                 // TermArg => Integer
     | => Integer

.. _XOrTerm:

   XOrTerm :=
     | XOr (
     |   Source1,              // TermArg_ => Integer
     |   Source2,              // TermArg_ => Integer
     |   Result                // Target_
     | ) => Integer


.. _asl-parameter-keyword-terms:

ASL Parameter Keyword Terms
#############################

.. _AccessAttribKeyword:

   AccessAttribKeyword :=
     AttribQuick \| AttribSendReceive \| AttribByte \| AttribBytes (n) \| AttribRawBytes (n) \|
     AttribRawProcessBytes (n) \| AttribWord \| AttribBlock \|AttribProcessCall \|
     AttribBlockProcessCall // Note: Used for SMBus and GenericSerialBus BufferAcc only \|

.. _AccessTypeKeyword:

   AccessTypeKeyword :=
     AnyAcc \| ByteAcc \| WordAcc \| DWordAcc \| QWordAcc \| BufferAcc

.. _AddressKeyword:

   AddressKeyword :=
     AddressRangeMemory \| AddressRangeReserved \| AddressRangeNVS \| AddressRangeACPI

.. _AddressSpaceKeyword:

   AddressSpaceKeyword :=
     RegionSpaceKeyword_ \| FFixedHW

.. _AddressingModeKeyword:

   AddressingModeKeyword :=
     AddressingMode7Bit \| AddressingMode10Bit

.. _ByteLengthKeyword:

   ByteLengthKeyword :=
     DataBitsFive \| DataBitsSix \| DataBitsSeven \| DataBitsEight \| DataBitsNine

.. _BusMasterKeyword:

   BusMasterKeyword :=
     BusMaster \| NotBusMaster

.. _ClockPhaseKeyword:

   ClockPhaseKeyword :=
     ClockPhaseFirst \| ClockPhaseSecond

.. _ClockPolarityKeyword:

   ClockPolarityKeyword :=
     ClockPolarityLow \| ClockPolarityHigh

.. _DecodeKeyword:

   DecodeKeyword :=
     SubDecode \| PosDecode

.. _EndianKeyword:

   EndianKeyword :=
     BigEndianing \| LittleEndian

.. _ExtendedAccessAttribKeyword:

   ExtendedAccessAttribKeyword :=
     AttribBytes \| AttribRawBytes \| AttribRawProcessBytes
     // Note: Used for GenericSerialBus BufferAcc only.

.. _FlowControlKeyword:

   FlowControlKeyword :=
     FlowControlNone \| FlowControlXon \| FlowControlHardware

.. _InterruptTypeKeyword:

   InterruptTypeKeyword :=
     Edge \| Level

.. _InterruptLevel:

   InterruptLevel :=
     ActiveHigh \| ActiveLow

.. _InterruptLevelKeyword:

   InterruptLevelKeyword :=
     ActiveHigh \| ActiveLow \| ActiveBoth

.. _IODecodeKeyword:

   IODecodeKeyword :=
     Decode16 \| Decode10

.. _IoRestrictionKeyword:

   IoRestrictionKeyword :=
     IoRestrictionNone \| IoRestrictionInputOnly \| IoRestrictionOutputOnly \| IoRestrictionNoneAndPreserve

.. _LockRuleKeyword:

   LockRuleKeyword :=
     Lock \| NoLock

.. _MatchOpKeyword:

   MatchOpKeyword :=
     MTR \| MEQ \| MLE \| MLT \| MGE \| MGT

.. _MaxKeyword:

   MaxKeyword :=
     MaxFixed \| MaxNotFixed

.. _MemTypeKeyword:

   MemTypeKeyword :=
     Cacheable \| WriteCombining \| Prefetchable \| NonCacheable

.. _MinKeyword:

   MinKeyword :=
     MinFixed \| MinNotFixed

.. _ObjectTypeKeyword:

   ObjectTypeKeyword :=
     UnknownObj \| IntObj \| StrObj \| BuffObj \| PkgObj \| FieldUnitObj \| DeviceObj \| 
     EventObj \| MethodObj \| MutexObj \| OpRegionObj \| PowerResObj \| ProcessorObj \|
     ThermalZoneObj \| BuffFieldObj \| DDBHandleObj

.. _ParityKeyword:

   ParityKeyword :=
     ParityTypeNone \| ParityTypeSpace \| ParityTypeMark \| ParityTypeOdd \| ParityTypeEven

.. _PinConfigKeyword:

   PinConfigKeyword :=
     PullDefault \| PullUp \| PullDown \| PullNone

.. _PolarityKeyword:

   PolarityKeyword :=
     PolarityHigh \| PolarityLow

.. _RangeTypeKeyword:

   RangeTypeKeyword :=
     ISAOnlyRanges \| NonISAOnlyRanges \| EntireRange

.. _ReadWriteKeyword:

   ReadWriteKeyword :=
     ReadWrite \| ReadOnly

.. _RegionSpaceKeyword:

   RegionSpaceKeyword :=
     SystemIO \| SystemMemory \| PCI_Config \| EmbeddedControl \| SMBus \| SystemCMOS \|
     PciBarTarget \| IPMI \| GeneralPurposeIO \| GenericSerialBus \| PCC

.. _ResourceTypeKeyword:

   ResourceTypeKeyword :=
     ResourceConsumer \| ResourceProducer

.. _SerializeRuleKeyword:

   SerializeRuleKeyword :=
     Serialized \| NotSerialized

.. _ShareTypeKeyword:

   ShareTypeKeyword :=
     Shared \| Exclusive \| SharedAndWake \| ExclusiveAndWake

.. _SlaveModeKeyword:

   SlaveModeKeyword :=
     ControllerInitiated \| DeviceInitiated

.. _StopBitsKeyword:

   StopBitsKeyword :=
      StopBitsZero \| StopBitsOne \| StopBitsOnePlusHalf \| StopBitsTwo

.. _TransferWidthKeyword:

   TransferWidthKeyword :=
     Width8Bit \| Width16Bit \| Width32Bit \| Width64Bit \| Width128Bit \| Width256Bit

.. _TranslationKeyword:

   TranslationKeyword :=
     SparseTranslation \| DenseTranslation

.. _TypeKeyword:

   TypeKeyword :=
     TypeTranslation \| TypeStatic

.. _UpdateRuleKeyword:

   UpdateRuleKeyword :=
     Preserve \| WriteAsOnes \| WriteAsZeros

.. _UserDefRegionSpace:

   UserDefRegionSpace :=
     IntegerData => 0x80 - 0xFF

.. _XferTypeKeyword:

   XferTypeKeyword :=
     Transfer8 \| Transfer16 \| Transfer8_16

.. _WireModeKeyword:

   WireModeKeyword :=
     ThreeWireMode \| FourWireMode


.. _asl-resource-template-terms:

ASL Resource Template Terms
############################

.. _ResourceMacroList:

   ResourceMacroList :=
     Nothing \| <resourcemacroterm_ resourcemacrolist_>

.. _ResourceMacroTerm:

   ResourceMacroTerm := 
     DMATerm_ \| DWordIOTerm_ \| DWordMemoryTerm_ \| DWordSpaceTerm_ \| EndDependentFnTerm_ \| ExtendedIOTerm_ \| 
     ExtendedMemoryTerm_ \| ExtendedSpaceTerm_ \| FixedDMATerm_ \| FixedIOTerm_ \| GpioIntTerm_ \| GpioIOTerm_ \| 
     I2CSerialBusTerm_ \| InterruptTerm_ \| IOTerm_ \| IRQNoFlagsTerm_ \| IRQTerm_ \| Memory24Term_ \| Memory32FixedTerm_ \| 
     Memory32Term_ \| PinConfigTerm_ \| PinFunctionTerm_ \| PinGroupTerm_ \| PinGroupConfigTerm_ \| PinGroupFunctionTerm_ \| 
     QWordIOTerm_ \| QWordMemoryTerm_ \| QWordSpaceTerm_ \| RegisterTerm_ \| SPISerialBusTerm_ \| StartDependentFnTerm_ \| 
     StartDependentFnNoPriTerm_ \| UARTSerialBusTerm_ \| VendorLongTerm_ \| VendorShortTerm_ \| WordBusNumberTerm_ \| 
     WordIOTerm_ \| WordSpaceTerm_
 
.. _DMATerm:

   DMATerm :=
     | DMA (
     |   DMAType,              // DMATypeKeyword (_TYP)
     |   BusMaster,            // BusMasterKeyword_ (_BM)
     |   XferType,             // XferTypeKeyword_ (_SIZ)
     |   DescriptorName        // Nothing \| NameString_
     | ) {ByteList}            // List of channels (0-7 bytes)

.. _DWordIOTerm:

   DWordIOTerm :=
     | DWordIO (
     |   ResourceUsage,        // Nothing (ResourceConsumer)\| ResourceTypeKeyword_
     |   MinType,              // Nothing (MinNotFixed) \| MinKeyword_ (_MIF)
     |   MaxType,              // Nothing (MaxNotFixed) \| MaxKeyword_ (_MAF)
     |   Decode,               // Nothing (PosDecode) \| DecodeKeyword_ (_DEC)
     |   RangeType,            // Nothing (EntireRange) \| RangeTypeKeyword_ (_RNG)
     |   AddressGranularity,   // DWordConstExpr_ (_GRA)
     |   MinAddress,           // DWordConstExpr (_MIN)
     |   MaxAddress,           // DWordConstExpr (_MAX)
     |   AddressTranslation,   // DWordConstExpr (_TRA)
     |   AddressLength,        // DWordConstExpr (_LEN)
     |   ResourceSourceIndex,  // Nothing \| ByteConstExpr_
     |   ResourceSource,       // Nothing \| StringData_
     |   DescriptorName,       // Nothing \| NameString_
     |   TranslationType,      // Nothing \| TypeKeyword_ (_TTP)
     |   TranslationDensity    // Nothing \| TranslationKeyword_ (_TRS)
     | )

.. _DWordMemoryTerm:

   DWordMemoryTerm :=
     | DWordMemory (
     |   ResourceUsage,        // Nothing (ResourceConsumer)\| ResourceTypeKeyword_
     |   Decode,               // Nothing (PosDecode) \| DecodeKeyword_ (_DEC)
     |   MinType,              // Nothing (MinNotFixed) \| MinKeyword_ (_MIF)
     |   MaxType,              // Nothing (MaxNotFixed) \| MaxKeyword_ (_MAF)
     |   MemType,              // Nothing (NonCacheable) \| MemTypeKeyword_ (_MEM)
     |   ReadWriteType,        // ReadWriteKeyword_ (_RW)
     |   AddressGranularity,   // DWordConstExpr_ (_GRA)
     |   MinAddress,           // DWordConstExpr (_MIN)
     |   MaxAddress,           // DWordConstExpr (_MAX)
     |   AddressTranslation,   // DWordConstExpr (_TRA)
     |   AddressLength,        // DWordConstExpr (_LEN)
     |   ResourceSourceIndex,  // Nothing \| ByteConstExpr_
     |   ResourceSource,       // Nothing \| StringData_
     |   DescriptorName,       // Nothing \| NameString_
     |   MemoryRangeType,      // Nothing \| AddressKeyword_ (_MTP)
     |   TranslationType       // Nothing \| TypeKeyword_ (_TTP)
     | )

.. _DWordSpaceTerm:

   DWordSpaceTerm :=
     | DWordSpace (
     |   ResourceType,         // ByteConstExpr_ (_RT), 0xC0 - 0xFF
     |   ResourceUsage,        // Nothing (ResourceConsumer)\| ResourceTypeKeyword_
     |   Decode,               // Nothing (PosDecode) \| DecodeKeyword_ (_DEC)
     |   MinType,              // Nothing (MinNotFixed) \| MinKeyword_ (_MIF)
     |   MaxType,              // Nothing (MaxNotFixed) \| MaxKeyword_ (_MAF)
     |   TypeSpecificFlags,    // ByteConstExpr_ (_TSF)
     |   AddressGranularity,   // DWordConstExpr_ (_GRA)
     |   MinAddress,           // DWordConstExpr (_MIN)
     |   MaxAddress,           // DWordConstExpr (_MAX)
     |   AddressTranslation,   // DWordConstExpr (_TRA)
     |   AddressLength,        // DWordConstExpr (_LEN)
     |   ResourceSourceIndex,  // Nothing \| ByteConstExpr_
     |  ResourceSource,        // Nothing \| StringData_
     |   DescriptorName        // Nothing \| NameString_
     | )

.. _EndDependentFnTerm:

   EndDependentFnTerm :=
     EndDependentFn ()

.. _ExtendedIOTerm:

   ExtendedIOTerm :=
     | ExtendedIO (
     |   ResourceUsage,          // Nothing (ResourceConsumer)\| ResourceTypeKeyword_
     |   MinType,                // Nothing (MinNotFixed) \| MinKeyword_ (_MIF)
     |   MaxType,                // Nothing (MaxNotFixed) \| MaxKeyword_ (_MAF)
     |   Decode,                 // Nothing (PosDecode) \| DecodeKeyword_ (_DEC)
     |   RangeType,              // Nothing (EntireRange) \| RangeTypeKeyword_ (_RNG)
     |   AddressGranularity,     // QWordConstExpr_ (_GRA)
     |   MinAddress,             // QWordConstExpr (_MIN)
     |   MaxAddress,             // QWordConstExpr (_MAX)
     |   AddressTranslation,     // QWordConstExpr (_TRA)
     |   AddressLength,          // QWordConstExpr (_LEN)
     |   TypeSpecificAttributes, // Nothing \| QWordConstExpr_
     |   DescriptorName,         // Nothing \| NameString_
     |   TranslationType,        // Nothing \| TypeKeyword_ (_TTP)
     |   TranslationDensity      // Nothing \| TranslationKeyword_ (_TRS)
     | )

.. _ExtendedMemoryTerm:

   ExtendedMemoryTerm :=
     | ExtendedMemory (
     |   ResourceUsage,          // Nothing (ResourceConsumer)\| ResourceTypeKeyword_
     |   Decode,                 // Nothing (PosDecode) \| DecodeKeyword_ (_DEC)
     |   MinType,                // Nothing (MinNotFixed) \| MinKeyword_ (_MIF)
     |   MaxType,                // Nothing (MaxNotFixed) \| MaxKeyword_ (_MAF)
     |   MemType,                // Nothing (NonCacheable) \| MemTypeKeyword_ (_MEM)
     |   ReadWriteType,          // ReadWriteKeyword_ (_RW)
     |   AddressGranularity,     // QWordConstExpr_ (_GRA)
     |   MinAddress,             // QWordConstExpr (_MIN)
     |   MaxAddress,             // QWordConstExpr (_MAX)
     |   AddressTranslation,     // QWordConstExpr (_TRA)
     |   AddressLength,          // QWordConstExpr (_LEN)
     |   TypeSpecificAttributes, // Nothing \| QWordConstExpr_
     |   DescriptorName,         // Nothing \| NameString_
     |   MemoryRangeType,        // Nothing \| AddressKeyword_ (_MTP)
     |   TranslationType         // Nothing \| TypeKeyword_ (_TTP)
     | )

.. _ExtendedSpaceTerm:

   ExtendedSpaceTerm :=
     | ExtendedSpace (
     |   ResourceType,           // ByteConstExpr_ (_RT), 0xC0 - 0xFF
     |   ResourceUsage,          // Nothing (ResourceConsumer)\| ResourceTypeKeyword_
     |   Decode,                 // Nothing (PosDecode) \| DecodeKeyword_ (_DEC)
     |   MinType,                // Nothing (MinNotFixed) \| MinKeyword_ (_MIF)
     |   MaxType,                // Nothing (MaxNotFixed) \| MaxKeyword_ (_MAF)
     |   TypeSpecificFlags,      // ByteConstExpr_ (_TSF)
     |   AddressGranularity,     // QWordConstExpr_ (_GRA)
     |   MinAddress,             // QWordConstExpr (_MIN)
     |   MaxAddress,             // QWordConstExpr (_MAX)
     |   AddressTranslation,     // QWordConstExpr (_TRA)
     |   AddressLength,          // QWordConstExpr (_LEN)
     |   TypeSpecificAttributes, // Nothing \| QWordConstExpr_ (_ATT)
     |   DescriptorName          // Nothing \| NameString_
     | )

.. _FixedDMATerm:

   FixedDMATerm :=
     | FixedDMA (
     |   DMAReq,                 // WordConstExpr_ (_DMA)
     |   Channel,                // WordConstExpr_ (_TYP)
     |   XferWidth,              // Nothing (Width32Bit) \| TransferWidthKeyword_ (_SIZ)
     |   DescriptorName,         // Nothing \| NameString_
     | )

.. _FixedIOTerm:

   FixedIOTerm :=
     | FixedIO (
     |   AddressBase,            // WordConstExpr_ (_BAS)
     |   RangeLength,            // ByteConstExpr_ (_LEN)
     |   DescriptorName          // Nothing \| NameString_
     | )

.. _GpioIntTerm:

   GpioIntTerm :=
     | GpioInt (
     |   InterruptType,          // InterruptTypeKeyword_ (_MOD)
     |   InterruptLevel,         // InterruptLevelKeyword_ (_POL)
     |   ShareType,              // Nothing (Exclusive) \| ShareTypeKeyword_ (_SHR)
     |   PinConfig,              // PinConfigKeyword \| ByteConstExpr_ (_PPI)
     |   DeBounceTime            // Nothing \| WordConstExpr_ (_DBT)
     |   ResourceSource,         // StringData_
     |   ResourceSourceIndex,    // Nothing (0) \| ByteConstExpr_
     |   ResourceUsage,          // Nothing (ResourceConsumer)\| ResourceTypeKeyword_
     |   DescriptorName,         // Nothing \| NameString_
     |   VendorData              // Nothing \| RawDataBuffer (_VEN)
     |  ) {DWordList}            // List of GPIO pins (_PIN)

.. _GpioIOTerm:

   GpioIOTerm :=
     | GpioIO (
     |   ShareType,              // Nothing (Exclusive) \| ShareTypeKeyword_ (_SHR)
     |   PinConfig,              // PinConfigKeyword_ \| ByteConstExpr_ (_PPIC)
     |   DeBounceTime            // Nothing \| WordConstExpr_ (_DBT)
     |   DriveStrength           // Nothing \| WordConstExpr (_DRS)
     |   IORestriction           // Nothing (None) \| IORestrictionKeyword_ (_IOR)
     |   ResourceSource,         // StringData
     |   ResourceSourceIndex,    // Nothing (0) \| ByteConstExpr_
     |   ResourceUsage,          // Nothing (ResourceConsumer)\| ResourceTypeKeyword_
     |   DescriptorName,         // Nothing \| NameString_
     |   VendorData              // Nothing \| RawDataBuffer (_VEN)
     | ) {DWordList}             // List of GPIO pins (_PIN)

.. _I2CSerialBusTerm:

   I2CSerialBusTerm :=
     | I2CSerialBusV2 (
     |   SlaveAddress,           // WordConstExpr_ (_ADR)
     |   SlaveMode,              // Nothing (ControllerInitiated) \| SlaveModeKeyword_ (_SLV)
     |   ConnectionSpeed,        // DWordConstExpr_ (_SPE)
     |   AddressingMode,         // Nothing (AddressingMode7Bit) \| AddressModeKeyword (_MOD)
     |   ResourceSource,         // StringData_
     |   ResourceSourceIndex,    // Nothing \| ByteConstExpr_
     |   ResourceUsage,          // Nothing (ResourceConsumer)\| ResourceTypeKeyword_
     |   DescriptorName,         // Nothing \| NameString_
     |   ShareType,              // Nothing (Exclusive) \| ShareTypeKeyword_ (_SHR)
     |   VendorData              // Nothing \| RawDataBuffer (_VEN)
     | )

.. _InterruptTerm:

   InterruptTerm :=
     | Interrupt (
     |   ResourceType, // Nothing (ResourceConsumer)\| ResourceTypeKeyword_
     |   InterruptType, // InterruptTypeKeyword_ (_LL, \_HE)
     |   InterruptLevel, // InterruptLevelKeyword_ (_LL, \_HE)
     |   ShareType, // Nothing (Exclusive) ShareTypeKeyword_ (_SHR)
     |   ResourceSourceIndex, // Nothing \| ByteConstExpr_
     |   ResourceSource, // Nothing \| StringData_
     |   DescriptorName // Nothing \| NameString_
     | ) {DWordList} // list of interrupts (_INT)

.. _IOTerm:

   IOTerm :=
     | IO (
     |   IODecode, // IODecodeKeyword_ (_DEC)
     |   MinAddress, // WordConstExpr_ (_MIN)
     |   MaxAddress, // WordConstExpr_ (_MAX)
     |   Alignment, // ByteConstExpr_ (_ALN)
     |   RangeLength, // ByteConstExpr_ (_LEN)
     |   DescriptorName // Nothing \| NameString_
     | )

.. _IRQNoFlagsTerm:

   IRQNoFlagsTerm :=
     | IRQNoFlags (
     |   DescriptorName // Nothing \| NameString_
     | ) {ByteList} // list of interrupts (0-15 bytes)

.. _IRQTerm:

   IRQTerm :=
     | IRQ (
     |   InterruptType, // InterruptTypeKeyword_ (_LL, \_HE)
     |   InterruptLevel, // InterruptLevelKeyword_ (_LL, \_HE)
     |   ShareType, // Nothing (Exclusive) \| ShareTypeKeyword_ (_SHR)
     |   DescriptorName // Nothing \| NameString_
     | ) {ByteList} // list of interrupts (0-15 bytes)

.. _Memory24Term: 

   Memory24Term :=
     | Memory24 (
     |   ReadWriteType, // ReadWriteKeyword_ (_RW)
     |   MinAddress[23:8], // WordConstExpr_ (_MIN)
     |   MaxAddress[23:8], // WordConstExpr (_MAX)
     |   Alignment, // WordConstExpr (_ALN)
     |   RangeLength, // WordConstExpr (_LEN)
     |   DescriptorName // Nothing \| NameString_
     | )

.. _Memory32FixedTerm:

   Memory32FixedTerm :=
     | Memory32Fixed (
     |   ReadWriteType, // ReadWriteKeyword_ (_RW)
     |   AddressBase, // DWordConstExpr_ (_BAS)
     |   RangeLength, // DWordConstExpr (_LEN)
     |   DescriptorName // Nothing \| NameString_
     | )

.. _Memory32Term:

   Memory32Term :=
     | Memory32 (
     |   ReadWriteType, // ReadWriteKeyword_ (_RW)
     |   MinAddress, // DWordConstExpr_ (_MIN)
     |   MaxAddress, // DWordConstExpr (_MAX)
     |   Alignment, // DWordConstExpr (_ALN)
     |   RangeLength, // DWordConstExpr (_LEN)
     |   DescriptorName // Nothing \| NameString_
     | )

.. _PinConfigTerm:

   PinConfigTerm :=
     | PinConfig (
     |   ShareType, // Nothing (Exclusive) \| ShareTypeKeyword_ (_SHR)
     |   PinConfigType, // ByteData (_TYP)
     |   PinConfigValue, // ByteData (_VAL)
     |   ResourceSource, // StringData_
     |   ResourceSourceIndex, // Nothing (0) \| ByteConstExpr_
     |   ResourceUsage, // Nothing (ResourceConsumer)\| ResourceTypeKeyword_
     |   DescriptorName, // Nothing \| NameString_
     |   VendorData // Nothing \| RawDataBuffer (_VEN)
     | ) {DWordList} (_PIN)

.. _PinFunctionTerm:

   PinFunctionTerm :=
     | PinFunction (
     |   ShareType, // Nothing (Exclusive) \| ShareTypeKeyword_ (_SHR)
     |   PinPullConfiguration, // PinConfigKeyword \| ByteConstExpr_ (_PPI)
     |   FunctionNumber, // WordData
     |   ResourceSource, // StringData_
     |   ResourceSourceIndex, // Nothing (0) \| ByteConstExpr_
     |   ResourceUsage, // Nothing (ResourceConsumer)\| ResourceTypeKeyword_
     |   DescriptorName, // Nothing \| NameString_
     |   VendorData // Nothing \| RawDataBuffer (_VEN)
     | ) {DWordList} (_PIN)

.. _PinGroupTerm:

   PinGroupTerm :=
     | PinGroup (
     |   ResourceLabel, // StringData_
     |   ResourceUsage, // Nothing (ResourceConsumer)\| ResourceTypeKeyword
     |   DescriptorName, // Nothing \| NameString_
     |   VendorData // Nothing \| RawDataBuffer (_VEN)
     | ) {DWordList} (_PIN)

.. _PinGroupConfigTerm:

   PinGroupConfigTerm :=
     | PinGroupConfig (
     |   ShareType, // Nothing (Exclusive) \| ShareTypeKeyword_ (_SHR)
     |   PinConfigType, // ByteData (_TYP)
     |   PinConfigValue, // ByteData (_VAL)
     |   ResourceSource, // StringData_
     |   ResourceSourceIndex, // Nothing (0) \| ByteConstExpr_
     |   ResourceSourceLabel, // StringData_
     |   ResourceUsage, // Nothing (ResourceConsumer)\| ResourceTypeKeyword_
     |   DescriptorName, // Nothing \| NameString_
     |   VendorData // Nothing \| RawDataBuffer (_VEN)
     | )

.. _PinGroupFunctionTerm:

   PinGroupFunctionTerm :=
     | PinGroupFunction (
     |   ShareType, // Nothing (Exclusive) \| ShareTypeKeyword (_SHR)
     |   FunctionNumber, // WordData (_FUN)
     |   ResourceSource, // StringData
     |   ResourceSourceIndex, // Nothing (0) \| ByteConstExpr
     |   ResourceSourceLabel, // StringData
     |   ResourceUsage, // Nothing (ResourceConsumer)\| ResourceTypeKeyword
     |   DescriptorName, // Nothing \| NameString
     |   VendorData // Nothing \| RawDataBuffer (_VEN)
     | )

.. _QWordIOTerm:

   QWordIOTerm :=
     | QWordIO (
     |   ResourceUsage, // Nothing (ResourceConsumer)\| ResourceTypeKeyword_
     |   MinType, // Nothing (MinNotFixed) \| MinKeyword_ (_MIF)
     |   MaxType, // Nothing (MaxNotFixed) \| MaxKeyword_ (_MAF)
     |   Decode, // Nothing (PosDecode) \| DecodeKeyword_ (_DEC)
     |   RangeType, // Nothing (EntireRange) \| RangeTypeKeyword_ (_RNG)
     |   AddressGranularity, // QWordConstExpr_ (_GRA)
     |   MinAddress, // QWordConstExpr (_MIN)
     |   MaxAddress, // QWordConstExpr (_MAX)
     |   AddressTranslation, // QWordConstExpr (_TRA)
     |   AddressLength, // QWordConstExpr (_LEN)
     |   ResourceSourceIndex, // Nothing \| ByteConstExpr
     |   ResourceSource, // Nothing \| StringData_
     |   DescriptorName, // Nothing \| NameString_
     |   TranslationType, // Nothing \| TypeKeyword_ (_TTP)
     |   TranslationDensity // Nothing \| TranslationKeyword_ (_TRS)
     | )

.. _QWordMemoryTerm:

   QWordMemoryTerm :=
     | QWordMemory (
     |   ResourceUsage, // Nothing (ResourceConsumer)\| ResourceTypeKeyword_
     |   Decode, // Nothing (PosDecode) \| DecodeKeyword_ (_DEC)
     |   MinType, // Nothing (MinNotFixed) \| MinKeyword_ (_MIF)
     |   MaxType, // Nothing (MaxNotFixed) \| MaxKeyword_ (_MAF)
     |   MemType, // Nothing (NonCacheable) \| MemTypeKeyword_ (_MEM)
     |   ReadWriteType, // ReadWriteKeyword_ (_RW)
     |   AddressGranularity, // QWordConstExpr_ (_GRA)
     |   MinAddress, // QWordConstExpr (_MIN)
     |   MaxAddress, // QWordConstExpr (_MAX)
     |   AddressTranslation, // QWordConstExpr (_TRA)
     |   AddressLength, // QWordConstExpr (_LEN)
     |   ResourceSourceIndex, // Nothing \| ByteConstExpr_
     |   ResourceSource, // Nothing \| StringData_
     |   DescriptorName, // Nothing \| NameString_
     |   MemoryRangeType, // Nothing \| AddressKeyword_ (_MTP)
     |   TranslationType // Nothing \| TypeKeyword_ (_TTP)
     | )

.. _QWordSpaceTerm:

   QWordSpaceTerm :=
     | QWordSpace (
     |   ResourceType, // ByteConstExpr_ (_RT), 0xC0 - 0xFF
     |   ResourceUsage, // Nothing (ResourceConsumer)\| ResourceTypeKeyword_
     |   Decode, // Nothing (PosDecode) \| DecodeKeyword_ (_DEC)
     |   MinType, // Nothing (MinNotFixed) \| MinKeyword_ (_MIF)
     |   MaxType, // Nothing (MaxNotFixed) \| MaxKeyword_ (_MAF)
     |   TypeSpecificFlags, // ByteConstExpr_ (_TSF)
     |   AddressGranularity, // QWordConstExpr_ (_GRA)
     |   MinAddress, // QWordConstExpr (_MIN)
     |   MaxAddress, // QWordConstExpr (_MAX)
     |   AddressTranslation, // QWordConstExpr (_TRA)
     |   AddressLength, // QWordConstExpr (_LEN)
     |   ResourceSourceIndex, // Nothing \| ByteConstExpr_
     |   ResourceSource, // Nothing \| StringData_
     |   DescriptorName // Nothing \| NameString_
     | )

.. _RegisterTerm:

   RegisterTerm :=
     | Register (
     |   AddressSpaceID,    // AddressSpaceKeyword_ (_ASI)
     |   RegisterBitWidth,  // ByteConstExpr_ (_RBW)
     |   RegisterOffset,    // ByteConstExpr_ (_RBO)
     |   RegisterAddress,   // QWordConstExpr_ (_ADR)
     |   AccessSize,        // ByteConstExpr_ (_ASZ)
     |   DescriptorName     // Nothing \| NameString_
     | )

.. _SPISerialBusTerm:

   SPISerialBusTerm :=
     | SPISerialBusV2 (
     |   DeviceSelection,                // WordConstExpr_ (_ADR)
     |   DeviceSelectionPolarity,        // Nothing (PolarityLow) \|
     |   DevicePolarityKeyword (_DPL)
     |   WireMode,                       // Nothing (FourWireMode) \| WireModeKeyword_ (_MOD)
     |   DataBitLength,                  // ByteConstExpr_ (_LEN)
     |   SlaveMode,                      // Nothing (ControllerInitiated) \| SlaveModeKeyword_ (_SLV)
     |   ConnectionSpeed,                // DWordConstExpr_ (_SPE)
     |   ClockPolarity,                  // ClockPolarityKeyword_ (_POL)
     |   ClockPhase,                     // ClockPhaseKeyword_ (_PHA)
     |   ResourceSource,                 // StringData_
     |   ResourceSourceIndex,            // Nothing \| ByteConstExpr_
     |   ResourceUsage,                  // Nothing (ResourceConsumer)\| ResourceTypeKeyword_
     |   DescriptorName,                 // Nothing \| NameString_
     |   ShareType,                      // Nothing (Exclusive) \| ShareTypeKeyword_ (_SHR)
     |   VendorData                      // Nothing \| RawDataBuffer (_VEN)
     | )

.. _StartDependentFnNoPriTerm:

   StartDependentFnNoPriTerm :=
     | StartDependentFnNoPri () {ResourceMacroList}

.. _StartDependentFnTerm:

   StartDependentFnTerm :=
     |   StartDependentFn (
     |   CompatPriority,       // ByteConstExpr_ (0-2)
     |   PerfRobustPriority    // ByteConstExpr_ (0-2)
     | ) {ResourceMacroList}

.. _UARTSerialBusTerm:

   UARTSerialBusTerm :=
     | UARTSerialBusV2(
     |   Initial BaudRate, // DwordConstExpr_ (_SPE)
     |   BitsPerByte, // Nothing (DataBitsEight) \| DataBitsKeyword (_LEN)
     |   StopBits, // Nothing (StopBitsOne) \| StopBitsKeyword_ (_STB)
     |   LinesInUse, // ByteConstExpr_ (_LIN)
     |   IsBigEndian, // Nothing (LittleEndian) \| EndianessKeyword (_END)
     |   Parity, // Nothing (ParityTypeNone) \| ParityTypeKeyword (_PAR)
     |   FlowControl, // Nothing (FlowControlNone) \| FlowControlKeyword_ (_FLC)
     |   ReceiveBufferSize, // WordConstExpr_ (_RXL)
     |   TransmitBufferSize, // WordConstExpr_ (_TXL)
     |   ResourceSource, // StringData_
     |   ResourceSourceIndex, // Nothing \| ByteConstExpr_
     |   ResourceUsage, // Nothing (ResourceConsumer)\| ResourceTypeKeyword_
     |   DescriptorName, // Nothing \| NameString_
     |   ShareType, // Nothing (Exclusive) \| ShareTypeKeyword_ (_SHR)
     |   VendorData // Nothing \| Object_ (_VEN)
     | )

.. _VendorLongTerm:

   VendorLongTerm :=
     | VendorLong (
     |   DescriptorName // Nothing \| NameString_
     | ) {ByteList}

.. _VendorShortTerm:

   VendorShortTerm :=
     | VendorShort (
     |   DescriptorName // Nothing \| NameString_
     | ) {ByteList} // Up to 7 bytes

.. _WordBusNumberTerm:

   WordBusNumberTerm :=
     | WordBusNumber (
     |   ResourceUsage, // Nothing (ResourceConsumer)\| ResourceTypeKeyword_
     |   MinType, // Nothing (MinNotFixed) \| MinKeyword_ (_MIF)
     |   MaxType, // Nothing (MaxNotFixed) \| MaxKeyword_ (_MAF)
     |   Decode, // Nothing (PosDecode) \| DecodeKeyword_ (_DEC)
     |   AddressGranularity, // WordConstExpr_ (_GRA)
     |   MinAddress, // WordConstExpr_ (_MIN)
     |   MaxAddress, // WordConstExpr_ (_MAX)
     |   AddressTranslation, // WordConstExpr_ (_TRA)
     |   AddressLength, // WordConstExpr_ (_LEN)
     |   ResourceSourceIndex, // Nothing \| ByteConstExpr_
     |   ResourceSource, // Nothing \| StringData_
     |   DescriptorName // Nothing \| NameString_
     | )

.. _WordIOTerm:

   WordIOTerm :=
     | WordIO (
     |   ResourceUsage, // Nothing (ResourceConsumer)\| ResourceTypeKeyword_
     |   MinType, // Nothing (MinNotFixed) \| MinKeyword_ (_MIF)
     |   MaxType, // Nothing (MaxNotFixed) \| MaxKeyword_ (_MAF)
     |   Decode, // Nothing (PosDecode) \| DecodeKeyword_ (_DEC)
     |   RangeType, // Nothing (EntireRange) \| RangeTypeKeyword_ (_RNG)
     |   AddressGranularity, // WordConstExpr_ (_GRA)
     |   MinAddress, // WordConstExpr_ (_MIN)
     |   MaxAddress, // WordConstExpr_ (_MAX)
     |   AddressTranslation, // WordConstExpr_ (_TRA)
     |   AddressLength, // WordConstExpr_ (_LEN)
     |   ResourceSourceIndex, // Nothing \| ByteConstExpr_
     |   ResourceSource, // Nothing \| StringData_
     |   DescriptorName, // Nothing \| NameString_
     |   TranslationType, // Nothing \| TypeKeyword_ (_TTP)
     |   TranslationDensity // Nothing \| TranslationKeyword_ (_TRS)
     | )

.. _WordSpaceTerm:

   WordSpaceTerm :=
     | WordSpace (
     |   ResourceType, // ByteConstExpr_ (_RT), 0xC0 - 0xFF
     |   ResourceUsage, // Nothing (ResourceConsumer)\| ResourceTypeKeyword_
     |   Decode, // Nothing (PosDecode) \| DecodeKeyword_ (_DEC)
     |   MinType, // Nothing (MinNotFixed) \| MinKeyword_ (_MIF)
     |   MaxType, // Nothing (MaxNotFixed) \| MaxKeyword_ (_MAF)
     |   TypeSpecificFlags, // ByteConstExpr_ (_TSF)
     |   AddressGranularity, // WordConstExpr_ (_GRA)
     |   MinAddress, // WordConstExpr_ (_MIN)
     |   MaxAddress, // WordConstExpr_ (_MAX)
     |   AddressTranslation, // WordConstExpr_ (_TRA)
     |   AddressLength, // WordConstExpr_ (_LEN)
     |   ResourceSourceIndex, // Nothing \| ByteConstExpr_
     |   ResourceSource, // Nothing \| StringData_
     |   DescriptorName // Nothing \| NameString_
     | )

