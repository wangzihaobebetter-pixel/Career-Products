# Privacy hold — Outreach Sequences module

**Status: local-only. Not committed, not deployed to GitHub Pages.**

## What is being held back

Three files, all listed in the repo `.gitignore`:

- `src/seed6.ts` — 11 outreach targets × 3 email drafts
- `src/views/Sequences.tsx` — the view that renders them
- `verify-sequences.mjs` — its test

They run fine locally. Everything in this document is about publishing them, not
about using them.

## Why they are held

This repository is public. The unpublished seed referenced 11 people and six email addresses. Two were general company inboxes. The other four were guesses about specific people, and one used a misspelled domain. Those guesses were never verified.

Keep contact details out of published examples, including documentation and compiled files. For testing, use fictional identities and reserved example domains. Earlier revisions of this note may still contain the original strings.

## What this costs

Nothing local. `./run.sh` builds the full app including Outreach Sequences, and
the module's 12 checks pass. The only effect is that the GitHub Pages copy has 15
nav items instead of 16.

## How to publish it later, if that is wanted

Two options, in order of preference:

1. **Verify the addresses first.** Confirm each one on the company site or
   LinkedIn, drop the ones that cannot be confirmed, then remove the `.gitignore`
   entries. Verified-and-published business contacts are ordinary information.
2. **Publish redacted.** Strip the `address` field to `''` and set every
   `addressConfidence` to `'channel_only'` before building for Pages. The drafts,
   the cadence, and the coaching notes are the valuable part; the addresses are
   not what makes this module useful.

Do **not** simply delete the `.gitignore` lines. `dist/` is committed so Pages can
serve the app, which means a rebuilt bundle embeds the addresses too — both the
source and the build output have to be handled.

_Written 2026-08-09._

_Contact examples redacted 2026-12-17._
