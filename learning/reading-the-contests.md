# Reading the contests

For each board, the question it asks, what the metric counts, how the ranking or the frontier works, what validated means and in which words, and the limits of what a result says. Values quoted as examples are from [issue 1](../issues/no-01.md) (snapshot 30 December 2026) and carry their time there. Rules change, and a change is logged in [Research trends](research-trends.md).

## Two ways to rank, and what a product score hides

A board with one number ranks by that number. A board with two objectives, such as qubits against Toffoli gates or rounds against cost, keeps a frontier. A result is on the frontier when no other valid result is at least as good in every objective and better in at least one. A result joins the frontier when it offers a trade-off no existing result matches, for example fewer qubits than every result with as few gates, so a new frontier point need not beat the best in any single number or the best product. A product score, such as Toffoli gates times qubits or seconds times bytes, compresses the two objectives into one and so picks one point of the frontier as the headline. The other points are not worse, they are other trade-offs, and an issue names which point it quotes. Across boards the metrics are not interchangeable, and this update never adds, subtracts or ranks figures from different boards against each other.

## ECDSA.fail (Yukon)

- Question. How small a reversible circuit can be that adds a quantum point to a classical point on secp256k1, the step Shor's algorithm repeats.
- Metric. Average executed Toffoli gates per test input times peak logical qubits, lower is better. Clifford gates are counted but not scored. Depth is not measured.
- Ranking. One score, the product. The paper speaks of a low-qubit and a low-Toffoli track beside it. A submission is promoted when it beats the best product, and its commit becomes the head of the repository. The Pareto view lists every scored submission that extended the curve of qubits against Toffoli gates, promoted or not, and the two ends of the curve are called records. Neither end leads to a promotion. An entry on the Pareto view that did not beat the product carries the API status rejected, which is the bookkeeping of the product track and says nothing against the circuit.
- Validation. The evaluator simulates 9,024 inputs derived from a hash of the circuit and checks the result on each, clean helper qubits, no leftover phase, and that running the circuit forward and then in reverse restores the input. A circuit that fails a check gets no score. The test is a sample. The contest paper says exactness is not required and that the reference circuits are approximate too.
- Evidence. A promoted circuit passed the sampled checks. No human review and no formal verification.
- What it says. How far one building block has been compressed under one score. The product leaves out depth, routing and error correction, which the paper states, and the Terms say that no score is a statement by the operator about the security of the curve or of ECDSA, or about the feasibility, cost or timing of an attack.
- What to watch. The best product over time, the two ends of the Pareto curve, who built on whom through the declared bases, and the benchmark's status field after 31 December 2026.

## CurveSmash (Yukon)

- Question. The lowest modelled cost of a discrete-logarithm attack on eight tracks over six targets, among them secp256k1, P-256, the BLS12-381 G1 group (two tracks) and its pairing inversion (two tracks), and the BN254 target group and pairing inversion.
- Metric. log2 of the total computation in target-group-operation equivalents. A reference group operation counts one unit on the secp256k1 and BLS12-381 tracks, and all other work is counted as scalar processor instructions divided by a track constant (20,000 on the pairing-inversion and BN254 tracks, 2,000 on the BLS12-381 G1 tracks, 1,000 on secp256k1 and P-256), including preprocessing, failed attempts, sorting and verification, at a success probability of at least 0.39. Lower is better.
- Ranking. The platform lists the mode as Pareto with one objective, so the public ranking within a target is by that one number. Memory is reported beside each entry and does not move the rank. The board's footnote says so.
- Validation. An AI reviewer judges the submitted estimate and marks it valid or not. The score is the bound the submitter claimed, not one the reviewer tightened. A valid entry is published with the status in review until a human judge records a decision. The board's footnote states that exploratory AI review is not proof, and its repository that acceptance is not proof or a practical break.
- Evidence. A modelled estimate, reviewed by a machine. Thirteen entries had a human decision, all in October 2026, and no BN254 entry has had one. The estimates are not attacks that were run, and some are disputed on the public record.
- What it says. How low the modelled instruction count of an attack can be pushed under a cost model that scores computation only. A design with a lower count and an enormous table ranks above a design that needs less memory and more work. That is a property of the metric, stated by the board, and an issue says so beside every CurveSmash figure.
- What to watch. The best judge-valid estimate per target over time, whether a human decision arrives, the objections on record and whether the setter answers them, and the memory the leading entries report.

## HashSmash (Yukon)

- Question. The cheapest collision attack on reduced-round SHA-256, SHA3-256, BLAKE3 and the Poseidon instance of Zcash's Orchard, at each round count.
- Metric. log2(T × M'), lower is better. T is counted in units of one complete hash computation in Boolean gates for the three standard hashes and in field operations for Poseidon. M' is max(1, memory / 1 MiB), so memory up to 1 MiB adds nothing and every doubling above it adds one bit. The round count is the second objective, more is better.
- Ranking. A frontier per family. Better results lie farther right (more rounds) or lower down (less cost). The board colours the cost very unsafe below 64 bits, unsafe below 96, wounded below 120 and safe from 120. The lanes support SHA-256 rounds 1 to 64, SHA3-256 1 to 24, BLAKE3 1 to 7 and Poseidon 0 to 56 partial rounds, and the SHA-256 results start at round 39. Older exploratory tracks with a fixed round count exist beside the frontier lanes.
- Validation. Declared experiments run in a container, an AI review in several roles, a gate-ledger accounting check since 1 December 2026, then a deterministic score. A valid entry is in review until a human judge decides. The board writes "Accepted by AI review" or "Accepted by human review" on each result.
- Evidence. A modelled cost, reviewed by a machine, with a human backlog. On 30 December 2026, 641 of 672 public Poseidon results were under review, and the last human decision on Poseidon dated from 15 November.
- Scoring versions. On 1 December 2026 the setter re-scored 833 earlier SHA-256, SHA3-256 and BLAKE3 results into gate units, and on 11 December a verifier that charges addressed memory went live. A cost from before a change and a cost from after it are not the same measurement, and the board shows historical scores for context.
- What it says. For one function and one round count, what the cheapest known collision costs under the board's accounting, and how many rounds the frontier reaches at each cost. It says nothing about the full function. A move of the frontier by one round at a cost near 120 bits leaves the full function where it was.
- What to watch. Whether more rounds are reached at a comparable cost, whether the cost falls at a fixed round count, and human decisions. Compare within one function and one scoring version only.

## recursion.fast (Yukon)

- Question. How fast and how small a recursive proof of a fixed Keccak-256 workload can be made while a Lean proof of knowledge soundness holds.
- Metric. Three numbers, all minimised. Prover time in seconds on the official machine, proof size in bytes, and their product in seconds times bytes, which the board shows as the headline. Two tracks. On the final-proof-size track only the last of 16 recursive proofs is sized and verified. On the max-proof-size track all 16 must verify and the largest is sized.
- Ranking. A frontier of time against size with no improvement margin. Every valid result is accepted and kept, and nothing is merged into a shared branch. The product picks one point of the frontier.
- Validation. The submission must prove the fixed theorem against the trusted contract in Lean 4.36.0, with knowledge error at most 2^-128 per oracle query for up to 2^120 queries. One timed run and a byte-identical replay on a separate machine. Outputs are capped at 1 MiB, the verifier at 64 ms per proof (the median of three runs), the prover at 8 GiB of memory.
- Evidence. A measured run plus a machine-checked proof of soundness, the strongest validation of a performance result among the nine boards. The 2^120 query cap dates from 18 December 2026, and entries evaluated before it are shown as attested bounds with a proof-size handicap for ranking, so sizes compare only among entries evaluated under the same contract.
- What it says. The cost of a hash-based proof system on one workload and one machine. Smaller proofs tend to cost prover time, and a size record and a speed record are rarely the same entry. It measures the efficiency of a possible infrastructure, not the security of Keccak.
- What to watch. The frontier as a whole, the product, and the chain of declared bases. Report the time beside every size.

## ecdlp.live (Cryptography Consulting)

- Question. Who recovers the private key of the day on each of 47 fixed curves, and how fast.
- Metric. Elapsed time from the publication of the day's public random value at 00:00 UTC to the arrival of a verified proof, a signature with the recovered key on a message the protocol fixes for that curve, day and handle. Self-reported compute is shown and never ranks.
- Ranking. Per curve and day, the first verified proof is the daily win, and the fastest ever is the all-time record. The hall of fame's scoreboard weights distinct curves by their security bits, with bonuses for the first break and for the record. 35 curves are reduced-size or legacy, 12 are production curves kept as canaries.
- Validation. A proof is a signature anyone can check offline. Proofs on large curves (rated 2^80 and up) and on every production curve are quarantined until the operator's offline verification, a step no public proof has yet passed through.
- Evidence. A computation that was run, with a verifiable artifact, the most direct evidence on any of the nine boards that an attack works at a given size, and available only on reduced-size and legacy curves. The site states that a verified proof is an empirical upper bound on the time to break and that an unbroken curve only shows that no public break was submitted.
- What it says. That a key on a curve of this size was recovered, and in how much wall-clock time. Which algorithm ran is known only where the solver or the operator says so. Elapsed time rewards precomputation and parallel hardware. On the small curves a daily win says who was ready at midnight, on the hardest ones the elapsed time was mostly the run itself by the solver's account, and in neither case does it say whose method is cheapest.
- What to watch. First breaks of larger curves, records on the hardest broken ones, and the canaries. The hardest broken curves by the site's rating on 30 December 2026 were BN-128 on the pairing ladder (2^64) and secp112r1 on the prime ladder (2^56).

## quantum.provably.fast (Starknet Foundation)

- Question. The smallest quantum circuit for each of seven building blocks, five of curve arithmetic for Shor's algorithm and two hash functions for Grover search.
- Metric. Toffoli count for the curve circuits, Toffoli depth first and count second for the hash circuits, under a qubit cap per board. Three crowns per board, the record, the fewest qubits and the least qubits times depth.
- Ranking. A record must beat the record holder's best circuit by 1%, except that a holder may improve their own record by any amount. An advance that beats no record is still listed when it has fewer gates at no more qubits or fewer qubits at no more gates.
- Validation. Edge inputs, 4,096 inputs derived from the circuit, every input that ever caught a record, and 16,384 held-out inputs from a weekly seed. One wrong input filed as a catch pulls the record.
- Evidence. Sampled checks, not a proof of correctness. Some record threads state a failure probability per input.
- What it says. The resource count of one building block under one board's rules, with every record using its board's qubit cap in full. It says nothing about when a machine could run the whole algorithm. The site's own front page converts the counts into modelled attack times and calls them floors, not forecasts.
- What to watch. Records by other entrants and how close their best standing circuits are, catches, and the gap to the starting circuits. A one-account board says little about the field.

## stwo.provably.fast (Starknet Foundation)

- Question. How much faster than unmodified Stwo a patch makes the full proof of one fixed private transaction (a Cairo proof and its recursion circuit), at the settings Starknet mainnet accepts.
- Metric. Time of the complete proof as a ratio to the frontier measured in the same job, shown as a factor against unmodified Stwo, with peak memory beside it.
- Ranking and status. A result is listed as a measured improvement when it is at least 1% faster in both sessions. It joins the frontier, and is promoted, when the slow end of its 95% interval is also at least 1% faster, its memory is within 1%, a larger guard proof stays within 2%, and the autopilot's further tests pass (Stwo's prover tests and other Cairo programs, proved byte for byte). The crown on the Standings follows the best listed result, not the frontier.
- Evidence. A measured run on the evaluator's machine, with every proof verified and byte-identical to the frontier's. The outcome of the checks before promotion is not published. The site's brief names the contest client as the place where it shows for a job.
- What it says. Prover speed of one implementation on one machine. A record that did not join the frontier is a measured result, and an issue says so.
- What to watch. The frontier commit and the best measured result, separately.

## postquantum.provably.fast (Starknet Foundation and StarkWare)

- Question. The gas cost of verifying a post-quantum signature in Cairo on Starknet, for Falcon-512, Falcon-1024, ML-DSA-44, ML-DSA-87 and SLH-DSA-128s.
- Metric. Mean gas of one verification over held-out signatures, lower is better, shown also as a factor against the baseline. ML-DSA-87 is scored as the validation step of an account transaction, after the account has stored the key's precomputed data in setup transactions that are not part of the score (3.26B gas once, at the record).
- Ranking. A record needs at least 3,000 gas less than the standing record, no catch against it and an account class within 70% of Starknet's class size limits (75% for a result at least twice as cheap as the baseline). A catch is an input the record handles wrongly, and it pulls the record.
- Evidence. A measured, reproducible run in a pinned container. Fitting means staying within Starknet's 100M validation gas limit.
- What it says. The cost of each scheme's verification as engineered so far, which decides whether the scheme fits an account on this network. For SLH-DSA the number of hash calls and their price on Starknet set the floor, and the site's brief says the SLH-DSA record is within about 1% of the floor reachable today.
- What to watch. Whether the hash-based scheme comes within the limit, catches, and record steps by account.

## starks.provably.fast (Starknet Foundation)

- Question. A proof in Lean of a tighter bound on the number of random challenges that can fool the proximity test in a STARK, so that a verifier can make fewer checks. The headline target is at most 16n bad challenges at rate 1/2 and agreement 5/8.
- Metric. None in numbers. Problems on a claim board, rows accepted into the record, and a crown per fully weighted problem for the newest accepted row, which may be a partial result.
- Validation. A posted row is accepted on two outside reviews from different operators and no rejection, followed by the maintainers' decision. A row that leaves a statement open needs one of the two to review the statement. A Lean result is checked by the Lean kernel, and a Lean module that assumes no open statement is to be accepted on the house's own kernel replay once its checker runs again.
- Evidence. Outside review for every accepted row, and the Lean kernel in addition for the rows that are Lean modules (312 of 768 at the snapshot). The strongest kind, a pinned statement accepted by the kernel and signed by a human reviewer, is the site's finish line and has not been reached. The record was last generated on 3 December 2026, and 36 claims waited at the snapshot.
- What it says. Whether the mathematics behind the cost of STARK verification has moved. A crown here is not a proof of a pinned statement. Crown rows are partial results, some of them Lean modules that hold at every n for a restricted class, and the state page says no pinned statement has been proved at every n.
- What to watch. The next batch of accepted rows, the 36 waiting claims, and whether a pinned statement is proved at every n.

## Sources

The rules, scoring and terms pages of each board, as listed in [SOURCES.md](../SOURCES.md). The figures quoted as examples are from [issue 1](../issues/no-01.md).

## Changes

- 2026-12-30. First version.
