.. highlight:: none

.. _notation-conventions:

Notation Conventions
--------------------

The notation conventions in the table below help the reader to interpret
the AML formal grammar.

.. list-table:: **AML Grammar Notation Conventions**
   :name: aml-grammar-notation-conventions
   :class: longtable
   :widths: 25 25 50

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
