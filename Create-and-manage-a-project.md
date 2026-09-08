# Create and manage a project

1. Choose **File → Select Project…**.
2. Enter a new project name.
3. Add the Hub, Probes and J4 components that constitute the system.
4. Identify each hardware product before associating source with it.
5. Add the current terminal or component to the project deliberately.
6. Keep host-side dashboard source separate from target-side K4 source.

## Manage project elements

Each project element displays its logical-unit number. Use this number to confirm that an element represents the intended connected device.

Use an element's context menu to disable it or delete it:

- **Disable** retains the element in the project but hides it from the normal project view.
- **Delete** removes the element from the project outright.

To inspect disabled elements, check **Display disabled elements**. They are shown greyed out. Open a disabled element's context menu and choose the re-enable command to return it to normal use.

## Project design checklist

- Does every source Record have an execution target?
- Are signal numbers documented at both sender and receiver?
- Are system IDs and data units stable?
- Can the host-side work be tested with Kairos4th or simulated signals?
- Are private credentials absent from exportable material?

Screenshot needed: Select Project followed by a populated System View.

