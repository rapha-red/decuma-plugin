---
name: legal-research
description: Research a German tax, accounting or filing question against primary sources and record the finding in kb/. Use for any new legal fact, Kennzahl, Frist, threshold, form field, ELSTER or BMF rule, or "what does the law say".
---

# Legal research

Done when the finding is a kb document (Open Knowledge Format, frontmatter `type`, `title`, `description`, `tags`, `status`) whose every norm, number, date, Kennzahl and threshold comes from a page fetched in this session, `python3 scripts/check_okf.py kb` reports 0 errors and the document holds no real-world data.

## Steps

1. **Frame the question** in one sentence and list the sub-questions; check `kb/` first and extend an existing document rather than starting a parallel one.
2. **Fetch primary sources**: gesetze-im-internet.de (statutes), bundesfinanzministerium.de (UStAE, AEAO, BMF-Schreiben, Vordruckmuster, Umrechnungskurse), elster.de (forms, help), bundesfinanzhof.de, bzst.de. When the BMF site answers HTTP 503 to the fetch tool, download with `curl` and read the text; note that in the source line. Secondary sources (IHK, publishers) only as supplement, marked as such.
3. **Quote, do not paraphrase from memory**: short verbatim quotes for each rule in `## Rechtsgrundlagen`. Anything not confirmed by a fetched page stays out of the document; anything that needs judgment on an individual case is named as such, with the options.
4. **Write the document**: `# Title`, `## Ergebnis` (decision rules), `## Rechtsgrundlagen`, `## Anwendung` (generic, with synthetic examples only), `## Quellen` (title, URL, "abgerufen am <date>"). Update the directory `index.md` and `kb/log.md`.
5. **Spot-check the riskiest claim** yourself against the source a second time (a Kennzahl, a deadline, a threshold) before you report.

Content is generic: no real company, person, amount or filing. Examples use obviously synthetic data (Muster GmbH, round amounts).
