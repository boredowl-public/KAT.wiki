# Projects and system components

A KAT project describes a cooperating system. It associates source Records with the components on which they are intended to execute.

Typical components include:

- an EDDIE Hub;
- one or more EDDIE Probes;
- a host-side J4 component; and
- a dashboard component created by that J4 source.

The component boundary matters because source has an execution location. K4 intended for a Probe should not be mistaken for J4 intended for the KAT host.

Projects also make operation repeatable: selecting a project restores the relevant components and gives KAT the information needed to create appropriate terminals and dashboard surfaces.

See [[Load a project]], [[Create and manage a project]], and [[Import and export projects]].

