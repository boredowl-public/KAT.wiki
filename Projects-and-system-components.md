# Projects and system components

A KAT project describes a cooperating system. It associates source Records with the components on which they are intended to execute.

Typical components include:

- an EDDIE Hub;
- one or more EDDIE Probes;
- a host-side J4 component; and
- a dashboard component created by that J4 source.

The component boundary matters because source has an execution location. K4 intended for a Probe should not be mistaken for J4 intended for the KAT host.

Projects also make operation repeatable: selecting a project restores the relevant components and gives KAT the information needed to create appropriate terminals and dashboard surfaces.

## Element identity and visibility

Every element shown in a project includes its logical-unit number, making it easier to match the project model to connected hardware and endpoint terminals.

Project elements can be disabled when they should remain part of the project but should not normally be shown or used. Disabled elements are hidden by default. Enable **Display disabled elements** to reveal them; they appear greyed out and can be re-enabled from their context menu.

Deleting an element removes it from the project outright. Use disabling when the element may be needed again, and deletion when it should no longer be part of the project.

See [[Load a project]], [[Create and manage a project]], and [[Import and export projects]].

