# Level I and Level II nodes

VSCP defines two kinds of nodes. A **Level I** node is made for small
devices on low-bandwidth media such as CAN and RS-485. A **Level II** node
is made for devices on higher-bandwidth media such as TCP/IP, UDP, MQTT
and websockets. Both use the same event classes and types, the same
register model and the same module description file (MDF). They differ in
how a node is addressed, how large an event can be and how the registers
are reached.

This page sums up the differences. The details are in
[VSCP Level I Specifics](./vscp_level_i_specifics.md),
[VSCP Level II Specifics](./vscp_level_ii_specifics.md) and the
[Register Abstraction Model](./vscp_register_abstraction_model.md).

## Overview

| | Level I | Level II |
| --- | --- | --- |
| Typical media | CAN (CAN4VSCP), RS-485, serial, low-power radio | TCP/IP, UDP, multicast, MQTT, websockets, Ethernet |
| Address in an event | 8-bit nickname. The full 16-byte GUID is only known to the node and to the segment controller. | The full 16-byte GUID of the node. There are no nicknames. |
| Address assignment | Nickname discovery on the segment, or a nickname set in hardware | None. The GUID is the address. |
| Event class | 9 bits (0-511) | 16 bits (0-65535) |
| Event type | 8 bits (0-255) | 16 bits (0-65535) |
| Event data | 0-8 bytes | 0-512 bytes |
| Register space | Pages of 256 byte-wide registers. Offsets 0x00-0x7F are device registers on the selected page, 0x80-0xFF are the standard registers. | One flat 32-bit space of byte-wide registers. 0xFFFF0000-0xFFFFFFFF is reserved for standard registers. |
| Standard registers | 0x80-0xFF | 0xFFFFFF80-0xFFFFFFFF (Level I offset + 0xFFFFFF80) |
| Register read/write | [CLASS1.PROTOCOL](./class1.protocol.md) Type 9 and 37 (read), 11 and 38 (write), 10 and 39 (response) addressed by nickname | [CLASS2.PROTOCOL](./class2.protocol.md) Type 1 (read), 2 (write) and 3 (response) addressed by GUID |
| Decision matrix | Rows of 8 bytes, one parameter byte | Rows of *rowsize* bytes, several parameters |
| MDF `level` | 1 | 2 |

## Addressing

A Level I event has room for only one byte of address, the **nickname**
of the node that sent it. On a segment each node gets a nickname through
[nickname discovery](./vscp_level_i_specifics.md#address-or-nickname-assignment),
or has one set in hardware. A segment holds at most 254 dynamic nodes.
The node still has a GUID: it is stored in its standard registers at
0xD0-0xDF, and it is what a segment controller uses to find the node
again if the nickname is lost.

A Level II event always carries the full GUID of its node. A Level II
node therefore needs no nickname, and there is no discovery procedure.
Every node, and every interface (see below), must have its own GUID.

## Registers

The register model is the same for both levels. The standard registers
hold the same information (alarm status, firmware version, user id,
manufacturer id, nickname, page select, GUID, MDF URL and so on) and are
read the same way. The difference is the address space.

* A **Level I** node has 128 device registers per page (offsets
  0x00-0x7F), and the page is selected through the page select registers
  (0x92-0x93). The standard registers are at 0x80-0xFF and are the same on
  every page. A register is addressed with *nickname, page, offset*.
* A **Level II** node has one flat 32-bit register space and no pages. A
  register is addressed with *GUID, address*. The standard registers keep
  their Level I offsets with 0xFFFFFF80 added, so the GUID is at
  0xFFFFFFD0-0xFFFFFFDF and the MDF URL at 0xFFFFFFE0-0xFFFFFFFF. The rest
  of 0xFFFF0000-0xFFFFFFFF is reserved for Level II standard registers.
  Device registers can be placed anywhere below 0xFFFF0000.

A Level II register read can return up to 508 registers in one response.
A Level I read returns at most a few registers per event, so reading the
whole register set of a Level I node takes many more events.

## Level I nodes reached through a Level II interface

Level I nodes are often reached from a Level II network: a CAN4VSCP
segment behind a gateway, or a driver in the VSCP daemon. The gateway
then has an **interface** with its own GUID, and the Level I node is
addressed by that interface GUID together with the node's nickname.

The Level I events are carried over Level II as
[CLASS2.LEVEL1.PROTOCOL](./class2.level1.protocol.md) (class 512 and up,
the Level I class + 512). The first 16 data bytes hold the GUID of the
interface, and the Level I data follows. The interface sends the event
on to the segment as a normal Level I event. The answer comes back from
the interface as a Level I class (below 512), with the interface GUID and
the node's nickname in the least significant GUID byte.

## Interfaces and their GUIDs

A Level II node can have several interfaces, for example a gateway with
more than one Level I segment, or a node that handles several devices.
The interface GUIDs are formed from the node GUID:

* GUID bytes 0-11 of an interface are the same as those of the node.
* GUID bytes 12-15 identify the interface, and for a Level I segment
  also the node on it (the nickname in byte 15).
* A node lists its interfaces with its own GUID first. A node with no
  interfaces other than itself lists only its own GUID.

To talk to the node itself, use the first GUID in the list: it is the
node's own GUID, with which the node answers Level II register reads.
To talk to a Level I node behind an interface, use that interface's
GUID and the node's nickname.

## Telling the two apart

A client that does not know what kind of node it talks to can find out
like this:

1. Read the standard register for the GUID as a Level II register,
   0xFFFFFFD0-0xFFFFFFDF, with [CLASS2.PROTOCOL](./class2.protocol.md)
   Type 1 addressed to the GUID. A Level II node answers with its own
   GUID. If the answer is the GUID that was used, the node is a full
   Level II node.
2. If there is no answer, the GUID is an interface GUID and the node is
   a Level I node behind that interface. Read the registers as Level I
   registers with [CLASS2.LEVEL1.PROTOCOL](./class2.level1.protocol.md),
   the interface GUID and the nickname.
3. When the MDF has been fetched, its `level` (1 or 2) confirms which
   register access to use.

VSCP Works does this when it lists the interfaces of a TCP/IP connection,
and sets the connection to *Full Level II* when the node answers.

## A Level II node can still speak Level I

Level I events are valid Level II events: a Level I class and type fit in
the Level II fields, and 8 bytes of data fit in 512. A Level II node may
send Level I measurement and information events with its full GUID, and
software handles them the same way as events from a Level I node. What a
Level II node cannot do is take part in nickname discovery or be
configured with nickname-addressed Level I register events. It is
configured with Level II register events only.

[filename](./bottom_copyright.md ':include')
