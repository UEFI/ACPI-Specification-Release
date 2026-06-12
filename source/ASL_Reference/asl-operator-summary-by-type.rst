.. _asl-operator-summary-by-type:

ASL Operator Summary by Type
------------------------------

**ASL compiler controls**

.. list-table::
   :widths: auto

   * - *Operator Name*
     - *Description*
   * - External 
     - Declare external objects 
   * - Include 
     - Include another ASL file 

**ACPI table management**

.. list-table::
   :widths: auto
 
   * - *Operator Name*
     - *Description*
   * - DefinitionBlock 
     - Load definition block
   * - Declare a Definition Block
     - LoadTable    
   * - Load 
     - Load Table from RSDT/XSDT 

**Miscellaneous named object creation**

.. list-table::
   :widths: auto

   * - *Operator Name*
     - *Description*	 
   * - Alias
     - Define a name alias 
   * - Buffer 
     - Declare Buffer object
   * - Device 
     - Declare a bus/device object
   * - Function 
     - Declare a control method
   * - Method 
     - Declare a control method
   * - Name 
     - Declare a Named object 
   * - Package 
     - Declare a package object 
   * - PowerResource 
     - Declare a power resource object 
   * - Processor 
     - Declare a processor package 
   * - RawDataBuffer
     - Declare a RawDataBuffer
   * - Scope 
     - Open named scope 
   * - ThermalZone 
     - Declare a thermal zone package

**Operation Regions and Fields**

.. list-table::
   :widths: auto

   * - *Operator Name*
     - *Description*	  
   * - AccessAs
     - Change Field Access
   * - BankField 
     - Declare fields in a banked configuration object 
   * - Connection
     - Declare Field Connection Attributes
   * - DataTableRegion 
     - Declare a Data Table Region
   * - Field 
     - Declare fields of an operation region object 
   * - IndexField 
     - Declare Index/Data Fields
   * - Offset
     - Set Field offset within operation region
   * - OperationRegion 
     - Declare an operational region

**Buffer Fields**

.. list-table::
   :widths: auto

   * - *Operator Name*
     - *Description*	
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

**Synchronization**

.. list-table::
   :widths: auto

   * - *Operator Name*
     - *Description*	
   * - Acquire 
     - Acquire a mutex 
   * - Event 
     - Declare an event synchronization object
   * - Mutex 
     - Declare a mutex synchronization object 
   * - Notify 
     - Notify Object of event 
   * - Release 
     - Release a synchronization object
   * - Reset 
     - Reset a synchronization object 
   * - Signal 
     - Signal a synchronization object 
   * - Wait 
     - Wait on an Event 
 
**Object references**

.. list-table::
   :widths: auto

   * - *Operator Name*
     - *Description*
   * - CondRefOf 
     - Conditional reference to an object
   * - DerefOf 
     - Dereference an object reference 
   * - RefOf 
     - Create Reference to an object 

**Integer arithmetic**

.. list-table::
   :widths: auto

   * - *Operator Name*
     - *Description*
   * - Add 
     - Integer Add 
   * - And 
     - Integer Bitwise And 
   * - Decrement 
     - Decrement an Integer
   * - Divide 
     - Integer Divide
   * - FindSetLeftBit 
     - Index of first least significant bit set
   * - FindSetRightBit 
     - Index of first most significant bit set
   * - Increment 
     - Increment a Integer 
   * - Mod 
     - Integer Modulo 
   * - Multiply 
     - Integer Multiply 
   * - NAnd 
     - Integer Bitwise Nand 
   * - NOr 
     - Integer Bitwise Nor 
   * - Not 
     - Integer Bitwise Not
   * - Or 
     - Integer Bitwise Or 
   * - ShiftLeft 
     - Integer shift value left 
   * - ShiftRight 
     - Integer shift value right I
   * - Subtract
     - Integer Subtract
   * - Xor 
     - Integer Bitwise Xor 

**Logical operators**

.. list-table::
   :widths: auto

   * - *Operator Name*
     - *Description*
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
   * - LOr 
     - Logical Or 

**Method execution control**

.. list-table::
   :widths: auto

   * - *Operator Name*
     - *Description*
   * - Break 
     - Continue following the innermost enclosing While 
   * - BreakPoint 
     - Used for debugging, stops execution in the debugger
   * - Case 
     - Expression for conditional execution 
   * - Continue 
     - Continue innermost enclosing While loop 
   * - Default 
     - Default execution path in Switch() 
   * - Else 
     - Alternate conditional execution
   * - ElseIf 
     - Conditional execution  
   * - Fatal 
     - Fatal error check
   * - If 
     - Conditional execution
   * - NoOp 
     - No operation 
   * - Return 
     - Return from method execution 
   * - Sleep 
     - Sleep in milliseconds (yields the processor) 
   * - Stall 
     - Delay in microseconds (does not yield the processor) 
   * - Switch 
     - Select code to execute based on expression value
   * - While 
     - Conditional loop 

**Data type conversion and manipulation**

.. list-table::
   :widths: auto

   * - *Operator Name*
     - *Description*
   * - Concatenate 
     - Concatenate two strings,integers or buffers
   * - CopyObject 
     - Copy and existing object
   * - Debug 
     - Debugger output 
   * - EisaId 
     - EISA ID String to Integer conversion macro 
   * - Fprintf
     - Stores formatted string to a Named Object
   * - FromBCD 
     - Convert from BCD to numeric 
   * - Index 
     - Indexed Reference to member object 
   * - Match 
     - Search for match in package array
   * - Mid 
     - Return a portion of buffer or string 
   * - ObjectType 
     - Type of object 
   * - Printf
     - Stores formatted string to Debug Object
   * - SizeOf 
     - Get the size of a buffer, string, or package 
   * - Store 
     - Store object 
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

**Resource Descriptor macros**

.. list-table::
   :widths: auto

   * - *Operator Name*
     - *Description* 
   * - ConcatenateResTemplate 
     - Concatenate two resource templates 
   * - DMA 
     - DMA Resource Descriptor macro
   * - DWordIO 
     - DWord IO Resource Descriptor macro 
   * - DWordMemory 
     - DWord Memory Resource Descriptor macro 
   * - DWordSpace 
     - DWord Space Resource Descriptor macro 
   * - EndDependentFn 
     - End Dependent Function Resource Descriptor macro 
   * - ExtendedIO 
     - Extended I/O Resource Descriptor macro 
   * - ExtendedMemory 
     - Extended Memory Resource Descriptor macro 
   * - ExtendedSpace 
     - Extended Space Resource Descriptor macro 
   * - FixedDMA
     - Fixed DMA resource Descriptor macro
   * - FixedIO 
     - Fixed I/O Resource Descriptor macro 
   * - GpioInt
     - GPIO Interrupt Connection Resource Descriptor macro
   * - GpioIO
     - GPIO IO Connection Resource Descriptor macro
   * - I2CSerialBusV2
     - I2C SerialBus Connection Resource Descriptor (Version 2) macro
   * - Interrupt 
     - Interrupt Resource Descriptor macro
   * - IO 
     - IO Resource Descriptor macro
   * - IRQ
     - Interrupt Resource Descriptor macro 
   * - IRQNoFlags 
     - Short Interrupt Resource Descriptor macro 
   * - Memory24 
     - Memory Resource Descriptor macro 
   * - Memory32 
     - Memory Resource Descriptor macro 
   * - Memory32Fixed 
     - Memory Resource Descriptor macro 
   * - QWordIO 
     - QWord IO Resource Descriptor macro 
   * - QWordMemory 
     - QWord Memory Resource Descriptor macro 
   * - QWordSpace 
     - Qword Space Resource Descriptor macro 
   * - Register 
     - Generic register Resource Descriptor macro 
   * - ResourceTemplate
     - Resource to buffer conversion macro
   * - SPISerialBusV2
     - SPI SerialBus Connection Resource Descriptor (Version 2) macro
   * - StartDependentFn StartDependentFnNoPri 
     - Start Dependent Function Resource Descriptor macro
   * - UARTSerialBusV2
     - UART SerialBus Connection Resource Descriptor (Version 2) macro
   * - VendorLong 
     - Vendor Resource Descriptor 
   * - VendorShort 
     - Vendor Resource Descriptor 
   * - WordBusNumber 
     - Word Bus number Resource Descriptor macro 
   * - WordIO 
     - Word IO Resource Descriptor macro
   * - WordSpace 
     - Word Space Resource Descriptor macro 
	 
**Constants**

.. list-table::
   :widths: auto

   * - *Operator Name*
     - *Description* 
   * - One 
     - Constant One Object (1) 
   * - Ones 
     - Constant Ones Object (-1) 
   * - Revision
     - Constant revision object
   * - Zero 
     - Constant Zero object (0) 

**Control method objects**

.. list-table::
   :widths: auto

   * - *Operator Name*
     - *Description*
   * - ArgX 
     - Method argument data objects 
   * - LocalX 
     - Method local data objects 

.. <end of file>
