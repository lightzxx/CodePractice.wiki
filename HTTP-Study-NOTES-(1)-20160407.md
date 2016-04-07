####Ciphers

> Algorithms for encoding text to make it unreadable to voyeurs

#### Keys

> Numberic parameters that change the behavior of ciphers

#### Symmetric-key cryptosystems

> Algorithms that use the same key for encoding and decoding

#### Asymmetric-key cryptosystems

> Algorithms that use different keys for encoding and decoding

#### Public-key cryptography

> A system making it easy for millions of computers to send secret messages

#### Digital signatures

> Checksums(*校验码*) that verify that a message has not been forged or tampered with

#### Digital certificates

> Identifying information, verified and signed by a trusted organization

**Cryptography** even can be used to prove that you indeed authored a message or transaction, just like your handwritten signature on a check or an embossed wax seal on an envelop.

Before it is encoded, often is called plaintext or cleartext. 

> Some popular symmetric-key cipher algorithms are DES, Triple-DES, RC2 and RC4

### Key length and Enumeration Attacks

>It's very important that secret keys stay secret. In most cases, the encoding and decoding algorithms are public knowledge, so the key is the only thing that's secret!

> Trying all key values by brute fore is called an enumeration attack.

> If every client generate a private key in the server side, administration will be nightmare. So there is public-key cryptography.

### Public-key Cryptography

> Instead of a single encoding/decoding key for every pair of hosts, public-key cryptography uses two asymmetric keys: one for encoding messages for a host, and another for decoding the host's messages. The encoding key is publicly known to the world. This makes key establishment much easier, because everyone can find the public key for a particular host. But the decoding key is kept secret, so only the recipient can decode messages sent to it.
>
> Node X can take its encoding key ex and publish it publicly. Now anyone wanting to send a message to node X can use the same, well-known public key. Because each host is assigned an encoding key, which everyone uses, public-key cryptography avoids the N2 explosion of pairwise symmetric keys.
>
>Even though everyone can encode messages to X with the same key, no one other than X can decode the messages, because only X has the decoding private key d^x. Splitting the keys lets anyone encode a message but restricts the ability to decode messages to only the owner. This makes it easier for nodes to securely send messages to servers, because they can just look up the server's public key.
