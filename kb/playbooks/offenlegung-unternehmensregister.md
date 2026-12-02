---
type: Playbook
title: Offenlegung beim Unternehmensregister
description: § 325 HGB über publikations-plattform.de, Formatpflicht XML, Fristen und Ordnungsgeld.
tags: [playbook, offenlegung, unternehmensregister, hgb, jaehrlich]
status: stable
---

# Offenlegung beim Unternehmensregister

## Ergebnis
- Rechnungslegungsunterlagen für Geschäftsjahre, die nach dem 31.12.2021 beginnen, sind direkt an das Unternehmensregister zu übermitteln (§ 325 Abs. 1 Satz 2 HGB), über publikations-plattform.de.
- Frist: 12 Monate nach dem Abschlussstichtag (§ 325 Abs. 1a Satz 1 HGB). Offenzulegen ist der festgestellte Jahresabschluss.
- Kleinstkapitalgesellschaften können hinterlegen statt veröffentlichen (§ 326 Abs. 2 HGB); die kleine Kapitalgesellschaft legt Bilanz und Anhang offen, die GuV nicht (§ 326 Abs. 1 HGB).
- Das maßgebliche Übermittlungsformat ist XML (§ 11 URV); für andere Formate fällt ein Konvertierungsentgelt an (§ 15 Abs. 1 Satz 2 URV).
- Bei Versäumnis droht ein Ordnungsgeld von 2.500 bis 25.000 EUR (§ 335 Abs. 1 Satz 4 HGB).

## Wohin
Seit Inkrafttreten des DiRUG am 01.08.2022 sind Rechnungslegungsunterlagen für Geschäftsjahre, die **nach dem 31.12.2021 beginnen**, direkt an das Unternehmensregister zu übermitteln, nicht mehr an den Bundesanzeiger (§ 325 Abs. 1 Satz 2 HGB; Publikations-Plattform, Startseite Unternehmensregister, und Preisliste). Ältere Geschäftsjahre gehen weiterhin an den Bundesanzeiger.

Für Gesellschaften, deren erstes Geschäftsjahr nach dem 31.12.2021 beginnt, gilt durchgängig der Unternehmensregister-Weg über publikations-plattform.de.

## Voraussetzung: Identitätsprüfung
Ohne einmalige elektronische Identifikation des Übermittlers sind seit dem 01.08.2022 keine Übermittlungen möglich (§ 3a Abs. 1 URV; Publikations-Plattform, Abschnitt „Identifizierung“). Siehe ELSTER und Portale einrichten.

## Veröffentlichen oder Hinterlegen
Die Plattform bietet beide Wege getrennt an:

| | Veröffentlichen | Hinterlegen |
|---|---|---|
| Wer | alle offenlegungspflichtigen Gesellschaften | nur Kleinstkapitalgesellschaften nach § 326 Abs. 2 HGB, die der registerführenden Stelle mitteilen, dass sie zwei der drei Merkmale des § 267a Abs. 1 HGB an den maßgeblichen Stichtagen nicht überschreiten (Satz 2) |
| Sichtbarkeit | frei und öffentlich im Unternehmensregister abrufbar | Einsicht „nur auf Antrag durch Übermittlung einer Kopie“ (§ 9 Abs. 6 Satz 3 HGB), 1,00 EUR je Unterlage (Nr. 1440 KV JVKostG) |
| Ordnungsgeld bei Versäumnis | 2.500 bis 25.000 EUR (§ 335 Abs. 1 Satz 4 HGB); keine Festsetzung, wenn innerhalb von sechs Wochen nach der Androhung offengelegt wird; bei Erfüllung erst danach herabgesetzt auf 1.000 EUR (kleine Kapitalgesellschaft) oder 2.500 EUR, bei nur geringfügiger Überschreitung auf einen geringeren Betrag (§ 335 Abs. 4 Satz 2 HGB) | derselbe Rahmen; keine Festsetzung bei Hinterlegung innerhalb der sechs Wochen; bei Hinterlegung erst danach herabgesetzt auf 500 EUR (§ 335 Abs. 4 Satz 2 HGB) |

Die 500 EUR sind also keine Obergrenze für die Nachfrist, sondern der herabgesetzte Betrag nach deren Ablauf; innerhalb der Frist fallen nur die Verfahrenskosten an (100 EUR Gebühr und 3,50 EUR Auslagen laut Bundesamt für Justiz). Dieselbe Regel steht im Jahreskalender. Wortlaut und Beträge in Offenlegung, Feststellung, Transparenzregister.

Welcher Weg offensteht, hängt an der Größenklasse. Siehe [Größenklassen HGB](../legal/groessenklassen-hgb.md). Die Plattform stellt dafür einen Bilanz-Navigator als Online-Hilfe bereit.

## Formatpflicht: XML
**Das maßgebliche Übermittlungsformat ist nach § 11 URV das XML-Format.** Bei Übermittlung in einem anderen Format fällt neben der Gebühr ein Konvertierungsentgelt nach § 15 Abs. 1 Satz 2 URV an:

| Anlieferung | Entgelt |
|---|---|
| Word, RTF, Excel, PDF | 1,75 Cent je sichtbarem Zeichen, ohne Leerzeichen |
| je Grafik | 20,00 EUR |
| gescannte Dokumente oder Aufträge mit gescannten Bestandteilen | 2,50 Cent je sichtbarem Zeichen, **für den gesamten Auftrag** |

Alle Angaben zuzüglich Umsatzsteuer.

**Rechenbeispiel:** eine Bilanz mit Anhang und 8.000 sichtbaren Zeichen kostet als PDF 140,00 EUR Konvertierungsentgelt, als XML null. Das ist der direkte finanzielle Grund, XBRL sauber zu erzeugen.

Die HGB-Taxonomie für Jahresabschlüsse liegt laut Meldung der Plattform vom 15.10.2025 in Version 6.9 vor und ist unter "Arbeitshilfen & Standards" abrufbar. **Das ist eine andere Taxonomie als die Kerntaxonomie für die [E-Bilanz](e-bilanz-uebermittlung.md), auch wenn die Versionsnummer gleich lautet.**

## Gebühren
Die eigentlichen Gebühren ergeben sich aus dem Kostenverzeichnis zu § 4 JVKostG, Teil 1 Hauptabschnitt 4. Die Preisliste des Bundesanzeiger Verlags nennt keine eigenen Beträge, sondern verweist dorthin. Nach dem Kostenverzeichnis:

| Nr. KV JVKostG | Gebühr | Betrag |
|---|---|---|
| 1420 | Einstellung der Einzelrechnungslegung einer Kleinstkapitalgesellschaft (veröffentlicht oder hinterlegt) | 18,50 EUR |
| 1421 | Einstellung der Einzelrechnungslegung einer kleinen Kapitalgesellschaft | 25,00 EUR |
| 1410 | Jahresgebühr für die Führung des Unternehmensregisters, wenn die Erleichterungen nach § 326 HGB in Anspruch genommen werden können | 3,00 EUR |
| 1411 | Jahresgebühr ohne diese Erleichterungen | 6,00 EUR |

Stornierungen vor Einstellung reduzieren die Gebühren um 50 Prozent (am Tag der Übermittlung selbst entstehen sie nicht), geänderte Übermittlungen erhöhen sie um 50 Prozent (Vorbemerkung 1.4.2 Abs. 2 und 3 KV JVKostG).

## Frist
**12 Monate nach dem Abschlussstichtag**, § 325 Abs. 1a Satz 1 HGB. Für das Geschäftsjahr zum 31.12.2025 also bis zum 31.12.2026.

Bei Versäumnis führt das Bundesamt für Justiz ein Ordnungsgeldverfahren durch (§ 335 Abs. 1 HGB): Androhung mit sechswöchiger Nachfrist, dann Festsetzung (§ 335 Abs. 3 und 4 HGB).

## Inhalt bei kleiner Kapitalgesellschaft
| Bestandteil | Offenlegen |
|---|---|
| Bilanz, verkürzt zulässig nach § 266 Abs. 1 S. 3 HGB | ja |
| Anhang | ja |
| GuV | **nein**, § 326 Abs. 1 HGB |
| Lagebericht | entfällt, § 264 Abs. 1 S. 4 HGB |
| Bestätigungsvermerk | entfällt, keine Prüfungspflicht |

Offenzulegen ist der **festgestellte** Jahresabschluss (§ 325 Abs. 1 Satz 1 Nr. 1 HGB); festgestellt wird er durch Gesellschafterbeschluss nach § 46 Nr. 1 GmbHG, bei Ein-Personen-Gesellschaft mit unverzüglich aufgenommener und unterschriebener Niederschrift nach § 48 Abs. 3 GmbHG. Das wird häufig vergessen.

## Checkliste je Gesellschaft und Jahr
- [ ] Jahresabschluss aufgestellt
- [ ] Feststellungsbeschluss vorhanden und protokolliert
- [ ] Größenklasse bestimmt, Weg Veröffentlichen oder Hinterlegen gewählt
- [ ] XML erzeugt, kein PDF
- [ ] übermittelt vor dem 31.12.
- [ ] Bestätigung abgelegt

## Quellen
- HGB § 335 (Ordnungsgeld, Herabsetzung nach Abs. 4), https://www.gesetze-im-internet.de/hgb/__335.html, abgerufen am 23.11.2026 (Fundstelle wie in Offenlegung, Feststellung, Transparenzregister)
- Bundesamt für Justiz, Offenlegung, Verfahren (Verfahrenskosten, Einstellung bei Offenlegung in der Nachfrist), https://www.bundesjustizamt.de/DE/Themen/OrdnungsgeldVollstreckung/Jahresabschluesse/Offenlegung/Verfahren/Verfahren_node.html, abgerufen am 24.11.2026
- Publikations-Plattform, Einstieg Unternehmensregister, https://publikations-plattform.de/sp/wexsservlet?page.navid=to_start_ureg&global_data.designmode=pp&global_data.language=de, abgerufen am 15.09.2026
- Gebühren und Entgelte für die Übermittlung von Unterlagen an das Unternehmensregister, https://publikations-plattform.de/order/D051Preisliste.pdf, abgerufen am 27.11.2026
- Publikations-Plattform, Einstieg Unternehmensregister (DiRUG, Identifizierung, XML-Format nach § 11 URV, Konvertierungsentgelt nach § 15 Abs. 1 Satz 2 URV, Meldung vom 15.10.2025 zur Taxonomie 6.9, Bilanz-Navigator), https://publikations-plattform.de/sp/wexsservlet?page.navid=to_start_ureg&global_data.designmode=pp&global_data.language=de, erneut abgerufen am 27.11.2026
- JVKostG, Anlage (Kostenverzeichnis), Teil 1 Hauptabschnitt 2 Nr. 1210 und Hauptabschnitt 4 Nr. 1410, 1411, 1420, 1421, 1440, Vorbemerkung 1.4.2, https://www.gesetze-im-internet.de/jvkostg/anlage.html, abgerufen am 27.11.2026
- URV §§ 3a, 11, 15, https://www.gesetze-im-internet.de/urv/__11.html (Paragrafennummer ersetzen), abgerufen am 27.11.2026
- HGB §§ 9, 264, 266, 325, 326, 335, https://www.gesetze-im-internet.de/hgb/__325.html (Paragrafennummer ersetzen), abgerufen am 27.11.2026
- GmbHG §§ 46, 48, https://www.gesetze-im-internet.de/gmbhg/__48.html (Paragrafennummer ersetzen), abgerufen am 27.11.2026
