Mesh LoRa RF Protocol
==============================================================
# Abstract
The use of LoRa has expanded as [RFC-8376](https://datatracker.ietf.org/doc/html/rfc8376) predicted.
Mesh LoRa implementations allow users to communicate with others beyond the reach of their LoRa radio.
Current Mesh LoRa implementations are now struggling to provide transmit availability as the density
of nodes increases.

Mesh LoRa provides value by
* Mitigating contention under dense LoRa environments
Increased access to transmit - by using multiple LoRa channels
  * mitigates the denial-of-service by a transmitter dominating transmit access
* Providing anonymity - [Mesh LoRa Anonymity](RFC-%E2%80%90-Mesh-LoRa-Anonymity)

<!--
* Increased access to data - provide cached data that is synchronized across the Mesh LoRa participants
  - Mesh LoRa doesn't have the bandwidth to support timely transfers of large data
    - user's should communicate [URLs](https://en.wikipedia.org/wiki/URL) to provide
      high-bandwidth access to data.
  - [URNs](https://en.wikipedia.org/wiki/Uniform_Resource_Name)
     - Mesh LoRa nodes can use their storage to provide access to information at low bandwidth over LoRa
       - where currently storage capacity of LoRa nodes is very limited, these nodes can be easily modified to
         use additional storage (sdcard, usb drive, etc.)
-->

# Status of This Memo
This is an internet Standards Track document.

# Copyright Notice
Copyright (c) 2021 IETF Trust and the persons identified as the document authors. All rights reserved.

This document is subject to BCP 78 and the IETF Trust's Legal Provisions Relating to IETF Documents (https://trustee.ietf.org/license-info) in effect on the date of publication of this document. Please review these documents carefully, as they describe your rights and restrictions with respect to this document. Code Components extracted from this document must include Simplified BSD License text as described in Section 4.e of the Trust Legal Provisions and are provided without warranty as described in the Simplified BSD License.

Motivation
==============================================================================
The LoRa [chirp spread spectrum (CSS)](https://en.wikipedia.org/wiki/Chirp_spread_spectrum)
was designed to mitigate jamming (denial of service by transmitting noise into the RF band).
LoRa selects the highest signal quality transmitter on a LoRa channel. A
malicious transmitter in the vicinity of users is able to deny access to a
specific LoRa channel. Mesh LoRa designs **shall** mitigate such
distributed-denial-of-service attacks.

Anonymity ([Mesh LoRa Anonymity](RFC-%E2%80%90-Mesh-LoRa-Anonymity)) is a
primary design concern. As an RF protocol, LoRa provides the opportunity to
maximize anonymity as it doesn't require access from any specific gateway.
Where IP traffic can be tracked by the ISP to identify the user, LoRa traffic
**should** be completely anonymous - requiring RF triangulation to locate the
sender.

The design of [Reticulum](https://reticulum.network/manual/Reticulum%20Manual.pdf)
identifies the core primitives secure robust decentralized communication with
low overhead.

RFC-XXXX
------------------------------------------------------------------------------

### 1. Introduction
Mesh LoRa design presents an opportunity to redesign information exchange
around [anonymity](RFC-%E2%80%90-Mesh-LoRa-Anonymity) - providing greater
anonymity than usage of IP networks.

Where IP networks focus on routing protocols that can be tracked by
observers to locate the sender and receiver, Mesh LoRa focuses on the
Store-and-Forward pattern - focusing on anonymous information exchange
in a timely manner (rather than focus on timeliness as the priority which
begets complex routing protocols).




As LoRa nodes are capable of connecting to the internet, IP <--> Mesh LoRa
bridges are possible. This allows Mesh LoRa nodes to provide anonymous
access to content from the internet - and IP users to access anonymous
content contained on Mesh LoRa.
* While current designs of commercial LoRa nodes provide minimal storage,
  adding large storage (sdcard, usb drive, etc.) to these nodes is possible.

The primary objective of Mesh LoRa is to share information anonymously.
Mesh LoRa nodes are analogous to a
[CDN](https://en.wikipedia.org/wiki/Content_delivery_network) -
while anonymizing both the source and consumption of the content.

Per the following design, a CDN store-and-forward paradigm supports:
* chat - small text transfer between users
  * timely communication - Mesh LoRa design prioritizes small data
      transfers
* file-transfer - ability to receive large data
  * eventual transfer - Mesh LoRa design de-prioritizes large data
        transfers



  

### 2. Terminology
* [P problem vs NP problem](https://en.wikipedia.org/wiki/P_versus_NP_problem)
* [LoRa](https://en.wikipedia.org/wiki/LoRa)

### 3. Overview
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

#### Robustness to malicious nodes
The simplest attack by `malicious nodes` is dominating transmit access - denying
transmit access to other nearby users of a LoRa channel. To mitigate this attack
Mesh LoRa needs the ability to switch LoRa channels.

#### Leveraging the old
Before access to to internet was ubiquitous, users communicated over [BBS](https://en.wikipedia.org/wiki/Bulletin_board_system).
To connect to the BBS, one had to know a phone number (channel) and authenticate (username/password).
BBS users wanted to communicate across BBS nodes and created [Usenet](https://en.wikipedia.org/wiki/Usenet_newsgroup). Usenet is
still used today as it provides some anonymity.  
Accessing **private** Usenet forums requires authorization of the client/service - **private** channel participants vote to support access.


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