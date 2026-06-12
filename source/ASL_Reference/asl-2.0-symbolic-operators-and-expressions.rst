.. _asl-2.0-symbolic-operators-and-expressions:

ASL 2.0 Symbolic Operators and Expressions
----------------------------------------------------

For the math and logical operations, ASL supports standard symbolic
operators and expressions that are similar to the C language. Compound
assignment operators are also supported. The AML code that is generated
from the symbolic operators and expressions is identical to the AML code
generated for the equivalent legacy ASL operators.

The tables below summarize the ASL 2.0 support for symbolic operators, compared to the legacy ASL equivalent. 

**Math operators**

.. list-table::

   *
     - **ASL 2.0 Syntax**
     - **Legacy ASL Equivalent**
   *
     - Z = X + Y
     - Add (X, Y, Z)
   *
     - Z = X / Y
     - Divide (X, Y, , Z)
   *
     - Z = X % Y 
     - Mod (X, Y, Z)
   *
     - Z = X \* Y  
     - Multiply (X, Y, Z)	 
   *
     - Z = X - Y 
     - Subtract (X, Y, Z)
   *
     - Z = X << Y
     - ShiftLeft (X, Y, Z)
   *
     - Z = X >> Y   
     - ShiftRight (X, Y, Z)
   *
     - Z = X & Y  
     - And (X, Y, Z)
   *
     - Z = X \| Y   
     - Or (X, Y, Z) 
   *
     - Z = X ^ Y   
     - Xor (X, Y, Z)	 
   *
     - Z = ~X   
     - Not (X, Z)
   *
     - X++   
     - Increment (X)
   *
     - X--  
     - Decrement (X)	 

**Logical operators**

.. list-table::

   *
     - **ASL 2.0 Syntax**
     - **Legacy ASL Equivalent**
   *
     - (X == Y)
     - LEqual (X, Y)
   *
     - (X != Y)
     - LNotEqual (X, Y)	 
   *
     - (X < Y)
     - LLess (X, Y)	 
   *
     - (X > Y)
     - LGreater (X, Y)
   *
     - (X <= Y)
     - LLessEqual (X, Y)
   *
     - (X >= Y)
     - LGreaterEqual (X, Y)
   *
     - (X && Y)
     - LAnd (X, Y) 
   *
     - (X \|\| Y)
     - LOr (X, Y)	    
   *
     - !X
     - LNot (X)  
  
**Assignment and Compound Assignment operations**

.. list-table::

   *
     - **ASL 2.0 Syntax**
     - **Legacy ASL Equivalent**
   *
     - X = Y
     - Store (Y, X)	
   *
     - X += Y
     - Add (X, Y, X)	
   *
     - X /= Y
     - Divide (X, Y, , X)	
   *
     - X %= Y
     - Mod (X, Y, X)	
   *
     - X \*= Y
     - Multiply (X, Y, X)	
   *
     - X -= Y
     - Subtract (X, Y, X)
   *
     - X <<= Y
     - ShiftLeft (X, Y, X)
   *
     - X >>= Y
     - ShiftRight (X, Y, X)	 
   *
     - X &= Y
     - And (X, Y, X)
   *
     - X \|= Y
     - Or (X, Y, X)	 
   *
     - X ^= Y
     - Xor (X, Y, X)

**Miscellaneous**

.. list-table::

   *
     - **ASL 2.0 Syntax**
     - **Legacy ASL Equivalent**
   *
     - Z = X[Y]
     - Index (X, Y, Z)		 
