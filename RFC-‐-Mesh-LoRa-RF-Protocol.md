Mesh LoRa RF Protocol
==============================================================
# Abstract
The use of LoRa has expanded as [RFC-8376](https://datatracker.ietf.org/doc/html/rfc8376) predicted.
Mesh LoRa implementations allow users to communicate with others beyond the reach of their LoRa radio.
Current Mesh LoRa implementations are now struggling with managing transmit availability as the density of nodes increases.

Mesh LoRa provides value by
* Increasing access to transmit and receive - by using multiple LoRa channels
* Increasing access to data - by providing cached data that is synchronized across the Mesh LoRa participants
  - Mesh LoRa doesn't have the bandwidth to support timely transfers of large data
    - user's should use [URIs](https://en.wikipedia.org/wiki/Uniform_Resource_Identifier) to large data, to provide
      high-bandwidth access to data.
  - [URNs](https://en.wikipedia.org/wiki/Uniform_Resource_Name) - allow the users to identify the 'name' of the data
     - Mesh LoRa nodes can use their storage to provide Mesh LoRa access to information - at low bandwidth over LoRa
       - where currently storage capacity of LoRa nodes is very limited, these nodes can be easily modified to
         use additional storage (sdcard, usb drive, etc.)


<!--
This design seeks to maximize anonymity [Mesh LoRa Anonymity](RFC-%E2%80%90-Mesh-LoRa-Anonymity) while
also ensuring transmit availability for Mesh LoRa participants.

Current Mesh LoRa implementations are easily spammed, a bad-actor can send lots of low-value messages (e.g. advertisements, troll-bots).
This design allows Mesh LoRa users to judge communications and organically control the forwarding of messages on the mesh.
-->

# Status of This Memo
This is an internet Standards Track document.

# Copyright Notice
Copyright (c) 2021 IETF Trust and the persons identified as the document authors. All rights reserved.

This document is subject to BCP 78 and the IETF Trust's Legal Provisions Relating to IETF Documents (https://trustee.ietf.org/license-info) in effect on the date of publication of this document. Please review these documents carefully, as they describe your rights and restrictions with respect to this document. Code Components extracted from this document must include Simplified BSD License text as described in Section 4.e of the Trust Legal Provisions and are provided without warranty as described in the Simplified BSD License.

Motivation
==============================================================================
Current mesh implementations using LoRa are struggling to provide transmit
availability. Current mesh implementations use a single LoRa channel.
As the density of users increases, contention for the LoRa channel reduces
transmit availability.

Bad-actor LoRa nodes within the mesh topography are able to create a
denial of service attack, by constantly transmitting on a LoRa channel.

Mesh LoRa design mitigates the denial of service attack by
a bad-actor constantly transmitting on a LoRa channel.

Mesh LoRa design prioritizes anonymity (see [Mesh LoRa Anonymity](RFC-%E2%80%90-Mesh-LoRa-Anonymity)).
Anonymization using internet protocol must create large amounts of traffic to obscure the
location of the user. Designing Mesh LoRa toward anonymity, mitigates the need for this additional
traffic to obscure the location of the sender. [LPWAN/LoraWan](https://datatracker.ietf.org/doc/html/rfc8376)
focuses on leveraging internet protocol [IP](https://datatracker.ietf.org/doc/html/rfc791) -
providing a design for LoRa mesh protocols that seek to match IP qualities (low anonymity).

### Timeliness - delay between the sender and receiver
Current LoRa mesh protocols follow the internet protocol routing paradigm to minimize
timeliness. These routing protocols allow de-anonymization.

As an anonymous protocol, Mesh LoRa can't guarantee timeliness, but per design
can minimize the timeliness - matching or exceeding the timeliness of other routing protocols.


LoRa design provides communication channels that only allow **one node** to transmit at a time.
Allowing a single bad-actor to deny service to 

Mesh LoRa needs to be robust to bad-actors that deny access to transmit. 

RFC-XXXX
------------------------------------------------------------------------------
1. Introduction  
It is difficult to jam LoRa, as the LoRa RF protocol will always choose to receive
from the highest quality signal sender. LoRa can't be jammed by simply creating
noise on the RF spectrum - as LoRa is able to communicate even beneath the noise
floor.

LoRa discriminates traffic by discerning properties of the transmission
* frequency
* bandwidth
* spreading-factor
* coding-rate

Current mesh lora implementations are a P problem (as they use a single
LoRa channel) - allowing malicious actors to dominate the mesh once the
LoRa channel properties are known.

LoRa can be used to create NP problems by it's design toward properties.
As NP problems require polynomial time, the robustness of Mesh LoRa can
be measured by the frequency of the change of LoRa properties vs. the
time necessary to solve the NP problem.

2. Terminology
* [P problem vs NP problem](https://en.wikipedia.org/wiki/P_versus_NP_problem)
* [LoRa](https://en.wikipedia.org/wiki/LoRa)

3. Overview
### Leveraging the old
Before access to to internet was ubiquitous, users communicated over [BBS](https://en.wikipedia.org/wiki/Bulletin_board_system).
To connect to the BBS, one had to know a phone number (channel) and authenticate (username/password).
BBS users wanted to communicate across BBS nodes and created [Usenet](https://en.wikipedia.org/wiki/Usenet_newsgroup). Usenet is
still used today as it provides some anonymity.  
Accessing **private** Usenet forums requires authorization of the client/service - **private** channel participants vote to support access.


4. Architecture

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