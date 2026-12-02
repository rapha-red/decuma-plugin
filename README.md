<p align="center">
  <a href="https://decuma.de/kb">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/wordmark-white.svg">
      <img src="assets/wordmark.svg" alt="Decuma" height="44">
    </picture>
  </a>
</p>

<h3 align="center">Buchhaltung und Steuern mit Primärquellen. Wissen und Skills für Agents.</h3>

<p align="center">
  <a href="https://decuma.de/kb">Knowledge Base</a> ·
  <a href="https://decuma.de">Website</a> ·
  <a href="README.en.md">English</a>
</p>

Das Plugin für Claude Code, mit dem ein Agent deutsche Buchhaltung und Steuern sauber erledigt: eine Wissensbasis, in der jede Regel ihre Norm und ihre Quelle mit Abrufdatum trägt, und Skills, die Decuma bedienen. Dieselben Dokumente stehen lesbar unter [decuma.de/kb](https://decuma.de/kb).

## Was drin ist

| Pfad | Inhalt |
|---|---|
| `kb/` | Wissensbasis zu Umsatzsteuer, Buchführung, Jahresabschluss, Einkommensteuer, Lohn, Fristen und Verwaltung, im Open Knowledge Format, auf Deutsch |
| `skills/tax-domain-knowledge` | Regel nachschlagen, bevor der Agent sich darauf verlässt; nichts aus dem Gedächtnis |
| `skills/legal-research` | Eine neue Frage an Primärquellen klären und als Dokument in `kb/` festhalten |
| `skills/operate-decuma` | Decuma über CLI, MCP oder REST API bedienen, mit `decuma-setup`, `decuma-belege`, `decuma-bank`, `decuma-voranmeldung` und `decuma-tagesbericht` |
| `scripts/check_okf.py` | Prüft `kb/` gegen das Open Knowledge Format |

## Installation

```sh
claude plugin marketplace add rapha-red/decuma-plugin
claude plugin install decuma@decuma-marketplace
```

Die Skills arbeiten auch ohne Decuma: `tax-domain-knowledge` und `legal-research` brauchen nur `kb/`. Für die übrigen Skills: [OpenDecuma](https://github.com/rapha-red/open-decuma) selbst betreiben oder [decuma.de](https://decuma.de) nutzen.

## Lizenz

Skills und Skripte: [Apache-2.0](LICENSE). Wissensbasis (`kb/`): [CC BY-SA 4.0](kb/LICENSE), wie auf decuma.de/kb. Allgemeine Informationen zum zitierten Recht, keine Steuerberatung im Einzelfall.
