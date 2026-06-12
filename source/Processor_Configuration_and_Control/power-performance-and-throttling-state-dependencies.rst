.. _power-performance-and-throttling-state-dependencies:

Power, Performance, and Throttling State Dependencies
---------------------------------------------------------------

Cost and complexity trade-off considerations have driven into the
platform control dependencies between logical processors when entering
power, performance, and throttling states. These dependencies exist in
various forms in multi-processor, multi-threaded processor, and
multi-core processor-based platforms. These dependencies may also be
hierarchical. For example, a multi-processor system consisting of
processors containing multiple cores containing multiple threads may
have various dependencies as a result of the hardware implementation.

Unless OSPM is aware of the dependency between the logical processors,
it might lead to scenarios where one logical processor is implicitly
transitioned to a power, performance, or throttling state when it is
unwarranted, leading to incorrect / non-optimal system behavior. Given
knowledge of the dependencies, OSPM can coordinate the transitions
between logical processors, choosing to initiate the transition when
doing so does not lead to incorrect or non-optimal system behavior. This
OSPM coordination is referred to as Software (SW) Coordination.
Alternately, it might be possible for the underlying hardware to
coordinate the state transition requests on multiple logical processors,
causing the processors to transition to the target state when the
transition is guaranteed to not lead to incorrect or non-optimal system
behavior. This scenario is referred to as Hardware (HW) coordination.
When hardware coordinates transitions, OSPM continues to initiate state
transitions as it would if there were no dependencies. However, in this
case it is required that hardware provide OSPM with a means to determine
actual state residency so that correct / optimal control policy can be
realized.

Platforms containing logical processors with cross-processor
dependencies in the power, performance, or throttling state control
areas use ACPI defined interfaces to group logical processors into what
is referred to as a dependency domain. The Coordination Type
characteristic for a domain specifies whether OSPM or underlying
hardware is responsible for the coordination. When OSPM coordinates, the
platform may require that OSPM transition ALL (0xFC) or ANY ONE (0xFD)
of the processors belonging to the domain into a particular target
state. OSPM may choose at its discretion to perform coordination even
though the underlying hardware supports hardware coordination. In this
case, OSPM must transition all logical processors in the dependency
domain to the particular target state.

There are no dependencies implied between a processor's C-states,
P-states or T-states. Hence, for example it is possible to use the same
dependency domain number for specifying dependencies between P-states
among one set of processors and C-states among another set of processors
without any dependencies being implied between the P-State transitions
on a processor in the first set and C-state transitions on a processor
in the second set.

