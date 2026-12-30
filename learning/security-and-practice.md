# Security and practical implications

How to get from a number on a board to a statement about security or practical use, and where that path stops.

## Four axes

Every result on these boards has to be read on four axes before it means anything outside the board.

- Computation. The modelled or measured work, in the board's unit. One bit less halves it.
- Memory. The storage the attack or the proof system needs, and how the board charges it. Among the classical attack boards only HashSmash scores it and CurveSmash reports it beside the entry, the two quantum boards score qubits, and the difference changes rankings.
- Feasibility. Whether the resources exist, in hardware, parallelism, time and money, and under which assumptions. A low modelled instruction count paired with an enormous table is not an attack anyone can run.
- Evidence. Whether the figure is a theoretical proposal, a machine-reviewed estimate, a human-reviewed estimate, a measured run, a machine-checked proof, or a computation that was carried out with a verifiable artifact. The boards sit on different rungs of that ladder, and [Reading the contests](reading-the-contests.md) names the rung of each.

## Memory, the axis most boards leave out

CurveSmash ranks by computation and reports memory beside the entry without scoring it, as its footnote says. Under that rule an estimate that trades work for storage ranks above a leaner design, however large the table, and the board's bits measure one axis of cost. Botrel's cube-root attack on pairing target groups, the method behind the BN-128 break on ecdlp.live, states its own limits in those terms. Its abstract gives a unit-cost RAM model with a memory barrier of order r^(1/3), about 2^85 storage units at 255 bits, its author's announcement puts the peak memory at about 2^95 bytes, and ecdlp.live's cube-root page gives about 2^96 bytes for BN254. The two largest breaks made with the method on ecdlp.live ran on reduced curves from a cold start and needed about 96 and about 311 terabytes of disk at peak, by their author's write-ups. HashSmash charges memory above 1 MiB at one bit per doubling, so a time-memory trade-off shows in its score. ecdlp.live shows two figures per curve, the expected work from a cold start and the work with standard precomputation, and ranks by elapsed time, which rewards the table that was built in advance. recursion.fast caps prover memory at 8 GiB and reports nothing more.

A reader who sets a CurveSmash figure beside an ecdlp.live figure sets a computation-only estimate beside a wall-clock measurement. An issue says that the CurveSmash ranking scores computation only wherever it quotes a CurveSmash figure, and treats that as a limit of the metric and not as a flaw of the benchmark, which measures what it was built to measure. A time-memory frontier for the same targets would be a useful second view, and no board publishes one today.

## Reduced rounds and the security margin

A growing count of attacked rounds is not a countdown. The cost of the attack at the highest round reached is what moves a function toward trouble. On HashSmash the SHA-256 results at rounds 40 to 42 stood between 103 and 120 bits by the board's figures on 30 December 2026, in its wounded band, 8 to 25 bits below the 128-bit generic collision cost. Zooko's reading of 17 November put the margin at 39 rounds unsafe and 40 safe, and the December moves did not change that line. A result at round 42 and 119.52 bits tells a designer that the technique reaches 42 rounds at a cost near the generic bound. It tells a user of SHA-256 nothing new. The Poseidon costs that moved in December sit at rounds 9 to 22, while the board's results at rounds 23 to 56, the full partial-round count included, stand near 126 bits in its safe band. The 14.87-bit SHA3-256 result is on a 5-round exploratory track, and on the 24-round frontier lane every result from 7 to 24 rounds sits near 128 bits. Each of these is a laboratory indicator. It would become a security indicator if the frontier reached many more rounds at a cost well below the generic bound, and a practical concern only if someone produced a collision of the full function.

## What a result says about a deployed system

Nothing by itself, and every operator says so in its own words. ECDSA.fail's Terms state that no score is a statement by the operator about the security of the curve, of ECDSA or of any network, or about the feasibility, cost or timing of an attack. CurveSmash's footnote says that exploratory AI review is not proof, and its repository that acceptance is not proof or a practical break. ecdlp.live states that everyday non-pairing curves are not affected by the December 2026 cube-root algorithm, that production pairing curves such as BN254 and BLS12-381 are exposed in arithmetic work and stay safe in practice because of the memory it needs, and it keeps 12 production curves as canaries, all unbroken. HashSmash scores reduced-round variants. provably.fast says its quantum board makes no statement about the security of any network or product that uses these curves, and its FAQ says a postquantum record is not for production as it stands.

Whether a scheme is still fit for a given use is a decision with more inputs than a bit count. The lifetime of the data or the asset, since an attack that costs a year of a state's budget today may cost a month in ten years. The threat model, meaning who would attack, with what budget, and what they would gain. The architecture around the scheme, since a key that signs once and a key that guards a shared pool face different attackers. The incentives. The readiness and cost of the alternative. A contest score is one input to that decision and never a clearance. The BN254 case of December 2026 shows two readings side by side. The Ethereum Foundation asked on 6 December that the curve be treated as insecure, while the published cost estimates ran from 2^67.8 elliptic-curve operations for a one-time table (USD 200 to 360 million in ASICs by its authors, raised to 2^81.0 in their circulated note of 30 December, not yet public) to 2^95.4 scalar instructions for a complete run in Botrel's tower-NFS paper, and the largest BN curve broken on ecdlp.live was the 128-bit BN-128, which its solver does not call a generic record. Both statements can hold at once. A warning weighs the trend and the lifetime of what the curve protects, and a cost estimate measures today. An issue reports both and does not decide for the reader.

## What the alternatives cost

The working thesis of this update is that hash-based constructions are the conservative alternative, and the same boards measure their price. On recursion.fast the accepted frontier on 30 December 2026 ran from 4.20 s at 316.8 KiB to 29.4 s at 34.6 KiB, with the best product at 4.92 s and 42.4 KiB. A pairing-based proof over BN254 is 128 to 256 bytes. On postquantum.provably.fast the hash-based SLH-DSA-128s verification stood at 396.3M gas after a 9.29× reduction, nearly four times Starknet's 100M account-validation limit, while Falcon-512 verified at 24.0M and ML-DSA-87 at 85.6M. The schemes differ in the hashing and arithmetic a verifier must do and in the size of what it must read. For comparison, a Falcon-512 signature is 666 bytes and a Falcon-1024 signature 1,280 bytes, ML-DSA-44 2,420 bytes and ML-DSA-87 4,627 bytes, SLH-DSA-128s 7,856 bytes, against 64 bytes for an ECDSA signature in raw form. The practical question the boards track is how fast these costs fall, and whether they fall to where the schemes fit the systems that would use them. An issue reports that with the same care as the attack estimates, since a thesis argued from one side only is not under test.

## Sources

- The operators' statements. https://ecdsa.fail/terms (section 8), the CurveSmash board footnote and rules, https://ecdlp.live/how-it-works, https://ecdlp.live/cube-root, https://ecdlp.live/inert-index, https://ecdlp.live/subexponential, https://provably.fast/faq, https://quantum.provably.fast/rules, the HashSmash board.
- Ethereum Foundation, BN254 security warning, 6 December 2026, https://blog.ethereum.org/2026/12/06/bn254-security-warning.
- FIPS 204, FIPS 205 and the Falcon specification for signature sizes.
- [Issue 1](../issues/no-01.md) for every board value quoted.

## Changes

- 2026-12-30. First version.
