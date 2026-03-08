# Quran Research Status

Snapshot date: 2026-03-08

This note summarizes the current state of the local Quranic Corpus research repos related to completing the treebank: serving the data, chunking verses into graphs, parsing graphs, and moving from the legacy SVM parser toward a transformer-based parser.

## Executive summary

- The strongest part of the stack today is the corpus data/API layer, especially the TypeScript API port.
- The frontend migration is active, but the AI research stack is still mostly baseline and tooling work, not yet a proven end-to-end treebank completion system.
- The SVM parser is the most established parser baseline.
- The neural chunker exists as a BiLSTM baseline with training/evaluation code, but it looks like an early research repo rather than a productionized pipeline.
- The neural parser now has local transformer work in progress, including checkpointing and offline bootstrap tooling, but this work is still uncommitted and was not runnable in this workspace because `torch` is not installed.

## Treebank completion: current picture

The backend treebank data is not empty or speculative. The Java API test suite hard-codes the current syntax coverage shape:

- `7373` syntax graphs
- `32617` covered tokens
- coverage intervals:
- `1:1:1` through `9:91:26`
- `59:1:1` through `114:6:3`

That means the project already has a substantial gold treebank slice, but coverage is still discontinuous. This matches the general project framing that a large portion of grammar diagrams/treebank work remains incomplete.

In practical terms, the current work is split into:

- serving and validating the gold data we already have
- using that data to train chunking/parsing models
- building frontend/editor workflows that let linguists review and complete the remaining treebank

## Repo-by-repo status

### `quranic-corpus-api`

Status: most mature part of the research stack.

What is clearly working:

- Java API still exists with full corpus resources under `src/main/resources/data/`.
- TypeScript/Fastify port exists in `ts-api/`.
- TS API includes parity-style tests for morphology, syntax, search, dictionary, concordance, and health endpoints.
- `npm test` passed locally in `quranic-corpus-api/ts-api` with `27` passing tests.

Why this matters for treebank completion:

- this repo is the stable source of syntax, morphology, irab, and translation data needed by parsers and frontend tools
- the TS API already has parity checks against core morphology/syntax behavior, so it is a credible serving layer for future editor and model workflows

Assessment:

- data serving is ahead of model research
- the API is not the main blocker right now
- if we want a linguist-facing graph completion/editor workflow, this repo is already strong enough to support it

### `quran-svm-parser`

Status: established baseline parser.

What exists:

- converted standalone Python implementation of the original SVM parser
- SVM ensemble training code in `src/svm/train.py`
- oracle, parser, graph, morphology, and lemma services are all present
- test suite includes oracle behavior and ten-fold cross-validation flow

What it means:

- this is still the strongest reference implementation for the parsing task itself
- it gives us a baseline for graph reconstruction and ELAS evaluation
- it is the best comparison point for any transformer parser claims

Limitations:

- it is still a classical feature-engineered parser, not a modern contextual model
- there is no evidence in this workspace that it has been recently extended or productionized beyond the baseline role
- latest commit is from `2023-06-28`

Assessment:

- good baseline
- good for regression comparison
- not the long-term target architecture

### `quran-neural-chunker`

Status: early neural baseline for graph chunking.

What exists:

- BiLSTM chunker in `src/models/bilstm_chunker.py`
- evaluator with precision/recall/F1 at the chunk level
- token-level training TSV in `data/quranic-treebank-0.4-chunks.tsv`
- embedding support via local vectors

Training setup today:

- features include token number, pause mark, irab boundary flag, verse boundary flag, punctuation encoding, and word embeddings
- training loop runs for `50` epochs
- evaluation compares predicted chunk boundaries against gold chunks

Signals of maturity:

- repo structure is small and focused
- only one top-level test exists, and it is effectively an end-to-end train-and-test invocation
- latest commit is from `2023-07-05`

Limitations:

- no checkpoint management
- no lightweight smoke tests
- no stronger experimentation harness beyond the BiLSTM baseline
- no sign yet of transformer or richer contextual chunking work

Assessment:

- useful baseline and training data preprocessor
- probably enough to support experiments
- not yet a polished or actively advancing chunking research program

### `quran-neural-parser`

Status: the most important research repo, and currently the most in flux.

Committed baseline:

- neural parser repo exists with parser/morphology/syntax pipeline
- training entrypoint in `src/model/train.py`
- graph parsing still uses the transition-based parser stack and action decoding flow
- repo latest committed revision is still `2023-07-14`

New local work in progress:

- uncommitted transformer parser module in `src/model/transformer_parser.py`
- checkpoint save/load support in `src/model/checkpoint.py`
- new transformer unit tests:
- `tests/transformer_parser_test.py`
- `tests/checkpoint_test.py`
- offline and dry-run tools:
- `tools/dry_run_transformer_parser.py`
- `tools/load_checkpoint_and_parse.py`
- `tools/bootstrap_offline_cache.py`

What this transformer work already covers conceptually:

- transformer encoder over parser state features
- lemma embeddings merged into the model input
- checkpoint persistence
- dry-run training/evaluation
- offline cache bootstrapping from local `quranic-corpus-api` resources
- loading a checkpoint and parsing a selected verse chunk

Concrete local evidence:

- `.model/transformer_parser_dry_run.pt`
- `.model/transformer_parser_offline.pt`
- `.data/` cache exists locally

What is not yet proven in this workspace:

- I could not rerun even the lightweight checkpoint test because `torch` is missing in the current environment
- the transformer work is still uncommitted, so it is not yet part of the stable repo history
- there is no demonstrated benchmark result in the repo showing the transformer surpassing the SVM baseline

Assessment:

- this is the clearest path toward a modern parser
- the work has moved beyond an idea and into executable tooling/design
- but it is still research infrastructure plus local experimentation, not yet a validated model milestone

### `quranic-corpus` frontend

Status: active delivery work, useful for treebank completion but not itself the parser/chunker research repo.

Relevant to this topic:

- active Next.js App Router frontend migration
- current workbench includes reader, search, and treebank views
- draft upstream PR exists for the broader frontend port

Why it matters:

- even if chunker/parser quality improves, treebank completion still needs strong review UX
- the frontend/editor layer is the likely place where human linguists will validate AI output

Assessment:

- frontend progress is ahead of the AI evaluation story
- this is important for treebank completion because human-in-the-loop review is part of the intended workflow

## Where we actually are on the treebank pipeline

If I compress the current state into one pipeline:

1. Gold morphology and syntax data serving: strong
2. Gold treebank validation and parity checks: strong
3. Frontend modernization for review/search/treebank exploration: active
4. Chunking model: baseline exists, but limited research depth
5. SVM parsing baseline: solid reference
6. Transformer parser: promising local prototype, not yet stabilized or benchmarked
7. AI-assisted completion of the missing treebank: not yet operational end-to-end

So the honest answer is:

- we have enough infrastructure to work seriously on completion
- we do not yet have evidence that the newer neural stack can complete the remaining treebank reliably enough without heavy expert review

## Main blockers

### 1. Model validation is behind implementation ideas

We have code for chunking and parsing, and now local transformer-parser tooling, but not a clear, committed metrics story showing:

- chunker quality on held-out verses
- SVM baseline metrics in a reproducible form
- transformer metrics relative to SVM
- error breakdown by graph type, verse length, or syntactic phenomenon

### 2. Transformer parser work is still local

The most promising new parser work is not committed in `quran-neural-parser`, which means:

- it is easy to lose momentum
- hard for others to review
- hard to compare against the old baseline

### 3. Chunker research looks underdeveloped relative to parser ambitions

Treebank completion depends on chunking first, especially for long verses. Right now the chunker looks like a baseline repo, not an actively pushed research track.

### 4. Environment reproducibility is weak in the Python ML repos

In this workspace:

- `quran-neural-parser` tests did not run because `torch` was missing
- that means the current local state is not one-command reproducible from the workspace as checked

## Recommended next steps

### Immediate

- commit the current transformer-parser work in `quran-neural-parser` on a dedicated branch
- add one fast smoke test that can run without full training
- document one canonical command for:
- offline cache bootstrap
- dry-run training
- checkpoint load + single-graph parse

### Next

- benchmark `quran-svm-parser` and `quran-neural-parser` on the same split
- write down ELAS/F1 results in the repo
- add a compact experiment table to the neural parser README

### Chunker

- add checkpointing and a smoke-test path to `quran-neural-chunker`
- record baseline precision/recall/F1 on a held-out split
- decide whether to keep BiLSTM as the only baseline or start a transformer chunker track too

### Treebank completion workflow

- connect parser outputs to a reviewer-facing workflow in the frontend/editor
- define a human-review loop for proposed graphs, not just raw model inference
- prioritize coverage gaps where treebank data is missing, rather than optimizing only on already-covered regions

## Bottom line

The project is in a credible transition phase:

- API and data foundations are strong
- frontend modernization is moving
- SVM parsing baseline is available
- transformer parser work has started in a meaningful way

But the treebank completion story is still not finished. The missing step is not just “build a model.” It is:

- commit and stabilize the transformer parser work
- benchmark it against the SVM baseline
- strengthen chunking
- wire model output into a linguist review workflow

Until that happens, the project remains research-capable and infrastructure-rich, but not yet a fully operational AI-assisted treebank completion pipeline.
