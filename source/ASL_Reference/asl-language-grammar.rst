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

.. code-block::

  // Name and path characters supported

     LeadNameChar :=
       'A'-'Z' \| 'a'-'z' \| '_'

     DigitChar :=
       '0'-'9'

     NameChar :=
       DigitChar \| LeadNameChar

     RootChar :=
       '\'

     ParentPrefixChar :=
       '^'

     PathSeparatorChar :=
       '.'

     CommaChar :=
       ','

     SemicolonDelimiter :=
       Nothing \| ';'

  // Names and paths

     NameSeg :=
       <leadnamechar> \|
       <leadnamechar namechar> \|
       <leadnamechar namechar namechar> \|
       <leadnamechar namechar namechar namechar>

     NameString :=
       <rootchar namepath> \| <parentprefixchar prefixpath namepath> \|
       NonEmptyNamePath

     NamePath :=
       Nothing \| <nameseg namepathtail>

     NamePathTail :=
       Nothing \| <pathseparatorchar nameseg namepathtail>

     NonEmptyNamePath :=
       NameSeg \| <nameseg namepathtail>

     PrefixPath :=
       Nothing \| <parentprefixchar prefixpath>

 
.. _asl-root-and-secondary-terms:

ASL Root and Secondary Terms
##############################

.. code-block::

  // Root Term

     ASLCode :=
       DefinitionBlockList

     DefinitionBlockList :=
       DefinitionBlockTerm \| <definitionblockterm definitionblocklist>

  // Major Terms

     SuperName :=
       NameString \| ArgTerm \| LocalTerm \| DebugTerm \| Type6Opcode \| MethodInvocationTerm

     Target :=
       Nothing \| SuperName

     TermArg :=
       Type2Opcode \| DataObject \| ArgTerm \| LocalTerm \| NameString \| SymbolicExpression

     MethodInvocationTerm :=
       NameString( // NameString => Method

     ArgList
       ) => Nothing \| DataRefObject

  // List Terms

     ArgList :=
       Nothing \| <termarg arglisttail>

     ArgListTail :=
       Nothing \| <commachar termarg arglisttail>

     ByteList :=
       Nothing \| <byteconstexpr bytelisttail>

     ByteListTail :=
       Nothing \| <commachar byteconstexpr bytelisttail>

     DWordList :=
       Nothing \| <dwordconstexpr dwordlisttail>

     DWordListTail :=
       Nothing \| <commachar dwordconstexpr dwordlisttail>

     ExtendedAccessAttribTerm :=
       ExtendedAccessAttribKeyword (

     AccessLength //ByteConst
       )

     FieldUnitList :=
       Nothing \| <fieldunit fieldunitlisttail>

     FieldUnitListTail :=
       Nothing \| <commachar fieldunit fieldunitlisttail>

     FieldUnit :=
       FieldUnitEntry \| OffsetTerm \| AccessAsTerm \| ConnectionTerm

     FieldUnitEntry :=
       <nothing \| nameseg> CommaChar Integer

     PackageList :=
       Nothing \| <packageelement packagelisttail>

     PackageListTail :=
       Nothing \| <commachar packageelement packagelisttail>

     PackageElement :=
       DataObject \| NameString

     ParameterTypePackage :=
       ObjectTypeKeyword \| {Nothing \| ParameterTypePackageList}

     ParameterTypePackageList :=
       ObjectTypeKeyword \| <ObjectTypeKeyword CommaChar ParameterTypePackageList>

     ParameterTypesPackage :=
       ObjectTypeKeyword \| {Nothing \| ParameterTypesPackageList}

     ParameterTypesPackageList :=
       ParameterTypePackage \| <ParameterTypePackage CommaChar ParameterTypesPackageList>

     TermList :=
       Nothing \| <term semicolondelimiter termlist>

     Term :=
       Object \| Type1Opcode \| Type2Opcode \| SymbolicExpression

     Object :=
       CompilerDirective \| NamedObject \| NameSpaceModifier
   
  // Conditional Execution List Terms

     CaseTermList :=
       Nothing \| CaseTerm \| DefaultTerm DefaultTermList \| CaseTerm CaseTermList

     DefaultTermList :=
       Nothing \| CaseTerm \| CaseTerm DefaultTermList

     IfElseTerm :=
       IfTerm ElseTerm


.. _asl-data-and-constant-terms:

ASL Data and Constant Terms
###########################

.. code-block::

  // Numeric Value Terms

     LeadDigitChar :=
       '1'-'9'

     HexDigitChar :=
       DigitChar \| 'A'-'F' \| 'a'-'f'

     OctalDigitChar :=
       '0'-'7'

     NullChar :=
       0x00

  // Data Terms

     DataObject :=
       BufferData \| PackageData \| IntegerData \| StringData

     DataRefObject :=
       DataObject \| ObjectReference \| DDBHandle

     ComputationalData :=
       BufferData \| IntegerData \| StringData

     BufferData :=
       Type5Opcode \| BufferTerm

     IntegerData :=
       Type3Opcode \| Integer \| ConstTerm

     PackageData :=
       PackageTerm

     StringData :=
       Type4Opcode \| String

  // Integer Terms

     Integer :=
       DecimalConst \| OctalConst \| HexConst

     DecimalConst :=
       LeadDigitChar \| <decimalconst digitchar>

     OctalConst :=
       '0' \| <octalconst octaldigitchar>

     HexConst :=
       <0x hexdigitchar> \| <0x hexdigitchar> \| <hexconst hexdigitchar>

     ByteConst :=
       Integer => 0x00-0xFF

     WordConst :=
       Integer => 0x0000-0xFFFF

     DWordConst :=
       Integer => 0x00000000-0xFFFFFFFF

     QWordConst :=
       Integer => 0x0000000000000000-0xFFFFFFFFFFFFFFFF
   
     ByteConstExpr :=
       <type3opcode \| constexprterm \| integer> => ByteConst

     WordConstExpr :=
       <type3opcode \| constexprterm \| integer> => WordConst

     DWordConstExpr :=
       <type3opcode \| constexprterm \| integer> => DWordConst

     QWordConstExpr :=
       <type3opcode \| constexprterm \| integer> => QWordConst

     ConstTerm :=
       ConstExprTerm \| Revision

     ConstExprTerm :=
       Zero \| One \| Ones

  // String Terms

     String :=
       '"' Utf8CharList '"'

     Utf8CharList :=
       Nothing \| <escapesequence utf8charlist> \| <utf8char utf8charlist>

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

     EscapeSequence :=
       SimpleEscapeSequence \| OctalEscapeSequence \| HexEscapeSequence
	   
     HexEscapeSequence :=
       \\x HexDigitChar \|
       \\x HexDigitChar HexDigitChar

     SimpleEscapeSequence :=
       \\' \| \\" \| \\a \| \\b \| \\f \| \\n \| \\r \| \\t \| \\v \| \\\\

     OctalEscapeSequence :=
       \\ OctalDigitChar \|
       \\ OctalDigitChar OctalDigitChar \|
       \\ OctalDigitChar OctalDigitChar OctalDigitChar

  // Miscellaneous Data Type Terms

     DDBHandle :=
       Integer

     ObjectReference :=
       Integer

     Boolean :=
       True \| False

     True :=
       Ones

     False :=
       Zero

  // Symbolic Operator terms

     Operators :=
       '+' \| '-' \| '*' \| '/' \| '%' \| '&' \| '|' \| '^' \| '~' \| '<' \| '>' \| '!' \| '='

     CompoundOperators :=
       "<<" \| ">>" \| "++" \| "-" \| "==" \| "!=" \| "<=" \| ">=" \| "&&" \| "||" \| "+=" \| 
	   "-=" \| "*=" \| "/=" \| "%=" \| "<<=" \| ">>=" \| "&=" \| "|=" \| "^="


.. _asl-opcode-terms:

ASL Opcode Terms
####################

.. code-block:: 

   CompilerDirective :=
     IncludeTerm \| ExternalTerm
 
   NamedObject :=
     BankFieldTerm \| CreateBitFieldTerm \| CreateByteFieldTerm \| CreateDWordFieldTerm \|

   CreateFieldTerm \| CreateQWordFieldTerm \| CreateWordFieldTerm \| DataRegionTerm \|

   DeviceTerm \| EventTerm \| FieldTerm \| FunctionTerm \| IndexFieldTerm \| MethodTerm \|

   MutexTerm \| OpRegionTerm \| PowerResTerm \| ProcessorTerm \|s ThermalZoneTerm

   NameSpaceModifier := | AliasTerm \| NameTerm \| ScopeTerm
   
   SymbolicExpressionTerm :=
     ( TermArg ) \|

   AddSymbolicTerm \| AndSymbolicTerm \| DecSymbolicTerm \| DivideSymbolicTerm \| IncSymbolicTerm \|

   LAndSymbolicTerm \| LEqualSymbolicTerm \| LGreaterEqualSymbolicTerm \| LGreaterSymbolicTerm \|

   LLessEqualSymbolicTerm \| LLessSymbolicTerm \| LNotEqualSymbolicTerm \| LNotSymbolicTerm \|

   LOrSymbolicTerm \| ModSymbolicTerm \| MultiplySymbolicTerm \| NotSymbolicTerm \|

   OrSymbolicTerm \| ShiftLeftSymbolicTerm \| ShiftRightSymbolicTerm \| SubtractSymbolicTerm \| XorSymbolicTerm

   SymbolicAssignmentTerm :=
     StoreSymbolicTerm \| AddCompoundTerm \| AndCompoundTerm \| DivideCompoundTerm \| ModCompoundTerm \| 
	 MultiplyCompoundTerm \| OrCompoundTerm \| ShiftLeftCompoundTerm \| ShiftRightCompoundTerm \| 
	 SubtractCompoundTerm \| XorCompoundTerm

   Type1Opcode :=
     BreakTerm \| BreakPointTerm \| ContinueTerm \| FatalTerm \| ForTerm \| IfElseTerm \| LoadTerm \| NoOpTerm \| 
	 NotifyTerm \| ReleaseTerm \| ResetTerm \| ReturnTerm \| SignalTerm \| SleepTerm \| StallTerm \| SwitchTerm \| 
	 UnloadTerm \| WhileTerm

     A Type 1 opcode term does not return a value and can only be used standalone on a line of ASL code. 
	 Since these opcodes do not return a value they cannot be used as a term in an expression.

   Type2Opcode :=
     AcquireTerm \| AddTerm \| AndTerm \| ConcatTerm \| ConcatResTerm \| CondRefOfTerm \| CopyObjectTerm \| 
	 DecTerm \| DerefOfTerm \| DivideTerm \|FindSetLeftBitTerm \|  FindSetRightBitTerm \| FprintfTerm \| 
	 FromBCDTerm \| IncTerm \| IndexTerm \| LAndTerm \| LEqualTerm \| LGreaterTerm \| LGreaterEqualTerm \| 
	 LLessTerm \| LLessEqualTerm \| LNotTerm \| LNotEqualTerm \| LoadTableTerm \| LOrTerm \| MatchTerm \| 
	 MidTerm \|ModTerm \| MultiplyTerm \| NAndTerm \| NOrTerm \| NotTerm \| ObjectTypeTerm \| OrTerm \| 
	 PrintfTerm \|RefOfTerm \| ShiftLeftTerm \| ShiftRightTerm \| SizeOfTerm \| StoreTerm \| SubtractTerm \| 
	 TimerTerm \| ToBCDTerm \| ToBufferTerm \| ToDecimalStringTerm \| ToHexStringTerm \| ToIntegerTerm \| 
	 ToStringTerm \| WaitTerm \| XorTerm \| MethodInvocationTerm \| SymbolicExpressionTerm \| SymbolicAssignmentTerm

     A Type 2 opcode returns a value and can be used in an expression.

   Type3Opcode :=
     AddTerm \| AndTerm \| DecTerm \| DerefOfTerm \| DivideTerm \| EISAIDTerm \| FindSetLeftBitTerm \| 
	 FindSetRightBitTerm \| FromBCDTerm \| IncTerm \| LAndTerm \| LEqualTerm \| LGreaterTerm \| 
	 LGreaterEqualTerm \| LLessTerm \| LLessEqualTerm \| LNotTerm \| LNotEqualTerm \| LOrTerm \| MatchTerm \| 
	 ModTerm \| MultiplyTerm \| NAndTerm \| NOrTerm \|   NotTerm \| OrTerm \| ShiftLeftTerm \| ShiftRightTerm \| 
	 SubtractTerm \| ToBCDTerm \| ToIntegerTerm \| XorTerm \| SymbolicExpressionTerm

     The Type 3 opcodes are a subset of Type 2 opcodes that return an Integer value and can be used in an expression 
	 that evaluates to a constant. These opcodes may be evaluated at ASL compile-time. To ensure that these opcodes 
	 will evaluate to a constant, the following rules apply: The term cannot have a destination (target) operand, 
	 and must have either a Type3Opcode, Type4Opcode, Type5Opcode, ConstExprTerm, Integer, BufferTerm, Package, 
	 or String for all arguments.

    Type4Opcode :=
      ConcatTerm \| DerefOfTerm \| FprintfTerm \| MidTerm \| PrintfTerm \| ToDecimalStringTerm \| ToHexStringTerm \| ToStringTerm

      The Type 4 opcodes are a subset of Type 2 opcodes that return a String value and can be used in an expression that 
	  evaluates to a constant. These opcodes may be evaluated at ASL compile-time. To ensure that these opcodes will 
	  evaluate to a constant, the following rules apply: The term cannot have a destination (target) operand, and must have 
	  either a Type3Opcode, Type4Opcode, Type5Opcode, ConstExprTerm, Integer, BufferTerm, Package, or String for all arguments.

   Type5Opcode :=
     ConcatTerm \| ConcatResTerm \| DerefOfTerm \| MidTerm \| ResourceTemplateTerm \| ToBufferTerm \| ToPLDTerm \| ToUUIDTerm \| UnicodeTerm

     The Type 5 opcodes are a subset of Type 2 opcodes that return a Buffer value and can be used in an expression that evaluates 
	 to a constant. These opcodes may be evaluated at ASL compile-time. To ensure that these opcodes will evaluate to a constant, 
	 the following rules apply: The term cannot have a destination (target) operand, and must have either a Type3Opcode, Type4Opcode, 
	 Type5Opcode, ConstExprTerm, Integer, BufferTerm, Package, or String for all arguments.

   Type6Opcode :=
     RefOfTerm \| DerefOfTerm \| IndexTerm \| IndexSymbolicTerm \| UserTermObj

     The Type 6 opcodes are a subset of Type 2 opcodes that return a Reference value and can be used in an expression. 
	 They cannot be evaluated at compile time. Type 6 also includes the UserTerm, which is a control method invocation.


.. _asl-primary-terminal-terms:

ASL Primary (Terminal) Terms
##############################

.. code-block::

   AccessAsTerm :=
     AccessAs (
       AccessType,       // AccessTypeKeyword
       AccessAttribute   // Nothing \| ByteConstExpr \| AccessAttribKeyword \| ExtendedAccessAttribTerm
     )

   AcquireTerm :=
     Acquire (
       SyncObject,       // SuperName => Mutex
       TimeoutValue      // WordConstExpr
     ) => Boolean        // True means the operation timed out and the Mutex was not acquired

   AddCompoundTerm :=
     Addend1-Result      // TermArg => Integer => Target
     +=
     Addend2             // TermArg => Integer
     => Integer

   AddSymbolicTerm :=
     Addend1             // TermArg => Integer
     +
     Addend2             // TermArg => Integer
     => Integer

   AddTerm :=
     Add (
       Addend1,          // TermArg => Integer
       Addend2,          // TermArg => Integer
       Result            // Target
     ) => Integer

   AliasTerm :=
     Alias (
       SourceObject,     // NameString
       AliasObject       // NameString
     )

   AndCompoundTerm :=
     Source1-Result      // TermArg => Integer => Target
     &=
     Source2             // TermArg => Integer
     => Integer

   AndSymbolicTerm :=
     Source1             // TermArg => Integer
     &
     Source2             // TermArg => Integer
     => Integer

   AndTerm :=
     And (
       Source1,          // TermArg => Integer
       Source2,          // TermArg => Integer
       Result            // Target
     ) => Integer

   ArgTerm :=
     Arg0 \| Arg1 \| Arg2 \| Arg3 \| Arg4 \| Arg5 \| Arg6

   BankFieldTerm :=
     BankField (
       RegionName,       // NameString => OperationRegion
       BankName,         // NameString => FieldUnit
       BankValue,        // TermArg => Integer
       AccessType,       // AccessTypeKeyword
       LockRule,         // LockRuleKeyword
       UpdateRule        // UpdateRuleKeyword
     ) {FieldUnitList}

   BreakPointTerm :=
     BreakPoint

   BreakTerm :=
     Break
 
   BufferTerm :=
     Buffer (
       BuffSize            // Nothing \| TermArg => Integer
     ) {StringData \| ByteList} => Buffer

   CaseTerm :=
     Case (
       Value              // DataObject
     ) {TermList}

   ConcatResTerm :=
     ConcatenateResTemplate (
       Source1,           // TermArg => Buffer
       Source2,           // TermArg => Buffer
       Result             // Target
     ) => Buffer

   ConcatTerm :=
     Concatenate (
       Source1, // TermArg => SuperName
       Source2, // TermArg => SuperName
       Result // Target
     ) => Buffer \| String

   ConnectionTerm :=
     Connection (
       ConnectionResource  // NameString \| ResourceMacroTerm
     )

   CondRefOfTerm :=
     CondRefOf (
       Source              // NameString \| ArgTerm \| LocalTerm \| DerefOfTerm
       Destination         // Target
     ) => Boolean

   ContinueTerm :=
     Continue
	 
   CopyObjectTerm :=
     CopyObject (
       Source,             // TermArg => DataRefObject
       Result,             // NameString \| LocalTerm \| ArgTerm
     ) => DataRefObject

   CreateBitFieldTerm :=
     CreateBitField (
       SourceBuffer,       // TermArg => Buffer
       BitIndex,           // TermArg => Integer
       BitFieldName        // NameString
     )

   CreateByteFieldTerm :=
     CreateByteField (
       SourceBuffer,       // TermArg => Buffer
       ByteIndex,          // TermArg => Integer
       ByteFieldName       // NameString
     )

   CreateDWordFieldTerm :=
     CreateDWordField (
       SourceBuffer,       // TermArg => Buffer
       ByteIndex,          // TermArg => Integer
       DWordFieldName      // NameString
     )

   CreateFieldTerm :=
     CreateField (
       SourceBuffer,       // TermArg => Buffer
       BitIndex,           // TermArg => Integer
       NumBits,            // TermArg => Integer
       FieldName           // NameString
     )

   CreateQWordFieldTerm :=
     CreateQWordField (
       SourceBuffer,       // TermArg => Buffer
       ByteIndex,          // TermArg => Integer
       QWordFieldName      // NameString
     )

   CreateWordFieldTerm :=
     CreateWordField (
       SourceBuffer,       // TermArg => Buffer
       ByteIndex,          // TermArg => Integer
       WordFieldName       // NameString
     )

   DataRegionTerm :=
     DataTableRegion (
       RegionName,         // NameString
       SignatureString,    // TermArg => String
       OemIDString,        // TermArg => String
       OemTableIDString    // TermArg => String
     )

   DebugTerm :=
     Debug

   DecSymbolicTerm :=
     Minuend               // SuperName => Integer
     --
     => Integer

   DecTerm :=
     Decrement (
       Minuend // SuperName
     ) => Integer

   DefaultTerm :=
     Default {TermList}

   DefinitionBlockTerm :=
     DefinitionBlock (
       AMLFileName,        // String
       TableSignature,     // String
       ComplianceRevision, // ByteConst
       OEMID,              // String
       TableID,            // String
       OEMRevision         // DWordConst
     ) {TermList}

   DerefOfTerm :=
     DerefOf (
       Source              // NameString \| ArgTerm \| LocalTerm \| RefOfTerm \| CondRefOfTerm
                           // IndexTerm \| MethodInvocationTerm
     ) => DataRefObject

   DeviceTerm :=
     Device (
       DeviceName          // NameString
     ) {TermList}

   DivideCompoundTerm :=
     Dividend-Result       // TermArg => Integer => Target
     /=
     Divisor               // TermArg => Integer
     => Integer

   DivideSymbolicTerm :=
     Dividend              // TermArg => Integer
     /
     Divisor               // TermArg => Integer
     => Integer

   DivideTerm :=
     Divide (
       Dividend,           // TermArg => Integer
       Divisor,            // TermArg => Integer
       Remainder,          // Target
       Result              // Target
     ) => Integer          // Returns Result

   EISAIDTerm :=
     EISAID (
       EisaIdString        // StringData
     ) => DWordConst

   ElseIfTerm :=
     ElseIf (
       Predicate           // TermArg => Integer
     ) {TermList} ElseTerm

   ElseTerm :=
     Else {TermList} \| ElseIfTerm \| Nothing

   EventTerm :=
     Event (
       EventName           // NameString
     )

   ExternalTerm :=
     External (
       ObjName,            // NameString
       ObjType,            // Nothing \| ObjectTypeKeyword
       ResultType,         // Nothing \| ParameterTypePackage
       ParameterTypes      // Nothing \| ParameterTypesPackage
     )

   FatalTerm :=
     Fatal (
       Type,               // ByteConstExpr
       Code,               // DWordConstExpr
       Arg                 // TermArg => Integer
     )

   FieldTerm :=
     Field (
       RegionName,         // NameString => OperationRegion
       AccessType,         // AccessTypeKeyword
       LockRule,           // LockRuleKeyword
       UpdateRule          // UpdateRuleKeyword
     ) {FieldUnitList}

   FindSetLeftBitTerm :=
     FindSetLeftBit (
       Source,             // TermArg => Integer
       Result              // Target
     ) => Integer

   FindSetRightBitTerm :=
     FindSetRightBit (
       Source,             // TermArg => Integer
       Result              // Target
     ) => Integer

   ForTerm :=
     For (
       Initialize,         // Nothing \| TermArg => ComputationalData
       Predicate,          // Nothing \| TermArg => ComputationalData
       Update              // Nothing \| TermArg => ComputationalData
     ) {TermList}

   FprintfTerm :=
     Fprintf (
       TermArg,
       String ,
       PrintfArgList
     ) => String

   FromBCDTerm :=
     FromBCD (
       BCDValue,           // TermArg => Integer
       Result              // Target
     ) => Integer

   FunctionTerm :=
     Function (
       FunctionName,       // NameString
       ReturnType,         // Nothing \| ParameterTypePackage
       ParameterTypes      // Nothing \| ParameterTypesPackage
     ) {TermList}

   IfTerm :=
     If (
       Predicate           // TermArg => Integer
     ) {TermList}

   IncludeTerm :=
     Include (
       FilePathName        // StringData
     )

   IncSymbolicTerm :=
     Addend                // SuperName => Integer
     ++
     => Integer

   IncTerm :=
     Increment (
       Addend // SuperName
     ) => Integer

   IndexFieldTerm :=
     IndexField (
       IndexName,          // NameString => FieldUnit
       DataName,           // NameString => FieldUnit
       AccessType,         // AccessTypeKeyword
       LockRule,           // LockRuleKeyword
       UpdateRule          // UpdateRuleKeyword
     ) {FieldUnitList}

   IndexSymbolicTerm :=
     Source                // TermArg => <string \| buffer \| packageterm>
     [*Index*]             // TermArg => Integer
     => ObjectReference

   IndexTerm :=
     Index (
       Source,             // TermArg => <string \| buffer \| packageterm>
       Index,              // TermArg => Integer
       Destination         // Target
     ) => ObjectReference

   LAndSymbolicTerm :=
     Source1               // TermArg => Integer
     &&
     Source2               // TermArg => Integer
     => Boolean

   LAndTerm :=
     LAnd (
       Source1,            // TermArg => Integer
       Source2             // TermArg => Integer
     ) => Boolean

   LEqualSymbolicTerm :=
     Source1               // TermArg => ComputationalData
     ==
     Source2               // TermArg => ComputationalData
     => Boolean

   LEqualTerm :=
     LEqual (
       Source1,            // TermArg => ComputationalData
       Source2             // TermArg => ComputationalData
     ) => Boolean

   LGreaterEqualSymbolicTerm :=
     Source1               // TermArg => ComputationalData
     >=
     Source2               // TermArg => ComputationalData
     => Boolean

   LGreaterEqualTerm :=
     LGreaterEqual (
       Source1,            // TermArg => ComputationalData
       Source2             // TermArg => ComputationalData
     ) => Boolean

   LGreaterSymbolicTerm :=
     Source1               // TermArg => ComputationalData
     >
     Source2               // TermArg => ComputationalData
     => Boolean

   LGreaterTerm :=
     LGreater (
       Source1,            // TermArg => ComputationalData
       Source2 // TermArg => ComputationalData
     ) => Boolean

   LLessEqualSymbolicTerm :=
     Source1               // TermArg => ComputationalData
     <=
     Source2               // TermArg => ComputationalData
     => Boolean

   LLessEqualTerm :=
     LLessEqual (
       Source1,            // TermArg => ComputationalData
       Source2             // TermArg => ComputationalData
     ) => Boolean

   LLessSymbolicTerm :=
     Source1               // TermArg => ComputationalData
     <
     Source2               // TermArg => ComputationalData
     => Boolean

   LLessTerm :=
     LLess (
       Source1,            // TermArg => ComputationalData
       Source2             // TermArg => ComputationalData
     ) => Boolean

   LNotEqualTerm :=
     LNotEqual (
       Source1,            // TermArg => ComputationalData
       Source2             // TermArg => ComputationalData
     ) => Boolean

   LNotEqualSymbolicTerm :=
     Source1               // TermArg => ComputationalData
     !=
     Source2               // TermArg => ComputationalData
     => Boolean

   LNotSymbolicTerm :=
     !
     Source                // TermArg => Integer
     => Boolean

   LNotTerm :=
     LNot (
       Source,             // TermArg => Integer
     ) => Boolean

   LOrSymbolicTerm :=
     Source1               // TermArg => Integer
     ||
     Source2               // TermArg => Integer
     => Boolean

   LoadTableTerm :=
     LoadTable (
       SignatureString,      // TermArg => String
       OemIDString,          // TermArg => String
       OemTableIDString,     // TermArg => String
       RootPathString,       // Nothing \| TermArg => String
       ParameterPathString,  // Nothing \| TermArg => String
       ParameterData         // Nothing \| TermArg => DataRefObject
     ) => DDBHandle

   LoadTerm :=
     Load (
       Object,               // NameString
       DDBHandle             // SuperName
     )

   LocalTerm :=
     Local0 \| Local1 \| Local2 \| Local3 \| Local4 \| Local5 \| Local6 \| Local7

   LOrTerm :=
     LOr (
       Source1,              // TermArg => Integer
       Source2               // TermArg => Integer
     ) => Boolean

   MatchTerm :=
     Match (
       SearchPackage,        // TermArg => Package
       Op1,                  // MatchOpKeyword
       MatchObject1,         // TermArg => ComputationalData
       Op2,                  // MatchOpKeyword
       MatchObject2,         // TermArg => ComputationalData
       StartIndex            // TermArg => Integer
     ) => <ones \| integer>

   MethodTerm :=
     Method (
       MethodName,           // NameString
       NumArgs,              // Nothing \| ByteConstExpr
       SerializeRule,        // Nothing \| SerializeRuleKeyword
       SyncLevel,            // Nothing \| ByteConstExpr
       ReturnType,           // Nothing \| ParameterTypePackage
      ParameterTypes         // Nothing \| ParameterTypesPackage
     ) {TermList}

   MidTerm :=
     Mid (
       Source,               // TermArg => <buffer \| string>
       Index,                // TermArg => Integer
       Length,               // TermArg => Integer
       Result                // Target
     ) => <buffer \| string>

 
   ModCompoundTerm :=
     Dividend-Result         // TermArg => Integer => Target
     %=
     Divisor                 // TermArg => Integer
     => Integer

   ModSymbolicTerm :=
     Dividend                // TermArg => Integer
     %
     Divisor                 // TermArg => Integer
     => Integer

   ModTerm :=
     Mod (
       Dividend,             // TermArg => Integer
       Divisor,              // TermArg => Integer
       Result                // Target
     ) => Integer            // Returns Result

   MultiplyCompoundTerm :=
     Multiplicand-Result     // TermArg => Integer => Target
     *=
     Multiplier              // TermArg => Integer
     => Integer

   MultiplySymbolicTerm :=
     Multiplicand            // TermArg => Integer
     *
     Multiplier              // TermArg => Integer
     => Integer

   MultiplyTerm :=
     Multiply (
       Multiplicand,         // TermArg => Integer
       Multiplier,           // TermArg => Integer
       Result                // Target
     ) => Integer

   MutexTerm :=
     Mutex (
       MutexName,            // NameString
       SyncLevel             // ByteConstExpr
     )

   NameTerm :=
     Name (
       ObjectName,           // NameString
       Object                // DataObject
     )

   NAndTerm :=
     NAnd (
       Source1,              // TermArg => Integer
       Source2,              // TermArg => Integer
       Result                // Target
     ) => Integer

   NoOpTerm :=
     NoOp

   NOrTerm :=
     NOr (
       Source1,              // TermArg => Integer
       Source2,              // TermArg => Integer
       Result                // Target
     ) => Integer

   NotifyTerm :=
     Notify (
       Object,               // SuperName => <thermalzone \| processor \| device>
       NotificationValue     // TermArg => Integer
     )

   NotSymbolicTerm :=
     ~
     Source                  // TermArg => Integer
     => Integer

   NotTerm :=
     Not (
       Source,               // TermArg => Integer
       Result                // Target
     ) => Integer

   ObjectTypeTerm :=
     ObjectType (
       Object                // NameString \| ArgTerm \| LocalTerm \| DebugTerm \|
                             // RefOfTerm \| DerefOfTerm \| IndexTerm
     ) => Integer

   OffsetTerm :=
     Offset (
       ByteOffset // IntegerData
     )

   OpRegionTerm :=
     OperationRegion (
       RegionName,           // NameString
       RegionSpace,          // RegionSpaceKeyword
       Offset,               // TermArg => Integer
       Length                // TermArg => Integer
     )

   OrCompoundTerm :=
     Source1-Result          // TermArg => Integer => Target
     |=
     Source2                 // TermArg => Integer
     => Integer

   OrSymbolicTerm :=
     Source1                 // TermArg => Integer
     |
     Source2                 // TermArg => Integer
     => Integer

   OrTerm :=
     Or (
       Source1,              // TermArg => Integer
       Source2,              // TermArg => Integer
       Result                // Target
     ) => Integer

   PackageTerm :=
     Package (
       NumElements           // Nothing \| ByteConstExpr \| TermArg => Integer
     ) {PackageList} => Package

   PLDKeyword :=
     PLD_Revision \| PLD_IgnoreColor \| PLD_Red \| PLD_Green \| PLD_Blue \|
     PLD_Width \| PLD_Height \| PLD_UserVisible \| PLD_Dock \| PLD_Lid \| PLD_Panel \|
     PLD_VerticalPosition \| PLD_HorizontalPosition \| PLD_Shape \|
     PLD_GroupOrientation \| PLD_GroupToken \| PLD_GroupPosition \| PLD_Bay
     PLD_Ejectable \| PLD_EjectRequired \| PLD_CabinetNumber

   PLDKeywordList :=
     PLDKeyword = StringData \| PLDKeyword = IntegerData \|
     PLDKeyword = StringData, PLDKeywordList, PLDKeyword = IntegerData, PLDKeywordList

   PowerResTerm :=
     PowerResource (
       ResourceName,         // NameString
       SystemLevel,          // ByteConstExpr
       ResourceOrder         // WordConstExpr
     ) {TermList}

   PrintfArgList :=
     TermArg \| TermArg , PrintfArgList

   PrintfTerm :=
     Printf (
       String,
       PrintfArgList
     ) => String

   ProcessorTerm :=
     Processor (
       ProcessorName,        // NameString
       ProcessorID,          // ByteConstExpr
       PBlockAddress,        // DWordConstExpr \| Nothing (=0)
       PblockLength          // ByteConstExpr \| Nothing (=0)
     ) {TermList}

   RawDataBufferTerm :=
     RawDataBuffer (
       BuffSize              // Nothing \| WordConst
     ) { ByteList} => RawDataBuffer

   RefOfTerm :=
     RefOf (
       Source                // NameString \| ArgTerm \| LocalTerm \| DerefOfTerm
     ) => ObjectReference

   ReleaseTerm :=
     Release (
       SyncObject            // SuperName
     )

   ResetTerm :=
     Reset (
       SyncObject            // SuperName
     )

   ReturnTerm :=
     Return (
       Arg                   // Nothing \| TermArg => DataRefObject
     )

   ScopeTerm :=
     Scope (
       Location              // NameString
     ) {TermList}

   ShiftLeftCompoundTerm :=
     Source-Result           // TermArg => Integer => Target
     <<=
     ShiftCount              // TermArg => Integer
     => Integer

   ShiftLeftSymbolicTerm :=
     Source                  // TermArg => Integer
     <<
     ShiftCount              // TermArg => Integer
     => Integer
	 
   ShiftLeftTerm :=
     ShiftLeft (
       Source,               // TermArg => Integer
       ShiftCount,           // TermArg => Integer
       Result                // Target
     ) => Integer

   ShiftRightCompoundTerm :=
     Source-Result           // TermArg => Integer => Target
     >>=
     ShiftCount              // TermArg => Integer
     => Integer

   ShiftRightSymbolicTerm :=
     Source                  // TermArg => Integer
     >>
     ShiftCount              // TermArg => Integer
     => Integer

   ShiftRightTerm :=
     ShiftRight (
       Source,               // TermArg => Integer
       ShiftCount,           // TermArg => Integer
       Result                // Target
     ) => Integer

   SignalTerm :=
     Signal (
       SyncObject            // SuperName
     )

   SizeOfTerm :=
     SizeOf (
       DataObject            // SuperName => <string \| buffer \| package>
     ) => Integer

   SleepTerm :=
     Sleep (
       MilliSeconds          // TermArg => Integer
     )

   StallTerm :=
     Stall (
       MicroSeconds          // TermArg => Integer
     )

   StoreSymbolicTerm :=
     Destination             // SuperName
     =
     Source                  // TermArg => DataRefObject
     => DataRefObject

   StoreTerm :=
     Store (
       Source,               // TermArg => DataRefObject
       Destination           // SuperName
     ) => DataRefObject

   SubtractCompoundTerm :=
     Minuend-Result          // TermArg => Integer => Target
     -=
     Subtrahend              // TermArg => Integer
     => Integer
	 
   SubtractSymbolicTerm :=
     Minuend                 // TermArg => Integer
     Subtrahend              // TermArg => Integer
     => Integer

   SubtractTerm :=
     Subtract (
       Minuend,              // TermArg => Integer
       Subtrahend,           // TermArg => Integer
       Result                // Target
     ) => Integer

   SwitchTerm :=
     Switch (
       Predicate // TermArg => ComputationalData
     ) {CaseTermList}
   
   ThermalZoneTerm :=
     ThermalZone (
       ThermalZoneName       // NameString
     ) {TermList}
   
   TimerTerm :=
     Timer => Integer
   
   ToBCDTerm :=
     ToBCD (
       Value,                // TermArg => Integer
       Result                // Target
     ) => Integer

   ToBufferTerm :=
     ToBuffer (
       Data,                 // TermArg => ComputationalData
       Result                // Target
     ) => ComputationalData

   ToDecimalStringTerm :=
     ToDecimalString (
       Data,                 // TermArg => ComputationalData
       Result                // Target
     ) => String

   ToHexStringTerm :=
     ToHexString (
       Data,                 // TermArg => ComputationalData
       Result                // Target
     ) => String

   ToIntegerTerm :=
     ToInteger (
       Data,                 // TermArg => ComputationalData
       Result                // Target
     ) => Integer

   ToPLDTerm :=
     ToPLD (
       PLDKeywordList
     ) => Buffer

   ToStringTerm :=
     ToString (
       Source,               // TermArg => Buffer
       Length,               // Nothing \| TermArg => Integer
       Result                // Target
     ) => String

   ToUUIDTerm :=
     ToUUID (
       String                // StringData
     ) => Buffer

   UnicodeTerm :=
     Unicode (
       String                // StringData
     ) => Buffer

   UnloadTerm :=
     Unload (
       DDBHandle             // SuperName
     )

   WaitTerm :=
     Wait (
       SyncObject,           // SuperName => Event
       TimeoutValue          // TermArg => Integer
     ) => Boolean            // True means timed-out

   WhileTerm :=
     While (
       Predicate             // TermArg => Integer
     ) {TermList}

   XorCompoundTerm :=
     Source1-Result          // TermArg => Integer => Target
     ^=
     Source2                 // TermArg => Integer
     => Integer

   XorSymbolicTerm :=
     Source1                 // TermArg => Integer
     ^
     Source2                 // TermArg => Integer
     => Integer

   XOrTerm :=
     XOr (
       Source1,              // TermArg => Integer
       Source2,              // TermArg => Integer
       Result                // Target
     ) => Integer


.. _asl-parameter-keyword-terms:

ASL Parameter Keyword Terms
#############################

.. code-block::

   AccessAttribKeyword :=
     AttribQuick \| AttribSendReceive \| AttribByte \| AttribBytes (n) \| AttribRawBytes (n) \|
     AttribRawProcessBytes (n) \| AttribWord \| AttribBlock \|AttribProcessCall \|
     AttribBlockProcessCall // Note: Used for SMBus and GenericSerialBus BufferAcc only \|

   AccessTypeKeyword :=
     AnyAcc \| ByteAcc \| WordAcc \| DWordAcc \| QWordAcc \| BufferAcc

   AddressKeyword :=
     AddressRangeMemory \| AddressRangeReserved \| AddressRangeNVS \| AddressRangeACPI

   AddressSpaceKeyword :=
     RegionSpaceKeyword \| FFixedHW

   AddressingModeKeyword :=
     AddressingMode7Bit \| AddressingMode10Bit

   ByteLengthKeyword :=
     DataBitsFive \| DataBitsSix \| DataBitsSeven \| DataBitsEight \| DataBitsNine

   BusMasterKeyword :=
     BusMaster \| NotBusMaster

   ClockPhaseKeyword :=
     ClockPhaseFirst \| ClockPhaseSecond

   ClockPolarityKeyword :=
     ClockPolarityLow \| ClockPolarityHigh

   DecodeKeyword :=
     SubDecode \| PosDecode

   EndianKeyword :=
     BigEndianing \| LittleEndian

   ExtendedAccessAttribKeyword :=
     AttribBytes \| AttribRawBytes \| AttribRawProcessBytes
     // Note: Used for GenericSerialBus BufferAcc only.

   FlowControlKeyword :=
     FlowControlNone \| FlowControlXon \| FlowControlHardware

   InterruptTypeKeyword :=
     Edge \| Level

   InterruptLevel :=
     ActiveHigh \| ActiveLow

   InterruptLevelKeyword :=
     ActiveHigh \| ActiveLow \| ActiveBoth

   IODecodeKeyword :=
     Decode16 \| Decode10

   IoRestrictionKeyword :=
     IoRestrictionNone \| IoRestrictionInputOnly \| IoRestrictionOutputOnly \| IoRestrictionNoneAndPreserve

   LockRuleKeyword :=
     Lock \| NoLock

   MatchOpKeyword :=
     MTR \| MEQ \| MLE \| MLT \| MGE \| MGT

   MaxKeyword :=
     MaxFixed \| MaxNotFixed

   MemTypeKeyword :=
     Cacheable \| WriteCombining \| Prefetchable \| NonCacheable

   MinKeyword :=
     MinFixed \| MinNotFixed

   ObjectTypeKeyword :=
     UnknownObj \| IntObj \| StrObj \| BuffObj \| PkgObj \| FieldUnitObj \| DeviceObj \| 
	 EventObj \| MethodObj \| MutexObj \| OpRegionObj \| PowerResObj \| ProcessorObj \|
     ThermalZoneObj \| BuffFieldObj \| DDBHandleObj

   ParityKeyword :=
     ParityTypeNone \| ParityTypeSpace \| ParityTypeMark \| ParityTypeOdd \| ParityTypeEven

   PinConfigKeyword :=
     PullDefault \| PullUp \| PullDown \| PullNone

   PolarityKeyword :=
     PolarityHigh \| PolarityLow

   RangeTypeKeyword :=
     ISAOnlyRanges \| NonISAOnlyRanges \| EntireRange

   ReadWriteKeyword :=
     ReadWrite \| ReadOnly

   RegionSpaceKeyword :=
     SystemIO \| SystemMemory \| PCI_Config \| EmbeddedControl \| SMBus \| SystemCMOS \|
     PciBarTarget \| IPMI \| GeneralPurposeIO \| GenericSerialBus \| PCC

   ResourceTypeKeyword :=
     ResourceConsumer \| ResourceProducer

   SerializeRuleKeyword :=
     Serialized \| NotSerialized

   ShareTypeKeyword :=
     Shared \| Exclusive \| SharedAndWake \| ExclusiveAndWake

   SlaveModeKeyword :=
     ControllerInitiated \| DeviceInitiated

   StopBitsKeyword :=
      StopBitsZero \| StopBitsOne \| StopBitsOnePlusHalf \| StopBitsTwo

   TransferWidthKeyword :=
     Width8Bit \| Width16Bit \| Width32Bit \| Width64Bit \| Width128Bit \| Width256Bit

   TranslationKeyword :=
     SparseTranslation \| DenseTranslation

   TypeKeyword :=
     TypeTranslation \| TypeStatic

   UpdateRuleKeyword :=
     Preserve \| WriteAsOnes \| WriteAsZeros

   UserDefRegionSpace :=
     IntegerData => 0x80 - 0xFF

   XferTypeKeyword :=
     Transfer8 \| Transfer16 \| Transfer8_16

   WireModeKeyword :=
     ThreeWireMode \| FourWireMode


.. _asl-resource-template-terms:

ASL Resource Template Terms
############################

.. code-block:: 

   ResourceMacroList :=
     Nothing \| <resourcemacroterm resourcemacrolist>

   ResourceMacroTerm := 
     DMATerm \| DWordIOTerm \| DWordMemoryTerm \| DWordSpaceTerm \| EndDependentFnTerm \| ExtendedIOTerm \| 
     ExtendedMemoryTerm \| ExtendedSpaceTerm \| FixedDMATerm \| FixedIOTerm \| GpioIntTerm \| GpioIOTerm \| 
     I2CSerialBusTerm \| InterruptTerm \| IOTerm \| IRQNoFlagsTerm \| IRQTerm \| Memory24Term \| Memory32FixedTerm \| 
     Memory32Term \| PinConfigTerm \| PinFunctionTerm \| PinGroupTerm \| PinGroupConfigTerm \| PinGroupFunctionTerm \| 
     QWordIOTerm \| QWordMemoryTerm \| QWordSpaceTerm \| RegisterTerm \| SPISerialBusTerm \| StartDependentFnTerm \| 
     StartDependentFnNoPriTerm \| UARTSerialBusTerm \| VendorLongTerm \| VendorShortTerm \| WordBusNumberTerm \| 
     WordIOTerm \| WordSpaceTerm
 
   DMATerm :=
     DMA (
       DMAType,              // DMATypeKeyword (_TYP)
       BusMaster,            // BusMasterKeyword (_BM)
       XferType,             // XferTypeKeyword (_SIZ)
       DescriptorName        // Nothing \| NameString
     ) {ByteList}            // List of channels (0-7 bytes)

   DWordIOTerm :=
     DWordIO (
       ResourceUsage,        // Nothing (ResourceConsumer)\| ResourceTypeKeyword
       MinType,              // Nothing (MinNotFixed) \| MinKeyword (_MIF)
       MaxType,              // Nothing (MaxNotFixed) \| MaxKeyword (_MAF)
       Decode,               // Nothing (PosDecode) \| DecodeKeyword (_DEC)
       RangeType,            // Nothing (EntireRange) \| RangeTypeKeyword (_RNG)
       AddressGranularity,   // DWordConstExpr (_GRA)
       MinAddress,           // DWordConstExpr (_MIN)
       MaxAddress,           // DWordConstExpr (_MAX)
       AddressTranslation,   // DWordConstExpr (_TRA)
       AddressLength,        // DWordConstExpr (_LEN)
       ResourceSourceIndex,  // Nothing \| ByteConstExpr
       ResourceSource,       // Nothing \| StringData
       DescriptorName,       // Nothing \| NameString
       TranslationType,      // Nothing \| TypeKeyword (_TTP)
       TranslationDensity    // Nothing \| TranslationKeyword (_TRS)
     )

   DWordMemoryTerm :=
     DWordMemory (
       ResourceUsage,        // Nothing (ResourceConsumer)\| ResourceTypeKeyword
       Decode,               // Nothing (PosDecode) \| DecodeKeyword (_DEC)
       MinType,              // Nothing (MinNotFixed) \| MinKeyword (_MIF)
       MaxType,              // Nothing (MaxNotFixed) \| MaxKeyword (_MAF)
       MemType,              // Nothing (NonCacheable) \| MemTypeKeyword (_MEM)
       ReadWriteType,        // ReadWriteKeyword (_RW)
       AddressGranularity,   // DWordConstExpr (_GRA)
       MinAddress,           // DWordConstExpr (_MIN)
       MaxAddress,           // DWordConstExpr (_MAX)
       AddressTranslation,   // DWordConstExpr (_TRA)
       AddressLength,        // DWordConstExpr (_LEN)
       ResourceSourceIndex,  // Nothing \| ByteConstExpr
       ResourceSource,       // Nothing \| StringData
       DescriptorName,       // Nothing \| NameString
       MemoryRangeType,      // Nothing \| AddressKeyword (_MTP)
       TranslationType       // Nothing \| TypeKeyword (_TTP)
     )

   DWordSpaceTerm :=
     DWordSpace (
       ResourceType,         // ByteConstExpr (_RT), 0xC0 - 0xFF
       ResourceUsage,        // Nothing (ResourceConsumer)\| ResourceTypeKeyword
       Decode,               // Nothing (PosDecode) \| DecodeKeyword (_DEC)
       MinType,              // Nothing (MinNotFixed) \| MinKeyword (_MIF)
       MaxType,              // Nothing (MaxNotFixed) \| MaxKeyword (_MAF)
       TypeSpecificFlags,    // ByteConstExpr (_TSF)
       AddressGranularity,   // DWordConstExpr (_GRA)
       MinAddress,           // DWordConstExpr (_MIN)
       MaxAddress,           // DWordConstExpr (_MAX)
       AddressTranslation,   // DWordConstExpr (_TRA)
       AddressLength,        // DWordConstExpr (_LEN)
       ResourceSourceIndex,  // Nothing \| ByteConstExpr
      ResourceSource,        // Nothing \| StringData
       DescriptorName        // Nothing \| NameString
     )

   EndDependentFnTerm :=
     EndDependentFn ()

   ExtendedIOTerm :=
     ExtendedIO (
       ResourceUsage,          // Nothing (ResourceConsumer)\| ResourceTypeKeyword
       MinType,                // Nothing (MinNotFixed) \| MinKeyword (_MIF)
       MaxType,                // Nothing (MaxNotFixed) \| MaxKeyword (_MAF)
       Decode,                 // Nothing (PosDecode) \| DecodeKeyword (_DEC)
       RangeType,              // Nothing (EntireRange) \| RangeTypeKeyword (_RNG)
       AddressGranularity,     // QWordConstExpr (_GRA)
       MinAddress,             // QWordConstExpr (_MIN)
       MaxAddress,             // QWordConstExpr (_MAX)
       AddressTranslation,     // QWordConstExpr (_TRA)
       AddressLength,          // QWordConstExpr (_LEN)
       TypeSpecificAttributes, // Nothing \| QWordConstExpr
       DescriptorName,         // Nothing \| NameString
       TranslationType,        // Nothing \| TypeKeyword (_TTP)
       TranslationDensity      // Nothing \| TranslationKeyword (_TRS)
     )

   ExtendedMemoryTerm :=
     ExtendedMemory (
       ResourceUsage,          // Nothing (ResourceConsumer)\| ResourceTypeKeyword
       Decode,                 // Nothing (PosDecode) \| DecodeKeyword (_DEC)
       MinType,                // Nothing (MinNotFixed) \| MinKeyword (_MIF)
       MaxType,                // Nothing (MaxNotFixed) \| MaxKeyword (_MAF)
       MemType,                // Nothing (NonCacheable) \| MemTypeKeyword (_MEM)
       ReadWriteType,          // ReadWriteKeyword (_RW)
       AddressGranularity,     // QWordConstExpr (_GRA)
       MinAddress,             // QWordConstExpr (_MIN)
       MaxAddress,             // QWordConstExpr (_MAX)
       AddressTranslation,     // QWordConstExpr (_TRA)
       AddressLength,          // QWordConstExpr (_LEN)
       TypeSpecificAttributes, // Nothing \| QWordConstExpr
       DescriptorName,         // Nothing \| NameString
       MemoryRangeType,        // Nothing \| AddressKeyword (_MTP)
       TranslationType         // Nothing \| TypeKeyword (_TTP)
     )

   ExtendedSpaceTerm :=
     ExtendedSpace (
       ResourceType,           // ByteConstExpr (_RT), 0xC0 - 0xFF
       ResourceUsage,          // Nothing (ResourceConsumer)\| ResourceTypeKeyword
       Decode,                 // Nothing (PosDecode) \| DecodeKeyword (_DEC)
       MinType,                // Nothing (MinNotFixed) \| MinKeyword (_MIF)
       MaxType,                // Nothing (MaxNotFixed) \| MaxKeyword (_MAF)
       TypeSpecificFlags,      // ByteConstExpr (_TSF)
       AddressGranularity,     // QWordConstExpr (_GRA)
       MinAddress,             // QWordConstExpr (_MIN)
       MaxAddress,             // QWordConstExpr (_MAX)
       AddressTranslation,     // QWordConstExpr (_TRA)
       AddressLength,          // QWordConstExpr (_LEN)
       TypeSpecificAttributes, // Nothing \| QWordConstExpr (_ATT)
       DescriptorName          // Nothing \| NameString
     )

   FixedDMATerm :=
     FixedDMA (
       DMAReq,                 //WordConstExpr (_DMA)
       Channel,                //WordConstExpr (_TYP)
       XferWidth,              //Nothing (Width32Bit) \| TransferWidthKeyword (_SIZ)
       DescriptorName,         //Nothing \| NameString
     )

   FixedIOTerm :=
     FixedIO (
       AddressBase,            // WordConstExpr (_BAS)
       RangeLength,            // ByteConstExpr (_LEN)
       DescriptorName          // Nothing \| NameString
     )

   GpioIntTerm :=
     GpioInt (
       InterruptType,          // InterruptTypeKeyword (_MOD)
       InterruptLevel,         // InterruptLevelKeyword (_POL)
       ShareType,              // Nothing (Exclusive) \| ShareTypeKeyword (_SHR)
       PinConfig,              // PinConfigKeyword \| ByteConstExpr (_PPI)
       DeBounceTime            // Nothing \| WordConstExpr (_DBT)
       ResourceSource,         // StringData
       ResourceSourceIndex,    // Nothing (0) \| ByteConstExpr
       ResourceUsage,          // Nothing (ResourceConsumer)\| ResourceTypeKeyword
       DescriptorName,         // Nothing \| NameString
       VendorData              // Nothing \| RawDataBuffer (_VEN)
      ) {DWordList}            // List of GPIO pins (_PIN)

   GpioIOTerm :=
     GpioIO (
       ShareType,              // Nothing (Exclusive) \| ShareTypeKeyword (_SHR)
       PinConfig,              // PinConfigKeyword \| ByteConstExpr (_PPIC)
       DeBounceTime            // Nothing \| WordConstExpr (_DBT)
       DriveStrength           // Nothing \| WordConstExpr (_DRS)
       IORestriction           // Nothing (None) \| IORestrictionKeyword (_IOR)
       ResourceSource,         // StringData
       ResourceSourceIndex,    // Nothing (0) \| ByteConstExpr
       ResourceUsage,          // Nothing (ResourceConsumer)\| ResourceTypeKeyword
       DescriptorName,         // Nothing \| NameString
       VendorData              // Nothing \| RawDataBuffer (_VEN)
     ) {DWordList}             // List of GPIO pins (_PIN)

   I2CSerialBusTerm :=
     I2CSerialBusV2 (
       SlaveAddress,           // WordConstExpr (_ADR)
       SlaveMode,              // Nothing (ControllerInitiated) \| SlaveModeKeyword (_SLV)
       ConnectionSpeed,        // DWordConstExpr (_SPE)
       AddressingMode,         // Nothing (AddressingMode7Bit) \| AddressModeKeyword (_MOD)
       ResourceSource,         // StringData
       ResourceSourceIndex,    // Nothing \| ByteConstExpr
       ResourceUsage,          // Nothing (ResourceConsumer)\| ResourceTypeKeyword
       DescriptorName,         // Nothing \| NameString
       ShareType,              // Nothing (Exclusive) \| ShareTypeKeyword (_SHR)
       VendorData              // Nothing \| RawDataBuffer (_VEN)
     )
	 
   InterruptTerm :=
     Interrupt (
       ResourceType, // Nothing (ResourceConsumer)\| ResourceTypeKeyword
       InterruptType, // InterruptTypeKeyword (_LL, \_HE)
       InterruptLevel, // InterruptLevelKeyword (_LL, \_HE)
       ShareType, // Nothing (Exclusive) ShareTypeKeyword (_SHR)
       ResourceSourceIndex, // Nothing \| ByteConstExpr
       ResourceSource, // Nothing \| StringData
       DescriptorName // Nothing \| NameString
     ) {DWordList} // list of interrupts (_INT)
	 
   IOTerm :=
     IO (
       IODecode, // IODecodeKeyword (_DEC)
       MinAddress, // WordConstExpr (_MIN)
       MaxAddress, // WordConstExpr (_MAX)
       Alignment, // ByteConstExpr (_ALN)
       RangeLength, // ByteConstExpr (_LEN)
       DescriptorName // Nothing \| NameString
     )

   IRQNoFlagsTerm :=
     IRQNoFlags (
       DescriptorName // Nothing \| NameString
     ) {ByteList} // list of interrupts (0-15 bytes)

   IRQTerm :=
     IRQ (
       InterruptType, // InterruptTypeKeyword (_LL, \_HE)
       InterruptLevel, // InterruptLevelKeyword (_LL, \_HE)
       ShareType, // Nothing (Exclusive) \| ShareTypeKeyword (_SHR)
       DescriptorName // Nothing \| NameString
     ) {ByteList} // list of interrupts (0-15 bytes)

   Memory24Term :=
     Memory24 (
       ReadWriteType, // ReadWriteKeyword (_RW)
       MinAddress[23:8], // WordConstExpr (_MIN)
       MaxAddress[23:8], // WordConstExpr (_MAX)
       Alignment, // WordConstExpr (_ALN)
       RangeLength, // WordConstExpr (_LEN)
       DescriptorName // Nothing \| NameString
     )

   Memory32FixedTerm :=
     Memory32Fixed (
       ReadWriteType, // ReadWriteKeyword (_RW)
       AddressBase, // DWordConstExpr (_BAS)
       RangeLength, // DWordConstExpr (_LEN)
       DescriptorName // Nothing \| NameString
     )

   Memory32Term :=
     Memory32 (
       ReadWriteType, // ReadWriteKeyword (_RW)
       MinAddress, // DWordConstExpr (_MIN)
       MaxAddress, // DWordConstExpr (_MAX)
       Alignment, // DWordConstExpr (_ALN)
       RangeLength, // DWordConstExpr (_LEN)
       DescriptorName // Nothing \| NameString
     )

   PinConfigTerm :=
     PinConfig (
       ShareType, // Nothing (Exclusive) \| ShareTypeKeyword (_SHR)
       PinConfigType, // ByteData (_TYP)
       PinConfigValue, // ByteData (_VAL)
       ResourceSource, // StringData
       ResourceSourceIndex, // Nothing (0) \| ByteConstExpr
       ResourceUsage, // Nothing (ResourceConsumer)\| ResourceTypeKeyword
       DescriptorName, // Nothing \| NameString
       VendorData // Nothing \| RawDataBuffer (_VEN)
     ) {DWordList} (_PIN)

   PinFunctionTerm :=
     PinFunction (
       ShareType, // Nothing (Exclusive) \| ShareTypeKeyword (_SHR)
       PinPullConfiguration, // PinConfigKeyword \| ByteConstExpr (_PPI)
       FunctionNumber, // WordData
       ResourceSource, // StringData
       ResourceSourceIndex, // Nothing (0) \| ByteConstExpr
       ResourceUsage, // Nothing (ResourceConsumer)\| ResourceTypeKeyword
       DescriptorName, // Nothing \| NameString
       VendorData // Nothing \| RawDataBuffer (_VEN)
     ) {DWordList} (_PIN)

   PinGroupTerm :=
     PinGroup (
       ResourceLabel, // StringData
       ResourceUsage, // Nothing (ResourceConsumer)\| ResourceTypeKeyword
       DescriptorName, // Nothing \| NameString
       VendorData // Nothing \| RawDataBuffer (_VEN)
     ) {DWordList} (_PIN)

   PinGroupConfigTerm :=
     PinGroupConfig (
       ShareType, // Nothing (Exclusive) \| ShareTypeKeyword (_SHR)
       PinConfigType, // ByteData (_TYP)
       PinConfigValue, // ByteData (_VAL)
       ResourceSource, // StringData
       ResourceSourceIndex, // Nothing (0) \| ByteConstExpr
       ResourceSourceLabel, // StringData
       ResourceUsage, // Nothing (ResourceConsumer)\| ResourceTypeKeyword
       DescriptorName, // Nothing \| NameString
       VendorData // Nothing \| RawDataBuffer (_VEN)
	 )

   PinGroupFunctionTerm :=
     PinGroupFunction (
       ShareType, // Nothing (Exclusive) \| ShareTypeKeyword (_SHR)
       FunctionNumber, // WordData (_FUN)
       ResourceSource, // StringData
       ResourceSourceIndex, // Nothing (0) \| ByteConstExpr
       ResourceSourceLabel, // StringData
       ResourceUsage, // Nothing (ResourceConsumer)\| ResourceTypeKeyword
       DescriptorName, // Nothing \| NameString
       VendorData // Nothing \| RawDataBuffer (_VEN)
	 )

   QWordIOTerm :=
     QWordIO (
       ResourceUsage, // Nothing (ResourceConsumer)\| ResourceTypeKeyword
       MinType, // Nothing (MinNotFixed) \| MinKeyword (_MIF)
       MaxType, // Nothing (MaxNotFixed) \| MaxKeyword (_MAF)
       Decode, // Nothing (PosDecode) \| DecodeKeyword (_DEC)
       RangeType, // Nothing (EntireRange) \| RangeTypeKeyword (_RNG)
       AddressGranularity, // QWordConstExpr (_GRA)
       MinAddress, // QWordConstExpr (_MIN)
       MaxAddress, // QWordConstExpr (_MAX)
       AddressTranslation, // QWordConstExpr (_TRA)
       AddressLength, // QWordConstExpr (_LEN)
       ResourceSourceIndex, // Nothing \| ByteConstExpr
       ResourceSource, // Nothing \| StringData
       DescriptorName, // Nothing \| NameString
       TranslationType, // Nothing \| TypeKeyword (_TTP)
       TranslationDensity // Nothing \| TranslationKeyword (_TRS)
     )

   QWordMemoryTerm :=
     QWordMemory (
       ResourceUsage, // Nothing (ResourceConsumer)\| ResourceTypeKeyword
       Decode, // Nothing (PosDecode) \| DecodeKeyword (_DEC)
       MinType, // Nothing (MinNotFixed) \| MinKeyword (_MIF)
       MaxType, // Nothing (MaxNotFixed) \| MaxKeyword (_MAF)
       MemType, // Nothing (NonCacheable) \| MemTypeKeyword (_MEM)
       ReadWriteType, // ReadWriteKeyword (_RW)
       AddressGranularity, // QWordConstExpr (_GRA)
       MinAddress, // QWordConstExpr (_MIN)
       MaxAddress, // QWordConstExpr (_MAX)
       AddressTranslation, // QWordConstExpr (_TRA)
       AddressLength, // QWordConstExpr (_LEN)
       ResourceSourceIndex, // Nothing \| ByteConstExpr
       ResourceSource, // Nothing \| StringData
       DescriptorName, // Nothing \| NameString
       MemoryRangeType, // Nothing \| AddressKeyword (_MTP)
       TranslationType // Nothing \| TypeKeyword (_TTP)
     )

   QWordSpaceTerm :=
     QWordSpace (
       ResourceType, // ByteConstExpr (_RT), 0xC0 - 0xFF
       ResourceUsage, // Nothing (ResourceConsumer)\| ResourceTypeKeyword
       Decode, // Nothing (PosDecode) \| DecodeKeyword (_DEC)
       MinType, // Nothing (MinNotFixed) \| MinKeyword (_MIF)
       MaxType, // Nothing (MaxNotFixed) \| MaxKeyword (_MAF)
       TypeSpecificFlags, // ByteConstExpr (_TSF)
       AddressGranularity, // QWordConstExpr (_GRA)
       MinAddress, // QWordConstExpr (_MIN)
       MaxAddress, // QWordConstExpr (_MAX)
       AddressTranslation, // QWordConstExpr (_TRA)
       AddressLength, // QWordConstExpr (_LEN)
       ResourceSourceIndex, // Nothing \| ByteConstExpr
       ResourceSource, // Nothing \| StringData
       DescriptorName // Nothing \| NameString
     )

   RawDataBufferTerm :=
     RawDataBuffer (
       (BuffSize) // Nothing \| Integer
     ) {ByteList} => ByteList

   RegisterTerm :=
     Register (
       AddressSpaceID, // AddressSpaceKeyword (_ASI)
       RegisterBitWidth, // ByteConstExpr (_RBW)
       RegisterOffset, // ByteConstExpr (_RBO)
       RegisterAddress, // QWordConstExpr (_ADR)
       AccessSize, // ByteConstExpr (_ASZ)
       DescriptorName // Nothing \| NameString
     )

   SPISerialBusTerm :=
     SPISerialBusV2 (
       DeviceSelection, // WordConstExpr (_ADR)
       DeviceSelectionPolarity, // Nothing (PolarityLow) \|
       DevicePolarityKeyword (_DPL)
       WireMode, // Nothing (FourWireMode) \| WireModeKeyword (_MOD)
       DataBitLength, // ByteConstExpr (_LEN)
       SlaveMode, // Nothing (ControllerInitiated) \| SlaveModeKeyword (_SLV)
       ConnectionSpeed, // DWordConstExpr (_SPE)
       ClockPolarity, // ClockPolarityKeyword (_POL)
       ClockPhase, // ClockPhaseKeyword (_PHA)
       ResourceSource, // StringData
       ResourceSourceIndex, // Nothing \| ByteConstExpr
       ResourceUsage, // Nothing (ResourceConsumer)\| ResourceTypeKeyword
       DescriptorName, // Nothing \| NameString
       ShareType, // Nothing (Exclusive) \| ShareTypeKeyword (_SHR)
       VendorData // Nothing \| RawDataBuffer (_VEN)
     )

   StartDependentFnNoPriTerm :=
     StartDependentFnNoPri () {ResourceMacroList}
       StartDependentFnTerm :=
       StartDependentFn (
       CompatPriority, // ByteConstExpr (0-2)
       PerfRobustPriority // ByteConstExpr (0-2)
     ) {ResourceMacroList}

   UARTSerialBusTerm :=
     UARTSerialBusV2(
       Initial BaudRate, // DwordConstExpr (_SPE)
       BitsPerByte, // Nothing (DataBitsEight) \| DataBitsKeyword (_LEN)
       StopBits, // Nothing (StopBitsOne) \| StopBitsKeyword (_STB)
       LinesInUse, // ByteConstExpr (_LIN)
       IsBigEndian, // Nothing (LittleEndian) \| EndianessKeyword (_END)
       Parity, // Nothing (ParityTypeNone) \| ParityTypeKeyword (_PAR)
       FlowControl, // Nothing (FlowControlNone) \| FlowControlKeyword (_FLC)
       ReceiveBufferSize, // WordConstExpr (_RXL)
       TransmitBufferSize, // WordConstExpr (_TXL)
       ResourceSource, // StringData
       ResourceSourceIndex, // Nothing \| ByteConstExpr
       ResourceUsage, // Nothing (ResourceConsumer)\| ResourceTypeKeyword
       DescriptorName, // Nothing \| NameString
       ShareType, // Nothing (Exclusive) \| ShareTypeKeyword (_SHR)
       VendorData // Nothing \| Object (_VEN)
     )

   VendorLongTerm :=
     VendorLong (
       DescriptorName // Nothing \| NameString
     ) {ByteList}

   VendorShortTerm :=
     VendorShort (
       DescriptorName // Nothing \| NameString
     ) {ByteList} // Up to 7 bytes

   WordBusNumberTerm :=
     WordBusNumber (
       ResourceUsage, // Nothing (ResourceConsumer)\| ResourceTypeKeyword
       MinType, // Nothing (MinNotFixed) \| MinKeyword (_MIF)
       MaxType, // Nothing (MaxNotFixed) \| MaxKeyword (_MAF)
       Decode, // Nothing (PosDecode) \| DecodeKeyword (_DEC)
       AddressGranularity, // WordConstExpr (_GRA)
       MinAddress, // WordConstExpr (_MIN)
       MaxAddress, // WordConstExpr (_MAX)
       AddressTranslation, // WordConstExpr (_TRA)
       AddressLength, // WordConstExpr (_LEN)
       ResourceSourceIndex, // Nothing \| ByteConstExpr
       ResourceSource, // Nothing \| StringData
       DescriptorName // Nothing \| NameString
     )

   WordIOTerm :=
     WordIO (
       ResourceUsage, // Nothing (ResourceConsumer)\| ResourceTypeKeyword
       MinType, // Nothing (MinNotFixed) \| MinKeyword (_MIF)
       MaxType, // Nothing (MaxNotFixed) \| MaxKeyword (_MAF)
       Decode, // Nothing (PosDecode) \| DecodeKeyword (_DEC)
       RangeType, // Nothing (EntireRange) \| RangeTypeKeyword (_RNG)
       AddressGranularity, // WordConstExpr (_GRA)
       MinAddress, // WordConstExpr (_MIN)
       MaxAddress, // WordConstExpr (_MAX)
       AddressTranslation, // WordConstExpr (_TRA)
       AddressLength, // WordConstExpr (_LEN)
       ResourceSourceIndex, // Nothing \| ByteConstExpr
       ResourceSource, // Nothing \| StringData
       DescriptorName, // Nothing \| NameString
       TranslationType, // Nothing \| TypeKeyword (_TTP)
       TranslationDensity // Nothing \| TranslationKeyword (_TRS)
     )

   WordSpaceTerm :=
     WordSpace (
       ResourceType, // ByteConstExpr (_RT), 0xC0 - 0xFF
       ResourceUsage, // Nothing (ResourceConsumer)\| ResourceTypeKeyword
       Decode, // Nothing (PosDecode) \| DecodeKeyword (_DEC)
       MinType, // Nothing (MinNotFixed) \| MinKeyword (_MIF)
       MaxType, // Nothing (MaxNotFixed) \| MaxKeyword (_MAF)
       TypeSpecificFlags, // ByteConstExpr (_TSF)
       AddressGranularity, // WordConstExpr (_GRA)
       MinAddress, // WordConstExpr (_MIN)
       MaxAddress, // WordConstExpr (_MAX)
       AddressTranslation, // WordConstExpr (_TRA)
       AddressLength, // WordConstExpr (_LEN)
       ResourceSourceIndex, // Nothing \| ByteConstExpr
       ResourceSource, // Nothing \| StringData
       DescriptorName // Nothing \| NameString
     )

.. <end of file>
