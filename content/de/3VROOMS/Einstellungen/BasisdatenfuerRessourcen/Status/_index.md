---
title: "Status"
linkTitle: "Status"
weight: 2
description: 'In diesem Bereich sehen Sie den Status der Basisdaten für die Ressourcen ein.'
---

## Allgemeine Informationen
Es gibt drei Arten von Status: Zustand einer Ressource, Systemstatus und frei definierbare Status auf Reservationen

Sie können die Bezeichnung und ein Symbol für den Status definieren. Farben verwalten Sie zentral über [Buchungsfarbregeln in PlaceMe]({{< relref "3VROOMS-Module/PlaceMe/Farben/_index.md" >}}). Für eine statusabhängige Farbe verwenden Sie dort die Bedingung **Buchungsstatus**.
Die bereits bestehenden Status können Sie pro Ressource aktivieren und die Reihenfolge definieren.

{{< imgproc Status_einsehen Resize "1280x" >}}
Abbildung s: Status der Basisdaten einsehen
{{< /imgproc >}}

## Ansicht der Status Information
Im View Modus sehen Sie einen Baum mit den zur Verfügung stehenden Status Meldungen.

Klicken Sie auf einen Status, sehen Sie neben der Bezeichnung mehrere Symbole. (Abbildung sa)

{{< imgproc Status_bearbeiten Resize "1280x" >}}
Abbildung sa: Status Ansicht der Informationen
{{< /imgproc >}}

Die Symbole haben folgende Bedeutung:

* Auge: Informationen ansehen
* Stift: Status bearbeiten
* Plus: Individuellen Status hinzufügen
* Papierkorb: Status löschen

Ein Systemstatus ist vom System vorgegeben und kann NIEMALS gelöscht werden.

### Mögliche Zustände einer Ressource
Folgende Zustände einer Ressource gibt es:

* Frei
* Gesperrt
* Besetzt (Besetzt wird als Reservationsstatus behandelt)

#### Haupt Reservations-Status
Folgende Haupt Reservation-Status gibt es (System, bzw. Workflow Status)

* Besetzt (System)
* Besetzt Provisorisch
* Besetzt Temporär
* Besetzt Definitiv
* Annulliert
* Slot definiert
* Slot publiziert

### Temporäre Buchungen

Eine temporäre Buchung hält eine Ressource bis zu ihrer eingerichteten Bestätigungsfrist. Ohne fristgerechte Bestätigung annulliert die Hintergrundverarbeitung die Buchung, sofern sie für die automatische Verarbeitung zugelassen ist. Die Buchung bleibt mit dem Status **Annulliert** und ihrem Verlauf erhalten und kann entsprechend den Suchfiltern und Leserechten gefunden und ausgewertet werden. In cordivo nennt der Verlauf den **Service User**. Ohne eingerichtete Frist läuft die Buchung nicht automatisch ab.

Bei einer Serie verarbeitet die automatische Annullation jeden fälligen Termin einzeln. Andere Termine bleiben bestehen. Bei eingerichtetem Exchange-Abgleich wird die Entfernung des verknüpften Outlook-Vorkommens veranlasst, sofern kein Rückabgleich aussteht. Auch Anlass- und Lektionsbuchungen sowie eigenständig gebuchtes mobiles Equipment und Buchungen mit Teams-Meeting können nach ihrer Frist verarbeitet werden. Nicht für diese Verarbeitung eingerichtete Buchungen mit Zahlung und Buchungen aus persönlichen Ressourcenzuteilungen bleiben ausgeschlossen. Rechnungs- und Kostenstellenzahlungen können bei passender Einrichtung von **Zahlungen in Cordivo** für den Ressourcentyp nachgeführt werden; beim Ablauf gelten die [Zahlungsfolgen einer Annullierung]({{< relref "3VROOMS-Module/PlaceMe/_index.md#buchungen-mit-rechnung-oder-kostenstellenzahlung" >}}). Eine angezeigte Ablaufzeit bestätigt keine erfolgte Freigabe. Prüfen Sie nach dem Ablauf den gespeicherten Status und die Ressourcenbelegung sowie gegebenenfalls Kalender und Teams-Meeting. Bleibt die Buchung temporär, ziehen Sie den Support bei.

### Status ansehen
Klicken Sie auf das Icon "Auge": Sie können hier die gespeicherten Informationen zum Status ansehen und über den untenstehenden Button "bearbeiten" auch bearbeiten.

### Status bearbeiten
Klicken Sie auf das Stift Icon, können Sie die bestehenden Informationen zum Status bearbeiten. Es öffnet sich dazu ein neues Feld.

Speichern Sie Ihre geänderten Angaben über den untenstehenden Button "speichern".

### Individuellen Status hinzufügen
Sie können diese nur bei Besetzt (system, provisorisch, temporär, definitiv) anhängen.
Klicken Sie auf das Plus Zeichen, um einen Status hinzuzufügen. Es öffnet sich ein neues Fenster. Hier geben Sie folgende Informationen ein:
* Bezeichnung
* Symbol
* Identifikationsnummer
* Jobmanager Workflow

Füllen Sie die Pflichtangaben wie **Bezeichnung** aus und speichern Sie den Status. Prüfen Sie anschliessend die Buchungsfarbregeln, wenn dieser Status eine bestimmte Farbe erhalten soll. Vorlauf- und Nachlaufzeiten im klassischen Kalender verwenden eine aus der Buchungsfarbe abgeleitete Darstellung.

Beispiele von bekannte individuelle Status, welche an einem System Status angehängt werden können.
* Kunde im Raum
* Kundenberater avisiert
* Kundenberater im Raum
* Reinigung

Den hinzugefügten Status sehen Sie in der Übersicht. Über das kleine Plus Zeichen am System Status können Sie diesen aufklappen.
