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

This document is a product of the enmesh crowd.
 
The current status, any errata, and feedback can be
obtained at https://github.com/redengin/enmesh/wiki/RFC

Memo
=================================================================

Introduction
-----------------------------------------------------------------
  The exponential increase in `Mesh LoRa` nodes demonstrates a need for communication,
  but the qualities of communication haven't been well-defined.

  This memo provides definitive qualities of a `Mesh LoRa` implementation that have
  led to the rapid adoption. 

  `Mesh LoRa` designers should leverage the IETF to design toward best-of-practice.  

Mesh LoRa Qualities (aka - why do users desire to use LoRa vs the internet)
-----------------------------------------------------------------
* Availability (Access to both transmit and receive)
  * Mesh LoRa provides communication when internet access is unavailable.  
      * [EmergencyHam Network (EHN)](https://emergencyham.net/) needs a local RF based mesh to manage emergencies.

* Privacy (communications can only understood by the sender or receiver)
  * users expect Mesh LoRa to meet or exceed the privacy provided by internet protocols

* Anonymity <!-- TODO RFC on Anonymous Communication (why it's useful, and how it can be managed) -->  
  * Access via the internet can be easily geo-located. LoRa broadcasts to large areas - obfuscating the location of the sender.
      * By increasing the anonymity, users can more openly communicate (trusting that communications can't be tracked back to them)

Gap Analysis
-----------------------------------------------------------------
Current Mesh LoRa Implementations
* [Meshtastic](https://meshtastic.org/)
* [MeshCore](https://meshcore.co.uk/) / [MeshCore](https://meshcore.io/)

### Availability
LoRa nodes broadcast communications over RF. Current Mesh LoRa implementions
are struggling to provide availability as density of participating LoRa nodes increases.

[roll](https://datatracker.ietf.org/group/roll/) may provide a solution.

### Privacy
Current Mesh LoRa implementations advertise public-keys - supporting
encrypted communications between users that have the current public-keys.

To attack the communication between users, attackers need the private-key.
Mesh LoRa implementations that store private-keys on the LoRa Node
risk the possibility that an attacker could obtain the private-keys - allowing
the attacker to both decrypt communications toward the user and
create messages as the user.

3.3. Anonymity
Current Mesh LoRa implementations aren't designed toward anonymity.

Under current implementations, the user's location can be traced back to
a physical location.
* Coarse Location
  - the recorded hops in the packet can be used to locate the origin of the transmission
* Fine Location - requires hardware to monitor RF
  - user's location can be triangulated


<!--
  * Mesh LoRa allows multiple transmitters to operate simultaneously by
    * use of spread factors (SF)
    * use of a different center frequency 
-->
Security Considerations
-----------------------------------------------------------------
<!-- TODO -->

IANA Considerations
-----------------------------------------------------------------
<!-- TODO -->

Informative References
-----------------------------------------------------------------
<!-- TODO -->

### Acknowledgements
### Contributors


