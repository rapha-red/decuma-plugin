<p align="center">
  <a href="https://decuma.de/kb">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/wordmark-white.svg">
      <img src="assets/wordmark.svg" alt="Decuma" height="44">
    </picture>
  </a>
</p>

<h3 align="center">Bookkeeping and tax with primary sources. Knowledge and skills for agents.</h3>

<p align="center">
  <a href="https://decuma.de/kb">Knowledge Base</a> ·
  <a href="https://decuma.de/en">Website</a> ·
  <a href="README.md">Deutsch</a>
</p>

The Claude Code plugin that lets an agent handle German bookkeeping and tax properly: a knowledge base in which every rule carries its norm and its source with retrieval date, and skills that operate Decuma. The same documents can be read at [decuma.de/kb](https://decuma.de/kb).

## What's inside

| Path | Holds |
|---|---|
| `kb/` | Knowledge base on Umsatzsteuer, bookkeeping, Jahresabschluss, Einkommensteuer, payroll, Fristen and administration, in the Open Knowledge Format, in German |
| `skills/tax-domain-knowledge` | Look a rule up before the agent relies on it; nothing from memory |
| `skills/legal-research` | Settle a new question against primary sources and record it as a document in `kb/` |
| `skills/operate-decuma` | Operate Decuma over the CLI, MCP or REST API, with `decuma-setup`, `decuma-belege`, `decuma-bank`, `decuma-voranmeldung` and `decuma-tagesbericht` |
| `scripts/check_okf.py` | Checks `kb/` against the Open Knowledge Format |

## Install

```sh
claude plugin marketplace add rapha-red/decuma-plugin
claude plugin install decuma@decuma-marketplace
```

The knowledge skills work without Decuma: `tax-domain-knowledge` and `legal-research` need only `kb/`. For the other skills, self-host [OpenDecuma](https://github.com/rapha-red/open-decuma) or use [decuma.de](https://decuma.de/en).

## Licence

Skills and scripts: [Apache-2.0](LICENSE). Knowledge base (`kb/`): [CC BY-SA 4.0](kb/LICENSE), as on decuma.de/kb. General information on the law as cited, not tax advice for an individual case.
