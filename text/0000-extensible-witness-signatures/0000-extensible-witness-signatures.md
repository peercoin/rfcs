# Extensible Witness Signatures

- Status: proposed
- Type: new feature
- Related components: consensus, script, wallet, proof-of-stake
- Start Date: 15-12-2026
- Author: peerchemist

## Summary

This RFC proposes a common witness v2 address format for multiple signature
algorithms. Each address encodes a hash of the algorithm ID and the recipient's
public key. Peercoin consensus determines which algorithms are active. Each
wallet software provider chooses which to use when generating addresses.

## Conventions

MUST, MUST NOT, SHOULD and MAY follow [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119).
`||` joins byte strings. `H` denotes a single SHA-256 hash.

## Motivation

Peercoin needs a path to stronger cryptography without tying witness v2 to
one algorithm. Quantum attacks could threaten today's elliptic curve
signatures, and research may change which alternatives we trust. A common
address format lets wallets adopt stronger schemes as they mature. Holders
migrate existing funds by spending them to a new address.

## Detailed design

### Addresses and spending

```text
C            = SHA256(id || K)
scriptPubKey = OP_2 <C>                 # hex 52 20 followed by C
witness      = [id, K, S]
```

`id` is one byte, `K` the canonical public key and `S` the signature.
Hash the raw ID and key without length prefixes. Encode version 2 and
`C` using [Bech32m](https://bips.dev/350/) with the [network prefix][params]
(`pc` on mainnet, `tpc` on testnet).

The address hides the ID from the sender. Before issuing an address, the
receiving wallet MUST check that the key is valid and the ID is active.
Providers MAY let users override the wallet default. Each output fixes
the algorithm and key at creation.

For native 32-byte v2 programs, validators MUST require an empty `scriptSig`
and exactly three CompactSize-prefixed witness items in the order shown.
There is no annex or script path.

1. Reject unknown, reserved or inactive IDs.
2. Check lengths, charge the verification cost and require `H(id || K) == C`.
3. Enforce canonical encodings, validate the key and verify `S` under `K`.
   Reject failure without trying another algorithm.

Direct verification leaves Script's 520-byte element limit unchanged.
P2SH-wrapped v2 and other lengths retain [unknown witness rules][witness].
Wallets MUST NOT use them for this feature.

### Candidate algorithms and verification costs

These IDs are illustrative. Reserve `0x00` and never reassign an ID.
Sizes are in bytes. Witness totals include the item count, ID and length
prefixes. Every output script is 34 bytes.

| ID | Candidate | Key | Signature | Witness |
| --- | --- | ---: | ---: | ---: |
| `0x01` | [Ed448](https://www.rfc-editor.org/rfc/rfc8032#section-5.2) | 57 | 114 | 176 |
| `0x02` | ECDSA P-384 | 49 | 96 | 150 |
| `0x03` | ECDSA P-521 | 67 | 132 | 204 |
| `0x04` | [Falcon-512, padded][falcon] | 897 | 666 | 1,572 |
| `0x08` | [Falcon-1024, padded][falcon] | 1,793 | 1,280 | 3,082 |
| `0x05` | [ML-DSA-44](https://csrc.nist.gov/pubs/fips/204/final) | 1,312 | 2,420 | 3,741 |
| `0x06` | Hybrid ECDSA P-521 + SPHINCS+ | 99 | 7,988 | 8,094 |
| `0x07` | [SLH-DSA-SHA2-128s (SPHINCS+)](https://csrc.nist.gov/pubs/fips/205/final) | 32 | 7,856 | 7,895 |

ECDSA sizes assume [compressed public keys](https://www.secg.org/sec1-v2.pdf#page=16)
and [fixed-width `r || s` signatures](https://www.rfc-editor.org/rfc/rfc7518#section-3.4).

Implementations of each signature algorithm MUST support all of Peercoin's
transaction sighash modes.

Each activation proposal MUST specify the scheme, parameters, signing
interface, encodings, lengths, rejection rules, verification cost and
minting eligibility. It MUST include test vectors for signing, verification,
malformed inputs, domain separation and, where applicable, coinstake and
block signatures.

Hybrid `0x06` concatenates the public keys and signatures from `0x03` and
`0x07`, in that order, with no internal length prefixes. Both signatures
MUST verify over the same digest using the hybrid ID.

Each algorithm MUST have a fixed cost based on the work needed to verify
a signature. Each verification counts against the [block sigop limit][limits]
in whole units, with a minimum of one. The block weight limit stays unchanged.

Charge once per v2 input and once for a v2 block signature, even on cache
hits. Hybrids cost at least the sum of their components. Check the budget
before verification. Relay and block assembly SHOULD use the same accounting.

Set costs from published benchmarks of valid and worst-case invalid
signatures, memory use, block validation, sync and minting on low-end nodes.
Consensus never depends on measured runtime.

### Proof-of-stake

Compare the output spent by [coinstake input 0][kernel] (the kernel) with
[coinstake output 1][blocksig]. If neither uses v2, existing rules apply.
If either uses v2, their locking scripts MUST match byte for byte and the
kernel ID MUST be active for both spending and minting.

Verify each coinstake input under its own spending rules and the block
signature with the kernel key.

After finalizing the witnesses, coinbase witness commitment and Merkle root,
sign the following digest using the key revealed in `vin[0]`.

```text
block_digest = Tagged("Peercoin/WitnessV2/Block", net || id || C || block_hash)
```

Use [BIP 341 tagged hashing](https://bips.dev/341/) and `block.GetHash()` in
wire order. The network byte `net` is `00` for mainnet, `01` for testnet,
`02` for regtest and `03` for signet. Other networks need distinct values.
Store only the signature in
[`vchBlockSig`][block]. Its bytes and length prefix [weigh four units
each][weight]. Including the kernel witness, these two fields cost 4,248
weight units for padded Falcon-512 and 8,214 for padded Falcon-1024.

Wallets MUST exclude spend-only IDs from kernel selection. Kernel hashing,
age, target, rewards, split rules and proof-of-work remain unchanged.

### Compatibility and activation

The first v2 algorithm MUST support both spending and minting at activation.
This requires a hard fork because Peercoin 0.15 rejects v2 scripts in
coinstake output 1.

Wallets MUST NOT issue or fund v2 addresses before enforcement. Each
deployment specifies network thresholds and activation conditions. Use the
candidate block's parent chain state, reconsider activation after
reorganizations and apply next-block rules to the mempool.

#### Later upgrades

Under the proposed rules, nodes reject every inactive ID. Enabling
Falcon-1024 after Falcon-512 therefore requires another hard fork. The
same applies to enabling minting for a spend-only ID.

#### One hard fork followed by soft forks

Alternatively, the initial fork could set aside IDs for [future soft
forks][bip342]. For these IDs, nodes would enforce witness structure,
commitment, size bounds and minimum costs while skipping signature checks.
A later fork could require valid signatures, raise costs or tighten bounds.
Every block it accepts would still satisfy the initial rules.

Before activation, anyone knowing the ID and public key could spend the
output. Relay policy cannot prevent inclusion in a block. Extending this
approach to minting would also let someone use an eligible, matching kernel
without proving control of the key. Peercoin could reserve this upgrade
path for spending alone and require hard forks for new minting algorithms.

## Drawbacks

Nodes must maintain every activated verifier. An incorrect ID can strand
funds.

## Alternatives

- Assign each algorithm a witness version, consuming a limited resource.
- Expose the ID in a 33-byte program so senders can check activation.

## Unresolved questions

- Which algorithm should activate first?
- What costs and size bounds do benchmarks justify?
- Should future soft forks cover spending, minting, both or neither?

[bip342]: https://bips.dev/342/
[falcon]: https://openquantumsafe.org/liboqs/algorithms/sig/falcon.html
[params]: https://github.com/peercoin/peercoin/blob/5de7471cba3e0244fa31346639f50a25f0b101f1/src/kernel/chainparams.cpp
[witness]: https://github.com/peercoin/peercoin/blob/5de7471cba3e0244fa31346639f50a25f0b101f1/src/script/interpreter.cpp#L1919-L2000
[limits]: https://github.com/peercoin/peercoin/blob/5de7471cba3e0244fa31346639f50a25f0b101f1/src/consensus/consensus.h#L12-L22
[kernel]: https://github.com/peercoin/peercoin/blob/5de7471cba3e0244fa31346639f50a25f0b101f1/src/kernel.cpp#L647-L715
[blocksig]: https://github.com/peercoin/peercoin/blob/5de7471cba3e0244fa31346639f50a25f0b101f1/src/validation.cpp#L5017-L5033
[block]: https://github.com/peercoin/peercoin/blob/5de7471cba3e0244fa31346639f50a25f0b101f1/src/primitives/block.h#L105-L111
[weight]: https://github.com/peercoin/peercoin/blob/5de7471cba3e0244fa31346639f50a25f0b101f1/src/consensus/validation.h#L144-L155
