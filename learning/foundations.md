# Cryptographic foundations

What the words and units in an issue mean. This article covers general cryptography and the way the boards count. It takes no position on any result.

## Security bits and cost models

A system has b bits of security against an attack when the best known attack costs about 2^b operations. The number is only as meaningful as the definition of an operation behind it. One board counts Toffoli gates, another counts scalar processor instructions in units of 20,000, 2,000 or 1,000 depending on the track, another counts Boolean gates in units of one complete hash computation, another counts gas on Starknet. A figure in bits from one board does not compare with a figure in bits from another unless both say what they count, and even then the comparison is rough.

One bit less halves the modelled work. Ten bits less divide it by about a thousand. The 28.6 bits by which the BN254 estimate fell on CurveSmash between 11 November and 30 December 2026 divide it by about 400 million. Whether such a fall changes anything in practice depends on where the number started, on the memory the attack needs, on whether the estimate has been checked, and on whether anyone has run it. Those questions are the subject of [Security and practical implications](security-and-practice.md).

## Hash functions, collisions and preimages

A hash function maps an input of any length to an output of fixed length, 256 bits for SHA-256, SHA3-256 and BLAKE3. Three properties are asked of it. Preimage resistance means that, given an output, no one can find an input that produces it. Second-preimage resistance means that, given one input, no one can find a second input with the same output. Collision resistance means that no one can find any two inputs with the same output.

Collisions are the easiest of the three to find by brute force. For an n-bit output a birthday search finds a collision after about 2^(n/2) evaluations, so 2^128 for a 256-bit hash, while a preimage takes about 2^n, so 2^256. A hash function counts as broken for a property when an attack beats these generic costs by a clear margin, even if the attack is far too expensive to run. HashSmash scores collision attacks, so the reference line for a full 256-bit hash is 128 bits.

## Rounds and reduced-round variants

A hash function processes its input in rounds, repeated applications of one internal transformation. The count is part of the design and differs by function. SHA-256 applies 64 rounds to each 512-bit block. SHA3-256 is built on the Keccak permutation, which has 24 rounds. BLAKE3 uses 7 rounds in its compression function. The Poseidon instance on HashSmash, the one used in Zcash's Orchard protocol over the Pallas base field, has 8 full rounds and 56 partial rounds. A round of one function is not comparable to a round of another, and the fraction of rounds attacked is not comparable either.

Cryptanalysts attack reduced-round variants because the full functions resist every known method, and the number of rounds an attack reaches at a given cost is the measurable quantity. A collision on 42 of SHA-256's 64 rounds at 119.52 bits by the HashSmash accounting of 30 December 2026 says that the technique reaches 42 rounds at that cost. It does not say that SHA-256 is two thirds broken, and it does not lower the 128-bit collision security of the full function. The margin between the rounds reached and the full count is what designers watch. A margin that shrinks over years is a signal to plan a transition. A margin that moves by one round in a month on a contest board with AI-assisted search is a signal about the technique and the board as much as about the function. Each result has to be read with its function, its variant, its attack type, its round count and its cost model.

## Elliptic curves and discrete logarithms

Elliptic-curve cryptography rests on the discrete logarithm problem. Given a point P on a curve and a multiple Q = xP, find x. Signatures (ECDSA on secp256k1 and P-256, EdDSA on Ed25519) and key exchange depend on it. For a curve with a group of about 2^256 elements the best generic attacks, the Pollard rho family, cost about the square root of the group size, so about 2^128 operations. ecdlp.live states its effective security bits for prime curves as half the subgroup size on that basis.

Pairing-friendly curves such as BN254 and BLS12-381 carry an extra structure, a pairing that maps pairs of curve points into a finite field, an extension of degree 12 over the base field for both curves. Proof systems and signature aggregation use it. The discrete logarithm in that field can be attacked with number field sieve methods, which at these sizes are faster than square-root methods, so the security of a pairing-friendly curve is set by whichever of the two sides is weaker, and for BN254 and BLS12-381 that is the field. ecdlp.live rates BN254 at about 2^100 of work and BLS12-381 at about 2^124 on that basis, cold-start figures, below the 2^128 of a plain 256-bit curve. December 2026 added a third route, a cube-root attack in the pairing's target group whose cost follows the group order and the factors of r minus 1 rather than the field size, which ecdlp.live's cube-root page puts at about 2^93 operations for BN254 behind about 2^96 bytes of memory. CurveSmash's BN254 tracks ask for the discrete logarithm in the target group of the pairing and for pairing inversion, and its figures are modelled costs of such attacks. A precomputation attack builds a table once for a curve and then solves individual logarithms faster, which is why several boards show a cold-start figure and a precomputation figure.

## Classical and quantum attack models

A classical attack runs on ordinary computers, and its cost is counted in operations, instructions or gates, with memory beside it. CurveSmash, HashSmash and ecdlp.live are classical boards.

A quantum attack runs on a fault-tolerant quantum computer, which does not exist yet. Shor's algorithm computes discrete logarithms in polynomial time on such a machine, which would break every elliptic-curve scheme above, pairing-friendly or not, and RSA with them. Grover's algorithm searches an unstructured space with a quadratic speed-up, which halves the bits of a hash function's preimage resistance in the idealised count and is the reason 256-bit hashes are used where 128 bits of post-quantum security are wanted. The cost of a quantum attack is counted in logical qubits, in Toffoli gates (the expensive gate under error correction) and in circuit depth. ECDSA.fail scores one point addition on secp256k1, the operation Shor's algorithm repeats, by the product of Toffoli count and qubit count, and its contest paper calls that a spacetime-inspired score that leaves out depth, routing and error correction. quantum.provably.fast scores five pieces of curve arithmetic by Toffoli count and two hash functions, as Grover search would call them, by Toffoli depth. A record on either board is a smaller circuit for one building block. It is not an estimate of a complete attack and not a date.

## Proof systems and the hash-based alternatives

A validity proof lets a verifier check a computation without redoing it. Many deployed systems (Groth16, PLONK with KZG commitments) rest on pairing-friendly curves, BN254 above all, and their proofs are 128 to 256 bytes on BN254. STARKs and the related hash-based systems rest on a hash function and a proximity test for error-correcting codes instead. They need no pairing and no trusted setup, and a quantum computer running Shor's algorithm does not break them, but their proofs are larger, tens to hundreds of kibibytes, and verifying them costs more where verification is paid for. recursion.fast measures prover time and proof size of such a system under a soundness requirement proved in Lean. starks.provably.fast asks for proofs of tighter proximity bounds, which would let a STARK verifier make fewer checks.

Hash-based signatures (SLH-DSA, formerly SPHINCS+) rest on a hash function alone and are the conservative post-quantum choice. Lattice signatures (ML-DSA, Falcon) rest on lattice problems that no known algorithm, classical or quantum, solves efficiently, with a shorter history behind that assumption than hash functions have. postquantum.provably.fast measures what verifying each costs in Cairo on Starknet.

## Sources

- FIPS 180-4 (SHA-256), FIPS 202 (SHA-3), the BLAKE3 specification, and the Zcash protocol specification for the Poseidon instance of Orchard.
- FIPS 204 (ML-DSA), FIPS 205 (SLH-DSA) and the Falcon specification.
- [arXiv 2609.09582](https://arxiv.org/abs/2609.09582), the ECDSA.fail contest paper, on the score.
- The boards' own rules pages, listed in [SOURCES.md](../SOURCES.md). The values quoted as examples are from [issue 1](../issues/no-01.md).

## Changes

- 2026-12-30. First version.
