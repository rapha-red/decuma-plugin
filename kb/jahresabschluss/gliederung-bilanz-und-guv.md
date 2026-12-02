---
type: Recherche
title: Gliederung von Bilanz und GuV nach §§ 266, 275 HGB mit SKR03- und SKR04-Zuordnung
description: Vollständiger Postenbaum der Bilanz und der GuV im Gesamtkostenverfahren, verkürzte Formen für kleine und Kleinstkapitalgesellschaften, Kontenbereiche des SKR04 und des SKR03 je Posten mit Probe an der Muster GmbH, Konten mit wechselnder Bilanzseite (Bank im Soll oder Haben, debitorische Kreditoren, kreditorische Debitoren, Umsatzsteuer, Gesellschafterkonten) mit Verrechnungsverbot und Folgen für die Software, ein Konto je Gesellschafter und Personenkonten mit Sammelkonten, solange die Buchung keine Person trägt, Kapital- und Privatkonten des Einzelunternehmens und der Personengesellschaft mit ihrem Platz in der Bilanz (§§ 247, 264c HGB) und für welche Mandanten daraus eine Bilanz gezeigt werden kann, und die Rechenregeln (Aktiva gleich Passiva, Jahresüberschuss im Eigenkapital, Fehlbetrag, Anlagenspiegel); öffnen, bevor ein Mapping von Konten auf Abschlussposten gebaut wird.
tags: [jahresabschluss, hgb, bilanz, guv, skr04, skr03, gliederung, verrechnungsverbot, personengesellschaft, einzelunternehmen, privatkonten]
status: stable
---

# Gliederung von Bilanz und GuV nach §§ 266, 275 HGB mit SKR03- und SKR04-Zuordnung

## Ergebnis

### Welche Ebene wer zeigen muss
| Größenklasse | Bilanz | GuV |
|---|---|---|
| Kleinst (§ 267a HGB) | nur Buchstaben (§ 266 Abs. 1 Satz 4 HGB) | Kurzstaffel mit 8 Posten (§ 275 Abs. 5 HGB) |
| Klein (§ 267 Abs. 1 HGB) | Buchstaben und römische Zahlen (§ 266 Abs. 1 Satz 3 HGB) | volle Staffel, Posten 1 bis 5 als „Rohergebnis“ zulässig (§ 276 Satz 1 HGB) |
| Mittelgroß, groß | alle Posten (§ 266 Abs. 1 Satz 2 HGB) | volle Staffel |

Die Erleichterungen sind Wahlrechte („brauchen nur“, „können“, „dürfen“). § 276 gilt nicht für Kleinstkapitalgesellschaften, die § 275 Abs. 5 nutzen. Die GuV steht in Staffelform nach Gesamtkostenverfahren (§ 275 Abs. 2 HGB) oder Umsatzkostenverfahren (§ 275 Abs. 3 HGB, hier nicht ausgeführt).

Lesart der Bäume: Postenbezeichnungen im Wortlaut des Gesetzes; in Code-Schrift der SKR04-Kontenbereich nach dem DATEV-Kontenrahmen SKR04 2026 (Art.-Nr. 11175). Jeder Bereich ist dort am ersten Konto des Postens und am ersten Konto des Folgepostens geprüft; das Bereichsende ist das Konto vor dem Folgeposten, Lücken sind reserviert oder frei. Die Liste ordnet nach ihrer Fußnote 2 für große Kapitalgesellschaften und das Gesamtkostenverfahren zu. Maßgeblich bleibt das einzelne Konto im Kontenplan der Gesellschaft, siehe Kontenrahmen SKR04. Die drei folgenden Bäume zeigen den SKR04; dieselbe Zuordnung für den SKR03 steht im Abschnitt „SKR03: Kontenbereiche je Posten“.

### Bilanz, Aktivseite (§ 266 Abs. 2 HGB)
- A. Anlagevermögen `0100-0999`
  - I. Immaterielle Vermögensgegenstände `0100-0199`
    - 1. Selbst geschaffene gewerbliche Schutzrechte und ähnliche Rechte und Werte `0143-0149` (darin `0148` in Entwicklung, in der Liste eine eigene Zeile)
    - 2. entgeltlich erworbene Konzessionen, gewerbliche Schutzrechte und ähnliche Rechte und Werte sowie Lizenzen an solchen Rechten und Werten `0100-0142`
    - 3. Geschäfts- oder Firmenwert `0150-0169`
    - 4. geleistete Anzahlungen `0170-0199`
  - II. Sachanlagen `0200-0799`
    - 1. Grundstücke, grundstücksgleiche Rechte und Bauten einschließlich der Bauten auf fremden Grundstücken `0200-0399`
    - 2. technische Anlagen und Maschinen `0400-0499`
    - 3. andere Anlagen, Betriebs- und Geschäftsausstattung `0500-0699` (darin `0670` geringwertige Wirtschaftsgüter, `0675` Sammelposten)
    - 4. geleistete Anzahlungen und Anlagen im Bau `0700-0799`
  - III. Finanzanlagen `0800-0999`
    - 1. Anteile an verbundenen Unternehmen `0800-0809`
    - 2. Ausleihungen an verbundene Unternehmen `0810-0819`
    - 3. Beteiligungen `0820-0879`
    - 4. Ausleihungen an Unternehmen, mit denen ein Beteiligungsverhältnis besteht `0880-0899`
    - 5. Wertpapiere des Anlagevermögens `0900-0929`
    - 6. sonstige Ausleihungen `0930-0979` (darin `0960-0969` an Gesellschafter); `0980-0999` führt DATEV als eigene Posten (Genossenschaftsanteile, Rückdeckungsansprüche)
- B. Umlaufvermögen `1000-1899`
  - I. Vorräte `1000-1199`
    - 1. Roh-, Hilfs- und Betriebsstoffe `1000-1039`
    - 2. unfertige Erzeugnisse, unfertige Leistungen `1040-1099` (darin `1090-1094` Bauaufträge in Ausführung und `1095-1099` Aufträge in Arbeit, in der Liste eigene Zeilen)
    - 3. fertige Erzeugnisse und Waren `1100-1179`
    - 4. geleistete Anzahlungen `1180-1189`; `1190` erhaltene Anzahlungen, offen abgesetzt (§ 268 Abs. 5 Satz 2 HGB)
  - II. Forderungen und sonstige Vermögensgegenstände `1200-1499`
    - 1. Forderungen aus Lieferungen und Leistungen `1200-1249` (darin `1246-1249` Wertberichtigungen); `1250-1257` gegen Gesellschafter; `1258-1259` Gegenkonten bei Buchung über das Debitorenkonto (die Liste druckt „Forderungen aus Lieferungen und Leistungen H-Saldo“, an `1259` zusätzlich „oder Sonstige Verbindlichkeiten S-Saldo“)
    - 2. Forderungen gegen verbundene Unternehmen `1260-1279`
    - 3. Forderungen gegen Unternehmen, mit denen ein Beteiligungsverhältnis besteht `1280-1297`
    - eigene Posten unter den Forderungen, nicht Teil von 3.: `1298` eingeforderte, noch ausstehende Kapitaleinlagen (§ 272 Abs. 1 Satz 3 HGB), `1299` eingeforderte Nachschüsse (§ 42 Abs. 2 GmbHG); siehe „Kapitalrücklage und eingeforderte Nachschüsse in beiden Kontenrahmen“
    - 4. sonstige Vermögensgegenstände `1300-1499` ohne `1381`, `1383`, dazu `3695` Verrechnungskonto geleistete Anzahlungen bei Buchung über das Kreditorenkonto (die Liste druckt dort „Sonstige Vermögensgegenstände H-Saldo“) (darin `1307-1309` gegen GmbH-Gesellschafter, `1400-1436` Vorsteuer und Steuerforderungen)
  - III. Wertpapiere `1500-1549`
    - 1. Anteile an verbundenen Unternehmen `1500-1509`
    - 2. sonstige Wertpapiere `1510-1549`
  - IV. Kassenbestand, Bundesbankguthaben, Guthaben bei Kreditinstituten und Schecks `1550-1899`
- C. Rechnungsabgrenzungsposten `1900-1949`
- D. Aktive latente Steuern `1950`
- E. Aktiver Unterschiedsbetrag aus der Vermögensverrechnung `1381`, `1383`
- Nicht durch Eigenkapital gedeckter Fehlbetrag (§ 268 Abs. 3 HGB): kein Konto, Rechenposten, siehe Rechenregeln

Eigene Zeilen der Listen: Drei Sachverhalte drucken beide Listen 2026 nicht unter einem Posten des § 266 HGB, sondern als eigene Zeile: „In der Entwicklung befindliche immaterielle Vermögensgegenstände“ (SKR04 `0148`, SKR03 `0048`), „In Ausführung befindliche Bauaufträge“ (SKR04 `1090-1094`, SKR03 `7090`) und „In Arbeit befindliche Aufträge“ (SKR04 `1095-1099`, SKR03 `7095`). Für beide Kontenrahmen gilt dieselbe Behandlung: Die Beträge zählen zum gesetzlichen Posten, der ihren Inhalt deckt, also A.I.1 (Herstellungskosten eines selbst geschaffenen immateriellen Vermögensgegenstands sind die bei seiner Entwicklung anfallenden Aufwendungen, § 255 Abs. 2a Satz 1 HGB) und B.I.2 (unfertige Erzeugnisse, unfertige Leistungen), und dürfen dort als weitere Untergliederung mit der Bezeichnung der Liste gezeigt werden (§ 265 Abs. 5 Satz 1 HGB). Ein neuer Posten neben A.I.1 oder B.I.2 ist es nicht, weil neue Posten nur hinzugefügt werden dürfen, „wenn ihr Inhalt nicht von einem vorgeschriebenen Posten gedeckt wird“ (§ 265 Abs. 5 Satz 2 HGB). Die Einordnung in A.I.1 und B.I.2 ist eigene Folgerung aus dem Wortlaut; die Listen nennen keinen gesetzlichen Posten. In der verkürzten Bilanz der kleinen und der Kleinstkapitalgesellschaft erscheinen die Zeilen nicht. Anzahlungen: geleistete auf immaterielle Vermögensgegenstände in A.I.4, geleistete auf Vorräte in B.I.4; erhaltene auf Bestellungen in Passiva C.3, außer sie stehen auf dem Konto für die offene Absetzung (SKR04 `1190`, SKR03 `1722`): Dann mindern sie offen B.I Vorräte (§ 268 Abs. 5 Satz 2 HGB) und stehen nicht zusätzlich in C.3.

### Bilanz, Passivseite (§ 266 Abs. 3 HGB)
- A. Eigenkapital `2900-2979` (Kapitalgesellschaft; `2000-2899` sind Konten für Einzelunternehmen und Personengesellschaften)
  - I. Gezeichnetes Kapital `2900-2909`; `2910` nicht eingeforderte ausstehende Einlagen, offen abgesetzt (§ 272 Abs. 1 Satz 2 HGB)
  - II. Kapitalrücklage `2920-2929`
  - III. Gewinnrücklagen `2930-2962`
    - 1. gesetzliche Rücklage `2930-2934`
    - 2. Rücklage für Anteile an einem herrschenden oder mehrheitlich beteiligten Unternehmen `2935-2936`
    - 3. satzungsmäßige Rücklagen `2950-2958`
    - 4. andere Gewinnrücklagen `2960-2962`; `2963-2969` siehe unten (Konten mit dem Kennzeichen HB, Posten „Anfangskapital“)
  - IV. Gewinnvortrag/Verlustvortrag `2970-2979` (`2970` Gewinnvortrag vor Verwendung, `2978` Verlustvortrag vor Verwendung; `2975`, `2977` mit dem Zusatz „mit Aufteilung für Kapitalkontenentwicklung“)
  - V. Jahresüberschuß/Jahresfehlbetrag: kein Bestandskonto in Klasse 2; Saldo der Erfolgskonten Klassen 4 bis 7
- B. Rückstellungen `3000-3099`
  - 1. Rückstellungen für Pensionen und ähnliche Verpflichtungen `3000-3019`
  - 2. Steuerrückstellungen `3020-3059` (darin `3035` Gewerbesteuer, `3040` Körperschaftsteuer); `3060` Rückstellung für latente Steuern
  - 3. sonstige Rückstellungen `3070-3099`
- C. Verbindlichkeiten `3100-3899`
  - 1. Anleihen, davon konvertibel `3100-3149`
  - 2. Verbindlichkeiten gegenüber Kreditinstituten `3150-3249`
  - 3. erhaltene Anzahlungen auf Bestellungen `3250-3299`
  - 4. Verbindlichkeiten aus Lieferungen und Leistungen `3300-3349` (darin `3340-3348` gegenüber Gesellschaftern)
  - 5. Verbindlichkeiten aus der Annahme gezogener Wechsel und der Ausstellung eigener Wechsel `3350-3399`
  - 6. Verbindlichkeiten gegenüber verbundenen Unternehmen `3400-3449`
  - 7. Verbindlichkeiten gegenüber Unternehmen, mit denen ein Beteiligungsverhältnis besteht `3450-3499`
  - 8. sonstige Verbindlichkeiten, davon aus Steuern, davon im Rahmen der sozialen Sicherheit `3500-3899` (darin `3510-3519`, `3640-3643` gegenüber Gesellschaftern, `3800-3899` Umsatzsteuer ohne `3810-3816`)
- D. Rechnungsabgrenzungsposten `3900-3950` (`3950` Abgrenzung unterjährig pauschal gebuchter Abschreibungen, wie im SKR03 `0992`)
- E. Passive latente Steuern `3065`

Nicht in § 266 HGB genannt: Sonderposten `2980-2999`. Die Konten `3810-3816` (noch nicht fällige Umsatzsteuer) ordnet die Liste den Steuerrückstellungen zu, bei Soll-Saldo den sonstigen Vermögensgegenständen, wie im SKR03 die Konten `1760-1766`.

Konten mit dem Kennzeichen HB („sollten ausschließlich für die Handelsbilanz gebucht werden“) aus der Umstellung auf das BilMoG: `2963-2966` Gewinnrücklagen aus den Übergangsvorschriften, `2967-2968` latente Steuern und `2969` Rechnungsabgrenzungsposten aus erfolgsneutralen Verrechnungen (SKR03 `0853-0854`, `0857-0859`, `0987-0988`). Die Liste druckt an ihnen den Posten „Anfangskapital“, nicht „Andere Gewinnrücklagen“, und versieht sie mit Fußnote 11: „Das Konto wird nur noch für Auswertungen mit Vorjahresvergleich benötigt und wird im folgenden Jahr gelöscht.“ Sie haben deshalb keinen Posten des § 266 HGB in diesem Baum und werden nicht neu bebucht; ein Saldo auf ihnen braucht eine eigene Zuordnung. Ebenfalls eigene Posten der Liste innerhalb der Bereiche oben: `2901-2907` Geschäftsguthaben der Genossenschaft, `2909` erworbene eigene Anteile (Posten „Eigene Anteile“), `2937` andere Ergebnisrücklagen (Genossenschaft) und `2959` gesamthänderisch gebundene Rücklagen (Personengesellschaft).

Eigenkapital außerhalb der Kapitalgesellschaft, wie im Abschnitt „Einzelunternehmen und Personengesellschaften“: Die Konten mit dem Zusatz „nur Einzelunternehmen“ (`2001`, `2011` und die Privatkonten mit Endziffer 1 oder 9 in `2101-2399`) und der freie Bereich `2030-2049` bilden beim Einzelunternehmen einen Posten Eigenkapital (§ 247 Abs. 1 HGB). Die Konten der Personengesellschaft (`2000`, `2010`, `2020-2029`, `2050-2099`, die Privatkonten mit Endziffer 0 in `2100-2390`, `2500-2799` und in Klasse 9 `9140-9189`, `9400-9886`; dazu ausstehende Einlagen der Gesellschafter `0050-0080`, Forderungen gegen persönlich haftende Gesellschafter `1317-1319` und Verbindlichkeiten gegenüber persönlich haftenden Gesellschaftern und Kommanditisten `3645-3653`, die innerhalb der Bereiche von B.II.4 und C.8 liegen) haben in diesem Baum noch keinen Posten; die Liste druckt dafür eigene Posten (Kapitalanteile, Verbindlichkeiten gegenüber Gesellschaftern), die erst mit Konten je Gesellschafter und Ergebnisverteilung belegt werden können.

### GuV, Gesamtkostenverfahren (§ 275 Abs. 2 HGB)
- 1. Umsatzerlöse `4000-4599`, `4690-4799`, `4833`, `4860-4869`, `4992` (die Liste druckt „Umsatzerlöse“ auch an `4833` Andere Nebenerlöse, `4860` bis `4869` Grundstückserträge, Vermietung und Verkäufe von Wirtschaftsgütern des Umlaufvermögens und `4992` Erträge aus Verwaltungskostenumlagen; am 26.11.2026 an der Textfolge der Liste nachgelesen)
- 2. Erhöhung oder Verminderung des Bestands an fertigen und unfertigen Erzeugnissen `4800-4819`
- 3. andere aktivierte Eigenleistungen `4820-4829`
- 4. sonstige betriebliche Erträge `4600-4689`, `4830-4999` ohne `4833`, `4860-4869`, `4992`; dazu `7451` Erträge durch Verschmelzung und Umwandlung
- 5. Materialaufwand
  - a) Aufwendungen für Roh-, Hilfs- und Betriebsstoffe und für bezogene Waren `5000-5899`
  - b) Aufwendungen für bezogene Leistungen `5900-5999`
- 6. Personalaufwand
  - a) Löhne und Gehälter `6000-6099`
  - b) soziale Abgaben und Aufwendungen für Altersversorgung und für Unterstützung, davon für Altersversorgung `6100-6199`
- 7. Abschreibungen
  - a) auf immaterielle Vermögensgegenstände des Anlagevermögens und Sachanlagen `6200-6269`
  - b) auf Vermögensgegenstände des Umlaufvermögens, soweit diese die in der Kapitalgesellschaft üblichen Abschreibungen überschreiten `6270-6299`
- 8. sonstige betriebliche Aufwendungen `6300-6999` ohne `6854`; dazu `7551` Verluste durch Verschmelzung und Umwandlung und `7553` Aufwendungen für Restrukturierungs- und Sanierungsmaßnahmen. Darin `6970-6999`: kalkulatorische Kosten mit ihren verrechneten Gegenkonten und die Konten des Umsatzkostenverfahrens mit dem Gegenkonto `6999`; die Liste druckt an ihnen „Sonstige betriebliche Aufwendungen“. Die freien Bereiche `7800-7899` („zur freien Verfügung“) und `8000-8999` druckt die Liste ebenfalls unter diesem Posten
- 9. Erträge aus Beteiligungen, davon aus verbundenen Unternehmen `7000-7009`
- 10. Erträge aus anderen Wertpapieren und Ausleihungen des Finanzanlagevermögens, davon aus verbundenen Unternehmen `7010-7099`
- 11. sonstige Zinsen und ähnliche Erträge, davon aus verbundenen Unternehmen `7100-7189`
- 12. Abschreibungen auf Finanzanlagen und auf Wertpapiere des Umlaufvermögens `7200-7299`
- 13. Zinsen und ähnliche Aufwendungen, davon an verbundene Unternehmen `7300-7389`
- 14. Steuern vom Einkommen und vom Ertrag `7600-7649` (darin `7600` Körperschaftsteuer, `7608` Solidaritätszuschlag, `7610` Gewerbesteuer)
- 15. Ergebnis nach Steuern: Zwischensumme, kein Konto
- 16. sonstige Steuern `7650-7699`
- 17. Jahresüberschuss/Jahresfehlbetrag: Saldo, kein Konto

Außerhalb der 17 Posten: `7190-7199` und `7390-7399` Verlustübernahme und Gewinnabführung (gesondert auszuweisen, § 277 Abs. 3 Satz 2 HGB); `7700-7799` Ergebnisverwendung nach dem Jahresüberschuss (§ 275 Abs. 4 HGB); `6854` genossenschaftliche Rückvergütung als eigener Posten der Liste (wie im SKR03 `4984`); Klasse 9 Vortragskonten ohne Posten: `9000` und `9001-9007` Saldenvorträge Sachkonten, `9008` Debitoren, `9009` Kreditoren, `9090` Summenvortrag.

### GuV der Kleinstkapitalgesellschaft (§ 275 Abs. 5 HGB)
Zuordnung der Posten des Absatzes 2 nach der MicroBilG-Sicht der Kerntaxonomie 6.9 (steuerliche Sicht, Datei `de-gaap-ci-2025-04-01-shell-fiscal-microbilg.xlsx`, am 26.11.2026 erneut gelesen: Oberpositionen `ismi.netIncome.*` und die Positionen des Gesamtkostenverfahrens darunter); das Gesetz selbst nennt nur die acht Posten. Die Taxonomie ordnet außerdem erhaltene Gewinne aus Gewinngemeinschaft und Gewinnabführung den sonstigen Erträgen und Aufwendungen aus Verlustübernahme (Mutter) den sonstigen Aufwendungen zu; die Verlust- oder Gewinnabführung der Tochter steht dort als eigene Position.

- 1. Umsatzerlöse: Posten 1
- 2. sonstige Erträge: Posten 2 (Erhöhung), 3, 4, 9, 10, 11
- 3. Materialaufwand: Posten 5
- 4. Personalaufwand: Posten 6
- 5. Abschreibungen: Posten 7, 12
- 6. sonstige Aufwendungen: Posten 2 (Verminderung), 8, 13
- 7. Steuern: Posten 14, 16
- 8. Jahresüberschuss/Jahresfehlbetrag

### SKR03: Kontenbereiche je Posten
Lesart: Posten im Wortlaut des Gesetzes wie oben; in Code-Schrift der SKR03-Kontenbereich nach dem DATEV-Kontenrahmen SKR03 2026 (Art.-Nr. 11174, Stand 2026-01-01). Die Liste druckt neben jedem Konto den Posten (Spalten „Bilanz-Posten“ und „GuV-Posten“) und ordnet nach ihrer Fußnote 2 für große Kapitalgesellschaften und das Gesamtkostenverfahren zu. Sie wurde am 24.11.2026 vollständig ausgelesen (Textlage des PDF, Posten je Konto nach der Lage auf der Seite) und an den Bereichsgrenzen am Text nachgelesen. Ein Bereich reicht vom ersten bis zum letzten in der Liste geführten Konto des Postens; Nummern dazwischen ohne Eintrag sind frei oder reserviert. Weil der SKR03 nach Abläufen gliedert (Kontenrahmen SKR03), liegt ein Posten meist in mehreren Bereichen. „(w)“ heißt: Die Liste nennt für den Saldo auf der anderen Seite einen zweiten Posten, siehe „Konten mit wechselnder Bilanzseite“. Maßgeblich bleibt das einzelne Konto im Kontenplan der Gesellschaft.

**Bilanz, Aktivseite (§ 266 Abs. 2 HGB)**

- A. Anlagevermögen `0010-0595`
  - I. Immaterielle Vermögensgegenstände `0010-0048`
    - 1. Selbst geschaffene gewerbliche Schutzrechte und ähnliche Rechte und Werte `0043-0048` (darin `0048` in Entwicklung, in der Liste eine eigene Zeile)
    - 2. entgeltlich erworbene Konzessionen, gewerbliche Schutzrechte und ähnliche Rechte und Werte sowie Lizenzen an solchen Rechten und Werten `0010-0030`
    - 3. Geschäfts- oder Firmenwert `0035`
    - 4. geleistete Anzahlungen `0038-0039`
  - II. Sachanlagen `0050-0499`
    - 1. Grundstücke, grundstücksgleiche Rechte und Bauten einschließlich der Bauten auf fremden Grundstücken `0050-0075`, `0080-0115`, `0140-0149`, `0160-0179`, `0190-0194`
    - 2. technische Anlagen und Maschinen `0200-0280`
    - 3. andere Anlagen, Betriebs- und Geschäftsausstattung `0300-0490` (darin `0480` geringwertige Wirtschaftsgüter, `0485` Sammelposten)
    - 4. geleistete Anzahlungen und Anlagen im Bau `0079`, `0120-0129`, `0150-0159`, `0180-0189`, `0195-0199`, `0290-0299`, `0498-0499`
  - III. Finanzanlagen `0500-0595`
    - 1. Anteile an verbundenen Unternehmen `0500-0504`, `0509`, `0538`
    - 2. Ausleihungen an verbundene Unternehmen `0505-0508`
    - 3. Beteiligungen `0510-0519`
    - 4. Ausleihungen an Unternehmen, mit denen ein Beteiligungsverhältnis besteht `0520-0524`
    - 5. Wertpapiere des Anlagevermögens `0525-0535`
    - 6. sonstige Ausleihungen `0540-0550`, `0590`; `0580-0586` an Gesellschafter; `0570` und `0595` führt die Liste als eigene Posten (Genossenschaftsanteile, Rückdeckungsansprüche)
- B. Umlaufvermögen
  - I. Vorräte
    - 1. Roh-, Hilfs- und Betriebsstoffe `3970-3979`
    - 2. unfertige Erzeugnisse, unfertige Leistungen `7000-7095` (darin `7090` Bauaufträge in Ausführung und `7095` Aufträge in Arbeit, in der Liste eigene Zeilen)
    - 3. fertige Erzeugnisse und Waren `3980-3989`, `7100-7140`
    - 4. geleistete Anzahlungen `1510-1518`; `1722` erhaltene Anzahlungen, offen abgesetzt (§ 268 Abs. 5 Satz 2 HGB)
  - II. Forderungen und sonstige Vermögensgegenstände
    - 1. Forderungen aus Lieferungen und Leistungen `1400-1465` (w), `0996-0999` Wertberichtigungen, `1498-1499`; `1490-1495` gegen Gesellschafter (w); Personenkonten `10000-69999` mit Soll-Saldo
    - 2. Forderungen gegen verbundene Unternehmen `1470-1475` (w), `1478-1479` Wertberichtigungen, `1594-1596` (w)
    - 3. Forderungen gegen Unternehmen, mit denen ein Beteiligungsverhältnis besteht `1480-1485` (w), `1488-1489` Wertberichtigungen, `1597-1599` (w)
    - eigene Posten unter den Forderungen, nicht Teil von 3.: `0830-0838` eingeforderte, noch ausstehende Kapitaleinlagen (§ 272 Abs. 1 Satz 3 HGB), `0839` eingeforderte Nachschüsse (§ 42 Abs. 2 GmbHG)
    - 4. sonstige Vermögensgegenstände `1350-1394` ohne `1354`, `1357`; `1500-1593` ohne `1510-1518`; `1793` Verrechnungskonto geleistete Anzahlungen bei Buchung über das Kreditorenkonto (die Liste druckt „Sonstige Vermögensgegenstände H-Saldo“) (darin `1381-1383`, `1507-1508` gegen Gesellschafter (w), `1539-1549` Steuerforderungen, `1570-1588` Vorsteuer (w)); Personenkonten `70000-99999` mit Soll-Saldo
  - III. Wertpapiere
    - 1. Anteile an verbundenen Unternehmen `1340-1344`
    - 2. sonstige Wertpapiere `1329`, `1348-1349`
  - IV. Kassenbestand, Bundesbankguthaben, Guthaben bei Kreditinstituten und Schecks `1000-1020` (Kasse), `1100-1295` (w)
- C. Rechnungsabgrenzungsposten `0980`, `0984-0986`
- D. Aktive latente Steuern `0983`
- E. Aktiver Unterschiedsbetrag aus der Vermögensverrechnung `1354`, `1357` (w, Gegenposten Rückstellungen)

Für die eigenen Zeilen der Liste (`0048`, `7090`, `7095`) und für die Anzahlungen gilt die Behandlung, die oben unter der SKR04-Aktivseite steht; beide Bäume ordnen gleich zu.

**Bilanz, Passivseite (§ 266 Abs. 3 HGB)**

- A. Eigenkapital `0800-0868` (Kapitalgesellschaft)
  - I. Gezeichnetes Kapital `0800-0809`; `0820` nicht eingeforderte ausstehende Einlagen, offen abgesetzt (§ 272 Abs. 1 Satz 2 HGB); `0819` eigene Anteile
  - II. Kapitalrücklage `0840-0845`
  - III. Gewinnrücklagen
    - 1. gesetzliche Rücklage `0846`
    - 2. Rücklage für Anteile an einem herrschenden oder mehrheitlich beteiligten Unternehmen `0849`
    - 3. satzungsmäßige Rücklagen `0851`
    - 4. andere Gewinnrücklagen `0848`, `0855-0856`
  - IV. Gewinnvortrag/Verlustvortrag `0860-0868` (`0860` Gewinnvortrag vor Verwendung, `0868` Verlustvortrag vor Verwendung; `0865`, `0867` mit dem Zusatz „mit Aufteilung für Kapitalkontenentwicklung“)
  - V. Jahresüberschuß/Jahresfehlbetrag: kein Bestandskonto; Saldo der Erfolgskonten
- B. Rückstellungen `0950-0979`
  - 1. Rückstellungen für Pensionen und ähnliche Verpflichtungen `0950-0954`
  - 2. Steuerrückstellungen `0955-0956`, `0962-0963` (darin `0956` Gewerbesteuer, `0963` Körperschaftsteuer); `0969` Rückstellung für latente Steuern
  - 3. sonstige Rückstellungen `0961`, `0964-0967`, `0970-0979`
- C. Verbindlichkeiten
  - 1. Anleihen, davon konvertibel `0600-0625`
  - 2. Verbindlichkeiten gegenüber Kreditinstituten `0630-0699` (`0630-0690` (w))
  - 3. erhaltene Anzahlungen auf Bestellungen `1710-1721`
  - 4. Verbindlichkeiten aus Lieferungen und Leistungen `1600-1628` (w), `1659`; `1650-1658` gegenüber Gesellschaftern (w); Personenkonten `70000-99999` mit Haben-Saldo
  - 5. Verbindlichkeiten aus der Annahme gezogener Wechsel und der Ausstellung eigener Wechsel `1660-1664` (in der Liste 2026 reserviert, ohne beschriftetes Konto)
  - 6. Verbindlichkeiten gegenüber verbundenen Unternehmen `0700-0710` (w), `1630-1638` (w)
  - 7. Verbindlichkeiten gegenüber Unternehmen, mit denen ein Beteiligungsverhältnis besteht `0715-0725` (w), `1640-1648` (w)
  - 8. sonstige Verbindlichkeiten, davon aus Steuern, davon im Rahmen der sozialen Sicherheit `0730-0799`, `1665-1668`, `1691-1709`, `1725-1759`, `1767-1798` ohne `1793` (darin `0730-0755`, `1665-1668` gegenüber Gesellschaftern, `1736-1759` Steuern, Lohn und soziale Sicherheit, `1767-1794` Umsatzsteuer (w)); Personenkonten `10000-69999` mit Haben-Saldo
- D. Rechnungsabgrenzungsposten `0990-0992`
- E. Passive latente Steuern `0968`

Nicht in § 266 HGB genannt: Sonderposten `0930-0949`. Konten für Einzelunternehmen, Personengesellschaften und Genossenschaften: `0005`, `0810-0815`, `0852`, `0870-0921`, `0989`, `1385-1389`, `1670-1678`, `1800-1999` (Kapitalanteile, Entnahmen und Einlagen, Geschäftsguthaben, Gesellschafterkonten). Die Konten `1760-1766` (noch nicht fällige Umsatzsteuer) ordnet die Liste den Steuerrückstellungen zu, bei Soll-Saldo den sonstigen Vermögensgegenständen. `0853-0854`, `0857-0859` und `0987-0988` sind die Konten mit dem Kennzeichen HB aus der Umstellung auf das BilMoG mit dem Posten „Anfangskapital“ und Fußnote 11; sie werden behandelt wie im SKR04 `2963-2969` (oben).

Eigenkapital außerhalb der Kapitalgesellschaft, wie im Abschnitt „Einzelunternehmen und Personengesellschaften“: Die Konten mit dem Zusatz „nur Einzelunternehmen“ (`0871`, `0881` und die Privatkonten mit Endziffer 1 oder 9 in `1801-1891`) bilden beim Einzelunternehmen einen Posten Eigenkapital (§ 247 Abs. 1 HGB). Die Konten der Personengesellschaft (`0870`, `0880`, `0890-0929`, die Privatkonten mit Endziffer 0 in `1800-1890`, `1900-1999` und in Klasse 9 `9140-9189`, `9400-9886`) haben in diesem Baum noch keinen Posten; die Liste druckt dafür eigene Posten, die erst mit Konten je Gesellschafter und Ergebnisverteilung belegt werden können.

**GuV, Gesamtkostenverfahren (§ 275 Abs. 2 HGB)**

- 1. Umsatzerlöse `8000-8589`, `8607`, `8700-8790`, `8950-8959`, `2750-2752`, `2764`
- 2. Erhöhung oder Verminderung des Bestands an fertigen und unfertigen Erzeugnissen `8960-8980`
- 3. andere aktivierte Eigenleistungen `8990-8994`
- 4. sonstige betriebliche Erträge `2315-2318`, `2504-2520`, `2660-2666`, `2700-2749` ohne `2745`, `2760-2762`, `8590-8649` ohne `8607`, `8820-8949`
- 5. Materialaufwand
  - a) Aufwendungen für Roh-, Hilfs- und Betriebsstoffe und für bezogene Waren `3000-3092`, `3200-3969`, `3990-4099`
  - b) Aufwendungen für bezogene Leistungen `3100-3185`
- 6. Personalaufwand
  - a) Löhne und Gehälter `4100-4129`, `4145-4159`, `4170-4199`
  - b) soziale Abgaben und Aufwendungen für Altersversorgung und für Unterstützung, davon für Altersversorgung `4130-4138`, `4140-4144`, `4160-4169`
- 7. Abschreibungen
  - a) auf immaterielle Vermögensgegenstände des Anlagevermögens und Sachanlagen `4815-4865`
  - b) auf Vermögensgegenstände des Umlaufvermögens, soweit diese die in der Kapitalgesellschaft üblichen Abschreibungen überschreiten `2430-2441`, `4880-4882`, `4892-4893`
- 8. sonstige betriebliche Aufwendungen `2004-2020`, `2150-2176`, `2300-2313`, `2324-2350`, `2380-2408`, `2450-2451`, `2890-2895`, `4139`, `4200-4306`, `4360-4500`, `4520-4810`, `4886-4887`, `4900-4999` ohne `4984`, `8800-8819`; die freien Klassen `5000-5999` und `6000-6999` druckt die Liste ebenfalls unter diesem Posten
- 9. Erträge aus Beteiligungen, davon aus verbundenen Unternehmen `2600-2619`
- 10. Erträge aus anderen Wertpapieren und Ausleihungen des Finanzanlagevermögens, davon aus verbundenen Unternehmen `2620-2649`
- 11. sonstige Zinsen und ähnliche Erträge, davon aus verbundenen Unternehmen `2650-2659`, `2680-2689`, `8650-8660`
- 12. Abschreibungen auf Finanzanlagen und auf Wertpapiere des Umlaufvermögens `4866-4878`
- 13. Zinsen und ähnliche Aufwendungen, davon an verbundene Unternehmen `2100-2149`
- 14. Steuern vom Einkommen und vom Ertrag `2200-2283`, `4320` (darin `2200` Körperschaftsteuer, `2208` Solidaritätszuschlag, `4320` Gewerbesteuer)
- 15. Ergebnis nach Steuern: Zwischensumme, kein Konto
- 16. sonstige Steuern `2285-2289`, `2375`, `4340-4355`, `4510`
- 17. Jahresüberschuss/Jahresfehlbetrag: Saldo, kein Konto

Außerhalb der 17 Posten: `2490-2494` und `2790-2794` Verlustübernahme und Gewinnabführung (§ 277 Abs. 3 Satz 2 HGB); `2480-2485`, `2495-2499`, `2795-2799`, `2840-2870` Ergebnisverwendung nach dem Jahresüberschuss (§ 275 Abs. 4 HGB); `2745` Ertrag aus Kapitalherabsetzung, `2488-2489` steuerlicher Ausgleichsposten und `4984` genossenschaftliche Rückvergütung als eigene Posten der Liste. Auch in der GuV wechseln Konten nach dem Saldo: `2146-2147` (Posten 13, sonst 11) und `2686-2687` (Posten 11, sonst 13).

**Ohne Posten in der Liste**

- Saldenvortrag: `9000` (Sachkonten, Gegenkonto der Eröffnungsbuchungen), `9001-9007`, `9008` (Debitoren), `9009` (Kreditoren) und `9090` (Summenvortrag) haben keinen Posten, wie im SKR04; ihre Salden heben sich nach der Eröffnung auf.
- Klasse 9, `9000-9139`: Saldenvorträge, Summenvortrag und statistische Konten stehen ohne Posten. Ab `9141` stehen Posten an Kapital-, Korrektur- und einzelnen statistischen Konten, vor allem für Personengesellschaften; dieser Teil ist hier nicht im Einzelnen ausgewertet.
- Reservierte Konten (Kennzeichen R, in der Liste ohne Beschriftung), zum Beispiel `0040-0042`, `1300-1328`, `2000-2003`: Sie dürfen nach den Erläuterungen der Liste erst bebucht werden, wenn ihnen eine Funktion zugeteilt wurde; ein Posten ist für sie nicht belegt.
- Nummern, die die Liste nicht führt (zum Beispiel `1021-1099`, `7141-7999`): kein Posten. Ein individuell angelegtes Konto in einer solchen Lücke braucht eine eigene Zuordnung und darf nicht nach seiner Nummer einsortiert werden.
- Die „davon“-Vermerke (aus Steuern, soziale Sicherheit, Altersversorgung, verbundene Unternehmen) zeigt die Liste nicht je Konto, wie beim SKR04.

**Probe: Muster GmbH 2026 mit SKR03-Konten**

Die Summen- und Saldenliste und die zehn Abschlussbuchungen aus dem [Beispiel Muster GmbH 2026](beispiel-muster-gmbh-2026.md) wurden am 24.11.2026 Konto für Konto in SKR03-Nummern übersetzt und mit der Zuordnung dieses Abschnitts neu summiert (Skript in Dezimalrechnung; es liest die Summen- und Saldenliste aus dem Beispieldokument und die Posten je Konto aus der ausgelesenen Liste).

| SKR04 | SKR03 | Posten nach beiden Listen |
|---|---|---|
| `0670`, `0690` | `0480`, `0490` | Aktiva A.II.3 |
| `1200`, `1246` | `1400`, `0998` | Aktiva B.II.1 |
| `1406`, `1407` | `1576`, `1577` | Aktiva B.II.4 oder Passiva C.8 |
| `1800` | `1200` | Aktiva B.IV oder Passiva C.2 |
| `1900` | `0980` | Aktiva C |
| `2900`, `2970` | `0800`, `0860` | Passiva A.I, A.IV |
| `3020`, `3035`, `3040` | `0955`, `0956`, `0963` | Passiva B.2 |
| `3095` | `0977` | Passiva B.3 |
| `3300` | `1600` | Passiva C.4 oder Aktiva B.II.4 |
| `3640` | `1665` | Passiva C.8, gegenüber Gesellschaftern (bei Soll-Saldo Forderung gegen Gesellschafter) |
| `3730` | `1741` | Passiva C.8 |
| `3806`, `3820`, `3837`, `3840` | `1776`, `1780`, `1787`, `1789` | Passiva C.8 oder Aktiva B.II.4 |
| `4336`, `4400` | `8336`, `8400` | GuV 1 |
| `5923` | `3123` | GuV 5 b |
| `6020`, `6024` | `4120`, `4124` | GuV 6 a |
| `6110` | `4130` | GuV 6 b |
| `6220`, `6260` | `4830`, `4855` | GuV 7 a |
| `6310`, `6400`, `6805`, `6815`, `6825`, `6827`, `6837`, `6855`, `6923` | `4210`, `4360`, `4920`, `4930`, `4950`, `4957`, `4964`, `4970`, `2451` | GuV 8 |
| `7320` | `2120` | GuV 13 |
| `7600`, `7608`, `7610` | `2200`, `2208`, `4320` | GuV 14 |

- Übersetzung: Die Paare ergeben sich daraus, dass beide Listen 2026 dasselbe Konto mit derselben Beschriftung führen: bei 39 der 42 Konten wortgleich, bei drei (`1246`, `6260`, `6923`) bis auf Singular oder Plural und ein Füllwort. Bei zwei Beschriftungen gibt es je zwei Konten mit gleichem Text und gleichem Posten (Sammelkonto und Folgekonto); gewählt ist das erste.
- Ergebnis: Alle Posten stimmen auf den Cent mit dem Beispiel überein. Aktiva A.II 3.300,00, B.II 27.800,00, B.IV 84.050,32, C 1.800,00; Passiva A.I 25.000,00, A.IV 10.000,00, B 11.205,99, C 28.550,32; GuV 1 240.000,00, 5 9.000,00, 6 a 132.000,00, 6 b 14.280,00, 7 1.900,00, 8 22.100,00, 13 600,00, 14 17.925,99; Jahresüberschuss 42.194,01, Bilanzsumme 116.950,32.
- Nebenbefund: Das Konto `6020` des Beispiels (Gehälter) steht in der Liste SKR04 2026 und liegt im Bereich für Löhne und Gehälter.

### Kapitalrücklage und eingeforderte Nachschüsse in beiden Kontenrahmen
Aus den Kontenrahmenlisten 2026 (SKR03 Seite 3, SKR04 Seiten 4 und 10), Bezeichnungen wörtlich; am 27.11.2026 gelesen. Die vier Unterkonten der Kapitalrücklage folgen in beiden Listen den vier Nummern des § 272 Abs. 2 HGB und entsprechen einander eins zu eins:

| § 272 Abs. 2 HGB | SKR03 | SKR04 | Bezeichnung SKR03 | Bezeichnung SKR04 |
|---|---|---|---|---|
| allgemein | `0840` | `2920` | Kapitalrücklage | Kapitalrücklage |
| Nr. 1 (Ausgabe von Anteilen über den Nennbetrag) | `0841` | `2925` | Kapitalrücklage durch Ausgabe von Anteilen über Nennbetrag | Kapitalrücklage durch Ausgabe von Anteilen über Nennbetrag |
| Nr. 2 (Schuldverschreibungen für Wandlungs- und Optionsrechte) | `0842` | `2926` | Kapitalrücklage durch Ausgabe von Schuldverschreibungen für Wandlungsrechte und Optionsrechte zum Erwerb von Anteilen | Kapitalrücklage durch Ausgabe von Schuldverschreibungen für Wandlungsrechte und Optionsrechte zum Erwerb von Anteilen |
| Nr. 3 (Zuzahlungen gegen Vorzug) | `0843` | `2927` | Kapitalrücklage durch Zuzahlungen gegen Gewährung eines Vorzugs für Anteile | Kapitalrücklage durch Zuzahlungen gegen Gewährung eines Vorzugs für Anteile |
| Nr. 4 (andere Zuzahlungen in das Eigenkapital) | `0844` | `2928` | Kapitalrücklage durch andere Zuzahlungen in das Eigenkapital | Kapitalrücklage durch Zuzahlungen in das Eigenkapital |
| § 42 Abs. 2 Satz 3 GmbHG | `0845` | `2929` | Nachschusskapital (Gegenkonto 0839) | Nachschusskapital (Gegenkonto 1299) |

Die Bezeichnungen von `0844` und `2928` weichen um das Wort „andere“ ab; der Inhalt ist derselbe (§ 272 Abs. 2 Nr. 4 HGB: „der Betrag von anderen Zuzahlungen, die Gesellschafter in das Eigenkapital leisten“). Alle sechs Konten tragen den Vermerk K (Kapitalkonto) und Fußnote 17 („Das Konto wird in Körperschaftsteuer ausschließlich in die Positionen ‚Eigen-/Nennkapital zum Schluss des vorangegangenen Wirtschaftsjahres‘ übernommen“) und stehen unter dem Posten Passiva A. II. Kapitalrücklage.

**Eingeforderte Nachschüsse (SKR03 `0839`, SKR04 `1299`).** Bezeichnung in beiden Listen „Nachschüsse (Forderungen, Gegenkonto 0845)“ beziehungsweise „(Forderungen, Gegenkonto 2929)“, Posten der Liste „Eingeforderte Nachschüsse“. Gesetz: Das Recht zur Einziehung von Nachschüssen ist zu aktivieren, soweit die Einziehung beschlossen ist und kein Recht zur Befreiung durch Verweisung auf den Geschäftsanteil (Abandon) besteht; der Betrag ist „auf der Aktivseite unter den Forderungen gesondert unter der Bezeichnung ‚Eingeforderte Nachschüsse‘ auszuweisen, soweit mit der Zahlung gerechnet werden kann“, und ein entsprechender Betrag „auf der Passivseite in dem Posten ‚Kapitalrücklage‘ gesondert“ (§ 42 Abs. 2 GmbHG). Daraus für das Programm:

- Bilanz: eigener Posten unter Aktiva B. II. (nach B. II. 3., vor B. II. 4., wie in der Liste), in beiden Kontenrahmen; nicht in B. II. 4. sonstige Vermögensgegenstände. Gegenbuchung auf das Nachschusskapital (`0845` / `2929`) in Passiva A. II., dort gesondert zu zeigen (Vermerk „davon eingefordertes Nachschusskapital“).
- E-Bilanz (Taxonomie 6.9): `bs.ass.currAss.receiv.other.unpaidSupplementaryCalls` („Forderungen und sonstige Vermögensgegenstände, eingeforderte Nachschüsse“), rechnerisch Summand der Forderungen, Anforderung „Rechnerisch notwendig, soweit vorhanden“, Rechtsform Körperschaft. Das Nachschusskapital bleibt in `bs.eqLiab.equity.capRes` (Mussfeld); der Vermerk ist `bs.eqLiab.equity.capRes.cashRequGmbh` („Kapitalrücklage, davon eingefordertes Nachschusskapital (bei GmbH)“), eine Davon-Position ohne Rechenbeziehung.
- Ebenso eingeforderte, noch ausstehende Kapitaleinlagen (SKR03 `0830-0838`, SKR04 `1298`): eigener Posten unter den Forderungen („gesondert auszuweisen und entsprechend zu bezeichnen“, § 272 Abs. 1 Satz 3 HGB), E-Bilanz `bs.ass.currAss.receiv.other.unpaidCapital` („eingeforderte noch ausstehende Kapitaleinlagen“, Mussfeld, Summand der Forderungen).
- Ob ein Nachschuss beschlossen ist, kein Abandonrecht besteht und mit der Zahlung zu rechnen ist, steht nicht in den Büchern: beim ersten Buchen auf `0839` / `1299` fragt das Programm nach dem Gesellschafterbeschluss (Satzung, § 26 GmbHG); ohne Bestätigung bucht es nicht.

### Konten mit wechselnder Bilanzseite
**Was das Gesetz sagt**

- Verrechnungsverbot: Posten der Aktivseite dürfen nicht mit Posten der Passivseite verrechnet werden (§ 246 Abs. 2 Satz 1 HGB). Einzige Ausnahme in der Vorschrift: Vermögen, das dem Zugriff der übrigen Gläubiger entzogen ist und nur Altersversorgungs- oder vergleichbaren langfristigen Verpflichtungen dient, ist mit diesen Schulden zu verrechnen; ein Überhang steht im Aktivposten E (§ 246 Abs. 2 Satz 2 und 3 HGB).
- Einheit ist der einzelne Vermögensgegenstand und die einzelne Schuld: Sie „sind zum Abschlußstichtag einzeln zu bewerten“ (§ 252 Abs. 1 Nr. 3 HGB). Folgerung: Die Forderung gegen einen Geschäftspartner und die Schuld gegenüber einem anderen sind zwei Posten, auch wenn sie in derselben Kontengruppe oder auf demselben Sammelkonto stehen.
- Die Gliederung hat für beide Seiten eigene Posten (§ 266 Abs. 2 und 3 HGB): Guthaben bei Kreditinstituten (Aktiva B.IV) und Verbindlichkeiten gegenüber Kreditinstituten (Passiva C.2); Forderungen aus Lieferungen und Leistungen (B.II.1) und Verbindlichkeiten aus Lieferungen und Leistungen (C.4); sonstige Vermögensgegenstände (B.II.4) und sonstige Verbindlichkeiten (C.8); Forderungen und Verbindlichkeiten gegenüber verbundenen Unternehmen und Beteiligungsunternehmen (B.II.2 und 3, C.6 und 7).
- Offenes Absetzen statt Verrechnen lässt das Gesetz bei erhaltenen Anzahlungen auf Vorräte zu (§ 268 Abs. 5 Satz 2 HGB).
- Gesellschafter: Ausleihungen, Forderungen und Verbindlichkeiten gegenüber Gesellschaftern sind gesondert auszuweisen, im Anhang anzugeben oder beim Posten zu vermerken (§ 42 Abs. 3 GmbHG); gehört ein Betrag zu mehreren Posten, ist die Mitzugehörigkeit zu vermerken (§ 265 Abs. 3 HGB).
- Umsatzsteuer: Die Steuer eines Besteuerungszeitraums ist ein Betrag. Von der berechneten Steuer „sind“ die Vorsteuerbeträge des Zeitraums „abzusetzen“ (§ 16 Abs. 2 Satz 1 UStG); der Unternehmer berechnet „die zu entrichtende Steuer oder den Überschuss, der sich zu seinen Gunsten ergibt“ (§ 18 Abs. 3 Satz 1 UStG), und fällig wird nur der Unterschiedsbetrag zur „Summe der Vorauszahlungen“ (§ 18 Abs. 4 Satz 1 UStG). Für die Voranmeldung gilt dasselbe (§ 18 Abs. 1 Satz 3 UStG).

**Was die Kontenrahmenlisten tun**

Die Listen SKR03 und SKR04 2026 nennen bei solchen Konten zwei Posten, verbunden mit „oder“; der zweite gilt für den Saldo auf der anderen Seite. Die Zuordnung steht am einzelnen Konto, nicht an einer Kontengruppe.

| Sachverhalt | SKR03 | SKR04 | Posten bei Soll-Saldo | Posten bei Haben-Saldo |
|---|---|---|---|---|
| Bank- und Postbankkonten | `1100-1295` | `1700-1895` | Aktiva B.IV | Passiva C.2 |
| Darlehenskonten bei Kreditinstituten | `0630-0690` | `3150-3210` | Aktiva B.IV | Passiva C.2 |
| Debitoren (Personenkonten) | `10000-69999` | `10000-69999` | Aktiva B.II.1 | Passiva C.8 |
| Kreditoren (Personenkonten) | `70000-99999` | `70000-99999` | Aktiva B.II.4 | Passiva C.4 |
| Sachkonten für Forderungen aus Lieferungen und Leistungen | `1400-1465` | `1200-1245` | Aktiva B.II.1 | Passiva C.8 |
| Sachkonten für Verbindlichkeiten aus Lieferungen und Leistungen | `1600-1628` | `3300-3338` | Aktiva B.II.4 | Passiva C.4 |
| Vorsteuer | `1570-1588` | `1400-1436` | Aktiva B.II.4 | Passiva C.8 |
| Umsatzsteuer, Umsatzsteuer-Vorauszahlungen, Umsatzsteuer laufendes Jahr und Vorjahre | `1767-1794` ohne `1793` | `3800-3851` ohne `3810-3816` | Aktiva B.II.4 | Passiva C.8 |
| Umsatzsteuer nicht fällig (Ist-Versteuerung) | `1760-1766` | `3810-3816` | Aktiva B.II.4 | Passiva B.2 (Steuerrückstellungen, so die Listen) |
| Geldtransit | `1360` | `1460` | Aktiva B.II.4 | Passiva C.8 |
| Lohnsteuer, Lohn und soziale Sicherheit | `1736-1759` | `3720-3771` | Aktiva B.II.4 | Passiva C.8 |
| Konten mit Gesellschaftern der GmbH | `1381-1383`, `1490-1495`, `1507-1508`, `0730`, `1650-1658`, `1665-1666` | `1250-1255`, `1307-1309`, `1330-1335`, `3340-3348`, `3510-3511`, `3640-3641` | Forderungen gegen Gesellschafter (Aktiva B.II) | Verbindlichkeiten gegenüber Gesellschaftern (Passiva C) |
| Verbundene Unternehmen und Beteiligungsunternehmen | `1470-1475`, `1480-1485`, `1594-1599`, `0700-0725`, `1630-1648` | `1260-1275`, `1280-1295`, `3400-3480` | Aktiva B.II.2 oder 3 | Passiva C.6 oder 7 |

- Personenkonten: Die Listen schreiben „Sollsalden“ und „Habensalden“ an den Bereich der Debitoren und der Kreditoren. Ein Debitor mit Haben-Saldo (kreditorischer Debitor, etwa nach Überzahlung oder Gutschrift) steht danach unter den sonstigen Verbindlichkeiten, nicht unter den Verbindlichkeiten aus Lieferungen und Leistungen; ein Kreditor mit Soll-Saldo (debitorischer Kreditor) unter den sonstigen Vermögensgegenständen.
- Nicht jedes Konto in diesen Bereichen wechselt. Einzelne sind auf eine Seite festgelegt, zum Beispiel im SKR03 `1542`, `1543`, `1545` (Steuererstattungsansprüche, nur Aktiva) und `1728-1729`, `1767-1768`, `1738-1739`, `1752-1754`, `1758` (nur Passiva), ebenso Unterkonten mit längerer Restlaufzeit (`0731-0755`, `1667-1668`, `1702-1708`); im SKR04 `1420` (nur Aktiva), `3817-3818`, `3831` (nur Passiva) und die Unterkonten mit längerer Restlaufzeit `3514-3519`, `3642-3643`. Bei den Gesellschafterkonten wechselt jeweils das Hauptkonto mit dem Unterkonto bis ein Jahr (SKR04 `3510-3511`, `3640-3641`; SKR03 `1665-1666`), im SKR03 bei `0730` nur das Hauptkonto. Die Grenzen im Einzelnen stehen am Konto in der Liste.
- Wertberichtigungen (SKR03 `0996-0999`, `1478-1479`, `1488-1489`; SKR04 `1246-1249`, `1276-1277`, `1296-1297`) bleiben mit ihrem Haben-Saldo im Forderungsposten: Sie mindern den Wert der Forderung und sind keine Schuld.
- Die Listen selbst kennen keine Gruppenregel.

**Regel**

1. Entschieden wird je Forderung und je Schuld, also je Geschäftspartner und Rechtsverhältnis: bei Debitoren und Kreditoren je Personenkonto, bei Banken je Konto bei dem Kreditinstitut, bei Gesellschaftern je Gesellschafter. Nie je Kontengruppe und nie über den Saldo des Sammelkontos (§ 246 Abs. 2 Satz 1, § 252 Abs. 1 Nr. 3 HGB; so auch die Zuordnung der Listen je Konto und je Personenkonto).
2. Umsatzsteuer gegenüber demselben Finanzamt wird für denselben Besteuerungszeitraum in einem Betrag gezeigt: Umsatzsteuer abzüglich Vorsteuer abzüglich der Vorauszahlungen, als sonstige Verbindlichkeit oder als sonstiger Vermögensgegenstand. Das ist keine Verrechnung zweier Posten, weil das Gesetz nur einen Anspruch je Besteuerungszeitraum kennt (§ 16 Abs. 2, § 18 Abs. 3 und 4 UStG; eigene Folgerung aus dem Wortlaut). Buchhalterisch geschieht das mit dem Abschluss der Umsatzsteuerkonten auf ein Konto, siehe [Abschlussbuchungen](abschlussbuchungen.md).
3. Verschiedene Besteuerungszeiträume (Restschuld des Vorjahrs, Erstattung des laufenden Jahrs) und verschiedene Steuerarten sind verschiedene Ansprüche und bleiben getrennt. Saldierter Ausweis bei Aufrechnungslage (§ 226 Abs. 1 AO, § 387 BGB), bei mehreren Konten bei demselben Kreditinstitut und bei Forderung und Schuld gegenüber demselben Geschäftspartner auf zwei Personenkonten: Würdigung im Einzelfall.
4. Bei Kleinst- und kleinen Kapitalgesellschaften bleibt die Regel dieselbe, auch wenn die Bilanz nur Buchstaben oder römische Zahlen zeigt: Ein kreditorischer Debitor erhöht C. Verbindlichkeiten und damit die Bilanzsumme, die über die Größenklasse mitentscheidet (§ 267 Abs. 4a HGB).

**Umsatzsteuer dem Besteuerungszeitraum zuordnen, solange die Bücher offen sind**

Regel 2 setzt voraus, dass jede Zeile auf den Umsatzsteuerkonten einem Jahr zugeordnet ist. Das Buchungsdatum leistet das nicht: Die Voranmeldung für Dezember wird im alten Jahr gebucht und im Januar bezahlt, eine Erstattung für November kann im Januar eingehen, die Abschlusszahlung für das Vorjahr fällt mitten ins laufende Jahr. Vor dem Abschluss stehen deshalb Beträge mehrerer Jahre auf denselben Konten.

Zuordnungsregel der Software (Grundlage: § 16 Abs. 1 Satz 2 und Abs. 2 Satz 1, § 18 Abs. 1 Satz 1 und 4, Abs. 3 Satz 1 und Abs. 4 Satz 1 UStG):

1. Jede Steuerzeile (Umsatzsteuer, Vorsteuer, Steuer nach § 13b UStG und aus innergemeinschaftlichem Erwerb, Einfuhrumsatzsteuer) gehört zu dem Voranmeldungszeitraum, in dessen Voranmeldung sie erklärt wird, oder zur Jahreserklärung, wenn sie erst dort erklärt wird, und damit zum Kalenderjahr dieses Zeitraums. Den Zeitraum bestimmt die Regel des Steuerschlüssels ([Steuerschlüssel und ihre Kennzahlen](../umsatzsteuer/steuerschluessel-und-kennzahlen.md), Abschnitt „Meldezeitraum je Kennzahl“), nicht das Buchungsdatum und nicht das Belegdatum.
2. Jede Zahlung an das Finanzamt und jede Erstattung gehört zu der Meldung, die sie begleicht: zur Voranmeldung eines bestimmten Zeitraums, zur Jahreserklärung eines bestimmten Jahres, zu einem Bescheid oder zur Sondervorauszahlung eines Jahres ([Dauerfristverlängerung](../umsatzsteuer/dauerfristverlaengerung.md)). Ihr Jahr ist das Jahr dieser Meldung, nicht das Jahr des Zahltags. Die Zahlung für Dezember im Januar mindert die Schuld des alten Jahres; sie ist keine Vorauszahlung des neuen.
3. Am Bilanzstichtag wird je Finanzamt und Kalenderjahr gerechnet: Steuer der Zeilen des Jahres abzüglich Vorsteuer des Jahres abzüglich der dem Jahr zugeordneten Zahlungen zuzüglich der dem Jahr zugeordneten Erstattungen, jeweils soweit bis zum Stichtag geflossen. Das Ergebnis ist eine Schuld (Passiva C.8) oder eine Forderung (Aktiva B.II.4). Die Vorauszahlungen sind keine eigenen Ansprüche, sondern werden auf die Steuer des Jahres angerechnet: Fällig wird nach der Jahreserklärung nur der Unterschiedsbetrag zur „Summe der Vorauszahlungen“ (§ 18 Abs. 4 Satz 1 UStG).
4. Verschiedene Jahre bleiben getrennte Beträge, auch gegenüber demselben Finanzamt (Regel 3 oben). Zusammengefasst wird nur, wenn eine Aufrechnung erklärt oder vom Finanzamt eine Umbuchung mitgeteilt ist; das ist eine Tatsache, die der Nutzer erfasst, kein Rechenergebnis.
5. Ob die Abschlussbuchung der Umsatzsteuerkonten schon gebucht ist, ändert das Ergebnis nicht: Vor dem Abschluss rechnet die Software aus den zugeordneten Zeilen, nach dem Abschluss steht derselbe Betrag auf dem Konto für das laufende Jahr ([Abschlussbuchungen](abschlussbuchungen.md)). Weichen beide ab, ist eine Zeile falsch zugeordnet oder fehlt in einer Voranmeldung.
6. Istversteuerung: Die Steuer einer am Stichtag noch nicht bezahlten Rechnung ist in keinem Jahr entstanden (§ 13 Abs. 1 Nr. 1 Buchst. b, § 16 Abs. 1 Satz 3 UStG). Sie steht auf dem Konto „Umsatzsteuer nicht fällig“ (SKR04 `3810-3816`, SKR03 `1760-1766`), nicht auf dem Umsatzsteuerkonto, geht in die Rechnung nach Nummer 3 nicht ein und steht als Ganzes unter Passiva B.2 (bei Soll-Saldo Aktiva B.II.4). Erst die Umbuchung bei Gutschrift auf das Umsatzsteuerkonto erhält einen Voranmeldungszeitraum, den der Gutschrift. Regel, Prüfung und Beispiel: [Abschlussbuchungen](abschlussbuchungen.md), Abschnitt 8.

Was die Frage der Person bleibt:

- Eine Zahlung oder Erstattung ohne erkennbaren Bezug (kein Zeitraum im Verwendungszweck, Betrag passt zu keiner offenen Meldung), eine Sammelzahlung für mehrere Meldungen und eine vom Finanzamt verrechnete Erstattung. Die Software schlägt nach Betrag und Fälligkeit vor, ordnet aber nicht von selbst zu; bis zur Antwort zeigt sie den Betrag als nicht zugeordnet und rechnet ihn in kein Jahr ein.
- Säumniszuschläge, Verspätungszuschläge und Zinsen sind keine Umsatzsteuer und gehören nicht in diese Rechnung.
- Eine Steuerzeile, die in keiner Voranmeldung steht (nachträglich gebucht, Zeitraum schon übermittelt): Sie gehört in eine berichtigte Voranmeldung oder in die Jahreserklärung; welche, entscheidet die Person ([Berichtigte Voranmeldung](../umsatzsteuer/berichtigte-voranmeldung-und-153-ao.md)).

Beispiel (Muster GmbH, Zahlen aus dem [Beispiel Jahresabschluss](beispiel-muster-gmbh-2026.md)): Summe der Vorauszahlungen 2026 35.416,00, davon bis 31.12.2026 gezahlt 32.000,00 für Januar bis November. Die Voranmeldung Dezember (3.492,00, abzüglich 76,00 aus der berichtigten Voranmeldung September) wird im Januar 2027 gezahlt. Am 31.12.2026: Schuld 2026 = 35.416,00 - 32.000,00 = 3.416,00, Passiva C.8. Die Zahlung von 3.416,00 im Januar 2027 gehört zum Jahr 2026 und gleicht diese Schuld aus; in die Rechnung für 2027 geht sie nicht ein. Nach bloßem Buchungsdatum stünde sie als Vorauszahlung 2027 da und ließe 2026 als offene Schuld und 2027 mit einer zu hohen Anrechnung zurück.

**Beispiel (erfunden, runde Beträge)**

| Konto | Soll-Saldo | Haben-Saldo | Posten |
|---|---:|---:|---|
| Debitor 10001 | 5.000,00 |  | Aktiva B.II.1 |
| Debitor 10002 (Überzahlung) |  | 300,00 | Passiva C.8 |
| Kreditor 70001 |  | 2.000,00 | Passiva C.4 |
| Kreditor 70002 (Gutschrift) | 150,00 |  | Aktiva B.II.4 |
| Bank 1 | 8.000,00 |  | Aktiva B.IV |
| Bank 2 (Kontokorrent) |  | 1.200,00 | Passiva C.2 |
| Umsatzsteuer 2026 |  | 3.800,00 | zusammen mit den zwei folgenden Zeilen |
| Vorsteuer 2026 | 1.300,00 |  | |
| Umsatzsteuer-Vorauszahlungen 2026 | 2.900,00 |  | 3.800,00 - 1.300,00 - 2.900,00 = -400,00: Erstattungsanspruch, Aktiva B.II.4 |
| Umsatzsteuer 2025, Restschuld |  | 250,00 | Passiva C.8 |

Ausweis: B.II.1 5.000,00; B.II.4 550,00 (150,00 + 400,00); B.IV 8.000,00; C.2 1.200,00; C.4 2.000,00; C.8 550,00 (300,00 + 250,00). Aktiva 13.550,00 abzüglich Schulden 3.750,00 gleich 9.800,00, das ist die Summe der zehn Salden. Würde je Kontengruppe saldiert, stünden B.II.1 4.700,00, C.4 1.850,00, B.IV 6.800,00 und eine Umsatzsteuerforderung von 150,00 da: dieselbe Differenz von 9.800,00, aber eine um 1.900,00 zu niedrige Bilanzsumme und kein Ausweis des Kontokorrentkredits.

**Solange eine Buchung keinen Gesellschafter trägt**

Die Regel entscheidet je Person. Trägt eine Buchungszeile nur Konto und Gegenkonto, aber keinen Gesellschafter und keinen Geschäftspartner, dann ist das Konto der einzige Ort, an dem die Person steht. Daraus folgt: ein Konto je Gesellschafter und Funktion und ein Personenkonto je Geschäftspartner. Ein gemeinsames Konto für mehrere Personen lässt die Entscheidung über die Bilanzseite nicht zu.

Was die Listen 2026 dafür bereitstellen:

- Zehnerblöcke je Funktion. Bei den Kapital- und Gesellschafterkonten steht je Funktion ein beschriftetes Konto am Anfang eines Zehnerblocks: SKR04 `2000`, `2010`, `2020`, `2050`, `2060`, `2070`, `2100` und folgende, `2500` und folgende; SKR03 `0870`, `0880`, `0890`, `0900`, `0910`, `0920`, `1800` und folgende, `1900` und folgende; in beiden Listen `9400` bis `9490` und `9810` bis `9850` (Bedeutung im Abschnitt „Einzelunternehmen und Personengesellschaften“).
- Die übrigen Nummern des Blocks sind nicht beschriftet. Bei Gesellschafter-Darlehen, Kommandit-Kapital, Verlustausgleichskonto, den Privatkonten der Teilhafter und den Kapitalkonten der Klasse 9 druckt die Liste sie als reserviert (Kennzeichen „R“), zum Beispiel SKR04 `2021-2029`, `2051-2059`, `2061-2069`, `2071-2079`, `2501-2509`, SKR03 `0891-0899`, `0901-0909`, `0911-0919`, `0921-0929`, `1901-1909`, in beiden `9811-9819`. Bei den Kapital- und Privatkonten der Vollhafter ist die Endziffer 1 das Konto des Einzelunternehmens (Fußnote 22, zum Beispiel `2001`, `2101`; SKR03 `0871`, `1801`); die Endziffern 2 bis 9 führt die Liste dort nicht auf.
- Im SKR04 gibt es für mehrere Privatfunktionen der Vollhafter zwei oder drei gleich beschriftete Blöcke hintereinander (allgemeine Entnahmen `2100`, `2110`, `2120`; Privatsteuern `2150`, `2160`, `2170`; Einlagen `2180`, `2190`); im SKR03 je einen.
- In Klasse 9 stehen statistische Konten „je Gesellschafter“ in derselben Blockform (`9500` bis `9799`, darin `9600` und `9700` für den Namen des Gesellschafters, je mit reservierten Endziffern 1 bis 9).
- Eine Aussage, dass die Endziffer den Gesellschafter bezeichnet oder wie viele Gesellschafter ein Block trägt, enthalten die Listen nicht; die Erläuterungen sagen zu reservierten Konten nur, sie dürften „erst dann bebucht werden, wenn ihnen eine andere Funktion zugeteilt wurde“.
- Für Gesellschafter einer GmbH gibt es keine Blöcke je Person, nur die Konten des Sachverhalts (zum Beispiel SKR04 `3510`, `3640`, `1307`; SKR03 `0730`, `1665`, `1507`, je mit Unterkonten nach Restlaufzeit).

Personenkonten:

- Beide Listen führen Debitoren von `10000` bis `69999` und Kreditoren von `70000` bis `99999`, also fünfstellig neben den vierstelligen Sachkonten.
- Sammelkonten (Kennzeichen „S“): Forderungen aus Lieferungen und Leistungen SKR04 `1200`, SKR03 `1400`; Verbindlichkeiten aus Lieferungen und Leistungen SKR04 `3300`, SKR03 `1600`. Die Nummern unmittelbar dahinter sind reserviert (`1201-1206`, `3301-3303`; SKR03 `1401-1406`, `1601-1603`).
- Für Forderungen und Verbindlichkeiten, die ohne Personenkonto gebucht werden, führen die Listen eigene Sachkonten „ohne Kontokorrent“: SKR04 `1210-1214` und `3310-3333`, SKR03 `1410-1444` und `1610-1623`.
- Saldenvorträge: `9008` für Debitoren, `9009` für Kreditoren, `9000` für Sachkonten (beide Listen).

Was eine Person entscheidet:

- Privat ausgelegt: Ob der Gesellschafter den Betrag erstattet bekommt (dann Verbindlichkeit bis zur Erstattung) oder ob er ihn als Einlage in der Gesellschaft lässt. Das Gesetz gibt den Ersatzanspruch; ob er geltend gemacht wird, ist eine Tatsache, die das Produkt abfragt.
- Konto der Verbindlichkeit aus Aufwendungsersatz gegenüber einem Gesellschafter einer Personengesellschaft: Die Listen führen dafür kein eigenes Konto. In Betracht kommen das Gesellschafter-Darlehen (SKR04 `2020`, SKR03 `0890`; für Kommanditisten `2070`, `0920`), das die Seite wechselt, oder das Privatkonto des Gesellschafters. Welche Konten der Gesellschaftsvertrag als Kapital und welche als Forderung oder Schuld behandelt, beurteilt die steuerliche Beratung.
- Kommanditist: Ob sein Privatkonto Eigenkapital oder Fremdkapital ist, folgt aus dem Gesellschaftsvertrag (§ 264c Abs. 2 HGB trennt Kapitalanteile von Forderungen und Verbindlichkeiten gegenüber Gesellschaftern nach § 264c Abs. 1 HGB); die Beurteilung ist eine Frage an die steuerliche Beratung und wird einmal je Gesellschaft als Stammdatum erfasst.

**Eigenkapital des Einzelunternehmens rechnen**

Eigenkapital am Stichtag = Salden der Kapitalkonten (`2001`, `2011`; SKR03 `0871`, `0881`) + Einlagen - Entnahmen (Salden aller Privatkonten des Jahres) + Jahresergebnis (Saldo der Erfolgskonten). Beispiel (erfunden): Kapital am 01.01. 20.000,00, Einlagen 5.000,00, Entnahmen 30.000,00, Gewinn 40.000,00; Eigenkapital am 31.12. = 20.000,00 + 5.000,00 - 30.000,00 + 40.000,00 = 35.000,00. Probe: Summe der Aktiva abzüglich Schulden und passiver Rechnungsabgrenzung muss denselben Betrag ergeben. Im Folgejahr beginnen die Privatkonten bei null, das Kapital mit 35.000,00 (Bilanzidentität, siehe [Jahreswechsel](jahreswechsel-eroeffnung-und-festschreibung.md)); auf welchem der beiden Kapitalkonten der Vortrag steht, regeln die Listen nicht.

**Was das Produkt aus dieser Zuordnung zeigen kann und was noch nicht**

| Art des Mandanten | Bilanz aus dieser Zuordnung | Stand |
|---|---|---|
| GmbH und UG | Bilanz nach § 266 HGB und GuV nach § 275 HGB in den Formen der Größenklassen | ja |
| Einzelunternehmen, das bilanziert | Bilanz nach § 247 Abs. 1 HGB: Aktivposten, Schulden und Rechnungsabgrenzung nach den Kontenbereichen dieses Dokuments, Eigenkapital als ein Posten mit der Entwicklung Anfangskapital, Einlagen, Entnahmen, Jahresergebnis; GuV in der Staffel des § 275 Abs. 2 HGB als gewählte Form | ja, mit den Kapital- und Privatkonten dieses Abschnitts |
| Einzelunternehmen oder Freiberufler mit Einnahmenüberschussrechnung | keine Bilanz; die Konten speisen die Anlage EÜR | keine Bilanz vorgesehen; ein Bilanzbericht wird für diese Mandanten nicht angeboten |
| offene Handelsgesellschaft, Kommanditgesellschaft und Gesellschaft bürgerlichen Rechts mit natürlicher Person als Vollhafter | Aktivposten und Schulden wie oben; das Eigenkapital nur als ungeteilte Summe aller Kapital- und Privatkonten | noch nicht als Abschluss: Es fehlen die Verteilung des Ergebnisses auf die Gesellschafter (§ 120 HGB), die Kapitalanteile je Gesellschafter nach Verteilung, der Ausweis eines negativen Kapitalanteils und die Sonderregeln für Kommanditisten (§ 169 HGB) |
| GmbH & Co. KG und andere Gesellschaften des § 264a HGB | Aktivposten und Schulden nach § 266 HGB | noch nicht: Die Eigenkapitalgliederung des § 264c Abs. 2 HGB braucht die Kapitalanteile je Gesellschafter, die Trennung von Vollhaftern und Kommanditisten und die Einzahlungsverpflichtungen |

- Steuerlich kommen bei Personengesellschaften Sonder- und Ergänzungsbilanzen und die Feststellungserklärung hinzu ([Feststellungserklärung der Personengesellschaft](feststellungserklaerung-personengesellschaft.md)); beides ist aus dieser Zuordnung nicht herleitbar.
- Voraussetzung für die Zeilen mit „noch nicht“ ist mindestens ein Konto je Gesellschafter und Funktion (Abschnitt „Solange eine Buchung keinen Gesellschafter trägt“) und eine gespeicherte Regel der Ergebnisverteilung; die Regel selbst kommt aus dem Gesellschaftsvertrag und ist eine Eingabe, kein Rechenergebnis.

### Rechenregeln
1. **Summe Aktiva gleich Summe Passiva.** Folge der doppelten Buchführung; die Bilanz steht in Kontoform (§ 266 Abs. 1 Satz 1 HGB). Prüfbar: Summe aller Kontensalden gleich null.
2. **Jahresergebnis.** GuV-Posten 17 gleich Passivposten A.V. Rechnung: 15 = 1 ± 2 + 3 + 4 - 5 - 6 - 7 - 8 + 9 + 10 + 11 - 12 - 13 - 14; 17 = 15 - 16. Rohergebnis = 1 ± 2 + 3 + 4 - 5. Die Vorzeichen sind Rechenfolge der Staffel, nicht Gesetzeswortlaut.
3. **Eigenkapital** = A.I + A.II + A.III + A.IV + A.V, Verlustvortrag und Jahresfehlbetrag negativ. Ohne Einlagen, Ausschüttungen und Rücklagenbewegungen gilt: Eigenkapital am Ende minus Eigenkapital am Anfang gleich Jahresergebnis.
4. **Gewinnvortrag.** Das Jahresergebnis des Vorjahrs geht mit dem Verwendungsbeschluss in A.IV, in Gewinnrücklagen oder an die Gesellschafter (§ 29 GmbHG). Bilanz nach teilweiser Ergebnisverwendung: statt A.IV und A.V der Posten „Bilanzgewinn/Bilanzverlust“ (§ 268 Abs. 1 Satz 2 HGB); Rücklagenbewegungen stehen in der GuV erst nach Posten 17 (§ 275 Abs. 4 HGB). UG: Pflichtrücklage nach § 5a Abs. 3 GmbHG in A.III.1 (`2930`, SKR03 `0846`), Einstellung über `7765` (SKR03 `2496`); Buchung, Bemessungsgrundlage und Bilanzgewinn in den [Abschlussbuchungen](abschlussbuchungen.md), Abschnitt 10. Konto des Vorjahresergebnisses bis zum Beschluss: [Jahreswechsel](jahreswechsel-eroeffnung-und-festschreibung.md), Abschnitt „Ergebnisvortrag bis zum Verwendungsbeschluss: Konten und Eröffnungsbuchung“.
5. **Nicht durch Eigenkapital gedeckter Fehlbetrag.** Ist das Eigenkapital rechnerisch negativ, steht der Betrag am Schluss der Aktivseite (§ 268 Abs. 3 HGB). Er zählt nicht zur Bilanzsumme für die Größenklasse (§ 267 Abs. 4a Satz 2 HGB).
6. **Saldoabhängige Konten.** Der Kontenrahmen ordnet viele Konten zwei Posten zu („oder“): Bankkonten (SKR04 `1700-1895`, SKR03 `1100-1295`) mit Haben-Saldo gehören zu C.2, Steuer- und Verrechnungskonten wechseln zwischen B.II.4 und C.8. Posten der Aktiv- und Passivseite dürfen nicht verrechnet werden (§ 246 Abs. 2 Satz 1 HGB). Entschieden wird je Forderung und Schuld (je Personenkonto, je Bankkonto), nicht je Kontengruppe; die Umsatzsteuer eines Besteuerungszeitraums ist ein Betrag, zugeordnet nach der Meldung und nicht nach dem Buchungsdatum. Regel, Quellen und Beispiel im Abschnitt „Konten mit wechselnder Bilanzseite“. Einzelne Konten je Funktion für beide Kontenrahmen: [Konten je Funktion in SKR04 und SKR03](../accounting/konten-je-funktion-skr03-skr04.md).
7. **Vermerke.** Vorjahresbetrag zu jedem Posten (§ 265 Abs. 2 Satz 1 HGB); Leerposten entfallen, außer im Vorjahr stand dort ein Betrag (§ 265 Abs. 8 HGB). Forderungen mit Restlaufzeit über einem Jahr und Verbindlichkeiten bis zu einem Jahr und über einem Jahr sind „bei jedem gesondert ausgewiesenen Posten“ zu vermerken (§ 268 Abs. 4 Satz 1, Abs. 5 Satz 1 HGB). Posten gegenüber Gesellschaftern: gesonderter Ausweis, Anhangangabe oder Vermerk (§ 42 Abs. 3 GmbHG).
8. **Anlagenspiegel.** Entwicklung des Anlagevermögens im Anhang (§ 284 Abs. 3 HGB); kleine Kapitalgesellschaften sind befreit (§ 288 Abs. 1 Nr. 1 HGB), Kleinst ohne Anhang ebenso. Steuerlich wird der Anlagenspiegel für Wirtschaftsjahre, die nach dem 31.12.2027 beginnen, Teil der Übermittlung (§ 5b Abs. 1 Satz 1, § 52 Abs. 11 Satz 3 EStG).
9. **Latente Steuern.** Kleine Kapitalgesellschaften sind von § 274 HGB befreit (§ 274a Nr. 4 HGB); Aktivposten D und Passivposten E bleiben dann leer.

## Rechtsgrundlagen
- § 246 Abs. 2 HGB: „Posten der Aktivseite dürfen nicht mit Posten der Passivseite, Aufwendungen nicht mit Erträgen, Grundstücksrechte nicht mit Grundstückslasten verrechnet werden. Vermögensgegenstände, die dem Zugriff aller übrigen Gläubiger entzogen sind und ausschließlich der Erfüllung von Schulden aus Altersversorgungsverpflichtungen oder vergleichbaren langfristig fälligen Verpflichtungen dienen, sind mit diesen Schulden zu verrechnen“; Satz 3: Übersteigt der Zeitwert die Schulden, „ist der übersteigende Betrag unter einem gesonderten Posten zu aktivieren.“
- § 252 Abs. 1 Nr. 3 HGB: „Die Vermögensgegenstände und Schulden sind zum Abschlußstichtag einzeln zu bewerten.“
- § 265 Abs. 3 HGB: „Fällt ein Vermögensgegenstand oder eine Schuld unter mehrere Posten der Bilanz, so ist die Mitzugehörigkeit zu anderen Posten bei dem Posten, unter dem der Ausweis erfolgt ist, zu vermerken oder im Anhang anzugeben, wenn dies zur Aufstellung eines klaren und übersichtlichen Jahresabschlusses erforderlich ist.“
- § 268 Abs. 5 Satz 2 HGB: „Erhaltene Anzahlungen auf Bestellungen sind, soweit Anzahlungen auf Vorräte nicht von dem Posten ‚Vorräte‘ offen abgesetzt werden, unter den Verbindlichkeiten gesondert auszuweisen.“
- § 42 Abs. 3 GmbHG: „Ausleihungen, Forderungen und Verbindlichkeiten gegenüber Gesellschaftern sind in der Regel als solche jeweils gesondert auszuweisen oder im Anhang anzugeben; werden sie unter anderen Posten ausgewiesen, so muß diese Eigenschaft vermerkt werden.“
- § 16 Abs. 2 Satz 1 UStG: „Von der nach Absatz 1 berechneten Steuer sind vorbehaltlich des § 18 Absatz 9 Satz 3 die in den Besteuerungszeitraum fallenden, nach § 15 abziehbaren Vorsteuerbeträge abzusetzen.“
- § 18 Abs. 4 Satz 1 UStG: „Berechnet der Unternehmer die zu entrichtende Steuer oder den Überschuss in der Steueranmeldung für das Kalenderjahr abweichend von der Summe der Vorauszahlungen, so ist der Unterschiedsbetrag zugunsten des Finanzamts einen Monat nach dem Eingang der Steueranmeldung fällig“.
- § 226 Abs. 1 AO: „Für die Aufrechnung mit Ansprüchen aus dem Steuerschuldverhältnis sowie für die Aufrechnung gegen diese Ansprüche gelten sinngemäß die Vorschriften des bürgerlichen Rechts, soweit nichts anderes bestimmt ist.“ § 387 BGB: Aufrechnung, wenn zwei Personen einander gleichartige Leistungen schulden, „sobald er die ihm gebührende Leistung fordern und die ihm obliegende Leistung bewirken kann“.
- Kontenrahmenlisten SKR03 und SKR04 2026, Abschnitt „Personenkonten“: Debitoren `10000-69999` mit „Sollsalden“ beim Posten Forderungen aus Lieferungen und Leistungen, mit „Habensalden“ beim Posten sonstige Verbindlichkeiten; Kreditoren `70000-99999` mit „Habensalden“ beim Posten Verbindlichkeiten aus Lieferungen und Leistungen, mit „Sollsalden“ beim Posten sonstige Vermögensgegenstände. Fußnote 2 beider Listen: „Bilanz- und GuV-Posten: Auswertung für große Kapitalgesellschaften, GuV-Gesamtkostenverfahren.“
- § 242 Abs. 1 Satz 1 HGB: Der Kaufmann hat „für den Schluß eines jeden Geschäftsjahrs einen das Verhältnis seines Vermögens und seiner Schulden darstellenden Abschluß (Eröffnungsbilanz, Bilanz) aufzustellen“. Abs. 3: „Die Bilanz und die Gewinn- und Verlustrechnung bilden den Jahresabschluß.“ Abs. 4 Satz 1: „Die Absätze 1 bis 3 sind auf Einzelkaufleute im Sinn des § 241a nicht anzuwenden.“
- § 241a Satz 1 HGB: Einzelkaufleute, die an zwei aufeinander folgenden Abschlussstichtagen „nicht mehr als jeweils 800 000 Euro Umsatzerlöse und jeweils 80 000 Euro Jahresüberschuss aufweisen, brauchen die §§ 238 bis 241 nicht anzuwenden“.
- § 247 Abs. 1 HGB: „In der Bilanz sind das Anlage- und das Umlaufvermögen, das Eigenkapital, die Schulden sowie die Rechnungsabgrenzungsposten gesondert auszuweisen und hinreichend aufzugliedern.“
- § 264a Abs. 1 HGB: Die Vorschriften für Kapitalgesellschaften „sind auch anzuwenden auf offene Handelsgesellschaften und Kommanditgesellschaften, bei denen nicht wenigstens ein persönlich haftender Gesellschafter 1. eine natürliche Person oder 2. eine offene Handelsgesellschaft, Kommanditgesellschaft oder andere Personengesellschaft mit einer natürlichen Person als persönlich haftendem Gesellschafter ist“.
- § 264c Abs. 2 Satz 1 bis 3 HGB: „§ 266 Abs. 3 Buchstabe A ist mit der Maßgabe anzuwenden, dass als Eigenkapital die folgenden Posten gesondert auszuweisen sind: I. Kapitalanteile II. Rücklagen III. Gewinnvortrag/Verlustvortrag IV. Jahresüberschuss/Jahresfehlbetrag. Anstelle des Postens ‚Gezeichnetes Kapital‘ sind die Kapitalanteile der persönlich haftenden Gesellschafter auszuweisen; sie dürfen auch zusammengefasst ausgewiesen werden. Der auf den Kapitalanteil eines persönlich haftenden Gesellschafters für das Geschäftsjahr entfallende Verlust ist von dem Kapitalanteil abzuschreiben.“ Satz 6: Die Sätze 2 bis 5 gelten für die Einlagen von Kommanditisten entsprechend, „wobei diese insgesamt gesondert gegenüber den Kapitalanteilen der persönlich haftenden Gesellschafter auszuweisen sind“. Abs. 3 Satz 1: „Das sonstige Vermögen der Gesellschafter (Privatvermögen) darf nicht in die Bilanz und die auf das Privatvermögen entfallenden Aufwendungen und Erträge dürfen nicht in die Gewinn- und Verlustrechnung aufgenommen werden.“
- § 120 HGB: Die geschäftsführungsbefugten Gesellschafter sind „zur Aufstellung des Jahresabschlusses (§ 242 Absatz 3) verpflichtet. Sie haben dabei für jeden Gesellschafter nach Maßgabe von § 709 Absatz 3 des Bürgerlichen Gesetzbuchs den Anteil am Gewinn oder Verlust zu ermitteln.“ Abs. 2: „Der einem Gesellschafter zukommende Gewinn wird dem Kapitalanteil des Gesellschafters zugeschrieben; der auf einen Gesellschafter entfallende Verlust wird davon abgeschrieben.“ § 169 Abs. 1 HGB: Der Kommanditist kann die Auszahlung des Gewinns nicht fordern, „soweit sein Kapitalanteil durch den ihm zugewiesenen Verlust unter den auf die vereinbarte Einlage geleisteten Betrag herabgemindert ist“.
- § 4 Abs. 1 Satz 1 EStG: „Gewinn ist der Unterschiedsbetrag zwischen dem Betriebsvermögen am Schluss des Wirtschaftsjahres und dem Betriebsvermögen am Schluss des vorangegangenen Wirtschaftsjahres, vermehrt um den Wert der Entnahmen und vermindert um den Wert der Einlagen.“ Abs. 3 Satz 1: Steuerpflichtige, die nicht verpflichtet sind, Bücher zu führen und Abschlüsse zu machen, und es auch nicht tun, „können als Gewinn den Überschuss der Betriebseinnahmen über die Betriebsausgaben ansetzen“.
- Kontenrahmenlisten SKR03 und SKR04 2026: Kapital- und Privatkonten mit den Posten „Anfangskapital“, „Entnahmen“, „Kapitalanteil der persönlich haftenden Gesellschafter“, „Kapitalanteile der Kommanditisten“, „Verbindlichkeiten gegenüber Kommanditisten oder Forderungen gegen Kommanditisten“ (SKR04 Seiten 6 bis 9 und 30 bis 34, SKR03 Seiten 4, 11, 12 und 30 bis 34); Fußnote 22: „Ab dem Buchungsjahr 2019 dürfen die Konten nur noch für Einzelunternehmer verwendet werden“; Erläuterung zum Kennzeichen „R“: „Diese Konten dürfen erst dann bebucht werden, wenn ihnen eine andere Funktion zugeteilt wurde.“
- § 265 Abs. 5 HGB: „Eine weitere Untergliederung der Posten ist zulässig; dabei ist jedoch die vorgeschriebene Gliederung zu beachten. Neue Posten und Zwischensummen dürfen hinzugefügt werden, wenn ihr Inhalt nicht von einem vorgeschriebenen Posten gedeckt wird.“ § 255 Abs. 2a Satz 1 HGB: „Herstellungskosten eines selbst geschaffenen immateriellen Vermögensgegenstands des Anlagevermögens sind die bei dessen Entwicklung anfallenden Aufwendungen nach Absatz 2.“
- § 16 Abs. 1 Satz 2 UStG: „Besteuerungszeitraum ist das Kalenderjahr.“ § 18 Abs. 1 Satz 1 UStG: Der Unternehmer hat „bis zum zehnten Tag nach Ablauf jedes Voranmeldungszeitraums eine Voranmeldung“ zu übermitteln, „in der er die Steuer für den Voranmeldungszeitraum (Vorauszahlung) selbst zu berechnen hat“; Satz 4: „Die Vorauszahlung ist am zehnten Tag nach Ablauf des Voranmeldungszeitraums fällig und bis dahin vom Unternehmer zu entrichten.“ § 18 Abs. 3 Satz 1 UStG: Für das Kalenderjahr ist eine Steuererklärung zu übermitteln, in der der Unternehmer „die zu entrichtende Steuer oder den Überschuss, der sich zu seinen Gunsten ergibt, nach § 16 Absatz 1 bis 4 und § 17 selbst zu berechnen hat (Steueranmeldung)“.
- Kontenrahmenlisten SKR04 und SKR03 2026, eigene Zeilen ohne gesetzlichen Posten: „In der Entwicklung befindliche immaterielle Vermögensgegenstände“ (SKR04 Seite 1 an `0148`, SKR03 Seite 1 an `0048`), „In Ausführung befindliche Bauaufträge“ und „In Arbeit befindliche Aufträge“ (SKR04 Seite 3 an `1090-1094` und `1095-1099`, SKR03 Seite 26 an `7090` und `7095`), „Erhaltene Anzahlungen auf Bestellungen (von Vorräten offen abgesetzt)“ (SKR04 Seite 3 an `1190`, SKR03 Seite 10 an `1722`).
- § 266 Abs. 1 Satz 3 HGB: Kleine Kapitalgesellschaften „brauchen nur eine verkürzte Bilanz aufzustellen, in die nur die in den Absätzen 2 und 3 mit Buchstaben und römischen Zahlen bezeichneten Posten gesondert und in der vorgeschriebenen Reihenfolge aufgenommen werden“. Satz 4: Kleinstkapitalgesellschaften nur die „mit Buchstaben bezeichneten Posten“.
- § 275 Abs. 5 HGB: Kleinstkapitalgesellschaften „können anstelle der Staffelungen nach den Absätzen 2 und 3 die Gewinn- und Verlustrechnung wie folgt darstellen: 1. Umsatzerlöse, 2. sonstige Erträge, 3. Materialaufwand, 4. Personalaufwand, 5. Abschreibungen, 6. sonstige Aufwendungen, 7. Steuern, 8. Jahresüberschuss/Jahresfehlbetrag.“
- § 276 Satz 1 HGB: Kleine und mittelgroße Kapitalgesellschaften „dürfen die Posten § 275 Abs. 2 Nr. 1 bis 5 oder Abs. 3 Nr. 1 bis 3 und 6 zu einem Posten unter der Bezeichnung ‚Rohergebnis‘ zusammenfassen“.
- § 268 Abs. 3 HGB: „Ist das Eigenkapital durch Verluste aufgebraucht und ergibt sich ein Überschuß der Passivposten über die Aktivposten, so ist dieser Betrag am Schluß der Bilanz auf der Aktivseite gesondert unter der Bezeichnung ‚Nicht durch Eigenkapital gedeckter Fehlbetrag‘ auszuweisen.“
- § 267 Abs. 4a HGB: „Die Bilanzsumme setzt sich aus den Posten zusammen, die in den Buchstaben A bis E des § 266 Absatz 2 aufgeführt sind. Ein auf der Aktivseite ausgewiesener Fehlbetrag (§ 268 Absatz 3) wird nicht in die Bilanzsumme einbezogen.“
- § 277 Abs. 1 HGB: Umsatzerlöse sind Erlöse aus Verkauf, Vermietung oder Verpachtung von Produkten und aus Dienstleistungen „nach Abzug von Erlösschmälerungen und der Umsatzsteuer“.
- § 42 Abs. 1 GmbHG: In der Bilanz „ist das Stammkapital als gezeichnetes Kapital auszuweisen“.
- § 288 Abs. 1 Nr. 1 HGB: Kleine Kapitalgesellschaften brauchen unter anderem die Angaben nach „§ 284 Absatz 2 Nummer 3, Absatz 3“ nicht zu machen.

## Anwendung
- Software rendert einen Baum mit drei Ebenen und blendet je Größenklasse Ebenen aus; die Summen der tieferen Ebene werden hochgerechnet, nie gesondert erfasst.
- Ein durchgerechnetes Beispiel beider Formen steht in [Beispiel Muster GmbH 2026](beispiel-muster-gmbh-2026.md): Posten 6 a enthält dort das Geschäftsführergehalt und das Gehalt der Angestellten (132.000,00), Posten 6 b die Arbeitgeberanteile und Umlagen (14.280,00), hergeleitet im Beispiel Lohnabrechnung.
- Für die E-Bilanz gilt eine eigene, tiefere Gliederung (Taxonomie); dieses Dokument bildet nur die handelsrechtliche Gliederung ab, siehe [E-Bilanz übermitteln](../playbooks/e-bilanz-uebermittlung.md).

## Quellen
- DATEV eG, Kontenrahmenlisten 2026 SKR03 (Art.-Nr. 11174) Seite 3 (`0830`-`0845`, Fußnote 17) und SKR04 (Art.-Nr. 11175) Seiten 4 (`1298`, `1299`) und 10 (`2920`-`2929`), Stand 2026-01-01, https://www.datev.de/content/dam/markenassets/themen-und-produktgruppen/zielgruppen/mandant/unternehmer/branche/bau/11174%20SKR03%20BilrUg.pdf und https://www.datev.de/content/dam/markenassets/themen-und-produktgruppen/zielgruppen/mandant/unternehmer/branche/bau/11175%20SKR04%20BilrUg.pdf, Textlage am 27.11.2026 gelesen
- § 42 GmbHG, https://www.gesetze-im-internet.de/gmbhg/__42.html, und § 272 Abs. 1 und 2 HGB, https://www.gesetze-im-internet.de/hgb/__272.html, abgerufen am 27.11.2026
- Kerntaxonomie 6.9 (de-gaap-ci-2025-04-01: Label-, Präsentations-, Rechen- und steuerliche Referenz-Linkbase), https://www.esteuer.de/download/taxonomie_20250618/german-gaap-taxonomy-v6.9-2025-04-01-xbrl.zip, am 27.11.2026 maschinell gelesen (Positionen `unpaidSupplementaryCalls`, `unpaidCapital`, `capRes.cashRequGmbh`)
- HGB §§ 246, 265, 266, 267, 267a, 268, 272, 274a, 275, 276, 277, 284, 288, URL-Muster https://www.gesetze-im-internet.de/hgb/__266.html (Zahl durch die Paragrafennummer ersetzen), abgerufen am 23.11.2026; §§ 246, 252, 265, 266, 268, 275 erneut abgerufen am 24.11.2026
- HGB §§ 120, 169, 241a, 242, 247, 264a, 264c, 266, 275, URL-Muster https://www.gesetze-im-internet.de/hgb/__247.html (Zahl durch die Paragrafennummer ersetzen), abgerufen am 24.11.2026 (für den Abschnitt „Einzelunternehmen und Personengesellschaften“)
- EStG § 4, https://www.gesetze-im-internet.de/estg/__4.html, abgerufen am 24.11.2026
- HGB §§ 248, 255, 265, 268, URL-Muster https://www.gesetze-im-internet.de/hgb/__265.html, und UStG §§ 16, 18, https://www.gesetze-im-internet.de/ustg_1980/__16.html und https://www.gesetze-im-internet.de/ustg_1980/__18.html, erneut abgerufen am 24.11.2026 (für die eigenen Zeilen der Listen und die Zuordnung der Umsatzsteuer zum Besteuerungszeitraum)
- GmbHG §§ 5a, 29, 42, URL-Muster https://www.gesetze-im-internet.de/gmbhg/__42.html, abgerufen am 23.11.2026; § 42 erneut abgerufen am 24.11.2026
- UStG §§ 16, 18, https://www.gesetze-im-internet.de/ustg_1980/__16.html und https://www.gesetze-im-internet.de/ustg_1980/__18.html, abgerufen am 24.11.2026
- AO § 226, https://www.gesetze-im-internet.de/ao_1977/__226.html, und BGB § 387, https://www.gesetze-im-internet.de/bgb/__387.html, abgerufen am 24.11.2026
- EStG §§ 5b, 52, https://www.gesetze-im-internet.de/estg/__5b.html und https://www.gesetze-im-internet.de/estg/__52.html, abgerufen am 23.11.2026
- DATEV eG, DATEV-Kontenrahmen 2026, Dok.-Nr. 0907817, https://www.datev.de/hilfe/0907817, darin „DATEV-Kontenrahmen SKR04, Art.-Nr. 11175“ (Herausgeberquelle des SKR04, 40 Seiten, Stand 2026-01-01), https://wissensplattform.apps.datev.de/api/amr/knowledge-common/v1/entities/st9007264373232651_de.pdf, abgerufen am 23.11.2026 (PDF nur innerhalb einer Browser-Sitzung der Hilfeseite abrufbar)
- DATEV eG, „DATEV-Kontenrahmen nach dem Bilanzrichtlinie-Umsetzungsgesetz, Standardkontenrahmen - Prozessgliederungsprinzip (SKR 03), Gültig für 2026“, Art.-Nr. 11174, Stand 2026-01-01, 40 Seiten (Kontenteil Seiten 1 bis 36, Erläuterungen Seite 37), https://www.datev.de/content/dam/markenassets/themen-und-produktgruppen/zielgruppen/mandant/unternehmer/branche/bau/11174%20SKR03%20BilrUg.pdf, abgerufen am 24.11.2026 (Spalten „Bilanz-Posten“ und „GuV-Posten“ je Konto)
- DATEV eG, „DATEV-Kontenrahmen nach dem Bilanzrichtlinie-Umsetzungsgesetz, Standardkontenrahmen - Abschlussgliederungsprinzip (SKR 04), Gültig für 2026“, Art.-Nr. 11175, Stand 2026-01-01, https://www.datev.de/content/dam/markenassets/themen-und-produktgruppen/zielgruppen/mandant/unternehmer/branche/bau/11175%20SKR04%20BilrUg.pdf, abgerufen am 24.11.2026 (ausgewertet für die wechselnden Konten, die Personenkonten und die Kontenbeschriftungen der Probe)
- Dieselben zwei Kontenrahmenlisten 2026 (Art.-Nr. 11174 und 11175, URLs wie vor), erneut abgerufen am 24.11.2026 für die Kapital-, Privat- und Gesellschafterkonten, die Klasse 9 ab `9140`, die Sammelkonten und Personenkonten und die Konten `3810-3816`
- DATEV eG, Hilfe-Dokumente „Kapitalkontenentwicklung (KKE): Übersicht der Konten“, Dok.-Nr. 1029158, https://help-center.apps.datev.de/documents/1029158, und „Personengesellschaft: Kapitalkontenentwicklung (KKE)“, Dok.-Nr. 1029256, https://help-center.apps.datev.de/documents/1029256, Abrufversuch am 24.11.2026 ohne Inhalt (die Seiten laden ihren Text nur im Browser; auch dort erschien nur der Rahmen mit Inhaltsverzeichnis); nicht ausgewertet
- DATEV eG, „DATEV-Kontenrahmen SKR04 E-Bilanz für Kapitalgesellschaft, Art.-Nr. 19643“, gültig für 2026, PDF-Link auf derselben Hilfeseite https://www.datev.de/hilfe/0907817, abgerufen am 23.11.2026 (für die Zuordnung der Konten 4600 bis 4689)
- esteuer.de, Kerntaxonomie 6.9, Datei de-gaap-ci-2025-04-01-shell-fiscal-microbilg.xlsx aus https://www.esteuer.de/download/taxonomie_20250618/de-gaap-ci-2025-04-01-shell-fiscal.zip, abgerufen am 23.11.2026
- BGB § 716, https://www.gesetze-im-internet.de/bgb/__716.html, und § 721, https://www.gesetze-im-internet.de/bgb/__721.html; HGB § 105, https://www.gesetze-im-internet.de/hgb/__105.html, § 126, https://www.gesetze-im-internet.de/hgb/__126.html, § 161, https://www.gesetze-im-internet.de/hgb/__161.html, § 264c, https://www.gesetze-im-internet.de/hgb/__264c.html; PartGG § 1, https://www.gesetze-im-internet.de/partgg/__1.html, und § 8, https://www.gesetze-im-internet.de/partgg/__8.html; abgerufen am 24.11.2026 (für den Abschnitt „Privat ausgelegt, Einlage und Entnahme bei der Personengesellschaft“; die Privatkonten der Listen SKR04 Seiten 7 bis 9, 32, 33 und SKR03 Seiten 11, 12)
- Dieselben zwei Kontenrahmenlisten 2026 (Art.-Nr. 11174 und 11175, URLs wie vor), erneut abgerufen am 24.11.2026 für die Konten des Gewinn- und Verlustvortrags und der gesetzlichen Rücklage (SKR04 Seiten 10 und 29, SKR03 Seiten 3, 4, 16 und 18)
- § 13 Abs. 1 Nr. 1 Buchst. b und § 16 Abs. 1 Satz 3 UStG (Istversteuerung, Nummer 6 der Zuordnungsregel), https://www.gesetze-im-internet.de/ustg_1980/__13.html und https://www.gesetze-im-internet.de/ustg_1980/__16.html, abgerufen am 25.11.2026
- Dieselben zwei Kontenrahmenlisten 2026 (Art.-Nr. 11174 und 11175, URLs wie oben), erneut abgerufen am 26.11.2026 (Stand 2026-01-01); Posten je Konto nach der Textlage ausgelesen für die Bäume beider Kontenrahmen, die Konten mit wechselnder Bilanzseite, die Kapital- und Privatkonten, die Konten mit dem Kennzeichen HB (Posten „Anfangskapital“, Fußnote 11) und die Erläuterungen zu den Kennzeichen (Seite 37)
- esteuer.de, Kerntaxonomie 6.9, Datei de-gaap-ci-2025-04-01-shell-fiscal-microbilg.xlsx aus https://www.esteuer.de/download/taxonomie_20250618/de-gaap-ci-2025-04-01-shell-fiscal.zip, erneut abgerufen am 26.11.2026 (für die Kurzstaffel der Kleinstkapitalgesellschaft)
- BGB § 708, https://www.gesetze-im-internet.de/bgb/__708.html, abgerufen am 26.11.2026 (Gestaltungsfreiheit für §§ 708 bis 718 BGB); HGB §§ 105, 120, 126, 161, 169, 264a, 264c, 268, BGB §§ 716, 721, PartGG §§ 1, 8, EStG § 4, UStG §§ 13, 16, 18, URL-Muster wie oben, erneut abgerufen am 26.11.2026
