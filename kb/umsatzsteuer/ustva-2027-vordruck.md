---
type: Recherche
title: Umsatzsteuer-Voranmeldung 2027, Datensatz, Kennzahlen und Unterschiede zu 2026
description: Datensatz der Umsatzsteuer-Voranmeldung, der Dauerfristverlängerung und der Sondervorauszahlung für 2027 nach der produktiven Schnittstellendokumentation (Kennzahlen, Vordruckzeilen, Formate, Prüfregeln, Hinweise), alle Unterschiede zu 2026 mit Fundstelle, Stand des BMF-Schreibens zu den Vordruckmustern 2027, Bereitstellungstermin in Mein ELSTER und die Regel, ab wann das Programm eine Voranmeldung 2027 erstellt und freigibt; öffnen, bevor eine Voranmeldung für einen Zeitraum ab Januar 2027 erstellt oder die Regeldaten 2027 angelegt werden.
tags: [umsatzsteuer, voranmeldung, ustva, vordruck, kennzahlen, eric, 2027]
status: stable
---

# Umsatzsteuer-Voranmeldung 2027, Datensatz, Kennzahlen und Unterschiede zu 2026

## Ergebnis
- **Keine Kennzahl ist 2027 neu, keine entfällt, keine wechselt Zeile, Bedeutung oder Betragsformat.** Die 51 Felder mit Kennzahl der Voranmeldung (Kz09 und Kz500 eingeschlossen) haben 2026 und 2027 dieselbe Beschreibung und dieselbe Vordruckzeile; die Reihenfolge im Datensatz ist dieselbe. Beleg ist die produktive ERiC-Dokumentation 45.2.6.0 (Felder, Regeln, Kennzahlen, XML-Schema) und der Vergleich der annotierten Vordrucke USt 1 A und USt 1 H 2026 und 2027.
- Geändert sind nur: das Feld WIdNr (17 statt elf Stellen), Kz09 (genau fünf Ziffern), ein neuer Hinweis zu Kennzahl 44, der Text des Hinweises zu Kz500, der Wegfall der drei Längenregeln zu Kz09, Namensraum und Versionsangabe sowie die Jahreszahlen im Vordruck USt 1 H (Abschnitt „Unterschiede 2026 zu 2027“).
- Datenartversion `UStVA_2027`, für Echtfälle freigegeben: Die Release Notes nehmen sie als „neu unterstützt“ auf, ohne Testmerkerpflicht; Versionen, die nur als Testfall zulässig sind, nennen sie einzeln „mit Testmerkerpflicht“ (45.2: `KSt_30_2026`; 45.1: `Bilanz_6.10`). Die allgemeine Beschränkung der Beta auf Testfälle gilt für 45.2, das Hauptrelease „ohne Testmerkerzwang“, nicht mehr; die Tabelle der Datenart führt den Testmerker als wahlfrei (für sich allein kein Beleg, sie unterscheidet nicht nach Jahren). Mein ELSTER stellt das Formular 2027 am 01.01.2027 bereit.
- **Das BMF-Schreiben mit den Vordruckmustern 2027 ist am 07.12.2026 nicht veröffentlicht** (Liste der BMF-Schreiben, neuester Eintrag 02.12.2026). Das Schreiben für 2026 datiert vom 29.12.2025. Die ELSTER-Anleitungen zur Voranmeldung und zur Dauerfristverlängerung 2027 sind veröffentlicht und nennen dieselben Zeilen wie 2026.
- Regel für das Programm:
  1. Die Regeldaten 2027 werden als eigene Version aus der Dokumentation 45.2.6.0 angelegt (nicht als stillschweigende Fortschreibung von 2026).
  2. Freigegeben wird eine Voranmeldung 2027, sobald die Regeldaten gegen das BMF-Schreiben 2027 geprüft sind. Liegt das Schreiben am 01.02.2027 noch nicht vor, genügt die produktive Schnittstelle: § 18 Abs. 1 Satz 1 UStG verlangt den amtlich vorgeschriebenen Datensatz über die amtlich bestimmte Schnittstelle, und § 87b Abs. 2 AO lässt die Schnittstellen „über das Internet“ zur Verfügung stellen.
  3. Vor der Freigabe erstellt das Programm keine Voranmeldung 2027 und nennt als nächsten Schritt das Formular in Mein ELSTER; die Summen der Buchungen bleiben sichtbar.
  4. Weicht das BMF-Schreiben ab, entsteht eine neue Version der Regeldaten; maßgeblich für die Übermittlung bleibt der Datensatz der Schnittstelle.
- Erste betroffene Abgabe: Voranmeldung Januar 2027 ohne Dauerfristverlängerung am 10.02.2027 ([Fristen](voranmeldungszeitraum-und-fristen.md)); Anmeldung der Sondervorauszahlung 2027 ebenfalls am 10.02.2027 (§ 48 Abs. 2 Satz 1 UStDV: bis zum gesetzlichen Zeitpunkt der Übermittlung der ersten Voranmeldung). Die Voranmeldung Dezember 2026, abgegeben im Januar oder Februar 2027, bleibt beim Datensatz 2026.

### Unterschiede 2026 zu 2027
| Gegenstand | 2026 | 2027 | Fundstelle |
|---|---|---|---|
| Namensraum, Version | `http://finkonsens.de/elster/elsteranmeldung/ustva/v2026`, `version="2026"` | `.../v2027`, `version="2027"`; sonst gleicher Aufbau | `UStVA-2027.xsd` (Kopf, Attribut `version`), `UStVA-2027-Nutzdaten.xsd`, Beispiele `UStVA_2027.xml`, `UStVA_Df_2027.xml`, `UStVA_SoVZ_2027.xml` |
| Feld `Jahr` in allen drei Kontexten | 2026 | 2027 | Beispiele (einziger Unterschied außer dem Namensraum) |
| WIdNr (Voranmeldung Zeile 1; Dauerfristverlängerung und Sondervorauszahlung Zeile 2), wahlfrei | elf Stellen `DE[0-9]{9}` | 17 Stellen `DE`, neun Ziffern, `-`, Unterscheidungsmerkmal 00001 bis 99999 | `UStVA-2027.xsd`, Typ der Elemente `WIdNr` (drei Stellen); Blatt „Felder“, „Benutzerdefinierte Typen“ (`W_IdNr_mit_U_Merkmal`) |
| Kz09 (Hersteller-ID; im USt 1 H Vordruckzeile 6) | fünf Ziffern, danach wahlfrei durch `*` getrennte Angaben, 5 bis 95 Zeichen | genau fünf Ziffern; sonst „Bitte geben Sie in Kennzahl 09 ausschließlich die fünfstellige Hersteller-ID an.“ | `UStVA-2027.xsd`, Typ der Elemente `Kz09` (drei Stellen); Blatt „Felder“ |
| Regeln `UStVA_Laenge_Kz09`, `Df_Kz09_Laenge`, `Svz_Kz09_Laenge` (Fehler 110085046) | vorhanden | entfallen (das Feldformat deckt sie ab) | Blatt „Regeln“, GELOESCHT |
| Regel `UStVA_Kz44_BZSt_Hinweis` (Hinweis 11085156) | fehlt | neu, sobald Kz44 angegeben ist: „Sie haben in der Kz 44 (Lieferungen neuer Fahrzeuge an Abnehmer ohne USt-IdNr.) Eintragungen vorgenommen. Bitte beachten Sie, dass Sie in diesem Fall eine korrespondierende Meldung im BZSt-Online-Portal (BOP) gemäß Fahrzeugmeldeverordnung vornehmen müssen.“ | Blatt „Regeln“, NEU |
| Regel `Kz500_Hinweis` (Hinweis 110085049), alle drei Kontexte | „Sie haben ergänzende Angaben eingetragen. Diese Eintragung ist nur zu machen, wenn über die Angaben im Formular hinaus weitere oder abweichende Angaben oder Sachverhalte berücksichtigt werden sollen. Vorsorglich …“ | „Bitte übermitteln Sie Ihre ergänzenden Angaben nur für die genannten Sachverhalte. Vorsorglich …“ (Rest gleich); Auslöser unverändert | Blatt „Regeln“, GEAENDERT |
| Zahl der Regeln | 109 (57 Fehler, 52 Hinweise) | 107 (54 Fehler, 53 Hinweise) | Blatt „Regeln“ ohne gelöschte und „(alt)“-Zeilen |
| Blätter „Kontexte“, „Kennzahlen“, „Texte“, „Zeichensatz“, „Formale Fehler“ | | unverändert | Vergleich Zeile für Zeile |
| Vordruck USt 1 A | Formularkennung `2026USt1A561` bis `563` | `2027USt1A561` bis `563`; alle 56 Zeilen, Abschnitte, Kennzahlen und Texte gleich | `USt1A_2026.pdf`, `USt1A_2027.pdf`, Textvergleich |
| Vordruck USt 1 H, Abschnitt II und Zeilen 8 und 9 | „Kalenderjahr 2026“, Zeile 8 „… Sondervorauszahlung für das Kalenderjahr 2025“, Zeile 9 „Davon 1/11 = Sondervorauszahlung 2026“ | „Kalenderjahr 2027“, Zeile 8 „… 2026“, Zeile 9 „… 2027“ (Kz38); Formularkennung `2027USt1H571`; sonst gleich | `USt1H_2026.pdf`, `USt1H_2027.pdf`, Textvergleich |

Keine Unterschiede zwischen 2026 und 2027 sind die Textänderungen zu Kz43, 48, 66, 69, 76, 80, 22, 26 und das Feld Kz500: Die Jahresdokumentation 2026 kennzeichnet sie als Änderung gegenüber **2025**; in der Jahresdokumentation 2027 tragen sie „KEIN_DELTA“. Wer die beiden Dateien samt der Spalte „Änderungsinformation“ vergleicht, hält sie fälschlich für neu in 2027.

### Felder der Voranmeldung 2027
Aus der Jahresdokumentation 2027 (Blatt „Felder“, Spalten Name, Vordruckzeile, Formatkennzeichen, Länge); jede Zeile stimmt mit 2026 überein. Dazu `Jahr`, `Zeitraum`, `Steuernummer`, `WIdNr` und `Kz09`.

| Format | Länge | Kennzahl (Vordruckzeile) |
|---|---|---|
| ganze Euro, Minus erlaubt | 1 bis 14 | 81 (13), 86 (14), 87 (15), 35 (16), 77 (17), 76 (18), 41 (19), 44 (20), 49 (21), 43 (22), 48 (23), 91 (24), 89 (25), 93 (26), 90 (27), 95 (28), 94 (29), 46 (30), 73 (31), 84 (32), 42 (33), 60 (34), 21 (35), 45 (36) |
| ganze Euro ohne Vorzeichen | 1 bis 13 | 50 (51) |
| Euro mit zwei Nachkommastellen, Minus erlaubt | 4 bis 15 | 36 (16), 80 (18), 98 (28), 96 (29), 47 (30), 74 (31), 85 (32), 66 (38), 61 (39), 62 (40), 67 (41), 63 (42), 59 (43), 64 (44), 65 (46), 69 (47), 83 (50) |
| Euro mit zwei Nachkommastellen ohne Vorzeichen | 4 bis 14 | 39 (49), 37 (52) |
| Ja (`1`) | – | 10 (10), 22 (11), 29 (53), 26 (54) |
| Datum TT.MM.JJJJ | 10 | 70 (12) |
| Auswahl 1 bis 4 | – | 500 (55) |
| Text | 1 bis 180 | 500_Begruendung (55) |

Kz38 der Sondervorauszahlung: ganze Euro ohne Vorzeichen, Pflicht, Vordruckzeile 9; Kz10 Zeile 7, Kz29 Zeile 10, Kz26 Zeile 11, Kz500 Zeile 12. Pflichtfeld der Voranmeldung bleibt Kz83.

### Anleitung 2027 gegen Anleitung 2026
Zeilennummern und Kennzahlen gleich. Inhaltlich geändert: Jahreszahlen (Kleinunternehmer: Gesamtumsatz 2026 über 25.000 Euro bedeutet Regelbesteuerung ab 01.01.2027; Nachversteuerung in Zeile 46 für nach dem 31.12.2026 ausgeführte Umsätze, deren Anzahlungen nach dem 30.06.2020 und vor dem 01.01.2021 vereinnahmt und versteuert wurden; die Anleitung 2026 nennt den 31.12.2025); neuer Abschnitt zu Belegen (Zeile 11 nur ankreuzen, wenn Belege eingereicht werden sollen); § 23a UStG mit der Grenze 50.000 Euro (die das Gesetz schon nennt); Zeile 36 (Kennzahl 45): „Ausgenommen sind die Umsätze des § 3f Satz 1 UStG“ statt „des § 3a Absatz 5 Satz 3 UStG sowie des § 3c Absatz 4 Satz 1 UStG“. Die übrigen Abweichungen sind redaktionell.

- § 3f UStG steht am 07.12.2026 nicht im geltenden Gesetz („weggefallen“; Stand des UStG: zuletzt geändert durch Art. 5 G v. 29.6.2026). Er ist Teil des Jahressteuergesetzes 2026 (Artikel 13 Nr. 5 BT-Drs. 21/8283, in der Beschlussempfehlung BT-Drs. 21/9139 inhaltlich unverändert als Artikel 14 Nr. 5; der Artikel soll nach Artikel 32 Abs. 5 des Entwurfs, Artikel 35 Abs. 5 der Beschlussempfehlung am 01.01.2027 in Kraft treten), das am 07.12.2026 nicht verkündet ist. Er fasst die 10.000-Euro-Ausnahme des § 3a Abs. 5 Satz 3 bis 5 und des § 3c Abs. 4 zusammen; nach der Begründung geht die bisherige Regelung „inhaltlich vollständig dort auf“. Neu ist im Entwurf: „Der Verzicht gilt auch als ausgeübt, wenn der leistende Unternehmer für die Teilnahme an dem besonderen Besteuerungsverfahren nach § 18j registriert ist.“ Für die Kennzahl ändert das nichts: Umsätze unter der Ausnahme stehen in den Zeilen 13 bis 16, die übrigen in Zeile 36.

Die Zeilen und Kennzahlen 2026 stehen in [Umsatzsteuer-Voranmeldung 2026, Zeilen und Kennzahlen](ustva-2026-kennzahlen.md); Rundung und Prüfregeln in [Rundung und Berechnung in der Voranmeldung](rundung-und-berechnung-voranmeldung.md); die Datenarten je Jahr in ELSTER, Datenarten und Übermittlungswege; Antrag und Sondervorauszahlung in [Dauerfristverlängerung und Sondervorauszahlung](dauerfristverlaengerung.md); die W-IdNr. in [Steuerliche Identifikationsmerkmale](../foundation/steuerliche-identifikationsmerkmale.md).

## Rechtsgrundlagen
- § 18 Abs. 1 Satz 1 UStG: Der Unternehmer hat „bis zum zehnten Tag nach Ablauf jedes Voranmeldungszeitraums eine Voranmeldung nach amtlich vorgeschriebenem Datensatz über die amtlich bestimmte Schnittstelle zu übermitteln“; Satz 2: bei Verzicht auf die elektronische Übermittlung „nach amtlich vorgeschriebenem Vordruck“. Das Vordruckmuster des BMF ist die Form der Papierabgabe und beschreibt denselben Inhalt; die elektronische Abgabe richtet sich nach dem Datensatz.
- § 87b AO: Das BMF kann „die Datensätze und weitere technische Einzelheiten der elektronischen Übermittlung … mittels amtlich vorgeschriebener Datensätze bestimmen“ (Abs. 1 Satz 1); der Datenübermittler hat „die hierfür nach Absatz 1 für den jeweiligen Besteuerungszeitraum oder -zeitpunkt amtlich bestimmten Schnittstellen ordnungsgemäß zu bedienen. Die amtlich bestimmten Schnittstellen werden über das Internet zur Verfügung gestellt.“ (Abs. 2).
- ERiC-Entwicklerhandbuch 45.2.6.0, Kap. 8.5 (Tabelle 8-8): Verfahren ElsterAnmeldung, Datenart UStVA, „Testmerker (optional)“; „Die Datenart UStVA enthält auch die Umsatzsteuer-Dauerfristverlängerung und die Umsatzsteuer-Dauerfristverlängerung mit Sondervorauszahlung.“ Kap. 5.4.3: „Wird der ERiC als BETA-Release ausgeliefert, ist ein Datenversand nur mit gesetztem Testmerker möglich“. Release Notes 4.1.1: `UStVA_2027` neu unterstützt; 3.3: „Neues Haupt-Release ohne Testmerkerzwang“.
- ELSTER, Bereitstellungstermine von Formularen in Mein ELSTER: „Umsatzsteuervoranmeldung 2027 01.01.2027“.
- BMF-Schreiben vom 29.12.2025, Rn. 1: Die Muster 2026 gelten „für die Voranmeldungszeiträume ab Januar 2026“ (wiedergegeben in [Umsatzsteuer-Voranmeldung 2026](ustva-2026-kennzahlen.md)).

## Anwendung
Die Muster GmbH erbringt im Januar 2027 eine Beratung an eine inländische GmbH für 1.000,00 Euro zuzüglich 190,00 Euro Umsatzsteuer. Mit freigegebenen Regeldaten 2027: Kennzahl 81 (Zeile 13) 1000, Steuer Zeile 13 190,00, Kennzahl 83 (Zeile 50) 190.00; Datensatz `UStVA_2027` mit `Jahr` 2027, `Zeitraum` 01, Kz09 fünf Ziffern und, falls erfasst, der 17-stelligen W-IdNr. Ohne freigegebene Regeldaten zeigt das Programm die Summen und verweist auf das Formular in Mein ELSTER (Frist 10.02.2027).

## Quellen
- ELSTER, Dokumentationspaket `ERiC-45.2.6.0-Dokumentation.zip` (124.906.035 Bytes): `UStVA-2026.xsd`, `UStVA-2027.xsd`, `UStVA-2027-Nutzdaten.xsd`, `Jahresdokumentation_UStVA_2026.ods` (Versionslabel 11.0) und `_2027.ods` (Versionslabel 6.0), Beispiele 2026 und 2027, `ERiC-Entwicklerhandbuch.pdf` Kap. 5.4.3 und 8.5, `ERiC-Releasenotes.pdf` Abschnitte 3.1.1, 3.3, 4.1.1 und 4.1.8, https://download.elster.de/download/eric/eric_45/ERiC-45.2.6.0-Dokumentation.zip, gelesen am 01.12.2026 (ohne Anmeldung abrufbar), erneut abgerufen am 07.12.2026
- ELSTER, Vordruckgrafiken `Vordrucke_2026_ERiC-45.2.6.0.zip` und `Vordrucke_2027_ERiC-45.2.6.0.zip` (861.549 Bytes), je `USt1A` und `USt1H`, https://download.elster.de/download/eric/eric_45/Vordrucke_2027_ERiC-45.2.6.0.zip (Jahr ersetzen), abgerufen am 01.12.2026 und am 07.12.2026
- ELSTER, Anleitung zur UStVA 2026 und 2027, https://www.elster.de/eportal/helpGlobal?themaGlobal=help_ustva_2027, und zur Umsatzsteuer-Dauerfristverlängerung 2026 und 2027, https://www.elster.de/eportal/helpGlobal?themaGlobal=help_ustdv_2027 (Jahr ersetzen), abgerufen am 01.12.2026 und am 07.12.2026
- ELSTER, Bereitstellungstermine, https://www.elster.de/eportal/infoseite/bereitstellungstermine, abgerufen am 01.12.2026 und am 07.12.2026
- BMF, Liste der BMF-Schreiben, Seite 1 von 59 (neuester Eintrag vom 02.12.2026), https://www.bundesfinanzministerium.de/Web/DE/Service/Publikationen/BMF_Schreiben/bmf_schreiben.html, abgerufen am 07.12.2026
- BMF-Schreiben vom 29.12.2025, III C 3 - S 7344/00039/007/036, Muster der Vordrucke im Umsatzsteuer-Voranmeldungs- und -Vorauszahlungsverfahren für das Kalenderjahr 2026, https://www.bundesfinanzministerium.de/Content/DE/Downloads/BMF_Schreiben/Steuerarten/Umsatzsteuer/2025-12-29-vordruckmuster-USt-voranmeldung-2026.pdf?__blob=publicationFile&v=7, Rn. 1 bis 7 gelesen, abgerufen am 01.12.2026 und am 07.12.2026
- § 18 UStG, https://www.gesetze-im-internet.de/ustg_1980/__18.html, abgerufen am 25.11.2026 und am 07.12.2026; §§ 3a, 3c, 3f und 23a UStG, https://www.gesetze-im-internet.de/ustg_1980/__3f.html (Paragraf ersetzen), und § 87b AO, https://www.gesetze-im-internet.de/ao_1977/__87b.html, abgerufen am 01.12.2026 und am 07.12.2026
- § 48 UStDV, https://www.gesetze-im-internet.de/ustdv_1980/__48.html, abgerufen am 07.12.2026
- Deutscher Bundestag, Entwurf des Jahressteuergesetzes 2026, BT-Drs. 21/8283 (Artikel 13, Artikel 32 Abs. 5, Begründung zu § 3f), https://dserver.bundestag.de/btd/21/082/2108283.pdf, und Beschlussempfehlung BT-Drs. 21/9139 vom 11.11.2026 (Artikel 14, Artikel 35 Abs. 5), https://dserver.bundestag.de/btd/21/091/2109139.pdf, abgerufen am 01.12.2026 und am 07.12.2026
