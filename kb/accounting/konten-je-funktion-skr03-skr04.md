---
type: Decision Table
title: Konten je Funktion in SKR04 und SKR03
description: Eine Tabelle für beide Kontenrahmen nebeneinander mit eigener Bezeichnung der Funktion, Kontonummer nach den Kontenrahmenlisten SKR04 und SKR03 2026, Posten nach §§ 266, 275 HGB, Angabe, ob das Konto nach dem Saldo die Bilanzseite wechselt, und Seite der Liste, für Kasse, Bank, Geldtransit, Saldenvorträge, Privatkonten, privat ausgelegte Betriebsausgaben und unentgeltliche Wertabgaben, Kursdifferenzen, die Umsatzsteuer- und Vorsteuerkonten je Steuerschlüssel, Umsatzsteuer nicht fällig bei Ist-Versteuerung, die Erlöskonten je Behandlung und die Aufwandskonten der Ausgabenkategorien, dazu was die Listen nicht führen und was die Software daraus macht; öffnen, bevor ein Kontenplan nach SKR03 oder SKR04 angelegt, ein Steuerschlüssel mit einem Konto verbunden oder eine Kategorie einem Konto zugeordnet wird.
tags: [buchhaltung, kontenrahmen, skr03, skr04, umsatzsteuer, steuerschluessel, privatkonten, kategorien]
status: stable
---

# Konten je Funktion in SKR04 und SKR03

## Ergebnis
- Die Tabelle nennt je Funktion genau die Konten, die ein kleines Unternehmen für Zahlungsverkehr, Jahreswechsel, Privatvorgänge, Umsatzsteuer, Erlöse und die Ausgabenkategorien der Wissensbasis braucht. Sie ist kein Abdruck der Listen: Nummer und Funktion stammen aus den Kontenrahmenlisten 2026, die Bezeichnung ist eine eigene.
- Die Paare SKR04 und SKR03 ergeben sich daraus, dass beide Listen 2026 das Konto mit derselben Beschriftung führen.
- Der Posten ist bei Bestandskonten und Erfolgskonten der Posten, den die Liste neben dem Konto druckt, übersetzt in die Gliederung der §§ 266, 275 HGB. „Wechselt die Seite: ja“ heißt, dass die Liste für den Saldo auf der anderen Seite einen zweiten Posten nennt; die Regel dazu steht in [Gliederung von Bilanz und GuV](../jahresabschluss/gliederung-bilanz-und-guv.md), Abschnitt „Konten mit wechselnder Bilanzseite“.
- Die Steuerschlüssel in Klammern sind die eigenen Schlüssel der Wissensbasis. Die Zuordnung Konto zu Schlüssel ist eine eigene Zuordnung nach der Funktion des Kontos, keine Angabe der Listen.
- Lohnkonten (Löhne und Gehälter, Geschäftsführergehälter, gesetzliche soziale Aufwendungen, Verbindlichkeiten aus Lohn, Lohnsteuer und Sozialversicherung, Minijob) stehen in Lohnkonten in SKR04 und SKR03. Die Konten des Anlagevermögens für Hardware und geringwertige Wirtschaftsgüter nennt [Hardware, GWG, Sammelposten und einjährige Nutzungsdauer](../buchfuehrung/hardware-gwg-nutzungsdauer.md).
- Ein Konto mit Steuersatz im Namen ersetzt den Steuerschlüssel nicht: Der Schlüssel hängt an der Buchungszeile, das Konto nimmt den Betrag auf. Passen Konto und Schlüssel nicht zusammen, ist das ein Fehler der Buchung.

Was die beiden Kontenrahmen sind und warum die Wissensbasis eigene Bezeichnungen verwendet: Kontenrahmen SKR04 und Kontenrahmen SKR03. Kontenbereiche je Abschlussposten: [Gliederung von Bilanz und GuV](../jahresabschluss/gliederung-bilanz-und-guv.md). Steuerschlüssel und Kennzahlen: [Steuerschlüssel und ihre Kennzahlen](../umsatzsteuer/steuerschluessel-und-kennzahlen.md).

## Konten je Funktion
Spalten: Gruppe; Funktion in eigener Bezeichnung; Kontonummer SKR04 (Art.-Nr. 11175) und SKR03 (Art.-Nr. 11174), jeweils Liste 2026, Stand 2026-01-01; Posten (Aktiva und Passiva nach § 266 Abs. 2 und 3 HGB, GuV nach § 275 Abs. 2 HGB); Wechsel der Bilanzseite nach dem Saldo; Quelle als Seite der Liste SKR04 / SKR03. Ein Bereich wie `4400-4409` steht so in der Liste.

| Gruppe | Funktion (eigene Bezeichnung) | SKR04 | SKR03 | Posten | wechselt die Seite | Seite der Liste SKR04 / SKR03 |
|---|---|---|---|---|---|---|
| Zahlung | Kasse | `1600` | `1000` | Aktiva B.IV | nein | 6 / 6 |
| Zahlung | Nebenkassen | `1610`, `1620` | `1010`, `1020` | Aktiva B.IV | nein | 6 / 6 |
| Zahlung | Bankkonto | `1800` | `1200` | Aktiva B.IV, bei Haben-Saldo Passiva C.2 | ja | 6 / 6 |
| Zahlung | weitere Bankkonten, eines je Konto bei einem Kreditinstitut | `1810`, `1820`, `1830`, `1840`, `1850` | `1210`, `1220`, `1230`, `1240`, `1250` | Aktiva B.IV, bei Haben-Saldo Passiva C.2 | ja | 6 / 6 |
| Zahlung | zweite Reihe Bankkonten (in den Listen nach einem einzelnen Institut benannt) | `1700`, `1710`, `1720`, `1730` | `1100`, `1110`, `1120`, `1130` | Aktiva B.IV, bei Haben-Saldo Passiva C.2 | ja | 6 / 6 |
| Zahlung | Geldtransit (Geld unterwegs zwischen zwei eigenen Konten) | `1460` | `1360` | Aktiva B.II.4, bei Haben-Saldo Passiva C.8 | ja | 5 / 6 |
| Vortrag | Saldenvortrag Sachkonten (Gegenkonto der Eröffnungsbuchungen) | `9000` | `9000` | kein Posten | entfällt | 30 / 30 |
| Vortrag | weitere Saldenvortragskonten für Sachkonten | `9001-9007` | `9001-9007` | kein Posten | entfällt | 30 / 30 |
| Vortrag | Saldenvortrag Debitoren | `9008` | `9008` | kein Posten | entfällt | 30 / 30 |
| Vortrag | Saldenvortrag Kreditoren | `9009` | `9009` | kein Posten | entfällt | 30 / 30 |
| Vortrag | Summenvortrag | `9090` | `9090` | kein Posten | entfällt | 30 / 30 |
| Bestand | immaterielle Vermögensgegenstände in Entwicklung (in den Listen eine eigene Zeile) | `0148` | `0048` | Aktiva A.I.1, als Untergliederung | nein | 1 / 1 |
| Bestand | Bauaufträge in Ausführung (in den Listen eine eigene Zeile) | `1090-1094` | `7090` | Aktiva B.I.2, als Untergliederung | nein | 3 / 26 |
| Bestand | Aufträge in Arbeit (in den Listen eine eigene Zeile) | `1095-1099` | `7095` | Aktiva B.I.2, als Untergliederung | nein | 3 / 26 |
| Anzahlung | geleistete Anzahlungen auf immaterielle Vermögensgegenstände | `0170` | `0039` | Aktiva A.I.4 | nein | 1 / 1 |
| Anzahlung | geleistete Anzahlungen auf Vorräte | `1180` | `1510` | Aktiva B.I.4 | nein | 3 / 8 |
| Anzahlung | erhaltene Anzahlungen auf Bestellungen, von den Vorräten offen abgesetzt (§ 268 Abs. 5 Satz 2 HGB) | `1190` | `1722` | mindert Aktiva B.I | nein | 3 / 10 |
| Anzahlung | erhaltene Anzahlungen auf Bestellungen | `3250` | `1710` | Passiva C.3 | nein | 11 / 10 |
| Anzahlung | erhaltene, versteuerte Anzahlungen 7 Prozent und 19 Prozent (Automatikkonten mit errechneter Umsatzsteuer, Kennzeichen „AM“) | `3260`, `3272` | `1711`, `1718` | Passiva C.3 | nein | 11 / 10 |
| Anzahlung | geleistete Anzahlungen 7 Prozent und 19 Prozent Vorsteuer (Automatikkonten mit errechneter Vorsteuer, Kennzeichen „AV“) | `1181`, `1186` | `1511`, `1518` | Aktiva B.I.4 | nein | 3 / 8 |
| Anzahlung | geleistete Anzahlungen auf Sachanlagen: Grund und Boden; Geschäfts-, Fabrik- und andere Bauten auf eigenen Grundstücken; technische Anlagen und Maschinen; andere Anlagen, Betriebs- und Geschäftsausstattung | `0705`, `0720`, `0780`, `0795` | `0079`, `0129`, `0299`, `0499` | Aktiva A.II.4 | nein | 2 / 1 und 2 |
| Anzahlung | Anspruch aus einer geleisteten Anzahlung auf eine sonstige Leistung, die bei Ausführung Aufwand wird (hier: sonstige Vermögensgegenstände, siehe unten) | `1300` | `1500` | Aktiva B.II.4, bei Haben-Saldo Passiva C.8 | ja | 4 / 7 |
| Auslage | sonstige Verbindlichkeiten (hier: Erstattungsanspruch eines Arbeitnehmers, der eine Betriebsausgabe privat bezahlt hat) | `3500` | `1700` | Passiva C.8, bei Soll-Saldo Aktiva B.II.4 | ja | 12 / 10 |
| Auslage | Verbindlichkeiten gegenüber Gesellschaftern (hier: Erstattungsanspruch eines Gesellschafters einer GmbH, der eine Betriebsausgabe privat bezahlt hat) | `3510` | `0730` | Passiva C.8, bei Soll-Saldo Aktiva B.II.4 mit Vermerk oder gesondertem Ausweis als Forderung gegen Gesellschafter | ja | 12 / 3 |
| Privat | Privatentnahmen allgemein, Einzelunternehmen | `2101` | `1801` | Eigenkapital (§ 247 Abs. 1 HGB); Liste: „Entnahmen“ | nein | 7 / 11 |
| Privat | Privatsteuern, Einzelunternehmen | `2151` | `1811` | Eigenkapital (§ 247 Abs. 1 HGB); Liste: „Entnahmen“ | nein | 7 / 11 |
| Privat | Sonderausgaben beschränkt abzugsfähig, Einzelunternehmen | `2201` | `1821` | Eigenkapital (§ 247 Abs. 1 HGB); Liste: „Entnahmen“ | nein | 7 / 12 |
| Privat | Sonderausgaben unbeschränkt abzugsfähig, Einzelunternehmen | `2231` | `1831` | Eigenkapital (§ 247 Abs. 1 HGB); Liste: „Entnahmen“ | nein | 7 / 12 |
| Privat | Privateinlagen, Einzelunternehmen | `2181` | `1891` | Eigenkapital (§ 247 Abs. 1 HGB); die Listen drucken auch hier „Entnahmen“ | nein | 7 / 12 |
| Privat | unentgeltliche Wertabgaben, Privatkonto, Einzelunternehmen | `2131` | `1881` | Eigenkapital (§ 247 Abs. 1 HGB); Liste: „Entnahmen“ | nein | 7 / 12 |
| Privat | Privatentnahmen allgemein eines persönlich haftenden Gesellschafters (Personengesellschaft), je Gesellschafter ein Konto des Blocks | `2100` | `1800` | Eigenkapital; Liste: „Kapitalanteil der persönlich haftenden Gesellschafter“ | nein | 7 / 11 |
| Privat | Privateinlagen eines persönlich haftenden Gesellschafters (Personengesellschaft), je Gesellschafter ein Konto des Blocks | `2180` | `1890` | Eigenkapital; Liste: „Kapitalanteil der persönlich haftenden Gesellschafter“ | nein | 7 / 12 |
| Privat | Auszahlungen allgemein und Einzahlungen eines Kommanditisten, Privatkonto mit Fremdkapitalcharakter | `2500`, `2580` | `1900`, `1990` | Schulden; Liste: „Verbindlichkeiten gegenüber Kommanditisten oder Forderungen gegen Kommanditisten“ | ja | 8 und 9 / 12 |
| Privat | Privatentnahmen allgemein und Privateinlagen eines Kommanditisten, Privatkonto mit Eigenkapitalcharakter | `9400`, `9490` | `9400`, `9490` | Eigenkapital; Liste: „Kapitalanteile der Kommanditisten“ | nein | 32 und 33 / 32 |
| Wertabgabe | unentgeltliche Wertabgaben ohne Steuerfunktion | `4600` | `8900` | GuV 4 | nein | 15 / 29 |
| Wertabgabe | Entnahme von Gegenständen 19 Prozent | `4620-4626` | `8910-8913` | GuV 4 | nein | 15 / 29 |
| Wertabgabe | Entnahme von Gegenständen 7 Prozent | `4610-4615` | `8915-8916` | GuV 4 | nein | 15 / 29 |
| Wertabgabe | Entnahme von Gegenständen ohne Umsatzsteuer | `4605`, `4619` | `8905`, `8919` | GuV 4 | nein | 15 / 29 |
| Wertabgabe | Verwendung von Gegenständen für Zwecke außerhalb des Unternehmens 19 Prozent | `4640-4644` | `8920` | GuV 4 | nein | 15 / 29 |
| Wertabgabe | Verwendung von Gegenständen für Zwecke außerhalb des Unternehmens 7 Prozent | `4630-4635` | `8930-8931` | GuV 4 | nein | 15 / 29 |
| Wertabgabe | dieselbe, Fahrzeug 19 Prozent | `4645` | `8921` | GuV 4 | nein | 15 / 29 |
| Wertabgabe | dieselbe, Telefon 19 Prozent | `4646` | `8922` | GuV 4 | nein | 15 / 29 |
| Wertabgabe | Verwendung von Gegenständen ohne Umsatzsteuer (allgemein, Telefon, Fahrzeug) | `4637`, `4638`, `4639` | `8906`, `8918`, `8924` | GuV 4 | nein | 15 / 29 |
| Wertabgabe | unentgeltliche sonstige Leistung 19 Prozent | `4660-4666` | `8925-8927` | GuV 4 | nein | 16 / 29 |
| Wertabgabe | unentgeltliche sonstige Leistung ohne Umsatzsteuer | `4659` | `8929` | GuV 4 | nein | 16 / 29 |
| Umsatzsteuer | Umsatzsteuer 19 Prozent (`UST_19`) | `3806` | `1776` | Passiva C.8, bei Soll-Saldo Aktiva B.II.4 | ja | 13 / 11 |
| Umsatzsteuer | Umsatzsteuer 7 Prozent (`UST_7`) | `3801` | `1771` | Passiva C.8, bei Soll-Saldo Aktiva B.II.4 | ja | 13 / 11 |
| Umsatzsteuer | Umsatzsteuer ohne Satz im Konto | `3800` | `1770` | Passiva C.8, bei Soll-Saldo Aktiva B.II.4 | ja | 13 / 11 |
| Umsatzsteuer | Umsatzsteuer nach § 14c UStG: in einer Rechnung unrichtig oder unberechtigt ausgewiesene Steuer (Kennzahl 69) | `3851` | `1783` | Passiva C.8, bei Soll-Saldo Aktiva B.II.4 | ja | 14 / 11 |
| Vorsteuer | Vorsteuer 19 Prozent (`VST_19`) | `1406` | `1576` | Aktiva B.II.4, bei Haben-Saldo Passiva C.8 | ja | 5 / 8 |
| Vorsteuer | Vorsteuer 7 Prozent (`VST_7`) | `1401` | `1571` | Aktiva B.II.4, bei Haben-Saldo Passiva C.8 | ja | 5 / 8 |
| Vorsteuer | Vorsteuer ohne Satz im Konto | `1400` | `1570` | Aktiva B.II.4, bei Haben-Saldo Passiva C.8 | ja | 5 / 8 |
| Erwerb | Vorsteuer aus innergemeinschaftlichem Erwerb 19 Prozent (`IGE_19`) | `1404` | `1574` | Aktiva B.II.4, bei Haben-Saldo Passiva C.8 | ja | 5 / 8 |
| Erwerb | Vorsteuer aus innergemeinschaftlichem Erwerb ohne Satz im Konto (für `IGE_7`, kein eigenes Konto zu 7 Prozent) | `1402` | `1572` | Aktiva B.II.4, bei Haben-Saldo Passiva C.8 | ja | 5 / 8 |
| Erwerb | Umsatzsteuer aus innergemeinschaftlichem Erwerb 19 Prozent (`IGE_19`) | `3804` | `1774` | Passiva C.8, bei Soll-Saldo Aktiva B.II.4 | ja | 13 / 11 |
| Erwerb | Umsatzsteuer aus innergemeinschaftlichem Erwerb ohne Satz im Konto (für `IGE_7`, kein eigenes Konto zu 7 Prozent) | `3802` | `1772` | Passiva C.8, bei Soll-Saldo Aktiva B.II.4 | ja | 13 / 11 |
| § 13b | Vorsteuer nach § 13b UStG 19 Prozent (`RC_EU_19`, `RC_AUSLAND_19`, `RC_INLAND_SONST`) | `1407` | `1577` | Aktiva B.II.4, bei Haben-Saldo Passiva C.8 | ja | 5 / 8 |
| § 13b | Vorsteuer nach § 13b UStG ohne Satz im Konto (für 7 Prozent, kein eigenes Konto) | `1408` | `1578` | Aktiva B.II.4, bei Haben-Saldo Passiva C.8 | ja | 5 / 8 |
| § 13b | Umsatzsteuer nach § 13b UStG 19 Prozent | `3837` | `1787` | Passiva C.8, bei Soll-Saldo Aktiva B.II.4 | ja | 14 / 11 |
| § 13b | Umsatzsteuer nach § 13b UStG ohne Satz im Konto (für 7 Prozent, kein eigenes Konto) | `3835` | `1785` | Passiva C.8, bei Soll-Saldo Aktiva B.II.4 | ja | 14 / 11 |
| Einfuhr | entstandene Einfuhrumsatzsteuer (`EUST`) | `1433` | `1588` | Aktiva B.II.4, bei Haben-Saldo Passiva C.8 | ja | 5 / 9 |
| Abrechnung | Umsatzsteuer-Vorauszahlungen | `3820` | `1780` | Passiva C.8, bei Soll-Saldo Aktiva B.II.4 | ja | 14 / 11 |
| Abrechnung | Umsatzsteuer-Vorauszahlung 1/11 (Sondervorauszahlung) | `3830` | `1781` | Passiva C.8, bei Soll-Saldo Aktiva B.II.4 | ja | 14 / 11 |
| Abrechnung | Umsatzsteuer laufendes Jahr | `3840` | `1789` | Passiva C.8, bei Soll-Saldo Aktiva B.II.4 | ja | 14 / 11 |
| Abrechnung | Umsatzsteuerschuld Vorjahr | `3841` | `1790` | Passiva C.8, bei Soll-Saldo Aktiva B.II.4 | ja | 14 / 11 |
| Abrechnung | Umsatzsteuerschuld frühere Jahre | `3845` | `1791` | Passiva C.8, bei Soll-Saldo Aktiva B.II.4 | ja | 14 / 11 |
| Abrechnung | Umsatzsteuerforderung Vorjahr | `1422` | `1546` | Aktiva B.II.4, bei Haben-Saldo Passiva C.8 | ja | 5 / 8 |
| Abrechnung | Umsatzsteuerforderung frühere Jahre | `1425` | `1539` | Aktiva B.II.4, bei Haben-Saldo Passiva C.8 | ja | 5 / 8 |
| Ist-Versteuerung | Umsatzsteuer nicht fällig, ohne Satz im Konto | `3810` | `1760` | Liste: Steuerrückstellungen (Passiva B.2), bei Soll-Saldo Aktiva B.II.4 | ja | 13 / 11 |
| Ist-Versteuerung | Umsatzsteuer nicht fällig 7 Prozent | `3811` | `1761` | Liste: Steuerrückstellungen (Passiva B.2), bei Soll-Saldo Aktiva B.II.4 | ja | 13 / 11 |
| Ist-Versteuerung | Umsatzsteuer nicht fällig 19 Prozent | `3816` | `1766` | Liste: Steuerrückstellungen (Passiva B.2), bei Soll-Saldo Aktiva B.II.4 | ja | 13 / 11 |
| Ist-Versteuerung | Verrechnungskonto Ist-Versteuerung | `1490` | `1390` | Aktiva B.II.4, bei Haben-Saldo Passiva C.8 | ja | 5 / 7 |
| Erlöse | Erlöse 19 Prozent (`UST_19`) | `4400-4409` | `8400-8409` | GuV 1 | nein | 15 / 27 |
| Erlöse | Erlöse 7 Prozent (`UST_7`) | `4300-4309` | `8300-8309` | GuV 1 | nein | 15 / 26 |
| Erlöse | Erlöse 0 Prozent (`UST_0`) | `4290` | `8290` | GuV 1 | nein | 15 / 26 |
| Erlöse | steuerfreie Umsätze ohne Vorsteuerabzug, § 4 Nr. 8 ff. UStG (`FREI_OHNE_VST`) | `4100-4104` | `8100-8104` | GuV 1 | nein | 14 / 26 |
| Erlöse | steuerfreie Vermietung und Verpachtung, § 4 Nr. 12 UStG (`FREI_OHNE_VST`) | `4105` | `8105` | GuV 1 | nein | 14 / 26 |
| Erlöse | steuerfreie Umsätze mit Vorsteuerabzug, § 4 Nr. 2 bis 7 UStG (`FREI_MIT_VST`) | `4150` | `8150` | GuV 1 | nein | 14 / 26 |
| Erlöse | Ausfuhrlieferungen, § 4 Nr. 1 Buchst. a UStG (`FREI_MIT_VST`) | `4120` | `8120` | GuV 1 | nein | 14 / 26 |
| Erlöse | innergemeinschaftliche Lieferungen, § 4 Nr. 1 Buchst. b UStG (`FREI_IGL`) | `4125` | `8125` | GuV 1 | nein | 14 / 26 |
| Erlöse | Erlöse eines Kleinunternehmers, § 19 Abs. 1 UStG (`KLEINUNTERNEHMER`) | `4184` | `8192` | GuV 1 | nein | 14 / 26 |
| Erlöse | Minderung der Erlöse eines Kleinunternehmers | `4707` | `8707` | GuV 1 | nein | 16 / 28 |
| Erlöse | sonstige Leistungen an Unternehmer im übrigen Gemeinschaftsgebiet, Empfänger schuldet die Steuer dort (`NSTB_EU_B2B`) | `4336` | `8336` | GuV 1 | nein | 15 / 27 |
| Erlöse | im Drittland steuerbare Leistungen, im Inland nicht steuerbar (`NSTB_AUSLAND`) | `4338` | `8338` | GuV 1 | nein | 15 / 27 |
| Erlöse | im anderen Mitgliedstaat steuerbare Leistungen, im Inland nicht steuerbar, soweit nicht Kennzahl 21 (`NSTB_AUSLAND`) | `4339` | `8339` | GuV 1 | nein | 15 / 27 |
| Erlöse | Leistungen, für die der Leistungsempfänger die Steuer nach § 13b UStG schuldet (`UST_13B_AUSGANG`) | `4337` | `8337` | GuV 1 | nein | 15 / 27 |
| Erlöse | Erlöse ohne Steuerfunktion im Konto | `4200` | `8200` | GuV 1 | nein | 15 / 26 |
| Erlösminderung | gewährte Skonti ohne Satz im Konto (in den Listen Sammelkonto mit der Funktion „S/AM“) | `4730` | `8730` | GuV 1 | nein | 16 / 28 |
| Erlösminderung | gewährte Skonti 7 Prozent (`UST_7`, Funktion „AM“) | `4731` | `8731` | GuV 1 | nein | 16 / 28 |
| Erlösminderung | gewährte Skonti 19 Prozent (`UST_19`, Funktion „AM“) | `4736` | `8736` | GuV 1 | nein | 16 / 28 |
| Erlösminderung | Erlösschmälerungen 19 Prozent (`UST_19`, Funktion „AM“; hier: Verzicht auf einen Rest, Preisnachlass) | `4720-4721` | `8720-8721` | GuV 1 | nein | 16 / 28 |
| Erlösminderung | Erlösschmälerungen 7 Prozent (`UST_7`, Funktion „AM“) | `4710-4711` | `8710-8711` | GuV 1 | nein | 16 / 28 |
| Aufwandsminderung | erhaltene Skonti ohne Satz im Konto (Sammelkonto, Funktion „S/AV“) | `5730` | `3730` | GuV 5 a | nein | 19 / 21 |
| Aufwandsminderung | erhaltene Skonti 7 Prozent Vorsteuer (`VST_7`, Funktion „AV“) | `5731` | `3731` | GuV 5 a | nein | 19 / 21 |
| Aufwandsminderung | erhaltene Skonti 19 Prozent Vorsteuer (`VST_19`, Funktion „AV“) | `5736` | `3736` | GuV 5 a | nein | 19 / 21 |
| Aufwandsminderung | Nachlässe 19 Prozent Vorsteuer (`VST_19`, Funktion „AV“; hier: der Lieferant verzichtet auf einen Rest) | `5720-5721` | `3720-3721` | GuV 5 a | nein | 19 / 21 |
| Aufwandsminderung | Nachlässe 7 Prozent Vorsteuer (`VST_7`, Funktion „AV“) | `5710-5711` | `3710-3711` | GuV 5 a | nein | 19 / 20 |
| Forderungsausfall | Forderungsverluste ohne Steuerfunktion | `6930` | `2400` | GuV 8 | nein | 25 / 15 |
| Forderungsausfall | Forderungsverluste 7 Prozent (`UST_7`, Funktion „AM“: die Steuer wird berichtigt) | `6931` | `2401` | GuV 8 | nein | 25 / 15 |
| Forderungsausfall | Forderungsverluste 19 Prozent (`UST_19`, Funktion „AM“: die Steuer wird berichtigt) | `6936` | `2406` | GuV 8 | nein | 25 / 15 |
| Forderungsausfall | Erträge aus abgeschriebenen Forderungen (späterer Eingang auf eine ausgebuchte Forderung), ohne Steuerfunktion | `4925` | `2732` | GuV 4 | nein | 18 / 17 |
| Wertberichtigung | Einzelwertberichtigung auf Forderungen, Restlaufzeit bis ein Jahr (Korrekturkonto mit Haben-Saldo) | `1246` | `0998` | mindert Aktiva B.II.1 | nein | 3 / 5 |
| Wertberichtigung | dieselbe, Restlaufzeit größer ein Jahr | `1247` | `0999` | mindert Aktiva B.II.1 | nein | 3 / 5 |
| Wertberichtigung | Pauschalwertberichtigung auf Forderungen, Restlaufzeit bis ein Jahr und größer ein Jahr | `1248`, `1249` | `0996`, `0997` | mindert Aktiva B.II.1 | nein | 3 / 5 |
| Wertberichtigung | Einstellung in die Einzelwertberichtigung | `6923` | `2451` | GuV 8 | nein | 25 / 15 |
| Wertberichtigung | Einstellung in die Pauschalwertberichtigung | `6920` | `2450` | GuV 8 | nein | 25 / 15 |
| Wertberichtigung | Ertrag aus der Herabsetzung der Einzelwertberichtigung | `4923` | `2731` | GuV 4 | nein | 18 / 17 |
| Wertberichtigung | Ertrag aus der Herabsetzung der Pauschalwertberichtigung | `4920` | `2730` | GuV 4 | nein | 18 / 17 |
| Steuerforderung | Körperschaftsteuerrückforderung (Vorauszahlungen übersteigen die Steuer) | `1450` | `1549` | Aktiva B.II.4, bei Haben-Saldo Passiva C.8 | ja | 5 / 8 |
| Steuerforderung | Forderungen aus Gewerbesteuerüberzahlungen | `1435` | `1540` | Aktiva B.II.4, bei Haben-Saldo Passiva C.8 | ja | 5 / 8 |
| Ergebnis | Gewinnvortrag vor Verwendung (auch das Vorjahresergebnis bis zum Verwendungsbeschluss) | `2970` | `0860` | Passiva A.IV | nein | 10 / 4 |
| Ergebnis | Verlustvortrag vor Verwendung | `2978` | `0868` | Passiva A.IV, mindert das Eigenkapital | nein | 10 / 4 |
| Ergebnis | Gewinnvortrag nach Verwendung (Überleitung vom Jahresüberschuss zum Bilanzgewinn) | `7700` | `2860` | nach GuV 17; Liste: „Davon Gewinn-/Verlustvortrag“ | nein | 29 / 18 |
| Ergebnis | Verlustvortrag nach Verwendung | `7720` | `2868` | nach GuV 17; Liste: „Davon Gewinn-/Verlustvortrag“ | nein | 29 / 18 |
| Ergebnis | gesetzliche Rücklage (bei der UG die Rücklage nach § 5a Abs. 3 GmbHG) | `2930` | `0846` | Passiva A.III.1 | nein | 10 / 3 |
| Ergebnis | Einstellungen in die gesetzliche Rücklage | `7765` | `2496` | nach GuV 17 (§ 275 Abs. 4 HGB); Liste: „Einstellungen in die gesetzliche Rücklage“ | nein | 29 / 16 |
| Ertrag | sonstige betriebliche Erträge ohne nähere Art, ohne Steuerfunktion | `4830` | `8603` | GuV 4 | nein | 17 / 27 |
| Aufwand | Miete für Räume (unbewegliche Wirtschaftsgüter) | `6310` | `4210` | GuV 8 | nein | 23 / 22 |
| Aufwand | Versicherungen | `6400` | `4360` | GuV 8 | nein | 23 / 23 |
| Aufwand | Nebenkosten des Geldverkehrs (Kontoführung, Bankgebühren) | `6855` | `4970` | GuV 8 | nein | 24 / 25 |
| Währung | Kursaufwand bei der Zahlung (in den Listen: Aufwendungen aus der Währungsumrechnung mit dem Zusatz „nicht § 256a HGB“) | `6881` | `2151` | GuV 8 | nein | 24 / 14 |
| Währung | Kursertrag bei der Zahlung (in den Listen: Erträge aus der Währungsumrechnung mit dem Zusatz „nicht § 256a HGB“) | `4847` | `2661` | GuV 4 | nein | 17 / 17 |
| Währung | Aufwand aus der Umrechnung offener Posten zum Abschlussstichtag (in den Listen ohne Zusatz) | `6880` | `2150` | GuV 8 | nein | 24 / 14 |
| Währung | Ertrag aus der Umrechnung offener Posten zum Abschlussstichtag (in den Listen ohne Zusatz) | `4840` | `2660` | GuV 4 | nein | 17 / 17 |
| Aufwand | Telefon | `6805` | `4920` | GuV 8 | nein | 24 / 25 |
| Aufwand | Internet | `6810` | `4925` | GuV 8 | nein | 24 / 25 |
| Aufwand | Bürobedarf | `6815` | `4930` | GuV 8 | nein | 24 / 25 |
| Aufwand | Fachliteratur (Bücher, Zeitschriften, digitale Medien) | `6820` | `4940` | GuV 8 | nein | 24 / 25 |
| Aufwand | Fortbildung | `6821` | `4945` | GuV 8 | nein | 24 / 25 |
| Aufwand | Rechts- und Beratungskosten | `6825` | `4950` | GuV 8 | nein | 24 / 25 |
| Aufwand | Abschluss- und Prüfungskosten | `6827` | `4957` | GuV 8 | nein | 24 / 25 |
| Aufwand | Buchführungskosten | `6830` | `4955` | GuV 8 | nein | 24 / 25 |
| Aufwand | Porto | `6800` | `4910` | GuV 8 | nein | 24 / 25 |
| Aufwand | Beiträge (Kammern, Verbände) | `6420` | `4380` | GuV 8 | nein | 23 / 23 |
| Aufwand | sonstige Abgaben (Gebühren von Behörden und Gerichten) | `6430` | `4390` | GuV 8 | nein | 23 / 23 |
| Aufwand | Werbekosten | `6600` | `4600` | GuV 8 | nein | 23 / 23 |
| Aufwand | Bewirtungskosten, abziehbarer Teil | `6640` | `4650` | GuV 8 | nein | 24 / 23 |
| Aufwand | Bewirtungskosten, nicht abziehbarer Teil | `6644` | `4654` | GuV 8 | nein | 24 / 23 |
| Aufwand | Aufmerksamkeiten (Getränke, Gebäck bei Besprechungen), ohne Steuerfunktion | `6643` | `4653` | GuV 8 | nein | 24 / 23 |
| Aufwand | Geschenke, abziehbar, ohne Pauschalierung nach § 37b EStG | `6610` | `4630` | GuV 8 | nein | 23 / 23 |
| Aufwand | Geschenke, nicht abziehbar, ohne Pauschalierung nach § 37b EStG | `6620` | `4635` | GuV 8 | nein | 24 / 23 |
| Aufwand | Tagespauschale für die Tätigkeit in der häuslichen Wohnung | `6347` | `4287` | GuV 8 | nein | 23 / 23 |
| Aufwand | Aufwendungen für ein häusliches Arbeitszimmer, abziehbarer Anteil | `6348` | `4288` | GuV 8 | nein | 23 / 23 |
| Aufwand | Aufwendungen für ein häusliches Arbeitszimmer, nicht abziehbarer Anteil | `6349` | `4289` | GuV 8 | nein | 23 / 23 |
| Aufwand | Abschreibung auf den Gebäudeteil des häuslichen Arbeitszimmers | `6223` | `4833` | GuV 7 a | nein | 22 / 24 |
| Aufwand | sonstige nicht abziehbare Aufwendungen (zum Beispiel Geldbußen, § 4 Abs. 5 Satz 1 Nr. 8 EStG) | `6968` | `2308` | GuV 8 | nein | 25 / 14 |
| Aufwand | Reisekosten Arbeitnehmer | `6650` | `4660` | GuV 8 | nein | 24 / 23 |
| Aufwand | Reisekosten Unternehmer, ohne Unterart; nach Fußnote 18 nicht für Anwender der Einnahmenüberschussrechnung (Unterkonten in [Reisekosten als Betriebsausgabe](../einkommensteuer/reisekosten-als-betriebsausgabe.md)) | `6670` | `4670` | GuV 8 | nein | 24 / 23 |
| Aufwand | Entgelte für zeitlich befristet überlassene Rechte (Lizenzen, Software-Abos) | `6837` | `4964` | GuV 8 | nein | 24 / 25 |
| Aufwand | Wartung von Hard- und Software | `6495` | `4806` | GuV 8 | nein | 23 / 24 |
| Aufwand | sonstige betriebliche Aufwendungen ohne nähere Art | `6300` | `4900` | GuV 8 | nein | 23 / 25 |
| Aufwand | Fremdleistungen, die in die eigene Leistung eingehen | `5900` | `3100` | GuV 5 b | nein | 20 / 19 |
| Aufwand | dieselben mit 19 Prozent Vorsteuer im Konto | `5906` | `3106` | GuV 5 b | nein | 20 / 19 |
| Aufwand | Fremdleistungen und Fremdarbeiten außerhalb der eigenen Leistung | `6303` | `4909` | GuV 8 | nein | 23 / 25 |
| Aufwand | sonstige Leistungen eines Unternehmers aus dem übrigen Gemeinschaftsgebiet, 19 Prozent Steuer und Vorsteuer (`RC_EU_19`) | `5923` | `3123` | GuV 5 b | nein | 20 / 19 |
| Aufwand | dieselben zu 7 Prozent (`RC_EU_7`) | `5913` | `3113` | GuV 5 b | nein | 20 / 19 |
| Aufwand | Leistungen eines im Ausland ansässigen Unternehmers, 19 Prozent Steuer und Vorsteuer (`RC_AUSLAND_19`) | `5925-5926` | `3125-3126` | GuV 5 b | nein | 20 / 19 |
| Aufwand | dieselben zu 7 Prozent (`RC_AUSLAND_7`) | `5915` | `3115` | GuV 5 b | nein | 20 / 19 |
| Aufwand | Wareneingang ohne Steuerfunktion im Konto | `5200` | `3200` | GuV 5 a | nein | 19 / 20 |
| Aufwand | Wareneingang 19 Prozent Vorsteuer | `5400-5409` | `3400-3409` | GuV 5 a | nein | 19 / 20 |
| Aufwand | Wareneingang 7 Prozent Vorsteuer | `5300-5309` | `3300-3309` | GuV 5 a | nein | 19 / 20 |
| Aufwand | innergemeinschaftlicher Erwerb 19 Prozent Steuer und Vorsteuer (`IGE_19`) | `5425-5429` | `3425-3429` | GuV 5 a | nein | 19 / 20 |
| Aufwand | innergemeinschaftlicher Erwerb 7 Prozent Steuer und Vorsteuer (`IGE_7`) | `5420-5424` | `3420-3424` | GuV 5 a | nein | 19 / 20 |

Lesehilfen zur Tabelle:

- Bankkonten: Die Listen führen je sechs Konten in zwei Reihen. Die Beschriftung der zweiten Reihe mit dem Namen eines Instituts bindet nicht; maßgeblich ist, dass jedes Konto bei einem Kreditinstitut ein eigenes Sachkonto bekommt, weil die Bilanzseite je Konto entschieden wird.
- Vortragskonten: Die Listen führen Klasse 9 bis `9139` ohne Posten. Die Salden der Vortragskonten heben sich nach der Eröffnung auf; sie gehören in keinen Abschlussposten.
- Privatkonten: Die Zeilen nennen die Konten des Einzelunternehmens. Die Konten für persönlich haftende Gesellschafter und Kommanditisten, die Kapitalkonten und ihr Platz in der Bilanz stehen in [Gliederung von Bilanz und GuV](../jahresabschluss/gliederung-bilanz-und-guv.md), Abschnitt „Einzelunternehmen und Personengesellschaften“.
- Eigene Zeilen der Listen (Gruppe Bestand): Die Listen drucken „In der Entwicklung befindliche immaterielle Vermögensgegenstände“, „In Ausführung befindliche Bauaufträge“ und „In Arbeit befindliche Aufträge“ als eigene Zeilen ohne gesetzlichen Posten. Die Wissensbasis ordnet sie in beiden Kontenrahmen gleich dem Posten zu, der ihren Inhalt deckt (A.I.1 und B.I.2), als weitere Untergliederung nach § 265 Abs. 5 Satz 1 HGB; Begründung in [Gliederung von Bilanz und GuV](../jahresabschluss/gliederung-bilanz-und-guv.md) unter der Aktivseite. Erhaltene Anzahlungen stehen in Passiva C.3, außer sie sind auf dem Konto für die offene Absetzung gebucht.
- Umsatzsteuerkonten (Gruppen Umsatzsteuer bis Abrechnung): Zu welchem Jahr eine Zeile oder eine Zahlung gehört, folgt nicht aus dem Buchungsdatum, sondern aus der Voranmeldung oder Jahreserklärung, in der sie erklärt oder die mit ihr beglichen wird; Regel in [Gliederung von Bilanz und GuV](../jahresabschluss/gliederung-bilanz-und-guv.md), Abschnitt „Umsatzsteuer dem Besteuerungszeitraum zuordnen, solange die Bücher offen sind“. Die Konten für Vorjahr und frühere Jahre nehmen den Betrag erst mit dem Jahreswechsel auf; vorher trennt die Zuordnung die Jahre, nicht das Konto.
- Umsatzsteuer nach § 14c UStG: Beide Listen führen das Konto mit dem Zusatz „UStVA Kz. 69“ und dem Kennzeichen „F“, ohne Trennung nach § 14c Abs. 1 und Abs. 2 UStG. Gegenkonto ist bei zu hohem Steuerausweis über eine ausgeführte Leistung das Erlöskonto der Rechnung, bei einer Rechnung ohne Leistung ein Aufwandskonto; die Berichtigung bucht das Konto wieder aus. Regeln, Buchungssätze, Beispiele und was davon Praxis ist: [Storno und § 14c](../umsatzsteuer/storno-und-14c.md), Abschnitt „Buchung der Steuer nach § 14c UStG“. Das Konto ohne Satz (`3800`, SKR03 `1770`) ist dafür nicht nötig.
- Unentgeltliche Wertabgaben: Die Gegenbuchung der Entnahme steht auf dem Privatkonto (Gruppe Privat), der Ertrag auf dem Konto der Gruppe Wertabgabe. In der Voranmeldung 2026 stehen Wertabgaben in den Zeilen der steuerpflichtigen Umsätze ihres Steuersatzes (Kennzahl 81, 86, 87, 35), ohne eigene Kennzahl; Regeln, Bemessungsgrundlage und Rückfragen in Gemischte Nutzung, Vorsteuer und unentgeltliche Wertabgabe. Für eine GmbH gibt es keine Privatkonten, die Wertabgabe an einen Gesellschafter ist dort eine Würdigung im Einzelfall.
- Skonto, Nachlass und Forderungsausfall (Gruppen Erlösminderung, Aufwandsminderung, Forderungsausfall; am 24.11.2026 für beide Listen ausgelesen): Jedes Paar SKR04 und SKR03 trägt in beiden Listen dieselbe Beschriftung, dieselbe Funktion vor der Nummer und denselben Posten. Gewährte Skonti und Erlösschmälerungen stehen unter „Umsatzerlöse“ (sie mindern Posten 1), erhaltene Skonti und Nachlässe unter „Aufwendungen für Roh-, Hilfs- und Betriebsstoffe und für bezogene Waren“ (sie mindern Posten 5 a), Forderungsverluste unter „Sonstige betriebliche Aufwendungen“, Erträge aus abgeschriebenen Forderungen unter „Sonstige betriebliche Erträge“. Die Funktion „AM“ oder „AV“ am Konto mit Satz heißt nach den Erläuterungen der Listen, dass die Steuer oder Vorsteuer aus dem Betrag errechnet wird; in der Wissensbasis trägt das der Steuerschlüssel der Buchungszeile. Erhaltene Skonti für eine Eingangsleistung, die nicht Wareneinkauf ist (zum Beispiel eine Beratungsrechnung in Posten 8), führen die Listen nicht mit eigenem Konto je Aufwandsart; ob das Skonto dann den Posten 5 a oder den Posten der Rechnung mindert, ist eine Frage der Darstellung im Abschluss (Würdigung im Einzelfall). Regeln zur Steuer: [Skonto, Anzahlung, Forderungsausfall](../buchfuehrung/skonto-anzahlung-forderungsausfall.md).
- Wertberichtigung, Steuerforderung, Ergebnis (am 24.11.2026 für beide Listen ausgelesen): Jedes Paar trägt in beiden Listen dieselbe Beschriftung. Die Wertberichtigungskonten stehen beim Posten Forderungen aus Lieferungen und Leistungen (SKR04 mit dem Zusatz „H-Saldo“). Für eine Forderung aus überzahltem Solidaritätszuschlag führen die Listen kein Konto; der Posten ist Aktiva B.II.4. Die Konten „nach Verwendung“ und die Einstellung in die Rücklage sind keine Erfolgskonten des Jahresergebnisses: Sie stehen in der GuV nach dem Posten Jahresüberschuss/Jahresfehlbetrag und gehen nicht in das Ergebnis ein. Regeln und Buchungen: [Abschlussbuchungen](../jahresabschluss/abschlussbuchungen.md), Abschnitte 5, 9 und 10, und [Jahreswechsel](../jahresabschluss/jahreswechsel-eroeffnung-und-festschreibung.md), Abschnitt „Ergebnisvortrag bis zum Verwendungsbeschluss: Konten und Eröffnungsbuchung“.
- Privatkonten der Personengesellschaft: Die Konten mit dem Zusatz „nur Einzelunternehmen“ (Endziffer 1, zum Beispiel `2101`, `2181`; SKR03 `1801`, `1891`) dürfen nach Fußnote 22 der Listen nur vom Einzelunternehmen verwendet werden. Für die Gesellschafter einer Personengesellschaft führen die Listen die Blöcke der Tabelle; Regeln, Rückfragen und was abgelehnt wird, in [Gliederung von Bilanz und GuV](../jahresabschluss/gliederung-bilanz-und-guv.md), Abschnitt „Privat ausgelegt, Einlage und Entnahme bei der Personengesellschaft“.
- Währung: Beide Listen führen zwei Kontenpaare für Erträge und Aufwendungen aus der Währungsumrechnung unter demselben GuV-Posten, eines ohne Zusatz und eines mit dem Zusatz „(nicht § 256a HGB)“. Die Zuordnung „Zahlung“ und „Abschlussstichtag“ ist eine eigene Zuordnung nach dieser Beschriftung, weil § 256a HGB die Umrechnung am Abschlussstichtag regelt; Begründung, Buchung und offene Fragen in Währungsumrechnung in der Umsatzsteuer, Abschnitt „Kursdifferenz bei der Zahlung“. Die Zeilen tragen keinen Steuerschlüssel.
- Auslage: Wer eine Betriebsausgabe aus eigener Tasche bezahlt, hat einen Erstattungsanspruch; im Einzelunternehmen ist es eine Privateinlage (Gruppe Privat). Regeln und Buchung in Zahlungsstand eines Belegs. Die Listen führen unter den Konten gegenüber Gesellschaftern Unterkonten nach Restlaufzeit (SKR04 `3511`, SKR03 `0731` für bis zu einem Jahr); der Posten bei Soll-Saldo folgt [Gliederung von Bilanz und GuV](../jahresabschluss/gliederung-bilanz-und-guv.md), Abschnitt „Konten mit wechselnder Bilanzseite“.
- Anzahlung, welches Konto (am 26.11.2026 in beiden Listen ausgelesen; Zuordnung zum Fall ist Folgerung aus § 266 Abs. 2 und 3 HGB und § 268 Abs. 5 Satz 2 HGB):
  - Erhaltene Anzahlung, gleich welcher Steuersatz und auch ohne Steuer (steuerfrei, nicht steuerbar, Kleinunternehmer): `3250` / `1710` mit dem Nettobetrag; die Steuer steht mit dem Steuerschlüssel der Zeile auf dem Umsatzsteuerkonto ihres Satzes (Buchungszeilen in [Skonto, Anzahlung, Schlussrechnung und Forderungsausfall](../buchfuehrung/skonto-anzahlung-forderungsausfall.md)). Die Konten mit Satz im Namen (`3260`, `3272`, SKR03 `1711`, `1718`) sind Automatikkonten, auf denen der Bruttobetrag gebucht und die Steuer errechnet wird; das Produkt bucht nicht auf sie (der Schlüssel hängt an der Zeile, nicht am Konto), liest sie aber beim Import über die Zuordnung in Steuerschlüssel und Automatikkonten im DATEV-Format. `1190` / `1722` (offen von den Vorräten abgesetzt) ist eine Wahl des Ausweises nach § 268 Abs. 5 Satz 2 HGB für Anzahlungen auf Vorräte, keine Vorgabe; das Produkt verwendet sie nicht von sich aus.
  - Geleistete Anzahlung, nach dem, was bestellt ist: Waren, Roh-, Hilfs- und Betriebsstoffe `1180` / `1510` (Aktiva B.I.4); ein immaterieller Vermögensgegenstand des Anlagevermögens, zum Beispiel gekaufte Software, `0170` / `0039` (A.I.4); eine Sachanlage das Anzahlungskonto ihrer Art (A.II.4, Zeile oben; Konten und Umbuchung bei Lieferung in [Anlagenverzeichnis und AfA](../jahresabschluss/anlagenverzeichnis-und-afa.md)); eine sonstige Leistung, die bei Ausführung Aufwand wird (Beratung, Wartung, Veranstaltung), `1300` / `1500` (B.II.4). Die Automatikkonten `1181`, `1186` (SKR03 `1511`, `1518`) gelten wie oben nur für den Import.
  - Warum die sonstige Leistung nicht auf `1180`: Die geleisteten Anzahlungen in B.I.4 sind ein Posten der Vorräte (§ 266 Abs. 2 B.I); eine eingekaufte Dienstleistung, die Aufwand wird, wird kein Vorrat. Ausgewiesen wird der Anspruch auf die Leistung als sonstiger Vermögensgegenstand (Folgerung). Eine Vorauszahlung für eine bestimmte Zeit nach dem Stichtag (Miete, Abonnement) ist dagegen ein Rechnungsabgrenzungsposten (§ 250 Abs. 1 HGB), keine Anzahlung.
  - Gemeinsam für alle Fälle: Bis zur Leistung steht die geleistete Anzahlung auf einem Bestandskonto, nicht auf dem Aufwandskonto der Kategorie; mit der Schlussrechnung wird sie ausgebucht (Buchungszeile in Anzahlung und Schlussrechnung: Sonderfälle, Abschnitt 5). Grund: Ein Aufwand für eine am Stichtag noch nicht erhaltene Leistung minderte das Ergebnis des falschen Jahres (§ 252 Abs. 1 Nr. 5 HGB).
- Umsatzsteuer nicht fällig: Die Listen ordnen diese Konten nicht den sonstigen Verbindlichkeiten zu, sondern den Steuerrückstellungen, bei Soll-Saldo den sonstigen Vermögensgegenständen. Die Regeln der Ist-Versteuerung stehen in [Soll- und Istversteuerung](../umsatzsteuer/soll-und-istversteuerung.md). Die Software bucht die Steuer einer Ausgangsrechnung unter Istversteuerung auf diese Konten und bei jeder Gutschrift anteilig auf das Umsatzsteuerkonto des Satzes um; die Konten werden im Abschluss nicht abgeschlossen und vorgetragen, siehe [Abschlussbuchungen](../jahresabschluss/abschlussbuchungen.md), Abschnitt 8. Das Verrechnungskonto Ist-Versteuerung (`1490` / `1390`) braucht dieser Weg nicht.
- Plattform- und Vermittlungsgebühren (Marktplatz, App-Store, Buchungsplattform, Vermittler im Ausland): Das Konto folgt der Antwort auf die Frage, was der Beleg des Anbieters ausweist. Eine steuerpflichtige Gebühr, für die der Leistungsempfänger die Steuer nach § 13b UStG schuldet, geht auf das Konto mit Steuerfunktion, das beide Listen dafür führen: Anbieter im übrigen Gemeinschaftsgebiet `5923` (SKR03 `3123`), Anbieter im Drittland `5925-5926` (SKR03 `3125-3126`); beide Listen drucken diese Konten unter „Aufwendungen für bezogene Leistungen“ (GuV 5 b, Seite 20 / 19). Eine Gebühr, die Entgelt für eine steuerfreie Zahlungs- oder Finanzleistung ist (§ 4 Nr. 8 UStG), bekommt kein § 13b-Konto und keinen Steuerschlüssel mit Kennzahl; sie geht auf Nebenkosten des Geldverkehrs `6855` (SKR03 `4970`), in beiden Listen unter „Sonstige betriebliche Aufwendungen“ (GuV 8, Seite 24 / 25). Ist die Gebühr aus einem anderen Grund steuerfrei, entscheidet ein Mensch. Regeln zur Steuer: [Reverse Charge](../umsatzsteuer/reverse-charge-eingangsleistungen.md) und Steuerfreie und ermäßigte Eingangsleistungen. Ob eine steuerpflichtige Gebühr im Abschluss besser unter Posten 8 steht, bleibt eine Würdigung im Einzelfall (nächster Punkt); die laufende Buchung folgt den Listen.
- Aufwand: Ob eine fremde Leistung in Posten 5 b oder 8 gehört, entscheidet nicht die Herkunft des Anbieters, sondern ob sie in die eigene Leistung eingeht (Würdigung im Einzelfall). Die Listen führen die Konten für Leistungen ausländischer Unternehmer nur in Posten 5 b; für eine solche Leistung in Posten 8 gibt es kein Konto mit eingebauter Steuerfunktion, dort trägt allein der Steuerschlüssel die Behandlung.

## Abgleich der Posten einzelner Konten mit der Liste SKR04 (24.11.2026)
Für 21 Konten des SKR04 wurde der Posten, den ein Kontenplan ihnen zuordnet, am 24.11.2026 Konto für Konto an der Liste (Art.-Nr. 11175, Stand 2026-01-01) geprüft: Nummer im Text der Seite gesucht, Posten nach der Lage der Postenspalte neben dem Konto bestimmt. Maßgeblich ist diese Tabelle, nicht ein Programm.

| SKR04 | Posten der Liste neben dem Konto | Posten nach §§ 266, 275 HGB | Seite |
|---|---|---|---|
| `1433` | Sonstige Vermögensgegenstände oder Sonstige Verbindlichkeiten | Aktiva B.II.4, bei Haben-Saldo Passiva C.8 | 5 |
| `3500` | Sonstige Verbindlichkeiten oder Sonstige Vermögensgegenstände | Passiva C.8, bei Soll-Saldo Aktiva B.II.4 | 12 |
| `3510` | Andere Verbindlichkeiten gegenüber Gesellschaftern oder Andere Forderungen gegen Gesellschafter oder Forderungen gegen Gesellschafter oder Sonstige Vermögensgegenstände | Passiva C.8 mit Vermerk gegenüber Gesellschaftern, bei Soll-Saldo Aktiva B.II.4 mit Vermerk oder gesondert als Forderung gegen Gesellschafter (§ 42 Abs. 3 GmbHG) | 12 |
| `3851` | Sonstige Verbindlichkeiten oder Sonstige Vermögensgegenstände | Passiva C.8, bei Soll-Saldo Aktiva B.II.4 | 14 |
| `4730`, `4731`, `4736` | Umsatzerlöse | GuV 1 | 16 |
| `4830`, `4840`, `4847` | Sonstige betriebliche Erträge | GuV 4 | 17 |
| `4925` | Sonstige betriebliche Erträge | GuV 4 | 18 |
| `5731`, `5736` | Aufwendungen für Roh-, Hilfs- und Betriebsstoffe und für bezogene Waren | GuV 5 a | 19 |
| `6640`, `6643`, `6644`, `6880`, `6881` | Sonstige betriebliche Aufwendungen | GuV 8 | 24 |
| `6930`, `6931`, `6936` | Sonstige betriebliche Aufwendungen | GuV 8 | 25 |

- Der Seitenwechsel bei `3500` und `3510` steht so in der Liste: Beide Konten tragen einen Posten mit „oder“. Bei `3500` ist der zweite Posten „Sonstige Vermögensgegenstände“. Bei `3510` nennt die Liste drei Posten für den Soll-Saldo; welche der drei Bezeichnungen gilt, hängt von der Rechtsform und der Auswertung ab, die die Liste nicht erläutert. Für die GmbH folgt aus § 42 Abs. 3 GmbHG, dass die Forderung gegen den Gesellschafter gesondert auszuweisen, im Anhang anzugeben oder beim Posten zu vermerken ist; im Raster des § 266 Abs. 2 HGB steht sie unter B.II.4.
- Die Unterkonten von `3500` und `3510` mit Restlaufzeit über einem Jahr (`3504`, `3507`, `3514`, `3517`) tragen nur den Posten der Passivseite; `3501` und `3511` (bis ein Jahr) stehen im Bereich des Hauptkontos.

## Was die Listen nicht führen
| Gesucht | Befund in den Listen 2026 | Folge |
|---|---|---|
| Eröffnungsbilanzkonto | kein Konto mit diesem Namen in SKR04 und SKR03 | Gegenkonto der Eröffnungsbuchungen ist `9000` (Sachkonten), `9008` (Debitoren), `9009` (Kreditoren); siehe [Jahreswechsel](../jahresabschluss/jahreswechsel-eroeffnung-und-festschreibung.md) |
| Vorsteuer und Umsatzsteuer aus innergemeinschaftlichem Erwerb zu 7 Prozent | kein eigenes Konto; es gibt je ein Konto zu 19 Prozent und eines ohne Satz | `IGE_7` bucht auf das Konto ohne Satz (`1402` und `3802`, SKR03 `1572` und `1772`); den Satz trägt der Schlüssel |
| Vorsteuer und Umsatzsteuer nach § 13b UStG zu 7 Prozent | kein eigenes Konto; es gibt je ein Konto zu 19 Prozent und eines ohne Satz | `RC_EU_7`, `RC_AUSLAND_7` buchen auf das Konto ohne Satz (`1408` und `3835`, SKR03 `1578` und `1785`) |
| getrennte Steuerkonten für § 13b Abs. 1 und § 13b Abs. 2 UStG | nicht getrennt; ein Kontenpaar für alle Fälle des § 13b UStG | Kennzahl 46/47 oder 84/85 folgt aus dem Schlüssel, nicht aus dem Steuerkonto |
| Umsatzsteuerforderung und Umsatzsteuerschuld für Vorjahre | getrennte Konten für Forderung und Schuld, je Vorjahr und frühere Jahre | je Besteuerungszeitraum ein Betrag, siehe Regel 3 im Abschnitt „Konten mit wechselnder Bilanzseite“ |
| Geldbußen, Ordnungs- und Verwarnungsgelder | kein Konto mit diesem Namen in SKR04 und SKR03 | `6968` / `2308` „Sonstige nicht abziehbare Aufwendungen“; Anlage EÜR Zeile „sonstige beschränkt abziehbare Betriebsausgaben“, Spalte nicht abziehbar (Zeile siehe dort) |
| typische Berufskleidung | kein Konto mit diesem Namen | allgemeines Aufwandskonto (`6300` / `4900`); Anlage EÜR Zeile „Arbeitsmittel“, siehe [Betriebsausgaben](../einkommensteuer/betriebsausgaben-abzugsbeschraenkungen.md) |
| private Kfz-Nutzung (Entnahme) | vorhanden: `4645` / `8921` mit 19 Prozent Umsatzsteuer, `4639` / `8924` ohne Umsatzsteuer (Abschnitt Wertabgabe oben) | Anlage EÜR Zeile 20 |
| Konto je Gesellschafter | kein beschriftetes Konto je Person; Zehnerblöcke je Funktion | siehe [Gliederung von Bilanz und GuV](../jahresabschluss/gliederung-bilanz-und-guv.md), Abschnitt „Solange eine Buchung keinen Gesellschafter trägt“ |

## Listen 2025 (am 28.11.2026 nachgelesen)
Die Listen „Gültig für 2025“ (SKR04 Art.-Nr. 11175 und SKR03 Art.-Nr. 11174, Stand 2025-01-01) und die Listen der Kontenrahmenänderungen 2025/2026 (1. Auflage Januar 2026) sind über das Hilfedokument „DATEV-Kontenrahmen SKR03 / SKR04: Optimierung und Bereinigung 2024 bis 2027“ (Dok.-Nr. 1029365) erreichbar und wurden am 28.11.2026 als PDF gelesen (Quellen). Ergebnis für die Konten, nach denen gefragt worden ist:

| SKR04 | SKR03 | Bezeichnung in der Liste 2025 | Fußnote 2025 | in den Änderungen 2025/2026 |
|---|---|---|---|---|
| `5200` | `3200` | Wareneingang (ohne Kennzeichen, also ohne Steuerfunktion im Konto; Posten „Aufwendungen für Roh-, Hilfs- und Betriebsstoffe und für bezogene Waren“; am 28.11.2026 nachgelesen: SKR04 Seite 17, SKR03 Seite 18, gleiche Zeile wie in der Liste 2026, SKR03 Seite 20) | keine | nicht genannt |
| `5300-5309` | `3300-3309` | Wareneingang 7 % Vorsteuer (Kennzeichen AV) | keine | nicht genannt |
| `5400-5409` | `3400-3409` | Wareneingang 19 % Vorsteuer (Kennzeichen AV) | keine | nicht genannt |
| `5420-5424` | `3420-3424` | Innergemeinschaftlicher Erwerb 7 % Vorsteuer und 7 % Umsatzsteuer (Kennzeichen U AV; am 29.11.2026 nachgelesen: SKR04 Seite 17, SKR03 Seite 18) | keine | nicht genannt |
| `5425-5429` | `3425-3429` | Innergemeinschaftlicher Erwerb 19 % Vorsteuer und 19 % Umsatzsteuer (Kennzeichen U AV; ebenso) | keine | nicht genannt |
| `1402` / `3802` | `1572` / `1772` | Abziehbare Vorsteuer aus innergemeinschaftlichem Erwerb (U S) / Umsatzsteuer aus innergemeinschaftlichem Erwerb (S), ohne Satz im Konto (am 29.11.2026 nachgelesen: SKR04 Seiten 4 und 11, SKR03 Seiten 8 und 10) | keine | nicht genannt |
| `1404` / `3804` | `1574` / `1774` | dieselben Konten zu 19 % (dieselben Seiten) | keine | nicht genannt |
| `6223` | `4833` | Abschreibungen auf Gebäudeteil (SKR03: Gebäudeanteil) des häuslichen Arbeitszimmers | keine | nicht genannt |
| `6347` | `4287` | Tagespauschale für die Tätigkeit in der häuslichen Wohnung | 1) „Konto für das Buchungsjahr 2025 neu eingeführt.“ | nicht genannt |
| `6348` | `4288` | Aufwendungen für ein häusliches Arbeitszimmer (abziehbarer Anteil) | 8) „Kontenbeschriftung in 2025 geändert.“ | nicht genannt |
| `6349` | `4289` | Aufwendungen für ein häusliches Arbeitszimmer (nicht abziehbarer Anteil) | 8) | nicht genannt |
| `6610` | `4630` | Geschenke abzugsfähig ohne § 37b EStG | keine | nicht genannt |
| `6620` | `4635` | Geschenke nicht abzugsfähig ohne § 37b EStG (Kennzeichen G K) | keine | nicht genannt |
| `6968` | `2308` | Sonstige nicht abziehbare Aufwendungen (Kennzeichen G K) | keine | nicht genannt |

Folgerung: Alle diese Konten führen 2025 dieselbe Funktion wie 2026; Fußnote 8 betrifft nur die Beschriftung. Für das Wirtschaftsjahr 2025 gelten deshalb dieselben Zeilen der Tabelle oben. Das gilt auch für den Wareneinkauf als innergemeinschaftlicher Erwerb (Abschnitt „Anwendung“): Für Leistungen des Jahres 2025 bucht er auf dieselben Konten mit denselben Schlüsseln `IGE_19` und `IGE_7`.

## Rechtsgrundlagen und Belegstellen
- Kontenrahmenlisten SKR04 und SKR03 2026, Erläuterungen auf Seite 37: Hauptfunktionen vor einem Konto sind „AV“ (automatische Errechnung der Vorsteuer), „AM“ (automatische Errechnung der Umsatzsteuer), „S“ (Sammelkonten), „F“ (Konten mit allgemeiner Funktion) und „R“: „Diese Konten dürfen erst dann bebucht werden, wenn ihnen eine andere Funktion zugeteilt wurde.“ Zusatzfunktionen über einer Kontenklasse: „KU“ (keine Errechnung der Umsatzsteuer möglich), „V“, „M“.
- Fußnote 2 beider Listen: „Bilanz- und GuV-Posten: Auswertung für große Kapitalgesellschaften, GuV-Gesamtkostenverfahren.“ Fußnote 18 (an `6670` und `4670` „Reisekosten Unternehmer“): „Da das EÜR-Formular einen differenzierten Ausweis der Reisekosten und Fahrzeugkosten fordert, darf dieses Konto von EÜR-Anwendern nicht genutzt werden.“ Fußnote 22: „Ab dem Buchungsjahr 2019 dürfen die Konten nur noch für Einzelunternehmer verwendet werden“ (an den Kapital- und Privatkonten mit dem Zusatz „nur Einzelunternehmen“).
- § 266 Abs. 2 und 3, § 275 Abs. 2 HGB: Posten der Bilanz und der GuV, siehe [Gliederung von Bilanz und GuV](../jahresabschluss/gliederung-bilanz-und-guv.md).
- § 247 Abs. 1 HGB: „In der Bilanz sind das Anlage- und das Umlaufvermögen, das Eigenkapital, die Schulden sowie die Rechnungsabgrenzungsposten gesondert auszuweisen und hinreichend aufzugliedern.“
- § 4 Abs. 1 Satz 2 EStG: „Entnahmen sind alle Wirtschaftsgüter (Barentnahmen, Waren, Erzeugnisse, Nutzungen und Leistungen), die der Steuerpflichtige dem Betrieb für sich, für seinen Haushalt oder für andere betriebsfremde Zwecke im Laufe des Wirtschaftsjahres entnommen hat.“ Satz 8: „Einlagen sind alle Wirtschaftsgüter (Bareinzahlungen und sonstige Wirtschaftsgüter), die der Steuerpflichtige dem Betrieb im Laufe des Wirtschaftsjahres zugeführt hat“.
- Steuerliche Behandlung je Schlüssel: [Steuerschlüssel und ihre Kennzahlen](../umsatzsteuer/steuerschluessel-und-kennzahlen.md); dieses Dokument fügt keine Steuerregel hinzu.

## Anwendung
Beispiel (erfunden): Die Muster GmbH bucht nach SKR04, ein zweiter Mandant mit denselben Vorgängen nach SKR03.

| Vorgang | Schlüssel | SKR04 | SKR03 |
|---|---|---|---|
| Ausgangsrechnung Inland, 1.000,00 netto, 190,00 Steuer | `UST_19` | Forderung `1200` 1.190,00 an Erlöse `4400` 1.000,00 und Umsatzsteuer `3806` 190,00 | Forderung `1400` 1.190,00 an Erlöse `8400` 1.000,00 und Umsatzsteuer `1776` 190,00 |
| Cloud-Dienst eines Unternehmers aus dem übrigen Gemeinschaftsgebiet, 100,00 | `RC_EU_19` | Aufwand `5923` 100,00 und Vorsteuer `1407` 19,00 an Verbindlichkeit `3300` 100,00 und Umsatzsteuer `3837` 19,00 | Aufwand `3123` 100,00 und Vorsteuer `1577` 19,00 an Verbindlichkeit `1600` 100,00 und Umsatzsteuer `1787` 19,00 |
| Waren eines Unternehmers aus dem übrigen Gemeinschaftsgebiet, ins Inland gelangt, 1.000,00 netto ohne Steuer auf der Rechnung | `IGE_19` | Wareneingang `5425` 1.000,00 an Verbindlichkeit `3300` 1.000,00; Vorsteuer `1404` 190,00 an Umsatzsteuer `3804` 190,00 | Wareneingang `3425` 1.000,00 an Verbindlichkeit `1600` 1.000,00; Vorsteuer `1574` 190,00 an Umsatzsteuer `1774` 190,00 |
| Zahlung der Voranmeldung, 190,00 | keiner | Umsatzsteuer-Vorauszahlungen `3820` an Bank `1800` | Umsatzsteuer-Vorauszahlungen `1780` an Bank `1200` |

Proben: 1.000,00 x 19 % = 190,00; 100,00 x 19 % = 19,00; 190,00 + 19,00 - 19,00 + 190,00 - 190,00 = 190,00 Zahllast aus den drei Vorgängen, gleich der Zahlung. Der Erwerb steht in Kennzahl 89 (Zeile 25) mit der Steuer und die Vorsteuer in Kennzahl 61 (Zeile 39), siehe [Steuerschlüssel und ihre Kennzahlen](../umsatzsteuer/steuerschluessel-und-kennzahlen.md); zu 7 Prozent Wareneingang `5420` (SKR03 `3420`), Kennzahl 93 (Zeile 26), Steuerkonten ohne Satz `1402` und `3802` (SKR03 `1572` und `1772`). Die Sammelkonten `1200` und `3300` (SKR03 `1400` und `1600`) stehen hier für das Personenkonto des Kunden und des Lieferanten.

## Quellen
- DATEV eG, „DATEV-Kontenrahmen nach dem Bilanzrichtlinie-Umsetzungsgesetz, Standardkontenrahmen - Abschlussgliederungsprinzip (SKR 04), Gültig für 2025“, Art.-Nr. 11175, Stand 2025-01-01, und dasselbe für SKR 03 (Prozessgliederungsprinzip), Art.-Nr. 11174, Stand 2025-01-01, verlinkt im Hilfedokument Dok.-Nr. 1029365, https://wissensplattform.apps.datev.de/help/document/1029365 (Links „DATEV-Kontenrahmen SKR04 2025 (pdf)“ und „SKR03 2025 (pdf)“ in Kapitel 6), abgerufen am 28.11.2026 im Browser (Textschicht gelesen, Fußnoten 1 und 8)
- DATEV eG, Kontenrahmenänderungen 2025/2026 SKR 04 und SKR 03, 1. Auflage Januar 2026, verlinkt im selben Hilfedokument (Links „Kontenrahmenänderung SKR04 2025/2026 (pdf)“ und „SKR03 2025/2026 (pdf)“ in Kapitel 6), abgerufen am 28.11.2026 (keines der Konten der Tabelle „Listen 2025“ genannt)
- DATEV eG, „DATEV-Kontenrahmen nach dem Bilanzrichtlinie-Umsetzungsgesetz, Standardkontenrahmen - Abschlussgliederungsprinzip (SKR 04), Gültig für 2026“, Art.-Nr. 11175, Stand 2026-01-01, https://www.datev.de/content/dam/markenassets/themen-und-produktgruppen/zielgruppen/mandant/unternehmer/branche/bau/11175%20SKR04%20BilrUg.pdf, abgerufen am 24.11.2026 (der Posten nach der Lage auf der Seite)
- DATEV eG, „DATEV-Kontenrahmen nach dem Bilanzrichtlinie-Umsetzungsgesetz, Standardkontenrahmen - Prozessgliederungsprinzip (SKR 03), Gültig für 2026“, Art.-Nr. 11174, Stand 2026-01-01, https://www.datev.de/content/dam/markenassets/themen-und-produktgruppen/zielgruppen/mandant/unternehmer/branche/bau/11174%20SKR03%20BilrUg.pdf, abgerufen am 24.11.2026
- § 247 HGB, https://www.gesetze-im-internet.de/hgb/__247.html, abgerufen am 24.11.2026
- § 265 HGB, https://www.gesetze-im-internet.de/hgb/__265.html, und § 268 HGB, https://www.gesetze-im-internet.de/hgb/__268.html, abgerufen am 24.11.2026
- § 266 HGB, https://www.gesetze-im-internet.de/hgb/__266.html, und § 275 HGB, https://www.gesetze-im-internet.de/hgb/__275.html, abgerufen am 24.11.2026
- § 4 EStG, https://www.gesetze-im-internet.de/estg/__4.html, abgerufen am 24.11.2026
- Dieselben Listen, erneut abgerufen am 24.11.2026 für die Zeilen der Gruppen Währung und Auslage (Konten `4840`, `4847`, `6880`, `6881`, `3500`, `3510` in SKR04; `2660`, `2661`, `2150`, `2151`, `1700`, `0730` in SKR03)
- § 256a HGB, https://www.gesetze-im-internet.de/hgb/__256a.html, und § 277 HGB, https://www.gesetze-im-internet.de/hgb/__277.html, abgerufen am 24.11.2026
- Dieselben Listen, am 24.11.2026 erneut abgerufen für die Zeile „Umsatzsteuer nach § 14c UStG“ (Konto `3851` in SKR04 Seite 14, `1783` in SKR03 Seite 11, der Posten an der Reihenfolge im Text abgelesen: beide Konten stehen in der Gruppe mit dem Posten „Sonstige Verbindlichkeiten oder Sonstige Vermögensgegenstände“, in SKR04 zusammen mit `3837` und `3840`, in SKR03 zusammen mit `1780` und `1787`)
- Dieselben Listen, am 24.11.2026 für den Hinweis „Plattform- und Vermittlungsgebühren“ nachgelesen (Konten `5923`, `5925-5926`, `6855` in SKR04 Seite 20 und 24; `3123`, `3125-3126`, `4970` in SKR03 Seite 19 und 25; Posten nach der Lage auf der Seite)
- Dieselben Listen, am 24.11.2026 ein weiteres Mal mit den Koordinaten der Textstücke ausgelesen für die Gruppen Erlösminderung, Aufwandsminderung, Forderungsausfall, Ertrag, die Zeile Aufmerksamkeiten, die Privatkonten der Personengesellschaft und den Abschnitt „Abgleich der Posten einzelner Konten“ (SKR04 Seiten 5, 7 bis 9, 12, 14, 16 bis 19, 24, 25, 32, 33; SKR03 Seiten 11, 12, 15, 17, 20, 21, 23, 27, 28, 32)
- § 42 GmbHG, https://www.gesetze-im-internet.de/gmbhg/__42.html, abgerufen am 24.11.2026
- Dieselben Listen, am 24.11.2026 erneut abgerufen und mit den Koordinaten der Textstücke ausgelesen für die Gruppen Wertberichtigung, Steuerforderung und Ergebnis (SKR04 Seiten 3, 5, 10, 18, 25, 29; SKR03 Seiten 3, 4, 5, 8, 15, 16, 17, 18)
- § 5a GmbHG, https://www.gesetze-im-internet.de/gmbhg/__5a.html, abgerufen am 24.11.2026
- Dieselben Listen, am 26.11.2026 erneut abgerufen für die Gruppe Anzahlung (Konten `0170`, `0705`, `0720`, `0780`, `0795`, `1180`, `1181`, `1186`, `1190`, `1300`, `3250`, `3260`, `3272` in SKR04 Seiten 1 bis 4 und 11; `0039`, `0079`, `0129`, `0299`, `0499`, `1500`, `1510`, `1511`, `1518`, `1710`, `1711`, `1718`, `1722` in SKR03 Seiten 1, 2, 7, 8 und 10; Kennzeichen „AM“ und „AV“ nach den Erläuterungen zu den Kontenfunktionen: „Automatische Errechnung der Umsatzsteuer“ und „der Vorsteuer“), Textlage mit pypdf ausgelesen
- § 250 HGB, https://www.gesetze-im-internet.de/hgb/__250.html, und § 252 HGB, https://www.gesetze-im-internet.de/hgb/__252.html, abgerufen am 26.11.2026
- DATEV eG, Kontenrahmenlisten SKR04 (Art.-Nr. 11175) und SKR03 (Art.-Nr. 11174), „Gültig für 2026“, URLs wie oben, am 28.11.2026 erneut abgerufen für die Zeile „Waren aus dem übrigen Gemeinschaftsgebiet“ der Anwendung: `5420`/`3420` „Innergemeinschaftlicher Erwerb 7 % Vorsteuer und 7 % Umsatzsteuer“ und `5425`/`3425` „Innergemeinschaftlicher Erwerb 19 % Vorsteuer und 19 % Umsatzsteuer“ (Kennzeichen „U AV“), `1404`/`1574` „Abziehbare Vorsteuer aus innergemeinschaftlichem Erwerb 19 %“, `3804`/`1774` „Umsatzsteuer aus innergemeinschaftlichem Erwerb 19 %“; Textlage mit pypdf ausgelesen
- DATEV eG, Kontenrahmenlisten SKR04 (Art.-Nr. 11175) und SKR03 (Art.-Nr. 11174), „Gültig für 2025“, wie oben, am 29.11.2026 erneut abgerufen über das Hilfedokument Dok.-Nr. 1029365 (Download in der Browsersitzung der Seite; ebenso die Kontenrahmenänderungen 2025/2026 beider Listen, keines dieser Konten genannt), Textlage mit pypdf gelesen: `5420-5424`, `5425-5429`, `1402`, `1404`, `3802`, `3804` (SKR03 `3420-3424`, `3425-3429`, `1572`, `1574`, `1772`, `1774`) wie in der Liste 2026 (Abschnitt „Listen 2025“)
