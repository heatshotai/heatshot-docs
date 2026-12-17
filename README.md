# Heatshot developer docs & agent skill

The source of the Heatshot developer documentation at https://heatshot.ai/docs (quickstarts, concepts, API reference,
and MCP guide) and the public Heatshot `design-loop` agent skill (`.agents/skills/design-loop/`).

This repository is published from Heatshot's own sources, and every publish replaces its contents: a change made here
does not last. To report a mistake in the docs, write to support@heatshot.ai.

## Install the `design-loop` skill

Universal (`agentskills.io`, add `-g` for user-global install):

```bash
npx skills add heatshotai/heatshot-docs --skill design-loop
```

Claude Code plugin (bundles both the `design-loop` skill and the Heatshot MCP server):

```bash
claude plugin marketplace add heatshotai/heatshot-docs
claude plugin install heatshot@heatshot-docs
```

## Preview docs locally

```bash
npx mint dev
```

## Licences

The documentation's text and images are copyright Heatshot. The Geist Mono font inlined in `fonts.css` is licensed
under the SIL Open Font License 1.1 (`LICENSE-GeistMono.txt`).
