---
type: Recherche
title: Zahlungsabgleich und offene Posten
description: Buchhalterische Sicht auf Zahlungen, was ein offener Posten ist (Forderung, Verbindlichkeit), Ausgleich durch Zahlung, Teilzahlung, Sammelzahlung mehrerer Rechnungen, Bankentgelte, Überzahlung, Skonto in Grundzügen, was die Voranmeldung bei Istversteuerung aus einer Zahlung braucht, Verrechnungskonten für Zahlungsdienstleister in Grundzügen, Fristen der GoBD für bare und unbare Geschäftsvorfälle mit Randziffern, Buchungssätze nach Kontenbezeichnung und ein centgenaues Beispiel der Muster GmbH; öffnen, bevor Bankumsätze gebucht, Rechnungen ausgeglichen oder ein Abgleich entworfen wird.
tags: [banking, offene-posten, zahlungsabgleich, forderungen, verbindlichkeiten, istversteuerung, gobd, 2026]
status: stable
---

# Zahlungsabgleich und offene Posten

## Ergebnis
- Offener Posten: eine gebuchte, noch nicht ausgeglichene Forderung (Ausgangsrechnung) oder Verbindlichkeit (Eingangsrechnung) gegenüber einem bestimmten Geschäftspartner. Die Führung nach Personenkonten verlangen die GoBD von Bilanzierenden (Rz. 95: Geschäftsvorfälle müssen „nach Sach- und Personenkonten geordnet dargestellt werden“); § 146 Abs. 5 AO ist nach dem AEAO die gesetzliche Grundlage der „Offene-Posten-Buchhaltung“.
- Die Rechnung erzeugt den offenen Posten und, bei Sollversteuerung, die Umsatzsteuer. Die Zahlung gleicht nur aus: Bank an Forderung, Verbindlichkeit an Bank. Erlös, Aufwand und Steuer werden durch die Zahlung nicht noch einmal berührt.
- Ausnahme Istversteuerung: Die Steuer entsteht erst mit der Vereinnahmung, bei Überweisung „grundsätzlich“ im „Zeitpunkt der Gutschrift“ (§ 13 Abs. 1 Nr. 1 Buchst. b UStG, Abschnitt 13.6 Abs. 1 Satz 3 UStAE). Dann braucht die Voranmeldung aus jeder Zahlung: Datum der Gutschrift, Betrag, die Zuordnung zu Rechnung und Steuerschlüssel und die Aufteilung in Entgelt und Steuer. Alles Weitere steht im verlinkten Dokument.
- Zeitnähe: unbare Geschäftsvorfälle innerhalb von zehn Tagen erfassen, Kasse täglich (GoBD Rz. 47 und 48, § 146 Abs. 1 Satz 2 AO). Wer sofort im System erfasst, hat das Fristproblem nicht (Rz. 52).
- Nichts wird ausgeglichen, was nicht zugeordnet ist: Ein Bankumsatz ohne passenden offenen Posten bleibt als ungeklärter Posten sichtbar und wird nicht gegen Erlös oder Aufwand „weggebucht“.

Woher die Bankumsätze kommen und welche Felder sie tragen: [Elektronische Kontoauszüge](kontoauszugsformate-camt-und-mt940.md). Zeitpunkt der Umsatzsteuer: [Soll- und Istversteuerung](../umsatzsteuer/soll-und-istversteuerung.md). Zahlungsdienstleister im Einzelnen: [SaaS-Erlöse über Stripe](../umsatzsteuer/saas-erloese-und-stripe.md). Was ein Beleg über die Zahlung beweist: Zahlungsstand eines Belegs. Belegfunktion und Aufbewahrung: [Belegfunktion, Belegsicherung und Aufbewahrung](../buchfuehrung/belegfunktion-und-aufbewahrung.md).

## Rechtsgrundlagen

### Zeitgerechte Erfassung
- § 146 Abs. 1 AO: „Die Buchungen und die sonst erforderlichen Aufzeichnungen sind einzeln, vollständig, richtig, zeitgerecht und geordnet vorzunehmen. Kasseneinnahmen und Kassenausgaben sind täglich festzuhalten.“ Ebenso § 239 Abs. 2 HGB („vollständig, richtig, zeitgerecht und geordnet“).
- GoBD Rz. 46: „Jeder Geschäftsvorfall ist zeitnah, d. h. möglichst unmittelbar nach seiner Entstehung in einer Grundaufzeichnung oder in einem Grundbuch zu erfassen.“
- GoBD Rz. 47: „Eine Erfassung von unbaren Geschäftsvorfällen innerhalb von zehn Tagen ist unbedenklich.“ Zu verhindern ist, „dass die Geschäftsvorfälle buchmäßig für längere Zeit in der Schwebe gehalten werden“.
- GoBD Rz. 48: „Kasseneinnahmen und Kassenausgaben sind nach § 146 Absatz 1 Satz 2 AO täglich festzuhalten.“ AEAO zu § 146: Die Aufzeichnung erst am nächsten Geschäftstag ist noch ordnungsgemäß, „wenn zwingende geschäftliche Gründe einer Aufzeichnung noch am gleichen Tag entgegenstehen“ und sich der sollmäßige Kassenbestand sicher entnehmen lässt.
- GoBD Rz. 49: Nicht zu beanstanden ist, wenn Waren- und Kostenrechnungen, „die innerhalb von acht Tagen nach Rechnungseingang oder innerhalb der ihrem gewöhnlichen Durchlauf durch den Betrieb entsprechenden Zeit beglichen werden, kontokorrentmäßig nicht (z. B. Geschäftsfreundebuch, Personenkonten) erfasst werden“. Solche Rechnungen dürfen also ohne offenen Posten direkt bei Zahlung gebucht werden.
- GoBD Rz. 50: Periodenweise Buchung ist nicht zu beanstanden, wenn die Geschäftsvorfälle vorher zeitnah („bare Geschäftsvorfälle täglich, unbare Geschäftsvorfälle innerhalb von zehn Tagen“) in Grundaufzeichnungen festgehalten sind, die Vollständigkeit gewährleistet ist und zeitnah eine Zuordnung („Kontierung, mindestens aber die Zuordnung betrieblich / privat, Ordnungskriterium für die Ablage“) erfolgt ist.
- GoBD Rz. 52: Bei Erfassung unmittelbar nach Eingang mittels DV-System „stellt sich die Frage der Zumutbarkeit und Praktikabilität hinsichtlich der zeitgerechten Erfassung/Belegsicherung und längerer Fristen nicht“. Bei zeitlichen Abständen zwischen Erfassung und Buchung, „die über den Ablauf des folgenden Monats hinausgehen“, müssen die Geschäftsvorfälle vorher fortlaufend richtig und vollständig in Grundaufzeichnungen festgehalten sein.

### Kontoauszug als Beleg
- GoBD Rz. 73 und 74: Die Zuordnung zwischen Beleg und Buchung muss in angemessener Zeit nachprüfbar sein. Beispiel der GoBD: Allein die Kontoauszugsnummer, „ohne zusätzliche Angabe der Blattnummer und der Positionsnummer“, genügt nicht. Jede Bankbuchung verweist deshalb auf den einzelnen Umsatz, nicht nur auf den Auszug.
- GoBD Rz. 76 (Fassung vom 14.07.2025): Gibt es zu inhaltsgleichen bildhaften Dokumenten strukturierte Daten („wie z. B. ein monatlicher Kontoauszug im CSV-Format oder als XML-Datei“), erfüllt das Format mit der höchsten maschinellen Auswertbarkeit die Belegfunktion; eine zusätzliche Archivierung der inhaltsgleichen PDF- oder Papierbelege „kann … entfallen“.
- GoBD Rz. 131: Eingehende elektronische Buchungsbelege „müssen in dem Format aufbewahrt werden, in dem sie empfangen wurden“.
- GoBD Rz. 94: Eine eindeutige Identifikationsnummer muss „die Identifizierung und Zuordnung aller Teilbuchungen einschließlich Steuer-, Sammel-, Verrechnungs- und Interimskontenbuchungen eines Geschäftsvorfalls“ gewährleisten. Ein Zahlungseingang, der drei Rechnungen ausgleicht, ist ein Geschäftsvorfall mit mehreren Teilbuchungen.

### Umsatzsteuer und Zahlung
- § 13 Abs. 1 Nr. 1 Buchst. b UStG: Bei Istversteuerung entsteht die Steuer „mit Ablauf des Voranmeldungszeitraums, in dem die Entgelte vereinnahmt worden sind“. Teilzahlungen lösen die Steuer also anteilig aus.
- Abschnitt 10.1 Abs. 3 Satz 6 UStAE: „Wenn der Leistungsempfänger die Leistung irrtümlich doppelt bezahlt oder versehentlich zu viel zahlt, ist der Gesamtbetrag Entgelt im Sinne des § 10 Abs. 1 Satz 2 UStG (vgl. BFH-Urteil vom 19.07.2007 – V R 11/05, BStBl II S. 966).“
- Abschnitt 10.3 Abs. 1 UStAE: Entgeltminderungen liegen vor, „wenn der Leistungsempfänger bei der Zahlung Beträge abzieht, z. B. Skonti, Rabatte, Preisnachlässe usw., oder wenn dem Leistungsempfänger bereits gezahlte Beträge zurückgewährt werden“; der Abzugsbetrag oder die Rückzahlung ist „in Entgelt und Umsatzsteuer aufzuteilen“.
- § 17 Abs. 1 UStG: Bei geänderter Bemessungsgrundlage berichtigt der leistende Unternehmer die Steuer und der Empfänger den Vorsteuerabzug, und zwar „für den Besteuerungszeitraum …, in dem die Änderung der Bemessungsgrundlage eingetreten ist“.
- Entgelte, die die eigene Bank oder ein Zahlungsdienstleister einbehält, mindern das Entgelt nicht; sie sind eigener Aufwand (siehe Umsatzsteuerfälle, Abschnitt Zahlungsstrom, und das Stripe-Dokument).

## Buchungssätze nach Kontenbezeichnung
Kontonummern je Kontenrahmen stehen in Kontenrahmen SKR04; hier nur Bezeichnungen. Sollversteuerung, 19 Prozent.

| Vorgang | Soll | Haben |
|---|---|---|
| Ausgangsrechnung | Forderungen aus Lieferungen und Leistungen (Kunde) | Umsatzerlöse; Umsatzsteuer |
| Zahlungseingang, voller Ausgleich | Bank | Forderungen (Kunde, Rechnung) |
| Teilzahlung | Bank | Forderungen (Kunde, Rechnung); der Rest bleibt offen |
| Sammelzahlung für mehrere Rechnungen | Bank (ein Betrag) | Forderungen, je Rechnung eine Zeile |
| Eingangsrechnung | Aufwand oder Anlagegut; Vorsteuer | Verbindlichkeiten aus Lieferungen und Leistungen (Lieferant) |
| Zahlungsausgang | Verbindlichkeiten (Lieferant, Rechnung) | Bank |
| Bankentgelt als eigener Umsatz | Nebenkosten des Geldverkehrs | Bank |
| Zahlung kommt gekürzt um ein Entgelt der eigenen Bank an | Bank (Gutschrift); Nebenkosten des Geldverkehrs (Entgelt) | Forderungen (voller Rechnungsbetrag) |
| Überzahlung des Kunden | Bank | Forderungen (bis zum Rechnungsbetrag); Guthaben des Kunden (Mehrbetrag, sonstige Verbindlichkeit) |
| Rückzahlung der Überzahlung | Guthaben des Kunden | Bank |
| Kunde zieht Skonto | Bank; gewährte Skonti (netto); Umsatzsteuer (Steueranteil des Skontos) | Forderungen (voller Rechnungsbetrag) |
| Eigener Skontoabzug | Verbindlichkeiten (voller Rechnungsbetrag) | Bank; erhaltene Skonti (netto); Vorsteuer (Steueranteil) |
| Auszahlung eines Zahlungsdienstleisters | Bank | Verrechnungskonto Zahlungsdienstleister |

Regeln dazu:

- Ausgleich ist eine Zuordnung zwischen Zahlung und Rechnung, keine eigene Erfolgsbuchung. Ein offener Posten ist ausgeglichen, wenn die Summe der zugeordneten Zahlungen, Gutschriften und Minderungen seinen Betrag erreicht.
- Teilzahlung: Der offene Posten bleibt mit dem Restbetrag bestehen und behält Belegnummer und Fälligkeit.
- Sammelzahlung: Die Aufteilung auf die Rechnungen folgt den Angaben des Zahlers (Verwendungszweck, strukturierte Referenz, Zahlungsavis). Fehlen sie, ist die Aufteilung eine Entscheidung des Nutzers, kein Automatismus.
- Bankentgelte: Die Abrechnung der Bank ist der Beleg. Ob das Entgelt Umsatzsteuer enthält, ergibt sich aus der Abrechnung; hier wird nichts unterstellt.
- Überzahlung: bilanziell eine Verbindlichkeit, bis sie erstattet oder verrechnet ist. Umsatzsteuerlich zählt nach dem UStAE der Gesamtbetrag zum Entgelt; die Rückzahlung ist dann eine Minderung nach § 17 Abs. 1 UStG im Zeitraum der Rückzahlung. Bei Sollversteuerung gehört der Mehrbetrag in den Voranmeldungszeitraum, in dem er gezahlt wird (Abschnitt 17.1 Abs. 2 Satz 4 UStAE, siehe [Soll- und Istversteuerung](../umsatzsteuer/soll-und-istversteuerung.md)); bei Erstattung im selben Zeitraum heben sich Erhöhung und Minderung in der Kennzahl auf.
- Skonto mindert Entgelt und Steuer im Zeitraum des Abzugs (§ 17 Abs. 1 UStG, Abschnitt 10.3 Abs. 1 UStAE).
- Verrechnungskonto für Zahlungsdienstleister, in Grundzügen: Der Kunde zahlt an den Dienstleister, nicht auf das Bankkonto. Der Zahlungseingang beim Dienstleister gleicht die Forderung aus (Verrechnungskonto an Forderungen), das Entgelt des Dienstleisters wird als Aufwand gegen das Verrechnungskonto gebucht, die Auszahlung leert es (Bank an Verrechnungskonto). Der Saldo des Verrechnungskontos muss dem Guthaben beim Dienstleister entsprechen. Bemessungsgrundlage bleibt die Zahlung des Kunden, nicht die Auszahlung. Einzelheiten, auch zum Zeitpunkt der Vereinnahmung bei Istversteuerung und bei Anzahlungen, im Stripe-Dokument.

## Istversteuerung: was die Voranmeldung aus einer Zahlung braucht
Regeln und Genehmigung: [Soll- und Istversteuerung](../umsatzsteuer/soll-und-istversteuerung.md). Für die Datenhaltung folgt daraus:

| Angabe | Quelle | Wofür |
|---|---|---|
| Datum der Gutschrift | Buchungsdatum des Bankumsatzes (`BookgDt` im camt.053) | Voranmeldungszeitraum der Steuerentstehung |
| Betrag | Bankumsatz, bei Sammlern das Transaktionsdetail | vereinnahmtes Bruttoentgelt |
| Zuordnung zu Rechnung und Rechnungszeile | Abgleich | Steuerschlüssel und Kennzahl |
| Aufteilung in Entgelt und Steuer | aus dem Steuersatz der Rechnung | Bemessungsgrundlage und Steuer |
| Art der Zahlung | Abgleich | Anzahlung, Teilzahlung, Restzahlung, Überzahlung, Rückzahlung |

- Datum der Gutschrift ist das Buchungsdatum, nicht die Valuta: „Bei Überweisungen liegt eine Vereinnahmung des Entgelts im Sinne von § 13 Abs. 1 Nr. 1 Buchst. b UStG auch dann erst im Zeitpunkt der Gutschrift auf dem Girokonto des Zahlungsempfängers vor, wenn die Wertstellung (Valutierung) bereits zu einem früheren Zeitpunkt wirksam wird“ (BFH, Urteil vom 17.08.2023, V R 12/22, Leitsatz).
- Buchungstechnisch steht die Steuer der Ausgangsrechnung bis zur Zahlung auf einem Konto „Umsatzsteuer nicht fällig“ und wird mit jeder Zahlung anteilig auf „Umsatzsteuer“ umgebucht. Bezeichnung und Verfahren sind Buchhaltungspraxis, keine Vorgabe aus Gesetz oder UStAE.
- Aufteilung bei Teilzahlungen: Steueranteil = Zahlung x Steuersatz / (100 + Steuersatz), auf Cent gerundet; die letzte Zahlung erhält den Rest, damit die Summe der Teile die Steuer der Rechnung ergibt.
- Auch Sollversteuerer brauchen das Zahlungsdatum: für Anzahlungen vor Leistung (§ 13 Abs. 1 Nr. 1 Buchst. a Satz 4 UStG; über einen Zahlungsdienstleister, der einzieht, der Tag der Kundenzahlung dort (Folgerung), siehe [Soll- und Istversteuerung](../umsatzsteuer/soll-und-istversteuerung.md), Abschnitt „Vereinnahmung über Zahlungsdienstleister und Marktplätze“, Regel 11), für den Gesamtumsatz des Kleinunternehmers, der „nach vereinnahmten Entgelten“ berechnet wird (§ 19 Abs. 2 Satz 1 UStG, siehe [Kleinunternehmer](../umsatzsteuer/kleinunternehmer-19-ustg.md)), und nach dem verlinkten Dokument ab 2028 für den Vorsteuerabzug aus Rechnungen von Istversteuerern.

## Anwendung
Beispiel (synthetisch): Ausschnitt aus dem Januar 2027 der Muster GmbH (Stammdaten, [Beispiel Jahresabschluss](../jahresabschluss/beispiel-muster-gmbh-2026.md)). Sie versteuert nach vereinbarten Entgelten. Bankbestand vor dem ersten Umsatz 10.000,00 Euro (wie im Auszug des verlinkten Formatdokuments). Der Ausschnitt ist nicht der ganze Monat, und sein Anfangssaldo ist frei gewählt: Er ist nicht aus dem Bankguthaben von 84.050,32 Euro zum 31.12.2026 hergeleitet, die übrigen Zahlungen des Januars (Umsatzsteuer und Lohnsteuer für Dezember, Löhne, Miete) fehlen.

Belege:

| Beleg | Datum | Netto | Steuer 19 % | Brutto |
|---|---|---:|---:|---:|
| RE-2027-0001 an die Beispiel AG | 05.01.2027 | 2.000,00 | 380,00 | 2.380,00 |
| RE-2027-0002 an die Beispiel AG | 08.01.2027 | 1.000,00 | 190,00 | 1.190,00 |
| Eingangsrechnung Muster Software GmbH (Abo) | 14.01.2027 | 168,07 | 31,93 | 200,00 |

Bankumsätze:

| Datum | Betrag | Inhalt |
|---|---:|---|
| 15.01.2027 | + 1.000,00 | Beispiel AG, „Rechnung RE-2027-0001“ |
| 15.01.2027 | - 200,00 | Lastschrift Muster Software GmbH |
| 29.01.2027 | + 2.575,00 | Beispiel AG, „RE-2027-0001 Rest, RE-2027-0002“ |
| 29.01.2027 | - 9,90 | Kontoführungsentgelt der Bank, laut Abrechnung ohne Umsatzsteuer |
| 02.02.2027 | - 5,00 | Rückzahlung an die Beispiel AG |

Buchungen:

| Nr. | Datum | Soll | Haben | Text |
|---|---|---|---|---|
| 1 | 05.01. | Forderungen 2.380,00 | Umsatzerlöse 2.000,00; Umsatzsteuer 380,00 | RE-2027-0001 |
| 2 | 08.01. | Forderungen 1.190,00 | Umsatzerlöse 1.000,00; Umsatzsteuer 190,00 | RE-2027-0002 |
| 3 | 14.01. | Aufwand Software 168,07; Vorsteuer 31,93 | Verbindlichkeiten 200,00 | Eingangsrechnung |
| 4 | 15.01. | Bank 1.000,00 | Forderungen 1.000,00 | Teilzahlung RE-2027-0001 |
| 5 | 15.01. | Verbindlichkeiten 200,00 | Bank 200,00 | Ausgleich Eingangsrechnung |
| 6 | 29.01. | Bank 2.575,00 | Forderungen 1.380,00 (RE-2027-0001); Forderungen 1.190,00 (RE-2027-0002); Guthaben des Kunden 5,00 | Sammelzahlung mit Überzahlung |
| 7 | 29.01. | Nebenkosten des Geldverkehrs 9,90 | Bank 9,90 | Bankentgelt |
| 8 | 02.02. | Guthaben des Kunden 5,00 | Bank 5,00 | Rückzahlung |

Stände:

| Zeitpunkt | Bank | RE-2027-0001 offen | RE-2027-0002 offen | Verbindlichkeit Lieferant | Guthaben des Kunden |
|---|---:|---:|---:|---:|---:|
| nach Buchung 3 | 10.000,00 | 2.380,00 | 1.190,00 | 200,00 | 0,00 |
| 15.01.2027 abends | 10.800,00 | 1.380,00 | 1.190,00 | 0,00 | 0,00 |
| 31.01.2027 | 13.365,10 | 0,00 | 0,00 | 0,00 | 5,00 |
| 02.02.2027 | 13.360,10 | 0,00 | 0,00 | 0,00 | 0,00 |

Proben: 10.000,00 + 1.000,00 - 200,00 = 10.800,00 (Schlusssaldo des Beispielauszugs); 10.800,00 + 2.575,00 - 9,90 = 13.365,10; 1.380,00 + 1.190,00 + 5,00 = 2.575,00.

Umsatzsteuer des Ausschnitts im Januar 2027 bei Sollversteuerung: Steuer aus den Rechnungen 380,00 + 190,00 = 570,00; Vorsteuer 31,93. Die Zahlungen ändern daran nichts. Nach Abschnitt 10.1 Abs. 3 Satz 6 und Abschnitt 17.1 Abs. 2 Satz 3 und 4 UStAE gehört die Überzahlung von 5,00 im Januar, dem Monat der Zahlung, zum Entgelt (4,20 Entgelt, 0,80 Steuer) und fällt mit der Rückzahlung im Februar wieder weg (minus 4,20 und minus 0,80). Die Januar-Steuer beträgt damit 570,80.

Variante Istversteuerung (nicht der Status der Muster GmbH), dieselben Zahlungen:

| Zahlung | Zuordnung | Brutto | Entgelt | Steuer |
|---|---|---:|---:|---:|
| 15.01.2027 | RE-2027-0001, Teilzahlung | 1.000,00 | 840,34 | 159,66 |
| 29.01.2027 | RE-2027-0001, Rest | 1.380,00 | 1.159,66 | 220,34 |
| 29.01.2027 | RE-2027-0002 | 1.190,00 | 1.000,00 | 190,00 |
| 29.01.2027 | Überzahlung | 5,00 | 4,20 | 0,80 |
| Summe Januar | | 3.575,00 | 3.004,20 | 570,80 |

Rechnung: 1.000,00 x 19 / 119 = 159,66 (gerundet); Rest der Rechnung 380,00 - 159,66 = 220,34 und 2.000,00 - 840,34 = 1.159,66. Wäre die Zahlung vom 29.01. erst am 01.02.2027 gutgeschrieben worden, entstünden im Januar nur 159,66 Steuer aus 840,34 Entgelt; der Rest fiele in den Februar. Bei Sollversteuerung bliebe es bei 570,00 im Januar.

## Quellen
- § 146 AO, https://www.gesetze-im-internet.de/ao_1977/__146.html, abgerufen am 23.11.2026
- § 239 HGB, https://www.gesetze-im-internet.de/hgb/__239.html, abgerufen am 23.11.2026
- § 13 UStG, https://www.gesetze-im-internet.de/ustg_1980/__13.html, abgerufen am 23.11.2026
- § 17 UStG, https://www.gesetze-im-internet.de/ustg_1980/__17.html, abgerufen am 23.11.2026
- AEAO zu § 146, AO-Handbuch 2026 des BMF, https://ao.bundesfinanzministerium.de/ao/2026/Abgabenordnung/Vierter-Teil/Zweiter-Abschnitt/Erster-Unterabschnitt/Paragraf-146/inhalt.html, abgerufen am 23.11.2026
- BMF, GoBD, Schreiben vom 28.11.2019 (BStBl I S. 1269), geändert am 11.03.2024 (BStBl I S. 374), Rz. 45 bis 52, 73 bis 76, 94, 95, 131, Wiedergabe im AO-Handbuch 2026, Anhang 33, https://ao.bundesfinanzministerium.de/ao/2026/Anhaenge/BMF-Schreiben-und-gleichlautende-Laendererlasse/Anhang-33/inhalt.html, abgerufen am 23.11.2026
- BMF-Schreiben vom 14.07.2025, GoBD, 2. Änderung (Rz. 76 und 131), https://www.bundesfinanzministerium.de/Content/DE/Downloads/BMF_Schreiben/Weitere_Steuerthemen/Abgabenordnung/2025-07-14-GoBD-2-aenderung.pdf?__blob=publicationFile&v=3, abgerufen am 23.11.2026
- Umsatzsteuer-Anwendungserlass, konsolidierte Fassung Stand 13. November 2026, Abschnitte 10.1 Abs. 3, 10.3 Abs. 1, 13.6 Abs. 1, https://www.bundesfinanzministerium.de/Content/DE/Downloads/BMF_Schreiben/Steuerarten/Umsatzsteuer/Umsatzsteuer-Anwendungserlass/Umsatzsteuer-Anwendungserlass-aktuell.pdf?__blob=publicationFile, abgerufen am 23.11.2026
- Umsatzsteuer-Anwendungserlass, konsolidierte Fassung Stand 13. November 2026, Abschnitt 10.1 Abs. 1 und 3, Abschnitt 17.1 Abs. 2 Satz 1 bis 4 (Überzahlung bei Sollversteuerung), https://www.bundesfinanzministerium.de/Content/DE/Downloads/BMF_Schreiben/Steuerarten/Umsatzsteuer/Umsatzsteuer-Anwendungserlass/Umsatzsteuer-Anwendungserlass-aktuell.pdf?__blob=publicationFile, abgerufen am 24.11.2026
- BFH, Urteil vom 17.08.2023, V R 12/22 (Leitsatz), https://www.bundesfinanzhof.de/de/entscheidung/entscheidungen-online/detail/STRE202310207/, abgerufen am 24.11.2026
- § 19 UStG, https://www.gesetze-im-internet.de/ustg_1980/__19.html, abgerufen am 24.11.2026
- Erneut abgerufen am 24.11.2026: AO Stand „zuletzt geändert durch Art. 6 G v. 22.10.2026 I Nr. 320“, HGB „Zuletzt geändert durch Art. 4 G v. 4.2.2026 I Nr. 33“, UStG „zuletzt geändert durch Art. 5 G v. 29.6.2026 I Nr. 197“
- Sekundärquelle (nicht amtliche Wiedergabe des Volltexts): BFH, Urteil vom 19.07.2007, V R 11/05, BStBl II 2007 S. 966, https://lexetius.com/2007,3114, abgerufen am 24.11.2026
