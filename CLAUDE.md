# CLAUDE.md — surfn-horst-purple

## Project overview

Standalone repo for the **Surfn-Horst-Purple** folder-icon theme — the places-only folder set extracted
from Mint-Y, re-based onto the Surfn fallback. Part of the Horst collection.

## Current state

Ships one theme: `usr/share/icons/Surfn-Horst-Purple/` — folders only. Packaged as `surfn-horst-purple-icons-git`
(recipe in `~/KIRO-PKG-BUILD-ICONS/surfn-horst-purple/`), `depends=('surfn-icons-git')`.

## Patterns & decisions

- Folders only; everything else inherits Surfn. `icon-theme.cache` gitignored
  (rebuilt by the pacman hook on install). Theme/repo casing follows the family convention.
