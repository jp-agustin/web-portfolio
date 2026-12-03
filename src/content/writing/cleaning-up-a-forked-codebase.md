---
title: Cleaning up a forked codebase made CI faster and AI less confused
summary: A frontend forked from a legacy repo carried code nobody used. Removing it reduced CI time by about 20% and cut down how often the AI copied old patterns. Moving to pnpm made every dependency explicit.
pillar: Engineering
type: article
date: 2026-12-03
---

Earlier this year I led a frontend team working in a codebase forked from a legacy repo. The fork brought everything with it, including pages and code nobody needed anymore. Old patterns and new ones sat side by side.

It worked, but it cost us in two places: build times, and the AI tools the team used every day.

## What the legacy code was costing

**CI time.** Every pipeline run installed, built, and checked code we no longer needed.

**AI context.** This one was less obvious. The team leaned on [AI-assisted development](/writing/ai-dev-then-vs-now), and when the AI looked through the codebase for how something was done, it found both the legacy pattern and the new one. It often mixed them, or copied the old one. A few examples:

- **Data fetching.** The legacy code had its own data-fetching wrapper. The AI would reach for it in new pages, next to code using the new one.
- **State.** New code keeps shared state, like filter values, in Jotai atoms. The AI would sometimes store it the legacy way instead.
- **UI components.** There were old and new versions of the same dialogs, buttons, and other basics. The AI used whichever it found first, so new screens ended up with old components.

Every legacy file was one more wrong example for it to follow.

## The cleanup

We did the cleanup alongside feature work, not instead of it, and made sure features didn't suffer for it.

Because the codebase came from a fork, there was a lot to remove, so we used <a href="https://github.com/webpro-nl/knip" target="_blank" rel="noopener noreferrer">Knip</a>, which finds unused files, exports, and dependencies.

Knip starts from your entry files, follows every import, and builds a graph of what's reachable. Anything outside the graph is unused: a file nothing imports, an export nothing uses, a dependency in `package.json` that no file references. It has plugins for common tools like Vite, Storybook, ESLint, and test runners, which add their config and entry files automatically, so you only configure what it can't detect. A basic `knip.json` looks like this:

```json
{
  "entry": ["src/main.tsx"],
  "project": ["src/**/*.{ts,tsx}"],
  "ignore": ["src/**/*.generated.ts"]
}
```

`entry` is where the graph starts, `project` is the set of files to check, and `ignore` covers files you know are used in ways Knip can't follow. That last part matters. Knip follows the imports it can read, so anything loaded another way shows up as unused, like a file picked by a path built at runtime, or a package only a CI script calls. We checked each finding before deleting anything.

The graph is also why our first step was taking the legacy pages out of the routes. While a route pointed to them, everything they used looked reachable. Once they were unrouted, Knip flagged the pages and everything only they used.

We removed things in passes, because each removal uncovers more. Deleting an unused file can leave the files it imported unused too. We started with files, then exports, then dependencies, and re-ran Knip, the type check, and the tests after each pass. Before releasing, we ran regression testing to make sure nothing had broken.

Some of what we removed:

- **Dead components** that nothing rendered
- **Unused dependencies** that nothing imported
- **Duplicate libraries** doing the same job

A tool can't tell that two libraries overlap, so finding duplicates took a manual review. Date libraries were one example: the legacy code used moment, while the new code used date-fns. moment's remaining uses were in the legacy pages, so it went with them. We kept date-fns because it's a set of plain functions that work on the native `Date`, so the bundle only includes the functions you import. moment is one large object that can't be trimmed that way, and it has been in maintenance mode for years.

CI build times dropped by about 20%. The AI problem mostly went away with the code behind it. With far fewer old versions left to copy, its suggestions stuck to the new patterns.

We didn't add Knip to CI. The codebase was still changing a lot, so we kept it out of the pipeline on purpose and added it as a `package.json` script instead. Anyone on the team can run it when we decide it's time for another pass. Once the codebase settles, the next step is running it automatically, on a schedule or as a CI check.

## Moving to pnpm

After the cleanup, we moved from npm to pnpm. With fewer packages left, there were fewer to check for hidden dependencies. Build times dropped by about another 18%, but speed wasn't the main reason. The real reason was strictness: pnpm won't let code use a package it hasn't declared.

npm installs packages into a flat `node_modules`. Your dependencies' own dependencies are hoisted to the top level, next to the ones you declared. Node finds a package by walking up the folders until it finds a matching name, so code can import a package it never declared, as long as something else depends on it. That works until the other package drops it or changes its version, and then the build breaks for a reason nobody can see in `package.json`.

pnpm keeps every package in `node_modules/.pnpm` and puts only your declared dependencies at the top level, as symlinks:

```text
# npm: flat
node_modules/
├── react          ← declared
├── some-ui-lib    ← declared
└── lodash         ← some-ui-lib's dependency, but importable by anyone

# pnpm: only what you declared is at the top
node_modules/
├── react       -> .pnpm/react@18.3.1/node_modules/react
├── some-ui-lib -> .pnpm/some-ui-lib@2.0.0/node_modules/some-ui-lib
└── .pnpm/      ← everything else, lodash included
```

An undeclared import has nothing to find, so it fails straight away with `Cannot find module`. The migration surfaced several of these hidden dependencies, and we declared each one explicitly. pnpm has a setting that brings back the flat layout, but turning it on would undo the point.

What the project depends on is now written down, not inherited by accident. The npm registry has seen a run of supply-chain attacks lately, with popular packages hijacked to ship malicious code. A complete, explicit dependency list is easier to audit and easier to act on when an advisory lands.

pnpm also doesn't run dependencies' install scripts unless you approve them, which closes one of the common ways those attacks run code on your machine. `pnpm approve-builds` lists the packages that want to run scripts, and the ones you approve go into an allowlist in the repo, where a new entry shows up in code review:

```yaml
# pnpm-workspace.yaml
onlyBuiltDependencies:
  - esbuild
```

In CI, installs should use `--frozen-lockfile`. It installs exactly what the lockfile says and fails if it doesn't match `package.json`, so nothing new gets pulled in during a build. pnpm turns it on by default when it detects CI, so the main thing is to make sure nothing in the pipeline turns it off.

## What I'd do differently

**Set a minimum release age.** pnpm can hold back newly published versions for a set time before installing them. Hijacked releases are usually caught within hours, so even a day's delay would avoid most of them. It's off by default, and I'd turn it on from the start:

```yaml
# pnpm-workspace.yaml
minimumReleaseAge: 1440 # minutes, so one day
```

If a security fix can't wait a day, `minimumReleaseAgeExclude` lets specific packages through.

## Takeaways

- **Legacy code costs more than build time.** AI tools search the repo for examples to follow, including code nobody needs.
- **Clean up before you migrate.** Less to move means a smaller, safer migration.
- **Explicit dependencies are a security feature,** not just tidiness.
