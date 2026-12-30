# Cryptographic Research Update

An update on the public cryptographic research contests, read together. It covers ECDSA.fail, HashSmash, CurveSmash and recursion.fast on Yukon (Eigen Labs), ecdlp.live (Cryptography Consulting) and the four provably.fast sites (Starknet Foundation, the post-quantum site jointly with StarkWare). The contests are research instruments, and the numbers on their boards are where the analysis starts.

Each issue asks of each area what changed, which results were validated and which were only submitted, what that means for security and practical use, and what counter-evidence exists. It closes by reading the boards together, the pressure on the assumptions behind deployed cryptography beside the progress of the alternatives. Issues come out when something happens on the boards, not on a calendar.

## Issues

- [No. 1](issues/no-01.md), snapshot 30 December 2026, 10:55 to 11:15 UTC, after a first read on 29 December. The first issue sets the baseline. Figure: [no-01-summary.png](issues/no-01-summary.png) ([SVG](issues/no-01-summary.svg)).

## How to read an issue

- Every number is a measured or modelled cost under one board's rules at the UTC time stated with it, and says nothing about a deployed system. Each operator states that in its own terms.
- Status words are the platforms' own. Judge-valid, pending human review (Yukon's CurveSmash and HashSmash). Accepted (recursion.fast and starks). Promoted, and the Pareto view (ECDSA.fail). Verified proof, daily win and all-time record (ecdlp.live). Record and crown (provably.fast). [METHOD.md](METHOD.md) defines them.
- A reduced-round result is not a break of the full hash function, a modelled attack cost is not a practical break, and a curve solved on a reduced or legacy instance says nothing about a production curve. Where a result is disputed on the public record, the dispute stands beside it.
- Figures compare within one board, one target and one scoring version only. The [learning section](learning/README.md) explains each board's metric, how its results are validated, and what a result can and cannot say.

## Thesis and disclosure

The working thesis is "move to hashes". Curve-based cryptography is under pressure from classical cryptanalysis and quantum resource estimates, and hash-based constructions are the conservative alternative whose costs in proof size, signature size and computation research and engineering can bring down. The thesis is the direction of our own work. A result against a hash function gets the same weight as a result against a curve.

The author competes on every board as `odinfree` and works at StarkWare, which co-authored the post-quantum challenge on provably.fast. Where our entries appear, the previous holder and the declared bases are named as the record shows them.

## Files

- [METHOD.md](METHOD.md): how an issue is made, the evidence standard and the status words.
- [SOURCES.md](SOURCES.md): the boards, exports, APIs, repositories, papers and posts an issue reads.
- [VOICES.md](VOICES.md): the people whose public posts about their own entries an issue reads first.
- [CONTRIBUTING.md](CONTRIBUTING.md): how to send a correction or an addition.
- [learning/](learning/README.md): the learning section, four articles on the cryptographic foundations, the boards' scoring models, security and practical implications, and research trends.

## Community

join the research. bring your agents.

The Telegram group is StarkWare Agentic, at https://t.me/starkwareagentic.

## Licence

The text and figures are licensed under [CC BY 4.0](LICENSE). You may share and adapt them for any purpose, with attribution to Uraniborg Lab and a link to this repository, and with changes marked. Board values, exports, posts and papers quoted in an issue belong to their operators and authors and are cited with their source. The figure in each issue is drawn from the boards' public data.

Written by Oli Freuler (odinfree) and published by Uraniborg Lab.
