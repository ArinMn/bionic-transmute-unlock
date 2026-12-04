# Posting

Repo layout and the checklist to run before any push.

## Repo layout

```text
.
├── README.md                          # Title, slogan, Works with, findings, unlock, rules, docs table
├── LICENSE                            # Apache 2.0, Copyright 2026 Arin Menasakanian
├── rules/
│   └── strict-execution-policy.md     # The copy-paste execution policy
├── docs/
│   ├── unlock.md                      # Full unlock procedure, restore, failures
│   ├── findings.md                    # The Transmute implementation and its weaknesses
│   ├── rules.md                       # The policy explained + how to arrange the two prompts
│   ├── example.md                     # What you see after the unlock
│   ├── verified-results.md            # What was actually tested, and what was not
│   ├── troubleshooting.md             # Every common failure and its exact fix
│   ├── fix-history.md                 # How this repo got here
│   └── posting.md                     # This page
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   └── feature_request.md
│   └── dependabot.yml                 # Weekly dependency updates
└── .devcontainer/
    └── devcontainer.json              # Codespaces dev container
```

The old file named "rules Box" was retired — it was a near-duplicate of the README missing the keep-both-prompts section. Its content lives on in `rules/strict-execution-policy.md` and `docs/rules.md`.

## Suggested description

> Unlock Bionic's hidden Transmute button so you can set the Base System Prompt and give your agent real execution rules.

## Suggested topics

`bionic`, `transmute`, `ai-agent`, `system-prompt`, `reverse-engineering`, `windows`

## Pre-push checklist

- [ ] README renders: title, slogan, badges, tables, both Mermaid diagrams, all five screenshots
- [ ] Every fact and number matches the original post — no invented versions, module IDs, or results
- [ ] US spelling throughout
- [ ] Only Bionic 1.2.0 build 2 carries a ✅ — everything else says what it is (untested, open, never completed)
- [ ] The patch script is complete and identical in the README and in `docs/unlock.md`, with the count check, the backup, and the restore
- [ ] All eight docs pages link back to the README and to each other where relevant
- [ ] `rules/strict-execution-policy.md` contains the full policy, verbatim
- [ ] Branch protection is on — all changes go through a pull request
- [ ] The space embedding the README matches byte-for-byte (line count, byte size, MD5)

---

← [Back to the README](../README.md)
