# karpathy-minimalism

A Claude Code plugin — **`karpathy-guidelines`** — a behavioral conductor for
agentic coding grounded in [Andrej Karpathy's](https://x.com/karpathy) observations
on LLM coding plus Anthropic's agent best-practices. Portable and conformant with the
open [Agent Skills](https://agentskills.io) specification.

It shapes *how* Claude plans, generates, and verifies code rather than dumping
guidance: the **Plan -> Generate -> Verify** loop with two always-on guardrails
(minimalism, surgical) and an autonomy governor, as seven tagged pillars with
one-line tests.

## What's inside

| Component | Name | Purpose |
|---|---|---|
| Skill | `karpathy-guidelines` | The conductor — 7 pillars (think / context / simplest / surgical / verify / fast-verify / autonomy), an input-quality clarify behavior, and delegation seams to `ponytail` and `thinking-tools` |

## How it composes

The skill stays a lean conductor and **delegates the sharp sub-jobs**:

- **minimalism → `ponytail`** (a sharp narrow lens) for the Simplest-Thing pillar; a lite self-check when ponytail isn't present.
- **problem-framing → `thinking-tools`** when the user brings a problem to frame rather than a task to build; lite framing when it isn't present.

Keeping minimalism and framing where they belong — instead of bloating one skill — is
itself the point.

The "when to ask" rule in Pillar 7 is shared verbatim with the
[`lastmile`](https://github.com/pkloehn1/lastmile) plugin, and CI checks that the two copies match on every push and weekly. A change to the shared text lands by giving the branches in both repositories the same name.

## Install

```text
/plugin marketplace add pkloehn1/karpathy-minimalism
/plugin install karpathy-guidelines
```

Or test locally:

```bash
claude --plugin-dir /path/to/karpathy-minimalism
```

## Attribution

The four-principle core (Think Before Coding, Simplicity First, Surgical Changes,
Goal-Driven Execution) derives from the MIT-licensed
[andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) by
forrestchang / multica-ai, itself distilling
[Andrej Karpathy's observations](https://x.com/karpathy/status/2015883857489522876)
on LLM coding pitfalls. This plugin extends that to a seven-pillar conductor drawing
on Karpathy's broader corpus (Software 3.0, the autonomy slider, the
generation–verification loop, context engineering) and Anthropic's agent
best-practices. See [`NOTICE`](NOTICE).

## Versioning

[SemVer](https://semver.org) via the `version` field in `.claude-plugin/plugin.json`;
see [`CHANGELOG.md`](CHANGELOG.md).

## License

[MIT](LICENSE).
