.. highlight:: none

.. _register-bit-notation:

Register Bit Notation
-------------------------------

Throughout this section there are logic diagrams that reference bits
within registers. These diagrams use a notation that easily references
the register name and bit position. The notation is as follows:

        *Registername.Bit*

        *Registername* contains the name of the register as it appears in this specification

        *Bit* contains a zero-based decimal value of the bit position

For example, the SLP_EN bit resides in the PM1x_CNT register bit 13 and
would be represented in diagram notation as:

        | SLP_EN
        | PM1x_CNT.13

