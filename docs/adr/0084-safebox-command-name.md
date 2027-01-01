---
title: "ADR-0084: Name the command `safebox`"
description: "Teach Safebox (`safebox`) as the command's name and keep `acq` as an alias"
status: proposed
tier: 2
date: 2027-01-01
last_updated: "2027-01-01"
decision_makers: ["pending maintainer review"]
category: architecture
nist_controls: ["CM-3"]
impact_level: low
ato_relevance: no
related_files: ["../../README.md", "../howto/acq.md", "0065-acq-coexistence-mechanism.md"]
---

# ADR-0084: Name the command `safebox`

## Context and Problem Statement

`acq` stands for "agentic coding quickstart". People can't guess that, can't
guess what the command does from it, and at GSA it reads as "acquisition". The
README tells readers they do not need to be a developer, and this is the first
word they type.

## Decision Drivers

- It should say what this project adds: the README's reasons for it are isolation,
  secret protection, reproducibility and an audit trail.
- It should stay true if the model provider changes; provider kits other than USAi
  are supported.
- It should be plain words, with no abbreviation.

## Considered Options

1. **USAi Code** (`usai`).
2. **Safebox** (`safebox`).
3. Keep `acq`.

## Decision Outcome

Option 2. The project's own definition is a wrapper that stands up an agent sandbox. This
name says that in words anyone knows.

- `safebox` is a second link to the same `acq` file. The program sees which name was
  typed and uses it in its own help. Nothing else about it changes.
- `acq` keeps working. Nobody has to reinstall or edit a script.
- Files, `ACQ_*` variables, `~/.config/acq`, stored secrets, kit names and the
  Python package keep their names. Renaming those would put existing sandboxes and
  credentials at risk and teach users nothing.

## Consequences

- Good: the name states the security promise and does not depend on USAi's name or its
  owner's agreement.
- Bad: two names exist. Most messages still begin with `acq:`, and most of the
  documentation still says `acq`; both can move over time.
- Bad: it says nothing about coding or building things, which is what people come
  for, and unrelated packages named `safebox` exist on npm, PyPI and crates.io.
- Homebrew installs get `safebox` only when the tap's formula links it too.
- An installer that finds an unrelated `safebox` leaves it alone and says to use `acq`.
