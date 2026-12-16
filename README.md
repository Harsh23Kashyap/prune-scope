# Prune Scope

An inspectable finite check for moving extrema inside recursive rules. Select six facts, follow the original and pruned pipelines, and export the precise interpretation where they disagree.

[Open the inspector](https://harsh23kashyap.github.io/prune-scope/) · [Findings](FINDINGS.md) · [Frozen protocol](PROTOCOL.md)

## Result

The registered census contains 6,144 unary programs and 2,304 binary-join programs, with all 64 interpretations checked for each. Six same-group pair probes agree with exhaustive checking on the unary family, but miss all 1,470 invalid binary-join programs. The registered 24-state contextual basis agrees with the exhaustive reference on both finite families. These are comparison budgets, not measured speedups or a theorem for arbitrary Datalog.

A run-only check answers a narrower question: it passes despite a universal counterexample in 2,696 unary and 1,415 binary-join programs. This does not mean those particular seed runs are wrong. The inspector distinguishes the two scopes, fixed points and cycles.

The source-bound shortest-path cohort covers 729 ordered four-node DAGs with absent or weight-one/two forward edges, each with four sources. All 2,916 cases agree across stratified minima, pushed minima and the conventional reference. We do not reproduce DeALS benchmark performance.

## Use the application

Choose a presentation example or any saved program through its ID and complete rule/map/edge-or-trigger/exit/extremum controls. Select an interpretation with six fact toggles or the state slider. Every displayed operator result is cross-checked against the saved exhaustive table. The shortest-path source cohort loads separately with its own checksum. Reviews save locally or export as JSON with exact relations, notes, scope and the study checksum.

The full scientific outputs remain in analysis/first. Main application data is approximately 2.8 MB; the complete 1.4 MB source cohort loads on demand. Both are verified before use. No private data, model service or external compiler runs in the browser.

## Reproduce

Python 3.14.7, standard library only; Node is needed for the independent cross-language application check. No GPU or downloads are required.

```sh
python3 scripts/check_release.py
python3 scripts/build_site.py
python3 -m http.server --directory _site 8000
```

Use a fresh checkout or move an existing generated analysis/fresh directory aside before repeating the release command. It refuses to overwrite outputs. The release check independently validates every saved program and source case, verifies the complete site projection, generates and independently checks a fresh census, compares six output files byte for byte, and cross-checks every frontend interpretation against the saved result. Thirteen original scientific files are sealed. First outputs and original local validation receipts are preserved.

## Sources and boundaries

Zaniolo, Yang, Interlandi, Das, Shkapsky and Condie, [Fixpoint Semantics and Optimization of Recursive Datalog Programs with Aggregates](https://arxiv.org/abs/1707.05681v2), 2017 preprint; [2018 ICLP follow-up](https://drops.dagstuhl.de/entities/document/10.4230/OASIcs.ICLP.2018.9). Scholarly credit belongs to the authors. Own code is MIT; no source PDF is redistributed.

The finite grammar has two groups, three costs, explicit partial maps and particular unary/binary rule shapes. It does not certify unbounded arithmetic, arbitrary joins, other aggregates, real compilers or distributed executions. Appendix C's printed Example 11 permits 12, while adjacent prose stops at ten; the literal fixture and separately labelled strict-boundary variant preserve that distinction. This is a version-specific transcription observation, not an author-confirmed erratum or the contribution.

## Interface checks

Native Chrome checks covered all state choices and each configuration control, actual JSON export, saved-review restore/undo/clear, editor Source/Styles/Cancel with selection and note preserved, keyboard slider/skip link, finite explanation and offscreen stop, real main/source 404 and checksum errors with recovery, 390 px phone at actual 33.6 px body text (200%), and 820 px tablet. The calculation layer independently matches all 540,672 saved outcomes. This does not mean every native program combination was clicked.

Spoken-reader output, OS reduced-motion emulation, complete keyboard/editor formatting, light-appearance/full contrast review and official performance scores remain separate checks. No accessibility or performance certification is claimed.
