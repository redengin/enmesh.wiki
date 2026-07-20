Mesh LoRa RF Protocol
==============================================================
# Abstract
The use of LoRa has expanded as [RFC-8376](https://datatracker.ietf.org/doc/html/rfc8376) predicted.
Mesh LoRa implementations allow users to communicate with others beyond the reach of their LoRa radio.
Current Mesh LoRa implementations are now struggling to provide transmit availability as the density
of nodes increases.

Mesh LoRa provides value by
* Ensuring transmit availability in dense LoRa environments
* Providing anonymity - [Mesh LoRa Anonymity](RFC-%E2%80%90-Mesh-LoRa-Anonymity)

# Status of This Memo
This is an internet Standards Track document.

# Copyright Notice
Copyright (c) 2021 IETF Trust and the persons identified as the document authors. All rights reserved.

This document is subject to BCP 78 and the IETF Trust's Legal Provisions Relating to IETF Documents (https://trustee.ietf.org/license-info) in effect on the date of publication of this document. Please review these documents carefully, as they describe your rights and restrictions with respect to this document. Code Components extracted from this document must include Simplified BSD License text as described in Section 4.e of the Trust Legal Provisions and are provided without warranty as described in the Simplified BSD License.

Motivation
==============================================================================
LoRa was designed to be near impossible to jam -
[chirp spread spectrum (CSS)](https://en.wikipedia.org/wiki/Chirp_spread_spectrum)
was designed to mitigate jamming (denial of service by transmitting noise into the RF band).
Mesh LoRa **should** be equally robust to denial-of-service attacks (caused by
either density or malicious actors).

As a long-range RF protocol, identifying the location of the sender **should**
be difficult - providing greater anonymity to the users of Mesh LoRa.
Anonymity ([Mesh LoRa Anonymity](RFC-%E2%80%90-Mesh-LoRa-Anonymity)) is a
primary design concern of Mesh LoRa.

There is a growing desire for user-maintained-networks (vs use of service
provided networks such as the internet) to increase the user-community
control of the information. Designs like
[Reticulum](https://reticulum.network/manual/Reticulum%20Manual.pdf)
demonstrate how a user-maintained-network can be created and bridged
across the internet.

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