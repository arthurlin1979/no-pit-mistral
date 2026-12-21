# v1 discipline template (checked: 2026-12-22)

Credit first to the opponent that revealed the problem: with the native template, the hard suite scored 71/100 and 15 questions died by turn-limit — the model kept calling tools and never wrapped up. The fix was not a new format; it was saying the rules clearly.

## Design evolution

Our first instinct was to port the Qwen-style strict template wholesale. After reading Nano's native template (3.8 KB), we dropped that idea: it has its own shell — `[SYSTEM_PROMPT]`, `[MODEL_SETTINGS]`, `[THINK]`, `[TOOL_CALLS]` — and both the model and engine parsers are bound to it. Replacing the shell means speaking a language the model never trained on.

What survived is small: when a request carries tools, inject six discipline rules into the system prompt (one tool per turn; copy arguments verbatim; only listed tools/parameters; emit tool calls only in native format; ask instead of guessing; answer and stop when results suffice). If no system message exists, the template synthesizes one; plain-text chats without tools are untouched. Only template text changes — weights are never modified.

## Measured numbers (honest ones)

- Subset first (20 questions that all failed natively): 16/20 flipped, including all 15 turn-limit cases; subset completion was only 4,017 tokens — the model really did stop early.
- Hard suite, full run: 71 → **89/100** (ability 57→74, code 9→10); per-question diff: 18 flips, 0 regressions.
- Easy suite: 100 → 99/105 (one-question regression, within jitter; tool questions there were already nearly all passing).
- Retest-merged best: hard 90/100, easy 101/105. But R4T-04 and R3T-02 flip-flopped between subset, full, and retest runs — call it ±2 questions of temperature jitter.
- Of the remaining 11 hard failures, 6 are plain wrong answers. A template cannot fix those, and we will not pretend otherwise.

## Apply / roll back

- Apply: write `chat_template.jinja` into the model's `chat_template` key in `tokenizer_config.json` (and keep the `.jinja` file in sync); back up the original first (see QUICKSTART step 4).
- Roll back: restore the `.bak-YYYYMMDD-orig` backup and reload the model. Weights are untouched either way.

## Known limitations

- Fixes tool wrap-up and argument-copying failures only; knowledge, reasoning, and vision errors are out of scope.
- Rules inject only on tool-carrying requests; plain chat matches the native template byte-for-byte in behavior.
- The Basalt path has not yet been A/B-tested with this template (pending); apply it there by appending the same text inside the native shell, never by replacing the shell.

Raw results: `../results/` (native and templated runs kept side by side). Byte-level diff vs native: `v1_vs_native.diff`.
