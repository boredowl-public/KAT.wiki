# Documentation map

The Wiki is organised by reader intent rather than by KAT's source packages.

| Section | Reader's question | Kind of material |
|---|---|---|
| Introduction | What is KAT capable of? | orientation and feature tour |
| Concepts | What do KAT's terms mean? | stable definitions and mental models |
| Operation | How do I complete a task? | numbered, observable procedures |
| Advanced | How do I create, exchange or diagnose systems? | authoring, internals and recovery |

## Deliberate separations

- **Project** is not synonymous with a directory. It is KAT's saved description of cooperating system components and source.
- **Connection** is the live communications path; an **endpoint** is a logical device reached through it.
- **K4** executes on Kairos4th or EDDIE targets; **J4** executes in KAT on the host.
- A **fragment** is reusable source and documentation, not an automatically running project component.
- A **repository** describes where reusable material is stored and who may see it; it is not a live hardware connection.

## Page pattern

Operational pages should normally contain:

1. purpose and prerequisites;
2. a sandboxed Kairos4th route where meaningful;
3. the corresponding hardware route;
4. an observable success condition;
5. likely failures and the next diagnostic page; and
6. links to deeper language or hardware references.

