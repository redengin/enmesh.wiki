[Mesh LoRa Network Protocol]
==================================================================
# Abstract
This document describes a generic protocol for LoRa meshes
emphasizing anonymity and privacy. This design envisions LoRa
meshes as a distributed storage network, while still maintaining
timely communication.

# Status of This Memo
This is an internet Standards Draft (curated locally).
<!--
This is an internet Standards Track document.

This document is a product of the Internet Engineering Task Force (IETF).
It represents the consensus of the IETF community. It has received
public review and has been approved for publication by the Internet
Engineering Steering Group (IESG). Further information on Internet
Standards is available in [Section 2 of RFC 7841](https://datatracker.ietf.org/doc/html/rfc7841#section-2).

Information about the current status of this document, any errata,
and how to provide feedback on it may be obtained at
https://www.rfc-editor.org/info/rfcXXXX.
-->

# Copyright Notice
Copyright (c) 2021 IETF Trust and the persons identified as the document authors. All rights reserved.

This document is subject to BCP 78 and the IETF Trust's Legal Provisions Relating to IETF Documents (https://trustee.ietf.org/license-info) in effect on the date of publication of this document. Please review these documents carefully, as they describe your rights and restrictions with respect to this document. Code Components extracted from this document must include Simplified BSD License text as described in Section 4.e of the Trust Legal Provisions and are provided without warranty as described in the Simplified BSD License.

# 1. Introduction
The use of LoRa has expanded as [RFC-8376](https://datatracker.ietf.org/doc/html/rfc8376) predicted.
LoRa mesh implementations allow users to communicate with others beyond the reach of their LoRa radio
generating exponential growth as communities create geographic meshes.

Mesh LoRa envisions the mesh as a distributed storage network. Data is propagated across the mesh via
a Store-And-Forward method for LoRa packets. Anonymity Strength
(see [RFC - Mesh LoRa Anonymity](https://github.com/redengin/enmesh/wiki/RFC-%E2%80%90-Mesh-LoRa-Anonymity))
is maximized as Mesh LoRa uses no routing meta-data - whereas current LoRa mesh protocols using a routing
pattern allow tracing packets back toward the sender's location by analysis of the routing meta-data.

Mesh LoRa supports the concept of a universally connected mesh - whereas current LoRa mesh implementations
focus on topographical connectivity solely via LoRa. Mesh LoRa simplifies bridging traffic via internet
gateways - increasing the reach of the mesh toward universal connectivity beyond the topographical
connectivity via LoRa.

As a distributed network storage paradigm, Mesh LoRa participants are able to re-synchronize with the
mesh at any time by querying for content - whereas current LoRa mesh implementations expect observation
of every LoRa broadcast (or use additional protocols for recoverable communications - aka MeshCore Rooms).

Mesh LoRa provides realtime communications like the current LoRa mesh implementations, while additionally
supporting file sharing by allowing the node owner to reserve storage for persistent `label` data.

## 1.1. Terminology
LoRa (Long Range)
- radio frequency (RF) broadcast technique to transmit small data packets (< 255 bytes)
across 15 kilometers in rural environments and 2-5 kilometers in urban environments

Store and Forward
- method to propagate data across nodes (aka a mesh) by each node storing data and
later forwarding that data to other nodes

Universally Unique Identifier (UUID)
- a large number (128 bits or greater) to label unique data

## 1.2. Requirements Language
The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT",
"RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be
interpreted as described in BCP 14 [[RFC2119](https://www.rfc-editor.org/info/rfc10080/#RFC2119)]
[[RFC8174](https://www.rfc-editor.org/info/rfc10080/#RFC8174)] when, and only when, they
appear in all capitals, as shown here.

## 2. Mesh LoRa Design
Mesh LoRa Stores-And-Forwards data per a `label`. The `label` **SHOULD** be a
Universally Unique Identifier (UUID), but mitigations are provided for collisions.
No specific algorithm is required for the generation of the `label`, but it's
**NOT RECOMMENDED** to use parameters which could be used to de-anonymize the user
(for example, MACs, serial numbers, etc.)

Each Mesh LoRa node stores-and-forwards LoRa sized packets (`blocks`) per `label`
- allowing participants to synchronize with the `label` via a query. `Blocks`
are simply records of observed broadcasts - Mesh LoRa nodes don't perform any
validation of the `block` per `label` semantics. 

`Blocks` are **loosely ordered** to maximize timeliness and minimize
LoRa congestion. Participant applications **MUST** be able to handle
**loosely ordered** blocks by applying the semantics of the `label`.

#### Why not use **strongly ordered** `blocks`?
**Strong Ordering** of `blocks` would require additional broadcasts
to coalesce to a `block` chain - decreasing timeliness, increasing
LoRa congestion, and increasing the complexity of firmware.

### 2.1. Mesh LoRa Packet
Mesh LoRa packets focus on the minimal data necessary to support the distributed network
design. The `payload` of a Mesh LoRa packet is left open - thereby supporting current
mesh LoRa protocols and future implementations.

Mesh LoRa uses explicit LoRa headers to support variable length packets - maximizing
the available airtime.
<pre>
                             < LoRa PHYPayload (aka Mesh LoRa block)  >
+----------+------+----------+--------+----------+-----------+---------+-----+
| PREAMBLE | PHDR | PHDR_CRC | LABEL  | NEW HASH | LAST HASH | PAYLOAD | CRC | 
+----------+------+----------+--------+----------+-----------+---------+-----+
                             |16 bytes| 4 bytes  |  4 bytes  |
</pre>

#### LoRa Controlled Fields
* PREAMBLE - sync-word used by LoRa hardware to recognize transmissions
  * Mesh LoRa uses 0xBC
    * by convention 0xB4C4 for LoRa hardware using two-byte sync-words
* PHDR - generated by the hardware
* PHDR_CRC - generated by the hardware
* CRC - generated by the hardware
 
#### Mesh LoRa Block Fields (aka LoRa PHYPayload)
* LABEL - 16 bit UUID identifying the content bucket
* NEW HASH - 32 bit hash for the block
   * generated from the LAST HASH and PAYLOAD
* LAST HASH - 32 bit hash of the previous block
* PAYLOAD - the data associated with the `label` per the hash chain

##### Hashing Function
The hashing function
* **MUST** support loosely ordered block updates
* **MUST** support reversibility to allow block updates to be
   consolidated to a single chain

For small data like LoRa packets, CRC-32 is sufficiently random and can
leverage hardware implementations to minimize compute cost.

### 2.2. Label Instantiation Block (aka creating a content bucket)
Creating a `label` on Mesh LoRa follows the "advertise" protocols of
current mesh LoRa implementations.

To instantiate a `label` on Mesh LoRa
* LABEL - 128 bit UUID
* LAST HASH is set to all zeros
* PAYLOAD provides the content semantics
  * Mesh LoRa leaves semantics open to usage
    * Commonly these would provide: public keys, decoration (name, icon, etc.)

Mesh LoRa nodes **SHOULD** always retain instantiation blocks to support new
`label` participants.

### 2.3. `Label 0` - Mesh LoRa Command Protocol
Label 0 (all zeros) is a reserved `label` used for the Mesh LoRa command protocol
per the standard Mesh LoRa block protocol. For now, `LAST HASH` is always zeros -
but future implementations may use the hashes to track sequences of commands and
responses.

The `PAYLOAD` field contains one or more commands, where each command begins with
a one (1) byte command id and the command data follows immediately.

#### 2.3.1. Mesh LoRa Commands

##### Command: **LABEL QUERY** (0x00)
For new participants to participate with a `label`, they need to have
the semantics defined in the instantiation block. As `label`s aren't guaranteed
to be unique, the `LABEL QUERY` may result in multiple instantiation blocks
matching the same `label`.

<pre>
< Label Query Command  >
+----------+-----------+
| Command0 | SUB LABEL |
+----------+-----------+
|  1 byte  | 16  bytes |
</pre>
* Command0 - value 0x00
* SUB LABEL - `label` to match to instantiation blocks

###### Mesh LoRa Response
1. Rebroadcast current matching instantiation blocks
2. Increase storage priority of instantiation blocks matching the `label`
    - so that they will be available upon the next `LABEL QUERY` command

##### Command: **CHAIN SUBSCRIBE** (0x01)
The `CHAIN SUBSCRIBE` command instructs Mesh LoRa to forward `label` blocks
anchored to the chain identified by the `LAST HASH`.

<pre>
< Chain Subscribe Command >
+----------+-----------+-----------+
| Command1 | SUB LABEL | LAST HASH |
+----------+-----------+-----------+
|  1 byte  |  16 bytes |  4 bytes  |
</pre>
* Command1 - value 0x01
* SUB LABEL - `label` to subscribe to
* LAST HASH - last observed hash observed of the chain

###### Mesh LoRa Response
* Increase storage priority for blocks anchored to the chain
* blocks anchored to the `LAST HASH` will be forwarded
  * upon observing multiple `blocks` chained to the same `LAST HASH`,
    the node **SHOULD** coalesce the `blocks` onto a single chain
    (see `Block Chain Coalesce`) before forwarding.

##### Command: **SHARD ADVERTISEMENT** (0x30)
The `SHARD ADVERTISEMENT` command instructs nearby Mesh LoRa peers
that an alternative LoRa channel is available.

<pre>
< Shard Advertisement Command >
+-----------+--------------+-------------+----------+
| Command48 | LoRa Channel | LABEL COUNT | <LABELS> |
+-----------+--------------+-------------+----------+
|  1 byte   |   5 bytes    |   1 byte    |
            /              \
            +-----------+-----------+------------------+-------------+
            | FREQUENCY | BANDWIDTH | SPREADING FACTOR | CODING RATE |
            +-----------+-----------+------------------+-------------+
            |  4 bytes  |  3 bits   |     3 bits       |   2 bits    |
</pre>
* Command48 - value 0x30
* Lora Channel - alternative LoRa channel following the specified `labels`
   * FREQUENCY (Float32 BigEndian) - center frequency in Hz
   * BANDWIDTH - width of RF band
      * 0 - 15 KHz
      * 1 - 20 KHz
      * 2 - 31 KHz
      * 3 - 41 KHz
      * 4 - 62 KHz
      * 5 - 125 KHz
      * 6 - 250 KHz
      * 7 - 500 KHz
   * SPEADING FACTOR - chirps per symbol
      * 0 - SF5
      * 1 - SF6
      * 2 - SF7
      * 3 - SF8
      * 4 - SF9
      * 5 - SF10
      * 6 - SF11
      * 7 - SF12
   * CODING RATE - Forward Error Correction (FEC)
      * 0 - 4/5 (4 data bits, 1 redundant bit)
      * 1 - 4/6 (4 data bits, 2 redundant bits)
      * 2 - 4/7 (4 data bits, 3 redundant bits)
      * 3 - 4/8 (4 data bits, 4 redundant bits)

* LABEL COUNT - number of `labels` tracked by this shard
   * for LABEL COUNT of 0, the shard is expected to track all `labels`
   * else <LABELS> identify the primary `labels` this shard tracks
      - `CHAIN SUBSCRIBE` commands **MAY** support additional `labels`
          per the node owners' prerogative.

###### Mesh LoRa Response
* `CHAIN SUBSCRIBE` **MUST NOT** be forwarded - this command is used by
    **directly connected nodes** to alleviate congestion in dense
    environments 
* Participants that observe this command **MAY** choose to use the
    advertised shard per their needs.

##### Command: **PING REQUEST** (0x40)
The `PING REQUEST` command allows nodes to determine if there
are nearby nodes on a Mesh LoRa channel. Additionally, nodes can
leverage the provided signal strength metadata to coarsely adjust
their transmit power (see [RFC - Mesh LoRa RF Protocol](https://github.com/redengin/enmesh/wiki/RFC-%E2%80%90-Mesh-LoRa-RF-Protocol)
for guidance).

<pre>
< Ping Request Command >
+-----------+--------+----------+
| Command40 | NONCE  | TX POWER |
+-----------+--------+----------+
|  1 byte   | 5 bits |  3 bits  |
</pre>
* Command40 - value 0x40
* NONCE - unique identifier (used to match `PING RESPONSES`)
* TX POWER - transmit power settings used to send the `PING REQUEST`
   * 0 - Low Power (less than 10 dBm)
   * 1 - Medium Power (10 dBm upto 15 dBm)
   * 2 - High Power (15 dBm upto 24 dBm)
   * 3 - Very High Power (greater than 24 dBm)

###### Mesh LoRa Response
* `PING REQUEST` **MUST NOT** be forwarded - this command is used by
    **directly connected nodes** to tune transmit power
* Nodes observing the `PING REQUEST` **SHOULD** respond with a `PING RESPONSE`

##### Command: **PING RESPONSE** (0x41)
Multiple `PING RESPONSE`s can be transmitted in a single command `block`.

<pre>
< Ping Request Command >
+-----------+--------+----------+-------------+
| Command41 | NONCE  | TX POWER | RX STRENGTH |
+-----------+--------+----------+-------------+
|  1 byte   | 5 bits |  3 bits  |   1 byte    |
</pre>
* Command41 - value 0x41
* NONCE - unique identifier (matching `PING REQUEST`)
* TX POWER - transmit power settings used to send the `PING RESPONSE`
   * 0 - Low Power (less than 10 dBm)
   * 1 - Medium Power (10 dBm upto 15 dBm)
   * 2 - High Power (15 dBm upto 24 dBm)
   * 3 - Very High Power (greater than 24 dBm)
* RX STRENGTH - received signal power of the `PING REQUEST`
   * scaled to [0 - 255], where 255 represents the **maximum**
     signal strength

###### Mesh LoRa Response
* `PING RESPONSE` **MUST NOT** be forwarded - this command is used by
    **directly connected nodes** to tune transmit power
* Nodes observing the `PING RESPONSE` **MAY** use the information to
    tune their own transmit power (both original requestor and observers)

## 2.4. `Block` Chain Coalesce
Upon the observance of a `block`, multiple participants may broadcast 
their own `block` attached to the same `LAST HASH` - creating a
one-to-many association between `LAST HASH` and `NEXT HASH`
(forks of the `block` chain).

Mesh LoRa nodes are **REQUIRED** to mitigate `block` forking by
coalescing local `blocks` to a chain before forwarding. As an automata
mechanism, the mesh eventually evolves toward singular `block` chain
via these semantics by the propagation of `blocks`.

### Algorithm for Coalescing Blocks
While the node awaits the ability to transmit, it coalesces
`blocks` for the `label` having a common `LAST HASH`.
1. A `block` is chosen to chain to the `LAST HASH` and establishes
   the first `NEXT HASH`
2. All subsequent `blocks` are updated to use the previous
   `NEXT HASH` as their `LAST HASH`




# 3. LoRa Congestion Concerns
LoRa is a broadcast based paradigm leading to congestion in dense
environments (i.e. lots of LoRa nodes all broadcasting on the same
LoRa channel). Current mesh LoRa implementations use a single
LoRa channel and have therefore focused on mitigating congestion
by creating specialized LoRa packet semantics.

As usage of LoRa isn't regulated, specialized LoRa packet semantics
are at best "socially enforced" by local communities. Mesh LoRa
proposes a design that leverages the distributed storage pattern
allowing nodes to use multiple LoRa channels to mitigate congestion
([RFC - Mesh LoRa RF Protocol](https://github.com/redengin/enmesh/wiki/RFC-%E2%80%90-Mesh-LoRa-RF-Protocol))
thereby robust to congestion (including attempts to jam LoRa networks).

## 3.1. Mesh LoRa Flood Semantics
The Mesh LoRa `label` and `block` chain semantics **SHOULD** be
leveraged to minimize LoRa congestion. Guidance on flood semantics
is provided by [RFC - Mesh LoRa RF Protocol](https://github.com/redengin/enmesh/wiki/RFC-%E2%80%90-Mesh-LoRa-RF-Protocol)
which prescribes:
> To reduce congestion, Mesh LoRa nodes **MUST** only rebroadcast `blocks`
> on the Mesh LoRa channel if there is a immediate `label` subscriber.
>
> Mesh LoRa nodes monitor for congestion and leverage the
> `SHARD ADVERTISEMENT` semantics to create additional Mesh LoRa
> channels to mitigate congestion on primary Mesh LoRa channel(s).

# References
<!-- identify the references -->

# Appendix
<!-- demonstrate the use of this design -->

# Acknowledgements
<!-- give thanks to contributions -->

# Contributors
<!-- identify contributors that support this design -->

# Authors Contact Information
<!-- provide email, phone, etc. to engage with the authors -->
