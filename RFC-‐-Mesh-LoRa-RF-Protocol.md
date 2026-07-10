Mesh LoRa RF Protocol
==============================================================
# Abstract
The use of LoRa has expanded as [RFC-8376](https://datatracker.ietf.org/doc/html/rfc8376) predicted.
Mesh LoRa implementations allow users to communicate with others beyond the reach of their LoRa radio.
Current Mesh LoRa implementations are now struggling with managing transmit availability as the density of nodes increases.

Mesh LoRa provides value by
* Providing anonymity - [Mesh LoRa Anonymity](RFC-%E2%80%90-Mesh-LoRa-Anonymity)
* Increased access to transmit - by using multiple LoRa channels
  * mitigates the denial-of-service by a transmitter dominating transmit access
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
LoRa selects the highest signal quality transmitter on a LoRa channel. A malicious
transmitter in the vicinity of users is able to deny users access to the LoRa channel.
Mesh LoRa designs **shall** mitigate such distributed-denial-of-service attacks.

Anonymity ([Mesh LoRa Anonymity](RFC-%E2%80%90-Mesh-LoRa-Anonymity)) is a primary
design concern. Internet protocols don't consider 'anonymity' as a primary design
concern - resulting in complex traffic algorithms to obfuscate the identity of the
user. As an RF protocol, LoRa provides the opportunity to maximize anonymity as it
doesn't require access from any specific gateway. Where IP traffic can be tracked by
the ISP to identify the user, LoRa traffic **should** be completely anonymous -
requiring RF triangulation to locate the sender.  



### Timeliness - delay between the sender and receiver
The internet has minimized delay by creating routing protocols that expose the
sender's location. Users seeking anonymity under internet routing protocols
create lots of traffic to obfuscate their location
(e.g. [onion routing](https://en.wikipedia.org/wiki/Onion_routing)) incurring
large delays.

By designing Mesh LoRa towards anonymity, users don't have to obfuscate
their location by 

By designing Mesh LoRa routing protocols towards anonymity, timeliness of
anonymous transfers can be dramatically minimized - albeit at much lower
bandwidth. Where users desire higher bandwidth transfer of data, they can
communicate [URLs](https://en.wikipedia.org/wiki/URL) that receivers can
use to access the data using higher bandwidth (e.g. internet service provider).
Mesh LoRa nodes bridged to the internet allow 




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