# VSCP Level I over RS-485/RS-422

This document describes a low-level protocol for RS-485. It is a server-based protocol that operates at low speed and is inexpensive to implement. For a small additional cost, a CAN network can provide full VSCP functionality without requiring a server. This is the recommended option for most systems.

**Baud rate:** 115200 (or any other suitable baud rate)

**Format:** 8N1 for packets; 9N1 for addresses.

### Addressing

Addressing uses nine-bit addressing. Address 0 is reserved for the server; addresses 1 through 127 are available to client nodes. Addresses are hard-coded into devices, and each device must have a unique address. Read more about nine-bit addressing [here](http://electronicdesign.com/embedded/use-pcs-uart-9-bit-protocols).

### Details

Each segment is controlled by a master node, which polls the client nodes.

The master holds a fifo queue for each node on a segment and send one event from the queue to the node before before it polls the node for events.

If a node has an event to send, it transmits it immediately after receiving a poll. The node should respond within one maximum packet time (14 * 8 * 104 microseconds = 10 ms). The event may be addressed to any node on the segment, not only to the master. The address is nine-bit.

If the node has no events to send, it can either remain silent or reply with “No events to send.” Replying is preferred as it keeps the speed up on the segment.

In all other respects, the events are standard VSCP Level I events.

A master on an RS-485 segment must check regularly for new nodes. Checking all 127 possible node addresses can take up to 1.3 seconds. Rather than checking all addresses at once, the master can spread discovery across its normal polling cycle: poll all active nodes, then check an unused address, and repeat.

```mermaid
sequenceDiagram
    participant M as Master<br>(address 0)
    participant N as Node<br>(address n)
    M->>N: Poll for event (operation=2)
    alt node has an event to send
        N-->>M: Level I event (operation=1)<br>within one max packet time (10 ms)
    else no events to send
        N-->>M: No events to send (operation=3)
    end
    Note over M: The master also polls unused addresses<br>at regular intervals to discover new nodes
```

##### Frame format

 | Byte | Content                                              | 
 | :----: | :-------                                           | 
 | 0    | Nine-bit destination address                         |
 | 1    | Originating address (master = 0)                     |
 | 2    | Operation (see below)                                | 
 | 3    | Flags + class bit 9 (see below)                      |
 | 4    | VSCP class (lower 8 bits)                            |
 | 5    | VSCP Type                                            | 
 | 6    | Data byte 0                                          | 
 | 7    | Data byte 1                                          | 
 | 8    | Data byte 2                                          | 
 | 9    | Data byte 3                                          | 
 | 10   | Data byte 4                                          | 
 | 11   | Data byte 5                                          | 
 | 12   | Data byte 6                                          | 
 | 13   | Data byte 7                                          | 
 | 14   | Packet CRC (calculated from the address's low 8 bits onward) |

```mermaid
packet
  +8: "Destination address"
  +8: "Originating address"
  +8: "Operation"
  +8: "Flags + class bit 9"
  +8: "VSCP class (low 8 bits)"
  +8: "VSCP type"
  +64: "Data bytes 0-7"
  +8: "CRC"
```

The DOW checksum is used. [https://www.vscp.org/wiki/doku.php?id=vscp_specification_crc_polynoms.](https://www.vscp.org/wiki/doku.php?id=vscp_specification_crc_polynoms.)

##### Operations

 | Operation code | Description                                            | 
 | :--------------: | :-----------                                         |
 | 0              | No operation                                           | 
 | 1              | Level I event sent to or from a node.                  |
 | 2              | Poll for an event (no data follows, only the CRC).     |
 | 3              | No events to send (no data follows, only the CRC).     |

##### Flags

 | Bit | Description                      | 
 | :---: | :-----------                   | 
 | 0-3 | Number of data bytes             |
 | 4   | Class bit 9                      |
 | 5-7 | Reserved; set to 0.              |

## Work in progress: V1 clarification proposal

**Status: experimental and non-normative.** This section records a candidate interpretation for implementation and interoperability testing. It does not replace or silently amend the existing description above. Do not claim compatibility with deployed VSCP devices until the open questions below have been checked against existing firmware or captured bus traffic.

### Provisional UART and frame interpretation

- The first UART character is a nine-bit destination word. The candidate interpretation treats bit 8 as an address marker and bits 0–7 as a numeric address from 0 to 127. All following characters are eight-bit data. (yes)
- The candidate EVENT frame contains a destination word, source, operation, flags, class low byte, type, 0–8 data bytes, and CRC: `7 + data_length` UART characters in total. (yes)
- The candidate POLL and NO_EVENTS short frames each contain four characters: destination word, source, operation, and CRC. Flags, class, type, and data are omitted. (yes)
- For EVENT, flags bits 0–3 carry data length, bit 4 carries class bit 8, and bits 5–7 are zero. Class is 0–511 and type is 0–255. (yes)
- The prototype CRC is CRC-8/MAXIM-DOW (reflected polynomial `0x8c`, initial value 0, final XOR 0). It covers the low eight bits of the destination followed by the remaining frame bytes before the CRC; the ninth address marker is not included. (yes)
- The coordinator polls nodes; an addressed node may return one event or NO_EVENTS in its response slot. Nodes do not send unsolicited frames on a shared half-duplex bus. (yes)

These are software-prototype assumptions, **not verified wire-level requirements**. In particular, the CRC check string `123456789 -> A1` checks only the CRC algorithm, not legacy VSCP CRC coverage or frame compatibility.

### Decisions required before normative publication

Confirm the ninth-bit meaning and address filtering, short-frame layout, CRC parameters and byte coverage against deployed firmware. Define legal/reserved addresses and duplicate-address handling; response deadlines and turnaround timing for each supported UART/transceiver; frame recovery after timeout or UART errors; and separate physical profiles for half-duplex RS-485 and full-duplex RS-422. GUID mapping and event delivery/queue semantics also remain to be specified.

The Linux UART capability probe and backend limitations are described in [the RS-485 UART backend proposal](./proposals/rs485-linux-uart-backends.md). A positive ioctl capability report does not establish nine-bit VSCP interoperability. Promote this proposal into the normative specification only after independent golden vectors and physical tests pass.

[filename](./bottom_copyright.md ':include')

