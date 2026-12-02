---
type: Recherche
title: Name des Unternehmers im ELSTER-Datensatz, Umsatzsteuer-Voranmeldung und Zusammenfassende Meldung
description: Welcher Name in die Namensfelder der Datensätze UStVA 2026 und 2027 (Unternehmer mit Bezeichnung, Name, Vorname; DatenLieferant) und ZMDO (anschrift/name) gehört, welche Felder Pflicht sind, ihre Höchstlängen und der zulässige Zeichensatz, warum die Zuordnung über Steuernummer und USt-IdNr. läuft, ob ein gekürzter Name zulässig ist und was die Software daraus macht; öffnen, bevor Stammdaten zum Namen erfasst oder eine Voranmeldung oder Zusammenfassende Meldung geschrieben wird.
tags: [elster, eric, ustva, zusammenfassende-meldung, stammdaten, firma, zeichensatz, uebermittlung, 2026, 2027]
status: stable
---

# Name des Unternehmers im ELSTER-Datensatz, Umsatzsteuer-Voranmeldung und Zusammenfassende Meldung

## Ergebnis
- Weder § 18 Abs. 1 UStG noch § 18a UStG nennt den Namen des Unternehmers als Inhalt der Voranmeldung oder der Zusammenfassenden Meldung; beide verlangen die Übermittlung „nach amtlich vorgeschriebenem Datensatz“. Welche Namensfelder es gibt, wie lang sie sein dürfen und welche Pflicht sind, legt allein der Datensatz fest (XML-Schema und Jahresdokumentation der Datenart).
- Wer der Unternehmer ist, entscheidet das Steuerrecht; sein Name ist bei einem Kaufmann die Firma, „der Name, unter dem er seine Geschäfte betreibt und die Unterschrift abgibt“ (§ 17 Abs. 1 HGB). Bei einer GmbH ist das die Firma laut Handelsregister mit dem Rechtsformzusatz (§ 4 GmbHG), bei einer natürlichen Person ohne Firma Vor- und Nachname. Der Vordruck der Voranmeldung fragt im Kopf nach „Unternehmer – ggf. abweichende Firmenbezeichnung – Anschrift – Telefon – E-Mail-Adresse“.
- Voranmeldung (UStVA 2026 und 2027): Der Block `Unternehmer` ist im Datensatz wahlfrei. Wird er übermittelt, muss er `Bezeichnung` (höchstens 50 Zeichen) oder `Name` (höchstens 60 Zeichen) und eine Anschrift enthalten. Pflichtfeld ist die Steuernummer (Regel `UStVA_Steuernummer_Pflichtfeld`, 110085044), der Name nicht; zugeordnet wird die Voranmeldung also über die Steuernummer und das empfangende Finanzamt, nicht über den Namen (Folgerung, kein Quellensatz).
- Datenlieferant der Voranmeldung: `DatenLieferant/Name` (höchstens 45 Zeichen) ist mit Straße, PLZ und Ort als Pflichtfeld dokumentiert. Datenlieferant ist nach dem ElsterBasisSchema (Element `TransferHeader/DatenLieferant`) „der für die Datenlieferung Verantwortliche, der Übermittler der Datenlieferung“, also der Unternehmer selbst oder sein Steuerberater oder Lohnbüro („Steuerpflichtiger selbst bzw. dessen Lohnbuchhaltungsbuero / Steuerberater“). Der Block `DatenLieferant` selbst ist im Schema wahlfrei; eine Regel, die ihn verlangt, nennt die Jahresdokumentation nicht.
- Zusammenfassende Meldung (ZMDO): `unternehmer/anschrift/name` ist Pflichtfeld, „Der Name des Unternehmers muss angegeben werden“, höchstens 100 Zeichen. Pflichtfeld ist auch die deutsche USt-IdNr. (`knri`); über sie wird zugeordnet (Folgerung, kein Quellensatz).
- Zeichensatz aller dieser Felder: „Standard_E_V2“, 188 Zeichen (Teilmenge von ISO 8859-15). Ein Wert darf nicht mit einem Leerzeichen beginnen oder enden; in den Feldern der Voranmeldung sind Zeilenumbrüche verboten. Die Höchstlängen zählen Zeichen, nicht Bytes.
- Ob ein gekürzter Name zulässig ist, sagt keine gelesene Quelle; keine verbietet eine Kurzform, keine erlaubt das Abschneiden. Die Angaben einer Steuererklärung sind „wahrheitsgemäß nach bestem Wissen und Gewissen zu machen“ (§ 150 Abs. 2 AO). Daraus folgt für die Software: Sie schneidet einen Namen nie ab und erfindet keine Kurzform; passt die Firma nicht in ein Feld, trägt sie die Kurzform ein, die die Person selbst angegeben hat, und lehnt sonst ab (Folgerung, kein Quellensatz).

Übrige Felder und Prüfungen des Datensatzes der Voranmeldung: [Rundung und Berechnung in der Umsatzsteuer-Voranmeldung](../umsatzsteuer/rundung-und-berechnung-voranmeldung.md), Abschnitt „Elektronischer Datensatz und Prüfungen der Schnittstelle“. Zusammenfassende Meldung: [Zusammenfassende Meldung nach § 18a UStG](../umsatzsteuer/zusammenfassende-meldung.md), Abschnitt „Übermittlung“. Datenarten und Wege: ELSTER-Datenarten und Übermittlungswege. Steuernummer im Datensatz: Steuernummer im ELSTER-Format.

## Felder im Einzelnen
Gelesen am 02.12.2026 im Dokumentationspaket zu ERiC 45.2.6.0: XML-Schemata `UStVA-2026.xsd` („UStVA - 2026 - 11.0“) und `UStVA-2027.xsd`, Jahresdokumentationen `Jahresdokumentation_UStVA_2026.ods` und `Jahresdokumentation_UStVA_2027.ods` (Blätter „Felder“, „Regeln“, „Zeichensatz“, „Formale Fehler“), `zm_000005.xsd`, `Jahresdokumentation_ZMDO_2.ods`, die Beispieldatensätze `UStVA_2026.xml` und `ZMDO_5_send-Auth.xml`, das ElsterBasisSchema (`headerbasis_datentypen.xsd`, `th000011_extern.xsd`) und das Entwicklerhandbuch. Für 2027 sind Felder, Längen und Regeln des Unternehmers und des Datenlieferanten gleich wie 2026 (Jahresdokumentation 2027: „KEIN_DELTA“); geändert hat sich nur Kennzahl 09 (siehe unten).

### Umsatzsteuer-Voranmeldung, Datenart UStVA
| Feldpfad | Inhalt laut Dokumentation | Länge | Pflicht |
|---|---|---|---|
| `Anmeldungssteuern/DatenLieferant/Name` | Name des Datenlieferanten | 1 bis 45 | ja (Regel `Name_Pflichtfeld`, 110085075, Fehler) |
| `…/DatenLieferant/Strasse`, `PLZ`, `Ort` | Anschrift des Datenlieferanten | 30, 12, 30 | ja (110085076 bis 110085078) |
| `…/DatenLieferant/Telefon`, `Email` | | 20, 70 | nein |
| `Anmeldungssteuern/Steuerfall/Unternehmer` | Block wahlfrei (`minOccurs="0"`, keine Pflichtregel) | | nein |
| `…/Unternehmer/Bezeichnung` | „Bezeichnung“ | 1 bis 50 | eines von Bezeichnung und Name, wenn der Block da ist |
| `…/Unternehmer/Name` | „Name“ | 1 bis 60 | wie oben |
| `…/Unternehmer/Vorname` | „Vorname“ | 1 bis 30 | nein |
| `…/Unternehmer/Namensvorsatz`, `Namenszusatz` | | je 20 | nein |
| `…/Unternehmer/Str`, `Hausnummer`, `HNrZusatz`, `AnschriftenZusatz`, `Ort`, `PLZ` | Anschrift; Hausnummer nur Ziffern, PLZ genau 5 Ziffern | 33, 9, 15, 40, 34, 5 | Anschrift Pflicht, wenn der Block da ist |

Regeln der Prüfbibliothek zum Block `Unternehmer` (Fehler, bis auf den Hinweis `Unternehmer_Str_Hausnummer`, 110085184: Inlands- oder Auslandsanschriften „sollten nach Möglichkeit“ Straße und Hausnummer enthalten):

- `Unternehmer_Name` (110085165): „Werden Angaben zum Unternehmer gemacht, so muss mindestens eines der Felder "Bezeichnung" und "Name" angegeben werden.“
- `Unternehmer_Adresse` (110085166) und die folgenden Anschriftsregeln: Wer den Block übermittelt, muss eine Anschrift angeben, und zwar nur eine Art, Inlands-, Auslands-, Postfach- oder Großkundenanschrift (`Unternehmer_Anschrift`, 110085168), vollständig nach den Regeln 110085170 bis 110085182.
- `UStVA_Laenge_Kz09` (110085046, Jahresdokumentation 2026): Sind Angaben zu Unternehmer, Berater oder Mandant gemacht, darf Kennzahl 09 „ausschließlich die fünfstellige HerstellerID“ enthalten. 2026 lässt das Schema in Kennzahl 09 noch die alte Form zu (Hersteller-ID, dann fünf mit `*` eingeleitete Textteile von je höchstens 85 Zeichen, auch leer, zusammen höchstens 95 Zeichen); ab 2027 ist Kennzahl 09 im Schema genau fünf Ziffern („Bitte geben Sie in Kennzahl 09 ausschließlich die fünfstellige Hersteller-ID an.“), die Regel 110085046 ist in der Jahresdokumentation 2027 gestrichen („GELOESCHT“). Ab 2027 kann der Name des Unternehmers also nur noch im Block `Unternehmer` stehen.

Das amtliche Beispiel `UStVA_2026.xml` füllt für eine natürliche Person `Bezeichnung` mit einem Geschäftsnamen („Ihr Laden“) und `Name` und `Vorname` mit der Person. Das Entwicklerhandbuch (Kap. 10.1.4) sagt: „Laut Schnittstellenbeschreibung sind die Unternehmensdaten optional“, und in der Druckvorschau der Anmeldesteuern werden die Unternehmerdaten nur gedruckt, „wenn sowohl der Vorname als auch der Nachname des Unternehmers angegeben wurden“. Für eine GmbH, die nur `Bezeichnung` füllt, erscheint der Name also nicht im Druck; die Übermittlung ist davon nicht berührt.

Kopf des Übermittlungsdatensatzes: `TransferHeader/DatenLieferant` ist ein Text, der vor der Verschlüsselung höchstens 256 Zeichen lang sein darf, Aufbau nach dem Schema „Lieferant (Firma); Ansprechpartner; Telefon; E-Mail Adresse; Ort; PLZ; Straße; Land;“; das Entwicklerhandbuch zeigt für die Bilanz die Folge „Name des Erstellers; Strasse; Hausnummer; Hausnummerzusatz; Adresszusatz; PLZ; Ort; Land; Telefon; E-Mail-Adresse“. Zeichenvorrat dort: ISO 8859-15 ohne nicht druckbare Zeichen (`BaseStringSType`).

### Zusammenfassende Meldung, Datenart ZMDO
| Feldpfad | Inhalt laut Dokumentation | Länge | Pflicht |
|---|---|---|---|
| `zm/unternehmer/knri` | deutsche USt-IdNr. (Schema: `DE` und neun Ziffern) | 7 bis 14 | ja |
| `zm/unternehmer/anschrift/name` | „Der Name des Unternehmers“ (Regel `Name_Unternehmen_Pflicht`, 170025001) | 1 bis 100 | ja |
| `…/anschrift/adresszusatz` | | 40 | nein |
| `…/anschrift/strasse`, `ort`, `staat` | | 30, 30, ISO-Ländercode | ja |
| `…/anschrift/hausnr`, `hausnrzusatz` | | je 10 | nein |
| `…/anschrift/plz` | Ziffern, Buchstaben ohne Umlaute, Leerzeichen; bei `staat` DE genau 5 Ziffern | 12 | bei DE ja |
| `…/anschrift/telefon` | Ziffern, Leerzeichen und `()/+-` | 20 | nein |

Die Länge 100 des Namens gilt seit der Schemaänderung vom 10.06.2025 („max. Länge von ../unternehmer/anschrift/name auf 100 erhöht“). Das Schema selbst prüft beim Namen nur die Länge; den Zeichensatz Standard_E_V2 nennt die Jahresdokumentation der Datenart.

### Zeichensatz Standard_E_V2
Zulässig sind Zeilenvorschub und Wagenrücklauf, die druckbaren ASCII-Zeichen (Leerzeichen bis `~`), aus Latin-1 `¡ ¢ £ ¥ § ª « ¬ ® ¯ ° ± ² ³ µ ¹ º » ¿` und alle Buchstaben und Zeichen von `À` bis `ÿ` (darin `Ä Ö Ü ä ö ü ß é × ÷`), dazu `Œ œ Š š Ÿ Ž ž €`. Zusammen 188 Zeichen; die Tabelle der Jahresdokumentation und das Muster des Schemas stimmen überein. Nicht zulässig sind zum Beispiel typografische Anführungszeichen („ “ ” ‚ ‘ ’), Gedankenstrich und Halbgeviertstrich (– —), `©`, `™`, das weiche Trennzeichen und Buchstaben außerhalb von Latin-1 wie `Ł`, `č`, `ő`, `ş`. Fehler bei Verstoß: „Das Feld … enthält ein oder mehrere ungültige Zeichen.“ (`ZeichenNichtImZeichensatz`); zu lange Werte: `wertZuLang`; Leerzeichen am Anfang oder Ende: `fuehrendesBlank`, `nachfolgendesBlank`.

## Rechtsgrundlagen
- § 18 Abs. 1 Satz 1 UStG: Voranmeldung „nach amtlich vorgeschriebenem Datensatz über die amtlich bestimmte Schnittstelle“.
- § 18a Abs. 1 Satz 1 und Abs. 7 UStG: Zusammenfassende Meldung nach amtlich vorgeschriebenem Datensatz; Abs. 7 zählt die Angaben zu den Umsätzen auf (USt-IdNr. des Erwerbers, Summe der Bemessungsgrundlagen), nicht den Namen des Meldenden.
- § 150 Abs. 2 AO: Angaben „wahrheitsgemäß nach bestem Wissen und Gewissen“; § 150 Abs. 6 AO: Ermächtigung zur Regelung der Datenfernübertragung.
- § 17 Abs. 1 HGB: Firma als Name des Kaufmanns; § 13 Abs. 3 GmbHG: die GmbH „gilt als Handelsgesellschaft im Sinne des Handelsgesetzbuchs“; § 10 Abs. 1 GmbHG: die Firma wird in das Handelsregister eingetragen; § 4 GmbHG: Firma der GmbH mit „Gesellschaft mit beschränkter Haftung“ oder einer allgemein verständlichen Abkürzung.

## Anwendung
| Unternehmer | Unternehmer im UStVA-Datensatz | DatenLieferant/Name (UStVA) | Name in der ZM |
|---|---|---|---|
| GmbH, Firma bis 45 Zeichen | `Bezeichnung` = Firma | Firma | Firma |
| GmbH, Firma 46 bis 50 Zeichen | `Bezeichnung` = Firma | Kurzform der Person (bis 45), sonst Ablehnung | Firma |
| GmbH, Firma 51 bis 100 Zeichen | `Bezeichnung` = Kurzform der Person (bis 45) | Kurzform der Person, sonst Ablehnung | Firma |
| natürliche Person ohne Firma | `Name` und `Vorname`; `Bezeichnung` nur für eine abweichende Geschäftsbezeichnung | Vor- und Nachname (bis 45) | Vor- und Nachname |

Die Tabelle ist eine Folgerung für die Software, kein Quellensatz: Das amtliche Beispiel trägt einen Geschäftsnamen in `Bezeichnung`, deshalb steht die Firma dort; `Name` (60) wird für eine Firma nicht genutzt, und der wahlfreie Block wird nicht weggelassen, um einen langen Namen zu umgehen. Wer für den Unternehmer übermittelt (Steuerberater), ist selbst Datenlieferant; der Name des Unternehmers bleibt im Block `Unternehmer`.

## Quellen
- ELSTER, Dokumentationspaket `ERiC-45.2.6.0-Dokumentation.zip`, https://download.elster.de/download/eric/eric_45/ERiC-45.2.6.0-Dokumentation.zip, abgerufen am 02.12.2026 (Prüfsumme gleich der lokal vorliegenden Kopie): `Dokumentation/Datenarten/ElsterAnmeldung/UStVA/Schema/2026/UStVA-2026.xsd` und `…/2027/UStVA-2027.xsd` (Typen `DatenLieferant_…_CType`, `Unternehmer_…_CType`, `StringBaseSType`, `StringZUBaseSType`, Kz09), `…/UStVA/Jahresdokumentation/Jahresdokumentation_UStVA_2026.ods` und `…_2027.ods` (Blätter „Allg. Information“, „Anmeldungssteuern - Felder“, „Anmeldungssteuern - Regeln“, „Zeichensatz“, „Formale Fehler“), `…/UStVA/Beispiele/UStVA_2026.xml`, `Dokumentation/Datenarten/ElsterExtern/ZMDO/Schema/5/zm_000005.xsd` (Kopfkommentar und `anschrift_Type`), `…/ZMDO/Jahresdokumentation/Jahresdokumentation_ZMDO_2.ods` (Blätter „ZMDO - Felder“, „ZMDO - Regeln“, „Zeichensatz“), `…/ZMDO/Beispiele/ZMDO_5_send-Auth.xml`, `Dokumentation/ElsterBasisSchema/Schema/headerbasis_datentypen.xsd` (`DatenLieferantExternSType`, `BaseStringSType`) und `th000011_extern.xsd`, `Dokumentation/ERiC-Entwicklerhandbuch.pdf` (Kap. 5.3.2, 8.1, 8.5, 9.7 Bilanz zum Übertragungsprotokoll, 10.1.4 Druckvorschau der Anmeldesteuern)
- BMF-Schreiben vom 29.12.2025, III C 3 - S 7344/00039/007/036, Muster der Vordrucke im Umsatzsteuer-Voranmeldungs- und -Vorauszahlungsverfahren 2026 (Vordruck USt 1 A, Kopf), https://www.bundesfinanzministerium.de/Content/DE/Downloads/BMF_Schreiben/Steuerarten/Umsatzsteuer/2025-12-29-vordruckmuster-USt-voranmeldung-2026.pdf?__blob=publicationFile&v=7, abgerufen am 02.12.2026
- § 18 UStG, https://www.gesetze-im-internet.de/ustg_1980/__18.html, abgerufen am 02.12.2026
- § 18a UStG, https://www.gesetze-im-internet.de/ustg_1980/__18a.html, abgerufen am 02.12.2026
- § 150 AO, https://www.gesetze-im-internet.de/ao_1977/__150.html, abgerufen am 02.12.2026
- § 17 HGB, https://www.gesetze-im-internet.de/hgb/__17.html, abgerufen am 02.12.2026
- § 4 GmbHG, https://www.gesetze-im-internet.de/gmbhg/__4.html, abgerufen am 02.12.2026
- § 10 GmbHG, https://www.gesetze-im-internet.de/gmbhg/__10.html, abgerufen am 02.12.2026
- § 13 GmbHG, https://www.gesetze-im-internet.de/gmbhg/__13.html, abgerufen am 02.12.2026
