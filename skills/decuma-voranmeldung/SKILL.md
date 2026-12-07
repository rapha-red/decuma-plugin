---
name: decuma-voranmeldung
description: Prepare an Umsatzsteuer-Voranmeldung in Decuma up to the Freigabe through the CLI, MCP or REST API - pick the period, check readiness, open Vorgänge, unresolved Bankumsätze and the Frist, read the Meldungsstand, drill into each Kennzahl down to its Buchungen and Belege, flag deviations and judgment topics, hand the Freigabe to the person and stop; after the person's Freigabe, give the input sheet for Mein ELSTER and record the Transferticket, record a Voranmeldung filed elsewhere ("extern abgegeben"), or prepare a Berichtigung. Use when asked about a Voranmeldung, UStVA, Zahllast, Umsatzsteuer of a month or quarter, a Frist, the Eingabeblatt, a Transferticket or a Berichtigung in Decuma.
---

# Prepare the Umsatzsteuer-Voranmeldung

Done when the person has, for the period: the Meldung in state `entwurf` with nothing blocking but their own check (`freigabe_fehlt.code` is `geprueft`, or `vorgaenge_bestaetigen` with the open Vorgänge listed), the Kennzahlen with their values and where each comes from, the list of what you flagged, the Frist, and the link to the Freigabe screen. You stop there. After the person's Freigabe: the input sheet handed over, and the Transferticket recorded once the person reports it.

Read `operate-decuma` first. Command reference: `../operate-decuma/references/befehle.md`. Every rule you explain (what a Kennzahl holds, the Frist, Soll and Ist, Berichtigung): `tax-domain-knowledge`, in particular `kb/umsatzsteuer/ustva-2026-kennzahlen.md`, `voranmeldungszeitraum-und-fristen.md`, `soll-und-istversteuerung.md`, `berichtigte-voranmeldung-und-153-ao.md`. Quote the document and its norm.

## The limit

**The Freigabe is the person's.** Never call `filing.release`, in any form (CLI, MCP, REST), whether or not it would be refused; never ask for a code of the second factor, never use the person's session. You never transmit and never log in to Mein ELSTER: the person types the values there and sends them.

## Preconditions

- An API-Schlüssel with `ledger_write`; with `filing` too if you shall record the Transferticket or a Meldung filed elsewhere (steps 7 and 8).
- `decuma mandant.readiness --output json` for `umsatzsteuer_voranmeldung`: `abzugeben: true` and `bereit: true`. `abzugeben: false` with `grund` (a Mandant without Betrieb, a Kleinunternehmer): tell the person the reason. For a Kleinunternehmer this holds only for periods without an event that makes a Voranmeldung due anyway: tax owed as recipient under § 13b Abs. 5 UStG (for example a service from a supplier abroad invoiced without tax), a taxable intra-Community acquisition, the last buyer in a triangular transaction (§ 18 Abs. 4a UStG; table in `kb/umsatzsteuer/kleinunternehmer-19-ustg.md`, "Erklärungspflichten des Kleinunternehmers"). If the person has such a Beleg, or a Beleg you cannot rule out as one, hand it to the person with that document; once it is booked Decuma offers the Meldung of that period (`abzugeben: true`, `grund` says why), and steps 1 to 4 apply to it. `fehlend` lists missing master data: get the values from the person (`decuma-setup`, step 7).
- The Belege and statements of the period are captured and reconciled (`decuma-belege`, `decuma-bank`).

## 1. The period

```sh
decuma filing.list --output json
# zeilen: [{meldung: "ustva-2026-06", bezeichnung, zustand, version, betrag, frist: {abgabe_bis, zahlung_bis, lage}, aktion: {code, text}}], naechster_schritt
```

A Meldung is named `ustva-<jahr>-<mm>` (month) or `ustva-<jahr>-Q<n>` (quarter), as the master data of the period say. Take the period the person names; otherwise the oldest row whose `zustand` is `entwurf` or `berichtigung_noetig`, and confirm it with the person. `lage` of `frist` `abgelaufen` or `heute`: say so first, with its `folge`.

## 2. Open work of the period

Start with the list of open questions (the query question.groups, `operate-decuma`): open Rückfragen of the books (how the books start, a tax payment made before the Mandant began) count as open Vorgänge of the Meldung. Answer each one with the Command its row names from what the person has told you; ask only for what is missing.

```sh
decuma filing.get --meldung ustva-2026-06 --output json > meldung.json
```

Read in `meldung.json`:

- `offene_vorgaenge: [{vorgang_id, zustand, zeile, belegdatum, wirkung}]`: Vorgänge of the period not booked. Clear them with `decuma-belege` where you can; the rest go to the person with their estimated effect (`wirkung.zahllast`).
- Unresolved Bankumsätze of the period: `decuma bank_transaction.list --filter '{"state":["offen","rueckfrage"]}' --von 2026-06-01 --bis 2026-06-30 --per-page 500 --output json`, every page until `gesamt` (`operate-decuma`). Clear them with `decuma-bank`. An unresolved incoming payment can be taxable revenue of the period under either Besteuerungsart: under Istversteuerung on receipt; under Sollversteuerung too when it is an Anzahlung (paid before the Leistung, § 13 Abs. 1 Nr. 1 Buchst. a Satz 4 UStG) or an Überzahlung (the excess belongs to the period in which it is paid, Abschnitt 17.1 Abs. 2 Satz 4 UStAE), both in `kb/umsatzsteuer/soll-und-istversteuerung.md`. Never call the Meldung complete while one is open; list each for the person with that reason.
- `organkreis`: `offen` blocks the Freigabe. The answer ("Gehört das Unternehmen zu einem Organkreis?") is the person's; it is a legal judgment for the person or their tax adviser. The person enters it in the app; an instance may refuse a program here (`needs_human`), which is not an error: hand the question over with the reason. Where the command is open to the key, record only the person's own answer.

After every change read the Meldung again: it is computed on every read.

## 3. Read and check the Meldungsstand

From `meldung.json`:

| Field | What to do with it |
|---|---|
| `zustand`, `version`, `berichtigte_anmeldung` | `entwurf`: to prepare. `freigegeben`: released, go to step 6. `uebermittelt`: done; `naechster_schritt` says amount and day to pay. `berichtigung_noetig`: step 9. `entfaellt`: Organkreis "ja", no Freigabe here |
| `ergebnis` | Kennzahl 83, the amount due (negative: a refund) |
| `kennzahlen[]` | each line: `kennzahl`, `zeile`, `bezeichnung` (official wording), `gemeldet` (after the form's rounding), `exakt`, `buchungen[]` (the drill-down), `hinweis` |
| `pruefungen[]` | a check with `ok: false` blocks the Freigabe; `text` says why |
| `hinweise[]` | report each one (`code`, `text`); `ohne_buchungen`: no Buchung in the period, the Meldung with zeros is still due |
| `freigabe_fehlt` | the one thing still blocking; see the table below |
| `frist` | `abgabe_bis`, `zahlung_bis`, `lage`, `feiertagspruefung` |
| `stand`, `stand_hash` | what the person will release; you need nothing of it |

Drill down for every Kennzahl with a value: each `buchungen[]` entry names the Buchung (`nummer`, `datum`, `text`, `konto`, `steuerschluessel`, `betrag`, `beleg_ids`). Open the unusual ones with `decuma buchung.get --buchung-id <id> --output json` and `decuma beleg.get --beleg-id <id> --output json`. Flag for the person:

- a Kennzahl the Mandant has not had before or does not expect (reverse charge, intra-EU, tax-free turnover), with its Buchungen;
- a Buchung whose `meldedatum` or Belegdatum lies outside the period, a large single amount, a Storno or Korrektur in the period;
- every `hinweis`, every failed `pruefung`, every open Vorgang and Bankumsatz;
- every judgment topic the knowledge base marks in the documents you used (state the options, decide nothing);
- a difference to the previous period that the person did not mention (`filing.get` of that period) when it is large.

Worked example (synthetic Muster GmbH, June 2026, Soll, monthly): `kennzahlen` holds Kennzahl 81 (Zeile 13, turnover at 19 %, Bemessungsgrundlage `1500` in full euros) with one Buchung, the tax of Zeile 13 (`285.00`, no Kennzahl of its own), the sums of Zeilen 37, 45 and 48, and Kennzahl 83 = `285.00`; `pruefungen` all `ok`, `hinweise` and `offene_vorgaenge` empty, `freigabe_fehlt.code` `geprueft`, `abgabe_bis` of `frist` `2026-07-10`. You report: "Juni 2026: 285,00 EUR Vorauszahlung aus 1.500 EUR Umsatz zu 19 % (Buchung Nr. <n>, Beleg <nummer>), keine Vorsteuer, nichts offen, Frist 10.07.2026."

| `freigabe_fehlt.code` | Who acts |
|---|---|
| `organkreis_beantworten`, `organkreis_ja` | the person (step 2) |
| `steuernummer_fehlt` | the person gives the Steuernummer; you record it (`master_data.set`) |
| `pruefung_fehlgeschlagen` | read the failed `pruefungen[].text`; clear the Buchungen behind it or hand over |
| `bereits_uebermittelt` | nothing to release; a Berichtigung only when values changed (step 9) |
| `vorgaenge_bestaetigen` | the person decides at the Freigabe whether to release without the listed open Vorgänge |
| `geprueft` | the person's own check box at the Freigabe: the Meldung is ready |

## 4. Hand over and stop

Tell the person, in this order: the period and its Frist (`abgabe_bis`, `zahlung_bis`, `lage`); Kennzahl 83 and every Kennzahl with its value and the number of Buchungen behind it; what you flagged; what is still open and its effect; and:

> The Voranmeldung is ready for your Freigabe: `<DECUMA_URL>/#/steuern/ustva-2026-06/freigabe`. Releasing it is yours; Decuma will ask for the code of your second factor there. I do not release or transmit.

Then stop and wait. Never release it yourself or ask for the code, not even when the person asks you to: the Freigabe is theirs.

## 5. Verify the Freigabe (after the person released)

```sh
decuma filing.get --meldung ustva-2026-06 --output json   # zustand "freigegeben", freigabe {freigabe_id, version, hash, zustand: "gueltig"}
```

`zustand` `verfallen` in `freigabe` means a value changed after the Freigabe: the Meldung is an Entwurf again; tell the person, go back to step 3.

## 6. The input sheet for Mein ELSTER

```sh
decuma filing.input_sheet --meldung ustva-2026-06 --output json
# {steuernummer, zeitraum: {bezeichnung}, berichtigte_anmeldung, veraltet, zeilen: [{zeile, kennzahl, bezeichnung, wert, eingeben}]}
```

Give the person every row with `eingeben: true` as "Zeile, Kennzahl, Wert" exactly as `wert` reads (full euros for a Bemessungsgrundlage, two decimals with a comma otherwise). Rows with `eingeben: false` are control values: the portal computes them, they are not typed. `veraltet: true`: the Freigabe lapsed; the sheet must not be used. The app shows the same sheet at `#/steuern/<meldung>/freigabe`.

## 7. Record the Transferticket (key with `filing`)

When the person says it was sent in Mein ELSTER and gives the Transferticket:

```sh
decuma filing.transmit --meldung ustva-2026-06 --weg von_hand --rationale "Übermittlung von Hand in Mein ELSTER begonnen" --output json
decuma filing.mark_as_transmitted --meldung ustva-2026-06 --transferticket "<the ticket the person read out>" \
  --rationale "Transferticket laut Mein ELSTER" --output json
# {uebermittlung_id, zustand: "angenommen", transferticket, uebermittelt_am}
```

`filing.transmit` sends nothing anywhere: it starts the record of a transmission by hand and returns the input sheet. Verify: `filing.get` shows `zustand: "uebermittelt"` and the version in `versionen` with the ticket; the period is festgeschrieben, and later Buchungen in it raise `period_already_filed`. Report `naechster_schritt` (amount and day to pay, or the refund).

## 8. A Voranmeldung filed elsewhere (key with `filing`)

When the Voranmeldung was filed outside Decuma (by an adviser, directly in the portal), record it with the values of the person's transmission protocol, never from the computed Meldung:

```sh
decuma form_definition.get --meldungsart umsatzsteuer_voranmeldung --date 2026-06-01 --output json   # valid Kennzahlen
curl -fsS -X POST "$DECUMA_URL/v1/dateien" -H "Authorization: Bearer $DECUMA_API_KEY" -H "Content-Type: application/pdf" --data-binary @protokoll.pdf
decuma filing.record_external --meldung ustva-2026-06 --transmitted-on 2026-07-08 --transferticket "<ticket>" \
  --werte '{"81":"1500","66":"118.75","83":"166.25"}' --log "<hash of the protocol>" \
  --rationale "Extern abgegeben laut Übertragungsprotokoll" --output json
```

`werte` keys are Kennzahlen of the form year; euro fields without cents, tax fields with cents, minus for negative. Warning `external_differs` names the Kennzahlen that differ from what the Journal computes: report each to the person (Belege missing in Decuma, or a mistake in the filing). Verify: `filing.get` shows `zustand: "uebermittelt"` (or `berichtigung_noetig` with `abweichungen`).

## 9. Berichtigung

`zustand: "berichtigung_noetig"`: the Journal now gives other values than the version transmitted (`abweichungen: [{kennzahl, uebermittelt, berechnet}]`). Find the Buchungen that changed it (drill-down, `period_already_filed` warnings), tell the person what changed and that `naechster_schritt` says how urgent it is (`kb/umsatzsteuer/berichtigte-voranmeldung-und-153-ao.md`), then steps 3 to 7 again for the new version (`berichtigte_anmeldung: true`, Kennzahl 10).

## Refusals

| Refusal | Do |
|---|---|
| `needs_human` on any Command | a person's step: stop, tell the person what to do and where (`next_step`) |
| `validation` on a Meldung name | the period is of the other kind (month or quarter), `befreit`, or has no form yet: `detail` says which; use `filing.list` |
| `conflict` "erst freigeben" on `filing.input_sheet` or `filing.transmit` | there is no valid Freigabe: back to step 4 |
| `conflict` "erneut freigeben, neues Eingabeblatt verwenden" | values changed after the Freigabe: the person releases again; the old sheet is void |
| `conflict` "Eingabeblatt öffnen" on `als_uebermittelt_vermerken` | run `filing.transmit` first |
| `conflict` "Berichtigung prüfen und freigeben" | this version is transmitted already: step 9 |
| `validation` on `extern_erfassen` | unknown Kennzahl, wrong format (cents on a euro field) or a date after today: fix from the protocol |
| `not_allowed` | the key lacks `filing`, or a Mandant with Betriebe of two persons: tell the person |

## Never

- Never release, never transmit, never type into Mein ELSTER or any portal, never ask for or use the person's credentials or codes.
- Never run `filing.transmit` with any way other than `--weg von_hand`, and never before the person has released; it records a transmission by hand and sends nothing, whatever its generated description says.
- Never record a Transferticket or external values the person did not give you, and never record a transmission that did not happen.
- Never change Buchungen to make a Meldung "fit"; never answer the Organkreis question or a judgment topic for the person.
- Never call a Meldung complete while open Vorgänge, unresolved Bankumsätze or failed checks of the period exist without listing them.
