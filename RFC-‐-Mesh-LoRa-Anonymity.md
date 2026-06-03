RFC - Mesh LoRa Anonymity
==================================================================
# Abstract
Users desire anonymous communication
 * whistleblowers - expose practices that negatively impact the world
 * censorship - allow exchange of censored information

Mesh LoRa presents an opportunity to design for anonymity - exceeding
the anonymity provided by use of other communications (phone, internet, etc.).

# Status of This Memo
This is an Internet Standards Track document.
<!--
This document is a product of the Internet Engineering Task Force (IETF). It represents the consensus of the IETF community. It has received public review and has been approved for publication by the Internet Engineering Steering Group (IESG). Further information on Internet Standards is available in Section 2 of RFC 7841.

Information about the current status of this document, any errata, and how to provide feedback on it may be obtained at https://www.rfc-editor.org/info/rfcXXX.
-->

# Copyright Notice
Copyright (c) 2021 IETF Trust and the persons identified as the document authors. All rights reserved.

This document is subject to BCP 78 and the IETF Trust's Legal Provisions Relating to IETF Documents (https://trustee.ietf.org/license-info) in effect on the date of publication of this document. Please review these documents carefully, as they describe your rights and restrictions with respect to this document. Code Components extracted from this document must include Simplified BSD License text as described in Section 4.e of the Trust Legal Provisions and are provided without warranty as described in the Simplified BSD License.

# Motivation
We live in a surveillance economy - making it economically valuable to de-anynomize users (by both governments and marketers).
Users seek anonymous communication to avoid being censored by governments or spammed by marketers.
Users simply want to be able to communicate with each other without interference by governments or marketers.

# Mesh LoRa Anonymity
There needs to be an RFC on the design for anonymity as a trait of communication. (see [IANA gap](#iana-anomymity-gap))



LoRa Anonymity is quantified by
 * Irreducible Anonymity - exposure of user's location simply by use
   - Transmitting on LoRa uses [RF](https://en.wikipedia.org/wiki/Radio_frequency).
     Monitors of RF transmissions are able to triangulate the location of the
     user.
 * Reducible Anonymity - exposure of the user's location by Mesh LoRa protocol
   - Mesh LoRa protocols **must not allow tracing** of communications that would
     expose the location of the user.

Anonymity over LoRa
<!-- describe the design -->

1. Introduction
<!-- what concepts are you introducing to current designs -->

2. Terminology
<!-- what terminology are you introducing -->

3. Overview
<!-- how does one understand this design at a high-level -->

4. Architecture
<!-- guidance toward designers/implementers -->

# Security Considerations
<!-- describe the security impact to users -->

# IANA Considerations
<!-- identify impacts to to IANA -->
* <a name="iana-anonymity-gap"> RFC on Anonymity</a>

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

