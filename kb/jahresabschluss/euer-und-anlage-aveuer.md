---
type: Recherche
title: Einnahmenüberschussrechnung mit Anlage EÜR und Anlage AVEÜR 2026
description: Wer den Gewinn nach § 4 Abs. 3 EStG ermitteln darf (Grenzen des § 141 AO und des § 241a HGB), Zufluss-Abfluss-Prinzip mit Zehn-Tage-Regel, Umsatzsteuer in der Einnahmenüberschussrechnung, Aufbau der Anlage EÜR 2026 und der Anlage AVEÜR mit Zeilen, Zuordnung der Zeilen 2025 zu 2026, elektronische Übermittlung, die EÜR als Bericht über ein doppeltes Journal, mit durchgerechnetem Beispiel einer Freiberuflerin; öffnen, bevor eine EÜR berechnet, aus Buchungen abgeleitet oder in Software abgebildet wird.
tags: [jahresabschluss, euer, aveuer, zufluss-abfluss, umsatzsteuer, freiberufler, 2026]
status: stable
---

# Einnahmenüberschussrechnung mit Anlage EÜR und Anlage AVEÜR 2026

## Ergebnis

### Wer die Einnahmenüberschussrechnung nutzen darf
Wer nicht gesetzlich verpflichtet ist, Bücher zu führen und Abschlüsse zu machen, und das auch nicht freiwillig tut, kann als Gewinn den Überschuss der Betriebseinnahmen über die Betriebsausgaben ansetzen (§ 4 Abs. 3 Satz 1 EStG, R 4.5 Abs. 1 Satz 1 EStR).

| Wer | Buchführungspflicht | Folge |
|---|---|---|
| GmbH, UG | ja: Handelsgesellschaft, die Vorschriften für Kaufleute gelten (§ 13 Abs. 3 GmbHG, § 6 Abs. 1, § 238 Abs. 1 HGB), damit auch steuerlich (§ 140 AO) | keine EÜR, Bilanz |
| Einzelkaufmann | ja, außer er weist an zwei aufeinander folgenden Abschlussstichtagen jeweils nicht mehr als 800.000 Euro Umsatzerlöse und 80.000 Euro Jahresüberschuss aus; bei Neugründung genügt der erste Stichtag (§ 241a, § 242 Abs. 4 HGB) | unter den Grenzen EÜR möglich |
| Gewerbetreibender ohne Kaufmannseigenschaft, Land- und Forstwirt | erst, wenn die Finanzbehörde für den einzelnen Betrieb mehr als 800.000 Euro Gesamtumsatz im Kalenderjahr oder mehr als 80.000 Euro Gewinn (Gewerbebetrieb: im Wirtschaftsjahr, Land- und Forstwirtschaft: im Kalenderjahr) feststellt, und dann vom Beginn des Wirtschaftsjahrs an, das auf die Mitteilung folgt (§ 141 Abs. 1 Satz 1 Nr. 1, 4 und 5, Abs. 2 Satz 1 AO) | bis dahin EÜR |
| Freiberufler (§ 18 EStG) | § 141 AO nennt nur gewerbliche Unternehmer und Land- und Forstwirte; eine Umsatz- oder Gewinngrenze für Freiberufler enthält die Vorschrift nicht | EÜR ohne Größengrenze, solange nicht freiwillig bilanziert wird |

- Ob eine Tätigkeit freiberuflich oder gewerblich ist und ob ein Gewerbetreibender Kaufmann ist: Einzelfallfrage.
- Für jeden Betrieb eine eigene Anlage EÜR (Anleitung, Einleitung).
- Personengesellschaften mit EÜR übermitteln zusätzlich je Beteiligtem die Anlagen ER, SE und AVSE; siehe [Feststellungserklärung](feststellungserklaerung-personengesellschaft.md).

### Hinweis, wenn eine Grenze des § 141 AO überschritten ist
Was die Quellen sagen:

- § 141 Abs. 1 Satz 1 AO (Wortlaut am 25.11.2026): Die Pflicht trifft gewerbliche Unternehmer und Land- und Forstwirte, die „nach den Feststellungen der Finanzbehörde für den einzelnen Betrieb 1. einen Gesamtumsatz im Sinne des § 19 Absatz 2 Satz 1 des Umsatzsteuergesetzes von mehr als 800 000 Euro im Kalenderjahr oder ... 4. einen Gewinn aus Gewerbebetrieb von mehr als 80 000 Euro im Wirtschaftsjahr“ gehabt haben. Abs. 2 Satz 1: „vom Beginn des Wirtschaftsjahrs an zu erfüllen, das auf die Bekanntgabe der Mitteilung folgt“.
- § 19 Abs. 2 Satz 1 UStG: „Gesamtumsatz ist die nach vereinnahmten Entgelten berechnete Summe der vom Unternehmer ausgeführten steuerbaren Umsätze im Sinne des § 1 Absatz 1 Nummer 1“ abzüglich bestimmter steuerfreier Umsätze; Satz 2 nimmt die Umsätze mit Wirtschaftsgütern des Anlagevermögens aus. Abschnitt 19.2 Abs. 1 Satz 1 UStAE: nach vereinnahmten Entgelten (§ 10 Abs. 1 UStG), also ohne Umsatzsteuer.
- AEAO zu § 141 (AO-Handbuch 2026): Unter die Vorschrift fallen gewerbliche Unternehmer und Land- und Forstwirte, „nicht jedoch Freiberufler“; sie gilt nur, wenn sich nicht schon aus § 140 AO eine Pflicht ergibt, und auch neben dem Wahlrecht nach § 241a HGB. Die Grenzen „beziehen sich grundsätzlich auf den einzelnen Betrieb“. Für die Gewinngrenze bleiben erhöhte Absetzungen und Sonderabschreibungen unberücksichtigt (§ 7a Abs. 6 EStG). Beim einmaligen Überschreiten „soll auf Antrag nach § 148 AO Befreiung“ bewilligt werden, wenn kein späteres Überschreiten zu erwarten ist.

Regel der Software (Warnung `buchfuehrungsgrenze_ueberschritten`; sie entscheidet keinen Betrag und sperrt nichts):

1. Verglichen wird je Betrieb und Jahr: der Gesamtumsatz des Kalenderjahres, gerechnet aus den vereinnahmten Entgelten ohne Umsatzsteuer der steuerbaren Umsätze dieses Betriebs (abzüglich der in § 19 Abs. 2 Satz 1 UStG genannten steuerfreien Umsätze), mit 800.000 Euro, und der Gewinn der Einnahmenüberschussrechnung des Wirtschaftsjahres, zuzüglich erhöhter Absetzungen und Sonderabschreibungen, mit 80.000 Euro. Nicht verglichen werden die Betriebseinnahmen der Anlage EÜR: Sie enthalten die vereinnahmte Umsatzsteuer und Erstattungen. Verkäufe von Anlagevermögen zählt die Software mit (§ 141 verweist nur auf Satz 1); die Warnung kommt damit eher früher.
2. Sie erscheint, wenn eine der beiden Größen die Grenze übersteigt („mehr als“: 80.000,00 nicht, 80.000,01 schon), für einen Betrieb mit Einkünften aus Gewerbebetrieb oder ohne erfasste Einkunftsart; nicht für einen Betrieb mit Einkünften aus selbständiger Arbeit. Ob die Person Kaufmann ist, muss die Software dafür nicht wissen: Die Warnung nennt beide Folgen, ohne zu entscheiden.
3. Wortlaut (neutral, mit nächstem Schritt): „Der Gewinn dieses Betriebs liegt {Jahr} bei {Betrag} Euro und damit über 80.000 Euro.“ beziehungsweise „Der Gesamtumsatz dieses Betriebs liegt {Jahr} bei {Betrag} Euro und damit über 800.000 Euro.“, dann: „Bei einem Gewerbebetrieb kann das Finanzamt deshalb verlangen, dass du Bücher führst und Abschlüsse machst, ab dem Wirtschaftsjahr nach seiner Mitteilung. Für Kaufleute gelten eigene Grenzen nach dem Handelsgesetzbuch. Hast du eine Mitteilung des Finanzamts erhalten, trag das Datum ihrer Bekanntgabe ein.“
4. Ist das Datum einer Mitteilung erfasst, lehnt die Software die Einnahmenüberschussrechnung ab dem folgenden Wirtschaftsjahr ab (Tabelle oben).

### Zufluss und Abfluss
- Einnahmen gehören in das Kalenderjahr, in dem sie zufließen; Ausgaben in das Jahr, in dem sie geleistet werden (§ 11 Abs. 1 Satz 1, Abs. 2 Satz 1 EStG). Rechnungsdatum und Leistungsdatum entscheiden nicht.
- Zehn-Tage-Regel: Regelmäßig wiederkehrende Einnahmen und Ausgaben, die kurze Zeit vor Beginn oder nach Ende des Jahrs fließen, zu dem sie wirtschaftlich gehören, zählen zu diesem Jahr (§ 11 Abs. 1 Satz 2, Abs. 2 Satz 2 EStG). „Kurze Zeit“ ist in der Regel ein Zeitraum bis zu zehn Tagen; innerhalb dieses Zeitraums müssen die Zahlungen fällig und geleistet sein (H 11 „Allgemeines“ EStH).
- Umsatzsteuer-Vorauszahlungen und -Erstattungen sind regelmäßig wiederkehrend (H 11 „Umsatzsteuervorauszahlungen/-erstattungen“ EStH). Verschiebt sich die Fälligkeit nach § 108 Abs. 3 AO auf den nächsten Werktag, zählt die Zahlung nur dann zum alten Jahr, wenn sie innerhalb der zehn Tage geleistet wurde (H 11 „Allgemeines“).
- Lastschrift: Bei erteiltem Mandat, gedecktem Konto und Abgabe der Voranmeldung bis zum 10. Januar gilt der Abfluss am Fälligkeitstag als erfolgt, auch wenn später belastet wird (Anleitung zu Zeile 59).
- Vorauszahlungen für eine Nutzungsüberlassung von mehr als fünf Jahren sind gleichmäßig zu verteilen (§ 11 Abs. 2 Satz 3 EStG).
- Ausnahmen vom Zahlungsprinzip in der EÜR selbst: abnutzbare Anlagegüter nur über AfA, Sofortabzug oder Sammelposten (§ 4 Abs. 3 Satz 3 EStG); nicht abnutzbare Anlagegüter, Anteile an Kapitalgesellschaften, Wertpapiere, Grund und Boden und Gebäude des Umlaufvermögens erst bei Zufluss des Veräußerungserlöses oder Entnahme (Satz 4); durchlaufende Posten bleiben außer Ansatz (Satz 2).

### Umsatzsteuer in der Einnahmenüberschussrechnung
Für Unternehmer mit Regelbesteuerung ist die Umsatzsteuer kein durchlaufender Posten, sondern läuft über eigene Zeilen:

| Vorgang | Zeile der Anlage EÜR 2026 | Zeitpunkt |
|---|---|---|
| Umsatzsteuerpflichtige Betriebseinnahmen, netto | 15 | Zufluss |
| Steuerfreie und nicht steuerbare Betriebseinnahmen, Umsätze zu 0 Prozent, Umsätze mit Steuerschuld des Leistungsempfängers | 16 | Zufluss |
| Vereinnahmte Umsatzsteuer; Umsatzsteuer auf unentgeltliche Wertabgaben | 17 | Vereinnahmung; bei Wertabgaben Entstehung |
| Vom Finanzamt erstattete oder verrechnete Umsatzsteuer | 18 | Zufluss, Zehn-Tage-Regel |
| Betriebsausgaben mit abziehbarer Vorsteuer, netto | jeweilige Ausgabenzeile | Abfluss |
| Gezahlte, nach § 15 UStG abziehbare Vorsteuer, auch aus der Anschaffung von Anlagegütern | 58 | Bezahlung der Rechnung |
| An das Finanzamt gezahlte oder verrechnete Umsatzsteuer | 59 | Abfluss, Zehn-Tage-Regel |

- Ausgaben ohne Vorsteuerabzug stehen brutto in der jeweiligen Ausgabenzeile (Anleitung zu Zeile 58).
- Eingangsleistungen nach § 13b UStG und innergemeinschaftliche Erwerbe: Die Rechnung enthält keine Vorsteuer, Zeile 58 bleibt leer (Anleitung zu Zeile 58). Geschuldete Steuer und Vorsteuerabzug begegnen sich in der Voranmeldung und wirken nur über die Zahlung an das Finanzamt.
- Kleinunternehmer tragen ihre Einnahmen mit dem vereinnahmten Gesamtbetrag in Zeile 12 ein, die Zeilen 15 bis 17 in der Regel nicht (Anleitung zu Zeile 12).
- Folge: Über die Jahre gleicht sich die Umsatzsteuer aus, im einzelnen Jahr nicht. Eine am Jahresende noch nicht gezahlte Vorauszahlung erhöht den Gewinn des alten Jahrs und mindert den des neuen.
- Zinsen zur Umsatzsteuer gehören in Zeile 57, Verspätungs- und Säumniszuschläge in Zeile 61 (Anleitung zu Zeile 59).

### Anlage EÜR 2026
Bekanntgegeben mit BMF-Schreiben vom 01.09.2026 (IV C 6 - S 2142/00024/010/001); Vordruck und Anleitung Stand August 2026.

| Abschnitt | Zeilen | Inhalt | Summe (Kennzahl) |
|---|---|---|---|
| Allgemeine Angaben | 1 bis 11 | Steuernummer, abweichendes Wirtschaftsjahr, Art und Rechtsform des Betriebs, Einkunftsart (1 Land- und Forstwirtschaft, 2 Gewerbebetrieb, 3 selbständige Arbeit), Betriebsinhaber, Beendigung, Grundstücksentnahme | |
| 1. Betriebseinnahmen | 12 bis 23 | Kleinunternehmer (12, 13), § 24 UStG (14), umsatzsteuerpflichtige (15), steuerfreie und nicht steuerbare (16), vereinnahmte Umsatzsteuer (17), erstattete Umsatzsteuer (18), Veräußerung oder Entnahme von Anlagevermögen (19), private Kfz-Nutzung (20), sonstige Entnahmen (21), Auflösung von Rücklagen (22) | Zeile 23 (159) |
| 2. Betriebsausgaben | 24 bis 76 | Pauschalen und Beträge aus der Anlage LuF (24 bis 27: Pauschale für bestimmte Berufsgruppen 24, Richtbeträge für Weinbaubetriebe 25, Pauschale für Forstwirte 26, Rücklage Tierbewertung 27), Waren und Material (29), Fremdleistungen (30), Personal (31), AfA (32 bis 34), Sonderabschreibungen (35), geringwertige Wirtschaftsgüter (37), Auflösung Sammelposten (38), Restbuchwerte ausgeschiedener Anlagegüter (39), Raumkosten und sonstige Grundstücksaufwendungen ohne häusliches Arbeitszimmer (40 bis 43, darin doppelte Haushaltsführung 41), sonstige unbeschränkt abziehbare Ausgaben (44 bis 61, darin Vorsteuer 58, gezahlte Umsatzsteuer 59 und die Übertragung von Rücklagen aus Zeile 103 in Zeile 60), Zwischensummen in den Zeilen 28 und 62, beschränkt abziehbare Ausgaben mit den Spalten „nicht abziehbar“ und „abziehbar“ (63 bis 68), Kfz- und Fahrtkosten (69 bis 74), nicht abziehbare Beträge (75) | Zeile 76 (199) |
| 3. Ermittlung des Gewinns | 77 bis 99 | Einnahmen minus Ausgaben, steuerfreie Einnahmen, nicht abziehbare Ausgaben, Investitionsabzugsbeträge nach § 7g EStG, Wechsel der Gewinnermittlungsart (90), Ergebnisanteile aus Personengesellschaften (92), Teileinkünfteverfahren, Hinzurechnung nach § 4 Abs. 4a EStG (97) | Zeile 98 (219) steuerpflichtiger Gewinn oder Verlust |
| 4. Ergänzende Angaben | 100 bis 106 | Rücklagen, stille Reserven, Ausgleichsposten | |
| 5. Einzelunternehmen | 107 bis 108 | Entnahmen und Einlagen im Sinne des § 4 Abs. 4a EStG | 122, 123 |

Zeilen 29 bis 31 und 40 bis 52 im Einzelnen, am 27.11.2026 aus den gerenderten Seiten 2 des Vordrucks (PDF-Seite 4 des BMF-Schreibens) abgelesen, Bezeichnung gekürzt:

| Zeile | Bezeichnung im Vordruck | Kennzahl |
|---|---|---|
| 29 | Waren, Rohstoffe und Hilfsstoffe einschließlich der Nebenkosten | 100 |
| 30 | Bezogene Fremdleistungen | 110 |
| 31 | Ausgaben für eigenes Personal | 120 |
| 40 | Miete/Pacht für Geschäftsräume und betrieblich genutzte Grundstücke | 150 |
| 41 | Aufwendungen für doppelte Haushaltsführung (z. B. Miete) | 152 |
| 42 | Sonstige Aufwendungen für betrieblich genutzte Grundstücke (ohne Schuldzinsen und AfA) | 151 |
| 43 | in Zeile 42 enthaltene Erhaltungsaufwendungen (davon-Angabe, keine eigene Ausgabe) | 153 |
| 44 | Aufwendungen für Telekommunikation (z. B. Telefon, Internet) | 280 |
| 45 | Übernachtungs- und Reisenebenkosten bei Geschäftsreisen des Steuerpflichtigen | 221 |
| 46 | Fortbildungskosten (ohne Reisekosten) | 281 |
| 47 | Kosten für Rechts- und Steuerberatung, Buchführung | 194 |
| 48 | Miete/Leasing für bewegliche Wirtschaftsgüter (ohne Kfz) | 222 |
| 49 | Erhaltungsaufwendungen (z. B. Instandhaltung, Wartung, Reparatur; ohne solche für Gebäude und Kfz) | 225 |
| 50 | Beiträge, Gebühren, Abgaben und Versicherungen (ohne solche für Gebäude und Kfz) | 223 |
| 51 | Laufende EDV-Kosten (z. B. Beratung, Wartung, Reparatur) | 228 |
| 52 | Arbeitsmittel (z. B. Bürobedarf, Porto, Fachliteratur) | 229 |

- Körperschaften ohne Buchführungspflicht füllen nur bis Zeile 76 aus (BMF-Schreiben vom 01.09.2026).
- Weitere Anlagen: AVEÜR (immer Bestandteil), SZ bei Einzelunternehmen mit Schuldzinsen über 2.050 Euro ohne die Zinsen für Anlagevermögen, LuF, sowie ER, SE und AVSE bei Mitunternehmerschaften (BMF-Schreiben vom 01.09.2026).
- Nicht betroffene Zeilen bleiben leer, auch nicht „0,00“ (Anleitung, Einleitung).

### Anlage AVEÜR 2026
| Zeilen | Gruppe |
|---|---|
| 4 bis 22 | Grundstücke und grundstücksgleiche Rechte: Grund und Boden (4 bis 8), Gebäude (9 bis 15, Sonderabschreibungen nach § 7b EStG Zeile 12, AfA Zeile 13), Andere (16 bis 21, AfA Zeile 19); Summe der AfA in Zeile 22 (Kz 190) |
| 23 bis 33 | Häusliches Arbeitszimmer: Anteil Grund und Boden (23 bis 27), Gebäudeteil (28 bis 33); AfA des Gebäudeteils Zeile 31 (Kz 214), zu erfassen in Zeile 66 der Anlage EÜR |
| 34 bis 39 | Immaterielle Wirtschaftsgüter; AfA in Zeile 37 (Kz 324) |
| 40 bis 63 | Bewegliche Wirtschaftsgüter ohne geringwertige: Kfz (40 bis 47, Zeile 47 Angabe Elektro- oder Hybridelektrofahrzeug, Kz 407), Büroausstattung (48 bis 54), Andere (55 bis 61); Summe Sonderabschreibungen nach § 7g Abs. 5 und 6 EStG Zeile 62 (Kz 480, aus 43, 51, 58), Summe AfA Zeile 63 (Kz 490, aus 44, 52, 59) |
| 64 bis 82 | Sammelposten aus 2026 (64 bis 66: Bildung, Auflösungsbetrag, Buchwert am Ende), 2025 (67 bis 70), 2024 (71 bis 74), 2023 (75 bis 78) und 2022 (79 bis 81); Summe der Auflösungsbeträge Zeile 82 (Kz 499, aus 65, 69, 73, 77, 81) |
| 83 bis 92 | Finanzanlagen: Anteile im Teileinkünfteverfahren bzw. § 8b KStG (83 bis 87), Andere (88 bis 92) |
| 93 bis 96 | Umlaufvermögen im Sinne des § 4 Abs. 3 Satz 4 EStG bzw. § 32b Abs. 2 Satz 1 Nr. 2 Satz 2 Buchst. c EStG; Abgänge in Zeile 95, zu erfassen in Zeile 29 der Anlage EÜR |

Zeilen und Gruppen am 27.11.2026 aus den gerenderten Seiten 1 bis 4 des Vordrucks (PDF-Seiten 7 bis 10 des BMF-Schreibens) abgelesen.

- Je Gruppe: Summe der Anschaffungs- oder Herstellungskosten oder Einlagewerte, Buchwerte zu Beginn, Zugänge, Sonderabschreibungen, AfA, Abgänge, Buchwerte am Ende. Buchwert am Ende = Buchwert zu Beginn + Zugänge - Sonderabschreibungen - AfA oder Auflösungsbeträge - Abgänge; er ist der Anfangswert des Folgejahrs (Anleitung zur Anlage AVEÜR).
- Übertrag in die Anlage EÜR: Zeile 22 in Zeile 32, Zeile 37 in Zeile 33, Zeile 63 in Zeile 34, Zeile 82 in Zeile 38, Sonderabschreibungen (Zeilen 12 und 62) in Zeile 35, Abgänge des Anlagevermögens (Zeilen 7, 14, 20, 26, 32, 38, 45, 53, 60, 86, 91) in Zeile 39, AfA des Arbeitszimmers (Zeile 31) in Zeile 66, Abgänge des Umlaufvermögens (Zeile 95) in Zeile 29. Berichtigt am 27.11.2026: Vorher hieß es pauschal „Abgänge in Zeile 39“; der Vordruck führt Zeile 95 ausdrücklich zu Zeile 29 der Anlage EÜR.
- Es werden Summen je Gruppe übermittelt; die Einzelbezeichnung der Wirtschaftsgüter im Datensatz ist freiwillig (Anleitung). Das Verzeichnis nach § 4 Abs. 3 Satz 5 EStG mit den einzelnen Wirtschaftsgütern ist trotzdem zu führen.
- Geringwertige Wirtschaftsgüter werden nicht in die Anlage AVEÜR eingetragen (Anleitung zu Zeile 37). Computerhardware und Software mit einjähriger Nutzungsdauer sind einzutragen, auch wenn sie im Anschaffungsjahr voll abgeschrieben werden (Anleitung zu den Zeilen 32 bis 34).
- Nachträgliche Minderungen der Anschaffungskosten sind negative Zugänge (Anleitung).

### Anlage EÜR und Anlage AVEÜR 2025 (Wirtschaftsjahr 2025)
Bekanntgegeben mit BMF-Schreiben vom 29.08.2025 (IV C 6 - S 2142/00023/010/001); Vordruck Stand August 2025, Anleitung „August 2025 - Version 1.9.1.1“. Vordrucke 2025 und 2026 wurden am 27.11.2026 Zeile für Zeile verglichen (Text beider PDF-Dateien, Zeilennummer mit Bezeichnung und Kennzahl).

- **Eine eingefügte Zeile.** 2026 kam Zeile 27 „Bildung Rücklage Tierbewertung bei Land- und Forstwirten (Übertrag aus Zeile 18 der Anlage LuF)“ hinzu. 2025 steht in Zeile 27 „Waren, Rohstoffe und Hilfsstoffe einschließlich der Nebenkosten“ (Kennzahl 100, 2026 Zeile 29), Zeile 28 ist in beiden Jahren der Übertrag der Zeilen 24 bis 27.
- **Zuordnung:** Zeilen 1 bis 26 und 28 gleich; Waren 2025 Zeile 27 = 2026 Zeile 29; jede andere Zeile 2025 Nr. n ab 29 = 2026 Nr. n + 1 (bis 2025 Zeile 107 = 2026 Zeile 108). Bezeichnungen und Kennzahlen sind gleich (bis auf den Auswahltext der Zeile 10: 2025 „Veräußert oder Aufgabe“, 2026 „Veräußerung oder Aufgabe“); geändert sind sonst nur Verweise auf andere Zeilen und die Jahre der Investitionsabzugsbeträge (2025: aus 2022, 2023, 2024 in den Zeilen 84 bis 86).
- **Anlage AVEÜR 2025:** Zeilen, Gruppen und Kennzahlen gleich 2026; nur die Übertragszeilen der Anlage EÜR sind um eins kleiner: Zeile 22 in Zeile 31, Zeile 37 in Zeile 32, Zeile 63 in Zeile 33, Zeile 82 in Zeile 37, Sonderabschreibungen (Zeilen 12 und 62) in Zeile 34, Abgänge in Zeile 38, AfA des häuslichen Arbeitszimmers (Zeile 31) in Zeile 65, Abgänge des Umlaufvermögens (Zeile 95) in Zeile 27. Sammelposten aus 2025 bis 2021.
- Körperschaften ohne Buchführungspflicht füllen 2025 „bis zu Zeile 75“ aus (BMF-Schreiben vom 29.08.2025).

| Inhalt | Kennzahl | Zeile 2025 | Zeile 2026 |
|---|---|---|---|
| Einkunftsart | 103 | 8 | 8 |
| Kleinunternehmer; davon nicht steuerbar | 111; 119 | 12; 13 | 12; 13 |
| umsatzsteuerpflichtige Betriebseinnahmen | 112 | 15 | 15 |
| steuerfreie und nicht steuerbare Betriebseinnahmen, § 13b | 103 | 16 | 16 |
| vereinnahmte Umsatzsteuer; erstattete Umsatzsteuer | 140; 141 | 17; 18 | 17; 18 |
| Veräußerung oder Entnahme von Anlagevermögen; private Kfz-Nutzung; sonstige Entnahmen | 102; 106; 108 | 19; 20; 21 | 19; 20; 21 |
| Summe Betriebseinnahmen | 159 | 23 | 23 |
| Betriebsausgabenpauschale für bestimmte Berufsgruppen | 195 | 24 | 24 |
| Rücklage Tierbewertung (Land- und Forstwirte) | | keine | 27 |
| Waren, Rohstoffe und Hilfsstoffe | 100 | 27 | 29 |
| Fremdleistungen; eigenes Personal | 110; 120 | 29; 30 | 30; 31 |
| AfA Grundstücke; immaterielle; bewegliche Wirtschaftsgüter | 136; 131; 130 | 31; 32; 33 | 32; 33; 34 |
| Sonderabschreibungen; Herabsetzungsbeträge § 7g | 134; 138 | 34; 35 | 35; 36 |
| geringwertige Wirtschaftsgüter; Auflösung Sammelposten; Restbuchwerte | 132; 137; 135 | 36; 37; 38 | 37; 38; 39 |
| Miete Geschäftsräume; doppelte Haushaltsführung; sonstige Grundstücksaufwendungen; darin Erhaltung | 150; 152; 151; 153 | 39 bis 42 | 40 bis 43 |
| Telekommunikation; Reisenebenkosten; Fortbildung; Rechts- und Steuerberatung | 280; 221; 281; 194 | 43 bis 46 | 44 bis 47 |
| Miete/Leasing bewegliche WG; Erhaltung; Beiträge und Versicherungen; EDV; Arbeitsmittel | 222; 225; 223; 228; 229 | 47 bis 51 | 48 bis 52 |
| Abfall; Verpackung und Transport; Werbekosten | 226; 227; 224 | 52 bis 54 | 53 bis 55 |
| Schuldzinsen Anlagevermögen; übrige Schuldzinsen | 232; 234 | 55; 56 | 56; 57 |
| gezahlte Vorsteuer; an das Finanzamt gezahlte Umsatzsteuer | 185; 186 | 57; 58 | 58; 59 |
| übrige unbeschränkt abziehbare Betriebsausgaben | 183 | 60 | 61 |
| Geschenke; Bewirtung; Verpflegung | 164/174; 165/175; 171 | 62; 63; 64 | 63; 64; 65 |
| häusliches Arbeitszimmer; Tagespauschale; sonstige beschränkt abziehbare | 162/172; 163; 168/177 | 65; 66; 67 | 66; 67; 68 |
| Kfz: Leasing; Steuern, Versicherungen, Maut; sonstige Fahrtkosten; Nutzungseinlage | 144; 145; 146; 147 | 68 bis 71 | 69 bis 72 |
| Wege Wohnung und Betriebsstätte (minus); Entfernungspauschale (plus) | 142; 176 | 72; 73 | 73; 74 |
| nicht abziehbare Beträge; Summe Betriebsausgaben | 139; 199 | 74; 75 | 75; 76 |
| Investitionsabzugsbeträge § 7g Abs. 1; Wechsel der Gewinnermittlungsart | 187; 250 | 88; 89 | 89; 90 |
| Ergebnisanteile aus Personengesellschaften; korrigierter Gewinn | 255; 290 | 91; 92 | 92; 93 |
| Gewinn vor § 4 Abs. 4a; Hinzurechnung § 4 Abs. 4a; steuerpflichtiger Gewinn | 293; 271; 219 | 95; 96; 97 | 96; 97; 98 |
| Entnahmen; Einlagen (§ 4 Abs. 4a) | 122; 123 | 106; 107 | 107; 108 |

Inhaltliche Unterschiede der Anleitung 2025 gegenüber 2026 (Textvergleich, nur was die Rechnung berührt):

- Entfernungspauschale 2025 „0,30 € je Entfernungskilometer für die ersten 20 km und 0,38 € für jeden weiteren km“, auch bei Familienheimfahrten; 2026 0,38 Euro ab dem ersten Kilometer (siehe [Kfz des Einzelunternehmers](../einkommensteuer/kfz-nutzung-einzelunternehmer.md)). Pauschale für Fahrten mit einem Privatfahrzeug (Zeile 71 / 72) in beiden Jahren 0,30 Euro je gefahrenem Kilometer.
- Kostendeckelung bei der privaten Kfz-Nutzung (Zeile 20): Die Anleitung 2025 ist kürzer („Der anzusetzende Nutzungswert berechnet sich aus den tatsächlichen Kfz-Kosten abzüglich der Fahrtkosten für Wege zwischen Wohnung und erster Betriebsstätte (Zeile 72). Die tatsächlichen Kosten sind die Kfz-Kosten (Zeilen 68 bis 70), die auf Kfz entfallende AfA (enthalten in Zeile 33) und die auf Kfz entfallenden Schuldzinsen (enthalten in Zeile 55).“), die Rechnung ist dieselbe.
- Steuerfreie Einnahmen nach § 3 Nr. 26, 26a, 26b EStG: 2025 höchstens 3.000 Euro (Übungsleiter, Betreuer) und 840 Euro (Ehrenamt), 2026 3.300 und 960 Euro.
- Steuerbegünstigte Körperschaften: Besteuerungsgrenze 2025 „45.000 €“, 2026 „50.000 €“ (Einleitung der Anleitung).
- Bewirtung: 2026 verlangt die Anleitung Rechnungen aus einem System mit zertifizierter technischer Sicherheitseinrichtung, 2025 „maschinell erstellte und maschinell registrierte Rechnungen“.

### Übermittlung
- Die EÜR ist nach amtlich vorgeschriebenem Datensatz durch Datenfernübertragung zu übermitteln, authentifiziert (§ 60 Abs. 4 Satz 1 EStDV, BMF-Schreiben vom 01.09.2026 mit Verweis auf § 87a Abs. 6 AO). Papier nur im Härtefall auf Antrag (§ 60 Abs. 4 Satz 2 EStDV, § 150 Abs. 8 AO).
- § 60 EStDV („Unterlagen zur Steuererklärung“) behandelt die EÜR als Unterlage zur Steuererklärung; eine eigene Frist nennt die Vorschrift nicht. Die EÜR läuft daher mit der Einkommensteuer- oder Feststellungserklärung ab, zu der sie gehört (§ 149 Abs. 2 und 3 AO; Folgerung, siehe [Jahreserklärungen nach Rechtsform](../fristen/jahreserklaerungen-nach-rechtsform.md)).
- Eine abgegebene EÜR wird nicht nach den Regeln der Bilanzberichtigung oder Bilanzänderung geändert; § 4 Abs. 2 EStG gilt für sie nicht (H 4.5 (1) „Änderung der EÜR“ EStH).

### Die EÜR als Bericht über ein doppeltes Journal
Ein Journal mit Soll und Haben bucht Forderungen und Verbindlichkeiten bei Rechnung; die EÜR fragt nach der Zahlung. Der Bericht braucht deshalb je Erlös- und Aufwandsbuchung das Datum des Zahlungsausgleichs. Zuordnung in Grundzügen (Kontenbereiche wie in [Gliederung von Bilanz und GuV](gliederung-bilanz-und-guv.md), dort für Kapitalgesellschaften beschrieben):

| Im Journal | Speist | Regel |
|---|---|---|
| Erlöskonten, je Steuerschlüssel | Zeile 15 (steuerpflichtig), 16 (steuerfrei, nicht steuerbar, § 13b), 12 (Kleinunternehmer) | Nettobetrag im Jahr des Zahlungseingangs |
| Umsatzsteuer aus Ausgangsrechnungen | Zeile 17 | Steueranteil des Zahlungseingangs |
| Aufwandskonten | Zeilen 29 bis 31, 40 bis 57, 61, 63 bis 75, je Kontoart | Nettobetrag im Jahr der Zahlung; brutto, wenn kein Vorsteuerabzug |
| Wareneingangskonten: SKR04 `5200` (ohne Steuerfunktion), `5300-5309` (7 Prozent Vorsteuer), `5400-5409` (19 Prozent Vorsteuer); SKR03 `3200`, `3300-3309`, `3400-3409` | Zeile 29 (2025: Zeile 27), Kennzahl 100 | Nettobetrag im Jahr der Zahlung, bei allen drei Konten dieselbe Zeile; die Vorsteuer geht über den Steuerschlüssel in Zeile 58 (2025: Zeile 57). Folgerung aus der Bezeichnung der Zeile „Waren, Rohstoffe und Hilfsstoffe einschließlich der Nebenkosten“ und der Funktion „Wareneingang“ der Konten in den Listen 2026 ([Konten je Funktion](../accounting/konten-je-funktion-skr03-skr04.md)); der Satz im Kontonamen bestimmt die Vorsteuer, nicht die Zeile |
| Wareneinkauf als innergemeinschaftlicher Erwerb: SKR04 `5420-5424` (7 Prozent), `5425-5429` (19 Prozent); SKR03 `3420-3424`, `3425-3429` (Funktion in den Listen 2025 und 2026 gleich, [Konten je Funktion](../accounting/konten-je-funktion-skr03-skr04.md), Abschnitt „Listen 2025“) | Zeile 29 (2025: Zeile 27), Kennzahl 100 | Nettobetrag im Jahr der Zahlung, dieselbe Zeile wie die übrigen Wareneingangskonten (Folgerung wie dort). Keine Vorsteuer in Zeile 58 (2025: Zeile 57): „In Eingangsrechnungen aus innergemeinschaftlichen Erwerben und aus Leistungen im Sinne des § 13b UStG sind keine Vorsteuerbeträge enthalten“ (Anleitung zu Zeile 58); Erwerbsteuer und Vorsteuer daraus heben sich in der Voranmeldung auf (Kennzahl 89 oder 93 und 61) |
| Vorsteuer aus Eingangsrechnungen | Zeile 58 | Steueranteil der Zahlung |
| Zahlungen an das und vom Finanzamt auf Umsatzsteuer | Zeilen 59 und 18 | Zahlungsdatum, Zehn-Tage-Regel |
| Anlagekonten und Anlagenverzeichnis | Anlage AVEÜR; Zeilen 32 bis 35, 38 | AfA-Lauf, unabhängig von der Zahlung |
| Geringwertige Wirtschaftsgüter | Zeile 37 | Jahr der Anschaffung |
| Anlagenabgang | Zeile 19 (Erlös), Zeile 39 (Restbuchwert) | Erlös bei Zufluss |
| Privatentnahmen und Einlagen | Zeilen 107 und 108; Sach- und Nutzungsentnahmen Zeilen 20 und 21 | |
| Forderungen, Verbindlichkeiten, Rechnungsabgrenzung, Rückstellungen, Wertberichtigungen | nichts | nur Zahlungen zählen |

- Geldbewegungen ohne Erfolgswirkung (Aufnahme und Tilgung von Darlehen, Umbuchungen zwischen Konten) gehören nicht in die EÜR: Darlehensbeträge sind beim Zufluss keine Betriebseinnahmen, Tilgungen keine Betriebsausgaben (H 4.5 (2) EStH „Darlehen“).
- Was einen offenen Posten ausgleicht, ohne dass etwas geleistet wird, ist keine Zahlung (gelesen am 30.11.2026). Ausgaben zählen in dem Jahr, „in dem sie geleistet worden sind“ (§ 11 Abs. 2 Satz 1 EStG), Einnahmen, wenn sie „zugeflossen sind“ (Abs. 1 Satz 1). Die Korrektur eines Lieferanten, die den noch offenen Rest derselben Rechnung mindert, ein abgezogenes Skonto und der Ausfall, die Minderung oder der betrieblich veranlasste Erlass einer eigenen Forderung aus Lieferung oder Leistung bewegen kein Geld und keinen Geldeswert: Der geminderte Betrag wird nie Betriebsausgabe und nie Betriebseinnahme, weder netto (Ausgaben- oder Einnahmenzeile) noch mit seiner Steuer (Zeilen 58 und 17), und die Korrekturbuchung selbst zählt ebenfalls nicht, sonst fiele der Betrag doppelt weg (Folgerung). Das gilt für sofort abziehbare Ausgaben; bei Anlagegütern, deren Kosten unabhängig von der Zahlung abgezogen werden (Absetzung für Abnutzung, geringwertige Wirtschaftsgüter), mindert die Korrektur die Anschaffungskosten, und nur die Steuer folgt der Zahlung (§ 4 Abs. 3 Satz 3 EStG; Folgerung). Ein Erlass aus privaten Gründen ist nicht gemeint (steuerliche Beratung). Eine Rückzahlung des Lieferanten auf schon gezahltes Entgelt wirkt dagegen im Jahr ihres Zuflusses.
- Aufrechnung ist eine Zahlung: „Die Aufrechnung mit einer fälligen Gegenforderung stellt eine Leistung i. S. d. § 11 Abs. 2 dar“ (H 11 „Aufrechnung“ EStH 2025). Wird der Anspruch auf Rückzahlung aus der Korrektur einer schon bezahlten Rechnung mit einer anderen offenen Rechnung desselben Lieferanten aufgerechnet, ist die andere Rechnung mit der Aufrechnung bezahlt und die Rückzahlung im selben Zeitpunkt zugeflossen (Folgerung; die Hinweise nennen nur die Leistung). Als Tag nimmt die Software den Tag der Aufrechnung, wie sie erfasst ist, nicht den Tag, an dem sich die Forderungen zuerst gegenüberstanden (Festlegung des Produkts; Ausgabe und Rückzahlung fallen auf denselben Tag, der Gewinn jedes Jahres ist in beiden Fällen gleich, solange beide Rechnungen voll und sofort abziehbare Ausgaben betreffen). Die Art des Ausgleichs im Journal („Verrechnung“) unterscheidet beides nicht; maßgeblich ist, ob die Verrechnung denselben Posten mindert oder eine Gegenforderung verbraucht.
- Beispiel (synthetisch): Rechnung vom 12.11.2026 über Arbeitsmittel, 1.000,00 netto und 190,00 Vorsteuer, am 26.11.2026 werden 952,00 gezahlt. Korrektur vom 10.12.2026 über 357,00: 238,00 mindern den offenen Rest, 119,00 zahlt der Lieferant am 10.02.2027 zurück. 2026: Zeile 52 mit 800,00, Zeile 58 mit 152,00 (zusammen die gezahlten 952,00), nicht 1.000,00 und 190,00. 2027: 119,00 erhöhen den Gewinn (100,00 und 19,00 Steuer).
- Vorschüsse, Anzahlungen, Teil- und Abschlagszahlungen zählen am Tag der Zahlung, nicht erst mit der Schlussrechnung: Die Grundsätze des § 11 EStG gelten „auch für Vorschüsse, Teil‑ und Abschlagszahlungen“ (R 4.5 Abs. 2 Satz 2 EStR; gelesen am 30.11.2026). Die Verrechnung einer Anzahlung mit der Schlussrechnung ist deshalb keine zweite Zahlung; aus der Schlussrechnung zählt nur, was danach noch fließt. Erhaltene Anzahlung: Entgelt in Zeile 15, Steuer in Zeile 17, im Jahr der Vereinnahmung. Geleistete Anzahlung: Entgelt in der Zeile der späteren Ausgabe, Vorsteuer in Zeile 58, im Jahr der Zahlung. Ausnahme: Das Entgelt einer Anzahlung auf ein Wirtschaftsgut des Anlagevermögens ist noch keine Ausgabe; es wird mit der Anschaffung zu Anschaffungskosten (§ 4 Abs. 3 Satz 3 und 4 EStG, geringwertige Wirtschaftsgüter § 6 Abs. 2 EStG), nur die gezahlte Vorsteuer zählt sofort (Folgerung). Für die Wirtschaftsgüter des Umlaufvermögens, die § 4 Abs. 3 Satz 4 EStG nennt (Anteile, Wertpapiere, Grundstücke), gilt die Ausnahme ebenso. Beispiel (synthetisch): Anzahlung 500,00 und 95,00 Steuer am 15.12.2026 vereinnahmt, Schlussrechnung 2.000,00 und 380,00 im Februar 2027, Rest 1.785,00 am 10.03.2027. 2026: Zeile 15 mit 500,00, Zeile 17 mit 95,00; 2027: 1.500,00 und 285,00.
- Erhaltene Anzahlung ohne deutsche Umsatzsteuer (gelesen am 30.11.2026): Sie zählt im Jahr der Vereinnahmung in der Zeile, in der das Entgelt der Leistung steht (R 4.5 Abs. 2 Satz 2 EStR mit der Anleitung zur Anlage EÜR 2026; die Zeile einer Anzahlung nennt die Anleitung nicht eigens, Folgerung):
  - Steuerfrei nach § 4 UStG (auch Ausfuhr und innergemeinschaftliche Lieferung), nicht steuerbar (Leistungsort im übrigen Gemeinschaftsgebiet oder im Drittland), 0 Prozent nach § 12 Abs. 3 UStG, oder Steuerschuld des Empfängers nach § 13b UStG: Zeile 16 („nach § 4 UStG umsatzsteuerfreien“, „nicht umsatzsteuerbaren Betriebseinnahmen“, „oder für die der Leistungsempfänger die Umsatzsteuer nach § 13b UStG schuldet“). Nichts in Zeile 17.
  - Kleinunternehmer: Zeile 12 mit dem vereinnahmten Gesamtbetrag. Nicht steuerbare Umsätze, Umsätze nach § 19a UStG und Umsätze nach § 19 Abs. 2 Satz 1 Nr. 1 und 2 sowie Satz 2 UStG stehen zusätzlich nachrichtlich in Zeile 13; sie erhöhen die Summe nicht noch einmal.
  - Veräußerung von Anlagevermögen: nicht Zeile 16, sondern Zeile 19 (Zeile 16 gilt „ohne Beträge aus Zeilen 19 bis 21“).
  - Steht bei der Vereinnahmung noch nicht fest, ob deutsche Steuer entsteht, fragt das Produkt; der Betrag wird nicht still nach Zeile 16 gestellt. Vereinnahmte Umsatzsteuer eines anderen Staates behandelt das Produkt nicht, es fragt.
  - Beispiel (synthetisch): Regelbesteuerung, Anzahlungen im Dezember 2026: 1.000,00 eines Unternehmers im übrigen Gemeinschaftsgebiet für eine Beratung, 2.000,00 für eine Ausfuhr, 500,00 für eine Bauleistung nach § 13b UStG: Zeile 16 mit 3.500,00, Zeile 17 leer. Kleinunternehmer mit 300,00 aus dem Inland und 400,00 für die Beratung eines Unternehmers im übrigen Gemeinschaftsgebiet: Zeile 12 mit 700,00, Zeile 13 mit 400,00.
- Geleistete Anzahlung, bevor eine Anzahlungsrechnung vorliegt (gelesen am 30.11.2026): Die Ausgabe ist „für das Kalenderjahr abzusetzen, in dem sie geleistet worden sind“ (§ 11 Abs. 2 Satz 1 EStG), auch als Vorschuss (R 4.5 Abs. 2 Satz 2 EStR); eine Rechnung verlangen beide nicht. Ein Wahlrecht, sie erst mit der Rechnung anzusetzen, gibt es nicht: In einem späteren Jahr wäre sie nicht mehr abziehbar (Folgerung). Beleg ist bis dahin der Bankumsatz mit Eigenbeleg ([Belege](../buchfuehrung/belegfunktion-und-aufbewahrung.md), Abschnitt „Ausgabe bezahlt, Rechnung folgt“). Zeile:
  - Sofort abziehbare Ausgabe (Ware, Dienstleistung): am Tag der Zahlung mit dem gezahlten Betrag, also brutto, in der Zeile der späteren Ausgabe; Zeile 58 bleibt leer, weil es noch keine „in Eingangsrechnungen enthaltenen“ abziehbaren Beträge gibt (Anleitung zu Zeile 58; Folgerung). Anzahlungsrechnung im selben Kalenderjahr: Entgelt in der Zeile der Ausgabe, Steuer in Zeile 58, beides am Tag der Zahlung. Anzahlungsrechnung in einem späteren Jahr: Das Jahr der Zahlung bleibt brutto, Zeile 58 des späteren Jahres enthält die Steuer nicht noch einmal; sie mindert dort die Zahlung an das Finanzamt (Zeile 59) oder erhöht die Erstattung (Zeile 18). Der Gewinn jedes Jahres ist bei beiden Aufteilungen gleich. Kommt keine Rechnung, bleibt es beim Bruttobetrag.
  - Steuer, die der Empfänger schuldet (§ 13b UStG, innergemeinschaftlicher Erwerb): Der Zahlbetrag enthält keine Vorsteuer und zählt ganz in der Zeile der Ausgabe.
  - Wirtschaftsgut des Anlagevermögens (und die in § 4 Abs. 3 Satz 4 EStG genannten Güter des Umlaufvermögens): Vor der Rechnung zählt nichts, weil der Betrag noch Anschaffungskosten werden kann (Folgerung aus § 4 Abs. 3 Satz 3 und 4, § 9b Abs. 1 EStG). Mit der Rechnung zählt der Steuerbetrag, soweit er abziehbar ist (§ 9b Abs. 1 EStG), in Zeile 58 des Jahres der Zahlung; ist dessen Einnahmenüberschussrechnung schon übermittelt, nennt das Produkt Jahr und Betrag, und die Person entscheidet über die Änderung der Erklärung. Ohne Rechnung gehört der ganze Betrag zu den Anschaffungskosten.
  - Nutzungsüberlassung für mehr als fünf Jahre: gleichmäßig zu verteilen (§ 11 Abs. 2 Satz 3 EStG); das Produkt rechnet sie nicht als Anzahlung.
  - Steht die Kategorie der späteren Ausgabe nicht fest, fragt das Produkt vor der Einnahmenüberschussrechnung danach; die Rechnung des Jahres ist bis dahin nicht fertig. Bei Kategorien, deren Abzug der Beleg entscheidet (Bewirtung, Geschenke, Kleidung), zählt die Anzahlung erst mit dem Beleg, dann aber im Jahr der Zahlung (§ 11 Abs. 2 Satz 1 EStG). Frage und Warten sind Festlegung des Produkts.
  - Beispiel (synthetisch): 238,00 am 16.12.2026 für Arbeitsmittel angezahlt, Anzahlungsrechnung über 200,00 und 38,00 am 20.01.2027, Schlussrechnung 1.000,00 und 190,00, Rest 952,00 am 24.02.2027 gezahlt. 2026: Zeile 52 mit 238,00, Zeile 58 leer. 2027: Zeile 52 mit 800,00, Zeile 58 mit 152,00; Kennzahl 66 der Voranmeldung Januar 2027: 38,00.
- Bankentgelt, das die Bank vom Zahlbetrag einbehält: Die Forderung oder Verbindlichkeit ist mit dem vollen Betrag bezahlt; das Entgelt ist am selben Tag eine eigene Betriebsausgabe (Aufwendung, die durch den Betrieb veranlasst ist, § 4 Abs. 4, § 11 Abs. 2 Satz 1 EStG; dass der einbehaltene Teil zugeflossen ist, weil er eine eigene Schuld gegenüber der Bank tilgt, ist eine Folgerung). Mangels eigener Zeile steht es in Zeile 61 „Übrige unbeschränkt abziehbare Betriebsausgaben“ (Kennzahl 183; Folgerung aus der Bezeichnung im Vordruck 2026). Beispiel: Kunde zahlt 1.190,00, gutgeschrieben werden 1.185,50: Zeile 15 mit 1.000,00, Zeile 17 mit 190,00, Zeile 61 mit 4,50.
- Kursdifferenz: Es zählt nur der Euro-Betrag, der tatsächlich geflossen ist. Der Unterschied zwischen dem gebuchten Euro-Betrag des Postens und der Zahlung ist kein eigener Ertrag und kein eigener Aufwand der Einnahmenüberschussrechnung, er steckt schon im Zahlbetrag (§ 11 EStG; die Bücher eines Bilanzierenden führen ihn gesondert, siehe Währungsumrechnung). Enthält der Zahlbetrag deutsche Steuer, bleibt in Zeile 17 oder 58 der Steuerbetrag, der nach § 16 Abs. 6 UStG angemeldet ist; der Rest des Zahlbetrags steht in der Zeile des Entgelts (Festlegung des Produkts, damit die Zeilen zur Voranmeldung passen; der Gewinn ist bei jeder Aufteilung gleich). Beispiele: Rechnung eines ausländischen Anbieters über 100,00 US-Dollar, gebucht mit 89,27, belastet 91,50: Ausgabe 91,50, kein Kursaufwand. Rechnung über 1.000,00 Franken und 190,00 Franken deutsche Steuer, gebucht 1.077,35 und 204,70, belastet 1.290,00: Zeile 58 mit 204,70, Ausgabe 1.085,30.
- Kursdifferenz bei Anlagegütern: Anschaffungskosten bestimmt der „Wechselkurs im Anschaffungszeitpunkt“ (H 6.2 „Ausländische Währung“ EStH 2025); sie ändern sich durch die Zahlung nicht. Der Unterschied zum gezahlten Betrag ist deshalb hier im Jahr der Zahlung eine eigene Betriebsausgabe oder Betriebseinnahme (Folgerung nach dem Vorbild des Fremdwährungsdarlehens: „im Zeitpunkt der Zahlung als Betriebsausgabe, umgerechnet in Euro“, H 4.5 (2) „Fremdwährungsdarlehen“ EStH 2025).
- Minderung des Preises eines Anlageguts nach dem Jahr der Anschaffung (Korrektur, Skonto, Nachlass; gelesen am 30.11.2026): Die Minderung wird im Jahr berücksichtigt, in dem sie eintritt; frühere Jahre bleiben unverändert. „Nachträgliche Minderungen der Anschaffungs- und Herstellungskosten im laufenden Wj. sind als negativer Zugangsbetrag einzutragen“; in den Folgejahren stehen sie in der Summe der Anschaffungskosten (Anleitung zur Anlage AVEÜR 2026). Skonto mindert „erst im Zeitpunkt seiner tatsächlichen Inanspruchnahme“ (H 6.2 „Skonto“ EStH 2025). Die weitere AfA in den Fällen des § 7 Abs. 1 und 2 EStG bemisst sich nach dem geminderten Buchwert oder Restwert: ausdrücklich geregelt für nachträglich bewilligte Zuschüsse (R 7.3 Abs. 4 Satz 2 EStR), für Preisminderungen eine Folgerung daraus und aus § 255 Abs. 1 Satz 3 HGB. Rechnung wie bei nachträglichen Anschaffungskosten ([Anlagenverzeichnis und AfA](anlagenverzeichnis-und-afa.md)), mit umgekehrtem Vorzeichen; bei linearer AfA: (Buchwert zu Beginn des Jahres minus Minderung) geteilt durch die Restnutzungsdauer zu Beginn des Jahres; die Minderung wirkt, als wäre sie zu Jahresbeginn eingetreten (R 7.4 Abs. 9 Satz 3 EStR entsprechend; Restnutzungsdauer: H 7.4 „Nachträgliche Anschaffungs- oder Herstellungskosten“ EStH 2025). Bei AfA in fallenden Jahresbeträgen bleibt der Prozentsatz („nach einem unveränderlichen Prozentsatz vom jeweiligen Buchwert (Restwert)“, § 7 Abs. 2 Satz 2 EStG) und trifft den geminderten Buchwert: Buchwert 7.000,00, Minderung 1.000,00, 30 Prozent: 1.800,00. Bei Gebäuden mit festem Satz (§ 7 Abs. 4 Satz 1 EStG) bemisst sich die weitere AfA nach den geminderten Anschaffungskosten, der Satz bleibt (R 7.3 Abs. 4 Satz 2 EStR). Beispiel: Anschaffungskosten 6.000,00, Januar 2026, Nutzungsdauer 5 Jahre, Buchwert 31.12.2026 4.800,00; Nachlass 600,00 im März 2027: AfA 2027 bis 2030 je (4.800,00 - 600,00) / 4 = 1.050,00, Buchwert 31.12.2027 3.150,00. Mit angebrochenem Jahr: 5.400,00, Juli 2026, 3 Jahre, AfA 2026 900,00, Buchwert 4.500,00; Nachlass 500,00 im Jahr 2027: 4.000,00 / 30 Restmonate x 12 = 1.600,00.
- Soweit die Minderung den Buchwert zu Beginn des Jahres übersteigt (auch bei einem voll abgeschriebenen Gut), bleibt nichts zu mindern: Der übersteigende Betrag erhöht den Gewinn des Jahres, in dem die Minderung eintritt (Folgerung; die Anleitung nennt den Fall nicht). Dasselbe gilt für ein geringwertiges Wirtschaftsgut, das im Jahr der Anschaffung voll abgezogen wurde: Der Abzug im alten Jahr bleibt, der Minderungsbetrag erhöht den Gewinn des Jahres, in dem er entsteht (Spiegelbild zu R 6.13 Abs. 4 Satz 1 EStR, der nachträgliche Anschaffungskosten „im Jahr ihrer Entstehung“ abziehen lässt; Folgerung). Das Produkt mindert dafür Zeile 37 des Jahres (Festlegung). Entstehen und Rückzahlung in verschiedenen Jahren, ein Sammelposten und ein negativer Zeilenbetrag: Das Produkt rechnet nicht, sondern lehnt mit dem nächsten Schritt ab.
- Rechnung mit mehreren Steuersätzen, zum Teil bezahlt, dann Korrektur eines Satzes (Festlegung des Produkts; eine Norm über die Aufteilung einer Zahlung auf die Zeilen einer Rechnung wurde nicht gefunden, § 366 BGB regelt mehrere Schuldverhältnisse): Bestimmt der Zahler, was er bezahlt, gilt das. Sonst verteilt sich jede Zahlung nach dem Verhältnis der Zeilen, wie sie am Tag der Zahlung offen sind; diese Aufteilung ändert eine spätere Korrektur nicht. Die Korrektur mindert zuerst den offenen Rest ihrer eigenen Zeile (keine Zahlung). Was darüber hinausgeht, ist ein Anspruch auf Rückzahlung; wird er mit dem offenen Rest der anderen Zeilen verrechnet, ist das an diesem Tag Rückfluss der einen und Zahlung der anderen Zeile, behandelt wie eine Aufrechnung. Beispiel: 1.000,00 zu 19 Prozent und 1.000,00 zu 7 Prozent, zusammen 2.260,00; gezahlt 1.130,00 im November 2026 (500,00 und 95,00; 500,00 und 35,00). Im Januar 2027 entfällt die Zeile zu 7 Prozent ganz (1.070,00): 535,00 mindern deren offenen Rest, 535,00 werden mit dem Rest der anderen Zeile verrechnet: zurück 500,00 und 35,00, bezahlt 449,58 und 85,42; offen bleiben 60,00 (50,42 und 9,58).
- Rückzahlung des Lieferanten nach der Korrektur einer bezahlten Rechnung (gelesen am 30.11.2026; eine Vorschrift über die Aufteilung auf Zeilen wurde nicht gefunden, Folgerung): Zurückgezahlt wird das Entgelt der korrigierten Leistung; die Vorsteuer ist zu berichtigen, soweit sich die Bemessungsgrundlage dieses Umsatzes geändert hat (§ 17 Abs. 1 Satz 1 und 2 UStG), und werden Entgelte für unterschiedlich besteuerte Leistungen gemeinsam geändert, muss ein Beleg zeigen, „wie sich die Änderung der Entgelte auf die unterschiedlich besteuerten Umsätze verteilt“ (§ 17 Abs. 4 UStG). Deshalb:
  - Die Rückzahlung mindert im Jahr ihres Zuflusses nur die korrigierten Zeilen, jede mit ihrem Steuerbetrag und in ihrer Kategorie, nicht alle Zeilen der Rechnung im Verhältnis des Gezahlten. Das entscheidet auch über den Gewinn, wenn eine Zeile ein Anlagegut oder beschränkt abziehbar ist. Ist die korrigierte Zeile ein Anlagegut, mindern sich die Anschaffungskosten in dem Jahr, in dem die Minderung eintritt (Punkt „Minderung des Preises eines Anlageguts“; für Zuschüsse ebenso „im Wj. der Bewilligung und nicht im Wj. der Vereinnahmung“, Anleitung zur Anlage AVEÜR 2026); nur der Steuerbetrag folgt der Rückzahlung (Folgerung).
  - Betrifft die Korrektur mehrere Zeilen und wird nur ein Teil zurückgezahlt: im Verhältnis der korrigierten Beträge einschließlich Steuer, soweit sie zurückzuzahlen sind (Festlegung); der Rest bleibt als Anspruch offen. Eine Aufrechnung mit einer anderen Rechnung wirkt ebenso.
  - Nennt die Korrektur die Zeilen nicht, oder kommt Geld ohne Korrektur zurück: Frage, welche Zeilen es betrifft; bis dahin ist der Zufluss nicht zugeordnet und die Einnahmenüberschussrechnung des Jahres nicht fertig. Mehr zurückgezahlt als korrigiert: Frage nur nach dem Mehrbetrag.
  - Das Zurückkommen des Geldes allein macht die Rechnung nicht wieder zur unbezahlten Rechnung: Der Teil der Rechnung, den die Korrektur nicht betrifft, bleibt am Tag der ersten Zahlung bezahlt.
  - Beispiel (synthetisch): Rechnung 1.000,00 zu 19 Prozent und 1.000,00 zu 7 Prozent, 2.260,00 im November 2026 bezahlt. Korrektur vom 12.01.2027: die Zeile zu 7 Prozent mindert sich um 200,00 und 14,00; 214,00 kommen am 10.02.2027. 2027: 200,00 und 14,00 der Zeile zu 7 Prozent zurück, die Zeile zu 19 Prozent unverändert.
- Aus einem übernommenen Journal (Kreditor oder Debitor gegen ein Sachkonto, mit der Belegnummer einer übernommenen Rechnung) folgt die Art des Ausgleichs aus dem Gegenkonto (Festlegung des Produkts aus den beiden vorigen Regeln): Geldkonto, Geldtransit, Kreditkarten- und Verrechnungskonto eines Zahlungsdienstleisters oder Privatkonto: Zahlung. Aufwands-, Wareneingangs- oder Vorsteuerkonto gegen Kreditor, Ertrag aus der Herabsetzung der Verbindlichkeit, Erlösschmälerung, gewährtes Skonto oder Forderungsverlust gegen Debitor, Umsatzsteuerkonto gegen Debitor: Minderung, keine Zahlung. Bestandskonto des Anlagevermögens gegen Kreditor: Minderung der Anschaffungskosten. Ein anderer Personenkontensaldo (Debitor gegen Kreditor), Umsatzerlös gegen Kreditor, Aufwand als Gegenleistung gegen Debitor: Aufrechnung, also Zahlung. Jedes andere Gegenkonto: Rückfrage. Der Gewinn bleibt bei voll und sofort abziehbaren Ausgaben derselbe, wenn hinter einer als Minderung gelesenen Zeile in Wahrheit eine Aufrechnung mit der Gutschrift zu einer anderen Rechnung steht: Die eine Zeile ist dann um denselben Betrag niedriger, um den die andere als Rückfluss höher wäre, am selben Tag.
- Teilzahlungen teilen Nettobetrag und Steuer im Verhältnis der Zahlung auf (Methode, keine zitierte Regel).
- Wechsel zwischen EÜR und Bilanz verlangt eine Übergangsrechnung (Zeile 90 der Anlage EÜR): Einzelfallfrage.

Anlagegüter, AfA und Betragsgrenzen: [Anlagenverzeichnis und AfA](anlagenverzeichnis-und-afa.md). Mehrere Betriebe einer Person: Unternehmer mit mehreren Betrieben.

## Rechtsgrundlagen
- § 4 Abs. 3 Satz 1 EStG: „Steuerpflichtige, die nicht auf Grund gesetzlicher Vorschriften verpflichtet sind, Bücher zu führen und regelmäßig Abschlüsse zu machen, und die auch keine Bücher führen und keine Abschlüsse machen, können als Gewinn den Überschuss der Betriebseinnahmen über die Betriebsausgaben ansetzen.“ Satz 3: „Die Vorschriften über die Bewertungsfreiheit für geringwertige Wirtschaftsgüter (§ 6 Absatz 2), die Bildung eines Sammelpostens (§ 6 Absatz 2a) und über die Absetzung für Abnutzung oder Substanzverringerung sind zu befolgen.“
- § 141 Abs. 1 Satz 1 AO: „Gewerbliche Unternehmer sowie Land- und Forstwirte“, die nach den Feststellungen der Finanzbehörde für den einzelnen Betrieb „einen Gesamtumsatz im Sinne des § 19 Absatz 2 Satz 1 des Umsatzsteuergesetzes von mehr als 800 000 Euro im Kalenderjahr“ oder „einen Gewinn aus Gewerbebetrieb von mehr als 80 000 Euro im Wirtschaftsjahr“ gehabt haben, sind buchführungspflichtig, auch wenn sich das nicht aus § 140 AO ergibt. Abs. 2 Satz 1: zu erfüllen „vom Beginn des Wirtschaftsjahrs an …, das auf die Bekanntgabe der Mitteilung folgt“.
- § 241a Satz 1 HGB: „Einzelkaufleute, die an den Abschlussstichtagen von zwei aufeinander folgenden Geschäftsjahren nicht mehr als jeweils 800 000 Euro Umsatzerlöse und jeweils 80 000 Euro Jahresüberschuss aufweisen, brauchen die §§ 238 bis 241 nicht anzuwenden.“
- § 11 Abs. 1 Satz 1 und 2 EStG: „Einnahmen sind innerhalb des Kalenderjahres bezogen, in dem sie dem Steuerpflichtigen zugeflossen sind. Regelmäßig wiederkehrende Einnahmen, die dem Steuerpflichtigen kurze Zeit vor Beginn oder kurze Zeit nach Beendigung des Kalenderjahres, zu dem sie wirtschaftlich gehören, zugeflossen sind, gelten als in diesem Kalenderjahr bezogen.“ Abs. 2 Satz 1 und 2: „Ausgaben sind für das Kalenderjahr abzusetzen, in dem sie geleistet worden sind. Für regelmäßig wiederkehrende Ausgaben gilt Absatz 1 Satz 2 entsprechend.“
- H 11 „Allgemeines“ EStH 2025: „Kurze Zeit bei regelmäßig wiederkehrenden Einnahmen ist i. d. R. ein Zeitraum bis zu zehn Tagen. Innerhalb dieses Zeitraums müssen die Zahlungen fällig und geleistet worden sein“. „Bei einer nach § 108 Abs. 3 AO hinausgeschobenen Fälligkeit ist eine regelmäßig wiederkehrende Steuerzahlung nur dann im Jahr ihrer wirtschaftlichen Zugehörigkeit abziehbar, wenn sie innerhalb des Zehn-Tages-Zeitraums geleistet wurde“.
- § 60 Abs. 4 Satz 1 EStDV: Wird der Gewinn nach § 4 Abs. 3 EStG ermittelt, „ist die Einnahmenüberschussrechnung nach amtlich vorgeschriebenem Datensatz durch Datenfernübertragung zu übermitteln“.
- BMF-Schreiben vom 01.09.2026: „Die Anlage AVEÜR sowie bei Mitunternehmerschaften die entsprechenden Anlagen sind notwendiger Bestandteil der Einnahmenüberschussrechnung.“
- Anleitung zur Anlage EÜR 2026, Zeile 17: „Die vereinnahmten Umsatzsteuerbeträge auf die Betriebseinnahmen der Zeilen 15 und 19 gehören im Zeitpunkt ihrer Vereinnahmung sowie die Umsatzsteuer auf unentgeltliche Wertabgaben der Zeilen 19 bis 21 im Zeitpunkt ihrer Entstehung zu den Betriebseinnahmen“.
- Anleitung zur Anlage EÜR 2026, Zeile 58: „Die in Eingangsrechnungen enthaltenen und nach § 15 UStG abziehbaren Vorsteuerbeträge auf die Betriebsausgaben gehören im Zeitpunkt ihrer Bezahlung zu den Betriebsausgaben“. „In Eingangsrechnungen aus innergemeinschaftlichen Erwerben und aus Leistungen im Sinne des § 13b UStG sind keine Vorsteuerbeträge enthalten.“
- Anleitung zur Anlage EÜR 2026, Zeile 59: „Eine innerhalb von 10 Tagen nach Beginn des Kj. fällige und entrichtete Umsatzsteuer-Vorauszahlung für das Vorjahr ist dabei als regelmäßig wiederkehrende Ausgabe i. S. d. § 11 Abs. 2 Satz 2 EStG im Vorjahr als Betriebsausgabe zu berücksichtigen.“
- Anleitung zur Anlage EÜR 2026, Zeile 39: Scheiden Wirtschaftsgüter aus, „so ist hier der Restbuchwert als Betriebsausgabe zu berücksichtigen. Das gilt nicht für Wirtschaftsgüter des Sammelpostens.“
- H 4.5 (1) „Änderung der EÜR“ EStH 2025: „Die Vorschriften über die Bilanzberichtigung (§ 4 Abs. 2 Satz 1) und die Bilanzänderung (§ 4 Abs. 2 Satz 2) sind auf die EÜR nicht anwendbar“.

## Anwendung

### Beispiel Muster Freiberuflerin 2026 (synthetisch, unabhängig von der Muster GmbH)
Alle Zahlen erfunden. Die Muster Freiberuflerin ist Übersetzerin (§ 18 Abs. 1 Nr. 1 EStG nennt „Übersetzer“), Einzelunternehmen, Regelbesteuerung zu 19 Prozent, Besteuerung nach vereinnahmten Entgelten ([Soll- und Istversteuerung](../umsatzsteuer/soll-und-istversteuerung.md)), vierteljährliche Voranmeldung ohne Dauerfristverlängerung, keine Privatnutzung betrieblicher Gegenstände. Beträge in Euro.

Zahlungseingänge und Vorsteuer je Quartal:

| Quartal | Honorare netto, vereinnahmt | Umsatzsteuer | Bezahlte Vorsteuer | Zahllast |
|---|---:|---:|---:|---:|
| I | 14.000,00 | 2.660,00 | 171,00 | 2.489,00 |
| II | 15.000,00 | 2.850,00 | 608,00 | 2.242,00 |
| III | 15.000,00 | 2.850,00 | 76,00 | 2.774,00 |
| IV | 16.000,00 | 3.040,00 | 76,00 | 2.964,00 |
| Jahr | 60.000,00 | 11.400,00 | 931,00 | 10.469,00 |

Eine Rechnung vom Dezember 2026 über 5.000,00 netto und 950,00 Umsatzsteuer wird erst im Januar 2027 bezahlt: weder Betriebseinnahme noch Umsatzsteuer 2026.

Ausgaben, alle im Quartal des Rechnungseingangs bezahlt: Büromiete ohne Umsatzsteuer 6.000,00; Telefon und Internet 1.200,00 netto (Vorsteuer 228,00, je Quartal 57,00); Fortbildung im II. Quartal 1.000,00 (190,00); Arbeitsmittel 400,00 (76,00, je Quartal 19,00); Bürostuhl im I. Quartal 500,00 (95,00), geringwertiges Wirtschaftsgut; Notebook, geliefert und bezahlt am 01.04.2026, 1.800,00 (342,00), linear über drei Jahre (Annahme; ein Jahr wäre nach dem BMF-Schreiben vom 22.02.2022 zulässig).

Zahlungen an das Finanzamt:

| Voranmeldung | Fällig | Gezahlt | Betrag | Jahr der Betriebsausgabe |
|---|---|---|---:|---|
| IV. Quartal 2025 | Sa 10.01.2026, verschoben auf Mo 12.01.2026 | 12.01.2026 | 2.000,00 | 2026: nach dem zehnten Tag gezahlt |
| I. Quartal 2026 | Fr 10.04.2026 | 10.04.2026 | 2.489,00 | 2026 |
| II. Quartal 2026 | Fr 10.07.2026 | 10.07.2026 | 2.242,00 | 2026 |
| III. Quartal 2026 | Sa 10.10.2026, verschoben auf Mo 12.10.2026 | 12.10.2026 | 2.774,00 | 2026 |
| IV. Quartal 2026 | So 10.01.2027, verschoben auf Mo 11.01.2027 | 11.01.2027 | 2.964,00 | 2027: nach dem zehnten Tag gezahlt |

Anlage EÜR 2026:

| Zeile | Inhalt | Betrag |
|---|---|---:|
| 8 | Einkunftsart selbständige Arbeit | 3 |
| 15 | Umsatzsteuerpflichtige Betriebseinnahmen | 60.000,00 |
| 17 | Vereinnahmte Umsatzsteuer | 11.400,00 |
| 23 | Summe Betriebseinnahmen | 71.400,00 |
| 34 | AfA auf bewegliche Wirtschaftsgüter (1.800,00 / 3 x 9/12) | 450,00 |
| 37 | Geringwertige Wirtschaftsgüter | 500,00 |
| 40 | Miete für Geschäftsräume | 6.000,00 |
| 44 | Telekommunikation | 1.200,00 |
| 46 | Fortbildungskosten | 1.000,00 |
| 52 | Arbeitsmittel | 400,00 |
| 58 | Gezahlte abziehbare Vorsteuer | 931,00 |
| 59 | An das Finanzamt gezahlte Umsatzsteuer (2.000,00 + 2.489,00 + 2.242,00 + 2.774,00) | 9.505,00 |
| 76 | Summe Betriebsausgaben | 19.986,00 |
| 98 | Steuerpflichtiger Gewinn (71.400,00 - 19.986,00) | 51.414,00 |

Anlage AVEÜR 2026, Gruppe der beweglichen Wirtschaftsgüter: Zugänge 1.800,00, AfA 450,00, Buchwert am Ende 1.350,00; Zeile 63 450,00, übertragen in Zeile 34 der Anlage EÜR. Der Bürostuhl erscheint nicht in der Anlage AVEÜR, aber im Verzeichnis nach § 6 Abs. 2 Satz 4 EStG.

Proben:

| Probe | Rechnung | Ergebnis |
|---|---|---|
| Vorsteuer | 228,00 + 190,00 + 76,00 + 95,00 + 342,00 = 931,00 = 171,00 + 608,00 + 76,00 + 76,00 | stimmt |
| Zahllast | 11.400,00 - 931,00 = 10.469,00 = Summe der vier Quartale | stimmt |
| Betriebsausgaben | 450,00 + 500,00 + 6.000,00 + 1.200,00 + 1.000,00 + 400,00 + 931,00 + 9.505,00 = 19.986,00 | stimmt |
| Gewinn ohne Umsatzsteuer | 60.000,00 - 9.550,00 = 50.450,00 | |
| Umsatzsteuer-Effekt | 11.400,00 - 931,00 - 9.505,00 = 964,00 = 2.964,00 (IV/2026, noch offen) - 2.000,00 (IV/2025, in 2026 gezahlt) | stimmt |
| Gewinn | 50.450,00 + 964,00 = 51.414,00 | stimmt |

Variante: Zahlt sie die Vorauszahlung für das IV. Quartal 2026 schon am Freitag, 08.01.2027, liegt die Zahlung innerhalb der zehn Tage und ist Betriebsausgabe 2026 (H 11 „Allgemeines“ EStH). Zeile 59 wäre dann 12.469,00, der Gewinn 48.450,00.

## Quellen
- EStG §§ 4, 6, 11, 18, URL-Muster https://www.gesetze-im-internet.de/estg/__4.html (Zahl durch die Paragrafennummer ersetzen), abgerufen am 23.11.2026
- EStDV § 60, https://www.gesetze-im-internet.de/estdv_1955/__60.html, abgerufen am 23.11.2026
- AO §§ 140, 141, 149, 150, URL-Muster https://www.gesetze-im-internet.de/ao_1977/__141.html, abgerufen am 23.11.2026
- HGB §§ 6, 238, 241a, 242, URL-Muster https://www.gesetze-im-internet.de/hgb/__241a.html, abgerufen am 23.11.2026
- GmbHG § 13, https://www.gesetze-im-internet.de/gmbhg/__13.html, abgerufen am 23.11.2026
- BMF-Schreiben vom 01.09.2026, IV C 6 - S 2142/00024/010/001, Standardisierte Einnahmenüberschussrechnung nach § 60 Abs. 4 EStDV, Anlage EÜR 2026 (Vordrucke Anlage EÜR, AVEÜR, SZ und weitere, Anleitung Stand August 2026), https://www.bundesfinanzministerium.de/Content/DE/Downloads/BMF_Schreiben/Steuerarten/Einkommensteuer/2026-09-01-anlage-EUER-2026.pdf?__blob=publicationFile&v=4, abgerufen am 23.11.2026
- BMF-Schreiben vom 29.08.2025, IV C 6 - S 2142/00023/010/001, Standardisierte Einnahmenüberschussrechnung nach § 60 Abs. 4 EStDV, Anlage EÜR 2025 (Vordrucke Anlage EÜR, AVEÜR, SZ, LuF, ER, SE, AVSE, Anleitung August 2025), https://www.bundesfinanzministerium.de/Content/DE/Downloads/BMF_Schreiben/Steuerarten/Einkommensteuer/2025-08-29-anlage-EUER-2025.pdf?__blob=publicationFile&v=1, abgerufen am 27.11.2026
- Dasselbe PDF erneut am 27.11.2026 abgerufen (`application/pdf`, 1.181.880 Byte, prüfen, nicht mit dem des Systems), Seiten 3 bis 10 (Anlage EÜR Seiten 1 bis 4, Anlage AVEÜR Seiten 1 bis 4, Formularkennungen 2026AnlEÜR801 bis 804 und 2026AnlAVEÜR811 bis 814) mit PyMuPDF bei 90 bis 110 dpi gerendert und abgelesen: Zeilennummern, Bezeichnungen und Kennzahlen der Zeilen 1 bis 108 der Anlage EÜR und 1 bis 96 der Anlage AVEÜR
- EStH 2025, H 11 (Zufluss und Abfluss), https://esth.bundesfinanzministerium.de/esth/2025/A-Einkommensteuergesetz/II-Einkommen-2-24b/6-Vereinnahmung-und-Verausgabung-11-11b/Paragraf-11/inhalt.html, abgerufen am 23.11.2026
- EStR R 4.5 und EStH 2025 H 4.5 (Einnahmenüberschussrechnung), https://esth.bundesfinanzministerium.de/esth/2025/A-Einkommensteuergesetz/II-Einkommen-2-24b/3-Gewinn-4-7i/Paragraf-4/inhalt.html, abgerufen am 23.11.2026
- R 4.5 Abs. 2 EStR und H 4.5 (2) „Fremdwährungsdarlehen“ EStH 2025, https://esth.bundesfinanzministerium.de/esth/2025/A-Einkommensteuergesetz/II-Einkommen-2-24b/3-Gewinn-4-7i/Paragraf-4/inhalt.html; H 6.2 „Ausländische Währung“ und „Skonto“, https://esth.bundesfinanzministerium.de/esth/2025/A-Einkommensteuergesetz/II-Einkommen-2-24b/3-Gewinn-4-7i/Paragraf-6/h-6-2.html; R 6.13 Abs. 4 EStR, https://esth.bundesfinanzministerium.de/esth/2025/A-Einkommensteuergesetz/II-Einkommen-2-24b/3-Gewinn-4-7i/Paragraf-6/r-6-13.html; R 7.3 Abs. 4 EStR, https://esth.bundesfinanzministerium.de/esth/2025/A-Einkommensteuergesetz/II-Einkommen-2-24b/3-Gewinn-4-7i/Paragraf-7/r-7-3.html; R 7.4 Abs. 9 EStR, https://esth.bundesfinanzministerium.de/esth/2025/A-Einkommensteuergesetz/II-Einkommen-2-24b/3-Gewinn-4-7i/Paragraf-7/r-7-4.html; § 255 HGB, https://www.gesetze-im-internet.de/hgb/__255.html; §§ 366, 387, 388 BGB, https://www.gesetze-im-internet.de/bgb/__366.html (übrige nach gleichem Muster); § 4 EStG, https://www.gesetze-im-internet.de/estg/__4.html; Anleitung zur Anlage AVEÜR 2026 im BMF-Schreiben vom 01.09.2026 (Adresse oben), PDF-Seite 26; alle abgerufen am 30.11.2026 (Anzahlungen, Bankentgelt, Kursdifferenz, spätere Minderung, Aufteilung)
- § 11 Abs. 2, § 4 Abs. 3, § 9b Abs. 1 EStG, je https://www.gesetze-im-internet.de/estg/__11.html (Paragrafennummer in der URL ersetzen); R 4.5 Abs. 2 EStR, EStH 2025, https://esth.bundesfinanzministerium.de/esth/2025/A-Einkommensteuergesetz/II-Einkommen-2-24b/3-Gewinn-4-7i/Paragraf-4/inhalt.html; Anleitung zur Anlage EÜR 2026, Zeilen 12, 13, 15 bis 18 und 58, https://www.bundesfinanzministerium.de/Content/DE/Downloads/BMF_Schreiben/Steuerarten/Einkommensteuer/2026-09-01-anlage-EUER-2026.pdf?__blob=publicationFile&v=4; abgerufen am 30.11.2026 (Anzahlungen vor der Rechnung und ohne deutsche Steuer)
- § 17 UStG, https://www.gesetze-im-internet.de/ustg_1980/__17.html, abgerufen am 30.11.2026 (Rückzahlung nach einer Korrektur)
- § 389 BGB, https://www.gesetze-im-internet.de/bgb/__389.html, abgerufen am 30.11.2026; BFH-Urteil vom 16.01.1975, IV R 180/71, Abdruck https://www.haufe.de/id/entscheidung/bfh-urteil-vom-16011975-iv-r-18071-HI71395.html, abgerufen am 30.11.2026 (Abdruck eines Verlags)
- § 11 EStG, https://www.gesetze-im-internet.de/estg/__11.html; H 11 „Aufrechnung“ EStH 2025, https://esth.bundesfinanzministerium.de/esth/2025/A-Einkommensteuergesetz/II-Einkommen-2-24b/6-Vereinnahmung-und-Verausgabung-11-11b/Paragraf-11/inhalt.html; beide abgerufen am 30.11.2026 (Minderung ist keine Zahlung, Aufrechnung ist eine)
- § 141 AO, https://www.gesetze-im-internet.de/ao_1977/__141.html, und § 19 Abs. 2 UStG, https://www.gesetze-im-internet.de/ustg_1980/__19.html, abgerufen am 25.11.2026; AEAO zu § 141, AO-Handbuch 2026 des BMF, https://ao.bundesfinanzministerium.de/ao/2026/Abgabenordnung/Vierter-Teil/Zweiter-Abschnitt/Erster-Unterabschnitt/Paragraf-141/inhalt.html, abgerufen am 25.11.2026; Umsatzsteuer-Anwendungserlass, konsolidierte Fassung Stand 13. November 2026, Abschnitt 19.2, https://www.bundesfinanzministerium.de/Content/DE/Downloads/BMF_Schreiben/Steuerarten/Umsatzsteuer/Umsatzsteuer-Anwendungserlass/Umsatzsteuer-Anwendungserlass-aktuell.pdf?__blob=publicationFile, abgerufen am 25.11.2026
