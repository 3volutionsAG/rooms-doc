---
title: "Suchmaske"
linkTitle: "Suchmaske"
weight: 10
description: 'Über diese Suchmaske finden Sie gebuchte Catering & Services anhand von Dienstleistenden und Angeboten.'
---
Um geordertes Catering oder gebuchten Service zu finden, navigieren Sie im Sidepanel auf das Subpanel mit dem Namen _Catering & Services_. Dadurch öffnet sich die Suchmaske.

{{< imgproc List_CS_Such Resize "320x" >}}
Suchmaske für Catering & Service im Sidepanel
{{< /imgproc >}}

Folgende Tabelle erläutert die Eingabefelder:

{{< bootstrap-table "table table-striped" >}}
|Feld|Funktion|
|---|---|
|Datum/Zeit| Datum/Uhrzeit der bestellten Dienstleistung |
|Standort| Standort, an dem die Dienstleistung ausgeführt wird </p|
|Dienstleistende|Bezeichnung der Dienstleistenden|
|Angebotszone|Gespeicherte Zonenbezeichnung einer bestehenden Bestellung; keine Auswahl der aktuellen Verfügbarkeitsregel. Für aktuelle Angebote suchen Sie nach Dienstleister und Angebot.|
|Angebotskategorie|Gruppierung von Angeboten aller Dienstleister, z.B. Getränke, Snacks,...|
|Angebot|spezifisches Angebot eines Dienstleisters|
|Status|Status über die Schnellauswahl wählen|
{{< /bootstrap-table >}}

---

Erläuterung der einzelnen Buchungsstatus:

{{< bootstrap-table "table table-striped" >}}
|Status|Bedeutung|
|---|---|
|Alle / keine auswählen|Die Suche berücksichtigt jeden/keinen Status|
|Annulliert|gelöschte und abgesagte Buchungen|
|Besetzt (definitiv)|Die Buchung wurde bestätigt und ist verbindlich|
|Besetzt (provisorisch)|Eine Buchung wurde erstellt, muss jedoch entsprechend dem hinterlegten Workflow noch bestätigt werden.|
|Besetzt (System)|Eine Buchung wird gerade erstellt. Der Zeitraum wird vom System geblockt, damit keine Doppelbuchungen generiert werden.|
|Besetzt (Temporär)|Eine Buchung wurde erstellt und muss entsprechend dem hinterlegten Workflow bestätigt werden. Ohne Bestätigung innerhalb der eingerichteten Frist wird sie automatisch annulliert und bleibt mit ihrem Verlauf erhalten. Beachten Sie die [Grenzen der automatischen Verarbeitung]({{< relref "3VROOMS/Einstellungen/BasisdatenfuerRessourcen/Status/_index.md#temporäre-buchungen" >}}).|
{{< /bootstrap-table >}}

---
