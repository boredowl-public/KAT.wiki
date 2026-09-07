# Documentation conventions

## Examples progress from safe to real

Use this confidence ladder whenever the task allows it:

1. explain the observable goal;
2. run the language example in local Kairos4th;
3. simulate J4 values or signals in KAT;
4. connect a Hub and identify it;
5. enumerate and identify the Probe;
6. download or operate the real system; and
7. verify the physical and recorded result.

Do not force hardware into examples that only teach language syntax. Conversely, do not imply that a 64-bit Kairos4th test proves 32-bit embedded arithmetic or real-time I/O behaviour.

## Code labels

Every code block should say whether it is **K4** or **J4**, and where it executes: Kairos4th, Hub, Probe or KAT host.

## Screenshots

- include enough surrounding KAT interface to identify the view;
- crop tightly when illustrating one control;
- use realistic but non-sensitive names and data;
- accompany every image with an action-oriented caption; and
- refresh screenshots when labels or layout change.

## Troubleshooting

State the success condition before listing failures. Diagnostic steps should proceed from the host toward the hardware and should not begin with destructive actions.

