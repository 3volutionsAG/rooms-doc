---
title: "Catering & Services"
linkTitle: "Catering & Services"
weight: 50
description: ''
---

Im Bereich `Catering & Services` können Angebote der Reservation hinzugefügt werden. Die Angebote können durch verschiedene Dienstleister zur Verfügung gestellt werden und können sehr unterschiedlich sein. Ein häufiges Beispiel ist das Catering, bei dem Essen und Getränke bereitgestellt werden.

Die [Verfügbarkeitsregeln]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/CateringServices/_index.md#verfügbarkeit-mit-regeln-festlegen" >}}) bestimmen Angebot, Ort, Personengruppen, Lieferzeit und Bestellfrist. Ohne passende Regel lässt sich nichts bestellen. Sie benötigen die üblichen Buchungs- beziehungsweise Bearbeitungsrechte; die Bestellbarkeit wird durch die Regeln festgelegt. Ohne abweichende Liefer- oder Abholzeit gelten Buchungsbeginn beziehungsweise Buchungsende.

{{< imgproc Detailbuchung_Catering_Service Resize "960x" >}}
Bestellung im Reiter Catering & Services
{{< /imgproc >}}

### Einzelbestellung

Mit einem Klick auf den Button `+` öffnet sich das Fenster zur Auswahl der verfügbaren Dienstleistungen. Daneben kann die Anzahl dieser Dienstleistung angegeben werden. Zusätzlich kann dem Dienstleister durche den Button `@` eine Notiz hinterlegt werden.

Die gewählte Dienstleistung erscheint nun in der Liste und die Kosten werden aufgerechnet. Wie in den meisten Listen in ROOMS ist es nun möglich, mittels Auswahl der Dienstleistung mit der Checkbox und anschliessendem Klick auf den Button `Bestellung entfernen` die gewählte Dienstleistung zu entfernen. Zusätzlich können die Mengen direkt in der Liste aktualisiert werden. Zum Aktualisieren der Kosten kann auf den Button `Menge aktualisieren` geklickt werden. Die Gesamtkosten der gewählten Dienstleistungen werden unterhalb der Liste dargestellt.

Bei überschreibbaren Angeboten dürfen Sie Bezeichnung und Preis nur mit **Angebot beim Bestellen ändern** (113) und innerhalb der geltenden Änderungsfrist beziehungsweise mit zusätzlichem Recht **Ohne Bestellfrist** (96) anpassen. Nach Ablauf der Frist zählt das Recht **Ohne Bestellfrist** (96) der Person, die tatsächlich ändert, nicht das der vertretenen Person. Beachten Sie die angebotenen Aktionen; ein Sonderrecht ersetzt keine passende Orts- oder Personenregel und erlaubt keine Onlinebestellung **Nur auf Anfrage**.

### Paketbestellung

Mit derselben Funktionalität, welche oben im Bereich der Einzelbestellungen definiert wurde, können auch gebündelte Paket-Angebote bestellt werden. Dabei handelt es sich um Zusammenstellungen, wie beispielsweise Lunch-Pakete, welche durch den Dienstleister selbst definiert wird. Diese können folgendermassen ausgewählt und definiert werden:

Die Pakete können entweder vollständig gebucht werden, es besteht jedoch auch die Möglichkeit einzelne Produkte / Positionen aus dem Paket zu entfernen. Dazu muss lediglich die entsprechende Checkbox deaktiviert werden.

**Hinweis:** Prüfen Sie Paketgrundpreis, gewählte Bestandteile und resultierendes Total. Entfernte Teile werden nicht mitbestellt oder verrechnet. Ein Paket verwendet einen gemeinsamen Mehrwertsteuersatz.

### Änderungen und Freigabe prüfen

Beim Verschieben, Kopieren oder Übertragen einer Änderung auf eine Serie können Bestellungen oder einzelne Paketbestandteile am neuen Ort beziehungsweise zur neuen Zeit entfallen. Prüfen Sie die angekündigten Folgen vor dem Abschluss und die verbleibenden Positionen danach. Eine abgelaufene Bestellfrist allein entfernt eine vorhandene Bestellung beim Verschieben oder Freigeben nicht.

Die [Kostenfreigaberegeln]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/CateringServices/_index.md#kostenfreigabe-einrichten" >}}) bestimmen die zuständige Gruppe anhand von Ort und Bestellsumme einschliesslich Lieferpauschalen und Rabatten. Sie wählen keine genehmigende Person. Gehört die tatsächlich speichernde Person zur zuständigen Gruppe, kann das Bestellen beziehungsweise eine gezielte Bestelländerung zugleich freigeben. Aktualisieren Sie Mengen und prüfen Sie den Hinweis vor dem Speichern; bei Änderungen der ganzen Serie fehlt der Hinweis auf diese automatische Freigabe. Ein blosses Verschieben einer wartenden Buchung gibt sie nicht frei.

Die klassische Oberfläche zeigt den Freigabestand und führt zur Aufgabe in cordivo. **Freigeben** und **Ablehnen** führen Sie ausschliesslich dort aus; es gelten die [Gruppen- und Stellvertretungsregeln]({{< relref "3VROOMS-Module/PlaceMe/_index.md#cateringbestellung-freigeben-oder-ablehnen" >}}). Eine annullierte oder gesperrte Buchung lässt keine Bestellentscheidung zu. Beim Freigeben entfallen nicht zugesagte Positionen mit vergangener Lieferzeit. Bei einer erhöhten, einem Lieferteam bereits zugesagten Position entfällt nach vergangener Lieferzeit nur die zusätzliche Menge. Wird eine spätere Änderung abgelehnt, können die bereits zugesagten Mengen mit ihrem Preis bestellt bleiben; prüfen Sie den tatsächlichen Inhalt.

Eine Lieferpauschale zählt je Buchung und Dienstleister einmal. Dienstleistermails werden je Dienstleister und Buchung auf den Bestellstand abgestimmt; eine gespeicherte Bestellung oder Freigabe ist kein Zustellnachweis. Bei eingerichteten [Lieferteams]({{< relref "3VROOMS-Module/PlaceMe/Aufgaben/Auftraege/_index.md#cateringlieferungen-vorbereiten-und-übergeben" >}}) entstehen aus definitiven, kostenfreigegebenen Bestellungen getrennte Lieferaufträge.
