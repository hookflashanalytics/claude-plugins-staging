# Hookflash claude-plugins-staging

The **testing channel** for Hookflash's Claude skills. A skill lands here first, gets used on
real work by a nominated tester, and only then graduates to the certified library in
[`hookflashanalytics/claude-plugins`](https://github.com/hookflashanalytics/claude-plugins).

> **Don't install this unless AI Ops asked you to.** Skills here are not certified. They may
> change under you, produce wrong output, or disappear. The certified library is
> `hookflash-skills` from the `hookflash` marketplace — that's the one everyone runs.

## Install (nominated testers)

You need **both** plugins. Keep `hookflash-skills` installed and add this alongside it:

```
/plugin marketplace add hookflashanalytics/claude-plugins-staging
```

then install **hookflash-skills-staging**. In Cowork: Customize → Plugins → add the
marketplace, then install the plugin.

**Do not uninstall or disable `hookflash-skills` while testing.** This plugin has no MCP
config of its own — see below.

## Why there is no `.mcp.json` here

The certified plugin bundles `.mcp.json` wiring the Tether MCP. Plugin MCP servers are
registered per plugin (`plugin:hookflash-skills:tether`), so a second `.mcp.json` here would
create a *second* Tether server: a second OAuth grant for every tester and every Tether tool
registered twice, which blows the tool budget in ADR-0002.

So this plugin ships skills only and borrows the Tether connection from `hookflash-skills`.
MCP tools are available session-wide regardless of which plugin contributed them, so staging
skills reach Tether normally — as long as the certified plugin is installed.

## Why skill names never overlap with live

Skills are namespaced by plugin. A skill of the same name in both marketplaces shows up twice
(`hookflash-skills:x` and `hookflash-skills-staging:x`) with near-identical descriptions, which
makes `/x` ambiguous and degrades triggering. **The two repos therefore hold disjoint skill
sets:** promoting a skill means adding it to `claude-plugins` and removing it here, in that
order, never leaving it in both.

## Layout

```
.claude-plugin/marketplace.json                catalog (marketplace name: hookflash-staging)
plugins/
  hookflash-skills-staging/
    .claude-plugin/plugin.json
    skills/<skill-name>/SKILL.md               one folder per skill under test
                                               (no .mcp.json — deliberate, see above)
```

## Versioning and history

Same two rules as the certified repo, for the same reasons:

- **Every release bumps `version` in both** `.claude-plugin/marketplace.json` (the per-plugin
  entry) and `plugins/hookflash-skills-staging/.claude-plugin/plugin.json`, in lockstep. The
  marketplace sync only fires on a merged PR whose manifest version changed; a content-only
  merge deploys nowhere.
- ⚠ **Never rewrite history** — no force-push, no rebase of pushed commits. It permanently
  breaks auto-update for every installed client and for Anthropic's marketplace mirror; the
  only recovery is per-user re-registration. Fix mistakes in forward commits.

Staging moves faster than live, so version bumps here are cheap and frequent. Direct commits to
`main` are acceptable here (unlike the certified repo) as long as the version is bumped.

## This repo is public

Required so testers can add the marketplace with zero credentials (ADR-0007). **Never commit
secrets, client names, client GA4/property IDs, or client data — not even as sample data.** A
skill being "just in testing" is not a reason to relax that; it is world-readable the moment
it is pushed.

## Promoting a skill to certified

1. Tester used it on real work and there is a real output to point at (ADR-0003 proof-of-work).
2. PR to `claude-plugins` adding the skill, with that proof in the description, version bumped.
3. On merge: PR here removing the skill folder, version bumped.
4. Notion Skill catalog row flips to *Live*.

Full procedure: `docs/runbooks/skill-release.md` in the AI Ops folder.
