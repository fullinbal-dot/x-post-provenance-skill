# X Post Provenance

**An open-source Agent Skill for developers who want to find the source behind a viral technical post.**

Developer feeds are full of repository recommendations, AI breakthroughs, product demos and promising business ideas. Instead of following every interesting post's author and filling your feed with unrelated content, use this skill to find the actual builders, researchers and sources worth following. It works backward from an X link to find earlier sources, primary technical evidence, and public evidence about how the post was created and why it may have been published.

It distinguishes original authorship, earlier similar posts, technical accuracy, documented business interests and inferred motivation. It does not try to detect AI-generated text from style alone.

[中文说明](README.zh-CN.md) · [Skill](skills/x-post-provenance/SKILL.md) · [Evaluation cases](evals/cases.md)

## Use

Give your agent an X status link and ask:

> Trace this post back to the earliest accessible source. Who actually created the project or research? Is the claim supported? Is there public evidence of content automation, reuse or promotion? Recommend the people or focused sources worth following, with links and reasons. Label any inference.

Typical result: prioritized people or sources worth following (or a focused resource worth bookmarking), origin, propagation, public evidence of incentives, and technical value. If X is inaccessible, it can use public search or the text you provide and say what wasn't available.

## Install / adapt

The portable skill folder is `skills/x-post-provenance/`, including both references. It uses the Agent Skills `SKILL.md` format and relies on the host agent's existing read-only search capabilities.

- **Codex:** copy the skill directory into a supported skills directory, such as `~/.agents/skills/` where supported, or the installation's configured skills path. Invoke `$x-post-provenance` or ask to trace an X post.
- **Dot:** when the environment supports loading custom skills, use the same folder; otherwise provide the Skill and relevant reference files as task context.
- **Grok Bot and Muse:** use the folder if the host exposes a compatible skill importer, or provide `SKILL.md` and references as persistent instructions. Use native X/web lookup if available; never assume access.

This release contains instructions, no executable scraper, no dependencies, no mandatory API keys, and no platform-specific plugins. Native importer availability and end-to-end behavior vary; the named platforms are intended targets, not a claim that their installations have been tested.

## Philosophy

The first post you found is usually not the whole story. Find the real project, separate evidence from inference, and use the answer to decide what deserves your attention. No unsupported accusations or numerical trust scores.

MIT license. Contributions that improve source retrieval and reproducible evaluations are welcome.
