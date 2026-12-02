---
type: Recherche
title: Lohnsteuer 2026, amtliche Testfälle aus der Programmierschnittstelle des BMF
description: Wie amtliche Vergleichswerte für die Lohnsteuer 2026 gewonnen werden, mit dem Wortlaut des Nutzungshinweises der externen Programmierschnittstelle des Lohnsteuerrechners (nur Programmtests, keine Abwicklung von Berechnungen, keine gewerbliche Nutzung ohne Einwilligung), Adresse, Parametern und Antwortformat, und mit 91 abgerufenen Fällen samt genauen Anfrageparametern und allen sechs Ausgangswerten (laufender Lohn in allen Steuerklassen, Kinderfreibeträge, Faktor, Freibetrag, Altersentlastungsbetrag, Tag, Woche, Jahr, sonstige Bezüge, Sachsen, Zusatzbeitragssätze, privat Versicherte, Versorgungsbezüge); öffnen, bevor ein Testwert der Lohnsteuer übernommen, nachgeprüft oder neu abgerufen wird.
tags: [lohn, lohnsteuer, programmablaufplan, testfaelle, bmf, schnittstelle, sonstige-bezuege, 2026]
status: stable
---

# Lohnsteuer 2026, amtliche Testfälle aus der Programmierschnittstelle des BMF

## Ergebnis
- Das BMF bietet zum Lohnsteuerrechner eine externe Programmierschnittstelle an. Sie rechnet den vollständigen PAP, auch sonstige Bezüge, und gibt die sechs Ausgangsparameter in Cent zurück.
- **Sie darf nur für Programmtests benutzt werden.** Berechnungen des Produkts dürfen nie über sie laufen; die gewerbliche Nutzung der Schnittstelle ist ohne Einwilligung des BMF untersagt. Adresse und Gültigkeitswert zeigt die Seite erst nach Bestätigung dieses Hinweises.
- Für diese Wissensbasis wurde der Hinweis am 24.11.2026 bestätigt und die Schnittstelle allein dazu benutzt, Vergleichswerte für Tests festzuhalten: 93 Abrufe (zwei Probeabrufe und 91 Fälle), ein Abruf je Fall, 2,5 Sekunden Pause zwischen den Abrufen.
- Eine unabhängige Umsetzung des amtlichen XML-Pseudocodes `Lohnsteuer2026.xml` (am 26.11.2026, ohne die Schnittstelle) trifft alle 91 Fälle in allen sechs Werten, auch die Versorgungsbezüge U1 und U2. Die Werte sind damit zweifach belegt: Antwort der Schnittstelle und Rechnung nach dem PAP.

Gilt für den Programmablaufplan (PAP) 2026. Dieses Dokument ist das Verzeichnis aller amtlich abgerufenen Lohnsteuerwerte der Wissensbasis; die Regeln zu den Fällen stehen in den Fachdokumenten, auf die die Abschnitte verweisen. Grunddokument: Lohnsteuer 2026, Berechnung nach dem Programmablaufplan.

## Rechtsgrundlagen

### Nutzungshinweis der Schnittstelle (Wortlaut)
Seite "Externe Programmierschnittstelle" des Lohn- und Einkommensteuerrechners, vor der Bestätigung:

- "Die externe Programmierschnittstelle kann zur automatisierten, maschinellen Prüfung eines Lohn- und Einkommensteuerrechners gegen den des BMF herangezogen werden."
- "Die externe Programmierschnittstelle wird ausschließlich für die Nutzung zu Programmtests bereitgestellt. Ohne die Einwilligung des Bundesministeriums der Finanzen sind die Nutzung zur Abwicklung von Berechnungen direkt über diese Schnittstelle sowie die gewerbliche Nutzung der Schnittstelle ausdrücklich untersagt."
- "Weder das Bundesministerium der Finanzen noch der Entwickler, noch der Betreiber übernimmt Dritten gegenüber Gewähr für Richtigkeit, Aktualität, Vollständigkeit und Verfügbarkeit der ausgeführten Programme."
- "Um die URL und das Beispiel anzuzeigen, bestätigen Sie bitte, dass Sie den vorstehenden Hinweis zur Reichweite der Nutzungserlaubnis sowie den damit verbundenen Haftungsausschluss zur Kenntnis genommen haben und damit einverstanden sind." Bestätigt wird mit der Schaltfläche "Ich stimme zu".

Was der Hinweis verlangt und was nicht:

| Punkt | Inhalt |
|---|---|
| Zweck | allein Programmtests, Abgleich von Rechenergebnissen, Qualitätssicherung |
| Verboten ohne Einwilligung des BMF | Abwicklung von Berechnungen über die Schnittstelle; gewerbliche Nutzung der Schnittstelle |
| Haftung | keine Gewähr für Richtigkeit, Aktualität, Vollständigkeit und Verfügbarkeit |
| Registrierung, Entgelt, persönliche Daten | nichts davon verlangt; die Bestätigung ist ein Klick ohne Angaben |
| Begrenzung der Abrufe | im Hinweis nicht genannt |
| Quellenangabe | nicht verlangt |

### Parameter und Ausgangswerte
- Eingangsparameter sind die des PAP 2026 mit ihren Namen aus dem XML-Pseudocode; Beträge in Cent, ZKF und KVZ als Dezimalzahl (Typ BigDecimal), F als Dezimalzahl mit drei Nachkommastellen (Typ double).
- Ausgangswerte vom Typ STANDARD: BK, BKS, LSTLZZ, SOLZLZZ, SOLZS, STS; vom Typ DBA: VFRB, VFRBS1, VFRBS2, WVFRB, WVFRBO, WVFRBM; alle in Cent.
- BK wird nur berechnet, wenn R größer als 0 ist (Baustein mit `R > 0`); alle Fälle außer W20 tragen deshalb R=1. Die Kirchensteuer ist BK (oder BKS) mal Satz des Landes.
- Die Standardwerte des XML-Pseudocodes sind nicht alle 0 (`af` 1, `LZZ` 1, `f` 1.0); die Fälle übergeben `af` und `f` deshalb immer ausdrücklich.

## Die Fälle
Abruf am 24.11.2026. Spalte "Anfrageparameter": die vollständige Abfragezeichenfolge ohne den Parameter `code`. Alle Werte in Cent, wie die Schnittstelle sie liefert. LSTLZZ, SOLZLZZ und BK gelten für den Lohnzahlungszeitraum (LZZ 1 Jahr, 2 Monat, 3 Woche, 4 Tag); STS, SOLZS und BKS für den sonstigen Bezug.

| Fall | Gegenstand | Anfrageparameter | LSTLZZ | SOLZLZZ | BK | STS | SOLZS | BKS |
|---|---|---|---:|---:|---:|---:|---:|---:|
| K1 | Kinderfreibeträge | `LZZ=2&RE4=400000&STKL=1&ZKF=0.5&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=0&PVS=0&PVA=0&PKPV=0&PKPVAGZ=0&LZZFREIB=0&LZZHINZU=0&af=0&f=1.0` | 53183 | 0 | 41033 | 0 | 0 | 0 |
| K2 | Kinderfreibeträge | `LZZ=2&RE4=400000&STKL=1&ZKF=1.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=0&PVS=0&PVA=0&PKPV=0&PKPVAGZ=0&LZZFREIB=0&LZZHINZU=0&af=0&f=1.0` | 53183 | 0 | 29566 | 0 | 0 | 0 |
| K3 | Kinderfreibeträge | `LZZ=2&RE4=500000&STKL=4&ZKF=2.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=0&PVS=0&PVA=1&PKPV=0&PKPVAGZ=0&LZZFREIB=0&LZZHINZU=0&af=0&f=1.0` | 79683 | 0 | 53308 | 0 | 0 | 0 |
| K4 | Kinderfreibeträge | `LZZ=2&RE4=600000&STKL=3&ZKF=3.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=0&PVS=0&PVA=2&PKPV=0&PKPVAGZ=0&LZZFREIB=0&LZZHINZU=0&af=0&f=1.0` | 63833 | 0 | 4216 | 0 | 0 | 0 |
| K5 | Kinderfreibeträge | `LZZ=2&RE4=1000000&STKL=1&ZKF=1.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=0&PVS=0&PVA=0&PKPV=0&PKPVAGZ=0&LZZFREIB=0&LZZHINZU=0&af=0&f=1.0` | 264741 | 7259 | 230591 | 0 | 0 | 0 |
| K6 | Kinderfreibeträge | `LZZ=2&RE4=800000&STKL=1&ZKF=1.5&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=0&PVS=0&PVA=1&PKPV=0&PKPVAGZ=0&LZZFREIB=0&LZZHINZU=0&af=0&f=1.0` | 183108 | 0 | 132350 | 0 | 0 | 0 |
| K7 | Kinderfreibeträge | `LZZ=2&RE4=250000&STKL=1&ZKF=3.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=0&PVS=0&PVA=2&PKPV=0&PKPVAGZ=0&LZZFREIB=0&LZZHINZU=0&af=0&f=1.0` | 19441 | 0 | 0 | 0 | 0 | 0 |
| Z1 | Steuerklasse II | `LZZ=2&RE4=300000&STKL=2&ZKF=1.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=0&PVS=0&PVA=0&PKPV=0&PKPVAGZ=0&LZZFREIB=0&LZZHINZU=0&af=0&f=1.0` | 20341 | 0 | 1683 | 0 | 0 | 0 |
| Z2 | Steuerklasse II | `LZZ=2&RE4=550000&STKL=2&ZKF=2.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=0&PVS=0&PVA=1&PKPV=0&PKPVAGZ=0&LZZFREIB=0&LZZHINZU=0&af=0&f=1.0` | 81350 | 0 | 31008 | 0 | 0 | 0 |
| D1 | Steuerklasse III | `LZZ=2&RE4=400000&STKL=3&ZKF=0.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=1&PVS=0&PVA=0&PKPV=0&PKPVAGZ=0&LZZFREIB=0&LZZHINZU=0&af=0&f=1.0` | 20183 | 0 | 20183 | 0 | 0 | 0 |
| D2 | Steuerklasse III | `LZZ=2&RE4=1600000&STKL=3&ZKF=0.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=1&PVS=0&PVA=0&PKPV=0&PKPVAGZ=0&LZZFREIB=0&LZZHINZU=0&af=0&f=1.0` | 422466 | 9912 | 422466 | 0 | 0 | 0 |
| V1 | Steuerklasse V | `LZZ=2&RE4=120000&STKL=5&ZKF=0.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=1&PVS=0&PVA=0&PKPV=0&PKPVAGZ=0&LZZFREIB=0&LZZHINZU=0&af=0&f=1.0` | 11716 | 0 | 11716 | 0 | 0 | 0 |
| V2 | Steuerklasse V | `LZZ=2&RE4=250000&STKL=5&ZKF=0.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=1&PVS=0&PVA=0&PKPV=0&PKPVAGZ=0&LZZFREIB=0&LZZHINZU=0&af=0&f=1.0` | 46566 | 0 | 46566 | 0 | 0 | 0 |
| V3 | Steuerklasse V | `LZZ=2&RE4=500000&STKL=5&ZKF=0.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=1&PVS=0&PVA=0&PKPV=0&PKPVAGZ=0&LZZFREIB=0&LZZHINZU=0&af=0&f=1.0` | 128033 | 0 | 128033 | 0 | 0 | 0 |
| S1 | Steuerklasse VI | `LZZ=2&RE4=100000&STKL=6&ZKF=0.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=1&PVS=0&PVA=0&PKPV=0&PKPVAGZ=0&LZZFREIB=0&LZZHINZU=0&af=0&f=1.0` | 11175 | 0 | 11175 | 0 | 0 | 0 |
| S2 | Steuerklasse VI | `LZZ=2&RE4=300000&STKL=6&ZKF=0.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=1&PVS=0&PVA=0&PKPV=0&PKPVAGZ=0&LZZFREIB=0&LZZHINZU=0&af=0&f=1.0` | 66500 | 0 | 66500 | 0 | 0 | 0 |
| F1 | Faktorverfahren | `LZZ=2&RE4=500000&STKL=4&ZKF=0.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=1&PVS=0&PVA=0&PKPV=0&PKPVAGZ=0&LZZFREIB=0&LZZHINZU=0&af=1&f=0.900` | 70416 | 0 | 70416 | 0 | 0 | 0 |
| F2 | Faktorverfahren | `LZZ=2&RE4=400000&STKL=4&ZKF=1.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=0&PVS=0&PVA=0&PKPV=0&PKPVAGZ=0&LZZFREIB=0&LZZHINZU=0&af=1&f=0.755` | 40150 | 0 | 30975 | 0 | 0 | 0 |
| B1 | Freibetrag, Hinzurechnungsbetrag | `LZZ=2&RE4=500000&STKL=1&ZKF=0.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=1&PVS=0&PVA=0&PKPV=0&PKPVAGZ=0&LZZFREIB=50000&LZZHINZU=0&af=0&f=1.0` | 61783 | 0 | 61783 | 0 | 0 | 0 |
| B2 | Freibetrag, Hinzurechnungsbetrag | `LZZ=2&RE4=500000&STKL=1&ZKF=0.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=1&PVS=0&PVA=0&PKPV=0&PKPVAGZ=0&LZZFREIB=0&LZZHINZU=30000&af=0&f=1.0` | 88616 | 0 | 88616 | 0 | 0 | 0 |
| B3 | Freibetrag, Hinzurechnungsbetrag | `LZZ=2&RE4=150000&STKL=6&ZKF=0.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=1&PVS=0&PVA=0&PKPV=0&PKPVAGZ=0&LZZFREIB=40000&LZZHINZU=0&af=0&f=1.0` | 11166 | 0 | 11166 | 0 | 0 | 0 |
| B4 | Freibetrag, Hinzurechnungsbetrag | `LZZ=2&RE4=100000&STKL=1&ZKF=0.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=1&PVS=0&PVA=0&PKPV=0&PKPVAGZ=0&LZZFREIB=0&LZZHINZU=60000&af=0&f=1.0` | 4200 | 0 | 4200 | 0 | 0 | 0 |
| A1 | Altersentlastungsbetrag | `LZZ=2&RE4=300000&STKL=1&ZKF=0.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=1&PVS=0&PVA=0&PKPV=0&PKPVAGZ=0&LZZFREIB=0&LZZHINZU=0&af=0&f=1.0&ALTER1=1&AJAHR=2023` | 27800 | 0 | 27800 | 0 | 0 | 0 |
| A2 | Altersentlastungsbetrag | `LZZ=2&RE4=150000&STKL=1&ZKF=0.0&R=1&KRV=1&ALV=1&PKV=0&KVZ=2.90&PVZ=0&PVS=0&PVA=0&PKPV=0&PKPVAGZ=0&LZZFREIB=0&LZZHINZU=0&af=0&f=1.0&ALTER1=1&AJAHR=2015` | 1783 | 0 | 1783 | 0 | 0 | 0 |
| A3 | Altersentlastungsbetrag | `LZZ=2&RE4=80000&STKL=6&ZKF=0.0&R=1&KRV=1&ALV=1&PKV=0&KVZ=2.90&PVZ=0&PVS=0&PVA=0&PKPV=0&PKPVAGZ=0&LZZFREIB=0&LZZHINZU=0&af=0&f=1.0&ALTER1=1&AJAHR=2020` | 9158 | 0 | 9158 | 0 | 0 | 0 |
| P1 | freiwillig oder privat versichert | `LZZ=2&RE4=700000&STKL=1&ZKF=0.0&R=1&KRV=0&ALV=0&PKV=1&KVZ=0.00&PVZ=0&PVS=0&PVA=0&PKPV=70000&PKPVAGZ=35000&LZZFREIB=0&LZZHINZU=0&af=0&f=1.0` | 154725 | 0 | 154725 | 0 | 0 | 0 |
| P2 | freiwillig oder privat versichert | `LZZ=2&RE4=700000&STKL=1&ZKF=0.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=1&PVS=0&PVA=0&PKPV=0&PKPVAGZ=0&LZZFREIB=0&LZZHINZU=0&af=0&f=1.0` | 143033 | 0 | 143033 | 0 | 0 | 0 |
| P3 | freiwillig oder privat versichert | `LZZ=2&RE4=700000&STKL=1&ZKF=0.0&R=1&KRV=0&ALV=0&PKV=1&KVZ=0.00&PVZ=0&PVS=0&PVA=0&PKPV=70000&PKPVAGZ=0&LZZFREIB=0&LZZHINZU=0&af=0&f=1.0` | 140191 | 0 | 140191 | 0 | 0 | 0 |
| P4 | freiwillig oder privat versichert | `LZZ=2&RE4=900000&STKL=1&ZKF=0.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=1&PVS=0&PVA=0&PKPV=0&PKPVAGZ=0&LZZFREIB=0&LZZHINZU=0&af=0&f=1.0` | 221275 | 6151 | 221275 | 0 | 0 | 0 |
| T1 | Lohnzahlungszeitraum Tag | `LZZ=4&RE4=16666&STKL=1&ZKF=0.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=1&PVS=0&PVA=0&PKPV=0&PKPVAGZ=0&LZZFREIB=0&LZZHINZU=0&af=0&f=1.0` | 2607 | 0 | 2607 | 0 | 0 | 0 |
| T2 | Lohnzahlungszeitraum Tag | `LZZ=4&RE4=16667&STKL=1&ZKF=0.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=1&PVS=0&PVA=0&PKPV=0&PKPVAGZ=0&LZZFREIB=0&LZZHINZU=0&af=0&f=1.0` | 2608 | 0 | 2608 | 0 | 0 | 0 |
| T3 | Lohnzahlungszeitraum Tag | `LZZ=4&RE4=10000&STKL=5&ZKF=0.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=1&PVS=0&PVA=0&PKPV=0&PKPVAGZ=0&LZZFREIB=0&LZZHINZU=0&af=0&f=1.0` | 2085 | 0 | 2085 | 0 | 0 | 0 |
| T4 | Lohnzahlungszeitraum Tag | `LZZ=4&RE4=16666&STKL=1&ZKF=1.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=0&PVS=0&PVA=0&PKPV=0&PKPVAGZ=0&LZZFREIB=0&LZZHINZU=0&af=0&f=1.0` | 2641 | 0 | 1763 | 0 | 0 | 0 |
| J1 | Lohnzahlungszeitraum Jahr | `LZZ=1&RE4=6000000&STKL=1&ZKF=0.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=1&PVS=0&PVA=0&PKPV=0&PKPVAGZ=0&LZZFREIB=0&LZZHINZU=0&af=0&f=1.0` | 938900 | 0 | 938900 | 0 | 0 | 0 |
| J2 | Lohnzahlungszeitraum Jahr | `LZZ=1&RE4=6500000&STKL=1&ZKF=0.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=1&PVS=0&PVA=0&PKPV=0&PKPVAGZ=0&LZZFREIB=0&LZZHINZU=0&af=0&f=1.0` | 1077200 | 0 | 1077200 | 0 | 0 | 0 |
| J3 | Lohnzahlungszeitraum Jahr | `LZZ=1&RE4=4800000&STKL=1&ZKF=1.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=0&PVS=0&PVA=0&PKPV=0&PKPVAGZ=0&LZZFREIB=0&LZZHINZU=0&af=0&f=1.0` | 638200 | 0 | 354800 | 0 | 0 | 0 |
| J4 | Lohnzahlungszeitraum Jahr | `LZZ=1&RE4=5100000&STKL=1&ZKF=1.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=0&PVS=0&PVA=0&PKPV=0&PKPVAGZ=0&LZZFREIB=0&LZZHINZU=0&af=0&f=1.0` | 713400 | 0 | 421900 | 0 | 0 | 0 |
| J5 | Lohnzahlungszeitraum Jahr | `LZZ=1&RE4=7200000&STKL=3&ZKF=0.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=1&PVS=0&PVA=0&PKPV=0&PKPVAGZ=0&LZZFREIB=0&LZZHINZU=0&af=0&f=1.0` | 744800 | 0 | 744800 | 0 | 0 | 0 |
| J6 | Lohnzahlungszeitraum Jahr | `LZZ=1&RE4=8200000&STKL=3&ZKF=0.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=1&PVS=0&PVA=0&PKPV=0&PKPVAGZ=0&LZZFREIB=0&LZZHINZU=0&af=0&f=1.0` | 1002200 | 0 | 1002200 | 0 | 0 | 0 |
| J7 | Lohnzahlungszeitraum Jahr | `LZZ=1&RE4=12000000&STKL=1&ZKF=0.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=1&PVS=0&PVA=0&PKPV=0&PKPVAGZ=0&LZZFREIB=0&LZZHINZU=0&af=0&f=1.0` | 3159300 | 133791 | 3159300 | 0 | 0 | 0 |
| J8 | Lohnzahlungszeitraum Jahr | `LZZ=1&RE4=14000000&STKL=1&ZKF=0.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=1&PVS=0&PVA=0&PKPV=0&PKPVAGZ=0&LZZFREIB=0&LZZHINZU=0&af=0&f=1.0` | 3999300 | 219961 | 3999300 | 0 | 0 | 0 |
| J9 | Lohnzahlungszeitraum Jahr | `LZZ=1&RE4=8400000&STKL=1&ZKF=0.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=1&PVS=0&PVA=0&PKPV=0&PKPVAGZ=0&LZZFREIB=0&LZZHINZU=0&af=0&f=1.0` | 1716400 | 0 | 1716400 | 0 | 0 | 0 |
| J10 | Lohnzahlungszeitraum Jahr | `LZZ=1&RE4=9400000&STKL=1&ZKF=0.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=1&PVS=0&PVA=0&PKPV=0&PKPVAGZ=0&LZZFREIB=0&LZZHINZU=0&af=0&f=1.0` | 2096200 | 7282 | 2096200 | 0 | 0 | 0 |
| J11 | Lohnzahlungszeitraum Jahr | `LZZ=1&RE4=1200000&STKL=6&ZKF=0.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=1&PVS=0&PVA=0&PKPV=0&PKPVAGZ=0&LZZFREIB=0&LZZHINZU=0&af=0&f=1.0` | 134100 | 0 | 134100 | 0 | 0 | 0 |
| J12 | Lohnzahlungszeitraum Jahr | `LZZ=1&RE4=1300000&STKL=6&ZKF=0.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=1&PVS=0&PVA=0&PKPV=0&PKPVAGZ=0&LZZFREIB=0&LZZHINZU=0&af=0&f=1.0` | 145300 | 0 | 145300 | 0 | 0 | 0 |
| J13 | Lohnzahlungszeitraum Jahr | `LZZ=1&RE4=2750000&STKL=1&ZKF=0.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=1&PVS=0&PVA=0&PKPV=0&PKPVAGZ=0&LZZFREIB=0&LZZHINZU=0&af=0&f=1.0` | 174200 | 0 | 174200 | 0 | 0 | 0 |
| J14 | Lohnzahlungszeitraum Jahr | `LZZ=1&RE4=3250000&STKL=1&ZKF=0.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=1&PVS=0&PVA=0&PKPV=0&PKPVAGZ=0&LZZFREIB=0&LZZHINZU=0&af=0&f=1.0` | 276700 | 0 | 276700 | 0 | 0 | 0 |
| W1 | sonstiger Bezug | `LZZ=2&STKL=1&ZKF=0.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=1&PVS=0&PVA=0&af=0&f=1.0&RE4=500000&JRE4=6000000&SONSTB=500000` | 78241 | 0 | 78241 | 138300 | 0 | 138300 |
| W2 | sonstiger Bezug | `LZZ=2&STKL=1&ZKF=1.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=0&PVS=0&PVA=0&af=0&f=1.0&RE4=400000&JRE4=4800000&SONSTB=300000` | 53183 | 0 | 29566 | 75200 | 0 | 75200 |
| W3 | sonstiger Bezug | `LZZ=2&STKL=3&ZKF=0.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=1&PVS=0&PVA=0&af=0&f=1.0&RE4=600000&JRE4=7200000&SONSTB=1000000` | 62066 | 0 | 62066 | 257400 | 0 | 257400 |
| W4 | sonstiger Bezug | `LZZ=2&STKL=1&ZKF=0.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=1&PVS=0&PVA=0&af=0&f=1.0&RE4=1000000&JRE4=12000000&SONSTB=2000000` | 263275 | 11149 | 263275 | 840000 | 46200 | 840000 |
| W5 | sonstiger Bezug | `LZZ=2&STKL=1&ZKF=0.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=1&PVS=0&PVA=0&af=0&f=1.0&RE4=700000&JRE4=8400000&SONSTB=1000000` | 143033 | 0 | 143033 | 379800 | 20889 | 379800 |
| W6 | sonstiger Bezug | `LZZ=2&STKL=6&ZKF=0.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=1&PVS=0&PVA=0&af=0&f=1.0&RE4=100000&JRE4=1200000&SONSTB=100000` | 11175 | 0 | 11175 | 11200 | 0 | 11200 |
| W7 | sonstiger Bezug | `LZZ=2&STKL=1&ZKF=0.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=1&PVS=0&PVA=0&af=0&f=1.0&RE4=250000&JRE4=2750000&SONSTB=500000` | 18733 | 0 | 18733 | 102500 | 0 | 102500 |
| W8 | sonstiger Bezug | `LZZ=2&STKL=1&ZKF=0.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=1&PVS=0&PVA=0&af=0&f=1.0&RE4=500000&JRE4=6000000&SONSTB=500000&LZZFREIB=50000&JFREIB=600000` | 61783 | 0 | 61783 | 130000 | 0 | 130000 |
| W9 | sonstiger Bezug | `LZZ=2&STKL=1&ZKF=0.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=1&PVS=0&PVA=0&af=0&f=1.0&RE4=500000&JRE4=6000000&SONSTB=500000&LZZHINZU=30000&JHINZU=360000` | 88616 | 0 | 88616 | 143200 | 0 | 143200 |
| W10 | sonstiger Bezug | `LZZ=2&STKL=5&ZKF=0.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=1&PVS=0&PVA=0&af=0&f=1.0&RE4=250000&JRE4=3000000&SONSTB=250000` | 46566 | 0 | 46566 | 83800 | 0 | 83800 |
| W11 | sonstiger Bezug | `LZZ=2&STKL=3&ZKF=2.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=0&PVS=0&PVA=1&af=0&f=1.0&RE4=1500000&JRE4=18000000&SONSTB=3000000` | 382550 | 0 | 314250 | 1260000 | 69300 | 1260000 |
| W12 | sonstiger Bezug | `LZZ=2&STKL=4&ZKF=1.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=0&PVS=0&PVA=0&af=1&f=0.755&RE4=400000&JRE4=4800000&SONSTB=300000` | 40150 | 0 | 30975 | 56700 | 0 | 56700 |
| W13 | sonstiger Bezug | `LZZ=2&STKL=1&ZKF=1.5&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=0&PVS=0&PVA=1&af=0&f=1.0&RE4=800000&JRE4=9600000&SONSTB=500000` | 183108 | 0 | 132350 | 190500 | 0 | 190500 |
| W14 | sonstiger Bezug | `LZZ=2&STKL=1&ZKF=0.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=1&PVS=0&PVA=0&af=0&f=1.0&RE4=800000&JRE4=9600000&SONSTB=500000` | 181033 | 1362 | 181033 | 190500 | 10477 | 190500 |
| W15 | sonstiger Bezug | `LZZ=2&STKL=1&ZKF=0.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=1&PVS=0&PVA=0&af=0&f=1.0&RE4=300000&JRE4=3600000&SONSTB=300000&ALTER1=1&AJAHR=2023` | 27800 | 0 | 27800 | 65900 | 0 | 65900 |
| W16 | sonstiger Bezug | `LZZ=2&STKL=1&ZKF=0.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=1&PVS=0&PVA=0&af=0&f=1.0&RE4=25000&JRE4=300000&SONSTB=200000&ALTER1=1&AJAHR=2023` | 0 | 0 | 0 | 0 | 0 | 0 |
| W17 | sonstiger Bezug | `LZZ=2&STKL=1&ZKF=0.0&R=1&KRV=0&ALV=0&PKV=1&KVZ=0.00&PVZ=0&PVS=0&PVA=0&af=0&f=1.0&RE4=700000&JRE4=8400000&SONSTB=1000000&PKPV=70000&PKPVAGZ=35000` | 154725 | 0 | 154725 | 381000 | 20955 | 381000 |
| W18 | sonstiger Bezug | `LZZ=2&STKL=1&ZKF=0.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=1&PVS=0&PVA=0&af=0&f=1.0&RE4=500000&JRE4=6500000&SONSTB=300000` | 78241 | 0 | 78241 | 85700 | 0 | 85700 |
| W19 | sonstiger Bezug | `LZZ=2&STKL=3&ZKF=0.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=1&PVS=0&PVA=0&af=0&f=1.0&RE4=1600000&JRE4=19200000&SONSTB=2000000` | 422466 | 9912 | 422466 | 840000 | 46200 | 840000 |
| W20 | sonstiger Bezug | `LZZ=2&STKL=1&ZKF=0.0&R=0&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=1&PVS=0&PVA=0&af=0&f=1.0&RE4=500000&JRE4=6000000&SONSTB=500000` | 78241 | 0 | 0 | 138300 | 0 | 0 |
| X1 | Lohnzahlungszeitraum Woche oder Tag | `LZZ=3&STKL=1&ZKF=0.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=1&PVS=0&PVA=0&af=0&f=1.0&RE4=116666` | 18254 | 0 | 18254 | 0 | 0 | 0 |
| X2 | Lohnzahlungszeitraum Woche oder Tag | `LZZ=3&STKL=1&ZKF=0.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=1&PVS=0&PVA=0&af=0&f=1.0&RE4=116667` | 18254 | 0 | 18254 | 0 | 0 | 0 |
| X3 | Lohnzahlungszeitraum Woche oder Tag | `LZZ=3&STKL=5&ZKF=0.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=1&PVS=0&PVA=0&af=0&f=1.0&RE4=50000` | 8069 | 0 | 8069 | 0 | 0 | 0 |
| X4 | Lohnzahlungszeitraum Woche oder Tag | `LZZ=3&STKL=1&ZKF=1.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=0&PVS=0&PVA=0&af=0&f=1.0&RE4=116667` | 18493 | 0 | 12349 | 0 | 0 | 0 |
| X5 | Lohnzahlungszeitraum Woche oder Tag | `LZZ=4&STKL=1&ZKF=0.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=1&PVS=0&PVA=0&af=0&f=1.0&RE4=16666&LZZFREIB=1666` | 2059 | 0 | 2059 | 0 | 0 | 0 |
| X6 | Lohnzahlungszeitraum Woche oder Tag | `LZZ=4&STKL=1&ZKF=0.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=1&PVS=0&PVA=0&af=0&f=1.0&RE4=16666&LZZFREIB=1667` | 2058 | 0 | 2058 | 0 | 0 | 0 |
| X7 | Lohnzahlungszeitraum Woche oder Tag | `LZZ=4&STKL=1&ZKF=0.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=1&PVS=0&PVA=0&af=0&f=1.0&RE4=40000` | 11575 | 636 | 11575 | 0 | 0 | 0 |
| X8 | Lohnzahlungszeitraum Woche oder Tag | `LZZ=3&STKL=1&ZKF=0.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=1&PVS=0&PVA=0&af=0&f=1.0&RE4=280000` | 81030 | 4456 | 81030 | 0 | 0 | 0 |
| Y1 | Sachsen, Zusatzbeitragssatz, Abschläge | `LZZ=2&STKL=1&ZKF=0.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=1&PVS=1&PVA=0&af=0&f=1.0&RE4=500000` | 77391 | 0 | 77391 | 0 | 0 | 0 |
| Y2 | Sachsen, Zusatzbeitragssatz, Abschläge | `LZZ=2&STKL=1&ZKF=0.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=0&PVS=1&PVA=0&af=0&f=1.0&RE4=500000` | 78408 | 0 | 78408 | 0 | 0 | 0 |
| Y3 | Sachsen, Zusatzbeitragssatz, Abschläge | `LZZ=2&STKL=1&ZKF=1.5&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=0&PVS=1&PVA=2&af=0&f=1.0&RE4=500000` | 79258 | 0 | 40791 | 0 | 0 | 0 |
| Y4 | Sachsen, Zusatzbeitragssatz, Abschläge | `LZZ=2&STKL=1&ZKF=0.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=2.90&PVZ=0&PVS=0&PVA=4&af=0&f=1.0&RE4=500000` | 80966 | 0 | 80966 | 0 | 0 | 0 |
| Y5 | Sachsen, Zusatzbeitragssatz, Abschläge | `LZZ=2&STKL=1&ZKF=0.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=1.70&PVZ=1&PVS=0&PVA=0&af=0&f=1.0&RE4=500000` | 79258 | 0 | 79258 | 0 | 0 | 0 |
| Y6 | Sachsen, Zusatzbeitragssatz, Abschläge | `LZZ=2&STKL=1&ZKF=0.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=3.50&PVZ=1&PVS=0&PVA=0&af=0&f=1.0&RE4=500000` | 77733 | 0 | 77733 | 0 | 0 | 0 |
| Y7 | Sachsen, Zusatzbeitragssatz, Abschläge | `LZZ=2&STKL=1&ZKF=0.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=4.40&PVZ=1&PVS=0&PVA=0&af=0&f=1.0&RE4=500000` | 76966 | 0 | 76966 | 0 | 0 | 0 |
| Y8 | Sachsen, Zusatzbeitragssatz, Abschläge | `LZZ=2&STKL=1&ZKF=0.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=0.00&PVZ=1&PVS=0&PVA=0&af=0&f=1.0&RE4=500000` | 80708 | 0 | 80708 | 0 | 0 | 0 |
| Y9 | Sachsen, Zusatzbeitragssatz, Abschläge | `LZZ=2&STKL=1&ZKF=0.0&R=1&KRV=0&ALV=0&PKV=0&KVZ=3.50&PVZ=1&PVS=1&PVA=0&af=0&f=1.0&RE4=700000` | 141125 | 0 | 141125 | 0 | 0 | 0 |
| Q1 | privat versichert | `LZZ=2&STKL=1&ZKF=0.0&R=1&KRV=0&ALV=0&PKV=1&KVZ=0.00&PVZ=0&PVS=0&PVA=0&af=0&f=1.0&RE4=700000&PKPV=30000&PKPVAGZ=40000` | 165600 | 0 | 165600 | 0 | 0 | 0 |
| Q2 | privat versichert | `LZZ=2&STKL=6&ZKF=0.0&R=1&KRV=0&ALV=0&PKV=1&KVZ=0.00&PVZ=0&PVS=0&PVA=0&af=0&f=1.0&RE4=300000&PKPV=70000&PKPVAGZ=0` | 79216 | 0 | 79216 | 0 | 0 | 0 |
| Q3 | privat versichert | `LZZ=2&STKL=1&ZKF=0.0&R=1&KRV=1&ALV=1&PKV=1&KVZ=0.00&PVZ=0&PVS=0&PVA=0&af=0&f=1.0&RE4=600000&PKPV=60000&PKPVAGZ=30000` | 142275 | 0 | 142275 | 0 | 0 | 0 |
| Q4 | privat versichert | `LZZ=2&STKL=1&ZKF=0.0&R=1&KRV=0&ALV=0&PKV=1&KVZ=0.00&PVZ=0&PVS=0&PVA=0&af=0&f=1.0&RE4=700000&PKPV=0&PKPVAGZ=0` | 165600 | 0 | 165600 | 0 | 0 | 0 |
| Q5 | privat versichert | `LZZ=2&STKL=3&ZKF=2.0&R=1&KRV=0&ALV=0&PKV=1&KVZ=0.00&PVZ=0&PVS=0&PVA=0&af=0&f=1.0&RE4=700000&PKPV=90000&PKPVAGZ=45000` | 93300 | 0 | 47533 | 0 | 0 | 0 |
| U1 | Versorgungsbezüge | `LZZ=2&STKL=1&ZKF=0.0&R=1&KRV=1&ALV=1&PKV=0&KVZ=2.90&PVZ=1&PVS=0&PVA=0&af=0&f=1.0&RE4=200000&VBEZ=200000&VBEZM=200000&VJAHR=2020&ZMVB=12` | 12466 | 0 | 12466 | 0 | 0 | 0 |
| U2 | Versorgungsbezüge | `LZZ=2&STKL=1&ZKF=0.0&R=1&KRV=1&ALV=1&PKV=0&KVZ=2.90&PVZ=1&PVS=0&PVA=0&af=0&f=1.0&RE4=200000&VBEZ=200000&VBEZM=200000&VJAHR=2026&ZMVB=12` | 13108 | 0 | 13108 | 0 | 0 | 0 |

Zuordnung zu den Fachdokumenten:

| Fälle | Dokument |
|---|---|
| K, Z, D, V, S, F, B, A, Y | Steuerklassen, Kinderfreibeträge, Faktor, Freibetrag und Altersentlastungsbetrag |
| T, X | Teilmonat bei Eintritt oder Austritt |
| J, W | Sonstige Bezüge und Einmalzahlungen |
| P, Q | Freiwillig und privat krankenversicherte Arbeitnehmer |
| U | Versorgungsbezüge, in keinem Fachdokument ausgearbeitet |

AJAHR ist nach dem XML-Pseudocode das auf die Vollendung des 64. Lebensjahres folgende Kalenderjahr, also Geburtsjahr + 65.

Was die neuen Fälle zeigen:

- **W8, W9** (Jahresfreibetrag 6.000, Jahreshinzurechnungsbetrag 3.600): STS 1.300,00 und 1.432,00 statt 1.383,00 ohne beides (W1). JFREIB und JHINZU gehen in beide Jahresrechnungen ein.
- **W10** Steuerklasse V, **W3, W19** Steuerklasse III (W19 mit Solidaritätszuschlag: 8.400,00 mal 5,5 Prozent = 462,00).
- **W11** Steuerklasse III mit Kinderfreibeträgen über der Freigrenze: SOLZS 693,00 = 5,5 Prozent von 12.600,00; BKS ungemindert 12.600,00.
- **W12** Faktor 0,755: STS 567,00 (752 mal 0,755 = 567,76, auf volle Euro abgerundet).
- **W13 gegen W14:** derselbe Lohn und Bezug; mit Kinderfreibeträgen 1,5 bleibt die Jahreslohnsteuer nach Abzug der Freibeträge unter der Freigrenze, SOLZS 0; ohne Kinder 104,77.
- **W15, W16** Altersentlastungsbetrag beim sonstigen Bezug; in W16 bleibt alles null.
- **W17** privat versichert mit Zuschuss; **W18** zweiter sonstiger Bezug im Jahr (JRE4 enthält den ersten); **W20** ohne Kirchensteuermerkmal (BK und BKS 0).
- **X1 gegen X2:** ein Cent Wochenlohn ändert die Wochenlohnsteuer nicht; **T1 gegen T2:** ein Cent Tageslohn ändert die Tageslohnsteuer um einen Cent. **X5, X6:** Tagesfreibetrag als LZZFREIB. **X7, X8:** Solidaritätszuschlag bei Tag und Woche.
- **Y1 bis Y3** Sachsen (PVS = 1): 773,91 mit Zuschlag gegen 782,41 außerhalb Sachsens (Fall B in Lohnsteuer 2026); **Y4** vier Abschläge; **Y5 bis Y8** Zusatzbeitragssatz 1,70, 3,50, 4,40 und 0,00 Prozent; **Y9** Sachsen über der Beitragsbemessungsgrenze.
- **Q1** Zuschuss höher als der Beitrag: Teilbetrag 0, wie **Q4** ohne Beiträge. **Q2** Steuerklasse VI: private Beiträge bleiben ohne Wirkung. **Q3** ohne Renten- und Arbeitslosenversicherung mit Zuschuss. **Q5** Steuerklasse III mit Kinderfreibeträgen.
- **U1, U2** Versorgungsbezug von 2.000,00 Euro im Monat mit Versorgungsbeginn 2020 und 2026.

## Quellen
- BMF, Lohn- und Einkommensteuerrechner, Externe Programmierschnittstelle (Nutzungshinweis vor und Beschreibung nach der Bestätigung), https://www.bmf-steuerrechner.de/interface/einganginterface.xhtml, abgerufen am 24.11.2026; Hinweis vor der Bestätigung erneut am 26.11.2026
- BMF, Lohn- und Einkommensteuerrechner, externe Programmierschnittstelle 2026 (91 Fälle und zwei Probeabrufe, Antworten als XML), https://www.bmf-steuerrechner.de/interface/2026Version1.xhtml, abgerufen am 24.11.2026
- BMF, Lohn- und Einkommensteuerrechner, Berechnung der Lohnsteuer 2026, Eingabemaske (47 Fälle, je zwei Abfragen), https://www.bmf-steuerrechner.de/bl/bl2026/eingabeformbl2026.xhtml, abgerufen am 24.11.2026
- BMF, Lohn- und Einkommensteuerrechner, XML-Pseudocode Lohnsteuer2026.xml (Kommentar „Stand: 2025-10-23 12:40“), https://www.bmf-steuerrechner.de/javax.faces.resource/daten/xmls/Lohnsteuer2026.xml.xhtml, abgerufen am 24.11.2026 und am 26.11.2026
- BMF, Programmablaufplan Lohnsteuer 2026, Anlage 1, Abschnitt 3 (Parameter), https://www.bundesfinanzministerium.de/Content/DE/Downloads/Steuern/Steuerarten/Lohnsteuer/Programmablaufplan/2025-11-12-PAP-2026-anlage-1.pdf?__blob=publicationFile&v=2, abgerufen am 24.11.2026
