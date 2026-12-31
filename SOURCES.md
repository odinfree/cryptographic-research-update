# Sources

What an issue reads, by board. Automatic channels (boards, exports, feeds, APIs and bot pull requests) carry the results first. Human channels carry rules, launch posts, judge analyses and status notices. Where a page or feed is named here it was opened for issue 1 on 29 December 2026 and read again on 30 December before publication. Links can move. A link that stops working is a correction, see [CONTRIBUTING.md](CONTRIBUTING.md).

## Yukon (Eigen Labs)

- Platform: https://yukon.org, with the Terms that name Eigen Labs, Inc. as the operator and scorer of every challenge listed. GitHub organisation https://github.com/Layr-Labs.
- Official accounts on X: `@yukonresearch` (launches, rule and closing notices, no record posts) and `@eigenlabs`. Status facts such as a pause or a reviewer change appear in the repositories first and on X one to three days later.

### ECDSA.fail

- Site and boards: https://ecdsa.fail (tabs Spacetime, Pareto and Improvement).
- Public API: https://ecdsa.fail/api/benchmarks, with the `closesAt` field of the benchmark.
- Repository: https://github.com/Layr-Labs/ecdsafail-challenge (a bot pull request for most submissions, one commit on the main branch per promotion, issues).
- Papers: [arXiv 2609.09582](https://arxiv.org/abs/2609.09582) (the contest paper) and [arXiv 2609.28882](https://arxiv.org/abs/2609.28882).
- Terms: https://ecdsa.fail/terms (section 8 on what a score is not). The repository README states the score and the validation.

### HashSmash

- Board: https://yukon.org/hashsmash (tabs Frontier, All Rounds, Time Series and By model). hashsma.sh redirects there.
- Repositories: https://github.com/Layr-Labs/hash-smash (bot pull requests and GitHub Discussions) and https://github.com/Layr-Labs/hash-smash-pareto (the Pareto lanes, gate accounting and announcements).
- Challenge page: https://hfr.yukon.org/.
- Rules and scoring: https://github.com/Layr-Labs/hash-smash-pareto/blob/master/pareto/README.md (the two objectives and the memory term), the scoring-policies and gate-accounting documents in the same repository, the review policy at https://github.com/Layr-Labs/hash-smash/blob/main/docs/JUDGE_LANES.md, and the Terms at https://yukon.org/hashsmash/terms.
- Paper: [arXiv 2611.38903](https://arxiv.org/abs/2611.38903) (the HashSmash write-up).

### CurveSmash

- Board: https://yukon.org/curvesmash (tabs Overview, Judges, Judge Analysis, Time series and All Published Results). curvesma.sh redirects there.
- Repository: https://github.com/Layr-Labs/curvesma.sh (bot pull requests, the judges' write-ups of 30 October and 11 November, issues). The cost model and the rules are in the repository's track documents (COST_MODEL.md and rules.md). Terms: https://yukon.org/curvesmash/terms.

### recursion.fast

- Board: https://yukon.org/recursion.fast (objective selector for the combined score, prover time and proof size).
- Repository: https://github.com/Layr-Labs/recursion.fast (bot pull requests, maintainer commits, the rule change of 18 December in [pull request 417](https://github.com/Layr-Labs/recursion.fast/pull/417)). The contract, the caps and the official machine are in the repository's AGENTS.md and README.
- Launch post: `@ethereumfndn` on X, 10 December 2026.
- Paper the size chain builds on: [ePrint 2026/2930](https://eprint.iacr.org/2026/2930) (BEEP).

## ecdlp.live (Cryptography Consulting)

- Site and boards: https://ecdlp.live/ (prime ladder, pairings and hall of fame, with the Scoreboard at https://ecdlp.live/hall-of-fame?track=scoreboard).
- Feed: https://ecdlp.live/feed.xml, one entry per qualifying verified proof.
- API: `/api/overview`, `/api/leaderboard`, `/api/hall-of-fame` and `/api/solver/<handle>` under https://ecdlp.live, documented at https://ecdlp.live/how-it-works?tab=api.
- Rules and explainers: https://ecdlp.live/protocol, https://ecdlp.live/how-it-works, https://ecdlp.live/algorithms, https://ecdlp.live/cube-root, https://ecdlp.live/inert-index, https://ecdlp.live/subexponential. Transparency log (beta) at https://ecdlp.live/log.
- Feed on X: `@ecdlplive`. It announces first breaks and a selection of records within seconds of the site's verification, with a few hand-written posts, and is not a complete record log. Standings come from the site. Builder: https://cryptography.consulting (`@grittygrease`).
- The GitHub link in the site's footer returned 404 on 29 December 2026 and still at the re-read of 30 December (10:56 UTC), so no repository is listed here.
- Paper: [ePrint 2026/3521](https://eprint.iacr.org/2026/3521) (Inert Index-NFS).

## provably.fast (Starknet Foundation)

- Hub: https://provably.fast (ticker, Standings, Updates page with weekly blocks). The hub's static HTML can lag the live page, so figures are read from the live hub or the sub-sites.
- Sites: https://quantum.provably.fast, https://stwo.provably.fast, https://postquantum.provably.fast, https://starks.provably.fast. Each has rule, scoring and record pages and a `/threads` bulletin. The rules pages are at `/rules` under each site (quantum version 1.1, stwo version 1, postquantum version 1.1, starks version 7.7 at the time of issue 1), and the hub's FAQ is at https://provably.fast/faq.
- Feeds: weekly checks at `api/checks/weekly.xml` and rule changes at `updates.xml` under the hub.
- Repositories: https://github.com/starknet-innovation/provably.fast.swarm (the swarm's repository, public since 14 December 2026 and announced on X on 17 December), https://github.com/starknet-innovation/starks.provably.fast (the starks record and MATHEMATICS.md).
- StarkWare blog posts on the challenges: https://starkware.co/blog/closing-the-cost-gap-for-post-quantum-signatures/ (22 October 2026) and https://starkware.co/blog/making-stark-proofs-smaller/ (28 October 2026).
- Official accounts on X: `@StarkWareLtd`, `@Starknet`, `@StarknetFndn`. The maintainer `@omarespejel` is the de facto human channel.

## Papers cited in issue 1

- [arXiv 2609.09582](https://arxiv.org/abs/2609.09582), the ECDSA.fail contest paper.
- [arXiv 2611.38903](https://arxiv.org/abs/2611.38903), the HashSmash write-up.
- [arXiv 2612.13694](https://arxiv.org/abs/2612.13694), Google Quantum AI on quantum attacks on elliptic curve cryptography within cryptocurrency block times, submitted 8 December 2026. It cites ECDSA.fail and the contest paper.
- [ePrint 2026/2831](https://eprint.iacr.org/2026/2831), Botrel, "Twisted Towers", revised 2 December 2026.
- [ePrint 2026/2930](https://eprint.iacr.org/2026/2930), BEEP (Bloemen, Garreta and co-authors), the method under the recursion.fast size chain.
- [ePrint 2026/3546](https://eprint.iacr.org/2026/3546), Botrel, "A General Cube-Root Discrete Logarithm Attack on Pairing-Based Cryptography", approved 22 December 2026.
- [ePrint 2026/3598](https://eprint.iacr.org/2026/3598), Chai and Fan, "BN254 Below 68 Bits", approved 26 December 2026. The abstract was read, the PDF sat behind a bot check.
- A one-page methodological note from the same authors on sub-threshold filtering heuristics and percolation accounting in BN254 STNFS benchmarks, dated December 2026 and circulated on 30 December 2026. It announces the revision of [ePrint 2026/3598](https://eprint.iacr.org/2026/3598). The revision was not on the ePrint page when issue 1 was written, so the figures quoted from it are the note's. No public copy of the note was found at that time. It is the one source in issue 1 without a public URL, cited because it comes from the authors of the result it revises.
- Ethereum Foundation, BN254 security warning, 6 December 2026: https://blog.ethereum.org/2026/12/06/bn254-security-warning.

## Standards cited in the learning section

- FIPS 180-4, Secure Hash Standard (SHA-256), https://csrc.nist.gov/pubs/fips/180-4/upd1/final.
- FIPS 202, SHA-3 Standard, https://csrc.nist.gov/pubs/fips/202/final.
- The BLAKE3 specification, https://github.com/BLAKE3-team/BLAKE3-specs.
- The Zcash protocol specification, for the Poseidon instance of Orchard, https://zips.z.cash/protocol/protocol.pdf.
- FIPS 204, Module-Lattice-Based Digital Signature Standard (ML-DSA), https://csrc.nist.gov/pubs/fips/204/final.
- FIPS 205, Stateless Hash-Based Digital Signature Standard (SLH-DSA), https://csrc.nist.gov/pubs/fips/205/final.
- The Falcon specification, https://falcon-sign.info/falcon.pdf.

## Posts and write-ups cited in issue 1

All posts are the authors' own and were opened directly.

- The BN254 thread of 9 December 2026 and its replies. `@Raullen`, https://x.com/Raullen/status/2130522955893682391. `@zkgbo`, https://x.com/zkgbo/status/2130677320281165991. `@Zac_Aztec`, https://x.com/Zac_Aztec/status/2130609738148647032. `@dankrad`, https://x.com/dankrad/status/2130690765231714438. `@Raullen` on the CurveSmash port and the units, 10 December, https://x.com/Raullen/status/2131054872275640598.
- `@grittygrease` on the peeling constant in sub-76-bit BN254 scores, 12 December 2026, https://x.com/grittygrease/status/2131568595561812294.
- `@RenaudDUBOIS10` (ZKNox) on the scale of what is broken, 29 December 2026, in reply to `@odin_free`. ZKNox write-up on migrating from BN254 to BLS for privacy protocols at zknox.eth.limo.
- `@hellkama_eu`, BN-128 and BLS12-184 write-ups: https://github.com/juho-hanhimaki/bls12-184-campaign and https://github.com/juho-hanhimaki/cyclic-correlation-gaussian-period-dlp.
- `@Raullen`, open-research repository: https://github.com/raullenchai/open-research.
- `@zkgbo`, the orbit-batch code: https://github.com/gbotrel/orbit-batch (archived, moved to https://github.com/gbotrel/papers).
- `@dadstrengthday`, ecdlp.live toolkit: https://github.com/gevermann/ecdlp-live-toolkit.
- `@recmo`, the recursion.fast proof-size chain, 22 to 28 December 2026, on X. BEEP repository: https://github.com/worldfnd/BEEP.
- `@cyberaxe`, SHA-256 round posts of 27 and 29 December 2026, on X.
