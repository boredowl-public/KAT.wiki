# What is KAT?

KAT—the **K4 Application Connector**—is the host application used to develop and operate EDDIE systems.

An EDDIE installation may contain a Hub and one or more Probes running embedded K4. KAT discovers and connects to that equipment, provides K4 terminals and source tools, receives signals, and can download programs to the connected devices. On the host, KAT also runs J4, builds dashboards and records experimental data.

## KAT and EDDIE

Think of the relationship in three layers:

| Layer | Responsibility |
|---|---|
| EDDIE Probe | measurement, local I/O and time-critical K4 behaviour |
| EDDIE Hub | host communications, K4net routing and coordination |
| KAT | development, observation, J4 applications, dashboards and data |

KAT can also start or connect to Kairos4th locally. This makes it possible to learn K4, prototype source, and simulate hardware behaviour before attaching physical equipment.

## Where to continue

- [[EDDIE hardware tour]]
- [[Features and abilities]]
- [[First steps with Kairos4th]]
- [K4 Book, Chapter 16: Why J4 Exists](https://k4book.online/chapter-16/)

