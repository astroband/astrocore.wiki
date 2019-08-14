## Communication Protocol
All nodes communicate over TCP. Messages are encoded with XDR([RFC 4506](http://tools.ietf.org/html/rfc4506.html)). XDR uses the similar approach to Protocol Buffers or Thrift. All data declarations can be found in the [reference stellar-core repo](https://github.com/stellar/stellar-core/tree/master/src/xdr).

## Peer Discovery
When started for the first time, programs don't know the IP addresses of any active nodes.
Initial trusted nodes(maintained by `stellar.org`) should be added at first startup. Once a program has connected to the other nodes, its can begin to request `GET_PEERS` messages and receive in response `PEERS` message with the IP addresses and port numbers of other peers on the network, providing a fully decentralized method of peer discovery. 

## Node Identity
Each node must maintain a secret seed, public and private keys, derived from the seed, and the hashed network passphrase, which determines, in what network node operates.

Official Stellar networks passphrases are:
1. `Test SDF Network ; September 2015` – the testnet
2. `Public Global Stellar Network ; September 2015` – the public network

Use any other string as the network passphrase to build private network.

Sha256 of network passphrase is called "network id".

All cryptographic operations are based on the Ed25519 (for signatures) and Curve25519 (for keypair generation).

## Messages
Stellar-core node supports the next messages:
```xdr
union StellarMessage switch (MessageType type)
{
case ERROR_MSG:
    Error error;
case HELLO: // initiate handshake. Precedes `AUTH` message
    Hello hello;
case AUTH: //  authenticate the node. Used in the handshake, follows `HELLO` message
    Auth auth;
case DONT_HAVE:
    DontHave dontHave;
case GET_PEERS: // get a list of peers this node knows about
    void;
case PEERS:
    PeerAddress peers<100>;

case GET_TX_SET: // get a particular `txset` by its hash
    uint256 txSetHash;
case TX_SET:
    TransactionSet txSet;

case TRANSACTION: // pass on a tx you have heard about
    TransactionEnvelope transaction;

// SCP
case GET_SCP_QUORUMSET:
    uint256 qSetHash;
case SCP_QUORUMSET:
    SCPQuorumSet qSet;
case SCP_MESSAGE:
    SCPEnvelope envelope;
case GET_SCP_STATE:
    uint32 getSCPLedgerSeq; // ledger seq requested ; if 0, requests the latest
};
```
The `StellarMessage` union contains 3 logically distinct kinds of message:

 - Messages directed to or from a specific peer, with or without a response:
   `HELLO`, `GET_PEERS`, `PEERS`, `DONT_HAVE`, `ERROR_MSG`
 - One-way broadcast messages informing other peers of an event:
   `TRANSACTION` and `SCP_MESSAGE`
 - Two-way anycast messages requesting a value (by hash) or providing it:
   `GET_TX_SET`, `TX_SET`, `GET_SCP_QUORUMSET`, `SCP_QUORUMSET`, `GET_SCP_STATE`

Every message, except for `HELLO` and `ERROR`, goes with HMAC and the sequence number. All these pieces form `AuthenticatedMessage` structure:

```xdr
union AuthenticatedMessage switch (uint32 v)
{
  case 0:
    struct
    {
      uint64 sequence; // incremental counter of all messages node sent
      StellarMessage message; // one of the messages listed above
      HmacSha256Mac mac; // calculated on the handshake
    } v0;
};
```

## Frames
Messages are minimally framed using the `Record Marking (RM)` standard of [RFC 5531](https://tools.ietf.org/html/rfc5531#page-16) and the RM-framed messages are
transmitted over TCP/IP sockets, between peers.

|  4 bytes header | XDR message |

## Handshake
For every new connection, we need to build an `AuthCert` and `HELLO` XDR structs. [(link)](https://github.com/stellar/stellar-core/blob/dd7f38dba232e20ae75a95641857c0b7ed0252e1/src/xdr/Stellar-overlay.x#L25-L43).

Connection process:
1. 'initiator' wants to connect to 'recipient'
2. 'initiator' starts a TCP connection to 'recipient'
3. connection is established
4. 'initiator' sends `HELLO` to 'recipient'
5. 'recipient' now has IP and listening port of 'initiator', sends `HELLO` back
6. 'initiator' sends `AUTH` witch is just an empty message with valid mac
7. 'recipient' verifies and sends `AUTH` back

If any verification step fails, the peer disconnects immediately. Optionally sending a list of other peers if 'recipient' can't accept more connections.
[(link)](https://github.com/stellar/stellar-core/blob/5f7821d327f8e873c1c5fd6b638e70e1f06066e1/src/overlay/Peer.cpp#L798)
During the auth process we also setup per-connection HMAC keys derived from non-interactive ECDH on random curve25519 keys conveyed in CertA and CertB (certs signed by Node Ed25519 keys) the result of which is then fed through HKDF with the per-connection nonces. These keys required to sign all StellarMessage except Hello and Error. [(link)](https://github.com/stellar/stellar-core/blob/78a3e53f9e2bb8c0067cab54c332fc80a1ea08b6/src/overlay/PeerAuth.cpp#L74)

Implementations [(link1)](https://github.com/tinco/stellar-core-go/blob/master/peer/handshake.go#L102), [(link2)](https://github.com/stellar/stellar-core/blob/master/src/overlay/PeerAuth.cpp#L90-L141)

### AuthCert XDR struct
`HELLO` message contains `AuthCert` struct:

```xdr
struct AuthCert
{
    Curve25519Public pubkey; // the node's public key
    uint64 expiration; // unix time
    Signature sig;
};
```

`sig` is built this way:

* concatenate network id, `ENVELOPE_TYPE_AUTH` XDR constant, `expiration` and `pubkey` to form a binary buffer
* hash this buffer with sha256
* sign this hash with node's private key
* wrap the signature with `Signature` XDR data type

### Hello XDR struct

```xdr
struct Hello
{
    uint32 ledgerVersion; //current ledger protocol version. Used for know how upgrade frames to latest versions from legacy nodes. Related to stellar-core version.
    uint32 overlayVersion; // max overlay version supported by the node
    uint32 overlayMinVersion; // min overlay version understood by the node
    Hash networkID; // sha256(network passphrase)
    string versionStr<100>; // node version as a string (for information only)
    int listeningPort; // the port node is listening to
    NodeID peerID; // the node's public key
    AuthCert cert; // see paragraph above for details
    uint256 nonce; // some random number
};
```

## Broadcast

Local node keeps track of which peers have sent us which broadcast messages,
in order to ensure that for each broadcast message M and for each peer P, we
either send M to P once (and only once), or receive M _from_ P (thereby
inhibit sending M to P at all).

The broadcast message types are `TRANSACTION` and `SCP_MESSAGE`.

All messages are marked with the ledger sequence number to which they
relate, and all broadcast-management information for a given ledger number
is purged when the ledger closes.


