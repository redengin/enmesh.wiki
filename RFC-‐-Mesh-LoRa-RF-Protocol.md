Mesh LoRa RF Protocol
==============================================================
# Abstract
This document describes how to leverage the Mesh LoRa Network
protocol to maximize transmit access to the mesh.

# Status of This Memo
This is an internet Standards Track Draft (curated locally).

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