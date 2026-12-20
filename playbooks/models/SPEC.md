---
created_at: 2026-12-19T19:09:30Z
updated_at: 2026-12-20T22:18:38Z
---

# The models — p6k's AI model catalog

## What it generates

`models/<entry id>.json`: one entry of p6k's `s_ai_model_catalog` per vendor model. The table, its columns and
what each means are p6k's (`plagentics/system/playbooks/system/spec/tables/s_ai_model_catalog/SPEC.md` in the p6k
repository); this SPEC says which entries there are and holds them to their rules.

Every p6k instance fetches this repository's `main` at each start and once a day, into
`work/catalog/ai-models/`, and serves its entries to every workspace on it (p6k's
`playbooks/server/spec/services/storage/ai-model-catalog/SPEC.md`). p6k carries a copy of these files, its
built-in copy, for an instance that has not fetched yet.

## Rules every entry keeps

- **Its file is named for its `s_id`**, and its `s_id` never changes: a workspace's picks name it. The ids are the
  ones p6k's code used before the catalog (`gpt-6.2-sol`, `claude-sonnet-4-6`, `claude-code-opus`, …), so a row
  stored before the catalog is matched to its entry by them.
- **A `label`, a `model_id` and a `provider_type`** always.
- **Every column is written**, the four `supports_*` and `is_active` included, so a reader never takes a default
  for a fact.
- **One `recommended: true` per `provider_type`**, never a realtime model: the model a newly saved provider of
  that type is given.
- **A retired entry is kept**, `is_active: false`, with `replaced_by` naming an entry of the same
  `provider_type`. An entry is retired when its vendor stops serving it, or when p6k moves every workspace off it
  while the vendor still does. A chain of replacements ends at an active entry and never loops.
- **An instance checks these rules it can check before taking a commit**: a file that is not one entry, or names
  another id; an entry without a label, model ID or provider type; a `replaced_by` that names no entry, another
  provider type, or loops; two active recommended entries for one provider type. A commit that breaks any is
  refused by every instance, which keeps the catalog it had and logs why. So a mistake pushed here stops the
  catalog moving, never breaks a workspace.
- **Prices are USD per million tokens**, written as the amount (`"3.00"`), with `pricing_configured: true`. Zeros
  with it set mean free: local inference, and a subscription.

## The entries

| Entry                | Provider type | Model ID             | Recommended | Active | Effort | Input | Cached input | Cache write | Output |
| -------------------- | ------------- | -------------------- | ----------- | ------ | ------ | ----- | ------------ | ----------- | ------ |
| `claude-sonnet-5-5`  | anthropic     | `claude-sonnet-5-5`  | yes         | yes    | -      | 2.00  | 0.10         | 2.50        | 10.00  |
| `claude-opus-5-5`    | anthropic     | `claude-opus-5-5`    | no          | yes    | -      | 4.00  | 0.20         | 5.00        | 20.00  |
| `claude-haiku-5-5`   | anthropic     | `claude-haiku-5-5`   | no          | yes    | -      | 0.10  | 0.01         | 0.125       | 0.50   |
| `claude-fable-5-2`   | anthropic     | `claude-fable-5-2`   | no          | yes    | -      | 8.00  | 0.20         | 10.00       | 40.00  |
| `claude-sonnet-4-6`  | anthropic     | `claude-sonnet-4-6`  | no          | no     | -      | 3.00  | 0.30         | 3.75        | 15.00  |
| `gpt-6.2-sol`        | openai        | `gpt-6.2-sol`        | yes         | yes    | low    | 2.00  | 0.10         | 2.50        | 10.00  |
| `gpt-realtime`       | openai        | `gpt-realtime`       | no          | yes    | -      | 4.00  | 0.40         | 5.00        | 16.00  |
| `ollama-default`     | ollama        | `llama3`             | yes         | yes    | -      | 0     | 0            | 0           | 0      |
| `claude-code-sonnet` | claude_code   | `sonnet`             | yes         | yes    | -      | 0     | 0            | 0           | 0      |
| `claude-code-opus`   | claude_code   | `opus`               | no          | yes    | -      | 0     | 0            | 0           | 0      |

- **`gpt-6.2-sol`** runs at effort `low`: unset, OpenAI's default reasons longer before every call, which makes
  an agent's many turns slow. Its rates are the **short-context band**, up to 272K input tokens; above it OpenAI
  bills the whole request at 2× input and cache and 1.5× output, which one card cannot say (p6k's catalog SPEC
  § The long-context band). The cache write is the 30-minute retention rate. Read 2026-12-11 from OpenAI's pricing
  and model pages.
- **The Claude 5.5 and Fable 5.2 entries** are Anthropic's published rates, read 2026-12-20 from its pricing and
  models pages. The cache write is the 5-minute rate (1.25× input). Cache reads are 0.05× input on Sonnet and Opus
  5.5, 0.025× on Fable 5.2 and 0.1× on Haiku 5.5. All four hold 1M tokens. **`claude-sonnet-5-5`** is the
  recommended Anthropic entry: current, and cheaper than Sonnet 4.6.
- **`claude-haiku-5-5`**'s rates are the **short-prompt band**, up to 100K input tokens; above it Anthropic bills
  the whole request at 5× every rate ($0.50 / $2.50), which one card cannot say (p6k's catalog SPEC § The
  long-context band).
- **`claude-sonnet-4-6`**: Anthropic's published $3.00 / $15.00; cache read at 0.1× input and cache write at 1.25×
  (5-minute TTL), derived from the input rate. Checked 2026-08-01. Its context window is 1M, re-read 2026-12-20.
  **Retired by p6k, replaced by `claude-sonnet-5-5`**, though Anthropic still serves it: every workspace's pick of
  it is moved to a pick of Sonnet 5.5, which is current and a third cheaper. Decided 2026-12-20.
- **`gpt-realtime`**'s are the published text rates; realtime audio is billed per minute, which no column holds.
  It supports none of the chat features: its tools run inside a realtime session. Its voice is `cedar`.
- **`ollama-default`** supports no tools: whether a local model handles them depends on the model, and a pick can
  say otherwise only by being a model row of its own.
- **The Claude Code entries** use the CLI's aliases, not pinned versions, so they follow the current model of each
  tier.
