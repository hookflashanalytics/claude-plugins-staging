# claude-plugins-staging — ARCHIVED, do not use

This repo existed for a few hours on 2026-07-30 and was never installed by anyone.

The staging channel now lives as a **second plugin inside the main repo**, not a separate
marketplace:

👉 **[hookflashanalytics/claude-plugins](https://github.com/hookflashanalytics/claude-plugins)** —
marketplace `hookflash`, plugin **`hookflash-skills-staging`**.

Testers install that plugin alongside `hookflash-skills`. There is no second marketplace to
register.

Why the change: with both plugins in one repo, promoting a skill is a single `git mv` in a single
PR, so a skill can never be in both channels at once. The two-repo version depended on two PRs
landing together, with nothing enforcing it. See ADR-0009 in the AI Ops folder.

**The skill files here are a stale snapshot.** Do not read or copy them — go to the main repo.
