---
name: tax-domain-knowledge
description: German bookkeeping, tax and filing knowledge with primary sources (Umsatzsteuer, Voranmeldung, Zusammenfassende Meldung, Kleinunternehmer, Jahresabschluss, Bilanz and GuV, Körperschaftsteuer, Gewerbesteuer, GoBD, E-Rechnung, Fristen, ELSTER). Use before answering, deciding, designing or implementing anything that depends on a German tax or accounting rule, deadline, threshold, form field or Kennzahl, and before operating Decuma on a user's behalf.
---

# Tax domain knowledge

Done when every rule you rely on is quoted from a knowledge-base document, with its norm, and nothing comes from memory.

## How to use it

1. Open `${CLAUDE_PLUGIN_ROOT}/kb/index.md` (in the repository: `kb/index.md`). Without the plugin files, read the same documents at https://decuma.de/kb (each page also as Markdown at its address plus `.md`). It lists the areas; each area has its own `index.md` with one line per document that says when to open it.
2. Read the documents that match the task, fully. They are short and written to be acted on: the rule, its norm, and what it means for bookkeeping or a filing.
3. Use the rule exactly as written, with its norm. Check the date in its `## Quellen`; law changes yearly.
4. Where a document names a question as a judgment on the individual case, present the options and their consequences; never decide it for the user.
5. If the knowledge base has no document for the question, say so. Do not answer from memory. Use the `legal-research` skill to research it from primary sources and add the document, or tell the user that it has to be researched.

## What is where

| Area | Path | Covers |
|---|---|---|
| Umsatzsteuer | `kb/umsatzsteuer/` | Voranmeldung with Kennzahlen, Fristen and Dauerfristverlängerung, Soll and Ist, reverse charge, invoice requirements, Kleinunternehmer, Zusammenfassende Meldung, corrections |
| Jahresabschluss | `kb/jahresabschluss/` | Bestandteile and Fristen, Gliederung of Bilanz and GuV, Abschlussbuchungen, a worked example, Körperschaftsteuer and Gewerbesteuer returns |
| Buchhaltung | `kb/accounting/`, `kb/buchfuehrung/` | Kontenrahmen SKR04, E-Rechnung, GoBD, typical Umsatzsteuer cases, fixed assets |
| Recht | `kb/legal/` | Size classes, several Betriebe of one person, Organschaft, loss carry-forward, the limits of doing one's own tax matters |
| Abläufe | `kb/playbooks/`, `kb/fristen/` | E-Bilanz, Offenlegung, portal set-up, the yearly calendar |

## Rules

- General information on the law as cited; not a substitute for professional judgment on an individual case.
- Never invent a Kennzahl, a form line, a rate or a deadline.
- Money is decimal; rounding follows the form.
- This skill supplies the rules only. How to operate Decuma (commands, API-Schlüssel, capture, bank, Voranmeldung): the skill `operate-decuma`, which routes to the workflow skills.
