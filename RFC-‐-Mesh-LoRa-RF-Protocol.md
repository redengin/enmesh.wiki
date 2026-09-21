Mesh LoRa RF Protocol
==============================================================
# Abstract
The use of LoRa has expanded as [RFC-8376](https://datatracker.ietf.org/doc/html/rfc8376) predicted.
Mesh LoRa implementations allow users to communicate with others beyond the reach of their LoRa radio.
Current Mesh LoRa implementations are now struggling to provide transmit availability as the density
of nodes increases.

Mesh LoRa provides value by
* Ensuring participants can both send and receive mesh data.
* Providing anonymity - [Mesh LoRa Anonymity](RFC-%E2%80%90-Mesh-LoRa-Anonymity)

# Status of This Memo
This is an internet Standards Track document.

# Copyright Notice
Copyright (c) 2021 IETF Trust and the persons identified as the document authors. All rights reserved.

This document is subject to BCP 78 and the IETF Trust's Legal Provisions Relating to IETF Documents (https://trustee.ietf.org/license-info) in effect on the date of publication of this document. Please review these documents carefully, as they describe your rights and restrictions with respect to this document. Code Components extracted from this document must include Simplified BSD License text as described in Section 4.e of the Trust Legal Provisions and are provided without warranty as described in the Simplified BSD License.

Motivation
==============================================================================
People need a more direct way to interact - especially with their local
community. The internet has diluted local community interactions.
* Increase Coordination - platforms control access to information toward monetization
  * rather than prioritize interactions that would increase the coordination,
    the algorithms specifically de-prioritize coordination to increase
    interactions where the user has no agency. By minimizing agency, platform
    usage is maximized by creating endless rabbit holes to explore rather
    than leverage agency to resolve the local issues.
* Increase Anonymity - internet based communications provide many vectors
    to de-anonymize the participants
  * The evolution of the internet has maximized it's ability to de-anonymize
    users - used by observers toward monetization and controlling speech.

### Growing use of Decentralized Networks
* [Reticulum](https://reticulum.network/manual/Reticulum%20Manual.pdf)
  cryptography-based networking stack for building local and wide-area networks
* [Solid](https://en.wikipedia.org/wiki/Solid_(web_decentralization_project))
  a platform for [linked-data](https://en.wikipedia.org/wiki/Linked_data)

Users are seeking out the ability to communicate without the interference of
platforms - returning the control of communication to the users.

### Re-enforcing LoRa design 
LoRa was designed to be near impossible to jam (denial of service by transmitting
noise into the RF band). [Chirp spread spectrum (CSS)](https://en.wikipedia.org/wiki/Chirp_spread_spectrum)
mitigates jamming - allowing communication even below the noise floor of the RF
channel.

Mesh LoRa is equally robust to denial-of-service attacks - 
participants shall always have transmit access.

RFC-XXXX
------------------------------------------------------------------------------
### 1. Terminology
* [LoRa](https://en.wikipedia.org/wiki/LoRa) -
    LoRa is a physical proprietary radio communication technique
    based on spread spectrum modulation supporting half-duplex
    communication at [0.3 ... 27] kbit/s.
* [Store and Forward](https://en.wikipedia.org/wiki/Store_and_forward) -
    Provides a delay tolerant network - communications propagate toward the end user(s).
* [Content Distribution Network (CDN)](https://en.wikipedia.org/wiki/Content_delivery_network) -
    CDNs provide high availability and performance by distributing content geographically closer
    to the end user.
* [Beta Reputation System](https://www.mn.uio.no/ifi/english/people/aca/josang/publications/ji2002-bled.pdf) -
    Where most `Reputation Systems` require additional meta-traffic to
    coordinate the reputation of nodes, `Beta Reputation Systems`
    eliminate the need for additional traffic when nodes can directly
    observe performance of peers. 

### 2. Introduction
Mesh LoRa follows in the footsteps of [FidoNet](https://en.wikipedia.org/wiki/FidoNet).
FidoNet provided global communication when communications were confined to dial-up
[modem](https://en.wikipedia.org/wiki/Modem).

Mesh LoRa is a distributed mesh - providing communication for local participants,
which is a shard of global communication. Shards can be connected toward
global communication by:
* creating Mesh LoRa nodes accessible to the shard, that provide access to other shards via LoRa
* internet bridges - Mesh LoRa nodes may support internet connectivity, providing
   access to shards via the internet.

LoRa transmissions are a geographical RF broadcast. Not all nodes within the
geographical range will be able to receive the transmission as LoRa
transmissions require line-of-sight for reception. For transmissions to
propagate across the mesh, Mesh LoRa nodes re-transmit the transmission via
LoRa. As LoRa transmissions are broadcasts, nodes which didn't observe
the original transmission may receive the forwarded message - propagating
communications toward a greater mesh range.

Mesh LoRa participants propagate transmissions beyond the reach of the
sender by a LoRa broadcast. Each Mesh LoRa node
re-broadcasts transmissions, forwarding the transmission toward participants
that didn't observe the original transmission.

#### LoRa channel
* frequency (F) - center frequency
  * US915 Partitioning: The 902–928 MHz spectrum is partitioned into 64 uplink channels of 125 kHz each and 8 uplink channels of 500 kHz
  * EU868 Partitioning: The 1 MHz total band is segmented into 8 orthogonal channels of 125 kHz each.  
* band width (BW) - width of the RF band
* spreading-factor (SF) - (aka chirp rate)
  * Chirp protocol allows LoRa participants to communicate below the
    noise floor of the RF spectrum of the environment
  * spreading-factors are orthogonal on the RF spectrum  
      each spreading-factor is effectively a separate LoRa Channel

TODO how does a broadcast based paradigm eventually synchronize....
 
Mesh LoRa follows the [Store and Forward](https://en.wikipedia.org/wiki/Store_and_forward)
paradigm. Each Mesh LoRa node is essentially a participant of a
[CDN](https://en.wikipedia.org/wiki/Content_delivery_network). By using the
CDN pattern no routing protocols are required - increasing the anonymity of
both senders and receivers. Anonymity under Mesh LoRa is further increased by
LoRa being a regional broadcast channel - further obfuscating the participant.

To ensure full-duplex access to the mesh, Mesh LoRa participants use multiple
LoRa channels (seeking out LoRa channels that support their needs).

This design coordinates the Mesh LoRa participants (shards) toward
eventual synchronization - much like [USENET](https://en.wikipedia.org/wiki/Usenet).

#### [Store and Forward](https://en.wikipedia.org/wiki/Store_and_forward)
Each participant node in Mesh LoRa maintains a cache of content to support
participants (aka [CDN](https://en.wikipedia.org/wiki/Content_delivery_network)).

#### Mesh of Shards
Mesh LoRa nodes will seek out shards (LoRa channels) that maximize
the user's communication needs (timeliness, bandwidth, caching, etc.).

Node Types
* local only - only able to communicate with nearby nodes
* long-range - able to communicate with distant node(s)
   * LoRa nodes with greater range (aka repeaters)
   * bridged - nodes with access to non-LoRa channels (e.g. internet)

##### Long-Range Node Design Guidance
* Use multiple LoRa radios to provide timely synchronization of
    `shards` - one LoRa radio per `shard`
  * if the number of LoRa radios is less than the number of `shards`, the
      node must time-divide `shard` service - delaying data synchronization
      and decreasing the timeliness of the `shard`.
* Maximize storage
  * minimize the need for data retransmissions by storing the data
    locally to progress data transfer.

### Mesh LoRa Robustness
Under Mesh LoRa, there are **no defined LoRa channels**. This makes
Mesh LoRa robust to malicious actors that overly transmit on a LoRa channel
denying transmit access to other participants.

A Beta-Reputation algorithm is used by each participant to prioritize usage of a
`shard` toward the communication needs.

Mesh LoRa participants constantly seek/create `shards` per their
communication needs
* timeliness - minimize the time to destination
* bandwidth - maximize bandwidth for large transfers
* storage - maximize the duration that content will be preserved
     inside the mesh

##### [Mesopredators](https://en.wikipedia.org/wiki/Mesopredator_release_hypothesis)
Most participants of Mesh LoRa don't want to be concerned about the
`bad actors`. For user-maintained-networks, there only needs to
be a small crowd of concerned participants that will actively hunt
`bad actors` - de-anonymizing them to motivate observation of the norms.

As Mesh LoRa protocols focus on anonymity, hunting efforts must create
their own methods to de-anonymize a LoRa participant.

### 3. Overview

#### How do LoRa radios handle contention on a LoRa Channel?
LoRa radios seek out the "loudest" transmitter in the vicinity. When there
are multiple nodes transmitting on a LoRa channel, the participant's node
will only see the "loudest" transmitter.

LoRa radios are very sensitive (capable of communication below the noise
floor). LoRa nodes that use excessive `Tx Gain` reduce the transmit access
to other participants in the vicinity.

#### Mesh LoRa Contract
`Reputation Systems` are guided by a contract that defines the norms for
system participants. Mesh LoRa design seeks to maximize the number of 
participants - even at the cost of increased latency and lower bandwidth.

##### Contract
* Use of a LoRa channel must allow all local participants to transmit
  * When a node observes contention for transmit, the node must delay
      it's own transmissions to allow access to others
* Each node in Mesh LoRa provides store-and-forward functionality -
    supporting autonomous eventual synchronization
  * As storage is limited, nodes are free to drop packets 
     per their discretion
     * to maximize service, packets for `local users` have storage
          priority.

### 4. Architecture
Per the [OSI model](https://en.wikipedia.org/wiki/OSI_model) the `media layer`
can be decoupled from the `host layer`. This decoupling allows implementations
(e.g. Meshtastic, MeshCore, Reticulum) to focus on functionality provided at
the `host layer`.

This design provides an evolving `media layer` protocol toward:
* maximizing transmit access - ability of a user to send information into the mesh
* maximizing anonymity - transmissions **should** not expose the user's location

#### Store-and-Forward Paradigm
Every node maintains a cache of Mesh LoRa packets labeled by the destination
* upon storage constraints, the node should prioritize storage of packets
    relevant to their participants
   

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