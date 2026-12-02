---
type: Recherche
title: Fragebogen zur steuerlichen Erfassung als ELSTER-Datensatz (ElsterFSE, KapG und EUn)
description: Aufbau der amtlichen Datensätze des Fragebogens zur steuerlichen Erfassung für Kapitalgesellschaften (Datenart KapG) und Einzelunternehmen (Datenart EUn) im Verfahren ElsterFSE, Version 202401, mit Abschnitten, Pflichtfeldern, Schlüsselwerten (Rechtsform, Bar- oder Sachgründung, Gewinnermittlungsart, Kleinunternehmer, Soll- und Istversteuerung, USt-IdNr.), Neuaufnahme ohne Steuernummer, den Plausibilitätsregeln mit Fehlercodes und dem, was Schema, ERiC-Schemaprüfung und ERiC-Plausibilitätsprüfung jeweils prüfen und wofür eine eigene Hersteller-ID nötig ist; öffnen, bevor ein Fragebogen-Datensatz geschrieben, geprüft oder übermittelt wird.
tags: [verwaltung, gruendung, fragebogen, elster, eric, elsterfse, datensatz, schema, plausibilitaet]
status: stable
---

# Fragebogen zur steuerlichen Erfassung als ELSTER-Datensatz (ElsterFSE, KapG und EUn)

## Ergebnis
| Punkt | KapG (GmbH, UG) | EUn (Einzelunternehmen) |
|---|---|---|
| Verfahren, Datenart, Datenartversion | `ElsterFSE`, `KapG`, `ElsterFSE_KapG_202401` | `ElsterFSE`, `EUn`, `ElsterFSE_EUn_202401` |
| Wurzelelement und Namensraum | `FsE_KapG version="202401"`, `http://finkonsens.de/elster/elsterfse/kapg/v202401` | `FsE_EUn version="202401"`, `http://finkonsens.de/elster/elsterfse/eun/v202401` |
| `FragebogenTyp` (Pflicht, Fehler 180000001) | einziger Wert `GRNDKPG` | einziger Wert `AUFNTAET` |
| Ordnungskriterium `OrdNrArt` (Pflicht, 180000254) | `S` mit Steuernummer, `O` Neuaufnahme ohne Steuernummer | ebenso; die Steuernummer ist "gegebenenfalls Einkommensteuernummer" der Inhaberin oder des Inhabers |
| Empfänger | `NutzdatenHeader/Empfaenger id="F"`: vierstellige Finanzamtsnummer | ebenso |
| Plugin für die Plausibilitätsprüfung | `checkElsterFSE_2024` (Version 202401), `checkElsterFSE_2025` (202501) | ebenso |
| Felder / Regeln (ohne gelöschte und "(alt)"-Zeilen) | 491 / 205 | 418 / 188 |

Neuaufnahme (noch keine Steuernummer): `OrdNrArt` = `O` und kein `StNr`. Die Regeln 180000359 ("S" ohne Steuernummer) und 180000360 ("O" mit Steuernummer) schließen beide Mischformen aus. Das amtliche EUn-Beispiel trägt `S` mit der Einkommensteuernummer der Inhaberin; daraus folgt nicht, dass eine Neuaufnahme `S` ohne Nummer wäre.

Pflicht, Frist und Ablauf der Gründung: [Nach der Gründung, GmbH](gruendung-steuerliche-erfassung.md) und [Gründung eines Einzelunternehmens](gruendung-einzelunternehmen.md). Dieses Dokument beschreibt nur den Datensatz, den § 138 Abs. 1b Satz 2 AO verlangt ("nach amtlich vorgeschriebenem Datensatz über die amtlich bestimmte Schnittstelle").

Alle Feldangaben stammen aus dem ERiC-Dokumentationspaket 44.3.6.0 (Schemata, Beispiele, Jahresdokumentation je Datenart), heruntergeladen am 27.11.2026, und wurden am 01.12.2026 mit dem produktiven Paket 45.2.6.0 verglichen (Quellen): Schemata 202401 und 202501 bis auf Kopfkommentare gleich; in der Jahresdokumentation KapG und EUn sind nur die Regel zur Bankverbindung (Serbien, Abschnitt „Bankverbindung“), zwei Leerzeichen in Feldtexten und die Datumsprüfung „vor 1900“ (entfallen) geändert. Die Dateien selbst stehen unter der ERiC-Lizenz und liegen in keinem Repository.

## Abschnitte und Kernfelder KapG (Version 202401)
| Abschnitt (Kontext) | Kernfelder | Pflicht und Regeln |
|---|---|---|
| `AllgAngaben` | `Firmenname`, Sitz (`SitzKapGes`), Geschäftsleitung, Kommunikation | `Firmenname` Pflicht (180000278) |
| `AllgAngaben/Rechtsform/RechtsformId` | `350` GmbH, `370` Unternehmergesellschaft (haftungsbeschränkt) im Sinne des § 5a GmbHG, außerdem 310, 320, 360, 450, 991 | Pflicht (180000292) |
| `AllgAngaben/BeginnTaetigkeit/Betriebsbeginn` | Beginn der Tätigkeit, `TT.MM.JJJJ` | Pflicht (180000270) |
| `AllgAngaben/NotarVertrag` | Datum des Gesellschaftsvertrags `DatumGVertrag`, Gründungsnotar, Handelsregister (`HrgAngaben`) | `DatumGVertrag` Pflicht, sobald der Kontext angegeben ist (180000363) |
| `AllgAngaben/HoeheGrundStammkapital` | `Grundstammkapital` (Pflicht, 180000324), `Eingezahlteskapital`; Euro ohne Cent | eingezahlt nicht über Stammkapital (180000325) |
| `AllgAngaben/Vertreter` (bis 9) | gesetzlicher Vertreter "Geschäftsführer/in, Vorstand": Name, Geburtsdatum, IdNr, Anschrift | mindestens einer (180000350) |
| `AllgAngaben/Steuerberater`, `AllgAngaben/Empfangsbev` | Bevollmächtigte für Beratung und Empfang | wahlfrei; Empfangsbevollmächtigung "Steuerberater" nur mit Steuerberater (180000295) |
| `AllgAngaben/BankKonto`, `ArtTaet/GewerbeArt`, `Betriebsstaette` | Bank, Tätigkeit (Pflicht, 180000114), Betriebstätten | |
| `Gesellschafter/Anteilseigner` | natürliche (`NatPers`: Name, Vorname, Geburtsdatum gemeinsam, 180000301) oder nicht natürliche Person (`NNatPers`), Anschrift (180000304, 180000310), `Beteiligung/Nominal`, `Beteiligung/ProzentAnteil` | mindestens ein Anteilseigner (180000299); Prozent je Anteilseigner Pflicht (180000302); Summe über 100 Fehler (180000364), unter 99 (180000365) und von 99 bis unter 100 (180000582) je eigene Meldung; Nominal nicht über Stammkapital (180000297) |
| `Gesellschafter/Treuhandverhaeltnisse/Treuhand` | ja oder nein, "Falls ja, bitte Vertrag beifügen" | Pflicht (180000531) |
| `Gruendung/AuswahlBarSach` | `1` Bargründung, `2` Sachgründung | Pflicht (180000315); Bereiche `BarGruendung` und `SachGruendung` schließen sich aus (180000316) |
| `Gruendung/SachGruendung` | eingebrachte Wirtschaftsgüter mit Sachgründungsbericht (`AuswahlBericht` 1 nicht erstellt, 2 wird beigefügt), Einbringung eines Betriebs, Anteilstausch, Umwandlung, Wertansatz (Buch-, Teil-, Zwischenwert, Anschaffungskosten, gemeiner Wert) | |
| `FestsetzungsAngaben` | `Gewinn` (Jahresüberschuss / Steuerbilanzgewinn) Gründungs- und Folgejahr, `ZuVerstEink`, `StAnrBetr`, `Gewerbeertrag`; Euro ohne Cent, Minus erlaubt | `Gewinn/GruendJahr` Pflicht (180000266) |
| `AllgAngaben/GewinnErmittlgsAngaben` | abweichendes Wirtschaftsjahr ja oder nein, Beginn | Beginn Pflicht, wenn ja (180000202) |
| `BetriebAufspaltung`, `ZusAngaben` (Organschaft, Konzern, Befreiung), `Freistellungsbescheinigung`, `LohnberechnungsStelle`, `Nachreichung` | wie im Formular | bedingte Pflichten je Abschnitt |
| `Umsatzsteuer` | siehe gemeinsamer Abschnitt unten | |

## Abschnitte und Kernfelder EUn (Version 202401)
| Abschnitt (Kontext) | Kernfelder | Pflicht und Regeln |
|---|---|---|
| `AllgAngaben/Inhaber/NatPers` | Name, Vorname, Geburtsdatum, Religion (gemeinsam Pflicht, 180000003), IdNr, "gegebenenfalls Einkommensteuernummer", Wirtschafts-IdNr, Anschrift (Hauptwohnsitz), Familienstand `StandEhe` | |
| `AllgAngaben/Ehegatte` | Angaben zur Ehegattin oder zum Ehegatten, Lebenspartner | |
| `AllgAngaben/ArtTaet/GewerbeArt` | "Art der Tätigkeit (genaue Bezeichnung des Gewerbezweiges)" | Pflicht (180000114) |
| `AllgAngaben/BankKonto`, `Steuerberater`, `Empfangsbev`, `BisherigeVerhaeltnisse` | Bank mit Steuerart (180000029); Bevollmächtigte; frühere Einkommensteuernummern der letzten drei Jahre | |
| `Betrieb/Unternehmen`, `Geschaeftsleitung`, `Betriebsstaette` (bis 10), `HrgAngaben` | Bezeichnung und Anschrift des Unternehmens (`EntsprichtWohnanschrift`), Ort der Geschäftsleitung, Handelsregister | |
| `Betrieb/BetrBeginn/Betriebsbeginn` | "Beginn der Tätigkeit (inklusive Vorbereitungshandlungen)" | Pflicht (180000270) |
| `Betrieb/Gruendungsangaben/GruendungsForm` | `GruendungsArt` 1 Neugründung, 2 Verlegung, 3 Übernahme, 4 Verschmelzung zur Neugründung oder sonstiger Gründungsvorgang; `UebertrStichtag` = "Gründungsdatum" | Art und Datum gemeinsam Pflicht (180000180); bei Art 2 bis 4 Vorinhaber oder vorheriges Unternehmen Pflicht (180000459) |
| `FestsetzungsAngaben/VoraussichtlicheEinkuenfte` | je Einkunftsart (Land- und Forstwirtschaft, Gewerbebetrieb, selbständige Arbeit, nichtselbständige Arbeit, Kapitalvermögen, Vermietung, sonstige) Gründungs- und Folgejahr, je Steuerpflichtige(r) A und Ehegatte B | mindestens eine der Einkunftsarten LuF, Gewerbe, selbständig, Vermietung für A im Gründungsjahr (180000200) und Folgejahr (180000201) |
| `FestsetzungsAngaben/VoraussichtlicheAbzuege` | Sonderausgaben, Steuerabzugsbeträge | |
| `GewinnErmittlgsAngaben/GewinnErmittlung` | `01` Einnahmenüberschussrechnung, `02` Betriebsvermögensvergleich, `03` Durchschnittssätze (nur Land- und Forstwirtschaft), `04` Sonstige mit Erläuterung | Pflicht (180000204); Erläuterung nur und nur bei `04` (180000260, 180000572) |
| `AngabenLohnsteuer` | Arbeitnehmer, Beginn der Lohnzahlungen, voraussichtliche Lohnsteuer, Lohnberechnungsstelle | bei Arbeitnehmern Pflichtangaben (180000195) |
| `Umsatzsteuer` | siehe unten; `GesUmsatz/GruendJahr` und `FolgeJahr` sind bei EUn Pflichtfelder | |

Abschnitte nur in EUn: `Inhaber`, `Ehegatte`, `BisherigeVerhaeltnisse`, `VoraussichtlicheEinkuenfte`, `VoraussichtlicheAbzuege`, `GewinnErmittlgsAngaben` mit der Gewinnermittlungsart. Nur in KapG: `Gesellschafter`, `Gruendung` (Bar oder Sach), `HoeheGrundStammkapital`, `NotarVertrag`, `AllgAngaben/Rechtsform`, `Vertreter`, `FestsetzungsAngaben/Gewinn`. EUn kennt eine `Rechtsform` nur für den Organträger unter `Umsatzsteuer/Organschaft`.

## Umsatzsteuer (beide Datenarten)
| Feld | Pfad KapG | Pfad EUn | Wert |
|---|---|---|---|
| Gesamtumsatz Gründungs- und Folgejahr | `Umsatzsteuer/GesUmsatz/GruendJahr`, `FolgeJahr` | gleich | Euro ohne Cent |
| Kleinunternehmerregelung | `Umsatzsteuer/KleinunternehmerRegelung/KleinUnternUSt` | gleich | nur `true` |
| Verzicht | `.../KleinUnternUStVerzicht` | gleich | nur `true` |
| voraussichtliche Zahllast oder Überschuss | `Umsatzsteuer/ZahllastUeberschuss/Auswahl` (1 Zahllast, 2 Überschuss), `Betrag` | gleich | |
| Soll- oder Istversteuerung | `Umsatzsteuer/SollIstVersteuerung/AuswahlSollIstVerst` (1 Soll, 2 Ist) mit Grund `IstVerstUStGrundUmsatz` oder `IstVerstUStGrundAO` | wie KapG, zusätzlich `IstVerstUStGrundFreierBeruf` | |
| Antrag auf USt-IdNr. | `Umsatzsteuer/UStIdNr/MerkerAntragUStId` | `Umsatzsteuer/UStIdNr/UStIdAntrag/MerkerAntragUStId` | nur `true` |
| bereits vergebene USt-IdNr. | `Umsatzsteuer/UStIdNr/UStIdNrFrueher` | `Umsatzsteuer/UStIdNr/UStIdVorhanden` | Nummer und Vergabedatum |

Regeln zur Umsatzsteuer (gleich in KapG und EUn):

- 180000545: Gesamtumsatz angegeben, aber weder `KleinUnternUSt` noch `KleinUnternUStVerzicht`: "Bitte geben Sie an, ob die Kleinunternehmer-Regelung (§ 19 UStG) in Anspruch genommen wird oder ob Sie darauf verzichten." Die Wahl ist also eine Pflichtangabe, sobald ein Umsatz geplant ist.
- 180000216: beide Felder zugleich sind unzulässig.
- 180000544: Gesamtumsatz im Gründungsjahr bis 25.000 Euro ohne Verzicht: `ZahllastUeberschuss/Auswahl` muss `1` sein; Formulartext: "Bei Inanspruchnahme der Kleinunternehmerregelung tragen Sie bitte 0 € oder ..." die geschätzte Zahllast für die Umsätze nach § 18 Abs. 4a UStG ein.
- 180000522 und 180000523: über 25.000 Euro im Gründungsjahr (ohne Steuerbefreiung) oder bis 25.000 Euro mit Verzicht: Soll oder Ist, Auswahl und Betrag der Zahllast oder des Überschusses sind gemeinsam anzugeben.
- 180000227, 180000514, 180000541: Gründe der Istversteuerung nur und nur mit `AuswahlSollIstVerst` = 2.
- Die Grenze 25.000 Euro der Regeln entspricht der Grenze für das Gründungsjahr nach § 19 Abs. 1 UStG und Abschnitt 19.1 Abs. 3 Satz 2 UStAE ("im Jahr der Aufnahme der Tätigkeit die Grenze von 25.000 € und nicht die Grenze von 100.000 € maßgebend"), siehe [Kleinunternehmer](../umsatzsteuer/kleinunternehmer-19-ustg.md).

## Bankverbindung (beide Datenarten)
| Feld unter `AllgAngaben/BankKonto` | KapG (Zeile) | EUn (Zeile) | Regel |
|---|---|---|---|
| `Iban` „IBAN (inländisches Geldinstitut)“ | 49 | 22 | muss mit `DE` beginnen (180000362) |
| `IbanAusland` „IBAN (ausländisches Geldinstitut)“ | 50 | 23 | darf nicht mit `DE` beginnen (180000429); `Iban` und `IbanAusland` schließen sich aus (180000462) |
| `Bic` „BIC zur ausländischen IBAN“ | 51 | 24 | nur mit `IbanAusland` (180000361) |
| Kontoinhaber | `RolleKontoinhaber` 52: 1 Gesellschaft, 2 abweichende Person | `Kontoinhaber/RolleKontoinhaber` 25: 1, 2, 3 oder 99 | IBAN und Rolle nur gemeinsam (180000493); Name des abweichenden Inhabers genau bei Rolle 2 (KapG, 180000288 und 180000289) oder 99 (EUn, 180000256 und 180000257) |
| `Steuerart` | nein | 24: 1 Personensteuern, 2 Betriebssteuern, 3 alle | Pflicht (180000029); bis zu zwei Konten, bei 3 nur eines (180000515), nie zweimal dieselbe (180000005) |

- Ein ausländisches Konto ist also zulässig. Der BIC ist zusätzlich Pflicht bei einer IBAN aus Albanien, Monaco, Montenegro, Nordmazedonien, Republik Moldau, San Marino, **Serbien (seit ERiC 45)** oder der Schweiz (`AL`, `MC`, `ME`, `MK`, `MD`, `SM`, `RS`, `CH`; KapG 180000286, EUn 180000027); bei allen anderen Ländern ist er entbehrlich.
- Die IBAN wird auf Aufbau, länderspezifisches Format und Prüfziffer geprüft (Blatt „Formale Fehler“). Serbien hat die Form `RS`, zwei Prüfziffern, 18 Ziffern (Anhang des Entwicklerhandbuchs).
- Das Formular verlangt dazu: „Bitte übermitteln Sie das ausgefüllte SEPA-Lastschriftmandat.“ Die Bankverbindung ist keine Pflichtangabe des Fragebogens.

## Was welche Prüfung abdeckt
Am 27.11.2026 lokal ausgeführt, ohne Senden, ohne Zertifikat, mit der ERiC-Bibliothek 44.3.6.0 (Linux x86_64) und dem Validator `xmlschema` gegen die amtlichen Schemata:

| Prüfung | Was sie prüft | Ergebnis am 27.11.2026 | Braucht |
|---|---|---|---|
| Schema (`elster11_FsE_<Art>_202401_extern.xsd`, frei herunterladbar) | Hülle (`TransferHeader`, `NutzdatenHeader`) und Nutzdaten: Elementnamen, Reihenfolge, Wiederholbarkeit, Formate, Aufzählungswerte, Namensraum | amtliche Beispiele KapG und EUn 202401 und 202501 gültig; `KleinUnternUSt` = "vielleicht" abgelehnt ("value must be one of ['true']"); **ein KapG-Datensatz ohne `FragebogenTyp` ist schemagültig**, weil im Nutzdatenschema jedes Element `minOccurs="0"` hat | nichts |
| `EricCheckXML()` der ERiC-Bibliothek | dieselbe Schemaprüfung durch ERiC; laut API-Referenz für alle Datenartversionen außer ElsterKMV und Bilanz | Beispiele: "Verarbeitung fehlerfrei"; ungültiger Aufzählungswert: Fehler 610301200 mit "value 'vielleicht' not in enumeration"; ohne `FragebogenTyp`: fehlerfrei (wie das Schema) | ERiC-Bibliothek; keine Hersteller-ID, kein Zertifikat |
| `EricBearbeiteVorgang()` mit `ERIC_VALIDIERE` (Plugin `checkElsterFSE`) | Schema und Plausibilitätsregeln der Jahresdokumentation mit amtlichen Fehlercodes und Texten | amtliches Beispiel mit der Illustrations-ID 74931: Fehler 610301202 "Die im XML angegebene Hersteller-ID ist gesperrt. Bitte verwenden Sie Ihre eigene Hersteller-ID auch für Testfälle." Ebenso mit dem Flag Hinweisprüfung allein | eigene Hersteller-ID im `TransferHeader` |
| Senden mit Testmerker | Transport, Signatur, Annahme | nicht ausgeführt | Hersteller-ID und Testzertifikat |

Folgen:

- Pflichtfelder, Ausschlüsse und Summenregeln (zum Beispiel 180000001, 180000299, 180000316, 180000360, 180000545) prüft nur das Plugin. Ohne Hersteller-ID bleibt dafür nur eine eigene Prüfung nach den Regeln der Jahresdokumentation (Blatt "Regeln" mit Fehlercode, Prüfbedingung und Text).
- Das Entwicklerhandbuch nennt für jede Prüfung mit ERiC die eigene Hersteller-ID als Voraussetzung (Kap. 6.5.3): "Sie ist sowohl für Echtfälle als auch für Testfälle zu verwenden. Denn nur mit der eigenen Hersteller-ID können XML-Datensätze vom ERiC und von ELSTER verarbeitet werden." Für `EricCheckXML()` traf das am 27.11.2026 nicht zu; die Funktion ist laut Handbuch für die Entwicklungsphase gedacht ("programmatisch kann während der Software-Entwicklungsphase die API-Funktion EricCheckXML() verwendet werden", Kap. 5.1, S. 84).
- Bezugsquelle: Das Dokumentationspaket liegt ohne Anmeldung unter `download.elster.de` (HTTP 200 am 27.11.2026).

## Version
- ERiC 44.3.6.0 und ebenso 45.2.6.0 (gelesen am 01.12.2026, Wortlaut gleich) kennen je Datenart die Versionen 202401 (Testmerker wahlfrei) und 202501 (Testmerker Pflicht, also nur Testfälle) (Entwicklerhandbuch Kap. 9.12). Das Portal bietet für Einzelunternehmen am 27.11.2026 nur Version 202401 an.
- Die Jahresdokumentation führt neben den gültigen Zeilen auch "(alt)"-Zeilen und als "GELOESCHT" markierte Kontexte; maßgeblich für 202401 sind die übrigen Zeilen.

## Abgabe, Beträge in vollen Euro und Religion (Stand 27.11.2026)
Abgabe der Datei:

- Die öffentlichen Formularseiten „Fragebogen zur steuerlichen Erfassung für Einzelunternehmen“ (`fseeun`) und „… Gründung einer Kapitalgesellschaft beziehungsweise Genossenschaft“ (`fsekapg`), die Anleitung zum Einzelunternehmen und die allgemeine Hilfe zu Mein ELSTER (`help_eop`) nennen am 27.11.2026 keinen Upload und keinen Import einer XML-Datei. Die Anleitung kennt nur Anhänge als PDF (höchstens 200 Seiten, 10 MB je Anhang).
- Einen XML-Upload aus der Software anderer Anbieter nennt Mein ELSTER öffentlich nur für die Umsatzsteuer-Voranmeldung (Formularseite `ustvaeru`: „Falls Sie Software von anderen Anbietern nutzen, die eine XML-Datei erzeugen kann, so können Sie auch Ihre XML-Daten von externen Anbietern im nächsten Schritt hochladen.“), siehe ELSTER-Datenarten und Übermittlungswege.
- Folgerung: Der ElsterFSE-Datensatz ist ein Datensatz für die Übermittlung über ERiC mit eigener Hersteller-ID (§ 138 Abs. 1b Satz 2 AO: „über die amtlich bestimmte Schnittstelle“). Die Software behauptet nicht, dass Mein ELSTER die Datei annimmt. Ohne eigene Übermittlung gibt sie die Angaben in der Reihenfolge des Formulars mit Zeile und Wert aus, damit die Person sie im Formular in Mein ELSTER einträgt und dort sendet; die XML-Datei bleibt ein Prüf- und Archivstück. Wortlaut für die Person: „Trage diese Angaben im Fragebogen zur steuerlichen Erfassung in Mein ELSTER ein und sende ihn dort ab. Decuma übermittelt den Fragebogen nicht.“

Beträge in vollen Euro:

- Alle Planfelder (Gesamtumsatz, Zahllast oder Überschuss, voraussichtliche Einkünfte, bei KapG Gewinn, zu versteuerndes Einkommen, Gewerbeertrag) haben in der Jahresdokumentation das Format „GeldBetragOhneCent“: Gesamtumsatz und Zahllast ohne Vorzeichen (Kennzeichen `U`, Null erlaubt), Einkünfte und Gewinn mit Minusvorzeichen (Kennzeichen `N`, Muster `^(?=.{1,12}$)(-(?=.*[1-9].*))?(?!0\d)\d{1,12}$`): Ziffernfolge ohne Punkt, Leerzeichen und Komma, keine führenden Nullen, kein Minus vor null. Fehlertext: „Volle Geldbeträge müssen als Ziffernfolge ohne Punkt, Leerzeichen oder Komma eingetragen werden.“
- Eine Rundungsrichtung nennen weder Jahresdokumentation noch Anleitung; die Anleitung fragt nach „voraussichtlichen“ Umsätzen und Einkünften. Abrunden und kaufmännisches Runden sind deshalb beide formgerecht; der Unterschied ist kleiner als ein Euro je Feld. Die Software hält die gewählte Richtung als Regelparameter fest.
- Ausnahme: Ob die Kleinunternehmerregelung im Gründungsjahr möglich ist, entscheidet der nicht gerundete Planumsatz gegen 25.000 Euro (§ 19 Abs. 1 UStG, „nicht überschritten“). Liegt er über 25.000 Euro, der geschriebene volle Betrag aber bei 25.000 Euro, fragt die Software nach dem Planumsatz in vollen Euro, statt zu runden (Regel 180000544 würde sonst die Wahl der Regelung auf einen Betrag stützen, der die Grenze nicht zeigt).

Religion (EUn, Regel 180000003):

- `AllgAngaben/Inhaber/NatPers/Religion` ist mit Name, Vorname und Geburtsdatum gemeinsam Pflicht; Werte sind die zweistelligen Religionsschlüssel der Liste „Religionsschluessel_ab_VZ_2014“ (23 Werte, `11` = nicht kirchensteuerpflichtig). Die Anleitung: „Wählen Sie die zutreffende Konfession aus, wenn Sie einer Religionsgemeinschaft angehören, die Kirchensteuer erhebt“, sonst „Sonstige“ oder „nicht kirchensteuerpflichtig“.
- Ein Kirchensteuerabzugsmerkmal, das eine GmbH für einen Gesellschafter beim Bundeszentralamt abgefragt hat ([Gewinnausschüttung](gewinnausschuettung-gmbh.md)), darf nicht dafür verwendet werden: „Der Kirchensteuerabzugsverpflichtete darf die von ihm für die Durchführung des Kirchensteuerabzugs erhobenen Daten ausschließlich für diesen Zweck verarbeiten“, der Zugriff für andere Zwecke ist zu sperren, ohne Einwilligung keine andere Verarbeitung (§ 51a Abs. 2c Satz 8 bis 10 EStG nach der Aufzählung in Satz 1). Es trägt zudem einen sechsstelligen Kirchensteuerschlüssel und einen Satz zum Stichtag, nicht den zweistelligen Religionsschlüssel.
- Folgerung: Die Software belegt die Religion nicht aus gespeicherten Kirchensteuerdaten vor; die Person wählt den Schlüssel bei jedem Fragebogen selbst. Ohne Antwort entsteht kein Datensatz (Rückfrage).

## Quellen
- AO § 138 Abs. 1b, https://www.gesetze-im-internet.de/ao_1977/__138.html, abgerufen am 27.11.2026
- ELSTER, ERiC-Dokumentationspaket 44.3.6.0, https://download.elster.de/download/eric/eric_44/ERiC-44.3.6.0-Dokumentation.zip, abgerufen am 27.11.2026 (123.217.775 Bytes); darin gelesen: `Dokumentation/Datenarten/ElsterFSE/KapG/` und `EUn/` (Schemata 202401 und 202501, Blätter Kontexte, Felder, Regeln, Texte), `Datenartversionmatrix.ods`, `ERiC-Entwicklerhandbuch.pdf` Kap. 5.1 (S. 84), 6.2.1 (S. 154 f.), 6.5.3, 9.12 (S. 398 bis 407), `ERiC-API-Referenz` und `include/ericapi.h` zu `EricCheckXML ()`
- ELSTER, Dokumentationspaket `ERiC-45.2.6.0-Dokumentation.zip` (124.906.035 Bytes), https://download.elster.de/download/eric/eric_45/ERiC-45.2.6.0-Dokumentation.zip, gelesen am 01.12.2026: `Datenarten/ElsterFSE/KapG` und `EUn` (Schemata und Jahresdokumentation 202401 und 202501, Blätter „Felder“, „Regeln“, „Formale Fehler“), Entwicklerhandbuch Kap. 9.12 und Anhang (IBAN-Muster), Release Notes 4.1.4
- ELSTER, ERiC-Softwarepaket `ERiC-44.3.6.0-Linux-x86_64.jar`, https://download.elster.de/download/eric/eric_44/ERiC-44.3.6.0-Linux-x86_64.jar (521.062.399 Bytes), Plugins `libcheckElsterFSE_2024.so` und `libcheckElsterFSE_2025.so`; lokaler Lauf ohne Senden am 27.11.2026
- ELSTER, Entwicklerseite ERiC, https://www.elster.de/elsterweb/entwickler/infoseite/eric, abgerufen am 27.11.2026 (angemeldeter Entwicklerbereich, nur gelesen)
- ELSTER, Fragebogen zur steuerlichen Erfassung für Einzelunternehmen, https://www.elster.de/eportal/formulare-leistungen/alleformulare/fseeun, und Anleitung https://www.elster.de/eportal/helpGlobal?themaGlobal=help_fseeun_202401, abgerufen am 27.11.2026
- UStG § 19, https://www.gesetze-im-internet.de/ustg_1980/__19.html, abgerufen am 27.11.2026
- EStG § 51a Abs. 2c, https://www.gesetze-im-internet.de/estg/__51a.html, abgerufen am 27.11.2026
- ELSTER, Formularseiten Fragebogen Kapitalgesellschaft https://www.elster.de/eportal/formulare-leistungen/alleformulare/fsekapg und Umsatzsteuer-Voranmeldung https://www.elster.de/eportal/formulare-leistungen/alleformulare/ustvaeru, Allgemeine Hilfe zu Mein ELSTER https://www.elster.de/eportal/helpGlobal?themaGlobal=help_eop, abgerufen am 27.11.2026
- ELSTER, Jahresdokumentation_FsE_EUn_202401 und _KapG_202401 (Dokumentationspaket oben), Blätter „Felder“ (Format der Planfelder, Religion), „Benutzerdefinierte Typen“ (Religionsschluessel_ab_VZ_2014, Formatkennzeichen) und „Formale Fehler“ (GeldbetragOhneCent), gelesen am 27.11.2026
- BMF-Schreiben vom 18.03.2025, Sonderregelung für Kleinunternehmer (Neufassung Abschnitt 19.1 UStAE), https://www.bundesfinanzministerium.de/Content/DE/Downloads/BMF_Schreiben/Steuerarten/Umsatzsteuer/Umsatzsteuer-Anwendungserlass/2025-03-18-sonderregelung-kleinunternehmer.pdf?__blob=publicationFile&v=3, abgerufen am 27.11.2026
