---
title: "Weitere Funktionen"
linkTitle: "Weitere Funktionen"
weight: 300
description: 'Im Folgenden werden die Schaltflächen und deren Funktion beschrieben, die am unteren Rand des Anzeigenbereichs angegliedert sind.'
---
Aktivieren Sie eine oder mehrere Checkboxen am Anfang einer Zeile, werden die Schaltflächen am unteren Rand des Anzeigenbereichs aktiviert.

{{< imgproc List_BG_Anzeige_weitFkt_aktSchalt_beschriftet Resize "960x" >}}
Ist eine Buchung ausgewählt, werden die Schaltflächen aktiviert
{{< /imgproc >}}

## Schaltflächen

### Anlass erstellen

Über die Schaltfläche _Anlass erstellen_ öffnet sich die Eingabemaske zur Schnellbuchung für Anlässe. Sie können nun einen Anlass erstellen, dem die ausgewählte Buchung zugeordnet wird.

{{< imgproc List_BG_Anzeige_weitFkt_AnlErst_beschriftet Resize "960x" >}}
Über die Schaltfläche "Anlass erstellen" öffnet sich das Fenster für die Schnellbuchung eines Anlasses
{{< /imgproc >}}

Eine genaue Beschreibung zum Erstellen eines Anlasses  finden Sie im Kapitel [Anlass erstellen](/3vrooms/listen/anlaessesuchen/anlasserstellen/).

### Bearbeiten

Über "Bearbeiten" kommen Sie auf die Eingabemaske der Detailbuchung. Dort können Sie die Buchung bearbeiten und ändern.


  Eine genaue Beschreibung der Eingabemaske finden sie im Kapitel [Buchung erstellen](/3vrooms/buchen/buchungerstellen/)

### Freigeben

Die Schaltfläche "Freigeben" bezieht sich nur auf laufende Buchungen. Markieren Sie eine laufende Buchung und klicken Sie auf "Freigeben", um die Buchung zu beenden. Es erscheint ein Dialogfenster mit der Überschrift "Massenfreigabe". Dieser Titel bezieht sich auf die Möglichkeit, mehrere laufende Buchungen zu markieren und in einem Zug freizugeben.
Die Nachlaufzeit wird ebenfalls freigeben. Die Belegungsdauer wird minutengenau hinterlegt.

{{< imgproc List_BG_Anzeige_weitFkt_freigeb_beschriftet Resize "960x" >}}
Dialogfenster zur Schaltfläche "Freigeben"
{{< /imgproc >}}

### Terminieren

Die Schaltfläche _Terminieren_ bezieht sich nur auf eine laufende Buchungen. Markieren Sie ein laufende Buchung und klicken Sie auf _Terminieren_, um die Buchung zu beenden. Es erscheint ein Dialogfenster mit der Überschrift _Massenterminierung_. Dieser Titel bezieht sich auf die Möglichkeit, mehrere laufende Buchungen zu markieren und in einem Zug zu terminieren.
Die Nachlaufzeit bleibt in diesem Fall bestehen. Die Buchungsdauer wird minutengenau gespeichert.


### Annullieren

Über die Schaltfläche _Annullieren_ löschen Sie eine Buchung aus dem Kalender. Die Buchung bleibt jedoch über die Suchfunktionen einsehbar.
Markieren Sie ein Buchung und klicken Sie auf _Annullieren_, um die Buchung zu löschen. Dabei können Stornierungskosten anfallen. Die Buchung wird dabei aus dem Kalender gelöscht, kann jedoch weiterhin über die Suchfunktionen aufgerufen werden.
Es erscheint ein Dialogfenster mit der Überschrift _Massenannullierung_. Dieser Titel bezieht sich auf die Möglichkeit mehrere Buchungen zu markieren und in einem Zug zu annullieren.

Annullieren Sie eine einzelne Buchung über das Symbol in der Liste oder in der Detailansicht, zeigt der Dialog bei ausreichender Berechtigung und bestehender Zahlung zusätzlich die Auswahl **Verrechnung**. Damit legen Sie fest, wie ROOMS die Kosten der annullierten Buchung behandelt:

{{< bootstrap-table "table table-striped" >}}
| Option | Bedeutung |
|--------|-----------|
| Annulierungskosten verrechnen | ROOMS verrechnet die definierten Annullationskosten. Diese Option ist vorausgewählt, wenn Annullationskosten vorhanden sind. |
| Alle Kosten verrechnen | ROOMS verrechnet alle bestehenden Kosten der Buchung. |
| Keine Kosten verrechnen | ROOMS annulliert die Buchung ohne Kostenverrechnung. |
{{< /bootstrap-table >}}

Die Auswahl erscheint nur für Benutzer mit dem globalen Recht `KostenuebersichtEditieren`. Ohne dieses Recht wird die Buchung mit der Standardlogik annulliert.

{{% alert title="Hinweis" color="info" %}}
Die Verrechnungsoptionen stehen auch beim Annullieren einer Serie zur Verfügung. Bei Serien berücksichtigt ROOMS die zukünftigen Reservationen der Serie.
Vorauszahlungen über eine Zahlungsverbindung sind von der Serienannullierung ausgeschlossen; siehe den folgenden Abschnitt.
{{% /alert %}}

{{< imgproc List_BG_Anzeige_weitFkt_ann_beschriftet Resize "960x" >}}
Dialogfenster zur Schaltfläche _Annullieren_
{{< /imgproc >}}

#### Vorauszahlung über eine Zahlungsverbindung erstatten

Diese Anleitung gilt für eine definitive Buchung mit einer als bezahlt gespeicherten Vorauszahlung über eine Zahlungsverbindung. Dafür steht **Zahlungsanbieter (Simulator)** zur Verfügung; er bewegt **kein echtes Geld**. Dies ist keine Anleitung für die bestehende Saferpay-Anbindung oder für das Bezahlen beim Buchen. Rechnungs- und Kostenstellenzahlungen sind davon getrennt.

Sie benötigen das für die Buchung geltende Recht **Darf Reservationen und Serien annullieren (eigene)** beziehungsweise **Darf Reservationen und Serien annullieren (fremde)**. Weitere Buchungsrechte und Einschränkungen gelten weiterhin. Die Einrichtung **Zahlungen in Cordivo** für Rechnungen und Kostenstellen ist für diese Erstattung nicht erforderlich.

1. Öffnen Sie die betreffende Buchung und prüfen Sie Buchungsnummer, Ressource und Termin. Annullieren Sie auch einen Serientermin **einzeln**.
2. Verwenden Sie das **Annullieren**-Symbol in der Buchungszeile oder **Annullieren** in der Detailansicht. Im Buchungsfenster von Kalender und Plan wählen Sie die einzelne Aktion **Annullieren**, nicht **Serie annullieren**. Die untere Schaltfläche nach einer Checkbox-Auswahl führt dagegen zur Massenannullierung, auch bei nur einer ausgewählten Buchung.
3. Prüfen Sie im Dialog die Kosten, den Kommentar und die gewünschte Annullationsmail. Bestätigen Sie erst danach **Annullieren**. ROOMS fordert zuerst die Erstattung an und speichert die Annullierung erst nach deren Bestätigung.
4. Prüfen Sie die Rückmeldung und laden Sie den gespeicherten Buchungsstand neu. Eine gestartete oder bereits bestätigte Erstattung allein bedeutet nicht, dass die Buchung annulliert und der Raum frei ist.

Bei Erfolg nennt die Rückmeldung die Erstattung und den Verbindungsnamen. Den Betrag sehen Sie mit **Darf Kosten sehen** (ID 154); ohne dieses Recht nennt die Meldung die Zahlung ohne Betrag. Ohne Zugriff auf die Zahlungsdetails kann statt des Verbindungsnamens der Anbietername erscheinen.

| Rückmeldung | Nächste Aktion |
| --- | --- |
| **Erstattung abgelehnt** | Die Buchung bleibt bestehen, es wurde nichts erstattet. Prüfen Sie den angezeigten Grund des Anbieters. |
| **Keine eindeutige Antwort / Erstattung offen** | Die Buchung bleibt bestehen. Prüfen Sie den aktuellen Stand. Ein erneutes einzelnes **Annullieren** klärt dieselbe Erstattung, ohne sie doppelt auszuführen. |
| **Erstattung läuft bereits** | Warten Sie ab und laden Sie den Buchungsstand neu, bevor Sie die Aktion wiederholen. |
| **Erstattet, aber noch nicht annulliert** | Nennt die Meldung ausdrücklich das erneute **Annullieren** als Abschluss, führen Sie es einzeln aus. Es schliesst die Annullierung ohne weitere Erstattung ab. |
| **Erstattet, Buchung inzwischen geändert** | Die Buchung bleibt bestehen und gesperrt. Wiederholtes Annullieren löst diesen Fall nicht; ziehen Sie den Support bei. |
| **Nicht gesendet oder Zahlung nicht eindeutig zuordenbar** | Die Buchung bleibt bestehen. Lassen Sie die Administration Zahlung und Verbindung prüfen. Ändern Sie das Verbindungskonto nicht als Wiederholungsversuch. |

{{% alert title="Nur einzeln annullieren; offene Erstattung nicht umgehen" color="warning" %}}
Massen- und Serienannullierung, **No Show**, ein Wechsel auf einen annullierten Status im Bearbeitungsformular und eine Annullierung über den Kalenderabgleich erstatten solche Zahlungen nicht und werden für diese Buchungen abgewiesen. Enthält ein zu stornierender Anlass eine betroffene Buchung, verlangt ROOMS deren einzelne Annullierung zuerst. Prüfen Sie danach den Anlass erneut. Bei einer Massenaktion prüfen Sie den Bericht je Buchung; andere ausgewählte Buchungen können bereits verarbeitet sein.

Bei einer offenen Erstattung beziehungsweise noch offenen Annullierung schützt die Speicherprüfung im alten ROOMS die betroffenen Buchungen auch bei Hintergrund- und Sonderaktionen vor Änderungen und Löschen. Verwenden Sie weder einen anderen Status noch Löschen, No-show oder eine Änderung in Outlook als Ersatz. Externe Eingriffe in die gespeicherten Buchungsdaten können dennoch eine bestätigte Erstattung ohne abgeschlossene Annullierung zurücklassen; dann benötigen Sie den Support.
{{% /alert %}}

Alternativ verwenden Sie die [Erstattungs- und Abschlussaktionen in cordivo]({{< relref "3VROOMS-Module/PlaceMe/_index.md#vorausbezahlte-buchung-annullieren-und-erstatten" >}}). Die Administration prüft die Anfragen unter [Integrationen → Verbindung → Verlauf]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Integrationen/_index.md#zahlungsverbindung-und-erstattungen-prüfen" >}}). Im Outlook-Add-In erscheint keine eigene Erstattungsbestätigung; prüfen Sie den Buchungs- und Zahlungsstand in ROOMS beziehungsweise cordivo.

### Aktualisieren

Sie können eine oder mehrere Buchungen aktualisieren und Änderungen, die evtl. von einer anderen Person zeitgleich vorgenommen wurden, abzurufen.
Markieren Sie eine oder mehrere Buchungen und klicken Sie auf die Schaltfläche _Aktualisieren_, woraufhin sich ein Dialogfenster öffnet. Hier können Sie auswählen, ob Sie nur die selektierten Buchungen aktualisieren möchten oder die gesamte angezeigte Liste.

{{< imgproc List_BG_Anzeige_weitFkt_Akt_beschriftet Resize "960x" >}}
Dialogfenster zur Schaltfläche "Aktualisieren"
{{< /imgproc >}}

Im Actionpanel werden Sie benachrichtigt, wenn die Aktualisierung abgeschlossen ist.

