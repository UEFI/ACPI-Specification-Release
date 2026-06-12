.. _device-and-processor-performance-state-definitions:

Device and Processor Performance State Definitions
---------------------------------------------------

Device and Processor performance states (Px states) are power consumption and capability states within the active/executing states, C0 for processors and D0 for devices. The Px states are briefly defined below. For a more detailed definition of each Px state from a processor perspective, see :ref:`Processor-Performance-Control`. For a more detailed definition of each Px state from a device perspective see :ref:`Device-and-Processor-Performance-States`, and the device class specifications in :ref:`device-class-specifications`.

.. glossary::

   P0 Performance State
     While a device or processor is in this state, it uses its maximum performance capability and may consume maximum power.

   P1 Performance State
     In this performance power state, the performance capability of a device or processor is limited below its maximum and consumes less than maximum power.

   Pn Performance State
     In this performance state, the performance capability of a device or processor is at its minimum level and consumes minimal power while remaining in an active state. State n is a maximum number and is processor or device dependent. Processors and