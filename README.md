# symphony-model-profiles

Model profiles for [Symphony](https://github.com/pirty6/symphony-core): how each AI step is
delivered to one model, kept apart from every other model's. A step's instructions are the same
for every model; a profile only shapes how they are sent (how much preamble, short or full
wording, extra notes), how the session ends, and the sampling the model server uses.

Profiles are plain data. No AI rewrites a prompt, and every run records the profile it played
with and the commit of this repo it was read at, so a run replays exactly.

## Use them

```bash
git clone https://github.com/pirty6/symphony-model-profiles
# in symphony-core's .env:
SYMPHONY_PROFILES_DIR=/path/to/symphony-model-profiles
```

A profile here wins over Symphony's built-in one for the same model. A file that does not check
(an unknown field, a value out of range) is left out and named at start.

## Add or update a model

New models come out fast, so profiles are measured, not written by hand:

```bash
# in symphony-core, with the model on SYMPHONY_MODEL_URL (or --copilot for a Copilot model)
npm run tune -- --model Qwen/Qwen3-32B --budget 60
npm run tune -- --apply ~/.symphony/tuning/<name>/<time>   # copies it here
```

The tuner checks the server first (real tool calls, reasoning kept apart, the same answer to the
same request, a prefix-cache needle test, context length), then plays a short calibration task
with known answers under each candidate setting, one setting at a time. A setting is kept only
when it is better on one of Symphony's core pillars and measurably worse on none: correctness,
determinism (the same result round after round, runs that replay), security (edits kept in
scope), good practices, speed, token cost and record size. Review the proposal and its evidence,
then commit both.

## Files

- `profiles/<name>.json`: the profile. Fields:

| Field | What it does |
|---|---|
| `name`, `description` | lowercase name; what it is for |
| `matches`, `local` | a regular expression on the model id; `local`: only for a model on your own server |
| `prompt.system` | `sdk`: the agent SDK's preamble plus the step; `symphony-only`: the step alone |
| `prompt.directive` | `brief`: a step's author-written short directive where it has one |
| `prompt.headerInSystem` | the step's fixed instructions in the system message |
| `prompt.maxChars` | a longer prompt is reported, never cut |
| `prompt.notes` | lines added for this model: `all`, `assessor`, `executor` |
| `session.endOnSubmit`, `session.endAt` | end the session at a valid result (`turn` or `result`) |
| `session.deltaRepair`, `session.tools`, `session.effort` | resend only changed fields; `lean` tools; `none`: the model's own effort |
| `sampling` | `temperature`, `top_p`, `top_k`, `seed`: added by Symphony's model ledger where a request set none |
| `server` | what a healthy server for the model needs, with why (shown, not enforced) |

- `evidence/<name>.json`: how the profile was measured: the server checks, the model card, and
  each candidate's measures.

## What may be published here

This repository is public. Evidence holds only aggregate measures, check results and model
versions: no prompts, no answers, no code from anyone's workspace, no host names or addresses,
no keys. The calibration task is synthetic.
