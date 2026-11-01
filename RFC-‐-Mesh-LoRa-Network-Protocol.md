[Mesh LoRa Network Protocol]
==================================================================
# Abstract
This document describes a generic network layer for LoRa for meshes
that emphasizes anonymity and privacy. This design envisions LoRa
meshes as [CDNs](https://en.wikipedia.org/wiki/Content_delivery_network) -
providing distributed localized storage of content, while still
supporting timely communication.

# Status of This Memo
This is an internet Standards Track Draft (curated locally)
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
<!-- PROPOSAL
This is an Internet Standards Track document.

This document is a product of the Internet Engineering Task Force (IETF). It represents the consensus of the IETF community. It has received public review and has been approved for publication by the Internet Engineering Steering Group (IESG). Further information on Internet Standards is available in Section 2 of RFC 7841.

Information about the current status of this document, any errata, and how to provide feedback on it may be obtained at https://www.rfc-editor.org/info/rfcXXXX.
-->

# Copyright Notice
Copyright (c) 2021 IETF Trust and the persons identified as the document authors. All rights reserved.

This document is subject to BCP 78 and the IETF Trust's Legal Provisions Relating to IETF Documents (https://trustee.ietf.org/license-info) in effect on the date of publication of this document. Please review these documents carefully, as they describe your rights and restrictions with respect to this document. Code Components extracted from this document must include Simplified BSD License text as described in Section 4.e of the Trust Legal Provisions and are provided without warranty as described in the Simplified BSD License.

# Motivation
The use of LoRa has expanded as [RFC-8376](https://datatracker.ietf.org/doc/html/rfc8376) predicted.
LoRa mesh implementations allow users to communicate with others beyond the reach of their LoRa radio
generating exponential growth as communities create meshes.

Current LoRa mesh implementations focus on a routing paradigm (i.e. hops) which diminish the
anonymity of the sender. Mesh LoRa leverages the
[CDN](https://en.wikipedia.org/wiki/Content_delivery_network) paradigm to support
[RFC - Mesh LoRa Anonymity] - maximizing the `anonymity strength` for all users.

As a CDN, Mesh LoRa users participate in a distributed storage network - providing
Mesh LoRa communities access to persistent content as well as timely streaming
content.

Current LoRa mesh protocols have driven exponential growth of LoRa usage and
*must* be sustained. The following decouples the higher-layer protocols by
providing a providing a high `Anonymity Strength` LoRa broadcast layer
based on the CDN paradigm. 

## Issues with current designs
* [Meshtastic](https://meshtastic.org/) - Off-Grid Communication for Everyone
* [MeshCore](https://meshcore.io/) - Off-Grid, Open-Source Encrypted Messaging

### Low `Anonymity Strength`
Current mesh LoRa protocols unnecessarily expose the location of the sender and
receiver in support of a routing paradigm.
* The use of `hop-count` by current protocols allow an observer to trace the
hops toward geo-locating the sender and receiver.

### Only focused on real-time communication
Real-time communication doesn't require following a routing pattern.
The CDN pattern provides equivalent timeliness and the ability for users
to query for missed communications.


# [RFC-NAME]
<!-- describe the design -->

## 1. Introduction
<!-- what concepts are you introducing to current designs -->

## 2. Terminology
<!-- what terminology are you introducing -->

## 3. Overview
<!-- how does one understand this design at a high-level -->

## 4. Architecture
<!-- guidance toward designers/implementers -->

# Security Considerations
<!-- describe the security impact to users -->

# IANA Considerations
<!-- identify impacts to to IANA -->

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
