.. _diagram-legend:

Diagram Legend
---------------

The hardware section uses simplified logic diagrams to represent how
certain aspects of the hardware are implemented. The following symbols
are used in the logic diagrams to represent programming bits.

.. table:: **Diagram Legend**
   :name: diagram-legend-table
   :widths: auto

   +-------------+---------------------------------+
   | |Symbol1|   |  Write-only control bit         |
   +-------------+---------------------------------+
   | |Symbol2|   |  Enable, control, or status bit |
   +-------------+---------------------------------+
   | |Symbol3|   |  Sticky status bit              |
   +-------------+---------------------------------+
   | |Symbol4|   |  Query value                    |
   +-------------+---------------------------------+

.. |Symbol1| image:: Images/ACPI_Hardware_Specification-3.png 
             :scale: 150 %
.. |Symbol2| image:: Images/ACPI_Hardware_Specification-4.png
             :scale: 150 %
.. |Symbol3| image:: Images/ACPI_Hardware_Specification-5.png
             :scale: 150 %
.. |Symbol4| image:: Images/ACPI_Hardware_Specification-6.png
             :scale: 150 %

The half round symbol with an inverted "V" represents a write-only
control bit. This bit has the behavior that it generates its control
function when it is set. Reads to write-only bits are treated as ignore
by software (the bit position is masked off and ignored).

The round symbol with an "X" represents a programming bit. As an enable
or control bit, software setting or clearing this bit will result in the
bit being read as set or clear (unless otherwise noted). As a status bit
it directly represents the value of the signal.

The square symbol represents a sticky status bit. A sticky status bit is
set by the level (not edge) of a hardware signal (active high or active
low). The bit is only cleared by software writing a "1" to its bit
position.

The rectangular symbol represents a query value from the embedded
controller. This is the value the embedded controller returns to the
system software upon a query command in response to an SCI event. The
query value is associated with the event control method that is
scheduled to execute upon an embedded controller event.

