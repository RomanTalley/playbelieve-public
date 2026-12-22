# Firewall and provenance

This repository is the standalone home for original PLAYBELIEVE work. It starts with a clean history. Nothing is copied in bulk from any other project.

## Whitelist rule

Only original public material may enter this repository:

- Original code, writing, art, music, characters, factions, maps, and game data created for PLAYBELIEVE
- Licensed assets with a recorded license that permits the intended commercial use
- A specifically nominated, proven breakthrough reimplemented here under the transfer rule below

## Never bring across

- Private-edition names, rosters, figure data, card text, or supplied art
- Licensed franchise names, characters, artwork, logos, miniature photos, or rulebook/card text
- User uploads or device-local photos
- Secrets, passwords, keystores, signing material, tokens, or private keys
- Commit history, branches, or bulk file trees from another repository

When in doubt, keep it out and ask Roman.

## Transfer rule (either direction)

No automatic sync. No cross-repository merges.

A transfer starts with a nomination: a concrete fix, measured improvement, or capability with a reproducible example. Only the reusable portion is reimplemented on a receiving-project topic branch, with its own pull request, changelog entry, tests, default-off behavior where it changes gameplay or presentation, and independent review. Provenance is recorded in the pull request: what inspired it, what was reimplemented, and confirmation that no private or licensed material came with it.

## Review gates

- Check the diff and built output for private or licensed material before calling work ready.
- Visual work needs Roman's sign-off before merge.
- Releases, publishing, hosting, and spend need Roman's explicit go-ahead.
- State what was tested and say clearly when nothing was tested on a real device.
