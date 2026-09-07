# First steps with Kairos4th

Kairos4th is the original K4 and can run locally under KAT. It is the preferred first environment for examples that do not require physical I/O.

## Why begin locally?

- no serial connection or powered hardware is required;
- source can be tested without altering a deployed device;
- simulated behaviour and signals can exercise host-side applications; and
- a failed experiment can be reset cheaply.

## Open a local terminal

1. Open **Connections → New Local Terminal**.
2. If KAT cannot find Kairos4th, open **About** and select its executable.
3. Confirm or change the configured Kairos4th TCP port.
4. Enter a simple K4 expression and observe its response.

## Important difference

Kairos4th uses 64-bit cells. Embedded K4 systems commonly use 32-bit cells. Arithmetic near cell limits, shifts, masks and overflow can therefore behave differently. A successful local test is evidence about the program's structure, not final proof of its embedded numeric behaviour.

Next: [[KAT window layout]] and [K4 Book, Chapter 16](https://k4book.online/chapter-16/).

