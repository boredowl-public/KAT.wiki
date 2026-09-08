# K4 and J4

KAT works with two related stack languages.

## K4

K4 runs on Kairos4th and embedded EDDIE systems. It is compact, close to hardware and built around words, stacks and dictionaries.

## J4

J4 runs inside KAT on the host. It retains the stack-oriented style of K4 while adding host-oriented values and facilities such as Strings, Booleans, Tuples, Arrays, Records, dashboards and experimental-data words.

### Accessing environment variables with `sysenv`

`sysenv` reads an operating-system environment variable as a J4 String. Supply the variable name as a String:

~~~forth
." HOME" sysenv
~~~

Stack effect:

~~~text
( name -- value )
~~~

Use `sysenv` when J4 source needs host configuration supplied through the process environment.

K4 knowledge transfers directly: factoring, stack reasoning, word definitions and postfix composition remain central. The execution environment and data model are different, so examples should always state whether they are K4 or J4 and where they run.

Further reading:

- [K4 Book](https://k4book.online/)
- [From K4 to J4](https://k4book.online/chapter-17/)
- [K4 source and Wiki](https://github.com/boredowl-public/K4)

