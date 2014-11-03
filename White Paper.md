# Secure Contacts (WeaveDroid) White Paper

## Introduction
As the use of social networks has exploded and, perhaps more importantly, as the use of cloud based storage for personal information, such as contact lists and calendars, has become pervasive I, along with many others, have become increasingly concerned with the confidentiality and security of my personal information. In particular the ability of the state security sector to engage in the mass collection of this information and access it with much lower standards of judicial oversight in comparison to more conventional surveillance methods such as search warrants, postal intercept and wire taps.

In the current technology age a person's mobile phone, tablet or computer arguably holds as much if not more personal and confidential information than their physical home. In this climate governments and their security services are attracted to this information like bees to nectar and seem unable to resist the temptation to consume and store it all under the guise of "national security", in the fear that by not exploiting the opportunity they would be somehow responsible if amongst the vast majority of non relevant, and importantly personal and confidential, information some scrap of intelligence on crime or terrorism were to be present.

Thus the security of our personal and confidential information can only be maintained by ourselves. The secure contacts project is my attempt to address the specific need of sharing a contact list between multiple devices while maintaining confidentiality of the information contained within it from targeted attacks from third parties and assuming a hostile systems administrator hosting the cloud based storage.

## Threat Model
When assessing the threat model two distinct use cases have been taken in to account; a member of the general public who wants to keep their information confidential; and an activist who wants to keep their information secret. In both cases it is assumed that the systems administrator of cloud based storage is hostile and actively engaged in a man in the middle attack against all remote access to the service and in addition also engages in brute force attacks against the data held in storage.

For the purposes of this paper confidential information is defined as exhibiting the following attributes:
- Access restricted to authorised parties

Similarly secret information is defined as exhibiting all attributes of confidential information with the addition of:
- Parties not identifiable by application metadata

Note: defence against a targeted attack involving physical access to the device and/or remote installation of malicious software is not considered and in this case all bets are off.

## Design
To achieve the desired attributes there are three key problems to solve; access control; end-to-end encryption; and key exchange.

### Access Control
Although in theory access to the contact list can be restricted simply by password based authentication this is fundamentally flawed if the systems administrator is hostile as is the case in our threat model. In fact no authentication method can address this threat, however because of its familiarity to users a standard authentication method does provide a shared secret that can be leveraged for key exchange.

Importantly password based authentication does prevent unauthorised access by other third parties allowing us to limit the threat exposure to the systems administrator and those that can influence her.

### End-to-end Encryption
As explained earlier authentication based access control on its own is not enough to address the threat of a hostile systems administrator. To have confidence that only authorised parties can access the contact list its contents must be encrypted end-to-end, I.e. to synchronise her contact list between devices Alice must be able to send a message from one of her devices to another while Eve, even if she can intercept the message in transit, cannot determine its contents.

Importantly an implementation of end-to-end encryption necessitates that information is encrypted in storage and during transit and is only decrypted at the end point, e.g. mobile device or other client. This requirement imposes significant constraints, for example it makes server side searching impossible and for the most part makes the exposure of more than an ID and modified timestamp redundant. As a result existing client server protocols for sharing contact lists, namely CardDAV [1], provide little if any benefit over a simple protocol providing create, read, update, and delete (CRUD) [2] functionality. Hence for secure contacts the Mozilla Weave protocol was chosen as this supports simple, REST [3] based, CRUD operations for an arbitrary set of objects grouped into collections and in addition provides a convention for managing a central key store allowing different keys to be used for each collection and for the rotation of keys if required.

### Key Exchange
Two options immediately present themselves; use a passphrase as input in to a key derivation function (KDF) [4]; Generate a random secret key and use an appropriate key exchange mechanism.

Importantly the Mozilla Weave project [5] has implemented both of these solutions; a passphrase is used in the Weave storage API v3; and a random, but human readable, secret key is used in Weave storage API v5. Mozilla have found significant short comings with both of these solutions and are in the process of moving to a third solution in storage API v6, which uses a single password for both authentication and as input into a KDF. This is more convenient for the user, but importantly is significantly more complicated to implement as for this solution to be robust the password must not be known by the server even in the form of a salted hash.

For the secure contacts a random secret key implementation was chosen, however using an alternative key exchange mechanism so as not to be dependent on Mozilla services J-PAKE [6] based key exchange, which requires two clients to be online concurrently and an unintuitive three step process. Secure contacts uses 3DHE [7]and pre-generated ephemeral keys allowing key exchange two be completed in two steps and is abstracted from the underlying storage protocol.

### Messaging Protocol
A bonus of using the 3DHE key exchange is that it naturally abstracts in to a generalised messaging protocol that can be abstracted to general messaging protocol that can be used to send an arbitrary messages encrypted with the session key derived during the 3DHE key exchange. In addition perfect forward secrecy can be achieved using axolotl key ratcheting [8] as used in the Text Secure [9] application. Although this is not implemented in Secure Contacts at this stage it presents an opportunity to extend functionality to include peer to peer key management that can be shared between multiple devices.

## Alpha Release
The 1.0 alpha release branch is a working version of Secure Contacts and users are encouraged to download and try it, however as with all alpha releases it should be considered incomplete in particular more work is required in important areas, such as cryptographic validation and error handling and as such should not yet be used for security sensitive circumstances. Your mileage may vary.

## Footnotes
1. http://en.wikipedia.org/wiki/CardDAV
2. http://en.wikipedia.org/wiki/Create,_read,_update_and_delete
3. http://en.wikipedia.org/wiki/Representational_state_transfer
4. http://en.wikipedia.org/wiki/Key_derivation_function
5. https://wiki.mozilla.org/Labs/Weave
6. http://en.wikipedia.org/wiki/Password_Authenticated_Key_Exchange_by_Juggling
7. http://lists.randombit.net/pipermail/cryptography/2013-October/005558.html
8. https://github.com/trevp/axolotl/wiki
9. https://github.com/WhisperSystems/TextSecure/
