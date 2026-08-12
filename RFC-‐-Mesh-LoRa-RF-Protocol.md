Mesh LoRa RF Protocol
==============================================================
# Abstract
The use of LoRa has expanded as [RFC-8376](https://datatracker.ietf.org/doc/html/rfc8376) predicted.
Mesh LoRa implementations allow users to communicate with others beyond the reach of their LoRa radio.
Current Mesh LoRa implementations are now struggling to provide transmit availability as the density
of nodes increases.

Mesh LoRa provides value by
* Mitigating LoRa channel contention - allowing all participants (even those in dense LoRa environments)
   both upstream and downstream access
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
* Increase Coordination - platforms (e.g. Facebook) control access
  to information toward monetization
  * rather than prioritize interactions that would increase the coordination,
    the algorithms specifically de-prioritize coordination to increase
    interactions where the user has no agency. By minimizing agency, platform
    usage is maximized by creating endless rabbit holes to explore rather
    than leverage agency to resolve the local issues.
* Increase Anonymity - internet based communications provide many vectors
    to de-anonymize the participants
  * The evolution of the internet has maximized it's ability to de-anonymize
    users toward monetization of targeted marketing. As well, this ability to
    de-anonymize a user has been used by governments to control speech.

### Growing interest in user control of communications
* [Reticulum](https://reticulum.network/manual/Reticulum%20Manual.pdf)
  cryptography-based networking stack for building local and wide-area networks
* [Solid](https://en.wikipedia.org/wiki/Solid_(web_decentralization_project))
  a platform for [linked-data](https://en.wikipedia.org/wiki/Linked_data) applications that are completely decentralized and fully under
  users' control

### Re-enforcing LoRa design 
LoRa was designed to be near impossible to jam -
[chirp spread spectrum (CSS)](https://en.wikipedia.org/wiki/Chirp_spread_spectrum)
was designed to mitigate jamming (denial of service by transmitting noise into the RF band).
Mesh LoRa **should** be equally robust to denial-of-service attacks (caused by
either density or malicious actors).

LoRa provides an anonymous broadcast channel - Mesh LoRa **should** leverage
[Mesh LoRa Anonymity](RFC-%E2%80%90-Mesh-LoRa-Anonymity) to minimize the user's
risk of de-anonymization. 


RFC-XXXX
------------------------------------------------------------------------------
### 1. Introduction
Current mesh LoRa protocols are not **robust** because they use a
**single LoRa channel**. Under dense LoRa environments (or due to a bad-actor
node that overly transmits) LoRa participants can be denied access to transmit.
LoRa participants unable to transmit are **disenfranchised** from the mesh.

The paradigm shift is to look at mesh networking as distributed attempt
to provide duplex(both receive and transmit) access. Mesh LoRa maximizes
anonymity and duplex access by leveraging the Store-and-Forward pattern.
Routing protocols were designed to maximize bandwidth - at the cost of
lower anonymity and increased contention for transmit access.

### Store-and-Forward Pattern
Mesh LoRa communications converge via [Store and Forward](https://en.wikipedia.org/wiki/Store_and_forward).
Each participant node in Mesh LoRa maintains a cache of content to support
nearby participants (a [CDN](https://en.wikipedia.org/wiki/Content_delivery_network)).
As Mesh LoRa nodes have limited storage, they will prioritize caching per the
needs of their shard participants.

### Mesh of Shards
To overcome the **non-robust** use of a single mesh LoRa channel,
Mesh LoRa nodes will use multiple LoRa channels. Mesh LoRa nodes will
seek out a local LoRa channel (shard) to maximize the user's communication
needs. The store-and-forward pattern allows these shard communications to
eventually be synchronized across the mesh.

The shard provides timely communications between all shard participants -
as they use a common local LoRa channel for communication.

#### Shard Nodes Types
As LoRa communications are range based, there will be two classes of
`shard` nodes
* local nodes - only able to communicate with near nodes
* long-range nodes - able to communicate with distant node(s)

Where the `shard local nodes` are locked into a shard,
`shard long-range nodes` in allow synchronization with the greater mesh - 
the bridging of shards.

##### Node Design Guidance
* Use multiple LoRa radios to simultaneously provide timely synchronization of
    `shards` - one LoRa radio per `shard`
  * if the number of LoRa radios is less than the number of `shards`, the
      participant node will time-divide a LoRa radio to service one `shard` at
      a time - reducing the timeliness of the unserviced `shards`.
* Maximize storage (per support of the store-and-forward pattern) to
    increase likelihood that communications will eventually reach
    beyond the shard.

### Mesh LoRa Robustness
Under Mesh LoRa, there are **no defined LoRa channels**.

Mesh LoRa participants constantly seek/create `shards` per their
communication needs
* timeliness - minimize the time to destination
* bandwidth - maximize bandwidth for large transfers
* storage - maximize the duration that content will be preserved
     inside the mesh

A Beta-Reputation algorithm is used by each node to track the
performance of a `shard` LoRa channel toward the above needs
per the participant's communications and observed responses.

#### Managing the LoRa Spectrum
While the following design mitigates the ability of a bad-actor to deny
transmit access, bad-actor's **should** be de-anonymized to mitigate their
impact (and expose their intent) toward maximizing access to LoRa.

#### [Mesopredators](https://en.wikipedia.org/wiki/Mesopredator_release_hypothesis)
Most participants of Mesh LoRa don't want to be concerned about the
survival of the mesh (or LoRa). For user-maintained-networks, there only needs to
be a small crowd of concerned participants that will actively hunt
bad actors - de-anonymizing the bad actor and motivating the bad actor to
observe the norms.

As Mesh LoRa protocols focus on anonymity, hunting efforts must create
their own methods to de-anonymize a LoRa participant.


### 2. Terminology
* [LoRa](https://en.wikipedia.org/wiki/LoRa) - 
    LoRa is a physical proprietary radio communication technique
    based on spread spectrum modulation supporting half-duplex
    communication at [0.3 ... 27] kbit/s.
* [Beta Reputation System](https://www.mn.uio.no/ifi/english/people/aca/josang/publications/ji2002-bled.pdf) -
    Where most `Reputation Systems` require additional traffic to
    coordinate the reputation of nodes, `Beta Reputation Systems`
    allow each node to observe the response of their peers to
    judge which peer(s) best support their needs - where `contract(s)`
    define the performance of peers toward the need.
 
### 3. Overview
Half-duplex broadcast networks didn't evolve - as full-duplex routing
came into fashion (aka internet protocol).

LoRa (as a half-duplex broadcast) provides a new opportunity to
evolve these forgotten protocols to create a fully distributed
network.


This design focuses on supporting duplex communication on a
half-duplex broadcast based network.

LoRa (a half-duplex broadcast) 


#### LoRa RF usage is described by the following properties
* frequency (F) - center frequency
* band width (BW) - width of the RF band
* spreading-factor (SF) - (aka chirp rate)
  * Chirp protocol allows LoRa participants to communicate below the
    noise floor of the RF spectrum of the environment
  * spreading-factors are orthogonal on the RF spectrum  
      each spreading-factor is effectively a separate LoRa Channel

LoRa transmissions use a 'coding rate'
[Forward Error Correction (FEC)](https://en.wikipedia.org/wiki/Error_correction_code)
which adds overhead to the transmission.

LoRa Channel 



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

* Use of a LoRa channel must allow all local participants to transmit
  * When a node observes contention for transmit, the node must delay
      it's own transmissions to allow access to others
* Each node in Mesh LoRa provides store-and-forward functionality -
    allowing autonomous eventual mesh synchronization
  * When a node faces storage constraints
     * packets can be dropped from the store-and-forward cache
     * storage of local shard communications takes precedence as  
       Mesh Lora is focused on increasing access to local users. The
       ability to connect local users to a greater mesh is secondary.

### 4. Architecture
Per the [OSI model](https://en.wikipedia.org/wiki/OSI_model) the `media layer`
can be decoupled from the `host layer`. This decoupling allows implementations
(e.g. Meshtastic, MeshCore, Reticulum) to focus on functionality provided at
the `host layer`.

This design provides an evolving `media layer` protocol toward:
* maximizing transmit access - ability of a user to send information into the mesh
* maximizing anonymity - transmissions **should** not expose the user's location

#### Store-and-Forward Paradigm
Every node maintains a cache of LoRa packets labeled by the destination -
allowing the destination node to query for packets when they didn't observe
the original LoRa transmission.

As each shard node is able to observe the transmissions of the shard, they
only transmit their cached data if the observed cached data is incomplete.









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