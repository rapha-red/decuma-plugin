---
type: Playbook
title: E-Bilanz an das Finanzamt übermitteln
description: § 5b EStG, Taxonomieversion, Kontennachweispflicht und die verfügbaren Übermittlungswege mit Preisen (kein Upload über Mein ELSTER, nur Software mit ERiC).
tags: [playbook, e-bilanz, xbrl, elster, jaehrlich]
status: stable
---

# E-Bilanz an das Finanzamt übermitteln

## Ergebnis
- Die E-Bilanz geht nach § 5b EStG an das Finanzamt, die Offenlegung nach § 325 HGB an das Unternehmensregister: zwei Pflichten, zwei Adressaten, zwei Formate, zwei Fristen.
- Für Wirtschaftsjahre, die nach dem 31.12.2024 beginnen, ist der Inhalt von Bilanz und GuV einschließlich der unverdichteten Kontennachweise mit Kontensalden zu übermitteln (§ 5b Abs. 1 EStG).
- Taxonomie 6.9 ist Pflicht für Wirtschaftsjahre, die nach dem 31.12.2025 beginnen, 6.10 für solche nach dem 31.12.2026.
- Auch die Eröffnungsbilanz ist als E-Bilanz zu übermitteln (§ 5b Abs. 1 Satz 4 EStG).
- Ein Upload über Mein ELSTER ist nach der FAQ E-Bilanz nicht möglich; die E-Bilanz geht nur über Software mit ERiC an das Finanzamt.

## Abgrenzung
**Nicht verwechseln mit der [Offenlegung](offenlegung-unternehmensregister.md).** Zwei verschiedene Pflichten, zwei Adressaten, zwei Formate, zwei Fristen. Die Kerntaxonomie der E-Bilanz gehört zur HGB-Taxonomie, die der „Technische Leitfaden zur HGB Taxonomie 6.9 - insbesondere zur E-Bilanz -“ beschreibt.

| | E-Bilanz | Offenlegung |
|---|---|---|
| Adressat | Finanzamt | Unternehmensregister |
| Rechtsgrundlage | § 5b EStG | § 325 HGB |
| Inhalt | Bilanz und GuV mit Kontennachweisen, steuerlich angepasst | festgestellter Jahresabschluss (§ 325 Abs. 1); kleine Kapitalgesellschaft nur Bilanz und Anhang, Kleinstkapitalgesellschaft nur Bilanz (§ 326 HGB) |
| Taxonomie | Kerntaxonomie (esteuer.de) | siehe [Offenlegung](offenlegung-unternehmensregister.md) |
| Frist | keine eigene in § 5b EStG; siehe unten | ein Jahr nach dem Abschlussstichtag (§ 325 Abs. 1a HGB) |

Zur Frist der E-Bilanz: Belegt ist, dass § 5b EStG keine Frist nennt, dass § 60 Abs. 1 EStDV Bilanz und GuV als Unterlagen zur Steuererklärung behandelt und dass sich nach der FAQ E-Bilanz (Version 2026-01) „hinsichtlich der Pflichten zur Abgabe und der einzuhaltenden Abgabefristen“ durch die E-Bilanz nichts geändert hat; E-Bilanz und Erklärung werden „technisch unabhängig voneinander“ übermittelt (FAQ, S. 20).

## Taxonomieversionen
| Version | BMF-Schreiben | Pflicht für Wirtschaftsjahre beginnend nach |
|---|---|---|
| 6.8 | 27.05.2024 | 31.12.2024 |
| 6.9 | 10.06.2025 | 31.12.2025, also WJ 2026 |
| 6.10 | 08.06.2026 | 31.12.2026, also WJ 2027 |

Jeweils gilt: die Verwendung der neueren Version für das Vorjahr wird nicht beanstandet. Echtfall-Übermittlung mit 6.9 ist seit dem ERiC-Release Mai 2026 möglich (ERiC-Version 44, Plug-in `checkBilanz_6_9.dll`, FAQ E-Bilanz Version 2026-01); mit 6.10 für Testfälle seit dem ERiC-Release November 2026 (45.2; aufgenommen in der Beta 45.1 „mit Testmerkerpflicht“, Release Notes 4.1.8), für Echtfälle nach esteuer.de und BMF vom 08.06.2026 ab Mai 2027 (Stand 01.12.2026).

Konkret:
- **WJ 2025** (auch ein Rumpfwirtschaftsjahr, das nach dem 31.12.2024 beginnt): Taxonomie 6.8, 6.9 zulässig.
- **WJ 2026:** Taxonomie 6.9; 6.10 wird nicht beanstandet, ist für Echtfälle aber erst ab Mai 2027 übermittelbar.

Aufbau der Datei: E-Bilanz, technisches Format der XBRL-Instanz.

Die Taxonomien stehen vollständig und kostenlos unter esteuer.de zum Abruf bereit, inklusive Änderungsnachweis. **Das ist die maßgebliche Quelle für ein eigenes Taxonomie-Mapping, nicht eine Softwaredokumentation.**

## Kontennachweispflicht seit WJ 2025
Das Jahressteuergesetz 2024 hat § 5b Abs. 1 EStG geändert: für Wirtschaftsjahre, die nach dem 31.12.2024 beginnen, ist der Inhalt von Bilanz und GuV **einschließlich der unverdichteten Kontennachweise mit Kontensalden** zu übermitteln. Das gilt für Kern-, Ergänzungs- und Spezialtaxonomien und für alle übermittelbaren Bilanzarten.

**Konsequenz: grundsätzlich geht jedes Sachkonto des Hauptbuchs mit Saldo am Ende des Wirtschaftsjahrs an das Finanzamt** (Positionsname, Kontonummer, Kontobeschreibung, Kontosaldo; Verdichtung zu Kontengruppen „grundsätzlich nicht zulässig“, Nebenbücher und Buchungsjournal werden nicht übermittelt; BMF-Schreiben vom 10.06.2025). Sammelkonten, umbeschriftete Standardkonten und Verrechnungskonten sind direkt sichtbar. Siehe Kontenrahmen SKR04 und [E-Bilanz, Zuordnung der Konten und Ergebnisverwendung](../jahresabschluss/e-bilanz-kontenzuordnung-und-ergebnisverwendung.md).

Es gibt eine Nichtbeanstandungsregelung für Taxonomie 6.9, wenn „insbesondere wegen umfangreicher Softwareanpassungen“ ohne Kontennachweise übermittelt wird; dann sind die Kontennachweise auf anderem Weg beim Finanzamt einzureichen und die Gründe in der Taxonomieposition „Erläuterung, warum eine Übermittlung der Kontennachweise noch nicht möglich ist“ darzulegen (BMF-Schreiben vom 10.06.2025, S. 3). **Übergangsregelung nur für 6.9: In Taxonomie 6.10 ist diese Position gelöscht.** Ab 6.10 braucht jede werthaltige Position der Bilanz und der GuV ohne werthaltige Unterposition einen Kontensaldo. Ein eigenes System von Anfang an mit Kontennachweis bauen.

## Eröffnungsbilanz
§ 5b Abs. 1 Satz 4 EStG: "Im Fall der Eröffnung des Betriebs sind die Sätze 1 bis 3 entsprechend anzuwenden." Die Eröffnungsbilanz ist also ebenfalls elektronisch als E-Bilanz zu übermitteln.

Datensatz (abgerufen am 26.11.2026):

- Bilanzart "Eröffnungsbilanz" `genInfo.report.id.statementType.statementType.EB` (Technischer Leitfaden 6.9, B.14.3.1.6: Beginn des Wirtschaftsjahres gleich Bilanzstichtag), Berichtsbestandteil "Eröffnungsbilanz ohne GuV" `genInfo.report.id.reportElement.reportElements.EB` (B.9.4.1). Die Taxonomien 6.9 gelten auch „für Eröffnungsbilanzen, sofern diese nach dem 31. Dezember 2025 aufzustellen sind“ (BMF-Schreiben vom 10.06.2025); auch für die Eröffnungsbilanz ist der Kontennachweis zu übermitteln (dort, Liste der Bilanzarten). Taxonomieversion: E-Bilanz-Taxonomie.
- Ohne Steuernummer: FAQ E-Bilanz (Version 2026-01, S. 9): "Es ist grundsätzlich die 13-stellige Steuernummer anzugeben. Wenn eine Eröffnungsbilanz übermittelt wird und die 13-stellige Steuernummer noch nicht bekannt ist, muss zumindest die 4-stellige Bundesfinanzamtsnummer angegeben sein." Das ERiC-Entwicklerhandbuch (44.3.6.0, Kap. 9.7, S. 311; 45.2.6.0 wortgleich, S. 310) sagt zum Übertragungsprotokoll: "Bei einer Eröffnungsbilanz wird die Finanzamtsnummer gedruckt." Die Datenart `Bilanz` führt dennoch "Neuaufnahme ... Nein" (Tabelle 9-20) und fehlt in der Liste der Neuaufnahmen (Kap. 7.2).
- Kein Datenabruf einer korrigierten Eröffnungsbilanz: Korrigierte E-Bilanzen werden zum Datenabruf bereitgestellt, "Andere Bilanzarten, wie z. B. die „Eröffnungsbilanz“ oder „Zwischenbilanz“, werden nicht bereitgestellt." (FAQ, S. 34)

**Zu prüfen bei Neugründung oder Beraterwechsel:** ob die Eröffnungsbilanz übermittelt wurde, auch wenn ein Berater sie erstellt hat.

## Übermittlungswege

## Weg A: Mein ELSTER
**Nach der FAQ E-Bilanz (Version 2026-01, abgerufen am 24.11.2026) gibt es diesen Weg nicht:** „Eine Möglichkeit des Uploads der E-Bilanz z.B. auf ‚Mein ELSTER‘ ist nicht möglich und auch nicht geplant.“ Die E-Bilanz geht nur über Software mit ERiC an das Finanzamt (Weg B oder C). ELSTER und Portale einrichten Punkt 2 nennt die Quellenlage noch widersprüchlich; maßgeblich ist die FAQ der Finanzverwaltung.

## Weg B: eBilanzOnline, Bundesanzeiger Verlag
Preise, abgerufen am 15.09.2026:

| Leistung | Preis |
|---|---|
| E-Bilanz | 39,00 EUR zzgl. USt je Übertragung |
| Offenlegung und DiFin | 39,00 EUR zzgl. USt je Periode |
| Erstellen und Validieren | kostenfrei |
| Testübermittlung an den ERiC | verbraucht kein Guthaben |

Weitere Eigenschaften: kein Abo, keine Fixkosten, Guthabensystem mit PayPal, Klarna oder SEPA-Lastschrift. Bezahlung nur bei erfolgreicher Übertragung. Wegen Validierungsfehlern durch ERiC, Kreditinstitut oder Ratingagentur abgewiesene Datensätze werden nicht berechnet. Eröffnungsbilanz kann angelegt und übermittelt werden. Staffelpreise je in einer Transaktion gekauftem Guthaben: ab dem 25. Guthaben 34,00 EUR, stufenweise bis 10,00 EUR ab dem 150. Guthaben. Für Testübertragungen an den ERiC muss Guthaben vorhanden sein, es wird aber nicht abgezogen.

**Nutzung als Validierungswerkzeug für ein eigenes System:** Erstellen und Validieren sind kostenfrei, Testübermittlungen verbrauchen kein Guthaben. Ob sich eine selbst erzeugte XBRL-Datei dort einlesen und gegen den ERiC prüfen lässt, sagt die Preisseite nicht.

## Weg C: eigene ERiC-Integration
Setzt die Registrierung als Hersteller bei ELSTER voraus (Prüfung durch das Bayerische Landesamt für Steuern, Zugang zum Entwicklerbereich, Hersteller-ID; elster.de, Seite für Entwickler, abgerufen am 24.11.2026) und dass die ERiC-Lizenzbedingungen für den geplanten Einsatz geprüft sind. ERiC prüft den Datensatz vor dem Versand auf dem eigenen Rechner. Die Bibliothek kennt dafür eine Prüfung ohne Versand (Funktion `EricBearbeiteVorgang()` mit dem Bearbeitungsflag `ERIC_VALIDIERE`, ohne Zertifikat); auch sie verlangt die eigene Hersteller-ID im Datensatz (ERiC-Entwicklerhandbuch 44.3.6.0 und 45.2.6.0, Kap. 6.2.1 und 6.5.3). Verfahren `ElsterBilanz`, Datenart `Bilanz`, Datenartversion `Bilanz_6.9`. Syntax der Instanz, Hülle und Umfang der Prüfungen stehen in E-Bilanz, technisches Format der XBRL-Instanz. Bis dahin Weg B.

## Ablauf
1. Jahresabschluss aufgestellt und festgestellt
2. Summen- und Saldenliste final, Konten sauber benannt
3. Mapping der Konten auf Taxonomiepositionen, inklusive Kontennachweis
4. XBRL erzeugen
5. Validieren, gegen den ERiC (eigene Integration)
6. Fehler beheben, Schleife ab Schritt 3
7. Übermitteln
8. Übermittlungsprotokoll ablegen

## Checkliste je Gesellschaft und Jahr
- [ ] richtige Taxonomieversion gewählt
- [ ] Kontennachweis enthalten oder Nichtbeanstandung bewusst genutzt
- [ ] Anlagenspiegel enthalten, weiterhin Mussfeld
- [ ] Status „endgültig“ gesetzt (ein „vorläufiger“ Datensatz erfüllt keine Abgabepflicht, Technischer Leitfaden 6.9, B.14.3.1.1)
- [ ] Validierung fehlerfrei
- [ ] übermittelt, Protokoll abgelegt
- [ ] bei Neugründung: Eröffnungsbilanz übermittelt ([Gründung](../verwaltung/gruendung-steuerliche-erfassung.md))

## Quellen
- ELSTER, Informationen für Entwickler, https://www.elster.de/elsterweb/infoseite/entwickler, abgerufen am 24.11.2026
- ELSTER, Dokumentationspaket `ERiC-45.2.6.0-Dokumentation.zip`, `ERiC-Entwicklerhandbuch.pdf` Kap. 6.2.1, 6.5.3, 7.2 und 9.7, `ERiC-Releasenotes.pdf` Abschnitte 3.1.4, 4.1.8 und 8.1.16, https://download.elster.de/download/eric/eric_45/ERiC-45.2.6.0-Dokumentation.zip, abgerufen am 01.12.2026 (zur Datenart Bilanz gegenüber 44.3.6.0 unverändert bis auf 6.10)
- Projekt E-Bilanz, Änderungsnachweis 6.10/6.9, https://www.esteuer.de/download/taxonomie_20260615/Aenderungsnachweis_Tax_6.10.pdf, und BMF-Schreiben vom 08.06.2026, https://www.bundesfinanzministerium.de/Content/DE/Downloads/BMF_Schreiben/Steuerarten/Einkommensteuer/2026-06-08-ebilanz-taxonomien-6-10.pdf?__blob=publicationFile&v=5, abgerufen am 01.12.2026
- ELSTER, Dokumentationspaket `ERiC-44.3.6.0-Dokumentation.zip`, `ERiC-Entwicklerhandbuch.pdf` Kap. 6.2.1, 6.5.3, 7.2 und 9.7, und `Datenartversionmatrix.ods`, https://download.elster.de/download/eric/eric_44/ERiC-44.3.6.0-Dokumentation.zip, abgerufen am 24.11.2026 und 26.11.2026
- esteuer.de, Schnittstellen zur E-Bilanz (Taxonomien 6.8 bis 6.10, BMF-Schreiben, ERiC-Releases, Abruf und Änderungsnachweis), https://www.esteuer.de/, abgerufen am 24.11.2026 und 26.11.2026
- Technischer Leitfaden zur HGB-Taxonomie 6.9, Stand 10.06.2025, https://www.esteuer.de/download/taxonomie/Technische_Leitfaeden_2026.zip, abgerufen am 24.11.2026; B.9.4.1, B.14.3.1.1 und B.14.3.1.6 am 26.11.2026 in dieser Datei gelesen
- Projekt E-Bilanz, Häufig gestellte Fragen (FAQ), Version 2026-01, https://www.esteuer.de/download/taxonomie/FAQ_Version_2026-01.pdf, abgerufen am 23.11.2026 (Fundstelle wie in [E-Bilanz-Taxonomie] (/jahresabschluss/e-bilanz-taxonomie.md)); S. 5, 9, 20, 22 und 34 erneut abgerufen am 26.11.2026 (der Server liefert ein falsches Zwischenzertifikat)
- EStDV § 60, https://www.gesetze-im-internet.de/estdv_1955/__60.html, abgerufen am 23.11.2026 und 26.11.2026
- § 5b EStG, Elektronische Übermittlung von Bilanzen, https://www.gesetze-im-internet.de/estg/__5b.html, und § 52 Abs. 11 EStG, https://www.gesetze-im-internet.de/estg/__52.html, abgerufen am 26.11.2026
- HGB §§ 325, 326, https://www.gesetze-im-internet.de/hgb/__325.html (Paragrafennummer ersetzen), abgerufen am 26.11.2026
- BMF-Schreiben vom 10.06.2025, Taxonomien 6.9, https://www.bundesfinanzministerium.de/Content/DE/Downloads/BMF_Schreiben/Steuerarten/Einkommensteuer/2025-06-10-ebilanz-taxonomien-6-9.pdf, abgerufen am 26.11.2026
- eBilanzOnline, Preismodell, https://www.ebilanzonline.de/preismodell/, abgerufen am 15.09.2026 und 26.11.2026; Impressum (Bundesanzeiger Verlag GmbH), https://www.ebilanzonline.de/impressum/, abgerufen am 26.11.2026
