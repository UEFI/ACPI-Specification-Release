.. _referencing-the-pcc-address-space:

Referencing the PCC address space
-------------------------------------------

An individual PCC register may be referenced by the Generic Address
Structure or in a Generic Register Descriptor by using the Address Space
ID PCC (0xA). When using the PCC address space, the Access Size field is
redefined to Subspace ID, and identifies which PCC subspace the
descriptor refers to.

As an example, the following resource template refers to the field
occupying bits 8 through 15 at address 0x30 in PCC subspace 9:

.. Code-block::

    ResourceTemplate()
    {
      Register (
      PCC,                                //AddressSpaceKeyword
      8,                                  //RegisterBitWidth
      8,                                  //RegisterBitOffset
      0x30,                               //RegisterAddress
      9                                   //AccessSize (subspace ID)
      )
    }

Note that the PCC address space may not be used in any resource template
or register unless the register/resource field explicitly allows the use
of the PCC address space.

