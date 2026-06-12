.. highlight:: none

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
