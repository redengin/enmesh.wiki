Mesh LoRa RF Protocol
==============================================================
# Abstract
This document describes how to leverage the Mesh LoRa Network
protocol to maximize transmit access to the mesh.

# Status of This Memo
This is an internet Standards Track Draft (curated locally).

#### IN-WORK
this document is incomplete, but being actively worked.

# Copyright Notice
Copyright (c) 2021 IETF Trust and the persons identified as the document authors. All rights reserved.

This document is subject to BCP 78 and the IETF Trust's Legal Provisions Relating to IETF Documents (https://trustee.ietf.org/license-info) in effect on the date of publication of this document. Please review these documents carefully, as they describe your rights and restrictions with respect to this document. Code Components extracted from this document must include Simplified BSD License text as described in Section 4.e of the Trust Legal Provisions and are provided without warranty as described in the Simplified BSD License.

# 1. Introduction
Current LoRa mesh implementations struggle to provide transmit access in dense
LoRa environments. The primary constraint is the current LoRa mesh design to
only support a single LoRa channel - creating topographical congestion of the
LoRa channel.

Mesh LoRa leverages the [Mesh LoRa Network Protocol](https://github.com/redengin/enmesh/wiki/RFC-%E2%80%90-Mesh-LoRa-Network-Protocol)
to allow nodes to autonomously organize additional LoRa channels (`shards`) to
communicate with the mesh. `Shard` participants reduce LoRa congestion by minimizing
their transmit power to meet the minimal topographical range necessary to support
`shard` participants. As the `shard` range increases, `shards` are able to provide
timely communication of local content even when the universal mesh isn't reachable.  

# 1.1. Terminology
* [Beta Reputation System](https://www.mn.uio.no/ifi/english/people/aca/josang/publications/ji2002-bled.pdf) -
    Where most `Reputation Systems` require additional traffic to
    coordinate the reputation of nodes, `Beta Reputation Systems`
    eliminate the need for additional traffic as nodes can directly
    observe performance of peers.

# 2. Usage of LoRa Channels
As broadcast based RF, nearby participants must share the LoRa channel -
only one participant can be active on the channel at a time. In dense
environments, competition for the LoRa channel can greatly reduce or even
lead to complete denial of service to the mesh.

LoRa was created to be unjammable and Mesh LoRa upholds that design objective.
Mesh LoRa doesn't define any LoRa channels - mitigating the congestion due to
dense participants, as well as malicious interference (aka local LoRa nodes
jamming a LoRa channel).

Instead, Mesh LoRa provides the guidance to node firmware to autonomously
organize on LoRa channels in support of the mesh.

## 2.1. Defining a Regional Primary LoRa Channel
While Mesh LoRa doesn't require a primary LoRa channel, defining a primary
LoRa channel allows new participants to easily join the mesh - where the
alternative would require new participants to spend 10's of hours exploring
the LoRa channel space to search out an established channel before they could
begin.

## 2.2. Supporting Shards (usage of additional LoRa channels)
Mesh LoRa nodes are able to leverage multiple LoRa channels and maintain communication
with the mesh by:
* Having multiple radios - maximizes mesh throughput
* Time-Dividing a radio - reduces mesh throughput
   * for N channels, mesh throughput: 1/N - (`CHAIN SUBSCRIBE` rebroadcast delay)

These secondary LoRa channels of Mesh LoRa are `shards` of the universal mesh.
`Shards` are local (since LoRa is range based), allowing `shards` to provide
timely communication of local `label` content even when the universal mesh is
unreachable.

### 2.2.1. Autonomous Decision to Shard
By observing the performance of a LoRa channel via a Beta Reputation Algorithm,
each node makes it's own autonomous decision to shard, based on observed
performance of the LoRa channel.

When a LoRa channel fails to perform per the needs of the participant:
  1. node **SHOULD** try the observed `SHARD ADVERTISEMENTS`
  2. node **CAN** advertise yet-another-shard to gather nearby nodes
     toward common mesh needs.

#### Mesh LoRa Reputation Primitives
The common *needs* of a node can be describe by the following:
* `label` blocks required by the node are received in a timely fashion 
* node is able to transmit `label` blocks in a timely fashion
  
### 2.2.2. Range Limiting a `Shard`
To maximize the access to LoRa, `shard` participants **SHOULD** minimize
their transmit power to reduce the range of their LoRa broadcasts.

#### `Shard` Transmit Power Algorithm
  1. Upon joining the `shard`, the node **SHOULD** send a `PING REQUEST`
  2. Nodes observing the `PING REQUEST` **SHOULD** respond with a
     `PING RESPONSE`
  3. Handling the `PING RESPONSE`s
    * if there are no `PING RESPONSE`s, the node can send a new
      `PING REQUEST` using higher transmit power
    * if there are more `PING RESPONSE`s than the last time,
      the node **SHOULD** send a `PING REQUEST` at a lower transmit
      power
    * if the `PING RESPONSE` count remains the same, the node
      **SHOULD** send a `PING REQUEST` at a lower transmit power
    * if there are fewer `PING RESPONSE`s than the last time,
      the node **SHOULD** use it's previous `PING REQUEST` transmit power

This algorithm **SHOULD** be run periodically
(**AT LEAST** once every day) while participating on the shard.



Security Considerations
==============================================================================

IANA Considerations
==============================================================================

References
==============================================================================

Appendix
==============================================================================

Acknowledgements
==============================================================================
* Stephen Holstein (sneakernet.app@gmail.com)