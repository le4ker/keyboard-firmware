---
name: qmk-main-develop-impact
description:
  Assess whether merging QMK develop into the user's main branch would affect
  the Lily58 minimal-code firmware, including its two hardware variants and
  relied-on behavior.
---

# QMK Main to Develop Impact

Use this skill when the user asks what would happen to their keyboard firmware
or keymap if QMK `develop` were merged into `main`.

## Baseline and candidate

- Treat local `main` as the firmware currently running on the user's keyboard
  and local `develop` as the incoming branch, unless the user specifies other
  refs.
- Do not fetch, pull, update refs, or perform the merge unless explicitly asked.
  State the exact refs and commit IDs inspected.
- Inspect worktree status first. Keep existing user changes intact and
  distinguish them from branch differences.
- Examine both the endpoint diff (`main..develop`) and the merge base
  (`git merge-base main develop`). The endpoint diff describes current branch
  divergence; the merge-base-to-develop diff describes incoming changes. Explain
  the scope when useful.
- Check whether a merge would conflict using a read-only merge-tree operation
  supported by the installed Git. Do not resolve or write a merge as part of
  impact analysis. Report conflicts that touch relevant files separately from
  unrelated conflicts.

## Impact analysis

1. Read the current `CLAUDE.md` and the current keymap and keyboard
   configuration; do not rely on this skill's context if files have changed.
2. The primary keymap is `keyboards/lily58/keymaps/minimal-code`, targeting
   `lily58/rev1` (ATmega32U4) and `lily58/lite_rev3` (RP2040). Include both
   variants and shared Lily58 configuration.
3. Inspect incoming changes to the keymap, its keyboard and variant definitions,
   build rules, shared QMK core, drivers, platforms, and libraries that could
   affect enabled features or runtime behavior. Trace configuration and
   compile-time conditions to establish whether a change applies to this keymap
   and hardware.
4. Pay particular attention to minimal firmware size and scan overhead, OLED
   drawing and timeout behavior, split transport/master selection, matrix
   scanning and debounce, USB polling, and disabled tap-hold, one-shot, macro,
   and other features documented in `CLAUDE.md`.
5. Separate direct changes from indirect shared-code effects. Describe concrete
   build, flash, behavior, or resource impacts, and identify which hardware
   variant is affected.
6. If no relevant change is found, say that no impact is expected based on the
   inspected diff. Do not claim a build or hardware test passed unless one was
   explicitly requested and performed.
7. Mention unrelated branch changes only when they affect mergeability or help
   explain scope. Cite repository paths and concise line or diff references.

## User context

The user's `main` branch is the firmware baseline. Their keymap is deliberately
named `minimal-code`, and its design goal is maximum scan rate and minimal
firmware size. It targets the two Lily58 variants above. Right half is master
(`MASTER_RIGHT`). Use the current `CLAUDE.md` as the source of truth for layer
behavior, build flags, OLED settings, and metrics.

## Response shape

Summarize:

- Refs and commits compared, and whether relevant merge conflicts exist.
- Direct changes to the keymap/keyboard/variants.
- Relevant shared changes and why they do or do not apply.
- Expected impact per variant, including build/flash risks and runtime behavior.
- A clear overall conclusion: affected, no expected impact, or uncertain with
  the missing evidence stated.
