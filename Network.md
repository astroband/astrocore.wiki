# NETWORK

## Communication Protocol
All nodes communicate between each other over TCP encoded using XDR, also known as External Data Representation. XDR is specified in [RFC 4506](http://tools.ietf.org/html/rfc4506.html) and is similar to tools like Protocol Buffers or Thrift. All .X files can be found [here](https://github.com/stellar/stellar-core/tree/master/src/xdr).

## Node Identity
Cryptographic operations are based on the Ed2559(for signatures) and Curve25519(for keypair generation).
Each node is expected to maintain a secret seed, Public/Private Keypair based on seed, network hash to represent in which public or test network it works.
Possible networks passphrases for hash:
1. "Test SDF Network ; September 2015"
2. "Public Global Stellar Network ; September 2015"

## Initial Handshake
For every new connection, we need to build an AuthCert and Hello XDR structs. [(link)](https://github.com/stellar/stellar-core/blob/dd7f38dba232e20ae75a95641857c0b7ed0252e1/src/xdr/Stellar-overlay.x#L25-L43).

Connection process:
1. 'initiator' wants to connect to 'recipient'
2. 'initiator' starts a TCP connection to 'recipient'
3. connection is established
4. 'initiator' sends HELLO to 'recipient'
5. 'recipient' now has IP and listening port of 'initiator', sends HELLO back
6. 'initiator' sends AUTH witch is just an empty message with valid mac
7. 'recipient' verifies and sends AUTH back

If any verification step fails, the peer disconnects immediately. Optionally sending a list of other peers if 'recipient' can't accept more connections.
[(link)](https://github.com/stellar/stellar-core/blob/5f7821d327f8e873c1c5fd6b638e70e1f06066e1/src/overlay/Peer.cpp#L798)
During the auth process we also setup per-connection HMAC keys derived from non-interactive ECDH on random curve25519 keys conveyed in CertA and CertB (certs signed by Node Ed25519 keys) the result of which is then fed through HKDF with the per-connection nonces. These keys required to sign all StellarMessage except Hello and Error. [(link)](https://github.com/stellar/stellar-core/blob/78a3e53f9e2bb8c0067cab54c332fc80a1ea08b6/src/overlay/PeerAuth.cpp#L74)

### AuthCert XDR struct
'Hello' message contains AuthCert struct with following fields
- Curve25519Public pubkey; - local node public key
- uint64 expiration; - Unix time expiration limit
- Signature sig; - signed sha256 on fields 1 and 2 by our local node private key
[(link)](https://github.com/stellar/stellar-core/blob/ddef8bcacc5193bdd4daa07af404f1b6b1adaf39/src/overlay/PeerAuth.cpp#L23-L34)

### Hello XDR struct

- `uint32 ledgerVersion` - current ledger protocol version. Used for know how upgrade frames to latest versions from legacy nodes. Related to stellar-core version. [(link)](https://github.com/stellar/stellar-core/blob/5f7821d327f8e873c1c5fd6b638e70e1f06066e1/src/main/Config.cpp)
- `uint32 overlayVersion` - max overlay version understood
- `uint32 overlayMinVersion` - min overlay version understood
- `Hash networkID` - sha256 taked from local node network_passhrase
- `string versionStr<100>` - node version as string only for information purposes
- `int listeningPort` - on which we port we waiting connections
- `NodeID peerID` - local node public key
- `AuthCert cert` - see below
- `uint256 nonce` - random number

## Messaging
Authenticated nodes send to each other AuthenticatedMessage with the following struct: [(link)](https://github.com/stellar/stellar-core/blob/master/src/xdr/Stellar-overlay.x#L136)

- uint64 sequence; - incremental counter of sent messages
- StellarMessage message; - message content
- HmacSha256Mac mac; - HMAC key witch, was setup on auth stage.

Implementations [(link1)](https://github.com/tinco/stellar-core-go/blob/master/peer/handshake.go#L102), [(link2)](https://github.com/stellar/stellar-core/blob/master/src/overlay/PeerAuth.cpp#L90-L141)