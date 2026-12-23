# MomentBackup support

The public support home for MomentBackup on GitHub: `README.md`, `SECURITY.md`, issue
templates in `.github/`, and Discussions. Part of the MomentBackup org;
`MomentBackup/MomentBackup` is the desktop repo.

`AGENTS.md` is the only instructions file; Claude Code, Gemini and Codex all read it. Do not add a
`CLAUDE.md`: Claude Code would then skip the `AGENTS.md` files.

## MomentBackup-wide rules

Michael's standing decisions. The full text is in the desktop repo's `AGENTS.md`
(`~/Development/MomentBackup/AGENTS.md`).

- **Tests and CI: useful, fast, cheap (2026-11-16).** Tests, CI jobs, proof documents, and
  screenshots are allowed when they earn their place. A test fails when the code breaks in a way
  a user would notice, runs fast, and runs locally or on the homelab first. A CI job runs only
  where it needs GitHub, with a timeout, cancelled when a newer push replaces it, and artifacts
  kept 3 days or less; nothing paid runs on every push, and turning Actions on here is Michael's
  call. Run your own change before it ships; for payments, license keys, signatures, or restores
  that is required, plus one check after the deploy that changes nothing. Full rule: desktop
  `AGENTS.md`.
- **Release workflow (updated 2026-11-11, 2026-12-20).**
  GitHub Actions is disabled in this repository. Desktop releases (2.0, 3.0) run from
  `MomentBackup/MomentBackup`'s manual Release workflow when Michael gives the go-ahead.
  The Hub image is published by hand from the hub repo (`hub-image.yml`, Michael, 2026-12-22).
- **One banned word.** Never write "h‑o‑u‑s‑e‑h‑o‑l‑d" in pages, templates, docs, commit messages, or
  mockups. Say **your computers**, **this hub**, or **the owner**, and do not swap in a synonym
  (2026-08-09).
- **AI slop ban (2026-10-26).** MetaTana's slop ban applies here in full: no hype, filler,
  structure tells, internal words, essays, or visual slop. The full list is "AI slop ban" in
  the desktop `AGENTS.md`.
- Secrets never appear in the repo, chat, commits, logs, or CLI arguments.
- Notes live in the desktop repo. `TODO.md` holds open jobs only: delete a line when its job is
  done. A deploy, a release or a check by hand gets one short file in `log/`, naming the deployment
  and its rollback target. Everything else goes in the commit message. `PROGRESS.md` is history: do
  not add to it.

## Support rules

- This repo is public. It holds no product code and no private customer reports.
- Keep the private path first: the support page on momentbackup.com. Public GitHub reports are
  for technical users whose details are all safe to share.
- Security problems go to private vulnerability reporting, never to a public issue or
  Discussion.
- Links to momentbackup.com help and support pages must point at pages that exist.

## Branch hygiene

Delete branches whose work has already landed, and check by content, not by commit count:

```sh
git fetch -q origin
git diff --quiet origin/main origin/<branch> && echo "identical to main, safe to delete"
```

Archive the tip first (`git update-ref refs/archive/<branch> <sha>`). A branch carrying unique
work is landed or explicitly superseded, never silently dropped.
