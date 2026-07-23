Mesh LoRa RF Protocol
==============================================================
# Abstract
The use of LoRa has expanded as [RFC-8376](https://datatracker.ietf.org/doc/html/rfc8376) predicted.
Mesh LoRa implementations allow users to communicate with others beyond the reach of their LoRa radio.
Current Mesh LoRa implementations are now struggling to provide transmit availability as the density
of nodes increases.

Mesh LoRa provides value by
* Eliminating LoRa channel contention - allowing all participants (even those in dense LoRa environments)
   equal access to the mesh.
* Providing anonymity - [Mesh LoRa Anonymity](RFC-%E2%80%90-Mesh-LoRa-Anonymity)

# Status of This Memo
This is an internet Standards Track document.

# Copyright Notice
Copyright (c) 2021 IETF Trust and the persons identified as the document authors. All rights reserved.

This document is subject to BCP 78 and the IETF Trust's Legal Provisions Relating to IETF Documents (https://trustee.ietf.org/license-info) in effect on the date of publication of this document. Please review these documents carefully, as they describe your rights and restrictions with respect to this document. Code Components extracted from this document must include Simplified BSD License text as described in Section 4.e of the Trust Legal Provisions and are provided without warranty as described in the Simplified BSD License.

Motivation
==============================================================================
The internet hasn't evolved to increase coordination of people - instead the
algorithms are focused on monetization by maximizing usage. To maximize usage,
these algorithms don't maximize coordination, but rather prioritize providing
content that will lead the user to keep clicking.

For a network to maximize coordination it must not be monetizable - as
monetization has always lead to biased information.


 


LoRa was designed to be near impossible to jam -
[chirp spread spectrum (CSS)](https://en.wikipedia.org/wiki/Chirp_spread_spectrum)
was designed to mitigate jamming (denial of service by transmitting noise into the RF band).
Mesh LoRa **should** be equally robust to denial-of-service attacks (caused by
either density or malicious actors).

As a long-range RF protocol, identifying the location of the sender **should**
be difficult - providing greater anonymity to the users of Mesh LoRa.
Anonymity ([Mesh LoRa Anonymity](RFC-%E2%80%90-Mesh-LoRa-Anonymity)) is a
primary design concern of Mesh LoRa.

There is a growing desire for user-maintained-networks 

 (versus use of service
provided networks such as the internet) to increase the user-community control
 of the information. Designs like
[Reticulum](https://reticulum.network/manual/Reticulum%20Manual.pdf)
demonstrate how a user-maintained-network can be created and bridged
across the internet.

RFC-XXXX
------------------------------------------------------------------------------
### 1. Introduction
The primary weakness of current mesh LoRa protocols comes from the use a
**single LoRa channel**. Under dense LoRa environments (or due to a bad-actor
node that overly transmits), mesh participants struggles with contention for
access to transmit. Mesh participants unable to transmit are
**disenfranchised** from the mesh.

#### Use of Multiple LoRa Channels
By supporting multiple LoRa channels, the mesh can be made **robust** to
denial of transmit access. The following design, allows the mesh to
dynamically evolve itself toward maximizing transmit access.

The use of multiple LoRa channels is supported by current hardware -
but only one LoRa channel can be used to receive/transmit at a time.
When the user is unable to transmit on the primary channel, they will
attempt to transmit on secondary channels - the mesh will therefore
evolve to maximize participant access.

##### [Mesopredators](https://en.wikipedia.org/wiki/Mesopredator_release_hypothesis)
Most participants of Mesh LoRa don't want to be concerned about the
survival of the mesh. For user-maintained-networks, there only needs to
be a small crowd of concerned participants that will actively hunt
bad actors - de-anonymizing the bad actor and motivating the bad actor to
observe the norms of the mesh.

To maximize anonymity, Mesh LoRa **shouldn't** support hunting via it's
protocols - rather hunting should require RF triangulation.

#### Mesh of Meshes
Nodes within a local vicinity will leverage alternative LoRa channels access
the mesh. These local vicinity communications are essentially a shard of the mesh.
To connect mesh shards, nodes with longer-range access bridge communications
via a LoRa channel supported by their long-distance peers.

**Guidance** - Long-range nodes **should** have multiple LoRa radios to
maximize the mesh bandwidth available for their local-vicinity participants.
Long-range nodes without multiple LoRa radios can still support Mesh LoRa,
but the transition between LoRa channels will greatly reduce bandwidth
available to the local-vicinity users.


### 2. Terminology
* [LoRa](https://en.wikipedia.org/wiki/LoRa) - 
    LoRa is a physical proprietary radio communication technique
    based on spread spectrum modulation supporting half-duplex
    communication at [0.3 ... 27] kbit/s.
* [Beta Reputation System](https://www.mn.uio.no/ifi/english/people/aca/josang/publications/ji2002-bled.pdf) -
    Where most `Reputation Systems` require additional traffic to
    coordinate the reputation of nodes, `Beta Reputation Systems`
    allow each node to leverage statistics (Beta Probability) to create
    their own judgement of peer nodes by LoRa observations - aka the
    likelihood that including a peer will support access to the mesh. 

### 3. Overview

#### What is a LoRa Channel?
A LoRa Channel is described by the following properties
* frequency - center frequency
* bandwidth - width of the RF band (wider bandwidth allows higher data rates
              and better collision avoidance)
* spreading-factor - chirp rate (balances data rates vs transmission range)  
     spreading-factors are orthogonal - providing further segregation of LoRa
     traffic to non-interfering RF transmissions. 

In addition, LoRa channel transmissions use a 'coding rate' which defines
the [Forward Error Correction (FEC)](https://en.wikipedia.org/wiki/Error_correction_code)
overhead - where higher FEC overhead reduces data rate to overcome noisy
environments.

#### How do LoRa radios handle contention on a LoRa Channel?
LoRa radios seek out the "loudest" transmitter in the vicinity. When there
are multiple nodes transmitting on a LoRa channel, the participant's node
will only see the "loudest" transmitter.

LoRa radios are very sensitive (capable of communication below the noise
floor). LoRa nodes that use excessive `Tx Gain` reduce the transmit access
to other participants in the vicinity.

#### Contract for Mesh LoRa access
`Reputation Systems` are guided by a contract that defines the norms for
system participants. Mesh LoRa design seeks to maximize the number of 
participants - even at the cost of increased latency and lower bandwidth.

* Use of a LoRa channel must allow all local participants to transmit
  * When a node observes contention for transmit, the node must delay
      it's own transmissions to allow access to others




### 4. Architecture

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