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

* Anonymity (usage does not expose the location of the sender)
  * [RFC-6973 Anonymity](https://datatracker.ietf.org/doc/html/rfc6973#section-6.1.1)  
        'anonymity' is not considered as a primary trait of communication. Instead, RFC-6973
         defines the characteristics of a design that can provide anonymity.
    * Mesh LoRa designs should embrace RFC designs for anonymity
      * As users are expecting anonymity, there should be an RFC specifically about the traits of anonymity
         * This will drive designs to evolve as their designs fail to provide anonymity 

Gap Analysis
-----------------------------------------------------------------
Current Mesh LoRa Implementations
* [Meshtastic](https://meshtastic.org/)
* [MeshCore](https://meshcore.co.uk/) / [MeshCore](https://meshcore.io/)

### Availability (Access to both transmit and receive)
LoRa nodes broadcast communications over RF. Current Mesh LoRa implementions
are struggling to provide availability as density of participating LoRa nodes increases.

Current Mesh LoRa implementations use a single LoRa channel. This only allows one
transmitter at a time. As the density of users increases, the access to transmit
is inhibited.

A malicious node could create a denial of service attack by constantly transmitting
on the channel. 

### Privacy
Current Mesh LoRa implementations advertise public-keys - supporting
encrypted communications between users that have the current public-keys.

To attack the communication between users, attackers need the private-key.
Mesh LoRa implementations that store private-keys on the LoRa Node
risk the possibility that an attacker could obtain the private-keys - allowing
the attacker to both decrypt communications toward the user and
create messages as the user.

### Anonymity
Current Mesh LoRa implementations aren't designed toward anonymity.

Under current implementations, the user's location can be traced back to
a physical location.
* Coarse Location
  - the recorded hops in the packet can be used to locate the origin of the transmission
* Fine Location - requires hardware to monitor 
  - user's location can be triangulated
    - the constant sending of data under the current implementations expose the user's location

<!--
  * Mesh LoRa allows multiple transmitters to operate simultaneously by
    * use of spread factors (SF)
    * use of a different center frequency 
-->
Security Considerations
-----------------------------------------------------------------
* Current implementations don't provide anonymity

IANA Considerations
-----------------------------------------------------------------
None

Informative References
-----------------------------------------------------------------
<!-- TODO -->

### Acknowledgements
### Contributors


