# think32-au.github.io - Think32 publishing shelf

Public GitHub Pages repo owned by think32-au. Only `public/` goes live (via `.github/workflows/pages.yml`) at https://think32-au.github.io/. Page locks use the /encryption-setup skill (StatiCrypt, Think32 look).

## Lock or open
- Always lock (save in `public-encrypted/`, never straight into `public/`): client reports, audits, dashboards, proposals and pricing, strategy, anything with a client's spend, leads or results.
- Can stay open: Think32's own marketing pages, training material, harmless test pages.
- Never on any page, locked or not: patient details.
- No client work here until the custom domain is set up.

## Sharing
- Send the link and the password separately, never in the same message.
- Passwords come from the person's own Terminal (`python3 scripts/encrypt/encrypt_public.py --show --reveal`), never in a Claude chat.

## Before every publish
1. Load the key: `set -a; source "$HOME/Documents/Claude Code/.env"; set +a` (ENCRYPT_SECRET lives there; the master key never goes in this folder or anywhere in Google Drive).
2. Lock: `python3 scripts/encrypt/encrypt_public.py --skip-unchanged` (lefthook is not installed, so commits don't lock automatically).
3. Check the new page in `public/` holds `staticryptEncryptedMsgUniqueVariableName` and none of its source text.
4. Commit and push. `public-encrypted/` is gitignored and must never be committed.
5. Open the live link in a private window before sharing it.
