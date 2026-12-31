# Research trends

What to follow across issues, what breaks comparability, which signals ran across boards in the first snapshot, what speaks against the working thesis, and what we have learned. This article grows with each issue.

## How trends are read here

- Within one target, one metric and one scoring version. A SHA-256 cost from before the gate-ledger re-scoring of 1 December 2026 and one from after it are two series. A recursion.fast size evaluated under the 2^96 query cap and one under the 2^120 cap are two series.
- As movement of a frontier and not as a list of records. The questions are whether more rounds are reached at a comparable cost or the cost falls at a fixed round count, whether the time-size frontier of a proof system moves inward along its whole length or at one end, and whether an attack estimate falls on one target or on several.
- With the evidence rung stated. A fall in a machine-reviewed estimate and a fall in a measured run are different kinds of news.
- With the counter-evidence beside it. Each issue states what in its snapshot speaks against the working thesis.

## Scoring and rule changes on record

Changes that start a new series or change what a figure means. The dates are the operators' own.

- 7 October 2026. ECDSA.fail Terms in force. They state the score formula and the four validity checks, and the repository's README has carried both and the 9,024 test inputs since 29 May 2026, so this date starts no new series.
- 11 November 2026. CurveSmash's two BN254 tracks opened (the six other tracks on 22 October), so the BN254 series starts here.
- 19 November 2026. stwo.provably.fast rules version 1, the rules as they stood written down in one place (the 1% time margin, the memory and guard bounds, byte identity, the daily limit). quantum.provably.fast and postquantum.provably.fast rules version 1 the same day (quantum's 1% margin against the record holder's best circuit, in that form since 18 November, and postquantum's 3,000-gas margin and account room, the latter since 10 November).
- 23 November 2026. quantum.provably.fast and postquantum.provably.fast rules version 1.1. One change on both: a catch earns credit only as the first on its target and never on the filer's own result.
- 1 December 2026. HashSmash gate-ledger scoring for SHA-256, SHA3-256 and BLAKE3, with 833 earlier results re-scored into gate units.
- 4 December 2026. starks.provably.fast rules version 7.7.
- 11 December 2026. HashSmash verifier that charges addressed memory (the board's "Addressed memory v3").
- 18 December 2026. recursion.fast query cap raised from 2^96 to 2^120, both starter baselines re-proved, earlier entries displayed as attested bounds with a proof-size handicap for ranking.
- 21 December 2026. CurveSmash AI reviewer switched to a different model after the previous one refused cryptanalysis reviews. A validation change, not a scoring change, so the series continues.

## Signals across boards, snapshot of 30 December 2026

- Pairing-friendly curves. The modelled cost of a BN254 attack fell from 99.0 to 70.36 bits on CurveSmash in seven weeks, two preprints on the same curve family appeared and a third was revised (Botrel's cube-root attack and Chai and Fan's precomputation estimate, and Botrel's costed tower-NFS attack in its revision of 2 December), the first BN-128 discrete logarithm was computed on ecdlp.live with the cube-root method, and the Ethereum Foundation issued its warning. Against it, the CurveSmash figures below 76 bits carry two unanswered objections and no human review, the preprints' own costed estimates are 67.8 bits of elliptic-curve work for a one-time precomputation in Chai and Fan (81.0 in the authors' circulated note of 30 December, not yet public) and about 2^95.4 scalar instructions for a complete run in Botrel's tower-NFS paper, two units that do not add up to one figure, and BN254 is an unbroken canary. The signal is a trend in estimates and a computation at BN-128, not a break of BN254.
- Quantum building blocks. The ECDSA.fail product fell by a factor of about 12 since May, and quantum.provably.fast's curve circuits need 16× to 36× fewer Toffoli gates than their starting circuits. These are compressions of single operations of Shor's algorithm and, on two boards, of a Grover search on a hash, under scores that leave out error correction. Google Quantum AI's paper of 8 December, which cites the contest, is a separate resource analysis.
- Hash cryptanalysis. SHA-256 rounds 39 to 42 moved among six accounts in four days, four of which hold them at the snapshot, with rounds 40 to 42 in the wounded band and round 39 in the unsafe band, Poseidon's per-round costs moved at rounds 9 to 22, SHA3-256's 5-round track reached 14.87 bits, and BLAKE3's rounds 4 to 7 moved by at most 0.004 bits at the generic bound. No result approaches a full function, and human review on the board lags by weeks. This is the evidence against the thesis that the issue carries, since the hash functions are under the same AI-assisted search as the curves.
- Hash-based proofs. The smallest accepted final proof on recursion.fast fell from 47.6 to 34.6 KiB in a week through six accounts, at about double the prover time, while the best time-size product moved to 42.4 KiB at 4.92 s. The frontier moved inward along its length, most at the size end (27%), least at the speed end (3.5%).
- Post-quantum verification. SLH-DSA-128s verification is 9.29× cheaper than its baseline and still nearly four times over Starknet's validation limit. Falcon-512 and Falcon-1024 fit as they are. ML-DSA-87 fits as scored, with the key's data stored once in setup transactions outside the score (3.26B gas). ML-DSA-44 is over the limit as scored and fits only in a separate measurement of 22 October, with the key's data stored at account creation. The hash-based signature is the most expensive to verify and the one with the largest reduction against its baseline (9.29×).
- Process. Most results on Yukon's CurveSmash and HashSmash are machine-reviewed and wait for a human (2,488 CurveSmash entries and 641 on HashSmash's Poseidon lane alone at the snapshot). starks has 36 claims waiting, the oldest since 20 November, and its record was last generated on 3 December. ECDSA.fail's public listing carries a `closesAt` date of 31 December, and we read the benchmark's status on 1 January and report it then. The review backlog, more than the submission rate, limits what the boards can establish.

## What speaks against the working thesis

- The search methods that lower curve estimates lower hash estimates too. HashSmash's frontier moved on all four families in December.
- The alternatives are expensive today. A 34.6 KiB proof against 128 to 256 bytes for a pairing-based proof on BN254, a 396.3M-gas verification against a 100M limit.
- No board shows a weakness in lattice schemes, though no board here attacks them, and Falcon-512 is the cheapest post-quantum verification on postquantum.provably.fast.
- The curve estimates that moved most are disputed and unreviewed, so part of the pressure on curves is pressure on the cost models.

## Open at the snapshot

- The status of the ECDSA.fail benchmark after 31 December 2026, to be read on 1 January.
- A human decision on any BN254 entry, and the setter's answer to the objections.
- [ePrint 2026/3598](https://eprint.iacr.org/2026/3598) version 2, which the authors' note of 30 December announces at 81.0 bits.
- The Stwo frontier, which still names a 2.56× commit while the best measured result is 2.81×.
- The next batch of accepted rows on starks.provably.fast, and the 36 waiting claims.
- What is below 32 KiB on recursion.fast, where recmo writes that ideas run out.

## What we learned, by issue

- 30 December 2026, issue 1. Nine boards measure in nine units and sit on different rungs of evidence, so a figure travels with its unit, its rule version and its status word, or not at all. Memory is the axis that separates a modelled cost from a feasible attack, and of the classical attack boards only HashSmash scores it, while the two quantum boards score qubits. The most direct evidence of December that an attack works at a given size was a computation, BN-128 on ecdlp.live, and the largest movement of an estimate, BN254 on CurveSmash, had the weakest evidence behind it. Hash-based proofs shrank by a quarter in a week by paying prover time. The hash-based signature on the board, SLH-DSA-128s, remains nearly four times over Starknet's validation limit. The hash functions are under the same pressure of search as the curves, at far larger margins.

## Sources

The boards, rules and repositories listed in [SOURCES.md](../SOURCES.md). The values are those of [issue 1](../issues/no-01.md).

## Changes

- 2026-12-30. First version.
