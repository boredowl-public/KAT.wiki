# EDDIE hardware tour

EDDIE systems are assembled from a Hub and application-specific Probes.

## Hub

The Hub is the host-facing member of the system. KAT opens a serial connection to it and uses it to reach the K4net behind it. The Hub can run its own K4 program as well as route messages and application signals.

## Probes

A Probe places measurement and control close to the physical process. Probe models differ in their built-in set of K4 system words because their sensors, converters and outputs differ.

## K4net

K4net joins a Hub to its Probes. Logical addresses identify endpoints on that network. Address assignment is operationally important: a device may be electrically present but unavailable to KAT if it has not acquired a usable logical address.

This page is intentionally brief. Model-specific electrical limits, terminals and system words belong in the K4/EDDIE hardware reference.

Next: [[Connections and endpoints]] or [[Connect a Hub]].

