# no-pit-mistral: Mistral 5 Nano measured locally — templates, scores, pitfalls

Checked: 2026-12-24 | [中文版](README.md)

One-line positioning: can Mistral 5 Nano (NemoChonk 95B-A7B) serve as a local workhorse? This package collects our Mac oMLX measurements — double test suites, a discipline-template A/B, speed probes, and Basalt route research — as reproducible documentation.

![Cover: a cockatoo wearing a tiny Santa hat](assets/cover.jpg)

Independence note: this project is not affiliated with Mistral AI, NVIDIA, or the Basalt project. Model weights are not included in this package (see Licensing). Some content was researched and edited with AI assistance; we do not claim every method was invented by us.

## Why this project exists

To be honest, Mistral 5 Nano is an awkward model: its official-chart intelligence score beats Qwen3.8-Flash-Next (AA Index 35.6 vs 28.2) and users praise its coding, yet our first local run scored only 71/100 on the hard suite — not because it is dumb, but because it kept calling tools and never wrapped up. It turned out we did not need a new template shell: six discipline rules inside the native format lifted the hard suite to 89/100. This package records what actually works and what is an illusion — chart scores, per-hardware speeds, template surgery, and uncensored Basalt packs — each with its evidence boundary.

## Read from here

- [QUICKSTART.md](QUICKSTART.md): minimal Mac oMLX load, settings, and test steps.
- [v1/RELEASE.md](v1/RELEASE.md): the v1 discipline template — rationale, method, A/B numbers (English notes in RELEASE.en.md).
- [catalogue/speed.md](catalogue/speed.md): speed tables (probes + runner runs, with cache caveats).
- [PITFALLS.md](PITFALLS.md): the easiest misjudgments, quick reference (MS-001 onward).
- [TROUBLESHOOTING.md](TROUBLESHOOTING.md): symptom-first lookup.
- [BLOCKS.md](BLOCKS.md): what we changed, and what we deliberately did not include.
- [catalogue/INDEX.md](catalogue/INDEX.md): record index by number.
- [SOURCES.md](SOURCES.md): source classes and evidence strength.
- [NOTICE](NOTICE): upstream layers and change list.

## Minimal operation

1. Download weights (not in this package): for Mac oMLX use `dsif2012/NemoChonk-Nano-95B-A7B-Uncensored-oQ4e-mtp` (58.47 GB); Basalt packs are listed in SOURCES (test pending at time of writing).
2. Apply settings: `max_context_window=524288`, MTP depth 3, SpecPrefill off (see QUICKSTART).
3. Apply the template: replace the model template source with `v1/chat_template.jinja` (for oMLX: the `chat_template` key in `tokenizer_config.json`, keep the `.jinja` file in sync). Back up the original first.
4. Run tests with the sibling [no-pit-llm-test-100](https://github.com/arthurlin1979/no-pit-llm-test-100) runner (v0.1 easy / v1.3 hard suites).

## Core table: measured scores (2026-12-21 night, Mac M3 Ultra, oMLX)

| Suite | Native template | + discipline template v1 | + template, merged best (retest) |
|---|---:|---:|---:|
| Easy v0.1 (105 questions) | 100 | 99 | 101 |
| Hard v1.3 (100 questions) | 71 | **89** | 90 |

Hard-suite ability 57/84 → 74/84, code 9/11 → 10/11; per-question diff: 18 flips, 0 regressions (single-run). Speed: cold prefill ≈850 tok/s, decode median ≈57 tok/s — slower than Qwen on the same Mac (prefill ≈1,330 tok/s).

Basalt route (5096, RTX 5090, samurai-hps uncensored pack, measured 2026-12-22): native template easy 100 / hard 70; with the same discipline rules injected via an **engine renderer patch** (pack template sections are ignored for mistral5 — see PITFALLS MS-011), hard suite **86/100** (17 flips, 1 regression), speeds unchanged (62K prefill ≈5.1 s, decode ≈240 tok/s). See `catalogue/speed.md` and the OB report `2026-12-22-nano-basalt-100test.md`.

Retest (2026-12-24, same discipline template, oMLX 0.8.8): hard suite **87/100** (ability 72/84, code 10/11, speed 5/5) vs 89 on 2026-12-22 — within single-run jitter, no measurable intelligence gain. Probes got faster (prefill 1,563 tok/s @15K, 1,964 @62K; streaming decode 96.5 tok/s), while full-suite wall time was 771 s (see `catalogue/speed.md`; probe and suite scopes differ). Note: the first suite run scored code 0/11 because the grading Docker image was missing locally; after pulling it, the code subset reran 10/11 (see PITFALLS MS-012).

Reference (same suites, see no-pit-llm-test-100): Qwen DQ8+v9 easy 104 / hard 94 (merged best), Muse Ember easy 102 / hard 71.

## Known limitations

- The Mac oMLX path is new; its prefill is slower than Qwen on the same machine. Do not transfer M5 Ultra or Basalt numbers to an M3 Ultra.
- The template injects rules only when tools are present; plain-text behavior matches the native template. Knowledge/reasoning failures cannot be fixed by a template.
- Single-run pass@1 carries temperature jitter (±2 questions). Merged best is optimistic; treat single-run scores as the capability baseline.
- Basalt-pack measurements are out of scope here (download in progress at time of writing); Basalt figures in this package come from the official pack README (external source).

## Limits of this package

- Source layers help choose a verification method; they do not imply every entry is an upstream defect.
- Not every live flow was re-run; historical scores are not current guarantees.
- Classify new problems before adding sources; do not reuse a past root cause just because error codes look similar.

## Licensing

Documentation and template code in this package are MIT (see [LICENSE](LICENSE)). Model weights are not included: Mistral 5 Nano weights fall under the Mistral 5 Ecosystem Open-Weight License (a modified MIT; separate agreement required above certain revenue), and uncensored Basalt packs are third-party re-packagings of ablated weights. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) and [SOURCES.md](SOURCES.md) for boundaries.

## Scope and maintenance

- This package records only our local Mistral 5 Nano measurements and template work; engines (Basalt/oMLX) and weight releases are out of scope.
- Historical numbers are records from their time and conditions; keep timestamps attached when citing them.
- Siblings: [no-pit-qwen38](https://github.com/arthurlin1979/no-pit-qwen38) (Qwen template engineering), [no-pit-llm-test-100](https://github.com/arthurlin1979/no-pit-llm-test-100) (suites and scoring).

Last updated: 2026-12-24
