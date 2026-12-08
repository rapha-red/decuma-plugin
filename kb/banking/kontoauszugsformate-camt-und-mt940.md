---
type: Recherche
title: Elektronische Kontoauszüge, camt.053, camt.052, MT940 und MT942
description: Welche Formate ein deutsches Unternehmen von seiner Bank erhält (camt.053 Tagesauszug, camt.052 untertägig, camt.054 Sammler, MT940 und MT942 als Altformate), wer sie festlegt (Deutsche Kreditwirtschaft, Anlage 3 des DFÜ-Abkommens, ISO 20022), geltende Version camt.053.001.08 und Ende von Version 02 und MT940, Aufbau eines camt.053 mit allen für die Buchhaltung nötigen Elementen, Sammelbuchungen, Kontinuitätsprüfung, MT940-Felder mit den Unterfeldern des Feldes 86, Zeichensatz und Fallstricke, mit synthetischem Beispiel; öffnen, bevor ein Kontoauszug eingelesen, ein Umsatz einem offenen Posten zugeordnet oder ein Importformat entworfen wird.
tags: [banking, kontoauszug, camt053, camt052, mt940, iso20022, import, 2026]
status: stable
---

# Elektronische Kontoauszüge, camt.053, camt.052, MT940 und MT942

## Ergebnis
- Herausgeber der deutschen Regeln ist die Deutsche Kreditwirtschaft (DK) mit der „Anlage 3 der Schnittstellenspezifikation für die Datenfernübertragung zwischen Kunde und Kreditinstitut gemäß DFÜ-Abkommen, Spezifikation der Datenformate“. Geltende Fassung: Version 26.11 vom 09.04.2026, „gültig ab 15. November 2026“ (Vorgänger: Version 3.9 vom 12.03.2025). Kontoinformationen stehen in Kapitel 7.
- Die DK legt keine eigenen Formate fest, sondern Belegungsregeln für die unveränderten ISO-20022-Schemata (Kapitel 7, Einleitung).
- Standard seit November 2025: nur noch camt. Kapitel 7: „Seit November 2025 sind die beiden ISO 20022 basierenden Cash Management-Nachrichten camt.053 und camt.052 der alleinige Standard für elektronische Kontoinformationen der Deutschen Kreditwirtschaft.“
- Geltende Versionen: camt.052.001.08, camt.053.001.08 und camt.054.001.08 („auf Basis der ISO 20022-Version 2019“). Maßgeblich für deutsche Banken ist die Version 08.
- Ende der Altformate laut DK (Seite „Format LifeCycle“): End of LifeCycle „11/2025“ für MT940 und MT942 sowie für camt.053.001.02, camt.052.001.02 und camt.054.001.02; kein Enddatum für die Versionen 08. Wörtlich: „Ab dem 23. November 2025 sind MT940 und MT942 kein DK-Standard mehr. Außerdem entfällt die Unterstützung für die Version 02 der camt.052/camt.053/camt.054.“ Der konkrete Tag liegt beim Institut („über den konkreten Tag entscheidet der ZDL“).
- Kapitel 8 der Anlage 3 lautet seit Version 3.9 (Änderungsantrag `CR-FS-24-02-Loeschung_Kapitel_8` im Archiv der Version 3.8) nur noch „Kontoinformationen gemäß SWIFT (MT940/MT942) (entfallen)“. Die letzte Beschreibung von MT940 und MT942 steht in Version 3.8 vom 08.04.2024 (Archiv der DK); aus ihr stammen die MT-Angaben unten.
- Rollen der Nachrichten (Kapitel 7): camt.052 „Untertägiger Umsatz (Vormerkposten)“, camt.053 „Tagesauszug“, camt.054 „Sammeldateien (z.B. Lastschrift-Rückgaben, aufgelöste Sammler)“. Gebucht wird aus camt.053; camt.052 ist Vorschau.
- Eine camt-Nachricht enthält nach DK-Regel genau ein Konto und genau ein Statement.
- Altbestände in MT940 oder camt Version 02 können weiter vorkommen (Archive, Institute mit Zusatzangebot). Ob ein bestimmtes Institut sie 2026 noch ausliefert, ist institutsabhängig.
- CSV-Exporte sind kein DK-Format: Der Text der Anlage 3 Version 26.11 enthält das Wort „CSV“ nicht (Volltextsuche). Spalten, Kodierung und Trennzeichen sind institutsspezifisch; eine Primärquelle dafür gibt es nicht.

Buchhalterische Verarbeitung der eingelesenen Umsätze: [Zahlungsabgleich und offene Posten](zahlungsabgleich-und-offene-posten.md). Aufbewahrung des Empfangsformats: GoBD-Anforderungen.

## Spezifikation

### Abholung
- EBICS: camt.053 mit BTF-Parameter EOP/DE//camt.053/ZIP (Auftragsart C53), camt.054 mit STM/DE//camt.054/ZIP (C54), camt.052 mit Auftragsart C52. Für camt.052 nennt Kapitel 7 den BTF-Parameter STM/DE//camt.052/ZIP, die Tabelle in Kapitel 9.2.1 dagegen REP/DE//camt.052/ZIP.
- Geliefert wird eine ZIP-Datei mit allen bereitstehenden camt-Nachrichten des Kunden (Kapitel 9.2.1). Dateinamen im ZIP: `JJJJ-MM-TT_CCC_X...X.xml`, CCC ist die Auftragsart (Kapitel 9.2.2.1).
- Namespace: `urn:iso:std:iso:20022:tech:xsd:camt.053.001.08` (Kapitel 9.2.1), entsprechend für 052 und 054.
- Die DK stellt die ISO-Schemadateien und ein fachliches Gesamtbeispiel camt.053 bereit (Seite „Ergänzende Dokumente“).

### Aufbau eines camt.053 (Kapitel 7.1)
Pfad ab `Document/BkToCstmrStmt`. „DK“ nennt die Belegungsregel der Anlage 3.

| Ebene | Element | Inhalt | DK-Regel |
|---|---|---|---|
| Nachricht | `GrpHdr/MsgId` | Kennung der Nachricht | institutsspezifisch |
| Nachricht | `GrpHdr/CreDtTm` | Erzeugungszeitpunkt | Ortszeit mit Zeitzonendifferenz |
| Auszug | `Stmt` | ein Kontoauszug | genau einmal je Nachricht |
| Auszug | `Stmt/Id` | Kennung des Auszugs | bleibt bei Größensplit gleich |
| Auszug | `Stmt/StmtPgntn/PgNb`, `LastPgInd` | Seitenzahl, letzte Seite | ohne Split 1 und true |
| Auszug | `Stmt/ElctrncSeqNb` | elektronische Auszugsnummer | Pflicht, „laufende Auszugsnummer eines Jahres“, auf allen Seiten gleich |
| Auszug | `Stmt/LglSeqNb` | Nummer des rechtlich verbindlichen (Papier-)Auszugs | optional |
| Auszug | `Stmt/FrToDt` | Zeitraum | optional, Ortszeit |
| Konto | `Stmt/Acct/Id/IBAN` | Konto | „Möglichst die Auswahl IBAN verwenden“, sonst `Othr/Id` |
| Konto | `Stmt/Acct/Ccy`, `Ownr/Nm` | Währung, Inhaber | optional |
| Konto | `Stmt/Acct/Svcr/FinInstnId/BICFI` | kontoführendes Institut | Pflicht |
| Saldo | `Stmt/Bal` | Salden | mindestens zwei |
| Saldo | `Bal/Tp/CdOrPrtry/Cd` | Saldenart | nur OPBD, CLBD, CLAV, FWAV |
| Saldo | `Bal/Amt` mit Attribut `Ccy`, `Bal/CdtDbtInd`, `Bal/Dt/Dt` | Betrag, Soll oder Haben, Datum | Betrag ohne Vorzeichen |
| Umsatz | `Stmt/Ntry` | ein gebuchter Umsatz | beliebig oft |

Saldenarten (Kapitel 7.1.5):

| Code | Bedeutung laut DK |
|---|---|
| OPBD | „Anfangssaldo“ (OpeningBooked) |
| CLBD | „Schluss-Saldo“ (ClosingBooked); „wird in der DK in der camt.053 immer angegeben. Im Falle von Splits im letzten Nachrichtenteil.“ |
| CLAV | „Aktueller Valutensaldo zum angegebenen Datum“ |
| FWAV | „Zukünftiger Valutensaldo zum angegebenen Datum“ |
| OPBD oder CLBD mit `Tp/SubTp/Cd` = INTM | Zwischensaldo bei Aufteilung auf mehrere Nachrichten |

Umsatz (`Ntry`, Kapitel 7.1.6):

| Element | Inhalt | DK-Regel |
|---|---|---|
| `NtryRef` | Referenz des Umsatzes | optional |
| `Amt` mit `Ccy` | Betrag | in Kontowährung, ohne Vorzeichen |
| `CdtDbtInd` | CRDT Haben (Gutschrift), DBIT Soll (Belastung) | Pflicht |
| `RvslInd` | Storno | nur beim Storno-Umsatz; „ändert sich nicht das Vorzeichen des Umsatzes“ |
| `Sts/Cd` | Status | im camt.053 „Nur „BOOK“ ist zu verwenden“ |
| `BookgDt/Dt` | Buchungsdatum | Pflicht |
| `ValDt/Dt` | Valuta (Wertstellung) | Pflicht |
| `AcctSvcrRef` | Bankreferenz | Pflicht, „stets die Buchungsreferenz“ |
| `BkTxCd` | Geschäftsvorfall | siehe unten |
| `AddtlInfInd/MsgNmId`, `MsgId` | Verweis auf ein camt.054 | bei Sammlern |
| `NtryDtls` | Details | genau einmal |
| `NtryDtls/Btch` | Angaben zum Sammler (`MsgId`, `PmtInfId`, `NbOfTxs`, `TtlAmt`) | optional |
| `NtryDtls/TxDtls` | Einzeltransaktion | mindestens einmal |
| `AddtlNtryInf` | Freitext, z. B. Bezeichnung des Geschäftsvorfalls | optional |

Geschäftsvorfall (`BkTxCd`, Kapitel 7.1.8.5):

- `Domn/Cd`, `Domn/Fmly/Cd`, `Domn/Fmly/SubFmlyCd`: der ISO Bank Transaction Code aus Domäne, Familie und Unterfamilie. Auf Ebene `TxDtls` Pflicht. Auf Ebene `Ntry` darf das Element leer sein („Für BkTxCd kann als ein „leeres Tag“ angegeben werden“); bei aufgelösten Sammlern steht dort ein Sammler-Code.
- `Prtry/Cd` mit `Prtry/Issr` = „DK“: optional, „für einen Übergangszeitraum noch empfohlen“. Inhalt ist ein zusammengesetzter Code, verbunden mit „+“: 1. vierstelliger SWIFT-Transaction-Code, 2. Geschäftsvorfallcode (GVC), 3. optional Primanota-Nummer, 4. Textschlüsselergänzung. Beispiele der DK: `NTRF+116+9002/405` (SEPA-Überweisung), `NRTI+109++901` (Lastschriftrückgabe ohne Primanota, zwei Pluszeichen markieren die Lücke), `NTRF+116`. Auf Ebene `Ntry` kann auch nur der GVC stehen.
- Zuordnung GVC zu ISO-Code: Anhang 1 der Anlage 3 (Tabelle, Stand 09.04.2026). Auszug:

| GVC | Geschäftsvorfall | Soll oder Haben | Domäne / Familie / Unterfamilie |
|---|---|---|---|
| 166 | SEPA Credit Transfer (Einzelbuchung-Haben) | Haben | PMNT / RCDT / ESCT |
| 116 | SEPA Credit Transfer (Einzelbuchung-Soll) | Soll | PMNT / ICDT / ESCT |
| 194 | SEPA Credit Transfer (Sammler-Haben) | Haben | PMNT / RCDT / ESCT |
| 191 | SEPA Credit Transfer (Sammler-Soll) | Soll | PMNT / ICDT / ESCT |
| 105 | SEPA Direct Debit (Einzelbuchung-Soll, Core) | Soll | PMNT / RDDT / ESDD |
| 104 | SEPA Direct Debit (Einzelbuchung-Soll, B2B) | Soll | PMNT / RDDT / BBDD |
| 109 | SEPA Direct Debit (Soll, Rückbelastung, Core) | Soll | PMNT / IDDT / UPDD |
| 159 | SEPA Credit Transfer Rückbuchung | Haben oder Soll | Haben PMNT / ICDT / RRTN, Soll PMNT / RCDT / RRTN |
| 805 | Abschluss | Soll oder Haben | ACMT / OPCL / ACCC |
| 808 | Gebühren (Soll), Erstattung von Gebühren (Haben) | Soll oder Haben | Soll ACMT / MDOP / CHRG, Haben ACMT / MCOP / CHRG; daneben dieselben Familien unter PMNT und TRAD |
| 835 | Sonstige nicht definierte GV-Arten | Soll oder Haben | XTND / NTAV / NTAV |

Sammler und Einzelbuchung teilen sich denselben ISO-Code (166 und 194, 116 und 191); der Anhang unterscheidet sie am „Vorhandensein des Batchblocks“.

Transaktionsdetails (`NtryDtls/TxDtls`, Kapitel 7.1.7):

| Element | Inhalt | DK-Regel |
|---|---|---|
| `Refs/EndToEndId` | Ende-zu-Ende-Referenz des Auftraggebers | optional |
| `Refs/MndtId` | Mandatsreferenz der Lastschrift | optional |
| `Refs/MsgId`, `PmtInfId`, `InstrId`, `TxId`, `AcctSvcrRef`, `UETR` | weitere Referenzen | optional |
| `Amt` mit `Ccy` | Betrag der Einzeltransaktion | Pflicht, in Kontowährung |
| `CdtDbtInd` | Soll oder Haben | falls belegt, gleich dem des Umsatzes |
| `AmtDtls` | abweichende Beträge (Ursprungsbetrag, Währungsumrechnung) | nur bei Abweichung vom Betrag |
| `BkTxCd` | Geschäftsvorfall | Pflicht |
| `Chrgs` | Entgelte | grundsätzlich auf dieser Ebene; `Rcrd/Amt`, `Rcrd/ChrgInclInd` (true: im Umsatz enthalten, false: separat gebucht) |
| `RltdPties/Dbtr/Pty/Nm`, `RltdPties/DbtrAcct/Id/IBAN` | Zahler und sein Konto | optional |
| `RltdPties/Cdtr/Pty/Nm`, `RltdPties/CdtrAcct/Id/IBAN` | Empfänger und sein Konto | optional |
| `RltdPties/Cdtr/Pty/Id/PrvtId/Othr/Id` | Gläubiger-Identifikationsnummer | „Bei SEPA-Lastschrift“ hier anzugeben, „wie in pain.008“ |
| `RltdPties/UltmtDbtr`, `UltmtCdtr` | abweichender Zahler oder Empfänger | optional |
| `RltdAgts/DbtrAgt`, `CdtrAgt` | beteiligte Institute (BIC) | optional |
| `RmtInf/Ustrd` | unstrukturierter Verwendungszweck | beliebig oft, je höchstens 140 Zeichen |
| `RmtInf/Strd` | strukturierter Verwendungszweck | beliebig oft |
| `RmtInf/Strd/CdtrRefInf/Ref` mit `Tp/CdOrPrtry/Cd` | Referenz des Zahlungsempfängers; SCOR: „vom Zahlungsempfänger bereitgestellte strukturierte Referenz“ | optional |
| `RmtInf/Strd/RfrdDocInf/Nb`, `Tp/CdOrPrtry/Cd` | Belegnummer und Belegart, z. B. CINV „Ist eine Rechnung“, CREN „Ist eine Gutschrift“ | optional |
| `RmtInf/Strd/RfrdDocAmt` | Beträge zum Beleg (`DuePyblAmt`, `DscntApldAmt`, `CdtNoteAmt`, `RmtdAmt`) | optional |
| `Purp/Cd`, `LclInstrm/Cd` | Zweck, Verfahren (z. B. CORE, B2B, INST) | optional |
| `RtrInf` | Rückgabegrund | „Im Falle von Rückgaben zu belegen“ |
| `AddtlTxInf` | Freitext | optional |

Die Gegenpartei ist bei einer Gutschrift der Zahler (`Dbtr`), bei einer Belastung der Empfänger (`Cdtr`). Bei Rückgaben werden die Parteien nicht getauscht: Die DK behält die Rollen der ursprünglichen Transaktion bei (Kapitel 7.1.7.4).

### Was das ISO-Schema zulässt und die DK einschränkt
Am ISO-Schema camt.053.001.08 abgelesen (Schemadatei von iso20022.org, abgerufen am 24.11.2026):

- `Stmt` darf im Schema beliebig oft vorkommen (mindestens einmal); die DK verlangt genau eines je Nachricht. Eine schemagültige Datei mit mehreren `Stmt` ist also möglich, entspricht aber nicht der DK-Regel.
- `BookgDt`, `ValDt` und `AcctSvcrRef` am Umsatz sind im Schema freiwillig, nach der DK-Regel Pflicht. `RvslInd` ist freiwillig, `Amt` trägt die Währung als Pflichtattribut `Ccy`, `BkTxCd` darf leer sein.
- Das Schema prüft keine Summen: Saldenprobe und Summenregel der Sammler sind Prüfungen des einlesenden Programms.

- Ein Sammler fasst Posten gleicher Buchungsrichtung, gleichen Buchungstags und gleicher Valuta zusammen. Betrag, Buchungstag, Valuta und Bankreferenz stehen am Umsatz (`Ntry`).
- Fall A, Auflösung im Auszug: jeder Einzelposten ist eine Wiederholung von `TxDtls`. Summenregel: `Ntry/Amt` = Summe aller `NtryDtls/TxDtls/Amt`.
- Fall B, Verweis auf ein camt.054: `Ntry/AddtlInfInd` nennt die Nachricht; im Auszug steht nur die Summe. „Es kann pro Entry nur auf eine camt.054-Nachricht verwiesen werden.“
- Fall C, Verweis auf die eingereichte Datei: `NtryDtls/Btch/PmtInfId` enthält die Sammlerreferenz des Kunden aus seiner Zahlungsdatei (z. B. pain.001), dazu optional `MsgId` und `NbOfTxs`.
- Ohne Auflösung kann `Btch/NbOfTxs` allein die Anzahl nennen.
- Einzelbuchung (Kapitel 7.5): genau ein `TxDtls`; `Ntry/Amt` und `TxDtls/Amt` sind gleich.

### Größe und Seiten (Kapitel 7, Einleitung, und 7.1.5)
- Empfehlung: höchstens 20 MB je Nachricht. Größere Auszüge werden über die Pagination geteilt: gleiche `ElctrncSeqNb`, gleiche `Stmt/Id`, steigende `PgNb`.
- Salden bei Aufteilung: erste Nachricht OPBD und CLBD mit INTM; mittlere Nachrichten OPBD mit INTM und CLBD mit INTM; letzte Nachricht OPBD mit INTM und CLBD.

### Kontinuitätsprüfung
- Innerhalb eines Auszugs: OPBD plus Summe der Umsätze (Haben positiv, Soll negativ) = CLBD. Bei mehreren Seiten gilt das je Seite mit den Zwischensalden und über alle Seiten mit OPBD der ersten und CLBD der letzten.
- Zwischen Auszügen: CLBD des Auszugs n = OPBD des Auszugs n+1 für dasselbe Konto. Diese Gleichheit steht in Kapitel 7 nicht ausdrücklich; sie folgt aus der Bedeutung der Codes („Anfangssaldo“, „Schluss-Saldo“).
- Lückenprüfung: `ElctrncSeqNb` ist Pflicht und „stellt die laufende Auszugsnummer eines Jahres dar“. Ob jedes Institut bei 1 beginnt und ob an umsatzlosen Tagen ein Auszug mit eigener Nummer entsteht, regelt Kapitel 7 nicht.
- MT940: Dieselbe Probe gilt mit `:60F:` als Anfangs- und `:62F:` als Schlusssaldo; ein Saldo mit der Kennung D ist ein Sollsaldo und geht negativ ein. Jede Nachricht einer Datei wird für sich geprüft.
- Das Datum des OPBD ist kein verlässliches Merkmal: Die DK vermerkt zum Code, die Institute „ändern dadurch nicht ihre Vorgehensweise bei der Setzung des Saldodatums“. Das Beispiel in Kapitel 7.1.5 zeigt den OPBD mit dem Vortag, das Gesamtbeispiel der DK mit dem Auszugstag. Für die Verkettung zählen Betrag und Nummer, nicht das Saldodatum.

### camt.052 (Kapitel 7.2)
Abweichungen vom camt.053:

- Wurzel `BkToCstmrAcctRpt` mit `Rpt` statt `Stmt`, `RptPgntn` statt `StmtPgntn`.
- `ElctrncSeqNb` ist optional, Salden sind optional.
- Status: „Neben BOOK auch INFO und PDNG zulässig“. PDNG: „Die zugehörige Buchung ist noch nicht final. … Wird die Buchung finalisiert, wird der Umsatz im nächsten Tagesauszug oder Kontobericht mit dem Status „BOOK“ bereitgestellt.“ INFO: „Es ist kein Umsatz für das Konto gebucht.“
- Buchungsdatum und Valuta sind nicht Pflicht; bei PDNG und INFO sind es voraussichtliche Daten.

### MT940 und MT942 (Anlage 3 Version 3.8, Kapitel 8, nicht mehr Standard)
Die DK-Fassung ist eine eingeschränkte Belegung der SWIFT-Formate, Stand SWIFT Standards Release Guide 2001. Felder des MT940 (Kapitel 8.2.2):

| Feld | Name | Aufbau |
|---|---|---|
| `:20:` | Auftragsreferenznummer | bis 16 Zeichen, Pflicht |
| `:21:` | Bezugsreferenznummer | optional, sonst „NONREF“ |
| `:25:` | Kontobezeichnung | bis 35 Zeichen: „BLZ/Konto-Nr. oder BIC/Konto-Nr. oder IBAN“ |
| `:28C:` | Auszugsnummer | Auszugsnummer bis 5 Ziffern, „/“, Blattnummer; „falls eine Auszugsnummer nicht unterstützt wird, ist „0“ einzustellen“ |
| `:60F:` | Anfangssaldo | C oder D (Haben, Soll), Buchungsdatum JJMMTT, Währung, Betrag mit Dezimalkomma; `:60M:` bei Zwischensaldo |
| `:61:` | Umsatz | Valuta JJMMTT, Buchungsdatum MMTT (optional), C, D, RC (Storno Haben) oder RD (Storno Soll), optional dritte Stelle der Währung, Betrag, Konstante „N“, Buchungsschlüssel (3 Zeichen), Kundenreferenz bis 16 Zeichen oder „NONREF“, „//“ und Bankreferenz; in einer zweiten Zeile optional `/OCMT/` (Ursprungsbetrag) und `/CHGS/` (Gebühren) |
| `:86:` | Mehrzweckfeld | bis 6 Zeilen zu 65 Zeichen, gehört zum vorangehenden `:61:` |
| `:62F:` | Schlusssaldo | wie `:60F:`; `:62M:` bei Zwischensaldo |
| `:64:`, `:65:` | aktueller und zukünftige Valutensalden | optional |

Strukturierte Belegung des Feldes `:86:` (Kapitel 8.2.4, „freigestellt“): Das Feld beginnt mit dem dreistelligen Geschäftsvorfallcode; es folgen Unterfelder, jeweils eingeleitet durch „?“ und den Feldschlüssel.

| Feldschlüssel | Inhalt | Länge |
|---|---|---|
| (Stellen 1 bis 3) | Geschäftsvorfallcode | 3 |
| `?00` | Buchungstext | bis 27 |
| `?10` | Primanoten-Nummer | bis 10 |
| `?20` bis `?29` | Verwendungszweck | je bis 27 |
| `?30` | BLZ, bei SEPA BIC der Gegenpartei | bis 12 |
| `?31` | Kontonummer, bei SEPA IBAN der Gegenpartei | bis 34 |
| `?32` bis `?33` | Name der Gegenpartei | je bis 27 |
| `?34` | Textschlüsselergänzung | 3 |
| `?60` bis `?63` | Fortsetzung des Verwendungszwecks | je bis 27 |

Bezeichner im Verwendungszweck bei SEPA-Zahlungen, in dieser Reihenfolge, jeder am Anfang eines Unterfelds: `EREF+` Ende-zu-Ende-Referenz, `KREF+` Kundenreferenz, `MREF+` Mandatsreferenz, `CRED+` Creditor Identifier, `DEBT+` Originators Identification Code, `COAM+` und `OAMT+` Beträge bei Rücklastschriften, `SVWZ+` SEPA-Verwendungszweck, `ABWA+` abweichender Überweisender oder Zahlungsempfänger, `ABWE+` abweichender Zahlungsempfänger oder Zahlungspflichtiger. „Bei Längenüberschreitung wird im nachfolgenden Subfeld ohne Wiederholung des Bezeichners fortgesetzt.“

Weitere Regeln des Kapitels 8 (am 24.11.2026 in Version 3.8 nachgelesen):

- Beträge haben das Format „dezimal“: Der Teil vor dem Komma hat wenigstens eine Ziffer, „ein Dezimalkomma ist Pflicht“; Nachkommastellen können fehlen (`1000,` ist 1.000,00). Punkt und Tausendertrennzeichen kommen nicht vor.
- Feld `:61:` nennt die Valuta mit Jahr (JJMMTT), das Buchungsdatum nur als MMTT und nur freiwillig. Eine Regel, aus der das Jahr des Buchungsdatums folgt, enthält Kapitel 8 nicht. Folgerung: Das Buchungsdatum liegt zwischen dem Datum des Anfangssaldos (`:60F:`) und dem des Schlusssaldos (`:62F:`), beide mit Jahr („Buchungsdatum des Saldos“); das Jahr wird so gewählt, dass das Datum in dieser Spanne liegt. Ergibt das kein oder mehr als ein Jahr, wird nicht geraten. Im ersten Auszug kann das Datum des Anfangssaldos `000000` sein.
- Feld `:61:` ohne Buchungsdatum (das Unterfeld hat den Status „O“, freiwillig): Die Valuta ist kein Buchungsdatum und wird nicht dafür eingesetzt. Was sich aus Kapitel 8 ableiten lässt (Folgerung aus „Buchungsdatum des Saldos“ in `:60F:` und `:62F:`, kein ausdrücklicher Satz): Umfasst der Auszug nur einen Buchungstag, weil Anfangs- und Schlusssaldo dasselbe Datum tragen oder das Datum des Schlusssaldos der einzige Tag nach dem Datum des Anfangssaldos ist, dann ist das Buchungsdatum das Datum des Schlusssaldos; es wird als abgeleitet gekennzeichnet. Liegen mehrere Tage zwischen den beiden Salden oder ist das Datum des Anfangssaldos `000000`, wird der Umsatz mit einer Rückfrage gehalten, die die Valuta als Hinweis zeigt; er wird bis zur Antwort nicht gebucht. Die Saldenprobe der Datei rechnet ihn mit, weil sie nur Beträge vergleicht. Der gehaltene Umsatz ist echtes Geld auf dem Auszug (die Bank hat ihn gebucht, er steckt in ihrem Schlusssaldo): Er zählt sofort im Bestand des Bankkontos und in der Kontinuitätsprüfung mit dem folgenden Auszug, dessen Anfangssaldo dem Schlusssaldo einschließlich des gehaltenen Umsatzes gleicht; der folgende Auszug wird also angenommen, auch solange die Rückfrage offen ist. Nur die Buchung des Umsatzes und sein Datum warten auf die Antwort (Regel des Produkts, Folgerung). Das unterscheidet ihn von der fraglichen Zeile eines CSV-Exports, bei der nicht feststeht, ob es das Geld ein zweites Mal gibt.
- Anfangssaldo (`:60F:`) ohne brauchbares Datum (`000000` oder kein Kalenderdatum): Kapitel 8 sagt nicht, was der Empfänger dann tut; alles Folgende ist Folgerung und Regel des Produkts. Die Datei wird nicht abgewiesen. Eine einzige Rückfrage je Datei fragt nach dem Datum, ab dem der Auszug läuft. Sofort gelesen wird, was nicht von diesem Datum abhängt: Konto, Auszugsnummer, beide Salden als Beträge, je Umsatz Valuta, Betrag, Richtung, Bankreferenz sowie Tag und Monat der Buchung. Die Saldenprobe läuft auf den Beträgen, der Schlusssaldo zählt im Bestand des Bankkontos und in der Kontinuitätsprüfung (für die Verkettung zählen Betrag und Nummer, nicht das Saldodatum). Es wartet, was vom fehlenden Datum abhängt: das Jahr eines Buchungsdatums MMTT (ohne Anfangsdatum ist die Spanne nach unten offen, es passt mehr als ein Jahr, also wird nicht geraten) und das Buchungsdatum eines Umsatzes ohne MMTT; diese Umsätze sind bis zur Antwort gehalten und nicht gebucht. Ein Feld `:61:` trägt nie ein vollständiges Buchungsdatum, deshalb betrifft das jeden Umsatz der Datei. Nach der Antwort gelten die beiden Regeln oben mit dem genannten Datum.
- Soll/Haben-Kennung in `:61:`: „C“ = Haben, „D“ = Soll, „RC“ = Storno Haben, „RD“ = Storno Soll. Ob ein Storno Haben das Konto belastet oder ihm gutgeschrieben wird, sagt Kapitel 8 nicht ausdrücklich.
- Mehrere Nachrichten in einer Datei: Jede Nachricht oder Teilnachricht endet mit CR LF und einem Bindestrich; eine Datei kann mehrere Nachrichten enthalten, jede mit eigenem `:20:`, `:25:`, `:28C:` und eigenen Salden.
- Zeilenumbrüche im Feld `:86:` trennen nur die Zeilen und gehören nicht zum Inhalt; das Beispiel der DK bricht mitten in einem Unterfeld um und setzt eine Rechnungsnummer über die Grenze zweier Unterfelder ohne Leerzeichen fort.

MT942 (Kapitel 8.3): wie MT940, aber ohne Salden. Statt `:60F:` und `:62F:` stehen `:34F:` (kleinster gemeldeter Betrag), `:13D:` (Erstellungszeitpunkt), optional `:90D:` und `:90C:` (Anzahl und Summe der Soll- und Haben-Buchungen).

Syntax (Kapitel 8.1): Felder getrennt durch CR LF; eine Nachricht endet mit CR LF und „-“; der Datensatz beginnt mit CR LF; eine Zeile darf nicht mit Doppelpunkt oder Bindestrich beginnen. Sechsstellige Daten: JJ über 79 ist 19JJ, sonst 20JJ.

### Zeichensatz und Fallstricke laut Spezifikation
- camt: „prinzipiell die Zeichenkodierung „UTF-8““; alle darstellbaren Zeichen sind zulässig, Vorsysteme schränken sie teils ein (Kapitel 7).
- MT: SWIFT-Zeichensatz, ein Ausschnitt von ISO 8859; das empfangende System „sollte … keine Aufträge ablehnen, die gegen diese Vorgaben verstoßen“ (Kapitel 8.1 Nr. 9). Die Kodierung einer konkreten MT940-Datei ist damit nicht sicher vorhersagbar.
- MT940 kann weniger enthalten als camt: Die DK warnt, dass „der Informationsgehalt bei den MT-Formaten deutlich geringer ist als bei den camt-Nachrichten“ sein kann.
- Feld `:86:` fasst bei voller Belegung mehr als 6 mal 65 Zeichen („benötigt 568 Zeichen“); das „bedarf der bilateralen Absprache“. Ein Parser darf sich nicht auf sechs Zeilen verlassen.
- Name der Gegenpartei im MT940: „bei mehr als 54 Zeichen wird der Name gekürzt“.
- Feld `:61:`: Nach der Soll/Haben-Kennung kann die dritte Stelle der Währung stehen. In den Beispielen der DK steht `CR155,34` und `DR20,50`: C oder D, dann „R“ für EUR. Das ist nicht das Storno-Kennzeichen RC oder RD.
- Beträge stehen in beiden Formaten ohne Vorzeichen; die Richtung ergibt sich nur aus `CdtDbtInd` bzw. C, D, RC, RD. Ein Storno (`RvslInd` true) kehrt die Richtung nicht um.
- Zeitangaben im camt tragen die Zeitzone (+01:00 oder +02:00); Buchungsdatum und Valuta sind reine Datumsangaben.
- Weitergeleitete Auszüge ausländischer Institute können andere Saldencodes und Belegungen enthalten (Kapitel 7.1.5, Hinweis).

### CSV-Profile (keine Primärquelle, Regeln des Produkts)
Für CSV-Exporte gibt es keine Spezifikation eines Herausgebers. Alles Folgende ist deshalb keine Formatbeschreibung, sondern die Festlegung, was ein gepflegtes Profil je Institut enthält und wie streng es angewendet wird. Maßstab ist, dass ein falsch gelesener Betrag oder Tag die Bücher verfälscht, ohne dass eine Saldenprobe es bemerkt (die meisten CSV-Exporte tragen keinen Anfangs- und Schlusssaldo).

- Ein Profil nennt: Feldtrennzeichen, Zahl der Zeilen vor den Daten und den Wortlaut der Spaltenüberschriften, die Spalten für Buchungsdatum, Valuta, Betrag, Verwendungszweck und Gegenpartei, Dezimalzeichen und Tausendertrennzeichen, Datumsformat, die Art der Richtung (Vorzeichen im Betrag oder eigene Spalte mit ihren beiden Werten) und die Zeichenkodierung.
- Nichts davon wird beim Lesen aus dem Inhalt der Datei erraten. Ein Datumsformat mit dem Monat an erster Stelle gilt nur, wenn das Profil es ausdrücklich nennt; eine Datei ohne Profil wird nicht eingelesen. Ein Profil kann vor dem Lesen aus der Datei vorgeschlagen werden (Punkt „Erkennung“ unten); gelesen wird dann streng nach diesem Profil.
- Passt die Datei nicht zum Profil (andere Überschriften, ein Betrag oder Datum, das nach dem Profil nicht lesbar ist, eine Byte-Folge, die in der Kodierung des Profils ungültig ist), wird die ganze Datei abgewiesen und nichts umgedeutet.
- Kopfzeile: Ein Profil nennt entweder den Wortlaut der Spaltenüberschriften (dann müssen sie in der Datei wörtlich so stehen) oder sagt ausdrücklich, dass die Datei keine Kopfzeile hat (dann ist schon die erste Zeile ein Umsatz, gelesen nach der Spaltenfolge des Profils). Ein Profil, das dazu nichts sagt, ist ungültig.
- Saldo: Trägt die Datei keinen Saldo, wird der Import angenommen und trägt die Warnung, dass der Saldo ungeprüft ist. Die Person kann den Schlusssaldo der Datei angeben; dann wird geprüft, ob der Bankbestand vor der Datei zuzüglich der Umsätze der Datei diesen Schlusssaldo ergibt. Stimmt es, entfällt die Warnung; stimmt es nicht, wird der Import angehalten wie bei den anderen Formaten; die Ablehnung nennt den errechneten Schlusssaldo, den angegebenen Schlusssaldo und die Differenz, damit die Person sieht, ob eine Zeile fehlt oder die Angabe falsch war.
- Zwei gleiche Zeilen in einer Datei sind zwei Umsätze. Eine Zeile, die einem schon eingelesenen Umsatz desselben Kontos in Datum, Betrag, Verwendungszweck und Gegenpartei gleicht und aus einer anderen Datei stammt, kann ohne Bankreferenz weder als Dublette noch als zweiter Umsatz erkannt werden: Sie wird dem Nutzer vorgelegt und bis dahin weder gebucht noch im Saldo mitgezählt. Vorgelegt wird in einer einzigen Rückfrage je Import, die jede fragliche Zeile mit Ja oder Nein aufführt, nicht in einer Rückfrage je Zeile.
- Erkennung (Festlegung des Produkts, Stand 07.12.2026; keine Primärquelle, keine Norm, die Einzelregeln sind Entwurf des Produkts): Ist kein Profil gewählt, wird zuerst ein gespeichertes Profil genommen, dessen Überschriften die Datei an derselben Stelle wörtlich trägt (ein Profil ohne Kopfzeile nur, wenn es das zuletzt für dieses Bankkonto genutzte ist). Sonst wird ein Profil vorgeschlagen, und zwar nur aus dem, was eindeutig ist:
  - Kodierung UTF-8, wenn die Bytes gültiges UTF-8 sind, sonst Windows-1252. Trennzeichen ist das von Semikolon, Tabulator und Komma, bei dem alle Datenzeilen gleich viele (mindestens zwei) Spalten haben.
  - Datenzeilen sind die Zeilen mit dieser Spaltenzahl, die ein Datum und einen Betrag tragen. Die Zeile direkt davor ist die Kopfzeile, wenn sie gleich viele Spalten und keinen Datums- oder Betragswert hat; Zeilen davor werden übersprungen. Ist schon die erste Zeile eine Datenzeile, hat die Datei keine Kopfzeile.
  - Datumsformat ist ein Format, in dem jeder Wert der Spalte ein Datum ist. Ein Format mit dem Monat an erster Stelle wird nie vorgeschlagen, sondern gefragt; ebenso ein Format mit Schrägstrich, solange kein Wert den Tag an erster Stelle beweist (ein Tag über 12).
  - Zahlenformat ist Dezimalkomma mit Tausenderpunkt, wenn jeder Wert der Spalte so lesbar ist, sonst Dezimalpunkt mit Tausenderkomma; eine Spalte, die in keinem der beiden lesbar ist, ist keine Betragsspalte.
  - Richtung: Vorzeichen im Betrag; trägt eine Spalte nur die Werte S und H, ist sie die Kennzeichenspalte (S Belastung, H Gutschrift) und die Beträge stehen ohne Vorzeichen.
  - Die Felder werden über die Überschriften zugeordnet (Buchungstag oder Buchungsdatum, Valuta oder Wertstellung, Betrag oder Umsatz, Saldo oder Kontostand, Verwendungszweck, Name des Gegenübers, IBAN), ohne Kopfzeile nach der Form der Werte, wo es nur einen Kandidaten gibt.
  - Ist eine Zuordnung nicht eindeutig (zwei Datumsspalten, deren Überschriften den Buchungstag nicht benennen; zwei Betragsspalten ohne Überschrift; das Datumsformat), wird je offenem Feld eine Frage gestellt, und nichts wird gelesen, bevor die Person geantwortet hat. Lässt sich kein Buchungstag oder kein Betrag finden, wird nichts vorgeschlagen; die Person legt das Profil an.
  - Nach einem erfolgreichen Import wird das Profil gespeichert; die nächste Datei mit denselben Überschriften wird ohne Frage gelesen.

## Anwendung
Synthetisches Beispiel: Tagesauszug Nr. 10 der Muster GmbH vom 15.01.2027 mit zwei Umsätzen, einem Überweisungseingang über 1.000,00 Euro und einer SEPA-Basislastschrift über 200,00 Euro. Anfangssaldo 10.000,00, Schlusssaldo 10.800,00 (frei gewählte Salden eines Ausschnitts, nicht aus dem Jahresabschluss der Muster GmbH hergeleitet, siehe Stammdaten). Alle Namen, Konten und Kennungen sind erfunden. Die Datei ist gültig nach dem ISO-Schema camt.053.001.08 aus dem Paket der DK; Saldenprobe: 10.000,00 + 1.000,00 - 200,00 = 10.800,00.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!-- Synthetisches Beispiel. Alle Namen, Konten und Kennungen sind erfunden. -->
<Document xmlns="urn:iso:std:iso:20022:tech:xsd:camt.053.001.08">
  <BkToCstmrStmt>
    <GrpHdr>
      <MsgId>MUSTER-MSG-0001</MsgId>
      <CreDtTm>2027-01-15T20:00:00+01:00</CreDtTm>
    </GrpHdr>
    <Stmt>
      <Id>MUSTER-STMT-2027-0010</Id>
      <StmtPgntn><PgNb>1</PgNb><LastPgInd>true</LastPgInd></StmtPgntn>
      <ElctrncSeqNb>10</ElctrncSeqNb>
      <CreDtTm>2027-01-15T20:00:00+01:00</CreDtTm>
      <Acct>
        <Id><IBAN>DE00000000000000000001</IBAN></Id> <!-- erfundene IBAN, keine gültige Prüfziffer; leakguard: allow -->
        <Ccy>EUR</Ccy>
        <Ownr><Nm>Muster GmbH</Nm></Ownr>
        <Svcr>
          <FinInstnId>
            <BICFI>MUSTDEFFXXX</BICFI>
            <Othr><Id>ERFUNDEN</Id><Issr>UmsStId</Issr></Othr>
          </FinInstnId>
        </Svcr>
      </Acct>
      <Bal>
        <Tp><CdOrPrtry><Cd>OPBD</Cd></CdOrPrtry></Tp>
        <Amt Ccy="EUR">10000.00</Amt>
        <CdtDbtInd>CRDT</CdtDbtInd>
        <Dt><Dt>2027-01-14</Dt></Dt>
      </Bal>
      <Bal>
        <Tp><CdOrPrtry><Cd>CLBD</Cd></CdOrPrtry></Tp>
        <Amt Ccy="EUR">10800.00</Amt>
        <CdtDbtInd>CRDT</CdtDbtInd>
        <Dt><Dt>2027-01-15</Dt></Dt>
      </Bal>
      <Ntry>
        <NtryRef>1</NtryRef>
        <Amt Ccy="EUR">1000.00</Amt>
        <CdtDbtInd>CRDT</CdtDbtInd>
        <Sts><Cd>BOOK</Cd></Sts>
        <BookgDt><Dt>2027-01-15</Dt></BookgDt>
        <ValDt><Dt>2027-01-15</Dt></ValDt>
        <AcctSvcrRef>BANKREF-0001</AcctSvcrRef>
        <BkTxCd>
          <Domn><Cd>PMNT</Cd><Fmly><Cd>RCDT</Cd><SubFmlyCd>ESCT</SubFmlyCd></Fmly></Domn>
          <Prtry><Cd>NTRF+166</Cd><Issr>DK</Issr></Prtry>
        </BkTxCd>
        <NtryDtls>
          <TxDtls>
            <Refs><EndToEndId>RE-2027-0001</EndToEndId></Refs>
            <Amt Ccy="EUR">1000.00</Amt>
            <CdtDbtInd>CRDT</CdtDbtInd>
            <BkTxCd>
              <Domn><Cd>PMNT</Cd><Fmly><Cd>RCDT</Cd><SubFmlyCd>ESCT</SubFmlyCd></Fmly></Domn>
              <Prtry><Cd>NTRF+166</Cd><Issr>DK</Issr></Prtry>
            </BkTxCd>
            <RltdPties>
              <Dbtr><Pty><Nm>Beispiel AG</Nm></Pty></Dbtr>
              <DbtrAcct><Id><IBAN>DE00000000000000000002</IBAN></Id></DbtrAcct> <!-- erfundene IBAN; leakguard: allow -->
            </RltdPties>
            <RmtInf><Ustrd>Rechnung RE-2027-0001</Ustrd></RmtInf>
          </TxDtls>
        </NtryDtls>
      </Ntry>
      <Ntry>
        <NtryRef>2</NtryRef>
        <Amt Ccy="EUR">200.00</Amt>
        <CdtDbtInd>DBIT</CdtDbtInd>
        <Sts><Cd>BOOK</Cd></Sts>
        <BookgDt><Dt>2027-01-15</Dt></BookgDt>
        <ValDt><Dt>2027-01-15</Dt></ValDt>
        <AcctSvcrRef>BANKREF-0002</AcctSvcrRef>
        <BkTxCd>
          <Domn><Cd>PMNT</Cd><Fmly><Cd>RDDT</Cd><SubFmlyCd>ESDD</SubFmlyCd></Fmly></Domn>
          <Prtry><Cd>NDDT+105</Cd><Issr>DK</Issr></Prtry>
        </BkTxCd>
        <NtryDtls>
          <TxDtls>
            <Refs><EndToEndId>ABO-2027-01</EndToEndId><MndtId>MANDAT-0001</MndtId></Refs>
            <Amt Ccy="EUR">200.00</Amt>
            <CdtDbtInd>DBIT</CdtDbtInd>
            <BkTxCd>
              <Domn><Cd>PMNT</Cd><Fmly><Cd>RDDT</Cd><SubFmlyCd>ESDD</SubFmlyCd></Fmly></Domn>
              <Prtry><Cd>NDDT+105</Cd><Issr>DK</Issr></Prtry>
            </BkTxCd>
            <RltdPties>
              <Cdtr><Pty><Nm>Muster Software GmbH</Nm><Id><PrvtId><Othr><Id>ERFUNDENE-GLAEUBIGER-ID</Id></Othr></PrvtId></Id></Pty></Cdtr>
              <CdtrAcct><Id><IBAN>DE00000000000000000003</IBAN></Id></CdtrAcct> <!-- erfundene IBAN; leakguard: allow -->
            </RltdPties>
            <RmtInf><Strd><CdtrRefInf><Tp><CdOrPrtry><Cd>SCOR</Cd></CdOrPrtry></Tp><Ref>ABO-RECHNUNG-4711</Ref></CdtrRefInf></Strd></RmtInf>
          </TxDtls>
        </NtryDtls>
      </Ntry>
    </Stmt>
  </BkToCstmrStmt>
</Document>
```

Derselbe Auszug als MT940 nach den Belegungsregeln der Version 3.8 (Platzhalter in eckigen Klammern stehen für die erfundenen Konten):

```text
:20:MUSTER0010
:25:[BLZ]/[Kontonummer]
:28C:10/1
:60F:C270114EUR10000,00
:61:2701150115CR1000,00NTRFNONREF//BANKREF-0001
:86:166?00SEPA-UEBERWEISUNG?20EREF+RE-2027-0001
?21SVWZ+Rechnung RE-2027-0001?30MUSTDEFFXXX
?31[IBAN des Zahlers]?32Beispiel AG
:61:2701150115DR200,00NDDTNONREF//BANKREF-0002
:86:105?00SEPA-BASIS-LASTSCHRIFT?20EREF+ABO-2027-01
?21MREF+MANDAT-0001?22CRED+[Gläubiger-ID]
?23SVWZ+ABO-RECHNUNG-4711?30MUSTDEFFXXX
?31[IBAN des Empfängers]?32Muster Software GmbH
:62F:C270115EUR10800,00
-
```

Der MT940 trägt die strukturierte Referenz nur als Text im Verwendungszweck; die Unterscheidung zwischen `Ustrd` und `Strd` geht verloren.

## Quellen
- Die Deutsche Kreditwirtschaft, Anlage 3 der Schnittstellenspezifikation für die Datenfernübertragung zwischen Kunde und Kreditinstitut gemäß DFÜ-Abkommen, „Spezifikation der Datenformate“, Version 26.11 vom 09.04.2026, gültig ab 15. November 2026 (PDF, 949 Seiten; gelesen: Änderungsverfolgung, Inhaltsverzeichnis, Kapitel 7, Kapitel 9.2.1 und 9.2.2), Download über https://www.ebics.de/de/datenformate/gueltige-version (zeitlich befristeter Link), abgerufen am 23.11.2026
- Die Deutsche Kreditwirtschaft, Anhang 1 der Anlage 3, Mapping GVC auf ISO 20022 Bank Transaction Codes, Stand 09.04.2026 (Tabelle `Anhang1 zu Anlage 3 - Datenformatstandards-2026-04-09.xlsx`, Blatt „GVC ► ISO BTC“), Download über https://www.ebics.de/de/datenformate, abgerufen am 23.11.2026 und am 26.11.2026
- Die Deutsche Kreditwirtschaft, Format LifeCycle (Text und Tabelle „LifeCycle Elektronische Umsatzinformationen“ als Bild), https://www.ebics.de/de/datenformate/format-lifecycle, abgerufen am 23.11.2026
- Die Deutsche Kreditwirtschaft, Anlage 3, Version 3.8 vom 08.04.2024, gültig ab 17. November 2024 (Kapitel 8: MT940 und MT942), Archiv, https://www.ebics.de/de/datenformate/archiv, abgerufen am 23.11.2026
- Die Deutsche Kreditwirtschaft, Ergänzende Dokumente: ISO-Schemadateien camt.05x Version 2019 und „Beispiele und Implementierungshilfen camt Version 2019, Stand Juli 2025“ (Gesamtbeispiel camt.053), https://www.ebics.de/de/datenformate/ergaenzende-dokumente, abgerufen am 23.11.2026
- ISO 20022, Katalog der Message Definitions, Suche nach camt.053 (Einträge camt.052.001.14, camt.053.001.14, camt.054.001.14), https://www.iso20022.org/iso-20022-message-definitions?search=camt.053, abgerufen am 23.11.2026 (im Browser gelesen)
- ISO 20022, Schemadatei camt.053.001.08 (BankToCustomerStatementV08), https://www.iso20022.org/sites/default/files/documents/messages/camt/schemas/camt.053.001.08.xsd, abgerufen am 24.11.2026 (106.100 Bytes)
- Die Deutsche Kreditwirtschaft, Anlage 3, Version 3.8 vom 08.04.2024, Kapitel 8.1 und 8.2 (Seiten 642 bis 656), aus `Anlage3_Archiv_V3_8.zip` des Archivs, erneut abgerufen am 24.11.2026
- Erneut abgerufen am 26.11.2026: Anlage 3 Version 26.11 (PDF, 949 Seiten, Download über https://www.ebics.de/de/datenformate/gueltige-version), Archiv `Anlage3_Archiv_V3_8.zip` (Version 3.8, Kapitel 8), Anhang 1 (xlsx), Seite „Format LifeCycle“ und Schemadatei camt.053.001.08 von iso20022.org erneut abgerufen; Zitate maschinell gegen den Text abgeglichen, Beispiel gegen das Schema validiert
- BMF, GoBD, Schreiben vom 28.11.2019, zuletzt geändert am 14.07.2025, Rz. 76 und 131, Wiedergabe im AO-Handbuch 2026, Anhang 33, https://ao.bundesfinanzministerium.de/ao/2026/Anhaenge/BMF-Schreiben-und-gleichlautende-Laendererlasse/Anhang-33/inhalt.html, abgerufen am 23.11.2026
