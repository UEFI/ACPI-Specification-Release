.. _interrupt-model:

Interrupt Model
-------------------------

The EC Interrupt Model uses pulsed interrupts to speed the clearing
process. The Interrupt is firmware generated using an EC general-purpose
output and has the waveform shown in :ref:`interrupt-model` .
The embedded controller SCI is always wired directly to a GPE input or a
GPIO pin, and OSPM driver treats this as an edge event (the EC SCI
cannot be shared).


.. figure:: ACPI_Embedded_Controller_Interface_Specification-4.png
   :name: interrupt-model-diagram
   :scale: 80 %

   **Interrupt Model**
   

.. _event-interrupt-model:

Event Interrupt Model
######################

The embedded controller must generate SCIs for the events listed in the
following table.

.. list-table:: **Events for Which Embedded Controller Must Generate SCIs**
   :name: events-for-which-embedded-controller-must-generate-scis
   :class: longtable
   :header-rows: 1
   :widths: 20 80

   - 
      - **Event**
      - **Description**
   - 
      - IBF=0
      - Signals that the embedded controller has read the
        last command or data from the input buffer and the
        host is free to send more data.
   - 
      - OBF=1
      - Signals that the embedded controller has written a
        byte of data into the output buffer and the host is
        free to read the returned data.
   - 
      - SCI_EVT=1
      - Signals that the embedded controller has detected an
        event that requires OS attention. OSPM should issue
        a query (QR_EC) command to find the cause of the event.


.. _command-interrupt-model:

Command Interrupt Model
########################

The embedded controller must generate SCIs for commands as follows:

.. list-table:: **Read Command (3 Bytes)**
   :name: read-command-3-bytes
   :widths: auto

   - 
      - **Byte #1**
      - **(Command byte Header)**
      - **Interrupt on IBF=0**
   - 
      - Byte #2
      - (Address byte to read)
      - No Interrupt
   - 
      - Byte #3
      - (Data read to host)
      - Interrupt on OBF=1


.. list-table:: **Write Command (3 Bytes)**
   :name: write-command-3-bytes
   :widths: auto

   - 
      - Byte #1
      - (Command byte Header)
      - Interrupt on IBF=0
   - 
      - Byte #2
      - (Address byte to write)
      - Interrupt on IBF=0
   - 
      - Byte #3
      - (Data to read )
      - Interrupt on IBF=0


.. list-table:: **Query Command (2 Bytes)**
   :name: query-command-2-bytes
   :widths: auto

   - 
      - Byte #1
      - (Command byte Header)
      - No Interrupt
   - 
      - Byte #2
      - (Query value to host)
      - Interrupt on OBF=1

.. raw:: latex

   \newpage

.. list-table:: **Burst Enable Command (2 Bytes)**
   :name: burst-enable-command-2-bytes
   :widths: auto

   - 
      - Byte #1
      - (Command byte Header)
      - No Interrupt
   - 
      - Byte #2
      - (Burst acknowledge byte)
      - Interrupt on OBF=1


.. list-table:: **Burst Disable Command (1 Byte)**
   :name: burst-disable-command-1-byte
   :widths: auto

   - 
      - Byte #1
      - (Command byte Header)
      - Interrupt on IBF=0

