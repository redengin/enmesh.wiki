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
to allow nodes to autonomously organize additional LoRa channels (shards) to
communicate with the mesh. Shard participants also reduce LoRa congestion
by minimizing their transmit power to meet the minimal topographical range
necessary to support shard participants. 

# 1.1. Terminology
* [Beta Reputation System](https://www.mn.uio.no/ifi/english/people/aca/josang/publications/ji2002-bled.pdf) -
    Where most `Reputation Systems` require additional traffic to
    coordinate the reputation of nodes, `Beta Reputation Systems`
    eliminate the need for additional traffic as nodes can directly
    observe performance of peers.

# 2. Usage of LoRa Channels
LoRa usage follows the pattern of increasing in density before expansion of
topographical range. For low-density environments, using a single LoRa
channel is sufficient to provide transmit access.

## 2.1. Defining a Primary LoRa Channel
While Mesh LoRa doesn't require a primary LoRa channel, defining a primary
LoRa channel minimizes the barrier to entry for new participants -
alleviating the need to explore the large RF space of LoRa channels to find
peers.

## 2.2. Autonomous Shards (usage of additional LoRa channels)
Mesh LoRa nodes are able to leverage multiple LoRa channels and maintain communication
with the mesh by:
* Having multiple radios - maximizes mesh throughput
* Time-Dividing a radio - reduces mesh throughput
   * for N channels, mesh throughput: 1/N - (`CHAIN SUBSCRIBE` rebroadcast delay)

### 2.2.1. Autonomous Decision to Shard
By observing the performance of LoRa channel via a Beta Reputation Algorithm,
each node can make it's own autonomous decision based on performance of
the LoRa channel toward the mesh.

When a LoRa channel fails to perform per the needs of the participant, the
participant can try the advertised `shards`. If all known `shards` fail to
meet the participant's needs, it can advertise yet-another-shard to gather
other participants toward it's mesh needs.

#### Mesh LoRa Reputation Primitives
The common *need* of a participant can be describe by the following:
* `label` blocks required by the participant are received in a timely fashion 
* participant is able to transmit `label` blocks in a timely fashion
  (aka minimal LoRa congestion)
  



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