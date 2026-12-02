---
type: Recherche
title: Umsatzsteuer-Identifikationsnummer prüfen, Aufbau, Bestätigungsverfahren und VIES
description: Aufbau der Umsatzsteuer-Identifikationsnummer je EU-Mitgliedstaat nach dem Merkblatt des BZSt und der Tabelle der Europäischen Kommission, einfache und qualifizierte Bestätigung nach § 18e UStG (wer anfragen darf, Online-Formular, REST-Schnittstelle des BZSt mit Adresse, Feldern, Statuscodes und Betriebszeiten), VIES der Kommission (SOAP und REST, Rückgabe, rechtliches Gewicht), Bedeutung des Ergebnisses für die steuerfreie innergemeinschaftliche Lieferung (§ 6a UStG, § 17d UStDV) und für sonstige Leistungen mit Steuerschuld des Empfängers, Nachweis und Aufbewahrung, Regeln für die Software; öffnen, bevor eine USt-IdNr. erfasst, geprüft oder eine Rechnung an einen Unternehmer in einem anderen Mitgliedstaat gestellt wird.
tags: [umsatzsteuer, ust-idnr, bestaetigungsverfahren, vies, innergemeinschaftliche-lieferung, reverse-charge, geschaeftspartner, 2026]
status: stable
---

# Umsatzsteuer-Identifikationsnummer prüfen, Aufbau, Bestätigungsverfahren und VIES

## Ergebnis
- Die Umsatzsteuer-Identifikationsnummer (USt-IdNr.) besteht aus einem Länderkennzeichen mit zwei Buchstaben und je nach Mitgliedstaat zwei bis zwölf weiteren Stellen. Den Aufbau je Mitgliedstaat nennen das Merkblatt des BZSt und die Tabelle der Europäischen Kommission (unten). Die deutsche USt-IdNr. ist „DE“ und neun Ziffern.
- Prüfziffern: Die Kommission schreibt, sie könne „über diese Algorithmen keine Auskunft geben“; das Merkblatt des BZSt nennt nur Länge und Zeichenarten.
- Die Gültigkeit einer USt-IdNr. eines anderen Mitgliedstaats bestätigt das BZSt auf Anfrage (§ 18e Nr. 1 UStG). Anfragen darf jeder Inhaber einer deutschen USt-IdNr. (Abschnitt 18e.1 Abs. 1 UStAE). Die einfache Anfrage prüft nur die Gültigkeit, die qualifizierte zusätzlich Name, Ort, Postleitzahl und Straße (Abschnitt 18e.1 Abs. 3 und 4 UStAE).
- Wege: Online-Formular für Einzelabfragen und REST-Schnittstelle (`POST https://api.evatr.vies.bzst.de/app/v1/abfrage`, JSON). Die frühere XML-RPC-Schnittstelle ist laut BZSt seit 30.11.2025 obsolet. Gebühren erhebt das BZSt nicht. Eine Bestätigung für zurückliegende Zeitpunkte gibt es nicht.
- Deutsche USt-IdNrn. bestätigt das BZSt nur Betreibern elektronischer Schnittstellen im Sinne des § 25e Abs. 1 UStG (§ 18e Nr. 3 UStG) und nach den Fragen und Antworten des BZSt Lagerhaltern im schriftlichen Verfahren. Ein gewöhnlicher Unternehmer kann die USt-IdNr. eines inländischen Geschäftspartners dort nicht abfragen.
- VIES (deutsch MIAS) der Europäischen Kommission fragt dieselben nationalen Datenbanken ab und liefert gültig oder ungültig, bei manchen Mitgliedstaaten Name und Anschrift. Die Kommission erklärt, die Auskunft gebe für sich kein Recht auf Steuerbefreiung. Der UStAE knüpft den Vertrauensschutz und den Nachweis an die Bestätigung durch das BZSt nach § 18e UStG, nicht an VIES.
- Innergemeinschaftliche Lieferung: Die Verwendung einer gültigen USt-IdNr. eines anderen Mitgliedstaats durch den Abnehmer ist Tatbestandsvoraussetzung der Steuerbefreiung (§ 6a Abs. 1 Satz 1 Nr. 4 UStG); die Nummer ist buchmäßig nachzuweisen (§ 17d Abs. 1 UStDV). Wird das Bestätigungsverfahren nicht oder erst nach dem Umsatz durchgeführt und war die Unrichtigkeit erkennbar, genügt das der Sorgfalt eines ordentlichen Kaufmanns nicht (Abschnitt 6a.8 Abs. 6 Satz 1 UStAE).
- Sonstige Leistung an einen Unternehmer in einem anderen Mitgliedstaat (§ 3a Abs. 2 UStG, Steuerschuld des Empfängers dort): Der Leistende darf aus der verwendeten USt-IdNr. auf die Unternehmereigenschaft schließen, wenn er sich Gültigkeit, Name und Anschrift nach § 18e UStG hat bestätigen lassen (Abschnitt 3a.2 Abs. 9 Satz 4 und 5 UStAE).
- Nachweis: bei Einzelabfragen Ausdruck, Übernahme des Ergebnisses „in einem allgemein üblichen Format“ oder Screenshot; bei der Schnittstelle der vom BZSt empfangene Datensatz (Abschnitt 18e.1 Abs. 2 Satz 3 bis 5 UStAE). Das BZSt versendet keine schriftliche Bestätigungsmitteilung.

Meldung der Umsätze an das BZSt: [Zusammenfassende Meldung](zusammenfassende-meldung.md). Rechnungsangaben: [Rechnungsanforderungen](rechnungsanforderungen-vorsteuer.md). Steuerschlüssel für innergemeinschaftliche Lieferungen und sonstige Leistungen: [Steuerschlüssel und Kennzahlen](steuerschluessel-und-kennzahlen.md).

## Rechtsgrundlagen

### Bestätigungsverfahren, § 18e UStG
- § 18e UStG: „Das Bundeszentralamt für Steuern bestätigt auf Anfrage 1. dem Unternehmer im Sinne des § 2 die Gültigkeit einer Umsatzsteuer-Identifikationsnummer sowie den Namen und die Anschrift der Person, der die Umsatzsteuer-Identifikationsnummer von einem anderen Mitgliedstaat erteilt wurde; 2. (weggefallen) 3. dem Betreiber im Sinne des § 25e Absatz 1 die Gültigkeit einer inländischen Umsatzsteuer-Identifikationsnummer sowie den Namen und die Anschrift des liefernden Unternehmers im Sinne des § 25e Absatz 2 Satz 1.“
- Abschnitt 18e.1 Abs. 1 UStAE: „Anfragen zur Bestätigung einer ausländischen USt-IdNr. kann jeder Inhaber einer deutschen USt-IdNr. stellen.“
- Abschnitt 18e.1 Abs. 2 UStAE: Satz 1: einfache und qualifizierte Bestätigungsanfragen „über das Internet (www.bzst.de)“. Satz 3: „Bei Anfragen zu einzelnen USt-IdNrn. ist der Nachweis der durchgeführten qualifizierten Bestätigungsanfrage durch die Aufbewahrung eines Ausdrucks oder die Übernahme des vom BZSt übermittelten Ergebnisses in einem allgemein üblichen Format oder als Screenshot in das System des Unternehmens zu führen.“ Satz 4 und 5: Bei gleichzeitigen Anfragen über die Schnittstelle kann die elektronische Antwort als Datensatz unmittelbar in das System eingebunden werden; „In diesen Fällen ist der Nachweis einer durchgeführten qualifizierten Anfrage einer USt-IdNr. über den vom BZSt empfangenen Datensatz zu führen.“
- Abschnitt 18e.1 Abs. 3 UStAE: Die einfache Anfrage enthält die USt-IdNr. des anfragenden Unternehmers „(oder ggf. die Steuernummer, unter der er für Zwecke der Umsatzsteuer geführt wird)“ und die USt-IdNr. des Leistungsempfängers. Die Schnittstelle und das Online-Formular verlangen die eigene deutsche USt-IdNr. als Pflichtfeld; ein Feld für die Steuernummer haben sie nicht.
- Abschnitt 18e.1 Abs. 4 UStAE: Bei der qualifizierten Anfrage werden zusätzlich Name und Anschrift geprüft. „Das BZSt teilt in diesem Fall detailliert mit, inwieweit die angefragten Angaben von dem EU-Mitgliedstaat, der die USt-IdNr. erteilt hat, als zutreffend gemeldet werden.“ Die Informationen beziehen sich auf „USt-IdNr./Name/Ort/Postleitzahl/Straße“.
- Abschnitt 18e.2 UStAE: „Informationen zum Aufbau der USt-IdNrn. in den EU-Mitgliedstaaten sind unter der Internet-Adresse www.bzst.de abrufbar.“

### Innergemeinschaftliche Lieferung, § 6a UStG und § 17d UStDV
- § 6a Abs. 1 Satz 1 Nr. 4 UStG: Eine innergemeinschaftliche Lieferung liegt nur vor, wenn „der Abnehmer im Sinne der Nummer 2 Buchstabe a oder b … gegenüber dem Unternehmer eine ihm von einem anderen Mitgliedstaat erteilte gültige Umsatzsteuer-Identifikationsnummer verwendet“ hat.
- § 6a Abs. 3 Satz 1 UStG: „Die Voraussetzungen der Absätze 1 und 2 müssen vom Unternehmer nachgewiesen sein.“
- § 6a Abs. 4 UStG: Hat der Unternehmer eine Lieferung als steuerfrei behandelt, obwohl die Voraussetzungen nicht vorliegen, ist sie gleichwohl steuerfrei, „wenn die Inanspruchnahme der Steuerbefreiung auf unrichtigen Angaben des Abnehmers beruht und der Unternehmer die Unrichtigkeit dieser Angaben auch bei Beachtung der Sorgfalt eines ordentlichen Kaufmanns nicht erkennen konnte. In diesem Fall schuldet der Abnehmer die entgangene Steuer.“
- § 17d Abs. 1 UStDV: Der Unternehmer hat „die Voraussetzungen der Steuerbefreiung einschließlich der ausländischen Umsatzsteuer-Identifikationsnummer des Abnehmers buchmäßig nachzuweisen. Die Voraussetzungen müssen eindeutig und leicht nachprüfbar aus der Buchführung zu ersehen sein.“ Abs. 2 zählt die Aufzeichnungen auf, unter anderem Name und Anschrift des Abnehmers (Nr. 1), Gewerbezweig oder Beruf (Nr. 3), Menge und handelsübliche Bezeichnung (Nr. 4), Tag der Lieferung (Nr. 5), Entgelt (Nr. 6), Beförderung oder Versendung (Nr. 8) und Bestimmungsort (Nr. 9).
- Abschnitt 6a.1 Abs. 19 UStAE: Satz 3: „Die nachträgliche Verwendung einer im Zeitpunkt der Lieferung gültigen USt-IdNr. durch den Abnehmer entfaltet für Zwecke der Steuerbefreiung Rückwirkung.“ Satz 4: Die Nummer „muss nicht durch den Mitgliedstaat erteilt worden sein, in dem die Beförderung oder Versendung endet“.
- Abschnitt 6a.7 Abs. 2 UStAE: Kann der Unternehmer die gültige USt-IdNr. „nicht aufzeichnen bzw. im Bestätigungsverfahren beim BZSt nicht erfragen …, weil ihm eine unrichtige USt-IdNr. genannt worden ist“, steht nicht fest, an welchen Abnehmer geliefert wurde; „In einem solchen Fall liegen die Voraussetzungen für die Inanspruchnahme der Steuerbefreiung für eine innergemeinschaftliche Lieferung nicht vor.“
- Abschnitt 6a.8 Abs. 5 Satz 3 UStAE: Vertrauensschutz kann im Einzelfall in Betracht kommen, wenn der Unternehmer eine unrichtige USt-IdNr. aufgezeichnet hat, dies aber auch bei Beachtung der Sorgfalt eines ordentlichen Kaufmanns nicht erkennen konnte, „z. B. weil der Bestimmungsmitgliedstaat die USt-IdNr. des Abnehmers rückwirkend für ungültig erklärt hat“. Satz 4: Der Unternehmer trägt die Feststellungslast.
- Abschnitt 6a.8 Abs. 6 Satz 1 UStAE: „War die Unrichtigkeit einer USt-IdNr. erkennbar und hat der Unternehmer dies nicht erkannt (z. B. weil das Bestätigungsverfahren nicht oder zu einem späteren Zeitpunkt als dem des Umsatzes durchgeführt wird), genügt dies nicht der Sorgfaltspflicht eines ordentlichen Kaufmanns.“
- Abschnitt 6a.8 Abs. 7 Satz 3 UStAE: Holt ein Vertreter des Abnehmers den Gegenstand ab, „reicht die alleinige Durchführung eines qualifizierten Bestätigungsverfahrens nach § 18e UStG … nicht aus, um den Sorgfaltspflichten eines ordentlichen Kaufmanns zu genügen“.
- Zusätzlich hängt die Befreiung an der richtigen Zusammenfassenden Meldung (§ 4 Nr. 1 Buchst. b UStG), siehe [Zusammenfassende Meldung](zusammenfassende-meldung.md).

### Sonstige Leistungen an Unternehmer in anderen Mitgliedstaaten
- Abschnitt 3a.2 Abs. 9 Satz 4 UStAE: Verwendet der Leistungsempfänger eine ihm von einem Mitgliedstaat erteilte USt-IdNr., kann der Leistende „regelmäßig davon ausgehen, dass der Leistungsempfänger Unternehmer ist und die Leistung für dessen unternehmerischen Bereich bezogen wird“; das gilt auch, wenn sich nachträglich eine nicht unternehmerische Verwendung herausstellt. Satz 5: „Voraussetzung ist, dass der leistende Unternehmer nach § 18e UStG von der Möglichkeit Gebrauch gemacht hat, sich die Gültigkeit einer USt-IdNr. eines anderen EU-Mitgliedstaates sowie den Namen und die Anschrift der Person, der diese Nummer erteilt wurde, durch das BZSt bestätigen zu lassen“.
- Abschnitt 3a.2 Abs. 9 Satz 6 bis 8 UStAE: Hat der Empfänger die USt-IdNr. erst beantragt, bleibt dem Leistenden überlassen, wie er die Unternehmereigenschaft nachweist; der Nachweis ist vorläufig, endgültig erst mit der erteilten USt-IdNr.
- BZSt, Fragen und Antworten: „Bei sonstigen Leistungen ist durch Nachweis der Unternehmereigenschaft des Leistungsempfängers eine Verlagerung der Steuerschuldnerschaft auf den Leistungsempfänger (Reverse-Charge-Verfahren) unter Vorliegen der weiteren Voraussetzungen möglich.“
- Eingangsseite: Für die eigene Steuerschuld nach § 13b UStG kommt es auf die USt-IdNr. des ausländischen Leistenden nicht an; siehe [Reverse Charge bei Eingangsleistungen](reverse-charge-eingangsleistungen.md).

### Aufbewahrung
- § 14b Abs. 1 Satz 1 und 3 UStG: Rechnungen sind „acht Jahre aufzubewahren“; die Frist beginnt mit dem Schluss des Kalenderjahres der Ausstellung.
- § 147 Abs. 1 und 3 AO: Bücher und Aufzeichnungen (Abs. 1 Nr. 1) zehn Jahre, Buchungsbelege (Nr. 4) acht Jahre, sonstige für die Besteuerung bedeutsame Unterlagen (Nr. 5) sechs Jahre. Abs. 3 Satz 5: Die Frist läuft nicht ab, „soweit und solange die Unterlagen für Steuern von Bedeutung sind, für welche die Festsetzungsfrist noch nicht abgelaufen ist“.
- Abschnitt 18e.1 Abs. 2 UStAE verlangt nur, dass der Nachweis durch Aufbewahrung geführt wird. Der buchmäßige Nachweis nach § 17d UStDV ist Teil der Aufzeichnungen. Allgemein zu Fristen und Form: [Belegfunktion und Aufbewahrung](../buchfuehrung/belegfunktion-und-aufbewahrung.md).

## Aufbau der USt-IdNr. je Mitgliedstaat
Quelle der Spalte „Aufbau“: Merkblatt des BZSt „Aufbau der Umsatzsteuer-Identifikationsnummer (USt-IdNr.) in den EU-Mitgliedstaaten“ (ohne Datumsangabe im Dokument). Quelle der Spalte „Format“: Tabelle „Struktur der MwSt-Identifizierungsnummern“ der Europäischen Kommission in den Fragen und Antworten zu VIES, deutsche Fassung. Zeichen dort: 9 eine Ziffer, X ein Buchstabe oder eine Ziffer, S ein Buchstabe, eine Ziffer, „+“ oder „*“, L ein Buchstabe. Leerzeichen in den Formaten der Kommission gliedern nur.

| Mitgliedstaat | Kennzeichen | Aufbau nach BZSt (weitere Stellen) | Format nach Kommission |
|---|---|---|---|
| Belgien | BE | zehn, nur Ziffern; alte neunstellige Nummern werden durch Voranstellen der Ziffer 0 ergänzt | BE0999999999, BE1999999999  | <!-- leakguard: allow -->
| Bulgarien | BG | neun oder zehn, nur Ziffern | BG999999999 oder BG9999999999 |
| Dänemark | DK | acht, nur Ziffern | DK99 99 99 99 |
| Deutschland | DE | neun, nur Ziffern | DE999999999  | <!-- leakguard: allow -->
| Estland | EE | neun, nur Ziffern | EE999999999 |
| Finnland | FI | acht, nur Ziffern | FI99999999 |
| Frankreich | FR | elf, nur Ziffern bzw. die erste und/oder die zweite Stelle kann ein Buchstabe sein | FRXX 999999999 |
| Griechenland | EL | neun, nur Ziffern | EL999999999 |
| Irland | IE | acht, die zweite Stelle kann und die letzte Stelle muss ein Buchstabe sein; oder neun Stellen (ab 01.01.2013), 1. bis 7. Stelle Ziffern, 8. Stelle Buchstabe A bis W, 9. Stelle Buchstabe A bis I | IE9S99999L, IE9999999LL  | <!-- leakguard: allow -->
| Italien | IT | elf, nur Ziffern | IT99999999999  | <!-- leakguard: allow -->
| Kroatien | HR | elf, nur Ziffern | HR99999999999  | <!-- leakguard: allow -->
| Lettland | LV | elf, nur Ziffern | LV99999999999  | <!-- leakguard: allow -->
| Litauen | LT | neun oder zwölf, nur Ziffern | LT999999999 oder LT999999999999 |
| Luxemburg | LU | acht, nur Ziffern | LU99999999  | <!-- leakguard: allow -->
| Malta | MT | acht, nur Ziffern | MT99999999 |
| Niederlande | NL | zwölf, Ziffern, Buchstaben und die Zeichen „+“ und „*“ in beliebiger Reihenfolge | NLSSSSSSSSSSSS |
| Nordirland | XI | neun oder zwölf, nur Ziffern; für Verwaltungen und Gesundheitswesen fünf, die ersten zwei Stellen GD oder HA | XI999 9999 99 oder XI999 9999 99 999 oder XIGD999 oder XIHA999 |
| Österreich | AT | neun, die erste Stelle muss der Buchstabe „U“ sein | ATU99999999  | <!-- leakguard: allow -->
| Polen | PL | zehn, nur Ziffern | PL9999999999  | <!-- leakguard: allow -->
| Portugal | PT | neun, nur Ziffern | PT999999999 |
| Rumänien | RO | maximal zehn, nur Ziffern, Ziffernfolge nicht mit 0 beginnend | RO999999999 (Kommission: mindestens 2 und höchstens 10 Ziffern) |
| Schweden | SE | zwölf, nur Ziffern, die beiden letzten Stellen sind immer „01“ | SE999999999999 |
| Slowakei | SK | zehn, nur Ziffern | SK9999999999 |
| Slowenien | SI | acht, nur Ziffern | SI99999999 |
| Spanien | ES | neun, die erste und die letzte Stelle bzw. die erste oder die letzte Stelle kann ein Buchstabe sein | ESX9999999X (Kommission, Hinweis 4: Das erste und das letzte Zeichen können ein Buchstabe oder eine Ziffer sein, „allerdings können nicht beide Ziffern sein“)  | <!-- leakguard: allow -->
| Tschechische Republik | CZ | acht, neun oder zehn, nur Ziffern | CZ99999999 oder CZ999999999 oder CZ9999999999 |
| Ungarn | HU | acht, nur Ziffern | HU99999999 |
| Zypern | CY | neun, die letzte Stelle muss ein Buchstabe sein | CY99999999L |

- 27 Mitgliedstaaten und Nordirland (Kennzeichen XI). Dieselben 28 Kennzeichen liefert die Schnittstelle des BZSt unter `/v1/info/eu_mitgliedstaaten`.
- Griechenland führt das Kennzeichen EL, nicht GR.
- Hinweis des Merkblatts: In mehreren Mitgliedstaaten ist die USt-IdNr. die Steuernummer mit vorangestelltem Ländercode; es kann sein, dass dort ein besonderer Antrag nötig ist, damit die Daten in die Datenbank des Bestätigungsverfahrens aufgenommen werden. Die Kommission schreibt dasselbe: Eine korrekte Nummer kann in VIES als ungültig erscheinen, weil ihr Inhaber nicht für grenzüberschreitende Geschäfte registriert ist.
- Hinweise der Kommission zu einzelnen Formaten (deutsche Fassung, Wortlaut der englischen Fassung verglichen): Österreich (1): die erste Stelle nach dem Länderkennzeichen ist immer „U“. Spanien (4): erstes und letztes Zeichen Buchstabe oder Ziffer, nicht beide Ziffern; eine spanische Nummer nur aus Ziffern ist danach ein Formatverstoß. Nordirland: das Format mit zwölf Ziffern gilt für Niederlassungen (5), „GD“ für Ministerien (6), „HA“ für Einrichtungen des Gesundheitswesens (7). Die Hinweise 2 und 3 (führende Null, zehn Ziffern aus dem alten Format mit neun Ziffern) und 8 (Groß- und Kleinschreibung der Buchstaben ist zu beachten) sind in der Tabelle keinem Format zugeordnet; 2 und 3 passen zur Zeile Belgien des Merkblatts. Die Tabellen sind Auskünfte, keine Rechtsnormen, und können sich ändern.
- Deutsche USt-IdNr.: „DE“ und neun Ziffern (Merkblatt; die frühere XML-RPC-Dokumentation: „Sie beginnt mit 'DE' gefolgt von 9 Ziffern“). Die Schnittstelle meldet mit evatr-0004, wenn die anfragende Nummer „nicht in das deutsche Erzeugungsschema“ passt. Das Schema der Datenart `ZMDO` (Zusammenfassende Meldung) verlangt für die eigene Nummer das Muster `DE[0-9]{9}`.

## Bestätigungsverfahren des BZSt

### Online-Formular
- Adresse: https://www.bzst.de/evatr (Weiterleitung auf die Seite „Bestätigung von USt-IdNr.“).
- Einfache Bestätigung: Pflichtfelder eigene deutsche USt-IdNr., abzufragende USt-IdNr. und die Bestätigung des Datenschutzhinweises. Qualifizierte Bestätigung: zusätzlich Firmenname einschließlich Rechtsform, Straße mit Hausnummer, Postleitzahl, Ort.
- BZSt, Fragen und Antworten: „Eine einfache Bestätigung muss zwingend vor einer qualifizierten Bestätigung durchgeführt werden.“
- Wer dem Datenschutzhinweis des Formulars nicht zustimmt, wird auf die Schnittstelle verwiesen.

### REST-Schnittstelle (eVATR API)
Stand der Beschreibung: OpenAPI-Dokument unter https://api.evatr.vies.bzst.de/api-docs, Titel „eVATR API“, Version „v:1.2.3.19.886“.

- Basisadresse: `https://api.evatr.vies.bzst.de/app`. Protokoll HTTPS, Daten als JSON.
- Abfrage: `POST /v1/abfrage` mit dem Objekt `Bestaetigungsabfrage`.
- Hilfsoperationen: `GET /v1/info/statusmeldungen` (Texte zu den Statuscodes) und `GET /v1/info/eu_mitgliedstaaten` (Name, Kennzeichen `alpha2` und `verfuegbar` je Mitgliedstaat).
- Das OpenAPI-Dokument nennt kein Anmeldeverfahren, keinen Schlüssel und kein Abfragelimit.

Felder der Abfrage:

| Feld | Pflicht | Inhalt |
|---|---|---|
| `anfragendeUstid` | ja | eigene deutsche USt-IdNr. |
| `angefragteUstid` | ja | zu prüfende USt-IdNr. |
| `firmenname` | für die qualifizierte Abfrage | Name einschließlich Rechtsform |
| `ort` | für die qualifizierte Abfrage | Ort |
| `strasse` | nein | Straße und Hausnummer |
| `plz` | nein | Postleitzahl |

- Die einfache Abfrage wird ausgeführt, wenn `firmenname` oder `ort` fehlt; die qualifizierte, wenn mindestens `firmenname` und `ort` besetzt sind.

Felder der Antwort (`Bestaetigungsantwort`): `id` („Technische ID zur Bestaetigungsanfrage“), `anfrageZeitpunkt` und `status` (beide Pflicht), `gueltigAb`, `gueltigBis`, bei der qualifizierten Abfrage `ergFirmenname`, `ergStrasse`, `ergPlz`, `ergOrt` mit je einem Buchstaben:

| Wert | Bedeutung |
|---|---|
| A | stimmt mit den registrierten Daten überein |
| B | stimmt nicht überein |
| C | nicht angefragt |
| D | vom EU-Mitgliedstaat nicht mitgeteilt |

Statuscodes nach `/v1/info/statusmeldungen` (HTTP-Code wie dort angegeben):

| Status | HTTP | Bedeutung |
|---|---:|---|
| evatr-0000 | 200 | Die angefragte USt-IdNr. ist zum Anfragezeitpunkt gültig. |
| evatr-0002 | 400 | Mindestens eins der Pflichtfelder ist nicht besetzt. |
| evatr-0003 | 400 | Gültig; mindestens eines der Pflichtfelder für eine qualifizierte Bestätigungsanfrage ist nicht besetzt. |
| evatr-0004 | 400 | Die anfragende DE USt-IdNr. ist syntaktisch falsch. |
| evatr-0005 | 400 | Die angefragte USt-IdNr. ist syntaktisch falsch. |
| evatr-0006 | 403 | Die anfragende DE USt-IdNr. ist nicht berechtigt, eine DE USt-IdNr. anzufragen. |
| evatr-0007 | 403 | Fehlerhafter Aufruf. |
| evatr-0008 | 403 | Die maximale Anzahl von qualifizierten Bestätigungsabfragen für diese Session wurde erreicht; erneut mit einer einfachen Abfrage beginnen. |
| evatr-0011, evatr-0013, evatr-1001 | 503 | Eine Bearbeitung ist zurzeit nicht möglich; später erneut versuchen. |
| evatr-0012 | 400 | Die angefragte USt-IdNr. ist syntaktisch falsch; sie passt nicht in das Erzeugungsschema. |
| evatr-1002, evatr-1003, evatr-1004, evatr-2004, evatr-2011, evatr-3011 | 500 | Eine Bearbeitung ist zurzeit nicht möglich; später erneut versuchen. |
| evatr-2001 | 404 | Die angefragte USt-IdNr. ist zum Anfragezeitpunkt nicht vergeben. |
| evatr-2002 | 200 | Nicht gültig; erst gültig ab dem Datum im Feld `gueltigAb`. |
| evatr-2003 | 400 | Das Länderkennzeichen der angefragten USt-IdNr. ist nicht gültig. |
| evatr-2005 | 404 | Die angegebene eigene DE USt-IdNr. ist zum Anfragezeitpunkt nicht gültig. |
| evatr-2006 | 200 | Nicht gültig; war gültig im Zeitraum `gueltigAb` bis `gueltigBis`. |
| evatr-2007 | 500 | Fehler bei der Verarbeitung der Daten aus dem angefragten EU-Mitgliedstaat. |
| evatr-2008 | 200 | Gültig; für die qualifizierte Bestätigungsanfrage liegt eine Besonderheit vor, Rückfragen an das BZSt. |

- evatr-0001 („Bitte bestätigen Sie den Datenschutzhinweis.“) hat keinen HTTP-Code und betrifft das Formular.
- Abweichung zwischen den beiden amtlichen Beschreibungen: Das OpenAPI-Dokument ordnet evatr-0008 dem HTTP-Code 400 zu und evatr-1002 bis evatr-1004 dem Code 503; die Statusliste nennt 403 und 500. Die Software wertet deshalb das Feld `status` aus und nicht den HTTP-Code.
- HTTP 200 heißt nicht „gültig“: evatr-2002 und evatr-2006 kommen mit 200 und bedeuten ungültig.
- Testwerte laut OpenAPI-Dokument: `anfragendeUstid` „DE123456789“, `angefragteUstid` „ATU12345678“, für die qualifizierte Abfrage Firmenname „Musterhaus GmbH & Co KG“, Straße „Musterstrasse 22“, Postleitzahl „12345“, Ort „musterort“. <!-- leakguard: allow -->

### Betrieb und Verfügbarkeit
- BZSt: Bestätigung „rund um die Uhr“; „Im Zeitraum von 23:00 Uhr bis 05:00 Uhr können Wartungsarbeiten durchgeführt werden, weshalb es in dieser Zeit zu Verzögerungen … kommen kann.“
- Das BZSt speichert keine Daten zu USt-IdNrn. anderer Mitgliedstaaten; es leitet die Anfrage „direkt und automatisiert“ an den Mitgliedstaat weiter und teilt nur dessen Ergebnis mit. Die Kommunikation ist synchron; „Es werden nur Einzelabfragen verarbeitet.“
- Hinweis des BZSt am Abruftag: Die Reaktionszeiten seien länger als üblich; „Bei starker Verzögerung oder Timeouts ist eine erneute Abfrage zu einer anderen Tageszeit empfohlen. Bitte sehen Sie von einem unmittelbaren Wiederholen der Anfrage ab.“
- Ist die Abfrage ganz oder für einzelne Mitgliedstaaten nicht möglich, soll sie später wiederholt werden; telefonische Anfragen sind bei technischen Störungen ebenfalls nicht möglich (Seite der Online-Abfrage).
- Rechtliche Wirkung laut BZSt: Es teile „lediglich die, in einem anderen Mitgliedsstaat zum abgefragten Unternehmen, hinterlegten Daten mit“; Fragen zur rechtlichen Würdigung, etwa zur Steuerbefreiung, seien an das Finanzamt zu richten.
- Ergebnis „stimmt nicht überein“: Das BZSt gibt die registrierten Daten nicht bekannt; die richtigen Daten nennt nur der Geschäftspartner. Rechtschreibfehler führen laut BZSt „in der Regel nicht“ zu diesem Ergebnis.

### Frühere XML-RPC-Schnittstelle
Laut BZSt „ab 30.11.2025 obsolet“; Adresse war https://evatr.bff-online.de/ mit der Funktion `evatrRPC(UstId_1, UstId_2, Firmenname, Ort, PLZ, Strasse)` und numerischen ErrorCodes (200 gültig, 201 bis 204 ungültig, 205 und 999 nicht beantwortbar, weitere). Für neue Software ohne Bedeutung; gespeicherte ältere Antworten tragen diese Codes.

## VIES der Europäischen Kommission
- Zweck laut Beschreibung des Dienstes: Personen, die an innergemeinschaftlichen Lieferungen oder Dienstleistungen beteiligt sind, können sich die Gültigkeit einer USt-IdNr. bestätigen lassen, „in accordance to article 31 of Council Regulation (EC) No. 904/2010“.
- Es gibt keine zentrale Datenbank; jede Abfrage geht in Echtzeit an die Datenbank des Mitgliedstaats (Fragen und Antworten der Kommission).
- Zugänge: Webformular (https://ec.europa.eu/taxation_customs/vies/#/vat-validation), SOAP (WSDL https://ec.europa.eu/taxation_customs/vies/checkVatService.wsdl, Dienstadresse https://ec.europa.eu/taxation_customs/vies/services/checkVatService), REST (Beschreibung https://ec.europa.eu/assets/taxud/vow-information/swagger_publicVAT.yaml, Endpunkte `check-vat-number`, `check-vat-test-service`, `check-status` unter https://ec.europa.eu/taxation_customs/vies/rest-api/) und Stapelabfrage nur über die Weboberfläche.
- REST laut Beschreibung (Swagger 2.0, Version „1.0.0“): `POST /check-vat-number` und `POST /check-vat-test-service` mit `countryCode`, `vatNumber`, wahlweise `requesterMemberStateCode`, `requesterNumber` und den Angaben zum Unternehmen (`traderName`, `traderStreet`, `traderPostalCode`, `traderCity`, `traderCompanyType`); Antwort mit `valid`, `requestDate`, `requestIdentifier`, `name`, `address` und Abgleichsfeldern mit den Werten VALID, INVALID, NOT_PROCESSED; `GET /check-status` nennt die Verfügbarkeit je Mitgliedstaat. Die `requestIdentifier` setzt die Angaben zum Anfragenden voraus.
- SOAP `checkVat`: Eingabe `countryCode` (Muster `[A-Z]{2}`) und `vatNumber` (Muster `[0-9A-Za-z\+\*\.]{2,12}`); Antwort `countryCode`, `vatNumber`, `requestDate`, `valid` und, soweit der Mitgliedstaat sie freigibt, `name` und `address`.
- SOAP `checkVatApprox`: zusätzlich Angaben zum Unternehmen (`traderName`, `traderStreet`, `traderPostcode`, `traderCity`) und zum Anfragenden (`requesterCountryCode`, `requesterVatNumber`); die Antwort enthält Abgleichsfelder (`traderNameMatch` und weitere) und eine `requestIdentifier`.
- Fehlerwerte laut WSDL: INVALID_INPUT, GLOBAL_MAX_CONCURRENT_REQ, MS_MAX_CONCURRENT_REQ, SERVICE_UNAVAILABLE, MS_UNAVAILABLE, TIMEOUT; außer beim ersten jeweils mit dem Hinweis, es später erneut zu versuchen.
- Testdienst: WSDL https://ec.europa.eu/taxation_customs/vies/checkVatTestService.wsdl; dort liefert `vatNumber` 100 das Ergebnis gültig und 200 ungültig.
- Vergangenheit: „Es ist nicht möglich, die Gültigkeit einer MwSt-Nummer in der Vergangenheit zu bestätigen.“
- Rechtliches Gewicht laut Kommission: Die Auskunft stammt aus Datenbanken der Mitgliedstaaten, für die die Kommission keine Verantwortung übernimmt; sie „does not in itself give a right to exempt intra-Community supplies from Value Added Tax“ und „does not change any obligations imposed on taxable persons in relation to intra-Community supplies“.
- Nutzungsbeschränkung laut Kommission: Jede Nutzung und Weitergabe der Daten, die nicht dem Zweck dient, ist untersagt; zulässig ist, was nötig ist, „to support the activity of a legitimate user (for example: to draw up their own invoices)“. Bei missbräuchlicher Nutzung kann die IP-Adresse gesperrt werden.
- Verhältnis zur Bestätigung des BZSt: § 18e UStG und die Abschnitte 3a.2, 6a.7, 6a.8 und 18e.1 UStAE nennen nur das Bestätigungsverfahren des BZSt. Für ein deutsches Unternehmen ist die qualifizierte Bestätigung des BZSt der im UStAE beschriebene Nachweis; VIES ist eine zusätzliche Auskunft, etwa zur Erreichbarkeit eines Mitgliedstaats.

## Anwendung
Beispiel (synthetisch): Die Muster GmbH nach ihren Stammdaten erbringt Beratungsleistungen an einen Unternehmer in Frankreich.

1. Erfassung des Geschäftspartners mit der USt-IdNr. „FR12345678901“ (erfundene Nummer): Formatprüfung offline: Kennzeichen FR, elf weitere Stellen, passt zur Tabelle. <!-- leakguard: allow -->
2. Vor der ersten Rechnung qualifizierte Abfrage mit eigener USt-IdNr., der Nummer des Kunden, Firmenname und Ort, dazu Straße und Postleitzahl.
3. Antwort `status` evatr-0000, `ergFirmenname` A, `ergOrt` A, `ergPlz` A, `ergStrasse` A: Der Datensatz wird mit `id` und `anfrageZeitpunkt` unverändert beim Geschäftspartner gespeichert.
4. Die Rechnung nennt beide USt-IdNrn. und den Hinweis „Steuerschuldnerschaft des Leistungsempfängers“ (§ 14a Abs. 1 UStG, siehe [Rechnungsanforderungen](rechnungsanforderungen-vorsteuer.md)); der Umsatz geht in Kennzahl 21 und in die Zusammenfassende Meldung.

Abwandlungen:

- Antwort evatr-2006 (war gültig bis zu einem Datum vor der Leistung): Die Nummer ist am Tag der Abfrage ungültig. Die Voraussetzung des Abschnitts 3a.2 Abs. 9 Satz 5 UStAE ist nicht erfüllt. Wie zu verfahren ist, wenn der Kunde die Unternehmereigenschaft anders belegt, ist im Einzelfall zu klären.
- Antwort evatr-0000 mit `ergOrt` B: Die Nummer ist gültig, die Anschrift weicht ab. Der Kunde ist nach den richtigen Daten zu fragen.
- HTTP 503 oder Zeitüberschreitung: kein Ergebnis. Die Abfrage wird später wiederholt; die Rechnung kann gestellt werden, der Vorgang bleibt als ungeprüft gekennzeichnet. Eine nachträgliche Bestätigung für den Leistungstag gibt es nicht; die spätere Abfrage belegt nur die Gültigkeit am Tag der Abfrage.
- Lieferung von Waren statt Beratung: Die gültige USt-IdNr. ist hier Voraussetzung der Steuerbefreiung selbst (§ 6a Abs. 1 Satz 1 Nr. 4 UStG). Ohne gültige Nummer ist die Lieferung steuerpflichtig.

## Quellen
- § 18e UStG, https://www.gesetze-im-internet.de/ustg_1980/__18e.html; § 6a UStG, https://www.gesetze-im-internet.de/ustg_1980/__6a.html; § 14b UStG, https://www.gesetze-im-internet.de/ustg_1980/__14b.html; abgerufen am 24.11.2026
- § 17d UStDV, https://www.gesetze-im-internet.de/ustdv_1980/__17d.html, abgerufen am 24.11.2026
- § 147 AO, https://www.gesetze-im-internet.de/ao_1977/__147.html, abgerufen am 24.11.2026
- Umsatzsteuer-Anwendungserlass, konsolidierte Fassung Stand 13. November 2026, Abschnitte 3a.2 Abs. 9, 6a.1 Abs. 19, 6a.7 Abs. 2, 6a.8 Abs. 4 bis 7, 18e.1, 18e.2, 18e.3, https://www.bundesfinanzministerium.de/Content/DE/Downloads/BMF_Schreiben/Steuerarten/Umsatzsteuer/Umsatzsteuer-Anwendungserlass/Umsatzsteuer-Anwendungserlass-aktuell.pdf?__blob=publicationFile, abgerufen am 24.11.2026
- BZSt, Merkblatt „Aufbau der Umsatzsteuer-Identifikationsnummer (USt-IdNr.) in den EU-Mitgliedstaaten“, https://www.bzst.de/SharedDocs/Downloads/DE/Merkblaetter/ust_idnr_aufbau.pdf?__blob=publicationFile&v=8, abgerufen am 24.11.2026
- BZSt, „Bestätigung ausländischer USt-IdNrn“, https://www.bzst.de/DE/Unternehmen/Identifikationsnummern/Umsatzsteuer-Identifikationsnummer/AuslaendischeUSt-IdNr/auslaendische_ust_idnr_node.html, abgerufen am 24.11.2026
- BZSt, „Bestätigung von USt-IdNr.“ (Online-Abfrage), https://www.bzst.de/evatr, weitergeleitet auf https://www.bzst.de/DE/Unternehmen/Identifikationsnummern/Umsatzsteuer-Identifikationsnummer/eVatR/eVatR_node.html, abgerufen am 24.11.2026 (nur die Seite gelesen, keine Abfrage gesendet)
- BZSt, „Bestätigung inländischer USt-IdNrn.“, https://www.bzst.de/DE/Unternehmen/Identifikationsnummern/Umsatzsteuer-Identifikationsnummer/InlaendischeUSt-IdNr/inlaendische_ust_idnr_node.html, abgerufen am 24.11.2026
- BZSt, Fragen und Antworten zur USt-IdNr., https://www.bzst.de/DE/Unternehmen/Identifikationsnummern/Umsatzsteuer-Identifikationsnummer/FAQ/faq_ust_node.html, abgerufen am 24.11.2026
- BZSt, „Informationen zur XML-RPC-Schnittstelle (ab 30.11.2025 obsolet)“, https://www.bzst.de/DE/Unternehmen/Identifikationsnummern/Umsatzsteuer-Identifikationsnummer/eVatR/eVatR_Info_Schnittstelle/eVatR_info_schnittstelle.html, abgerufen am 24.11.2026
- BZSt, eVATR API, OpenAPI-Dokument, https://api.evatr.vies.bzst.de/api-docs; Statusmeldungen, https://api.evatr.vies.bzst.de/app/v1/info/statusmeldungen; Mitgliedstaaten, https://api.evatr.vies.bzst.de/app/v1/info/eu_mitgliedstaaten; abgerufen am 24.11.2026 (nur die drei lesenden Adressen, keine Bestätigungsabfrage)
- Europäische Kommission, VIES, WSDL des Dienstes checkVat mit Nutzungshinweisen, https://ec.europa.eu/taxation_customs/vies/checkVatService.wsdl, abgerufen am 24.11.2026
- Europäische Kommission, VIES, Fragen und Antworten mit der Tabelle „Struktur der MwSt-Identifizierungsnummern“, Seite https://ec.europa.eu/taxation_customs/vies/#/faq; Texte der deutschen Fassung gelesen über https://ec.europa.eu/taxation_customs/vies/rest-api/translations?lang=de, abgerufen am 24.11.2026 (die Seite lädt ihren Inhalt nur im Browser)
- Europäische Kommission, VIES, Technische Informationen, Seite https://ec.europa.eu/taxation_customs/vies/#/technical-information; Text gelesen über https://ec.europa.eu/taxation_customs/vies/rest-api/technicalInformation/CONTENT, abgerufen am 24.11.2026
- Europäische Kommission, VIES, Beschreibung der REST-Schnittstelle, https://ec.europa.eu/assets/taxud/vow-information/swagger_publicVAT.yaml, und englische Fassung der Hinweise zur Formattabelle, https://ec.europa.eu/taxation_customs/vies/rest-api/translations?lang=en, abgerufen am 24.11.2026
- ELSTER, Dokumentationspaket zu ERiC 44.3.6.0, `zm_000005.xsd` (Typ `knri_Type`), https://download.elster.de/download/eric/eric_44/ERiC-44.3.6.0-Dokumentation.zip, abgerufen am 24.11.2026 (ohne Anmeldung)
