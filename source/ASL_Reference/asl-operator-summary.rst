.. _asl-operator-summary:

ASL Operator Summary
---------------------

.. list-table:: **ASL Operators List**
   :name: asl-operator-summary-list
   :widths: auto

   * - **Operator Name**
     - **Description**
   * - AccessAs
     - Change Field Access
   * - Acquire 
     - Acquire a mutex 
   * - Add 
     - Integer Add
   * - Alias 
     - Define a name alias 
   * - And 
     - Integer Bitwise And 
   * - ArgX 
     - Method argument data objects 
   * - BankField
     - Declare fields in a banked configuration object
   * - Break
     - Continue following the innermost enclosing While
   * - BreakPoint 
     - Used for debugging, stops execution in the debugger 
   * - Buffer 
     - Declare Buffer object 
   * - Case
     - Expression for conditional execution 
   * - Concatenate
     - Concatenate two strings, integers or buffers 
   * - ConcatenateResTemplate
     - Concatenate two resource templates 
   * - CondRefOf
     - Conditional reference to an object 
   * - Connection
     - Declare Field Connection Attributes
   * - Continue
     - Continue innermost enclosing While loop 
   * - CopyObject
     - Copy and existing object 
   * - CreateBitField
     - Declare a bit field object of a buffer object 
   * - CreateByteField 
     - Declare a byte field object of a buffer object 
   * - CreateDWordField
     - Declare a DWord field object of a buffer object
   * - CreateField
     - Declare an arbitrary length bit field of a buffer object 
   * - CreateQWordField
     - Declare a QWord field object of a buffer object 
   * - CreateWordField
     - Declare a Word field object of a buffer object 
   * - DataTableRegion
     - Declare a Data Table Region
   * - Debug
     - Debugger output
   * - Decrement 
     - Decrement an Integer 
   * - Default 
     - Default execution path in Switch()
   * - DefinitionBlock
     - Declare a Definition Block 
   * - DerefOf
     - Dereference an object reference 
   * - Device
     - Declare a bus/device object  
   * - Divide 
     - Integer Divide
   * - DMA
     - DMA Resource Descriptor macro
   * - DWordIO
     - DWord IO Resource Descriptor macro
   * - DWordMemory
     - DWord Memory Resource Descriptor macro
   * - DWordSpace
     - DWord Space Resource Descriptor macro
   * - EisaId
     - EISA ID String to Integer conversion macro  
   * - Else
     - Alternate conditional execution
   * - ElseIf
     - Conditional execution
   * - EndDependentFn
     - End Dependent Function
   * - Event
     - Resource Descriptor macro
   * - ExtendedIO
     - Declare an event synchronization object
   * - ExtendedMemory
     - Extended IO Resource Descriptor macro 
   * - ExtendedSpace
     - Extended Space Resource Descriptor macro
   * - External
     - Declare external objects  
   * - Fatal
     - Fatal error check
   * - Field
     - Declare fields of an operation region object
   * - FindSetLeftBit
     - Index of first least significant bit set 
   * - FindSetRightBit
     - Index of first most significant bit set
   * - FixedDMA
     - Fixed DMA Resource Descriptor macro
   * - FixedIO
     - Fixed I/O Resource Descriptor macro
   * - Fprintf
     - Stores formatted string to a Named Object
   * - FromBCD
     - Convert from BCD to numeric
   * - Function 
     - Declare control method
   * - GpioInt
     - GPIO Interrupt Connection Resource Descriptor macro
   * - GpioIo
     - GPIO I0 Connection Resource Descriptor macro
   * - I2CSerialBusV2
     - I2C Serialbus Connection Resource Descriptor (Version 2) macro
   * - If 
     - Conditional execution 
   * - Include
     - Include another ASL file 
   * - Increment
     - Increment a Integer 
   * - Index
     - Indexed Reference to member object
   * - IndexField 
     - Declare Index/Data Fields 
   * - Interrupt 
     - Interrupt Resource Descriptor macro 
   * - IO
     - IO Resource Descriptor macro
   * - IRQ
     - Interrupt Resource Descriptor macro
   * - IRQNoFlags
     - Short Interrupt Resource Descriptor macro
   * - LAnd
     - Logical And
   * - LEqual
     - Logical Equal
   * - LGreater
     - Logical Greater
   * - LGreaterEqual
     - Logical Not less
   * - LLess
     - Logical Less 
   * - LLessEqual
     - Logical Not greater
   * - LNot
     - Logical Not
   * - LNotEqual
     - Logical Not equal 
   * - Load 
     - Load differentiating definition block 
   * - LoadTable
     - Load Table from RSDT/XSDT
   * - LocalX
     - Method local data objects
   * - LOr
     - Logical Or 
   * - Match
     - Search for match in package array 
   * - Memory24 
     - Memory Resource Descriptor macro
   * - Memory32
     - Memory Resource Descriptor macro
   * - Memory32Fixed
     - Memory Resource Descriptor macro
   * - Method 
     - Declare a control method 
   * - Mid
     - Return a portion of buffer or string 
   * - Mod
     - Integer Modulo
   * - Multiply
     - Integer Multiply
   * - Mutex
     - Declare a mutex synchronization object
   * - Name
     - Declare a Named object
   * - NAnd 
     - Integer Bitwise Nand 
   * - NoOp 
     - No operation
   * - NOr
     - Integer Bitwise Nor
   * - Not
     - Integer Bitwise Not
   * - Notify
     - Notify Object of event
   * - ObjectType
     - Type of object 
   * - Offset
     - Set Field Offset within operation range
   * - One 
     - Constant One Object (1)
   * - Ones
     - Constant Ones Object (-1) 
   * - OperationRegion 
     - Declare an operational region
   * - Or
     - Integer Bitwise Or
   * - Package 
     - Declare a package object
   * - PowerResource 
     - Declare a power resource object
   * - Printf
     - Stores formatted string to Debug Object 
   * - Processor
     - Declare a processor package
   * - QWordIO
     - QWord IO Resource Descriptor macro
   * - QWordMemory 
     - QWord Memory Resource Descriptor macro
   * - QWordSpace
     - Qword Space Resource Descriptor macro  
   * - RawDataBuffer
     - Declare a RawDataBuffer
   * - RefOf
     - Create Reference to an object
   * - Register
     - Generic register Resource Descriptor macro 
   * - Release
     - Release a synchronization object 
   * - Reset
     - Reset a synchronization object 
   * - ResourceTemplate
     - Resource to buffer conversion macro
   * - Return
     - Return from method execution
   * - Revision
     - Constant revision object
   * - Scope
     - Open named scope
   * - ShiftLeft
     - Integer shift value left
   * - ShiftRight
     - Integer shift value right
   * - Signal
     - Signal a synchronization object
   * - SizeOf
     - Get the size of a buffer, string, or package 
   * - Sleep
     - Sleep n milliseconds (yields the processor) 
   * - SPISerialbusV2
     - SPI Serialbus Connection Resource Descritor (Version 2) macro 
   * - Stall
     - Delay n microseconds (does not yield the processor)
   * - StartDependentFn
     - Start Dependent Function Resource Descriptor macro
   * - StartDependentFnNoPri
     - Start Dependent Function Resource Descriptor macro
   * - Store
     - Store object Integer
   * - Subtract
     - Subtract
   * - Switch
     - Select code to execute based on expression value 
   * - ThermalZone
     - Declare a thermal zone package.
   * - Timer
     - Get 64-bit timer value
   * - ToBCD  
     - Convert Integer to BCD
   * - ToBuffer
     - Convert data type to buffer 
   * - ToDecimalString
     - Convert data type to decimal string
   * - ToHexString
     - Convert data type to hexadecimal string 
   * - ToInteger
     - Convert data type to integer 
   * - ToPLD
     - Converts a PLD Keyword List into a _PLD buffer
   * - ToString
     - Copy ASCII string from buffer
   * - ToUUID
     - Convert ASCII string to UUID
   * - Unicode
     - String to Unicode conversion macro
   * - UARTSerialBusV2
     - UART SerialBus Connection Resource Descriptor (version2) macro
   * - VendorLong 
     - Vendor Resource Descriptor 
   * - VendorShort
     - Vendor Resource Descriptor
   * - Wait 
     - Wait on an Event
   * - While
     - Conditional loop
   * - WordBusNumber
     - Word Bus number Resource Descriptor macro
   * - WordIO
     - Word IO Resource Descriptor macro
   * - WordSpace
     - Word Space Resource Descriptor macro
   * - Xor 
     - Integer Bitwise Xor
   * - Zero
     - Constant Zero object 0

.. <end of file>
