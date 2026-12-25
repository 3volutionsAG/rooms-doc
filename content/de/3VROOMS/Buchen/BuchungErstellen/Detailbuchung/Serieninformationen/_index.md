---
title: "Serieninformationen"
linkTitle: "Serieninformationen"
weight: 20
description: ''
---
Im Bereich Serieninformation in der Detailreservation erstellen Sie Serien auf die gleiche Weise wie in Microsoft Outlook.

Der Bereich Serieninformationen ist in drei Bereiche eingeteilt, welche in den folgenden Kapiteln genauer erläutert werden.

1. Allgemeiner Bereich
2. Serieneinstellungen
3. Bearbeiten einer Serie

## Allgemeiner Bereich

In diesem Bereich wird angezeigt, wann die Serie startet. Darüber hinaus kann definiert werden, wie viele Iterationen diese Serie haben soll. Dabei kann zwischen einer Datumsbegrenzung oder der Anzahl der Iterationen gewählt werden.

{{< imgproc DetailbuchungSerieninformation Resize "960x" >}}
Eingabe der Serieninformation zum Buchen von Ressourcen
{{< /imgproc >}}

### Iterationen begrenzen
Die maximale Iteration ist von zwei Konfigurationswerten abhängig. In den [Einstellungen für Benutzergruppen](/3vrooms/einstellungen/sicherheitsdaten/benutzergruppen/) können Begrenzungen für tägliche, wöchentliche, und monatliche Iterationen definiert werden. Falls ein Benutzer in mehreren Gruppen ist, wird der höchste Wert der Gruppen genommen.

### Begrenzungsmodell
Es kann zwischen zwei verschiedenen Iterationsmodellen gewählt werden in den [Globalen Parametern](/3vrooms/einstellungen/system/globaleparameter/#liste-der-konfigurationen) [ModellSerieBegerenzung]. Als Standardwert wird das Zeitlichenmodel verwendet, welches Iteration auf eine bestimmte Anzahl Tage, Wochen oder Monate in die Zukunft begrenzt.


Steht die Serienbegrenzung zum Beispiel auf 365, ist die Serie auf das Datum 365 Tage in der Zukunft oder auf maximal 365 tägliche Iterationen begrenzt. Das gleiche gilt für Wochen, Monate und Jahre.

#### Beispiele

##### Zeitlich
Beim Zeitlichenmodel kann bis zu einem bestimmten Datum Serientermine erstellt werden.
- Max. tägliche Serienwiederholung: 5 Tage
- Serie mit Startdatum 15.05.2023
- Es können nur Iterationen bis zum 20.05.2023 gemacht werden

##### Iteration
Beim Iterationsmodel kann bis zu einer bestimmten Anzahl, Serientermine erstellt werden.
- Max. tägliche Serienwiederholung: 5 Tage
- Serie mit Startdatum 15.05.2023
- Es können maximal 5 Iterationen täglich erstellt werden

## Serieninformationen
Bei den Serieneinstellungen kann angegeben werden, wie sich die Serie wiederholt. Dabei kann zwischen verschiedenen Arten gewählt werden, welche wiederum verschiedene Einstellungsmöglichkeiten haben:

#### Täglich

Falls eine Serie täglich stattfinden soll, kann dies hier eingestellt werden. Es kann angegeben werden, wie viele Tage jeweils zwischen den Buchungen liegen sollen oder ob der Termin grundsätzlich an allen Wochentagen stattfinden soll.

#### Wöchentlich

In diesem Bereich kann eingestellt werden, in welchem wöchentlichen Abstand und an welchen Wochentagen die Buchungen erstellt werden sollen. Der Wochentag, an welchem die Serie startet, ist dabei bereits vorselektiert und kann nicht verändert werden (das System gibt eine Fehlermeldung aus).


#### Monatlich

Bei der monatlichen Serie gibt es zwei Varianten zur Erstellung:

1. Am selben Datum:
Es kann eingestellt werden, dass jeweils an einem bestimmten Tag jedes X-ten Monats eine Buchung erstellt wird.

2. Am selben Tag:
Es kann eingestellt werden, dass die Buchung immer jeweils am X-ten Wochentag des X-ten Monats erstellt wird.

{{< imgproc Detailbuchung_Serieninformation_monatlich Resize "960x" >}}
Eingabe der Serieninformation zum Buchen von Ressourcen
{{< /imgproc >}}

Wenn die gewünschten Einstellungen vorgenommen wurden, kann auf den Button _Erstellen_ geklickt werden. Die Serienelemente werden dann gesucht und deren Verfügbarkeit direkt geprüft.

### Anzeige der Serienelemente

Nach dem Klicken auf den Button _Erstellen_ überprüft ROOMS die jeweiligen Serienelemente auf ihre Verfügbarkeit. Das Ergebnis wird in einer Liste aufgeführt.

{{< imgproc Detailbuchung_Serieninformation_Prüfstatus Resize "960x" >}}
Prüfstatus der Serienelemente nach dem Erstellen der Buchung
{{< /imgproc >}}

In der Liste existiert eine Spalte Prüfstatus. Falls dieser Status ein Warndreieck aufweist, wird dadurch angezeigt, dass die Ressource zu diesem Zeitpunkt besetzt ist. Dieses Serienelement kann nur durch Anwählen der Checkbox und anschliessendem Klicken des Buttons _Löschen_ aus der Serie entfernt werden. Klicken Sie auf das Stift Icon um die Ressource und die Buchung zu bearbeiten. Sie können für eine andere Ressource (einmalige Umbuchung auf eine andere Ressource) oder ein anderen Zeitraum (bei gleicher Ressource) wählen. Dies kann auch mit Serienelementen gemacht werden, welche grundsätzlich frei sind.

Klicken Sie auf das Stift Icon, um die Ressource zu bearbeiten. Sie sehen ein neues Fenster, in welchem Sie einen anderen Zeitraum oder eine andere Ressource wählen können. Sie sehen nur die zu diesem Zeitpunkt freien Ressourcen der gleichen Art.

{{< imgproc Detailbuchung_Prüfstatus_bearbeiten Resize "960x" >}}
Eine Buchung aus der Serienliste bearbeiten
{{< /imgproc >}}

Wählen Sie mittels des Datumspickers einen anderen Zeitraum für diese Reservation aus. Mit einem Klick auf den Button **+** der Ressource wählen Sie aus dem Standortbaum eine andere verfügbare Ressource der gleichen Art aus. Mit dem Button _Speichern_ prüft ROOMS die Angaben und speichert sie dementsprechend ab.

{{% alert title="Hinweis bei synchronisierten Exchange-Ressourcen" color="info" %}}
Wenn die Ressource mit einer Exchange-Raumressource synchronisiert wird, kann das Umbuchen einzelner Serientermine auf alternative Räume dazu führen, dass die Exchange-Ressource die gesamte Serie ablehnt. Grund: Die Termine, an denen die Ressource bereits belegt ist, werden von Exchange als Konflikte gewertet. Weitere Details und Konfigurationsmöglichkeiten unter [Exchange Ressource Sync — Buchungsrichtlinien](/betrieb/synchronisation/resourcesync/#buchungsrichtlinien-der-exchange-ressource-booking-policies).
{{% /alert %}}

### Serientermine ohne Raumbuchung

Bei synchronisierten Exchange-Ressourcen kann eine Besprechungsserie vollständig bestehen bleiben, obwohl nicht für jeden Termin ein Raum gebucht ist:

- **Buchungsfenster:** Erlaubt Exchange eine teilweise Annahme, werden nur Termine bis zum Ende des Raumbuchungsfensters mit einem Raum gebucht. Spätere Termine bleiben ohne Raum in der Serie erhalten und zählen weiterhin zur Anzahl Wiederholungen.
- **Konflikte:** Innerhalb der bekannten Exchange-Konfliktgrenzen können kollidierende Termine ohne Raumbuchung erhalten bleiben. Wird eine Grenze überschritten, müssen Sie die Zeit oder die Ressource ändern, bevor die Serie gespeichert werden kann.
- **Raumentfernung oder Annullierung nach Outlook-Änderung:** Wird der Raum eines einzelnen Serientermins im Add-In oder direkt in Outlook entfernt oder im Konfliktmodus **Cancel** abgelehnt, wird die Raumbuchung annulliert. Der Outlook-Termin bleibt ohne Raum mit der Serie verknüpft, auch wenn dies die letzte Raumbuchung der Serie war. Betrifft die Raumentfernung oder Ablehnung dagegen die ganze Serie und bleibt keine künftige Raumbuchung übrig, endet die Synchronisation. Vergangene Raumbuchungen allein halten sie nicht aufrecht. Die Add-In-Aktion **Raum entfernen (Serie)** hebt alle künftigen Raumbuchungen auf, auch in anderen Räumen.

{{% alert title="Raum für jeden Termin prüfen" color="warning" %}}
Ein vorhandener Serientermin bestätigt keine Raumbuchung. Termine ohne Raum belegen keinen Raum. Prüfen Sie die Hinweise und die Ressource für jeden Termin, bevor Sie die Serie bestätigen. Wählen Sie bei Bedarf einen anderen Raum, ändern Sie den Zeitraum oder verkürzen Sie die Serie. Ein späterer Regelabruf oder das Vorrücken des Buchungsfensters ergänzt fehlende Raumbuchungen nicht automatisch.
{{% /alert %}}

Einzelne Termine können später erneut auf eine verfügbare Ressource geprüft werden. Erst eine erfolgreiche Raumbuchung gibt dem Termin wieder einen Raum.

Ein erhaltener Termin ohne Raum ist keine eigenständig bearbeitbare Buchung. Ein direkter Aufruf in ROOMS kann zu einem anderen, gebuchten Termin der Serie führen. Prüfen Sie Datum und Raum, bevor Sie die geöffnete Buchung ändern. Um den raumlosen Termin erneut zu buchen, öffnen Sie ihn in Outlook und verwenden die Raumauswahl im quickROOMS-Add-In. Der Ablauf und die Grenzen sind unter [Termin ohne Raumbuchung öffnen oder erneut buchen]({{< relref "Betrieb/Synchronisation/Troubleshooting/_index.md#termin-ohne-raumbuchung-öffnen-oder-erneut-buchen" >}}) beschrieben.

Die Raumkosten-Vorschau lässt Termine ausserhalb des Raumbuchungsfensters ohne Raum aus. Details zu den Voraussetzungen und Grenzen finden Sie unter [Exchange Ressource Sync — Buchungsrichtlinien]({{< relref "Betrieb/Synchronisation/ResourceSync/_index.md#buchungsrichtlinien-der-exchange-ressource-booking-policies" >}}) und [Konfliktverhalten bei der Synchronisation]({{< relref "Betrieb/Synchronisation/Troubleshooting/_index.md#serien-raumbuchung-und-besprechung-unterscheiden" >}}).

## Bearbeiten einer Serie

Bei Bedarf kann eine Serie angepasst werden. Sollen bei einer Serie mit 5 Iterationen beispielsweise die letzten beiden Termine eine halbe Stunde früher beginnen, kann dies in folgenden Schritten eingegeben werden:

1.	Man geht im Kalender zum zweitletzten Termin, ab welchem die Änderung gelten soll.
2.	Mit Klick auf das **+**-Icon öffnet sich ein Fenster und man klickt den Button **Bearbeiten**.
3.	Aktivieren der Checkbox **Auf nachfolgende Serieneinträge übernehmen** unten in der Ansicht.
4.	Durch Eingabe der gewünschten Startzeit, Reservation um eine halbe Stunde vorziehen. Bestätigung durch grünes Häkchen erfolgt.
5.	Klick auf **Buchung abschliessen**.
6.	Seite mit Zusammenfassung wird ausgegeben, darauf ist die Änderung der Zeiten für die beiden letzten Termine ersichtlich.
7.	Klick auf **Buchung bestätigen**. Die Teilnehmer der Serie erhalten für die bearbeiteten Termine zuerst einzelne Absagen und danach für den bearbeiteten Teil der Serie eine einzelne neue Einladung.

Die Checkbox _Auf nachfolgende Serieneinträge übernehmen_ ist nur im Bearbeitungsmodus vorhanden. Die Änderung beginnt beim geöffneten Termin; davor liegende Termine bleiben mit ihren Angaben, Bestellungen und Preisen unverändert. Prüfen Sie in der Zusammenfassung, welche folgenden Termine tatsächlich mitgehen, unverändert bleiben oder annulliert werden. Ein Konflikt am neuen Tag kann die Annullierung eines betroffenen Termins auslösen. Frühere Termine einer geteilten Serie behalten ihr eigenes Muster.

### Catering & Service bei Serienbearbeitung

Beim Hinzufügen eines neuen Datums zu einer bestehenden Serie oder beim Bearbeiten mit aktivierter Checkbox _Auf nachfolgende Serieneinträge übernehmen_ werden die Catering-&-Service-Bestellungen auf die neuen beziehungsweise betroffenen Serientermine übertragen, soweit sie dort lieferbar sind. Die Zusammenfassung nennt entfallende Positionen und Paketbestandteile. Prüfen Sie diese vor dem Bestätigen sowie die verbleibenden Mengen, Rabatte und Preise danach. Das Entfernen eines Paketbestandteils überträgt nur die tatsächlich entfernte Auswahl; ein abweichend bestelltes Paket an einem anderen Termin ist nicht automatisch dieselbe Bestellung.

{{% alert color="info" %}}
Die Quelle der Catering & Service Artikel ist immer der Termin, über den die Serie geöffnet bzw. bearbeitet wird — nicht zwingend der erste Termin der Serie. Hat der geöffnete Termin keine Catering & Service Artikel, werden auch die neuen Termine ohne Artikel erstellt.
{{% /alert %}}

### Warnmeldung: Serie neu erstellen und aufteilen

Bei bestimmten Änderungen an einer Serie zeigt ROOMS folgende Warnmeldung an:

{{% alert color="warning" %}}
Achtung! Sie haben Änderungen an der Serie vorgenommen, bei denen es notwendig ist, die Serie neu zu erstellen und ggf. in zwei Teile aufzuteilen.
{{% /alert %}}

Diese Meldung ist ein **erwartetes Verhalten** und erscheint, wenn ROOMS die bestehende Serie nicht einfach aktualisieren kann, sondern sie intern neu aufbauen muss. Es gibt keine Limitierung bezüglich der Anzahl Termine — die Meldung wird ausschliesslich durch die **Art der Änderung** ausgelöst.

#### Wann erscheint die Meldung?

Die Warnmeldung wird in folgenden Fällen ausgelöst:

1. **Änderung des Wiederholungsmusters**: Wenn der Serientyp (täglich, wöchentlich, monatlich) oder die Wiederholungseinstellungen (z.B. anderer Wochentag, anderes Intervall) geändert werden, muss die Serie **immer** neu erstellt werden.

2. **Änderung sync-relevanter Felder bei synchronisierten Serien**: Wenn die Serie mit Exchange/Outlook synchronisiert wird und Felder wie Startzeit, Endzeit oder Teilnehmer geändert werden — aber **nicht alle** zukünftigen Termine betroffen sind — muss die Serie aufgeteilt werden.

#### Was passiert bei der Aufteilung?

Wenn die Meldung bestätigt wird, teilt ROOMS die Serie in **zwei Teile** auf:

{{< bootstrap-table "table table-striped" >}}
| Teil | Inhalt |
|------|--------|
| **Originalserie** | Enthält alle Termine **vor** dem bearbeiteten Termin (unverändert) |
| **Neue Serie** | Enthält den bearbeiteten Termin und alle **nachfolgenden** Termine (mit den neuen Einstellungen) |
{{< /bootstrap-table >}}

Beide Serien bleiben intern miteinander verknüpft.

#### Auswirkungen bei aktivierter Synchronisation

Wenn die Serie mit Exchange/Outlook synchronisiert wird, hat die Aufteilung folgende Auswirkungen auf die Teilnehmer:

- **Absagen** für die Termine, die in die neue Serie verschoben werden
- **Neue Einladungen** für dieselben Termine als Teil der neuen Serie

Dies ist technisch bedingt, da Exchange eine geteilte Serie als zwei separate Serien behandelt.

#### Wie kann die Meldung vermieden werden?

- **Einzelne Termine bearbeiten**: Wenn nur ein bestimmter Termin angepasst werden soll, diesen ohne die Checkbox _Auf nachfolgende Serieneinträge übernehmen_ bearbeiten. Einzeländerungen lösen keine Aufteilung aus.
- **Alle Termine gleichzeitig ändern**: Wenn die Änderung für **alle** zukünftigen Termine gilt, kann ROOMS die Serie in bestimmten Fällen direkt aktualisieren, ohne sie aufzuteilen.

## Zeitzone für Serienbuchungen

Als Standard wird immer die Zeitzone des Organisators verwendet wenn Serienelemente erstellt werden. Dies ist notwendig damit die Serie bei der Synchronisation mit der Exchange Mailbox des Oranisators keine Ausnahmen generiert.

Dieses Standardverhalten kann ab der Version `4.7.2107` überschrieben werden:

- Einstellungen -- System -- Globale Parameter -- Serie creation timezone adjustable -- auf `True` setzen

Bei der Serienerstellung erscheint nun ein Dropdown, bei welchem ausgewählt werden kann, welche Zeitzone als Berechnungsgrundlage genutzt werden soll.


Zudem kann in den Profileinstellungen einer Person im Tab `Stammdaten` kann die Standard Zeitzonen Quelle definiert werden.


### Berechnungsbeispiel

Da die Auswirkungen dieser Einstellung schnell komplex werden im folgenden ein Beispiel:

Gegeben ist folgende tägliche Serie vom 2023-10-27 - 2023-11-06

- Ersteller   TZ: (UTC+02:00): Amsterdam, Berlin, Bern, Rome, Stockholm, Vienna
  - Winterzeitumstellung am: Sun, Oct 29, 2023
- Organisator TZ: (UTC-04:00): Eastern Time (US & Canada)
  - Winterzeitumstellung am: Sun, Nov 5, 2023
- Ressource   TZ: (UTC+01:00): Dublin, Edinburgh, Lisbon, London
  - Winterzeitumstellung am : Sun, Oct 29, 2023

#### Zeitzonen Quelle: Organisator

{{% alert %}}
Wenn diese Serie synchronisiert wird, werden keine Ausnahmen erstellt. Alle Ereignisse sind Standardereignisse.
{{% /alert %}}

{{< bootstrap-table "table table-striped" >}}
| Date        | UTC in Database       | Creator Time      | Organizer Time    | Resource Time     |
|-------------|-----------------------|-------------------|-------------------|-------------------|
| 2023-10-27  | 13:00:00 (UTC+00:00)  | 15:00 (UTC+02:00) | 09:00 (UTC-04:00) | 14:00 (UTC+01:00) |
| 2023-10-28  | 13:00:00 (UTC+00:00)  | 15:00 (UTC+02:00) | 09:00 (UTC-04:00) | 14:00 (UTC+01:00) |
| 2023-10-29  | 13:00:00 (UTC+00:00)  | 14:00 (UTC+01:00) | 09:00 (UTC-04:00) | 13:00 (UTC+00:00) |
| 2023-10-30  | 13:00:00 (UTC+00:00)  | 14:00 (UTC+01:00) | 09:00 (UTC-04:00) | 13:00 (UTC+00:00) |
| 2023-10-31  | 13:00:00 (UTC+00:00)  | 14:00 (UTC+01:00) | 09:00 (UTC-04:00) | 13:00 (UTC+00:00) |
| 2023-11-01  | 13:00:00 (UTC+00:00)  | 14:00 (UTC+01:00) | 09:00 (UTC-04:00) | 13:00 (UTC+00:00) |
| 2023-11-02  | 13:00:00 (UTC+00:00)  | 14:00 (UTC+01:00) | 09:00 (UTC-04:00) | 13:00 (UTC+00:00) |
| 2023-11-03  | 13:00:00 (UTC+00:00)  | 14:00 (UTC+01:00) | 09:00 (UTC-04:00) | 13:00 (UTC+00:00) |
| 2023-11-04  | 13:00:00 (UTC+00:00)  | 14:00 (UTC+01:00) | 09:00 (UTC-04:00) | 13:00 (UTC+00:00) |
| 2023-11-05  | 14:00:00 (UTC+00:00)  | 15:00 (UTC+01:00) | 09:00 (UTC-05:00) | 14:00 (UTC+00:00) |
| 2023-11-06  | 14:00:00 (UTC+00:00)  | 15:00 (UTC+01:00) | 09:00 (UTC-05:00) | 14:00 (UTC+00:00) |
{{< /bootstrap-table >}}

#### Zeitzonen Quelle: Ersteller

{{% alert %}}
Wenn diese Serie synchronisiert wird, werden `7 Ausnahmen` erstellt. In diesem Beispiel sind nur 4 Ereignisse Standardereignisse.
{{% /alert %}}

{{< bootstrap-table "table table-striped" >}}
| Date        | UTC in Databse        | Creator Time      | Organizer Time                                      | Resource Time     |
|-------------|-----------------------|-------------------|-----------------------------------------------------|-------------------|
| 2023-10-27  | 07:00:00 (UTC+00:00)  | 09:00 (UTC+02:00) | 03:00 (UTC-04:00)                                   | 08:00 (UTC+01:00) |
| 2023-10-28  | 07:00:00 (UTC+00:00)  | 09:00 (UTC+02:00) | 03:00 (UTC-04:00)                                   | 08:00 (UTC+01:00) |
| 2023-10-29  | 08:00:00 (UTC+00:00)  | 09:00 (UTC+01:00) | **04:00 (UTC-04:00)** | 08:00 (UTC+00:00) |
| 2023-10-30  | 08:00:00 (UTC+00:00)  | 09:00 (UTC+01:00) | **04:00 (UTC-04:00)** | 08:00 (UTC+00:00) |
| 2023-10-31  | 08:00:00 (UTC+00:00)  | 09:00 (UTC+01:00) | **04:00 (UTC-04:00)** | 08:00 (UTC+00:00) |
| 2023-11-01  | 08:00:00 (UTC+00:00)  | 09:00 (UTC+01:00) | **04:00 (UTC-04:00)** | 08:00 (UTC+00:00) |
| 2023-11-02  | 08:00:00 (UTC+00:00)  | 09:00 (UTC+01:00) | **04:00 (UTC-04:00)** | 08:00 (UTC+00:00) |
| 2023-11-03  | 08:00:00 (UTC+00:00)  | 09:00 (UTC+01:00) | **04:00 (UTC-04:00)** | 08:00 (UTC+00:00) |
| 2023-11-04  | 08:00:00 (UTC+00:00)  | 09:00 (UTC+01:00) | **04:00 (UTC-04:00)** | 08:00 (UTC+00:00) |
| 2023-11-05  | 08:00:00 (UTC+00:00)  | 09:00 (UTC+01:00) | 03:00 (UTC-05:00)                                   | 08:00 (UTC+00:00) |
| 2023-11-06  | 08:00:00 (UTC+00:00)  | 09:00 (UTC+01:00) | 03:00 (UTC-05:00)                                   | 08:00 (UTC+00:00) |
{{< /bootstrap-table >}}

#### Zeitzonen Quelle: Standort

{{% alert %}}
Wenn diese Serie synchronisiert wird, werden `7 Ausnahmen` erstellt. In diesem Beispiel sind nur 4 Ereignisse Standardereignisse.
{{% /alert %}}

{{< bootstrap-table "table table-striped" >}}
| Date        | UTC in Database       | Creator Time      | Organizer Time                                      | Resource Time     |
|-------------|-----------------------|-------------------|-----------------------------------------------------|-------------------|
| 2023-10-27  | 08:00:00 (UTC+00:00)  | 10:00 (UTC+02:00) | 04:00 (UTC-04:00)                                   | 09:00 (UTC+01:00) |
| 2023-10-28  | 08:00:00 (UTC+00:00)  | 10:00 (UTC+02:00) | 04:00 (UTC-04:00)                                   | 09:00 (UTC+01:00) |
| 2023-10-29  | 09:00:00 (UTC+00:00)  | 10:00 (UTC+01:00) | **05:00 (UTC-04:00)** | 09:00 (UTC+00:00) |
| 2023-10-30  | 09:00:00 (UTC+00:00)  | 10:00 (UTC+01:00) | **05:00 (UTC-04:00)** | 09:00 (UTC+00:00) |
| 2023-10-31  | 09:00:00 (UTC+00:00)  | 10:00 (UTC+01:00) | **05:00 (UTC-04:00)** | 09:00 (UTC+00:00) |
| 2023-11-01  | 09:00:00 (UTC+00:00)  | 10:00 (UTC+01:00) | **05:00 (UTC-04:00)** | 09:00 (UTC+00:00) |
| 2023-11-02  | 09:00:00 (UTC+00:00)  | 10:00 (UTC+01:00) | **05:00 (UTC-04:00)** | 09:00 (UTC+00:00) |
| 2023-11-03  | 09:00:00 (UTC+00:00)  | 10:00 (UTC+01:00) | **05:00 (UTC-04:00)** | 09:00 (UTC+00:00) |
| 2023-11-04  | 09:00:00 (UTC+00:00)  | 10:00 (UTC+01:00) | **05:00 (UTC-04:00)** | 09:00 (UTC+00:00) |
| 2023-11-05  | 09:00:00 (UTC+00:00)  | 10:00 (UTC+01:00) | 04:00 (UTC-05:00)                                   | 09:00 (UTC+00:00) |
| 2023-11-06  | 09:00:00 (UTC+00:00)  | 10:00 (UTC+01:00) | 04:00 (UTC-05:00)                                   | 09:00 (UTC+00:00) |
{{< /bootstrap-table >}}