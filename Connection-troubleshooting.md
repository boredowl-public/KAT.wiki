# Connection troubleshooting

Diagnose from the host toward the Probe. Change one layer at a time.

## Hub does not open

1. Confirm power and cable.
2. Refresh the serial-port list.
3. Check that another process has not opened the port.
4. Confirm the correct port and reopen it.
5. Use Poke or power-cycle only after recording the current symptoms.

## Hub opens, but no Probes appear

1. Confirm Hub terminal communication.
2. Run **Enumerate K4net**.
3. Check Probe power, K4net wiring and termination.
4. Look for duplicate or absent logical addresses.
5. Inspect Signal Monitor for unexpected protocol activity when expert diagnosis requires it.

## Endpoint exists, but code cannot be sent

- identify the product;
- confirm the endpoint has a logical address;
- confirm the selected source belongs to that product;
- check the programming block size response; and
- treat a NACK as a failed transfer, not a completed download.

Record the KAT version, project, port, endpoint identity, logical address and exact message before reporting an issue.

