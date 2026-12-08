<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
# Awesome Proof checking and verified proof machines

Certificate checkers, alternate kernels, mechanised metatheory, and verified executable provers are different assurance mechanisms. This collection records boundaries rather than conflating them.

**Status:** starter collection, initial review 2026-11-15. **Curator:** unassigned — contributions welcome. Entries are original short annotations of external sources, not endorsements or copies of their content. No tool was installed or executed for this initial list.

## Start here

- [CakeML verified checking](https://www.cakeml.org/checkers.html) — Understand verified certificate-checker examples and their scoped proofs.
- [SMTCoq](https://github.com/smtcoq/smtcoq) — Explore certified checkers for supported external SAT/SMT witnesses.
- [Alethe Carcara checker](https://github.com/ufmg-smite/carcara) — Find an implementation-diverse Alethe checker; it is not claimed to be formally verified.

## References and implementations

- [MetaRocq](https://github.com/MetaRocq/metarocq) — Study mechanised Rocq metatheory and verified checking/erasure.
- [Lean4Lean](https://github.com/digama0/lean4lean) — Study a Lean kernel reimplementation and its formalisation effort.
- [nanoda](https://github.com/ammkrn/nanoda_lib) — Study an independently implemented Rust checker for Lean declarations.
- [Candle](https://cakeml.org/candle/) — Read the declared scope of machine-code-level verified HOL proving.

## Examples and community routes

- [CakeML LPR checker](https://github.com/tanyongkiam/cake_lpr) — Follow an LRAT/LPR-checking case study with mechanised correctness claims.
- [VeriPB](https://veripb.org/) — Understand a pseudo-Boolean proof format and checker ecosystem.
- [Dedukti](https://github.com/Deducteam/Dedukti) — Explore logical-framework rechecking and separate translation soundness.
- [CakeML project](https://cakeml.org/) — Compare a compiler proof, an application proof and an end-to-end runtime theorem.

## First exercise (not yet execution-tested here)

Choose one proof producer and an independent checker, identify the certificate format, and document which theorem (if any) connects the executable checker to soundness.

## Assurance and interoperability

Resource review, 8 December 2026.

| System | Input and checking boundary | Evidence to retain |
| --- | --- | --- |
| [SMTCoq](https://github.com/smtcoq/smtcoq) | A supported external SAT/SMT solver supplies a witness to checkers formalised in Rocq. | Record the supported theories, witness translation and exact Rocq assumptions. |
| [MetaRocq](https://github.com/MetaRocq/metarocq) | Verified type checking and erasure operate on specified representations of Rocq terms. | Cite the metatheorem and its well-formedness assumptions when describing an extracted checker. |
| [Lean4Lean](https://github.com/digama0/lean4lean) | A second Lean kernel implementation checks Lean declarations. Its derivation from the original design matters when assessing independence. | Record export format, versions and the particular metatheory result used. |
| [nanoda](https://github.com/ammkrn/nanoda_lib) | A Rust implementation checks declarations supplied through a Lean export. | Identify the exporter, supported kernel features, environment and treatment of axioms. |
| [Candle](https://cakeml.org/candle/) | The HOL4 proof connects the CakeML implementation of a HOL Light-style prover to soundness of the theorems it prints through its certified interface. | Cite the executable theorem and its machine and output assumptions. |
| [CakeML certificate checkers](https://cakeml.org/checkers.html) | Individual implementations have verification results for particular formats. The LPR checker consumes a formula and a clausal witness. | Name the checker, theorem, producer, format and concrete artifact in any replay claim. |
| [Carcara](https://github.com/ufmg-smite/carcara) | The checker reads Alethe proofs from SMT solvers. | Record the supported rules and any holes, elaboration or options affecting acceptance. |
| [GRAT](https://satcompetition.github.io/2024/downloads/checkers/grat.pdf) | For SAT, `gratchk sat` checks the assignment against the formula. For UNSAT, `gratgen` converts a DRAT proof into evidence for the verified checker. | Record the problem transformation, certificate files, checker revision and theorem boundary. |
| [VeriPB](https://veripb.org/) and [CakePB](https://cakeml.org/checkers.html) | Pseudo-Boolean proof production, elaboration and verified checking can use different programs. | Name the proof format/version and whether the CakePB stage ran on the specific proof. |

One estate run supplies a concrete replay. The pinned CakeML LPR checker reported `s VERIFIED UNSAT` for the upstream CNF and original witness, and the BoJ routes returned `verified`. The test then removed the final inference and checked that the public routes returned a rejection. This establishes the two observed outcomes for that build. The scope of the checker theorem and the behaviour of the service around it require separate evidence. [Pinned checker and fixture](https://github.com/tanyongkiam/cake_lpr/tree/033aad53d1733bd4b8ca41cf6f1b5fb5d84f8de2) · [Replay script](https://github.com/stuff-of-awe/boj-server-cartridges/blob/a47c397bc48f92ece4cb1b6b391f1c9f9596c063/cartridges/domains/formal-verification/proof-mcp/tests/public-lpr.sh) · [Hosted run](https://github.com/stuff-of-awe/boj-server-cartridges/actions/runs/46415079452)

Never treat verified compilation alone as checker correctness. Record accepted input, trusted parser, theorem statement, execution semantics, and whether outputs were independently replayed.

## Scope and upstream survey

This collection exists to offer a task-oriented route through Proof checking and verified proof machines, with explicit source-level and execution-evidence boundaries. A preliminary 2026-11-15 search identified broader alternatives such as [awesome-formal-verification](https://github.com/hohieuai/awesome-formal-verification) and [formal-verification-resources](https://github.com/astrio-labs/formal-verification-resources); a comprehensive upstream awesome-list survey is still required. We have not claimed uniqueness, tested these resources, or adopted upstream text. Related categories: [Stuff of Awe catalogue](https://github.com/stuff-of-awe/.github/blob/main/docs/collections/CATALOGUE.adoc).

This list is community maintained, not a mirror or endorsement by any linked project. Please send link, licence, version and security corrections by [issue](https://github.com/stuff-of-awe/awesome-proof-checking/issues) or [PR](https://github.com/stuff-of-awe/awesome-proof-checking/pulls). Follow [curation policy](https://github.com/stuff-of-awe/.github/blob/main/docs/collections/MAINTENANCE.adoc). Text in this repository is CC-BY-SA-4.0; upstream materials retain their own licences.
