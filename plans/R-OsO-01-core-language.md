# R-OsO-01 consolidation plan

Plan only. This pull request does not move code, does not archive the repo, and does not tick the checklist row. Bino still has to approve the plan. The row's acceptance line is "Plan follows the polyglot rules; Bino approves."

## What the row asks

Point this repo at Oso-Aether and consolidate. The eco map's one-line plan is "Consolidate." The row records the mix as TSX 33%, TypeScript 22%, Rust 14%, Python 12%.

A byte count of this checkout on 2026-12-08 is close to that: TSX 29%, TypeScript 21%, Rust 13%, Python 11%. Move contracts are another 10%, which the row's short line does not mention.

## What this repo is today

One commit on `main`: `416b51bd8a` (2026-04-24), "Initial scaffold." The GitHub repo record says last push 2026-07-16. Not archived. Not a fork.

The README describes a three-command pet language:

```
birth "ember"
think "I want to learn about constellations"
act "web_search" "night sky patterns 2026"
```

`core/parser/src/primitives.rs` allows only those three. `core/parser` and `core/interpreter` are a Rust workspace (`Cargo.toml`). `translator/` is a Python bridge from natural language to those commands. `contracts/` is Move (Sui pet, registry, memory). `frontend/` is a Next.js app. `engine/` is TypeScript for 86-DNA, ASCII, and growth. `docs/ARCHITECTURE.md` still routes natural language through the Python translator, then into the Rust interpreter, then the frontend.

## Where the living copy already is

`Oso-Aether` (https://github.com/cryptonomicsed-byte/Oso-Aether) is the matching successor. Checked 2026-12-08: not archived, last push 2026-09-28. Same three commands. Its README says the Python translator is gone, and the active path is the Rust parser and interpreter compiled to WebAssembly, with the frontend calling that bridge. Top-level folders match this scaffold (`contracts`, `core`, `docs`, `engine`, `examples`, `frontend`, `scripts`) and it also links `The-Aether`.

That is a code match. It is not a guess from the folder name.

## Fields on the eco map that do not agree

Read from `data/eco.json` on ECC main `453ee7b8`:

| Field | Value on OsO |
| --- | --- |
| core_target | Points to Oso-Aether |
| plan | Consolidate |
| power | No migration |
| merged_into | Swibe |
| canonical | true |
| archived | false |
| language | TypeScript |

This plan does not treat Swibe as the language successor. Swibe is a different language. The three-command pet language continues in Oso-Aether.

`merged_into: Swibe` stays an open map conflict. Do not "fix" it by folding this repo into Swibe. Do not edit the eco map in this pull request. Bino decides that field.

## Recommended consolidation, after Bino says yes

1. Freeze OsO. No new features on this scaffold.
2. Living work on `birth` / `think` / `act` happens in Oso-Aether.
3. Do not copy `translator/` forward. Oso-Aether already dropped the Python bridge. Python here is a tool bridge, and the polyglot rule for that layer is that it must not implement gates, signers, settlement, or chain access.
4. Do not copy the Move contracts forward in this row. Chain identity and memory receipts are a later decision, not part of naming the successor.
5. The TypeScript frontend and `engine/` are the human and presentation layer. They must not become the place that decides `think` and `act`. Oso-Aether already puts that decision in Rust.
6. When Bino agrees, the eco map should stop calling OsO canonical and should point readers at Oso-Aether. That edit belongs in the map, not in this repo.

## What this pull request does not do

It adds this document and nothing else. No code move, no archive, no checklist tick, no change to `merged_into`.
