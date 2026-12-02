---
type: Recherche
title: E-Bilanz, Zuordnung der Konten zu Taxonomiepositionen und Ergebnisverwendung der UG
description: Zuordnung jedes Kontos der Regeldaten SKR04 und SKR03 zu einer Position der Kerntaxonomie 6.9 (Körperschaft, Gesamtkostenverfahren) mit Gegenseite, Steuerschlüssel und Auffangposition, aus dem Taxonomiepaket hergeleitet und gegen seine Rechenstruktur und Rechtsformmerkmale geprüft, dazu die Regeln für Konten außerhalb der Liste und der Ausweis des Bilanzgewinns einer UG mit gesetzlicher Rücklage (GCD-Angabe, Berichtsteil Ergebnisverwendung, Mussfelder, Abgleiche) mit den erwarteten Fakten für das Beispiel; öffnen, bevor das Konten-Mapping der E-Bilanz als Regeldaten angelegt, erweitert oder geprüft wird oder eine E-Bilanz mit Bilanzgewinn erzeugt wird.
tags: [jahresabschluss, e-bilanz, taxonomie, mapping, kontennachweis, skr04, skr03, ergebnisverwendung, ug, bilanzgewinn]
status: stable
---

# E-Bilanz, Zuordnung der Konten zu Taxonomiepositionen und Ergebnisverwendung der UG

## Ergebnis

### Regeln der Zuordnung
1. Jedes Konto der Regeldaten mit möglichem Saldo hat eine Position für seine gewöhnliche Seite und, wo die Regeldaten eine Gegenseite nennen (`position_gegenseite`), eine zweite für einen Saldo auf der anderen Seite; ebenso, wo die Taxonomie nach der Seite des Saldos trennt (Steuern für Vorjahre: Nachzahlung und Erstattung, rechnerisch +1 und -1 unter den Steuern vom Einkommen und vom Ertrag; Taxonomie), auch wenn die Regeldaten für diese GuV-Konten keine Gegenseite nennen. Die Bilanzseite entscheidet dieselbe Regel wie in der Handelsbilanz des Programms (`seitenwechsel`: je Offener Posten, je Bankkonto, je Gesellschafter, Steuerkonten des laufenden Jahres saldiert; [Gliederung von Bilanz und GuV](gliederung-bilanz-und-guv.md), Abschnitt „Konten mit wechselnder Bilanzseite“). Folgerung: E-Bilanz und Bilanz des Programms zeigen dieselben Posten, sonst scheitern die Abgleiche (Anlagenspiegel gegen Bilanz, Betriebsvermögen gegen Eigenkapital).
2. Ziel ist die tiefste Position, die sich aus Konto und Buchung ableiten lässt. Wo die Taxonomie nach Umsatzsteuertatbestand trennt (Umsatzerlöse, Erlösschmälerungen, Wareneinkauf, bezogene Leistungen), entscheidet der Steuerschlüssel des Kontos oder der Buchung (Taxonomie; E-Bilanz-Taxonomie, Abschnitt „Aufbau der Kerntaxonomie“). Eine Auffangposition („nicht zuordenbar“, „ohne Zuordnung“) nur, wo das Konto die verlangte Unterscheidung nicht trägt; dann ist sie in der Tabelle als Auffang vermerkt (BMF vom 28.09.2011, Rn. 19; FAQ: „Insoweit besteht kein Wahlrecht“).
3. Jede Zielposition ist im Paket 6.9 eine Position ohne weitere rechnerisch verknüpfte Unterposition (Ausnahme: Eigenkapitalposten, deren Unterpositionen nur die freiwillige Entwicklung vom letzten Stichtag zeigen, und die Position der innergemeinschaftlichen Lieferungen, deren Unterposition gewählt ist), für Körperschaften zulässig (Merkmal `legalFormKSt`; Konten des Einzelunternehmens und der Personengesellschaft gegen `legalFormEU` und `legalFormPG` geprüft) und nicht steuerlich unzulässig (Taxonomie).
4. Vortragskonten (`9000`, `9008`, `9009`) haben am Stichtag keinen Saldo und keine Position.
5. Die Konten der Ergebnisverwendung der UG (`7700`, `7720`, `7765`, SKR03 `2860`, `2868`, `2496`) gehören nicht zu Bilanz oder GuV, sondern zum Berichtsteil Ergebnisverwendung (Abschnitt „Bilanzgewinn der UG“ unten). Sie haben am Stichtag einen Saldo; der Kontennachweis führt sie unter ihrer Position der Ergebnisverwendung, weil ein unverdichteter Kontennachweis alle Sachkonten mit Saldo umfasst (BMF vom 10.06.2025) und der Leitfaden als Positionsnamen jede im Datensatz werthaltig berichtete Position zulässt (Leitfaden B.12). Folgerung.
6. Konten, die nicht in der Liste stehen (eigene Konten des Nutzers, weitere Nummern des Standardkontenrahmens): Ein solches Konto erbt die Auffangposition des handelsrechtlichen Postens, dem sein Nummernbereich in den Regeldaten der Gliederung zugeordnet ist, wenn die Taxonomie unter diesem Posten eine Auffangposition hat; sie ist dann als Auffang gekennzeichnet. Hat der Posten keine Auffangposition, bleibt das Konto ohne Zuordnung und blockiert die Erzeugung mit dem nächsten Schritt „Konto zuordnen“ (Regel 1 in E-Bilanz-Taxonomie). Folgerung aus BMF vom 28.09.2011, Rn. 19. Der Bereich der Umsatzerlöse folgt den Bereichen des Postens GuV 1 in den Regeldaten (SKR04 `4000-4599` und `4690-4799`, SKR03 die dort genannten Bereiche), nicht der ganzen Kontenklasse: In SKR04 `4600-4689` und `4830-4999` liegen sonstige betriebliche Erträge (Auffang dort: „sonstige betriebliche Erträge (GKV), nicht zuordenbar“), außer `4833`, `4860-4869` und `4992`, an denen die Liste 2026 den Posten „Umsatzerlöse“ druckt und die deshalb zum Bereich von GuV 1 gehören ([Gliederung von Bilanz und GuV](gliederung-bilanz-und-guv.md)); `4800-4829` Bestandsveränderungen und aktivierte Eigenleistungen.
7. Die SKR03-Zeilen sind die Konten mit derselben eigenen Bezeichnung in den Regeldaten; dieselbe Funktion hat dieselbe Position.

### Zuordnung der Konten der Regeldaten (Kerntaxonomie 6.9, Körperschaft, Gesamtkostenverfahren)
Präfixe ausgeschrieben; „Gegenseite“ ist die Position bei einem Saldo auf der anderen Seite. 156 Konten SKR04 und 142 Konten SKR03, das sind alle Konten der Regeldaten mit dem Stand des Hauptzweigs vom 25.11.2026. Konten, die die Regeldaten seither führen und die hier noch keine Zeile haben, folgen bis zu ihrer Zeile Regel 6.

| SKR04 | SKR03 | Konto (eigene Bezeichnung der Regeldaten) | Position (bei Saldo auf der Gegenseite) | Anforderung der Position | Hinweis |
|---|---|---|---|---|---|
| `1200` | `1400` | Forderungen aus Lieferungen und Leistungen | `bs.ass.currAss.receiv.trade.other`; Gegenseite `bs.eqLiab.liab.other.other` | rechnerisch notwendig | je Offener Posten |
| `1401` | `1571` | Vorsteuer aus Rechnungen, 7 Prozent | `bs.ass.currAss.receiv.other.vat`; Gegenseite `bs.eqLiab.liab.other.theroffTax.vat` | rechnerisch notwendig | Steuerkonten saldiert |
| `1402` | `1572` | Vorsteuer aus innergemeinschaftlichem Erwerb, übrige Sätze | `bs.ass.currAss.receiv.other.vat`; Gegenseite `bs.eqLiab.liab.other.theroffTax.vat` | rechnerisch notwendig | Steuerkonten saldiert |
| `1404` | `1574` | Vorsteuer aus innergemeinschaftlichem Erwerb, 19 Prozent | `bs.ass.currAss.receiv.other.vat`; Gegenseite `bs.eqLiab.liab.other.theroffTax.vat` | rechnerisch notwendig | Steuerkonten saldiert |
| `1406` | `1576` | Vorsteuer aus Rechnungen, 19 Prozent | `bs.ass.currAss.receiv.other.vat`; Gegenseite `bs.eqLiab.liab.other.theroffTax.vat` | rechnerisch notwendig | Steuerkonten saldiert |
| `1407` | `1577` | Vorsteuer aus Steuer, die du als Leistungsempfänger schuldest (§ 13b UStG), 19 Prozent | `bs.ass.currAss.receiv.other.vat`; Gegenseite `bs.eqLiab.liab.other.theroffTax.vat` | rechnerisch notwendig | Steuerkonten saldiert |
| `1408` | `1578` | Vorsteuer aus Steuer, die du als Leistungsempfänger schuldest (§ 13b UStG), übrige Sätze | `bs.ass.currAss.receiv.other.vat`; Gegenseite `bs.eqLiab.liab.other.theroffTax.vat` | rechnerisch notwendig | Steuerkonten saldiert |
| `1600` | `1000` | Kassenbestand | `bs.ass.currAss.cashEquiv.cash` | Mussfeld |  |
| `1800` | `1200` | Guthaben bei Kreditinstituten | `bs.ass.currAss.cashEquiv.bank`; Gegenseite `bs.eqLiab.liab.bank.other` | rechnerisch notwendig | je Bankkonto |
| `2900` | `0800` | Gezeichnetes Kapital | `bs.eqLiab.equity.subscribed.corp` | Mussfeld |  |
| `2970` | `0860` | Gewinnvortrag | `bs.eqLiab.equity.retainedEarnings` | Mussfeld |  |
| `2978` | `0868` | Verlustvortrag | `bs.eqLiab.equity.retainedEarnings` | Mussfeld |  |
| `3300` | `1600` | Verbindlichkeiten aus Lieferungen und Leistungen | `bs.eqLiab.liab.trade.genOther`; Gegenseite `bs.ass.currAss.receiv.other.other` | rechnerisch notwendig | je Offener Posten |
| `3640` | `1665` | Sonstige Verbindlichkeiten gegenüber Gesellschaftern | `bs.eqLiab.liab.other.shareholders`; Gegenseite `bs.ass.currAss.receiv.other.shareholders` | Mussfeld | je Gesellschafter |
| `3851` | `1783` | In Rechnungen unrichtig oder unberechtigt ausgewiesene Steuer (§ 14c UStG, Kennzahl 69) | `bs.eqLiab.liab.other.theroffTax.vat`; Gegenseite `bs.ass.currAss.receiv.other.vat` | – | Steuerkonten saldiert |
| `3801` | `1771` | Umsatzsteuer, 7 Prozent | `bs.eqLiab.liab.other.theroffTax.vat`; Gegenseite `bs.ass.currAss.receiv.other.vat` | – | Steuerkonten saldiert |
| `3802` | `1772` | Umsatzsteuer aus innergemeinschaftlichem Erwerb, übrige Sätze | `bs.eqLiab.liab.other.theroffTax.vat`; Gegenseite `bs.ass.currAss.receiv.other.vat` | – | Steuerkonten saldiert |
| `3804` | `1774` | Umsatzsteuer aus innergemeinschaftlichem Erwerb, 19 Prozent | `bs.eqLiab.liab.other.theroffTax.vat`; Gegenseite `bs.ass.currAss.receiv.other.vat` | – | Steuerkonten saldiert |
| `3806` | `1776` | Umsatzsteuer, 19 Prozent | `bs.eqLiab.liab.other.theroffTax.vat`; Gegenseite `bs.ass.currAss.receiv.other.vat` | – | Steuerkonten saldiert |
| `3835` | `1785` | Umsatzsteuer, die du als Leistungsempfänger schuldest (§ 13b UStG), übrige Sätze | `bs.eqLiab.liab.other.theroffTax.vat`; Gegenseite `bs.ass.currAss.receiv.other.vat` | – | Steuerkonten saldiert |
| `3837` | `1787` | Umsatzsteuer, die du als Leistungsempfänger schuldest (§ 13b UStG), 19 Prozent | `bs.eqLiab.liab.other.theroffTax.vat`; Gegenseite `bs.ass.currAss.receiv.other.vat` | – | Steuerkonten saldiert |
| `4100` | `8100` | Umsatzerlöse, steuerfrei ohne Vorsteuerabzug | `is.netIncome.regular.operatingTC.grossTradingProfit.totalOutput.netSales.grossSales.taxExemptUStG4_8.other` | rechnerisch notwendig |  |
| `4184` | `8192` | Umsatzerlöse eines Kleinunternehmers, steuerfrei nach § 19 Abs. 1 UStG | `is.netIncome.regular.operatingTC.grossTradingProfit.totalOutput.netSales.grossSales.taxExemptUStG19_1` | Mussfeld |  |
| `4120` | `8120` | Umsatzerlöse, steuerfrei mit Vorsteuerabzug (Ausfuhr) | `is.netIncome.regular.operatingTC.grossTradingProfit.totalOutput.netSales.grossSales.taxExemptUStG4_1a` | Mussfeld |  |
| `4125` | `8125` | Umsatzerlöse, steuerfreie innergemeinschaftliche Lieferungen | `is.netIncome.regular.operatingTC.grossTradingProfit.totalOutput.netSales.grossSales.taxExemptUStG4_1b.VIES_ID` | – |  |
| `4300` | `8300` | Umsatzerlöse, Inland, 7 Prozent | `is.netIncome.regular.operatingTC.grossTradingProfit.totalOutput.netSales.grossSales.reducedRateVAT` | Mussfeld |  |
| `4336` | `8336` | Umsatzerlöse, sonstige Leistungen an Unternehmer im übrigen Gemeinschaftsgebiet | `is.netIncome.regular.operatingTC.grossTradingProfit.totalOutput.netSales.grossSales.untaxable` | Mussfeld |  |
| `4337` | `8337` | Umsatzerlöse, für die der Leistungsempfänger die Steuer schuldet | `is.netIncome.regular.operatingTC.grossTradingProfit.totalOutput.netSales.grossSales.UStG13b` | Mussfeld |  |
| `4338` | `8338` | Umsatzerlöse, nicht steuerbare Leistungen mit Leistungsort im Drittland | `is.netIncome.regular.operatingTC.grossTradingProfit.totalOutput.netSales.grossSales.untaxable` | Mussfeld |  |
| `4400` | `8400` | Umsatzerlöse, Inland, 19 Prozent | `is.netIncome.regular.operatingTC.grossTradingProfit.totalOutput.netSales.grossSales.generalRateVAT` | Mussfeld |  |
| `5000` | – | Aufwendungen für bezogene Waren | `is.netIncome.regular.operatingTC.grossTradingProfit.materialServices.material.purchased.unknownVAT`; nach Steuerschlüssel VST_19: `generalRateVAT`, VST_7: `reducedRateVAT`, VST_KEINE: `withoutVAT` | rechnerisch notwendig | Auffang ohne Steuerschlüssel |
| `5900` | `3100` | Aufwendungen für bezogene Leistungen | `is.netIncome.regular.operatingTC.grossTradingProfit.materialServices.services.unknownVAT`; nach Steuerschlüssel VST_19: `OtherDedInputTax`, VST_7: `OtherDedInputTax`, VST_KEINE: `OtherNonDedInputTax` | rechnerisch notwendig | Auffang ohne Steuerschlüssel |
| `5923` | `3123` | Bezogene Leistungen von Unternehmern im übrigen Gemeinschaftsgebiet (§ 13b UStG) | `is.netIncome.regular.operatingTC.grossTradingProfit.materialServices.services.UStG13bDedInputTax` | Mussfeld | bei vollem Vorsteuerabzug |
| `5925` | `3125` | Bezogene Leistungen von Unternehmern im Ausland außerhalb der EU (§ 13b UStG) | `is.netIncome.regular.operatingTC.grossTradingProfit.materialServices.services.UStG13bDedInputTax` | Mussfeld | bei vollem Vorsteuerabzug |
| `6300` | `4900` | Sonstige betriebliche Aufwendungen | `is.netIncome.regular.operatingTC.otherCost.miscellaneous` | Mussfeld |  |
| `6310` | `4210` | Miete für Räume | `is.netIncome.regular.operatingTC.otherCost.leaseFix.other` | Mussfeld |  |
| `6400` | `4360` | Versicherungsbeiträge | `is.netIncome.regular.operatingTC.otherCost.insurance` | Mussfeld |  |
| `6420` | `4380` | Beiträge an Kammern und Verbände | `is.netIncome.regular.operatingTC.otherCost.insurance` | Mussfeld |  |
| `6600` | `4600` | Werbung und Anzeigen | `is.netIncome.regular.operatingTC.otherCost.marketing` | Mussfeld |  |
| `6800` | `4910` | Porto und Versand | `is.netIncome.regular.operatingTC.otherCost.communication` | Mussfeld |  |
| `6805` | `4920` | Telefon, Mobilfunk und Internet | `is.netIncome.regular.operatingTC.otherCost.communication` | Mussfeld |  |
| `6815` | `4930` | Bürobedarf und Verbrauchsmaterial | `is.netIncome.regular.operatingTC.otherCost.otherOrdinary` | rechnerisch notwendig |  |
| `6820` | `4940` | Fachbücher und Fachzeitschriften | `is.netIncome.regular.operatingTC.otherCost.otherOrdinary` | rechnerisch notwendig |  |
| `6821` | `4945` | Fortbildung | `is.netIncome.regular.operatingTC.otherCost.training` | Mussfeld |  |
| `6825` | `4950` | Rechts- und Beratungskosten | `is.netIncome.regular.operatingTC.otherCost.legalConsulting` | Mussfeld |  |
| `6827` | `4957` | Kosten des Jahresabschlusses und seiner Prüfung | `is.netIncome.regular.operatingTC.otherCost.legalConsulting` | Mussfeld |  |
| `6830` | `4955` | Buchführung durch Dritte | `is.netIncome.regular.operatingTC.otherCost.legalConsulting` | Mussfeld |  |
| `6837` | `4964` | Zeitlich befristete Überlassung von Rechten (Softwarelizenzen und -abonnements) | `is.netIncome.regular.operatingTC.otherCost.concessLicenses.nonallocable` | – | Auffang: Empfänger nicht am Konto |
| `6855` | `4970` | Kosten des Zahlungsverkehrs | `is.netIncome.regular.operatingTC.otherCost.otherOrdinary` | rechnerisch notwendig |  |
| `0670` | `0480` | Geringwertige Wirtschaftsgüter der Betriebs- und Geschäftsausstattung | `bs.ass.fixAss.tan.otherEquipm.gwg` | rechnerisch notwendig |  |
| `0675` | `0485` | Sammelposten für Wirtschaftsgüter der Betriebs- und Geschäftsausstattung | `bs.ass.fixAss.tan.otherEquipm.gwgsammelposten` | rechnerisch notwendig |  |
| `0690` | `0490` | Andere Betriebs- und Geschäftsausstattung | `bs.ass.fixAss.tan.otherEquipm.otherbga` | rechnerisch notwendig |  |
| `0800` | – | Anteile an verbundenen Unternehmen (Finanzanlagen) | `bs.ass.fixAss.fin.sharesInAffil.other` | rechnerisch notwendig | Auffang: Rechtsform des Unternehmens nicht am Konto |
| `0810` | – | Ausleihungen an verbundene Unternehmen | `bs.ass.fixAss.fin.loansToAffil.other` | rechnerisch notwendig | Auffang: Rechtsform nicht am Konto |
| `0820` | `0510` | Beteiligungen | `bs.ass.fixAss.fin.particip.other` | rechnerisch notwendig | Auffang: Rechtsform der Beteiligung nicht am Konto |
| `0940` | `0550` | Sonstige Ausleihungen | `bs.ass.fixAss.fin.otherLoans.misc` | rechnerisch notwendig | Auffang: Art der Ausleihung (Mitarbeiter, Gesellschafter, übrige) nicht am Konto |
| `1246` | `0998` | Einzelwertberichtigungen auf Forderungen aus Lieferungen und Leistungen | `bs.ass.currAss.receiv.trade.other` | rechnerisch notwendig | mindert die Forderungen |
| `1260` | – | Forderungen gegen verbundene Unternehmen | `bs.ass.currAss.receiv.affil`; Gegenseite `bs.eqLiab.liab.assocComp.other` | Mussfeld |  |
| `1900` | `0980` | Aktiver Rechnungsabgrenzungsposten | `bs.ass.prepaidExp.other` | – |  |
| `2920` | – | Kapitalrücklage | `bs.eqLiab.equity.capRes` | Mussfeld |  |
| `2930` | `0846` | Gesetzliche Rücklage | `bs.eqLiab.equity.revenueRes.legal` | Mussfeld |  |
| `2960` | – | Andere Gewinnrücklagen | `bs.eqLiab.equity.revenueRes.other` | Mussfeld |  |
| `3020` | `0955` | Steuerrückstellungen | `bs.eqLiab.accruals.tax.misc` | rechnerisch notwendig | Auffang (Solidaritätszuschlag hat keine eigene Position) |
| `3035` | `0956` | Steuerrückstellungen, Gewerbesteuer | `bs.eqLiab.accruals.tax.gewst` | Mussfeld |  |
| `3040` | `0963` | Steuerrückstellungen, Körperschaftsteuer | `bs.eqLiab.accruals.tax.kst` | rechnerisch notwendig |  |
| `3095` | `0977` | Sonstige Rückstellungen, Kosten des Jahresabschlusses und seiner Prüfung | `bs.eqLiab.accruals.other.other` | – |  |
| `3150` | – | Verbindlichkeiten gegenüber Kreditinstituten | `bs.eqLiab.liab.bank.other`; Gegenseite `bs.ass.currAss.cashEquiv.bank` | rechnerisch notwendig |  |
| `3400` | – | Verbindlichkeiten gegenüber verbundenen Unternehmen | `bs.eqLiab.liab.assocComp.other`; Gegenseite `bs.ass.currAss.receiv.affil` | rechnerisch notwendig |  |
| `3720` | `1740` | Sonstige Verbindlichkeiten, Löhne und Gehälter | `bs.eqLiab.liab.other.employees`; Gegenseite `bs.ass.currAss.receiv.other.other` | rechnerisch notwendig |  |
| `3730` | `1741` | Sonstige Verbindlichkeiten, einbehaltene Lohnsteuer und Kirchensteuer | `bs.eqLiab.liab.other.theroffTax.otherTaxes`; Gegenseite `bs.ass.currAss.receiv.other.otherTaxRec` | – |  |
| `3740` | `1742` | Sonstige Verbindlichkeiten im Rahmen der sozialen Sicherheit | `bs.eqLiab.liab.other.thereoffSocSec`; Gegenseite `bs.ass.currAss.receiv.other.socInsur` | rechnerisch notwendig |  |
| `3820` | `1780` | Umsatzsteuer, Vorauszahlungen | `bs.eqLiab.liab.other.theroffTax.vat`; Gegenseite `bs.ass.currAss.receiv.other.vat` | – | Steuerkonten saldiert |
| `3830` | `1781` | Umsatzsteuer, Sondervorauszahlung 1/11 | `bs.eqLiab.liab.other.theroffTax.vat`; Gegenseite `bs.ass.currAss.receiv.other.vat` | – | Steuerkonten saldiert |
| `3840` | `1789` | Umsatzsteuer, Saldo des laufenden Jahres | `bs.eqLiab.liab.other.theroffTax.vat`; Gegenseite `bs.ass.currAss.receiv.other.vat` | – | Steuerkonten saldiert |
| `3900` | – | Passiver Rechnungsabgrenzungsposten | `bs.eqLiab.defIncome` | Mussfeld |  |
| `5200` | – | Aufwendungen für bezogene Waren, Wareneingang | `is.netIncome.regular.operatingTC.grossTradingProfit.materialServices.material.purchased.unknownVAT`; nach Steuerschlüssel VST_19: `generalRateVAT`, VST_7: `reducedRateVAT`, VST_KEINE: `withoutVAT` | rechnerisch notwendig | Auffang ohne Steuerschlüssel; SKR03 `3200` hat dieselbe Funktion (Wareneingang ohne Steuerfunktion im Konto, GuV 5 a, [Konten je Funktion](../accounting/konten-je-funktion-skr03-skr04.md)) und erhält nach Regel 7 dieselbe Zuordnung, sobald die Regeldaten es führen (am 28.11.2026 ergänzt) |
| `6000` | `4100` | Löhne und Gehälter | `is.netIncome.regular.operatingTC.staff.salaries.misc` | rechnerisch notwendig |  |
| `6020` | `4120` | Gehälter der Angestellten | `is.netIncome.regular.operatingTC.staff.salaries.misc` | rechnerisch notwendig |  |
| `6024` | `4124` | Gehälter der Geschäftsführer, die Gesellschafter sind | `is.netIncome.regular.operatingTC.staff.salaries.managerPartner` | Mussfeld |  |
| `6110` | `4130` | Soziale Abgaben, gesetzlich | `is.netIncome.regular.operatingTC.staff.social.socExp.other` | Mussfeld |  |
| `6220` | `4830` | Abschreibungen auf Sachanlagen | `is.netIncome.regular.operatingTC.deprAmort.fixAss.tan.other` | rechnerisch notwendig |  |
| `6260` | `4855` | Abschreibungen, Sofortabzug geringwertiger Wirtschaftsgüter | `is.netIncome.regular.operatingTC.deprAmort.fixAss.tan.lowValueAs` | Mussfeld |  |
| `6923` | `2451` | Einstellung in Einzelwertberichtigungen auf Forderungen | `is.netIncome.regular.operatingTC.otherCost.transferValuatonPresentYear.specific` | Mussfeld |  |
| `7000` | – | Erträge aus Beteiligungen | `is.netIncome.regular.fin.netParticipation.earnings.other` | rechnerisch notwendig | Auffang: Rechtsform der Beteiligung nicht am Konto |
| `7100` | – | Sonstige Zinsen und ähnliche Erträge | `is.netIncome.regular.fin.netInterest.income.other` | rechnerisch notwendig |  |
| `7300` | – | Zinsen und ähnliche Aufwendungen | `is.netIncome.regular.fin.netInterest.expenses.regularInterest.other` | rechnerisch notwendig |  |
| `7320` | `2120` | Zinsen und ähnliche Aufwendungen, langfristige Verbindlichkeiten | `is.netIncome.regular.fin.netInterest.expenses.regularInterest.other` | rechnerisch notwendig |  |
| `7600` | `2200` | Steuern vom Einkommen und vom Ertrag, Körperschaftsteuer | `is.netIncome.tax.kst` | rechnerisch notwendig |  |
| `7608` | `2208` | Steuern vom Einkommen und vom Ertrag, Solidaritätszuschlag | `is.netIncome.tax.soli.other` | – |  |
| `7603` | `2203` | Steuern vom Einkommen und vom Ertrag, Körperschaftsteuer für Vorjahre | `is.netIncome.tax.prevPeriodPaid.kst`; Gegenseite `is.netIncome.tax.prevPeriodReceived.kst` | – |  |
| `7609` | `2209` | Steuern vom Einkommen und vom Ertrag, Solidaritätszuschlag für Vorjahre | `is.netIncome.tax.prevPeriodPaid.soli`; Gegenseite `is.netIncome.tax.prevPeriodReceived.soli` | – |  |
| `7641` | `2281` | Steuern vom Einkommen und vom Ertrag, Gewerbesteuer für Vorjahre (Nachzahlung und Erstattung) | `is.netIncome.tax.prevPeriodPaid.gewst`; Gegenseite `is.netIncome.tax.prevPeriodReceived.gewst` | – |  |
| `7643` | `2283` | Steuern vom Einkommen und vom Ertrag, Auflösung der Gewerbesteuerrückstellung | `is.netIncome.tax.releaseTaxProv.Gew` | – |  |
| `7610` | `4320` | Steuern vom Einkommen und vom Ertrag, Gewerbesteuer | `is.netIncome.tax.gewst` | Mussfeld |  |
| `7650` | – | Sonstige Steuern | `is.netIncome.otherTaxes.other` | – |  |
| `3810` | `1760` | Umsatzsteuer, noch nicht fällig (Istversteuerung) | `bs.eqLiab.accruals.tax.other`; Gegenseite `bs.ass.currAss.receiv.other.vat` | rechnerisch notwendig |  |
| `3811` | `1761` | Umsatzsteuer, noch nicht fällig (Istversteuerung), 7 Prozent | `bs.eqLiab.accruals.tax.other`; Gegenseite `bs.ass.currAss.receiv.other.vat` | rechnerisch notwendig |  |
| `3816` | `1766` | Umsatzsteuer, noch nicht fällig (Istversteuerung), 19 Prozent | `bs.eqLiab.accruals.tax.other`; Gegenseite `bs.ass.currAss.receiv.other.vat` | rechnerisch notwendig |  |
| `1460` | `1360` | Geldtransit zwischen eigenen Konten | `bs.ass.currAss.receiv.other.other`; Gegenseite `bs.eqLiab.liab.other.other` | rechnerisch notwendig |  |
| `1490` | `1390` | Verrechnung bei Istversteuerung | `bs.ass.currAss.receiv.other.other`; Gegenseite `bs.eqLiab.liab.other.other` | rechnerisch notwendig |  |
| `2001` | `0871` | Kapital des Inhabers, fester Teil | `bs.eqLiab.equity.subscribed.privateAccountSP.beginYear` | Mussfeld | nur Einzelunternehmen |
| `2011` | `0881` | Kapital des Inhabers, variabler Teil | `bs.eqLiab.equity.subscribed.privateAccountSP.beginYear` | Mussfeld | nur Einzelunternehmen |
| `2101` | `1801` | Entnahmen des Inhabers | `bs.eqLiab.equity.subscribed.privateAccountSP.incomeUseWithdrawals` | Mussfeld | nur Einzelunternehmen |
| `2131` | `1881` | Unentgeltliche Wertabgaben an den Inhaber | `bs.eqLiab.equity.subscribed.privateAccountSP.incomeUseWithdrawals` | Mussfeld | nur Einzelunternehmen |
| `2151` | `1811` | Steuern des Inhabers aus dem Betrieb gezahlt | `bs.eqLiab.equity.subscribed.privateAccountSP.incomeUseWithdrawals` | Mussfeld | nur Einzelunternehmen |
| `2201` | `1821` | Sonderausgaben des Inhabers, beschränkt abzugsfähig | `bs.eqLiab.equity.subscribed.privateAccountSP.incomeUseWithdrawals` | Mussfeld | nur Einzelunternehmen |
| `2231` | `1831` | Sonderausgaben des Inhabers, unbeschränkt abzugsfähig | `bs.eqLiab.equity.subscribed.privateAccountSP.incomeUseWithdrawals` | Mussfeld | nur Einzelunternehmen |
| `2181` | `1891` | Einlagen des Inhabers (Einzelunternehmen) | `bs.eqLiab.equity.subscribed.privateAccountSP.incomeUseDeposits` | Mussfeld | nur Einzelunternehmen |
| `3641` | `1666` | Verbindlichkeiten gegenüber Gesellschaftern, Restlaufzeit bis ein Jahr | `bs.eqLiab.liab.other.shareholders`; Gegenseite `bs.ass.currAss.receiv.other.shareholders` | Mussfeld | je Gesellschafter |
| `6010` | `4110` | Löhne der gewerblichen Arbeitnehmer | `is.netIncome.regular.operatingTC.staff.salaries.misc` | rechnerisch notwendig |  |
| `6027` | `4127` | Gehälter der Geschäftsführer, die nicht Gesellschafter sind | `is.netIncome.regular.operatingTC.staff.salaries.misc` | rechnerisch notwendig |  |
| `6030` | `4190` | Löhne für Aushilfen | `is.netIncome.regular.operatingTC.staff.salaries.misc` | rechnerisch notwendig |  |
| `6035` | `4195` | Entgelt geringfügig Beschäftigter | `is.netIncome.regular.operatingTC.staff.salaries.minijobs` | Mussfeld |  |
| `6036` | `4194` | Einheitliche Pauschsteuer für geringfügig Beschäftigte | `is.netIncome.regular.operatingTC.staff.salaries.minijobs` | Mussfeld |  |
| `6039` | `4198` | Pauschale Lohnsteuer für Arbeitnehmer | `is.netIncome.regular.operatingTC.staff.salaries.misc` | rechnerisch notwendig |  |
| `6040` | `4199` | Pauschale Lohnsteuer für Aushilfen | `is.netIncome.regular.operatingTC.staff.salaries.misc` | rechnerisch notwendig |  |
| `6120` | `4138` | Beiträge zur gesetzlichen Unfallversicherung | `is.netIncome.regular.operatingTC.staff.social.socExp.other` | Mussfeld |  |
| `6171` | `4144` | Soziale Abgaben für geringfügig Beschäftigte | `is.netIncome.regular.operatingTC.staff.social.socExp.other` | Mussfeld |  |
| `1433` | `1588` | Entstandene Einfuhrumsatzsteuer | `bs.ass.currAss.receiv.other.vat`; Gegenseite `bs.eqLiab.liab.other.theroffTax.vat` | rechnerisch notwendig | Steuerkonten saldiert |
| `3500` | `1700` | Sonstige Verbindlichkeiten (Erstattung privat ausgelegter Betriebsausgaben eines Arbeitnehmers) | `bs.eqLiab.liab.other.employees`; Gegenseite `bs.ass.currAss.receiv.other.other` | rechnerisch notwendig |  |
| `3510` | `0730` | Verbindlichkeiten gegenüber Gesellschaftern | `bs.eqLiab.liab.other.shareholders`; Gegenseite `bs.ass.currAss.receiv.other.shareholders` | Mussfeld | je Gesellschafter |
| `4730` | `8730` | Gewährte Skonti ohne Umsatzsteuer | `is.netIncome.regular.operatingTC.grossTradingProfit.totalOutput.netSales.reductionsFromGrossSales.unknownVAT` | rechnerisch notwendig | Auffang: Steuersatz der gekürzten Erlöse nicht am Konto |
| `4731` | `8731` | Gewährte Skonti, 7 Prozent | `is.netIncome.regular.operatingTC.grossTradingProfit.totalOutput.netSales.reductionsFromGrossSales.reducedRateVAT` | Mussfeld |  |
| `4736` | `8736` | Gewährte Skonti, 19 Prozent | `is.netIncome.regular.operatingTC.grossTradingProfit.totalOutput.netSales.reductionsFromGrossSales.generalRateVAT` | Mussfeld |  |
| `4830` | `8603` | Sonstige betriebliche Erträge | `is.netIncome.regular.operatingTC.otherOpRevenue.miscellaneous` | rechnerisch notwendig |  |
| `4840` | `2660` | Erträge aus der Währungsumrechnung | `is.netIncome.regular.operatingTC.otherOpRevenue.currGains` | rechnerisch notwendig |  |
| `4847` | `2661` | Kursertrag bei der Zahlung | `is.netIncome.regular.operatingTC.otherOpRevenue.currGains` | rechnerisch notwendig |  |
| `4925` | `2732` | Erträge aus abgeschriebenen Forderungen | `is.netIncome.regular.operatingTC.otherOpRevenue.recoveryWriteoffs` | Mussfeld |  |
| `5731` | `3731` | Erhaltene Skonti, 7 Prozent Vorsteuer | `is.netIncome.regular.operatingTC.grossTradingProfit.materialServices.material.purchased.reducedRateVAT` | Mussfeld | mindert den Wareneinkauf |
| `5736` | `3736` | Erhaltene Skonti, 19 Prozent Vorsteuer | `is.netIncome.regular.operatingTC.grossTradingProfit.materialServices.material.purchased.generalRateVAT` | Mussfeld | mindert den Wareneinkauf |
| `6640` | `4650` | Bewirtung, abziehbarer Anteil | `is.netIncome.regular.operatingTC.otherCost.limitedDeductible.entertainment.deductible` | Mussfeld |  |
| `6643` | `4653` | Aufmerksamkeiten bei Besprechungen | `is.netIncome.regular.operatingTC.otherCost.otherOrdinary` | rechnerisch notwendig |  |
| `6644` | `4654` | Bewirtung, nicht abziehbarer Anteil | `is.netIncome.regular.operatingTC.otherCost.limitedDeductible.entertainment.nonDeductible` | Mussfeld |  |
| `6880` | `2150` | Aufwendungen aus der Währungsumrechnung | `is.netIncome.regular.operatingTC.otherCost.currLoss` | rechnerisch notwendig |  |
| `6881` | `2151` | Kursaufwand bei der Zahlung | `is.netIncome.regular.operatingTC.otherCost.currLoss` | rechnerisch notwendig |  |
| `6930` | `2400` | Forderungsverluste ohne Umsatzsteuer | `is.netIncome.regular.operatingTC.otherCost.regAllowance` | Mussfeld |  |
| `6931` | `2401` | Forderungsverluste, 7 Prozent | `is.netIncome.regular.operatingTC.otherCost.regAllowance` | Mussfeld |  |
| `6936` | `2406` | Forderungsverluste, 19 Prozent | `is.netIncome.regular.operatingTC.otherCost.regAllowance` | Mussfeld |  |
| `6264` | `4862` | Auflösung des Sammelpostens für Wirtschaftsgüter | `is.netIncome.regular.operatingTC.deprAmort.fixAss.tan.lowValueAsCollItem` | Mussfeld |  |
| `2100` | `1800` | Entnahmen eines persönlich haftenden Gesellschafters | `bs.eqLiab.equity.subscribed.unlimitedLiablePartners.incomeUseWithdrawals` | – | nur Personengesellschaft |
| `2180` | `1890` | Einlagen eines persönlich haftenden Gesellschafters | `bs.eqLiab.equity.subscribed.unlimitedLiablePartners.incomeUseDeposits` | – | nur Personengesellschaft |
| `4640` | `8920` | Unentgeltliche Wertabgabe, Verwendung von Gegenständen, 19 Prozent | `is.netIncome.regular.operatingTC.otherOpRevenue.ownConsumption.otherWithdrawals` | Mussfeld |  |
| `4630` | `8930` | Unentgeltliche Wertabgabe, Verwendung von Gegenständen, 7 Prozent | `is.netIncome.regular.operatingTC.otherOpRevenue.ownConsumption.otherWithdrawals` | Mussfeld | dieselbe Position wie `4640` / `8920`: das Hinweis-Label verlangt die Entnahmen „unabhängig ihrer umsatzsteuerlichen Behandlungen“ |
| `4710` | `8710` | Erlösschmälerungen, 7 Prozent | `is.netIncome.regular.operatingTC.grossTradingProfit.totalOutput.netSales.reductionsFromGrossSales.reducedRateVAT` | Mussfeld |  |
| `4720` | `8720` | Erlösschmälerungen, 19 Prozent | `is.netIncome.regular.operatingTC.grossTradingProfit.totalOutput.netSales.reductionsFromGrossSales.generalRateVAT` | Mussfeld |  |
| `5710` | `3710` | Nachlässe, 7 Prozent Vorsteuer | `is.netIncome.regular.operatingTC.grossTradingProfit.materialServices.material.purchased.reducedRateVAT` | Mussfeld | mindert den Wareneinkauf |
| `5720` | `3720` | Nachlässe, 19 Prozent Vorsteuer | `is.netIncome.regular.operatingTC.grossTradingProfit.materialServices.material.purchased.generalRateVAT` | Mussfeld | mindert den Wareneinkauf |
| `4923` | `2731` | Erträge aus der Herabsetzung von Einzelwertberichtigungen auf Forderungen | `is.netIncome.regular.operatingTC.otherOpRevenue.releaseLossProv.specificValuation` | Mussfeld |  |
| `1247` | `0999` | Einzelwertberichtigungen auf Forderungen aus Lieferungen und Leistungen, Restlaufzeit über ein Jahr | `bs.ass.currAss.receiv.trade.other` | rechnerisch notwendig | mindert die Forderungen |
| `1450` | `1549` | Körperschaftsteuerrückforderung | `bs.ass.currAss.receiv.other.corpTaxOverpayment` | rechnerisch notwendig |  |
| `1435` | `1540` | Forderungen aus Gewerbesteuerüberzahlungen | `bs.ass.currAss.receiv.other.tradeTaxOverpayment` | rechnerisch notwendig |  |
| `3519` | `0755` | Verbindlichkeiten gegenüber Gesellschaftern für offene Ausschüttungen | `bs.eqLiab.liab.other.shareholders` | Mussfeld |  |
| `3760` | `1746` | Verbindlichkeiten aus Einbehaltungen für offene Ausschüttungen | `bs.eqLiab.liab.other.theroffTax.otherTaxes` | – |  |
| `7700` | `2860` | Gewinnvortrag nach Verwendung | `incomeUse.gainLoss.retainedEarningsPrevYear` | Mussfeld | Ergebnisverwendung, nicht Bilanz oder GuV |
| `7720` | `2868` | Verlustvortrag nach Verwendung | `incomeUse.gainLoss.accumLossPrevYear` | Mussfeld | Ergebnisverwendung, nicht Bilanz oder GuV |
| `7765` | `2496` | Einstellungen in die gesetzliche Rücklage | `incomeUse.gainLoss.additionRevenReserves.legalRes` | Mussfeld | Ergebnisverwendung, nicht Bilanz oder GuV |

Auswahl, wo mehrere Positionen in Betracht kamen (Folgerung, je mit dem Grund):

- Andere Betriebs- und Geschäftsausstattung (`0690`) auf „sonstige Betriebs- und Geschäftsausstattung“, nicht auf „Geschäftsausstattung“: Das Konto trennt nicht zwischen Geschäfts- und Betriebsausstattung. Die Illustration in E-Bilanz-Taxonomie (Hardware als Geschäftsausstattung) ordnet ein Anlagegut zu, nicht das Konto; die Fälle des Anlagenspiegels nennen ihre Zuordnung selbst.
- Verbindlichkeiten gegenüber Gesellschaftern (`3510`, `3519`, `3640`, `3641`) auf „sonstige Verbindlichkeiten, davon gegenüber Gesellschaftern“ (Mussfeld unter den sonstigen Verbindlichkeiten), nicht auf den eigenen Posten „Verbindlichkeiten gegenüber Gesellschaftern“: Die Regeldaten stellen die Konten in Passiva C.8; so bleiben E-Bilanz und Bilanz des Programms gleich.
- Lohnsteuer und Kirchensteuer (`3730`) und einbehaltene Kapitalertragsteuer (`3760`) auf „davon aus Steuern, Verbindlichkeiten aus sonstigen Steuern“; Umsatzsteuerkonten auf „Umsatzsteuerverbindlichkeiten“ und „Umsatzsteuerforderungen“; soziale Sicherheit (`3740`) auf „davon im Rahmen der sozialen Sicherheit“; Löhne (`3720`) und Erstattungen an Arbeitnehmer (`3500`) auf „gegenüber Mitarbeitern“.
- Steuerrückstellungen ohne Steuerart (`3020`, in den Beispielen der Solidaritätszuschlag) auf die Auffangposition der Steuerrückstellungen; Umsatzsteuer, noch nicht fällig (`3810`, `3811`, `3816`), die die Regeldaten in Passiva B.2 stellen, auf „Rückstellung für sonstige Steuern“.
- Bürobedarf, Fachliteratur, Aufmerksamkeiten und Kosten des Zahlungsverkehrs auf „andere ordentliche sonstige betriebliche Aufwendungen“ (`...otherCost.otherOrdinary`, rechnerisch notwendig, soweit vorhanden), nicht auf „andere sonstige betriebliche Aufwendungen“ (`...otherCost.miscellaneous`): Das Hinweis-Label von `...otherOrdinary` nennt „im Unternehmen auf einzelnen Konten zugeordnete Aufwendungen, z.B. … Büromaterial, Zeitschriften und Bücher, … Nebenkosten des Geldverkehrs, Bürobedarf“ und verlangt: „Die auf dem Konto "sonstige betriebliche Aufwendungen" gebuchten Aufwendungen, sind in einer eigenen Position zu erfassen“; das Hinweis-Label von `...miscellaneous` nimmt „das Konto "sonstige betriebliche Aufwendungen“ und ähnliche/vergleichbare Konten“ auf (Taxonomie). Deshalb bleibt nur `6300` / `4900` auf `...miscellaneous`; Aufmerksamkeiten sind dort nicht genannt, aber ein eigenes Konto (Folgerung). Porto auf „Aufwendungen für Kommunikation“, Kosten des Jahresabschlusses und Buchführung durch Dritte auf „Rechts- und Beratungskosten“.
- Zinsen (`7300`, `7320`) auf „übrige Zinsaufwendungen“: Ob ein Darlehensgeber Gesellschafter ist, steht nicht am Konto; Zinsen für Gesellschafterdarlehen gehören auf die Position der Gesellschafterdarlehen und brauchen ein eigenes Konto.
- Bezogene Leistungen nach § 13b UStG (`5923`, `5925`) auf „mit Vorsteuerabzug“; ohne Vorsteuerabzug (Kleinunternehmer, steuerfreie Umsätze) wäre es die Position „ohne Vorsteuerabzug“, die das Programm am Mandanten erkennt.
- Steuern für Vorjahre (`7603`, `7609`, `7641`) nach Seite: Nachzahlung auf „Steuernachzahlungen für Vorjahre“, Erstattung auf „Steuererstattungen für Vorjahre“ je Steuerart.

### Auffangposition je Posten der Gliederung (Regel 6)
Am 27.11.2026 aus dem Paket 6.9 maschinell gelesen (Rechenstruktur von Bilanz und GuV, deutsche Label-Linkbase, Referenzdatei; Taxonomie). „Auffangposition des Postens“ ist die rechnerisch unmittelbar unter der Taxonomieposition des Postens stehende Position mit „nicht zuordenbar“ oder „ohne Zuordnung“ in der Bezeichnung; eine Auffangposition, die erst unter einer Unterposition steht (zum Beispiel „davon gegenüber stillen Gesellschaftern, davon nicht zuordenbar“ unter den Verbindlichkeiten gegenüber Kreditinstituten oder „nicht zuordenbare Rückstellungen für ungewisse Verbindlichkeiten“ unter den sonstigen Rückstellungen), gehört zu dieser Unterposition und nicht zum Posten (Folgerung aus Regel 2: das Konto trägt die Unterscheidung der Unterposition nicht). Positionen „soweit aus der/den für die ausländische(n) Betriebsstätte(n) geführten Buchführung(en) nicht anders zuordenbar“ sind keine Auffangpositionen für inländische Konten, „übrige“ Positionen („übrige sonstige Verbindlichkeiten“) ebenfalls nicht (Folgerung aus Rn. 19 und der Erkennung an der Bezeichnung, E-Bilanz-Taxonomie). Jede genannte Auffangposition ist Position ohne rechnerische Unterposition, für Körperschaften zulässig (`legalFormKSt` wahr) und nicht steuerlich unzulässig (Regel 3); Anforderung „rechnerisch notwendig, soweit vorhanden“, außer `bs.eqLiab.accruals.other.misc` (ohne Anforderung).

| Posten (Regeldaten der Gliederung) | Position des Postens | Auffangposition (Regel 6) |
|---|---|---|
| Aktiva A. II. 1. Grundstücke und Bauten | `bs.ass.fixAss.tan.landBuildings` | `...landBuildings.misc` |
| Aktiva A. II. 3. andere Anlagen, BGA | `bs.ass.fixAss.tan.otherEquipm` | `...otherEquipm.misc` |
| Aktiva A. III. 1. Anteile an verbundenen Unternehmen | `bs.ass.fixAss.fin.sharesInAffil` | `...sharesInAffil.other` („nach Rechtsform nicht zuordenbar“) |
| Aktiva A. III. 2. Ausleihungen an verbundene Unternehmen | `bs.ass.fixAss.fin.loansToAffil` | `...loansToAffil.other` |
| Aktiva A. III. 3. Beteiligungen | `bs.ass.fixAss.fin.particip` | `...particip.other` („nach Rechtsform nicht zuordenbar“) |
| Aktiva A. III. 4. Ausleihungen an Beteiligungsunternehmen | `bs.ass.fixAss.fin.loansToParticip` | `...loansToParticip.other` |
| Aktiva A. III. 6. sonstige Ausleihungen | `bs.ass.fixAss.fin.otherLoans` | `...otherLoans.misc` |
| Aktiva B. II. 1. Forderungen aus Lieferungen und Leistungen | `bs.ass.currAss.receiv.trade` | `...trade.misc` |
| Aktiva B. II. 4. sonstige Vermögensgegenstände | `bs.ass.currAss.receiv.other` | `...other.misc` |
| Aktiva B. IV. Kasse, Bank, Schecks | `bs.ass.currAss.cashEquiv` | `...cashEquiv.misc` |
| Passiva B. 1. Pensionsrückstellungen | `bs.eqLiab.accruals.pensions` | `...pensions.other` |
| Passiva B. 2. Steuerrückstellungen | `bs.eqLiab.accruals.tax` | `...tax.misc` |
| Passiva B. 3. sonstige Rückstellungen | `bs.eqLiab.accruals.other` | `...other.misc` („nicht zuordenbare sonstige Rückstellungen“) |
| Passiva C. 2. Verbindlichkeiten gegenüber Kreditinstituten | `bs.eqLiab.liab.bank` | `...bank.misc` („davon nicht zuordenbar“, rechnerisch Summand) |
| Passiva C. 4. Verbindlichkeiten aus Lieferungen und Leistungen | `bs.eqLiab.liab.trade` | `...trade.misc` |
| Passiva C. 6. Verbindlichkeiten gegenüber verbundenen Unternehmen | `bs.eqLiab.liab.assocComp` | `...assocComp.misc` |
| Passiva C. 7. Verbindlichkeiten gegenüber Beteiligungsunternehmen | `bs.eqLiab.liab.particip` | `...particip.misc` |
| GuV 1 Umsatzerlöse | siehe Regel 6 | `...netSales.grossSales.unknownVAT` (bisher) |
| GuV 4 sonstige betriebliche Erträge | `is.netIncome.regular.operatingTC.otherOpRevenue` | `...otherOpRevenue.nonAllocable` |
| GuV 5. a) Roh-, Hilfs- und Betriebsstoffe, Waren | `...materialServices.material` | `...material.misc` |
| GuV 5. b) bezogene Leistungen | `...materialServices.services` | `...services.unknownVAT` („ohne Zuordnung nach Umsatzsteuertatbeständen“) |
| GuV 6. a) Löhne und Gehälter | `...staff.salaries` | `...salaries.nonAllocable` |
| GuV 6. b) soziale Abgaben, Altersversorgung | `...staff.social` | `...social.other` |
| GuV 7. a) Abschreibungen auf Anlagevermögen | `...deprAmort.fixAss` | `...fixAss.other` |
| GuV 7. b) Abschreibungen auf Umlaufvermögen | `...deprAmort.currAss` | `...currAss.misc` |
| GuV 8 sonstige betriebliche Aufwendungen | `...operatingTC.otherCost` | `...otherCost.misc` |
| GuV 9 Erträge aus Beteiligungen | `is.netIncome.regular.fin.netParticipation.earnings` | `...earnings.other` („nach Rechtsform der Beteiligung nicht zuordenbar“) |
| GuV 10 Erträge aus Wertpapieren und Ausleihungen | `...netParticipation.earningSecurities` | `...earningSecurities.misc` (nicht `...other`, die nur Beteiligungserträge nach Rechtsform auffängt) |
| GuV 11 sonstige Zinsen und ähnliche Erträge | `...fin.netInterest.income` | `...income.misc` |
| GuV 12 Abschreibungen auf Finanzanlagen | `...netParticipation.amortFinanc` | `...amortFinanc.other` |
| GuV 13 Zinsen und ähnliche Aufwendungen | `...fin.netInterest.expenses` | `...expenses.misc` |

Aktiva A. III. 3. und A. III. 6. (am 27.11.2026 aus dem Paket 6.9 gelesen; Taxonomie): Beide Positionen sind Summen. Unter den Beteiligungen stehen Personengesellschaften (Summenmussfeld), Kapitalgesellschaften (Mussfeld), „stille Beteiligungen“ (nach dem Hinweis-Label der Personengesellschaften dort die atypisch stillen; steuerlich unzulässig) und „sonstige Beteiligungen, nach Rechtsform nicht zuordenbar“ (`...particip.other`); unter den sonstigen Ausleihungen Mitarbeiter, „übrige sonstige Ausleihungen“ (`...otherLoans.other`, Hinweis-Label: z. B. typisch stille Einlagen), stille Beteiligungen (steuerlich unzulässig), Anteile an Mitunternehmerschaften und vermögensverwaltenden Personengesellschaften (handelsrechtlich unzulässig), „davon an Gesellschafter“ und „nicht zuordenbar“ (`...otherLoans.misc`, Hinweis-Label: „dient als Auffangposition, soweit eine detaillierte Zuordnung auf die in der gleichen Ebene vorhandenen Positionen nicht möglich ist“). Die Konten der Liste `0820` / `0510` und `0940` / `0550` tragen weder Rechtsform noch Art und gehen deshalb auf diese Auffangpositionen (Regel 2), nicht auf die Summe; „übrige sonstige Ausleihungen“ ist keine Auffangposition (Folgerung).

Keine Auffangposition des Postens (ein Konto außerhalb der Liste blockiert mit „Konto zuordnen“): Aktiva A. I. 2. und 3., A. II. 2., A. II. 4., A. III. 5., B. I. 1. bis 3., B. III. 1. und 2., C.; Passiva A. (alle Eigenkapitalposten), C. 8. (sonstige Verbindlichkeiten: unter ihr nur bestimmte Arten und „übrige sonstige Verbindlichkeiten“); GuV 2, 3, 14, 16. Ein Konto außerhalb der Liste in Passiva C. 8. bleibt deshalb ohne Zuordnung, auch wenn „übrige sonstige Verbindlichkeiten“ naheläge: ob es eine Steuer-, Sozialversicherungs- oder Mitarbeiterverbindlichkeit ist (Mussfelder), steht nicht am Konto.

Posten mit genau einer Position ohne rechnerische Unterposition: Aktiva A. I. 4. `bs.ass.fixAss.intan.advPaym`, B. I. 4. `bs.ass.currAss.inventory.advPaymPaid`, B. II. 2. `bs.ass.currAss.receiv.affil`, B. II. 3. `...receiv.particip`, Passiva C. 1. `bs.eqLiab.liab.securities`, C. 3. `...liab.advPaym`, C. 5. `...liab.notes` und D. `bs.eqLiab.defIncome` (alle Mussfeld, für Körperschaften zulässig, nicht steuerlich unzulässig). Der Bereich des Postens wird dieser Position genau zugeordnet, nicht als Auffang gekennzeichnet. Folgerung aus Regel 2: Die Taxonomie verlangt dort keine weitere Unterscheidung, die tiefste ableitbare Position ist der Posten selbst; Regel 6 greift nicht, weil es nichts aufzufangen gibt.

Steuerlich unzulässige Posten (Referenzdatei `notPermittedFor` = steuerlich): Aktiva A. I. 1. (`bs.ass.fixAss.intan.selfmade`), D. (`bs.ass.defTax`), E. (`bs.ass.SurplusFromOffsetting`) und Passiva E. (`bs.eqLiab.defTax`). Ein Saldo in ihrem Bereich ist weder genau noch als Auffang zuzuordnen (Regel 3); die E-Bilanz braucht dann eine abweichende Steuerbilanz oder Überleitung, die das Produkt nicht erzeugt: Ablehnung mit nächstem Schritt (wie bei „Ja“ zu einer abweichenden Steuerbilanz, Betriebsvermögensvergleich und Anlagenspiegel).

Seite: Die Bereichszeile gilt für Soll- und Habensaldo gleich (Regel 1: derselbe Posten wie in der Bilanz des Programms, das für ein Konto ohne Zeile keine Gegenseite kennt).

### Eingeforderte Einlagen und Nachschüsse (am 27.11.2026 ergänzt)
Aus dem Paket 6.9 gelesen (Label, Präsentation, Rechenstruktur, steuerliche Referenz); Herleitung und Bilanzposten in [Gliederung von Bilanz und GuV](gliederung-bilanz-und-guv.md), Abschnitt „Kapitalrücklage und eingeforderte Nachschüsse in beiden Kontenrahmen“. Beide Aktivpositionen sind Summanden von `bs.ass.currAss.receiv`, nicht von `...receiv.other` (sonstige Vermögensgegenstände).

| SKR04 | SKR03 | Konto | Position | Anforderung der Position | Hinweis |
|---|---|---|---|---|---|
| `1298` | `0830-0838` | Eingeforderte, noch ausstehende Kapitaleinlagen | `bs.ass.currAss.receiv.other.unpaidCapital` | Mussfeld | eigener Posten unter den Forderungen (§ 272 Abs. 1 Satz 2 letzter Halbsatz HGB) |
| `1299` | `0839` | Eingeforderte Nachschüsse | `bs.ass.currAss.receiv.other.unpaidSupplementaryCalls` | rechnerisch notwendig, soweit vorhanden | § 42 Abs. 2 GmbHG; Gegenkonto `2929` / `0845` |
| `2929` | `0845` | Nachschusskapital | `bs.eqLiab.equity.capRes`; Vermerk `bs.eqLiab.equity.capRes.cashRequGmbh` | Mussfeld (Vermerk ohne Anforderung) | Davon-Vermerk nur, soweit eingefordert und noch nicht gezahlt (Saldo `1299` / `0839`) |
| – | `0840` | Kapitalrücklage | `bs.eqLiab.equity.capRes` | Mussfeld | SKR03-Gegenstück von `2920` (Regel 7) |
| `2925` | `0841` | Kapitalrücklage, Unterkonto 1 (Ausgabe von Anteilen über dem Nennbetrag) | `bs.eqLiab.equity.capRes`; Vermerk `bs.eqLiab.equity.capRes.sharePremium` | Mussfeld (Vermerk ohne Anforderung) | § 272 Abs. 2 Nr. 1 HGB |
| `2926` | `0842` | Kapitalrücklage, Unterkonto 2 (Ausgabe von Wandlungs- und Optionsrechten) | `bs.eqLiab.equity.capRes`; Vermerk `bs.eqLiab.equity.capRes.warrantPremium` | Mussfeld (Vermerk ohne Anforderung) | § 272 Abs. 2 Nr. 2 HGB |
| `2927` | `0843` | Kapitalrücklage, Unterkonto 3 (Zuzahlungen gegen Vorzug für Anteile) | `bs.eqLiab.equity.capRes`; Vermerk `bs.eqLiab.equity.capRes.contrPremShares` | Mussfeld (Vermerk ohne Anforderung) | § 272 Abs. 2 Nr. 3 HGB |
| `2928` | `0844` | Kapitalrücklage, Unterkonto 4 (andere Zuzahlungen in das Eigenkapital) | `bs.eqLiab.equity.capRes`; Vermerk `bs.eqLiab.equity.capRes.other` | Mussfeld (Vermerk ohne Anforderung) | § 272 Abs. 2 Nr. 4 HGB |

Kapitalrücklagenkonten (am 28.11.2026 bei der zweiten Prüfung ergänzt; Taxonomie, Kontenrahmenlisten 2026, Regeldaten): Die Konten `2925` bis `2928` / `0841` bis `0844` tragen in den Kontenrahmenlisten 2026 je eine Art der Kapitalrücklage nach § 272 Abs. 2 Nr. 1 bis 4 HGB. Die Taxonomie hat dafür keine rechnerischen Unterpositionen von `bs.eqLiab.equity.capRes` (dort stehen nur die Positionen der Entwicklung vom letzten Stichtag, Regel 3), sondern die Davon-Vermerke „davon Agio aus der Ausgabe von Anteilen“, „davon Agio aus der Ausgabe von Options- und Wandlungsrechten“, „davon Zahlung aus der Gewährung eines Vorzugs für Anteile“ und „davon andere Zuzahlungen in das Eigenkapital“, alle für Körperschaften zulässig und ohne Anforderung. Folgerung: Der Saldo gehört auf die Kapitalrücklage, der Vermerk kann je Konto übermittelt werden.

### Anzahlungskonten (noch nicht in den Regeldaten)
Positionen am 26.11.2026 im Paket 6.9 nachgelesen (Bezeichnung, Anforderung aus der Referenzdatei, keine rechnerisch verknüpfte Unterposition in der Rechenstruktur der Bilanz); welches Konto für welchen Fall: [Konten je Funktion](../accounting/konten-je-funktion-skr03-skr04.md), Abschnitt zur Gruppe Anzahlung. Die Konten stehen in den Kontenrahmenlisten mit demselben Stand 2026-01-01 wie die Regeldaten.

| SKR04 | SKR03 | Konto (eigene Bezeichnung) | Position | Anforderung der Position | Hinweis |
|---|---|---|---|---|---|
| `3250` | `1710` | Erhaltene Anzahlungen auf Bestellungen | `bs.eqLiab.liab.advPaym` („erhaltene Anzahlungen auf Bestellungen“) | Mussfeld | auch für die Automatikkonten `3260`, `3272` / `1711`, `1718` beim Import; Davon-Vermerke nach Restlaufzeit (`...upTo1year`, `...above1year`) sind keine rechnerischen Unterpositionen |
| `1190` | `1722` | Erhaltene Anzahlungen, von den Vorräten offen abgesetzt | `bs.ass.currAss.inventory.advPaymReceived` | rechnerisch notwendig, soweit vorhanden | nur bei gewähltem offenem Absetzen (§ 268 Abs. 5 Satz 2 HGB) |
| `1180` | `1510` | Geleistete Anzahlungen auf Vorräte | `bs.ass.currAss.inventory.advPaymPaid` („Vorräte, geleistete Anzahlungen“) | Mussfeld | auch `1181`, `1186` / `1511`, `1518` beim Import |
| `0170` | `0039` | Geleistete Anzahlungen auf immaterielle Vermögensgegenstände | `bs.ass.fixAss.intan.advPaym` | Mussfeld | |
| `0705`, `0720`, `0780`, `0795` | `0079`, `0129`, `0299`, `0499` | Geleistete Anzahlungen auf Sachanlagen | `bs.ass.fixAss.tan.inConstrAdvPaym.advPaym` („geleistete Anzahlungen auf Sachanlagen“) | – | Oberposition `bs.ass.fixAss.tan.inConstrAdvPaym` ist Mussfeld; wie in [Anlagenverzeichnis und AfA](anlagenverzeichnis-und-afa.md) |
| `1300` | `1500` | Sonstige Vermögensgegenstände (hier: Anspruch aus einer geleisteten Anzahlung auf eine sonstige Leistung) | `bs.ass.currAss.receiv.other.other` („übrige sonstige Vermögensgegenstände“) | rechnerisch notwendig, soweit vorhanden | Oberposition ist Summenmussfeld |

Die Position `bs.ass.prepaidExp.vat` („als Aufwand berücksichtigte Umsatzsteuer auf Anzahlungen“, SKR04 `1930`, SKR03 `0985`) entsteht nur, wenn erhaltene Anzahlungen brutto passiviert werden; das Produkt bucht netto und verwendet sie nicht.

### Abschreibungskonten je Art des Anlageguts
Die Kontenrahmenlisten trennen die planmäßigen Abschreibungen nach der Art des Anlageguts ([Anlagenverzeichnis und AfA](anlagenverzeichnis-und-afa.md), Abschnitt „Konto, Abschreibungskonto und Nutzungsdauer je Art des Anlageguts“). Positionen am 26.11.2026 im Paket 6.9 nachgelesen: Rechenstruktur der GuV (`-calculation-incomeStatement.xml`, Unterpositionen von `is.netIncome.regular.operatingTC.deprAmort.fixAss`), Bezeichnungen, Hinweis-Labels und Anforderung aus der Referenzdatei; alle für Körperschaften zulässig, Gesamtkostenverfahren, ohne weitere rechnerisch verknüpfte Unterposition.

| SKR04 | SKR03 | Konto (eigene Bezeichnung) | Position | Anforderung der Position | Hinweis |
|---|---|---|---|---|---|
| `6200` | `4822` | Abschreibungen auf immaterielle Vermögensgegenstände | `is.netIncome.regular.operatingTC.deprAmort.fixAss.otherIntan` („auf andere immaterielle Vermögensgegenstände“) | Mussfeld | „andere“ grenzt vom Geschäfts- oder Firmenwert ab, der die eigene Position `...fixAss.goodwill` hat |
| `6221` | `4831` | Abschreibungen auf Gebäude | `is.netIncome.regular.operatingTC.deprAmort.fixAss.tan.buildings` („Abschreibungen auf Gebäude“) | Mussfeld | |
| `6222` | `4832` | Abschreibungen auf Fahrzeuge | `is.netIncome.regular.operatingTC.deprAmort.fixAss.tan.other` („übrige Abschreibungen auf Sachanlagen“) | rechnerisch notwendig, soweit vorhanden | wie `6220` / `4830`; die Taxonomie hat keine eigene Position für Fahrzeuge |

Auswahl (Folgerung nach Regel 2): Unter den Sachanlagen trennt die Taxonomie nur Sofortabschreibung GWG, Auflösung des Sammelpostens, Gebäude, „übrige“ und die Auffangposition „nicht zuordenbare Abschreibungen auf Sachanlagen“ (`...tan.otherMisc`). Die planmäßige Abschreibung eines Fahrzeugs ist bekannt und keine der besonderen Arten; nach dem Hinweis-Label von `...tan.other` ist dort „die lineare als auch die degressive Abschreibung anzugeben“. Die Auffangposition bleibt Konten vorbehalten, deren Art nicht feststeht. Außerplanmäßige Abschreibungen und Sonderabschreibungen haben eigene Positionen unter `...fixAss.specific` und gehören nicht auf diese Konten.

### Geschenke, sonstige nicht abziehbare Aufwendungen und steuerliche Nebenleistungen (am 27.11.2026 ergänzt)
Nachgelesen am 27.11.2026 im Paket 6.9 (`-label-de.xml`, `-reference-fiscal.xml`). Die Taxonomie hat für diese Konten eigene Positionen unter den sonstigen betrieblichen Aufwendungen (GuV 8, Unterposition „steuerlich beschränkt abziehbare Betriebsausgaben“) und unter den Zinsen und ähnlichen Aufwendungen und Erträgen (GuV 11 und 13). Nach Regel 2 sind das die Zielpositionen; die Auffangposition des Postens (Regel 6) gilt für diese Konten nicht. Die Positionen für Geschenke und die Zinsen nach § 233a AO auf der Ertragsseite sind Mussfelder, `...AO233a` auf der Aufwandsseite ist ein Mussfeld mit den Unterpositionen „abziehbar“ und „nicht abziehbar“. Alle Positionen sind für Körperschaften, Personengesellschaften und Einzelunternehmen zulässig (`legalFormKSt`, `legalFormPG`, `legalFormEU`). Posten und Nummernbereich der Konten: [Konten je Funktion](../accounting/konten-je-funktion-skr03-skr04.md) und [Körperschaftsteuererklärung](koerperschaftsteuer-erklaerung.md), Abschnitt der steuerlichen Nebenleistungen.

| SKR04 | SKR03 | Konto (eigene Bezeichnung) | Position | Anforderung der Position |
|---|---|---|---|---|
| `6610` | `4630` | Geschenke, abziehbar | `is.netIncome.regular.operatingTC.otherCost.limitedDeductible.gifts.deductible` („Aufwendungen für Geschenke, steuerlich abziehbar“) | Mussfeld |
| `6620` | `4635` | Geschenke, nicht abziehbar | `is.netIncome.regular.operatingTC.otherCost.limitedDeductible.gifts.nondeductible` | Mussfeld |
| `6968` | `2308` | sonstige nicht abziehbare Aufwendungen (Geldbußen) | `is.netIncome.regular.operatingTC.otherCost.limitedDeductible.other.miscellaneous.nonDeductible` („übrige sonstige steuerlich beschränkt abziehbare Betriebsausgaben, steuerlich nicht abziehbar“) | keine eigene; Elternposition `...limitedDeductible.other` Mussfeld |
| `7302`, `7304` | `2102`, `2104` | andere Nebenleistungen zu Steuern, nicht abziehbar | `is.netIncome.regular.fin.netInterest.expenses.regularInterest.relatedPayments.nondeduct` („andere Nebenleistungen zu Steuern, nicht abziehbare andere Nebenleistungen“) | keine eigene; Elternposition rechnerisch notwendig, soweit vorhanden |
| `7303` | `2103` | andere Nebenleistungen zu Steuern, abziehbar | `is.netIncome.regular.fin.netInterest.expenses.regularInterest.relatedPayments.deduct` | wie oben |
| `7305` | `2107` | Zinsen nach § 233a AO, abziehbar | `is.netIncome.regular.fin.netInterest.expenses.regularInterest.AO233a.deductible` | Elternposition `...AO233a` Mussfeld |
| `7308` | `2105` | Zinsen nach § 233a AO, nicht abziehbar | `is.netIncome.regular.fin.netInterest.expenses.regularInterest.AO233a.nondeductible` | Elternposition Mussfeld |
| `7311` | `2111` | Zinsen nach §§ 234 bis 237 AO, abziehbar | `is.netIncome.regular.fin.netInterest.expenses.regularInterest.AO234to237.deductible` | Elternposition rechnerisch notwendig, soweit vorhanden |
| `7306` | `2108` | Zinsen nach §§ 234 bis 237 AO, nicht abziehbar | `is.netIncome.regular.fin.netInterest.expenses.regularInterest.AO234to237.nonDeductible` | wie oben |
| `7105`, `7106`, `7107` | `2657`, `2658`, `2653` | Zinserträge nach § 233a AO (steuerpflichtig, steuerfrei) | `is.netIncome.regular.fin.netInterest.income.deposits.AO233a` („sonstige Zinsen und ähnliche Erträge, Zinsen auf Einlagen bei Kreditinstituten und auf Forderungen an Dritte, Zinsen nach § 233a AO“) | Mussfeld |

- Verspätungszuschläge und Zwangsgelder (`6436` / `4396` abziehbar, `6437` / `4397` nicht abziehbar) stehen nach den Kontenrahmenlisten in den sonstigen betrieblichen Aufwendungen (GuV 8). Die Position „andere Nebenleistungen zu Steuern“ gehört zu den Zinsen (GuV 13); nach Regel 1 wechselt ein Konto den Posten nicht. Folgerung: `6437` / `4397` auf `...limitedDeductible.other.miscellaneous.nonDeductible` (Hinweis-Label von `...limitedDeductible.other`: „nicht abzugsfähige steuerliche Nebenleisten (Verspätungszuschläge, Zwangsgelder)“, von `...other.miscellaneous`: „nicht abzugsfähige stl. Nebenleist. (Verspätungszuschläge, Zwangsgelder)“; Wortlaut am 28.11.2026 berichtigt), `6436` / `4396` nach Regel 2 auf „andere ordentliche sonstige betriebliche Aufwendungen“ (`is.netIncome.regular.operatingTC.otherCost.otherOrdinary`, rechnerisch notwendig, soweit vorhanden, für Körperschaften, Personengesellschaften und Einzelunternehmen zulässig, ohne rechnerische Unterposition), kein Auffang: Das Hinweis-Label von `...otherOrdinary` nimmt „im Unternehmen auf einzelnen Konten zugeordnete Aufwendungen“ auf, das der Auffangposition `...otherCost.misc` lässt sie nur zu, „soweit eine detaillierte Zuordnung auf die in der gleichen Ebene vorhandenen Positionen nicht möglich ist“; abziehbare Verspätungszuschläge sind nicht beschränkt abziehbar und gehören nicht unter `...limitedDeductible`; Verspätungszuschläge und Zwangsgelder sind steuerliche Nebenleistungen, keine Steuern (§ 3 Abs. 4 Nr. 2 und 6 AO), also auch nicht „sonstige Steuern“ (`...otherCost.otherTaxes`); nicht abziehbar sind sie nur als Nebenleistungen zu nicht abziehbaren Steuern (§ 10 Nr. 2 KStG, § 4 Abs. 5b EStG) (am 28.11.2026 im Paket 6.9 nachgelesen, `-label-guidance-de.xml`, `-reference-fiscal.xml`, `-calculation-incomeStatement.xml`, Archiv mit SHA-256 wie in den Quellen; am 28.11.2026 berichtigt, vorher `...otherCost.misc` als Auffang).
- Die Taxonomie trennt die Erträge nach § 233a AO nicht nach steuerpflichtig und steuerfrei; die Trennung wirkt nur in der Körperschaftsteuer- und Gewerbesteuererklärung.

### Arbeitszimmer, Tagespauschale und private Kfz-Nutzung des Einzelunternehmens (am 28.11.2026 ergänzt)
Am 28.11.2026 im Paket 6.9 nachgelesen (`-label-de.xml`, `-label-guidance-de.xml`, `-reference-fiscal.xml`, `-calculation-incomeStatement.xml`; Archiv mit SHA-256 wie in den Quellen). Nach Regel 2 haben diese Konten eigene Positionen; die Auffangposition ihres Postens (Regel 6) gilt für sie nicht.

| SKR04 | SKR03 | Konto (eigene Bezeichnung) | Position | Anforderung der Position | Hinweis |
|---|---|---|---|---|---|
| `4645` | `8921` | Unentgeltliche Wertabgabe, Verwendung eines Fahrzeugs, 19 Prozent | `is.netIncome.regular.operatingTC.otherOpRevenue.ownConsumption.privateUseVehicles` („private Kfz-Nutzung (nicht Kapitalgesellschaften)“) | Mussfeld | nur Einzelunternehmen und Personengesellschaften (`legalFormEU`, `legalFormPG`; nicht `legalFormKSt`) |
| `4639` | `8924` | Unentgeltliche Wertabgabe, Verwendung eines Fahrzeugs, ohne Umsatzsteuer | dieselbe Position | Mussfeld | Hinweis-Label: „unabhängig von der umsatzsteuerlichen Behandlung, d.h. sowohl der umsatzsteuerpflichtige Teil als auch der umsatzsteuerfreie Teil sind hier zu erfassen. Die Berechnung des ermittelten Wertes dieser Position sollte als Fußnote übermittelt werden.“ |
| `6347` | `4287` | Tagespauschale für die Tätigkeit in der häuslichen Wohnung | `is.netIncome.regular.operatingTC.otherCost.limitedDeductible.other.miscellaneous.deductible` | keine | Folgerung: Abzug nach § 4 Abs. 5 Satz 1 Nr. 6c EStG, also beschränkt abziehbar; das Hinweis-Label der Elternposition nennt Beispiele („z.B.“), keine abschließende Liste |
| `6348` | `4288` | Häusliches Arbeitszimmer, abziehbarer Anteil | dieselbe Position (`...miscellaneous.deductible`) | keine | Folgerung wie oben (§ 4 Abs. 5 Satz 1 Nr. 6b EStG) |
| `6349` | `4289` | Häusliches Arbeitszimmer, nicht abziehbarer Anteil | `is.netIncome.regular.operatingTC.otherCost.limitedDeductible.other.miscellaneous.nonDeductible` | keine | wie `6968` / `2308` |
| `6223` | `4833` | Abschreibung auf den Gebäudeteil des häuslichen Arbeitszimmers | `is.netIncome.regular.operatingTC.deprAmort.fixAss.tan.buildings` („Abschreibungen auf Gebäude“) | Mussfeld | Folgerung: planmäßige Abschreibung eines Gebäudeteils; nicht die Auffangposition `...tan.otherMisc` |

- Für einen Saldo auf `4645` / `8921` oder `4639` / `8924` bei einer Körperschaft ist die Position des Kontos nicht zulässig (`legalFormKSt` fehlt). Für Körperschaften zulässig ist unter den Erträgen aus Eigenverbrauch und Sachbezügen „Sachbezüge Kfz“ (`...ownConsumption.nonCashBenefitsCompCar`, Mussfeld; Hinweis-Label: Sachlohn des Personals, „z.B. private Kfz-Nutzung“); ob der Saldo ein solcher Sachbezug ist oder anders einzuordnen (private Nutzung durch einen Gesellschafter ist dort keine Entnahme, siehe Gemischte Nutzung, Abschnitt „Einzelunternehmer und GmbH im Vergleich“), steht nicht am Konto. Die Erzeugung lehnt deshalb mit dem nächsten Schritt „Konto zuordnen“ ab (Folgerung).
- Die Taxonomie hat außerhalb der Rechenstruktur die Angabe `is.netIncome.regular.homeOfficeExpenses` („davon Aufwendungen für das häusliche Arbeitszimmer einschl. anteilige Schuldzinsen“; Hinweis-Label: „sämtliche Aufwendungen für das Arbeitszimmer (einschließlich AfA und Schuldzinsen), nicht aber Aufwendungen für Arbeitsmittel“), für Einzelunternehmen und Personengesellschaften, ohne Anforderung. Folgerung: Sie kann als Summe von `6348`, `6349` und `6223` (SKR03 `4288`, `4289`, `4833`) übermittelt werden; die Tagespauschale gehört nicht dazu (keine Aufwendung für ein Arbeitszimmer).

### Wareneingang mit 7 und 19 Prozent Vorsteuer (am 28.11.2026 ergänzt)
Am 28.11.2026 im Paket 6.9 nachgelesen (`-label-de.xml`, `-reference-fiscal.xml`, `-calculation-incomeStatement.xml`; Archiv mit SHA-256 wie in den Quellen). Unter `is.netIncome.regular.operatingTC.grossTradingProfit.materialServices.material.purchased` („Aufwendungen für bezogene Waren“, GuV 5 a) rechnen die Unterpositionen „Wareneinkauf zum Regelsteuersatz“ (`...purchased.generalRateVAT`, Mussfeld), „Wareneinkauf zum ermäßigten Steuersatz“ (`...purchased.reducedRateVAT`, Mussfeld), „Wareneinkauf ohne Vorsteuerabzug“ (`...withoutVAT`, Mussfeld), „Innergemeinschaftliche Erwerbe“ (`...intraEU`, Mussfeld), „Bestandsveränderungen“ (`...inventoryChange`, Mussfeld), „übriger Wareneinkauf ohne Zuordnung nach Umsatzsteuertatbeständen“ (`...unknownVAT`, rechnerisch notwendig, soweit vorhanden) und „nicht zuordenbar“ (`...misc`, rechnerisch notwendig, soweit vorhanden); alle für Körperschaften, Personengesellschaften und Einzelunternehmen zulässig. Die Konten tragen den Steuersatz in ihrer Funktion (Kontenrahmenlisten 2025 und 2026: „Wareneingang 7 % Vorsteuer“ und „Wareneingang 19 % Vorsteuer“, Automatikkonten mit Kennzeichen AV, [Konten je Funktion](../accounting/konten-je-funktion-skr03-skr04.md)); nach Regel 2 gehen sie deshalb auf die Position ihres Satzes, nicht auf die Auffangposition des Postens.

| SKR04 | SKR03 | Konto (eigene Bezeichnung) | Position | Anforderung der Position | Hinweis |
|---|---|---|---|---|---|
| `5300-5309` | `3300-3309` | Wareneingang 7 Prozent Vorsteuer | `is.netIncome.regular.operatingTC.grossTradingProfit.materialServices.material.purchased.reducedRateVAT` | Mussfeld | wie `5200` mit Steuerschlüssel VST_7 |
| `5400-5409` | `3400-3409` | Wareneingang 19 Prozent Vorsteuer | `is.netIncome.regular.operatingTC.grossTradingProfit.materialServices.material.purchased.generalRateVAT` | Mussfeld | wie `5200` mit Steuerschlüssel VST_19 |

### Anlagekonten je Art des Anlageguts (am 28.11.2026 ergänzt)
Die Bestandskonten der Arten aus [Anlagenverzeichnis und AfA](anlagenverzeichnis-und-afa.md) (Tabelle der Arten und Abschnitt „Grundstücke, Gebäude, Anlagen im Bau, Finanzanlagen“). Bezeichnungen aus den Kontenrahmenlisten 2026 (SKR04 Art.-Nr. 11175, SKR03 Art.-Nr. 11174, am 28.11.2026 an der Zeile gelesen); Positionen am 28.11.2026 im Paket 6.9 nachgelesen (`-calculation-balanceSheet.xml`, `-label-de.xml`, `-label-guidance-de.xml`, `-reference-fiscal.xml`, Zeilenachse des Anlagenspiegels in `-dimensions-definition-notesTableStmOfChgInFAssGross-gen.xml`; Archiv mit SHA-256 wie in den Quellen). Jede Position ist eine Position ohne rechnerische Unterposition, für Körperschaften, Personengesellschaften und Einzelunternehmen zulässig, nicht steuerlich unzulässig (Regel 3), und zugleich eine Zeile des Anlagenspiegels. Jedes Konto liegt im Nummernbereich des Bilanzpostens der Spalte „Hinweis“ ([Gliederung von Bilanz und GuV](gliederung-bilanz-und-guv.md)); Soll- und Habensaldo haben dieselbe Position (Regel 1: die Regeldaten nennen für Anlagekonten keine Gegenseite). „–“ in der Spalte Anforderung: die Position selbst hat keine Anforderung in der Referenzdatei.

| SKR04 | SKR03 | Konto (Bezeichnung der Kontenrahmenliste) | Position | Anforderung der Position | Hinweis |
|---|---|---|---|---|---|
| `0135` | `0027` | EDV-Software | `bs.ass.fixAss.intan.concessionBrands.software` | – (Oberposition `...intan.concessionBrands` Mussfeld) | A.I.2; gekaufte Software, entgeltlich erworben |
| `0215` | `0065` | Unbebaute Grundstücke | `bs.ass.fixAss.tan.landBuildings.landWithoutBuildings` | Mussfeld | A.II.1 |
| `0235` | `0085` | Grundstückswerte eigener bebauter Grundstücke | `bs.ass.fixAss.tan.landBuildings.buildingsOnOwnLand.land` | Mussfeld | A.II.1; Grund-und-Boden-Anteil |
| `0240` | `0090` | Geschäftsbauten | `bs.ass.fixAss.tan.landBuildings.buildingsOnOwnLand.buildings` | Mussfeld | A.II.1; Gebäude-Anteil |
| `0300` | `0140` | Wohnbauten | `bs.ass.fixAss.tan.landBuildings.buildingsOnOwnLand.buildings` | Mussfeld | A.II.1; die Taxonomie trennt Wohn- und Geschäftsbauten nicht |
| `0420` | `0240` | Technische Anlagen | `bs.ass.fixAss.tan.machinery.technEquipm` | – (Oberposition `...tan.machinery` Mussfeld) | A.II.2 |
| `0440` | `0210` | Maschinen | `bs.ass.fixAss.tan.machinery.machinery` | – (Oberposition `...tan.machinery` Mussfeld) | A.II.2; „Maschinen und maschinengebundene Werkzeuge“ |
| `0520` | `0320` | Pkw | `bs.ass.fixAss.tan.otherEquipm.passengerCars` | Mussfeld | A.II.3 |
| `0540` | `0350` | Lkw | `bs.ass.fixAss.tan.otherEquipm.comVehicle` | rechnerisch notwendig, soweit vorhanden | A.II.3 |
| `0560` | `0380` | Sonstige Transportmittel | `bs.ass.fixAss.tan.otherEquipm.otherTransportMeans` | rechnerisch notwendig, soweit vorhanden | A.II.3 |
| `0630` | `0400` | Betriebsausstattung | `bs.ass.fixAss.tan.otherEquipm.factory` | rechnerisch notwendig, soweit vorhanden | A.II.3 |
| `0635` | `0410` | Geschäftsausstattung | `bs.ass.fixAss.tan.otherEquipm.office` | rechnerisch notwendig, soweit vorhanden | A.II.3 |
| `0710` | `0120` | Geschäfts-, Fabrik- und andere Bauten im Bau auf eigenen Grundstücken | `bs.ass.fixAss.tan.inConstrAdvPaym.buildingUnderConstr` | – (Oberposition `...tan.inConstrAdvPaym` Mussfeld) | A.II.4; Umbuchung bei Fertigstellung |
| `0770` | `0290` | Technische Anlagen und Maschinen im Bau | `bs.ass.fixAss.tan.inConstrAdvPaym.equipmUnderConstr` | – (Oberposition `...tan.inConstrAdvPaym` Mussfeld) | A.II.4; Umbuchung bei Lieferung oder Abnahme |
| `0900` | `0525` | Wertpapiere des Anlagevermögens | `bs.ass.fixAss.fin.securities.other` | – (Oberposition `...fin.securities` Mussfeld) | A.III.5; Auffang: Art des Wertpapiers nicht am Konto (siehe unten) |

Wertpapiere des Anlagevermögens (`0900` / `0525`): Unter `bs.ass.fixAss.fin.securities` (Mussfeld; Hinweis-Label: Wertpapiere, die „der längerfristigen Kapitalanlage dienen“) rechnen nur Positionen nach der Art des Wertpapiers: Obligationen, Wandelschuldverschreibungen, Investmentanteile, Genussscheine, festverzinsliche Wertpapiere, Aktien, Optionsscheine und „sonstige Wertpapiere des Anlagevermögens“ (`...securities.other`), dazu `...securitiesOtherForeign` für ausländische Betriebsstätten. Eine Position „nicht zuordenbar“ gibt es nicht (Abschnitt „Auffangposition je Posten der Gliederung“: A. III. 5. ohne Auffangposition). Das Sammelkonto trägt die Art nicht; die Unterkonten der Liste (`0910` / `0530` Wertpapiere mit Gewinnbeteiligungsansprüchen, die dem Teileinkünfteverfahren unterliegen, `0920` / `0535` festverzinsliche Wertpapiere) stehen nicht in den Regeldaten. Nach Regel 3 darf die Summe `...fin.securities` nicht Zielposition sein; die Zeile zeigt deshalb auf `...securities.other` und trägt das Auffangmerkmal (Folgerung nach Regel 2 und 3).

Vortragskonten `9000`, `9008`, `9009`: keine Zeile, siehe Regel 4 (am Stichtag ohne Saldo).

### Bilanzgewinn der UG mit gesetzlicher Rücklage
Wird die Bilanz unter teilweiser Verwendung des Jahresergebnisses aufgestellt (Einstellung in die gesetzliche Rücklage nach § 5a Abs. 3 GmbHG, [Abschlussbuchungen](abschlussbuchungen.md), Abschnitt 10), gilt für den Datensatz (Leitfaden B.9.1.1, B.14.3.1.7, B.14.3.2.3.4.2; Regelliste, Fehlercodes 170405078, 170405080; Hinweis-Labels der Taxonomie):

| Teil | Inhalt |
|---|---|
| GCD | „Bilanz enthält Ausweis des Bilanzgewinns“ (`genInfo.report.id.incomeStatementendswithBalProfit`) = ja (`true`); bei einer Eröffnungsbilanz nur nein zulässig. Berichtsbestandteil Ergebnisverwendung angekündigt (`genInfo.report.id.reportElement.reportElements.EV`) |
| Bilanz | `bs.eqLiab.equity.profitLoss` (Bilanzgewinn/Bilanzverlust der Kapitalgesellschaft) werthaltig; `bs.eqLiab.equity.netIncome` und `bs.eqLiab.equity.retainedEarnings` dürfen nicht werthaltig sein, als Mussfelder also NIL; die Rücklage auf `bs.eqLiab.equity.revenueRes.legal` |
| Ergebnisverwendung | Presentation Network `.../role/appropriationProfits`, Periodentyp Zeitraum. Rechenregel: `incomeUse.gainLoss` = Jahresüberschuss (`.netIncome`) + Gewinnvortrag aus dem Vorjahr (`.retainedEarningsPrevYear`) - Verlustvortrag aus dem Vorjahr (`.accumLossPrevYear`) + Entnahmen aus Rücklagen - Einstellungen in Gewinnrücklagen (`.additionRevenReserves`, darin `.legalRes`) - beschlossene Ausschüttung - Gewinnvortrag auf neue Rechnung + Verlustvortrag auf neue Rechnung und weitere, hier ohne Wert |
| Mussfelder der Ergebnisverwendung für Körperschaften | 26 Positionen (3 Summenmussfelder, 23 Mussfelder) laut steuerlicher Referenz-Linkbase; jede mit Wert oder NIL |
| Abgleiche | Bilanzgewinn der Bilanz = `incomeUse.gainLoss`; `incomeUse.gainLoss.netIncome` + steuerliches Mehr- oder Minderergebnis (`bs.eqLiab.equity.netIncome.taxBalanceGenerally.transferDiffTaxAccounts`, NIL zählt 0) = Jahresüberschuss der GuV (`is.netIncome`, bei MicroBilG `ismi.netIncome`) |
| Betriebsvermögensvergleich | unverändert: Einstellung und Umbuchung des Vortrags sind Umgliederungen im Eigenkapital (Betriebsvermögensvergleich) |

Die 26 Positionen der Ergebnisverwendung für Körperschaften (Summenmussfelder fett): **`incomeUse.gainLoss`**, `.netIncome`, `.retainedEarningsPrevYear`, `.accumLossPrevYear`, `.releaseCapReserves`, **`.releaseRevenReserves`** mit `.legalRes` und `.statRes`, `.releaseOtherRes`, `.releaseCapital`, `.releaseCapitalReserve`, **`.additionRevenReserves`** mit `.legalRes` und `.statRes`, `.additionOtherRes`, `.dividensPlanned`, `.additionRetainedEarnings`, `.additionCummLoss` (alle unter `incomeUse.gainLoss`), dazu `incomeUse.dividends`, `incomeUse.retainedEarnings`, `incomeUse.accumLoss`, `incomeUse.additionalDividends`, `incomeUse.paidInCapital`, `incomeUse.capitalRelease`, `incomeUse.deposits`, `incomeUse.withdrawals`. Die drei mit dem Zusatz „Aktiengesellschaften“ in der Bezeichnung sind in der Referenz-Linkbase ebenfalls für alle Körperschaften Mussfeld; das Programm schreibt sie als NIL.

Ohne Einstellung (Bemessungsgrundlage null oder negativ) bleibt es beim Ausweis von Jahresüberschuss und Vortrag: GCD-Angabe nein, Ergebnisverwendung nicht angekündigt (sonst darf nach Leitfaden B.9.2 kein Fakt dazu im Datensatz stehen).

Ein Hinweis der Taxonomie zur gesetzlichen Rücklage nennt sie „nur denkbar bei Aktiengesellschaften (§ 300 AktG)“. Die Rücklage der UG ist nach dem Wortlaut des § 5a Abs. 3 GmbHG eine gesetzliche Rücklage; eine andere Position der Gewinnrücklagen passt nicht, und die Regelliste 6.9 enthält keine Regel, die die Position für eine GmbH ausschließt (Volltext am 25.11.2026 durchsucht). Folgerung: `bs.eqLiab.equity.revenueRes.legal`.

Was ein Mapping enthalten muss und welche Taxonomieversion gilt: E-Bilanz-Taxonomie. Rahmen der Datei und Kontennachweis: E-Bilanz, technisches Format der XBRL-Instanz. Betriebsvermögensvergleich und Anlagenspiegel: Betriebsvermögensvergleich und Anlagenspiegel. Handelsrechtliche Posten der Konten: [Gliederung von Bilanz und GuV](gliederung-bilanz-und-guv.md). Rücklage der UG: [Abschlussbuchungen](abschlussbuchungen.md), Abschnitt 10.

Belegstufen wie im Dokument zum Betriebsvermögensvergleich: **Taxonomie** = am 25.11.2026 mit einem eigenen Skript aus Schema, deutscher Label-Linkbase, Hinweis-Labels, Calculation-, Presentation- und steuerlicher Referenz-Linkbase des Pakets 6.9 gelesen; **Leitfaden** = Technischer Leitfaden 6.9; **Regelliste** = Jahresdokumentation Bilanz zur Taxonomie 6.9; **Folgerung** = eigener Schluss. Positionen sind in eigenen Worten beschrieben, technische Namen nur als Bezeichner genannt.

## Rechtsgrundlagen
- Leitfaden 6.9, B.9.1.1: Ist „Bilanz enthält Ausweis des Bilanzgewinns/Bilanzverlustes“ mit „ja“ angegeben, muss der Berichtsbestandteil „Ergebnisverwendung“ angekündigt sein, „Eigenkapital, Bilanzgewinn / Bilanzverlust (Bilanz) - bei Kapitalgesellschaften“ werthaltig angegeben sein, und „Eigenkapital, Jahresüberschuss/-fehlbetrag (Bilanz) - bei Kapitalgesellschaften“ sowie „Eigenkapital, Gewinn-/Verlustvortrag - bei Kapitalgesellschaften“ „dürfen … nicht werthaltig angegeben sein“. B.9.1.2: bei „nein“ darf der Bilanzgewinn nicht werthaltig sein.
- Leitfaden 6.9, B.14.3.2.3.4.2: Prüfung „Bilanz → Eigenkapital, Bilanzgewinn / Bilanzverlust (Bilanz) - bei Kapitalgesellschaften = Ergebnisverwendung → Bilanzgewinn / Bilanzverlust (GuV)“ und „Jahresüberschuss/-fehlbetrag, Ergebnisverwendung + … steuerliches Mehr-/Minderergebnis … = GuV → Jahresüberschuss/-fehlbetrag“.
- Leitfaden 6.9, B.14.2.2 und B.14.2.3: Zu prüfen sind alle Mussfelder, die für die Rechtsform zulässig und „in einem angekündigten Berichtsteil enthalten“ sind; nicht mit Werten zu belegende Mussfelder sind „„leer“ (technisch mit „NIL“)“ zu übermitteln.
- Leitfaden 6.9, B.12: Positionsname des Kontensaldos dürfen „nur werthaltig für das aktuelle Wirtschaftsjahr berichtete Positionen des Datensatzes“ sein.
- Hinweis-Label der Taxonomie zu `bs.eqLiab.equity.profitLoss`: „Wenn in der Bilanz der Ausweis des Bilanzgewinns erfolgt, ist die Ergebnisverwendung erforderlich.“ Zu `incomeUse.gainLoss`: Ein Ausweis als Bilanzgewinn kommt in Betracht, „wenn die Gesellschafter die Verwendung des Jahresüberschusses bereits teilweise beschlossen haben“.
- BMF vom 28.09.2011, Rn. 19, und FAQ 2026-01 zur Auffangposition: siehe E-Bilanz-Taxonomie, Abschnitt „Rechtsgrundlagen“.

## Anwendung
UG-Abwandlung der Muster GmbH 2026 ([Abschlussbuchungen](abschlussbuchungen.md), Abschnitt 10; Fall `ja-abschluss-024`): Einheitsbilanz, Jahresüberschuss 42.194,01, Gewinnvortrag 10.000,00, Einstellung 10.548,50, Bilanzgewinn 41.645,51, gezeichnetes Kapital wie im Beispiel 25.000,00. Mit einem Skript in Dezimalrechnung nachgerechnet.

| Position | Kontext | Wert |
|---|---|---:|
| `bs.eqLiab.equity` | Stichtag | 77.194,01 |
| `bs.eqLiab.equity.subscribed.corp` | Stichtag | 25.000,00 |
| `bs.eqLiab.equity.revenueRes`, `bs.eqLiab.equity.revenueRes.legal` | Stichtag | 10.548,50 |
| `bs.eqLiab.equity.profitLoss` | Stichtag | 41.645,51 |
| `bs.eqLiab.equity.netIncome`, `bs.eqLiab.equity.retainedEarnings` | Stichtag | NIL |
| `incomeUse.gainLoss` | Zeitraum | 41.645,51 |
| `incomeUse.gainLoss.netIncome` | Zeitraum | 42.194,01 |
| `incomeUse.gainLoss.retainedEarningsPrevYear` | Zeitraum | 10.000,00 |
| `incomeUse.gainLoss.additionRevenReserves`, `...additionRevenReserves.legalRes` | Zeitraum | 10.548,50 |
| übrige 21 Positionen der Ergebnisverwendung | Zeitraum | NIL |

- Proben: 42.194,01 + 10.000,00 - 10.548,50 = 41.645,51; 25.000,00 + 10.548,50 + 41.645,51 = 77.194,01, gleich dem Betriebsvermögen am Ende im Betriebsvermögensvergleich (Ergebnis 42.194,01 unverändert).
- Kontennachweis: `2930` mit 10.548,50 unter `bs.eqLiab.equity.revenueRes.legal`; `7700` mit 10.000,00 unter `incomeUse.gainLoss.retainedEarningsPrevYear`; `7765` mit 10.548,50 unter `incomeUse.gainLoss.additionRevenReserves.legalRes`. `2970` hat nach der Umbuchung keinen Saldo und steht nicht im Nachweis.
- Abwandlung mit Verlustvortrag (Jahresüberschuss 50.000,00, Verlustvortrag 20.000,00, Einstellung 7.500,00): `incomeUse.gainLoss.accumLossPrevYear` 20.000,00 (Konto `7720`), `...additionRevenReserves.legalRes` 7.500,00, `incomeUse.gainLoss` und Bilanzgewinn 22.500,00, `incomeUse.gainLoss.retainedEarningsPrevYear` NIL.

## Quellen
- Taxonomie 6.9, dasselbe Archiv, erneut abgerufen; DATEV-Kontenrahmen SKR 04 und SKR 03 „Gültig für 2026“ (Art.-Nr. 11175 und 11174), Seiten 1 bis 3; HGB § 266 Abs. 2 auf https://www.gesetze-im-internet.de/hgb/__266.html, alle am 28.11.2026 abgerufen
- Taxonomie 6.9, dasselbe Archiv, am 28.11.2026 erneut abgerufen; ausgelesen `-calculation-balanceSheet.xml`, `-label-de.xml`, `-label-guidance-de.xml`, `-reference-fiscal.xml` und `-dimensions-definition-notesTableStmOfChgInFAssGross-gen.xml` für die Positionen des Abschnitts „Anlagekonten je Art des Anlageguts“; DATEV-Kontenrahmen SKR 04 und SKR 03, „Gültig für 2026“ (Art.-Nr. 11175, SHA-256 `50ae33016c8cf717fc0615dbeea727af612ed9d0bdadd7bd44de752f76266518`, und 11174, SHA-256 `fa93f12a1a520dddc81fd0cec5179a116c885cdea4a867de1bd457b57ce8cbbf`, Adressen wie in [Anlagenverzeichnis und AfA] (/jahresabschluss/anlagenverzeichnis-und-afa.md)), am 28.11.2026 abgerufen, Seiten 1 bis 3 gelesen
- Taxonomie 6.9, dasselbe Archiv, erneut abgerufen; ausgelesen `-label-de.xml`, `-label-guidance-de.xml`, `-reference-fiscal.xml`, `-calculation-incomeStatement.xml` für `...otherCost.misc`, `...otherOrdinary`, `...miscellaneous`, `...otherTaxes` und `...limitedDeductible` mit Unterpositionen; § 3 AO (https://www.gesetze-im-internet.de/ao_1977/__3.html, Stand: zuletzt geändert durch Art. 6 G v. 22.10.2026 I Nr. 320), § 10 KStG (https://www.gesetze-im-internet.de/kstg_1977/__10.html, Stand: zuletzt geändert durch Art. 30 G v. 4.2.2026 I Nr. 33), § 4 EStG (https://www.gesetze-im-internet.de/estg/__4.html, Stand: zuletzt geändert durch Art. 1 G v. 15.10.2026 I Nr. 307), alle am 28.11.2026 abgerufen
- Taxonomie 6.9, dasselbe Archiv, erneut abgerufen; Technischer Leitfaden 6.9 aus `Technische_Leitfaeden_2026.zip`; Jahresdokumentation Bilanz 6.9 und die 13 Beispiele aus `ERiC-44.3.6.0-Dokumentation.zip`; BMF vom 28.09.2011 und vom 10.06.2025 aus https://www.esteuer.de/download/taxonomie/BMF-Schreiben_2026.zip; FAQ 2026-01; DATEV-Kontenrahmen SKR 04 und SKR 03, „Gültig für 2026“ (Art.-Nr. 11175 und 11174, Adressen wie in den Regeldaten); GmbHG §§ 5a, 42, HGB §§ 268, 272 und EStG § 4 auf https://www.gesetze-im-internet.de, alle am 28.11.2026 abgerufen
- Taxonomie 6.9, dasselbe Archiv, erneut abgerufen; ausgelesen Schema, `-label-de.xml`, `-label-guidance-de.xml`, `-reference-fiscal.xml`, `-calculation-balanceSheet.xml`, `-calculation-incomeStatement.xml`, `-calculation-appropriationProfits.xml`, `-presentation-appropriationProfits.xml` und das GCD-Modul; daraus unter anderem die Hinweis-Labels zu `is.netIncome.regular.operatingTC.otherCost.otherOrdinary`, `...otherCost.miscellaneous` und `...ownConsumption.nonCashBenefitsCompCar`
- open-decuma, Regeldaten `regelwerk/kontenrahmen-skr04-2026-01-01.toml` und `kontenrahmen-skr03-2026-01-01.toml` mit Nachträgen, Stand des Hauptzweigs am 25.11.2026 (`705d5a12`, 156 und 142 Konten) und am 28.11.2026 (`6b1fbb16`, 213 und 200 Konten), am 28.11.2026 gelesen (keine Rechtsquelle)
- Taxonomie 6.9, dasselbe Archiv, am 28.11.2026 erneut abgerufen und Prüfsumme verglichen; ausgelesen `de-gaap-ci-2025-04-01-label-de.xml`, `-reference-fiscal.xml` und `-calculation-incomeStatement.xml` für die Unterpositionen von `...materialServices.material.purchased` (Abschnitt „Wareneingang mit 7 und 19 Prozent Vorsteuer“)
- Taxonomie 6.9, dasselbe Archiv (Kopie des Abrufs vom 25.11.2026 im Arbeitsverzeichnis, Prüfsumme am 28.11.2026 neu berechnet), am 28.11.2026 ausgelesen: `de-gaap-ci-2025-04-01-label-de.xml`, `-label-guidance-de.xml`, `-reference-fiscal.xml`, `-calculation-incomeStatement.xml` für `...ownConsumption.privateUseVehicles`, `...limitedDeductible.other.miscellaneous`, `...deprAmort.fixAss.tan.buildings` und `is.netIncome.regular.homeOfficeExpenses` (Abschnitt „Arbeitszimmer, Tagespauschale und private Kfz-Nutzung“)
- Taxonomie 6.9 als XBRL-Dateien (Stand 01.04.2025), https://www.esteuer.de/download/taxonomie_20250618/german-gaap-taxonomy-v6.9-2025-04-01-xbrl.zip, abgerufen am 25.11.2026 (SHA-256 `accd62202d73c036910fee118b30730f0392934afc9730617788e30a0480df87`, gleich dem Archiv in [Betriebsvermögensvergleich und Anlagenspiegel] (/jahresabschluss/e-bilanz-betriebsvermoegensvergleich-und-anlagenspiegel.md)); gelesen: `de-gaap-ci-2025-04-01.xsd`, `-label-de.xml`, `-label-guidance-de.xml`, `-calculation-balanceSheet.xml`, `-calculation-incomeStatement.xml`, `-calculation-appropriationProfits.xml`, `-presentation-appropriationProfits.xml`, `-reference-fiscal.xml`
- Technischer Leitfaden zur HGB-Taxonomie 6.9, Stand 10.06.2025, Kapitel B.9.1.1, B.9.1.2, B.9.4.4, B.12, B.14.2.2, B.14.2.3, B.14.3.1.7, B.14.3.2.3, B.14.3.2.5, im Archiv https://www.esteuer.de/download/taxonomie/Technische_Leitfaeden_2026.zip, abgerufen am 25.11.2026
- ELSTER, Dokumentationspaket `ERiC-44.3.6.0-Dokumentation.zip`, darin `Jahresdokumentation_Bilanz_Taxonomie_6_9.ods` (Regeln 170205047, 170405078, 170405079, 170405080) und die 13 Beispieldatensätze zur Taxonomie 6.9 (GCD-Angabe zum Bilanzgewinn ausgezählt), https://download.elster.de/download/eric/eric_44/ERiC-44.3.6.0-Dokumentation.zip, abgerufen am 25.11.2026
- open-decuma, Regeldaten `regelwerk/kontenrahmen-skr04-2026-01-01.toml`, `kontenrahmen-skr03-2026-01-01.toml` und `gliederung-hgb-2026-01-01.toml`, Stand des Hauptzweigs am 25.11.2026 (Konten, eigene Bezeichnungen, Posten und Gegenseiten; keine Rechtsquelle)
- GmbHG § 5a, https://www.gesetze-im-internet.de/gmbhg/__5a.html, abgerufen am 25.11.2026
- Taxonomie 6.9, dasselbe Archiv, am 26.11.2026 erneut abgerufen; ausgelesen `de-gaap-ci-2025-04-01-label-de.xml`, die Referenzdateien (Anforderung) und `de-gaap-ci-2025-04-01-calculation-balanceSheet.xml` für die Positionen `bs.eqLiab.liab.advPaym`, `bs.ass.currAss.inventory.advPaymPaid`, `...advPaymReceived`, `bs.ass.fixAss.intan.advPaym`, `bs.ass.fixAss.tan.inConstrAdvPaym.advPaym`, `bs.ass.currAss.receiv.other.other`, `bs.ass.prepaidExp.vat`
- Taxonomie 6.9, dasselbe Archiv, am 26.11.2026 erneut abgerufen; ausgelesen `de-gaap-ci-2025-04-01-calculation-incomeStatement.xml`, `-label-de.xml`, `-label-guidance-de.xml` und `-reference-fiscal.xml` für die Unterpositionen von `is.netIncome.regular.operatingTC.deprAmort.fixAss` (Abschnitt „Abschreibungskonten je Art des Anlageguts“)
- Taxonomie 6.9, dasselbe Archiv (entpackte Kopie des Abrufs vom 26.11.2026), am 26.11.2026 für die Konten `4630` / `8930` ausgelesen: `de-gaap-ci-2025-04-01-label-de.xml` (Unterpositionen von `is.netIncome.regular.operatingTC.otherOpRevenue.ownConsumption`: Warenentnahmen, private Kfz-Nutzung, Sachbezüge Kfz, sonstige Sachbezüge, „sonstige Sach-, Nutzungs- und Leistungsentnahmen“) und `-label-guidance-de.xml` (Hinweis zu `...ownConsumption.otherWithdrawals`: „Hier sind, bis auf die private Kfz-Nutzung und die Warenentnahmen alle weiteren Sach-, Nutzungs- und Leistungsentnahmen (z.B. Telefon, Heizung, Strom), unabhängig ihrer umsatzsteuerlichen Behandlungen zu erfassen.“)
- Taxonomie 6.9, dasselbe Archiv, am 27.11.2026 erneut abgerufen; ausgelesen `de-gaap-ci-2025-04-01-calculation-balanceSheet.xml`, `-calculation-incomeStatement.xml`, `-label-de.xml` und `-reference-fiscal.xml` (Anforderung, `legalFormKSt`, `notPermittedFor`) für die Positionen der Posten der Gliederung und ihre unmittelbaren Unterpositionen (Abschnitt „Auffangposition je Posten der Gliederung (Regel 6)“)
- Taxonomie 6.9, dasselbe Archiv, am 27.11.2026 erneut abgerufen; ausgelesen `de-gaap-ci-2025-04-01-calculation-balanceSheet.xml`, `-label-de.xml`, `-label-guidance-de.xml` und `-reference-fiscal.xml` für die Unterpositionen von `bs.ass.fixAss.fin.particip` und `bs.ass.fixAss.fin.otherLoans` (Zeilen `0820` / `0510`, `0940` / `0550`)
