Mesh LoRa Overview [Informational]
=================================================================
# Abstract
The use of LoRa has expanded as [RFC-8376](https://datatracker.ietf.org/doc/html/rfc8376) predicted.
Mesh LoRa implementations allow users to communicate with others beyond the reach of their LoRa radio.
Mesh LoRa implementations are now struggling with managing transmit availability as the density of nodes increases.

Status of this memo
-----------------------------------------------------------------
This document is not an Internet Standards Track specification; it is
published for informational purposes.

This document is a product of the Enmesh crowd.
 
The current status, any errata, and feedback can be
obtained at https://github.com/redengin/enmesh/wiki/RFC

Memo
=================================================================

1. Introduction

The exponential increase in `Mesh LoRa` nodes demonstrates a need for communication,
but the qualities of communication haven't been defined.

This memo provides definitive qualities of a `Mesh LoRa` implementation that have
led to the rapid adoption. 

`Mesh LoRa` designers should leverage the IETF to design toward best-of-practice.  

2. Mesh LoRa Qualities (aka - why do users desire to use LoRa vs the internet)
* Availability
  * Mesh LoRa provides local communication when internet access is unavailable.  
      * [EmergencyHam Network (EHN)](https://emergencyham.net/) needs a local RF based mesh to manage emergencies.
* Anonymity
  * Access via the internet can be easily geo-located. LoRa broadcasts to large areas - obfuscating the location of the sender.
      * By increasing the anonymity, users can more openly communicate (as communications are unlikely to be traced back)
      <!-- TODO RFC on Anonymous Communication (why it's useful, and how it can be managed) -->

3. Gap Analysis

3.1. Mesh LoRa Implementations

* [Meshtastic](https://meshtastic.org/)
* [MeshCore](https://meshcore.co.uk/) / [MeshCore](https://meshcore.io/)


<!--
  * Mesh LoRa allows multiple transmitters to operate simultaneously by
    * use of spread factors (SF)
    * use of a different center frequency 
-->
4. Security Considerations
5. IANA Considerations
6. Informative References

### Acknowledgements
### Contributors


