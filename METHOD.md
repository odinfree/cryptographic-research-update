# Method

How an issue of the Cryptographic Research Update is made. The issues follow the rules below, and where one departs from them it says so.

## What is covered

Nine public boards from three operators, as the operators' own pages state it. ECDSA.fail, HashSmash, CurveSmash and recursion.fast run on Yukon, which Eigen Labs operates. ecdlp.live was built and published by Cryptography Consulting. The provably.fast sites (quantum, stwo, postquantum and starks) are run by the Starknet Foundation, the post-quantum site as a joint work with StarkWare, with support from OpenZeppelin. Who runs what was verified on the pages before it was written.

## Evidence

- Every figure is read on the primary source, which is the board, its export or API, the repository, or the ePrint or arXiv page. A post on X is cited only as its author's own and is opened directly, never taken from a search result or a summary.
- Every figure carries the UTC time it was read, and a later time where it moved during the day. Ranks on some boards change within hours.
- Before publication a second, independent pass re-checks every number against its public source. In our working files a claim is marked as seen on the primary source, as reported by a secondary source or a model and not yet seen, or as inferred, with the reasoning stated. An issue states as fact only what was seen on the primary source. A reported claim is named as such or left out.
- A document that reaches us from its authors before it is public is cited only when it comes from the authors of the result it concerns. The issue says that it is not yet public and how it reached us, attributes its figures to the document and not to the published paper, and checks them against the public version when that appears.
- A derived number (a percentage, a factor, a difference) is computed from the sources' values, and the arithmetic is kept in the editorial notes.
- Nothing is reproduced. We do not run contest code, rebuild circuits or re-run attacks for an issue, and results are described at the level the contest publishes them, without attack code or exploit detail.

## Status words

An issue uses the platforms' own words for the state of a result and does not relabel them.

- Judge-valid, pending human review. On Yukon's CurveSmash and HashSmash an AI judge marks an entry valid and a human decision comes later, if it comes. Nothing judge-valid is called accepted or certified.
- Accepted. On recursion.fast, automatic after a Lean certificate check, a timed run and a byte-identical replay. On starks.provably.fast, a row taken into the record after two outside reviews from different operators.
- Promoted, and the Pareto view. On ECDSA.fail only a submission that beats the best product is promoted. Submissions that extend the trade-off curve between qubits and Toffoli gates are listed on the Pareto view, promoted or not, and the site calls the two ends of that curve records. An issue calls these entries records, whatever the API field says.
- Verified proof, daily win and all-time record. On ecdlp.live a proof is a signature with the recovered key on a message the protocol fixes for that curve, day and handle, ranked by elapsed time since 00:00 UTC. Self-reported compute never ranks.
- Record and crown. On provably.fast a record is the best verified result on a board, a crown is the current holder of a board cell, and the "since" date is the date of the current record, which can be later than the lead change. On Stwo a result is promoted when it joins Stwo's own frontier, a stricter bar than the board record.

## What a result means

- A modelled attack cost is a number under one board's cost model and is not a practical break.
- A reduced-round result is not a break of the full hash function.
- A curve solved on ecdlp.live is a reduced or legacy curve. The production canaries are reported as the site lists them.
- A quantum circuit record is a resource count for one building block under the board's rules.
- Where a result is disputed on the public record, the dispute is stated beside the result with its source, and the result is not presented as settled until the operator rules.
- A result is read on four axes, the computation, the memory, the practical feasibility and the kind of evidence behind it. Where a board scores one axis only, as CurveSmash scores computation and reports memory without ranking it, an issue says so beside the figure.
- A contest score is never a statement about whether a scheme is fit for a given use. That decision has more inputs than a bit count, and an issue does not make it for the reader.
- Trends are compared within one target, one metric and one scoring version. A change to a scoring model or a rule starts a new series and is logged in the learning section with its date.
- The working thesis is a hypothesis under test. Each issue states what in its snapshot speaks against it, and a result that goes against the thesis gets the same weight as one that supports it.

## People

- Public, contest-related information only, as the person presents it. Pseudonyms stay pseudonyms. A pseudonym is linked to a name only where the person makes the link on the same public profile.
- The voices an issue reads first are ranked in this order. Participants who write publicly about their own entries, with numbers and credit to the people they built on. Organizers, operators and judges who announce and explain results or rule changes. Researchers and commentators who interpret the results. Accounts that only repost or amplify are not voices, and an automated feed is listed as an official source.
- Our own entries are credited as the record shows them, with the previous holder and the declared bases. The author's handle appears like any other. A result that beats one of ours is reported in the same words as one of ours that beats another's, and objections to our own results, our errors and our corrections are reported like anyone else's.

## Cadence and snapshots

An issue is triggered by an event on the boards, such as a record changing hands, a catch, a rule change, a promotion or a human review pass. It states its snapshot time at the top, and later issues report changes against the previous snapshot. At publication the boards are read again and every value that moved is updated with its time.

## Learning section

The repository's [learning section](learning/README.md) explains the cryptographic foundations, each board's scoring model and validation, the security and practical reading of a result, and the trends across issues. An issue links to it instead of re-explaining. The section grows with each issue, logs scoring and rule changes with their dates, and records what each snapshot taught.

## What stays out

Internal benchmark figures, private projects and the details of our own infrastructure. Attack code and exploit detail beyond what the contests publish.

## Corrections

A correction with a public source and the time it was read is applied in the issue with a dated note. See [CONTRIBUTING.md](CONTRIBUTING.md).
