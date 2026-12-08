# Event Processing Systems

[Closed Event Pipelines](papers/ClosedEventPipelines.md) follows a seat search through feedback, early return, and cleanup. [A Vocabulary for Propagating Event Effects](papers/EventEffectPropagation.md) asks who can give an alarm a new consequence and which events a rule can observe across an asynchronous or reactive boundary.

The [seat traversal](examples/seats.cod) and [event ingress](examples/ingress.cod) collect the CoD listings from the papers. They use the domain operations and assumptions introduced in the text. The [library study](design/EventProcessingSystems.md) records workloads and candidate interfaces for the planned `e-wrks/eps.cod` library. The [CoD language specification](https://github.com/e-wrks/cod-lang) supplies shared terminology.

For working papers, the abstract states the programming-language question, the proposed answer and what the paper shows. The conclusion states the guarantee or design choice that follows, its conditions, and what remains open.

Propose changes and record user decisions in this repository’s [issues](https://github.com/e-wrks/eps/issues) and [pull requests](https://github.com/e-wrks/eps/pulls).
