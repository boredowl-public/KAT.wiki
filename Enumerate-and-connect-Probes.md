# Enumerate and connect Probes

1. Establish the Hub connection first.
2. Choose **Connections → Enumerate K4net**.
3. Confirm that the expected devices appear in System View.
4. Choose **Connections → New → Endpoint Terminal…**.
5. Select the intended endpoint and confirm its product identity.

## Device sign-on notifications

When a connected device signs on, KAT displays a pop-up notification identifying the event. If the device restarted after a fault, the notification also reports that the sign-on followed a fault reboot. This distinguishes an expected connection from a watchdog or other fault-driven restart.

## Logical addresses

Endpoint communication depends on logical addresses. A Probe may be powered and physically connected yet unavailable for a terminal if enumeration did not assign or recover a usable address. Do not assume that a familiar list position is a stable address; identify the product and relate it to the project component.

If no devices are returned, work outward from [[Connection troubleshooting]] rather than repeatedly downloading code.

