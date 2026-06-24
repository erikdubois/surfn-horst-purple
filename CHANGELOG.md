# Changelog

## 2026.06.24 — initial Horst colour repo

### What Changed

Initial standalone repo. The **Surfn-Horst-Purple** folder icons are the places-only set extracted from
the Mint-Y source and re-based onto **Surfn**. Packaged as `surfn-horst-purple-icons-git`,
depending on `surfn-icons-git`.

### Technical Details

- `places/` folder icons extracted per colour; `index.theme` written for Surfn Horst-Purple.
- Shared folder-name alias symlinks added in every size dir (desktop, downloads, gnome-fs-*, etc.).
- `icon-theme.cache` not shipped — rebuilt by the pacman gtk-update-icon-cache hook on install.

### Files Modified

- Initial scaffold + usr/share/icons/Surfn-Horst-Purple/
