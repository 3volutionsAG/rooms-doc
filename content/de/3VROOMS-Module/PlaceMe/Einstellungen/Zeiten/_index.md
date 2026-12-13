---
title: "Zeiten und Buchbarkeit verwalten"
linkTitle: "Zeiten"
weight: 21
description: 'Geltungsbereiche, Gruppen-Ausnahmen und Speicherung von Sperrzeiten, Feiertagen und Öffnungszeiten verstehen'
---

Unter **Einstellungen → Ressourcen → Zeiten** verwalten Sie **Öffnungszeiten**, **Sperrzeiten** und **Feiertage**. Sie bestimmen, wo und wann Ressourcen buchbar sind und welche Gruppen trotzdem buchen dürfen. Die Zeitregeln gelten auch beim Buchen in der klassischen ROOMS-Oberfläche. Deren Zeiteinträge führen zur Verwaltung in cordivo.

## Voraussetzung

Sie benötigen **Darf Sektion 'Einstellungen' nutzen** (105) sowie das örtliche Recht **Zeiten verwalten** (1018). Dieses Recht umfasst alle drei Zeitarten und ist unabhängig vom Bearbeiten der Standort- und Ressourcenstammdaten.

Die Administration vergibt es unter [Berechtigungen]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Berechtigungen/_index.md" >}}) für eine Ressource, einen Standort oder **Ganze Organisation**. Ein Recht am Standort deckt dessen Ressourcen ab. Für eine Regel **und darunter** brauchen Sie eine durchgängige rekursive Berechtigung im Standortzweig, auch wenn dort gerade keine Unterstandorte bestehen. Einzelne Rechte an allen heutigen Standorten ersetzen diese Berechtigung für künftige Unterstandorte nicht.

Eine gemeinsame Regel für mehrere Orte können Sie nur ändern oder löschen, wenn Sie **alle genannten Orte einschliesslich der Ausnahmen** verwalten dürfen. Das gilt für den gespeicherten und den neu gewählten Bereich. Eine Regel für Bern und Zürich bleibt für jemanden mit Zugriff nur auf Bern schreibgeschützt. **Alle Standorte** und Regeln ohne Ziel benötigen organisationsweite Zeitrechte. Eine lokale Ansicht ist nicht zwingend ein vollständiges Verzeichnis aller Zeitregeln.

## Die passende Zeitart wählen

| Bereich | Zweck |
| --- | --- |
| [**Sperrzeiten**]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Zeiten/Sperrzeiten/_index.md" >}}) | Einzelne oder wiederkehrende Zeiträume sperren, beispielsweise wegen Wartung. |
| [**Feiertage**]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Zeiten/Feiertage/_index.md" >}}) | Benannte Feiertage für mehrere Orte pflegen, importieren oder kopieren. |
| [**Öffnungszeiten**]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Zeiten/Oeffnungszeiten/_index.md" >}}) | Regelmässige Wochenzeiten, Saisonpläne und abweichende einzelne Tage festlegen. |
| [**Buchungsfenster**]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Buchungsregeln/_index.md#buchungsfenster" >}}) | Unter **Regeln → Buchungen** begrenzen, wie kurzfristig und wie weit voraus Buchungen beginnen dürfen. Dafür ist das Konfigurationsrecht erforderlich. |

Sperrzeiten und Feiertage prüfen die belegte Zeit **einschliesslich Vor- und Nachlauf**. Öffnungszeiten prüfen die eigentliche Buchungszeit **ohne Vor- und Nachlauf**. Alle anderen Buchungsrechte und Regeln bleiben zusätzlich wirksam. Eine Änderung annulliert bestehende Buchungen nicht automatisch; sie kann die nächste Erstellung oder Änderung verhindern. Öffnungszeiten werden auch beim Speichern einer Buchung mit unveränderten Zeiten geprüft.

## Orte und Ausnahmen wählen

Sperrzeiten und Feiertage können für mehrere Orte oder **Alle Standorte** gelten. Öffnen Sie die Ortsangabe, wählen Sie die Orte und bestätigen Sie mit **Übernehmen**. Für einen Standort unterscheiden Sie:

- **Nur [Standort]**: nur dieser Standort, **nicht dessen Ressourcen oder Unterstandorte**. Um seine Räume zu sperren, wählen Sie **und darunter** oder die Ressourcen einzeln.
- **[Standort] und darunter**: der Standortzweig mit seinen Ressourcen.
- Eine einzelne Ressource: nur diese Ressource.

Über **Ausnahme hinzufügen** nehmen Sie Orte aus. Innerhalb derselben Regel entscheidet die nächstgelegene ausdrücklich genannte Zuordnung: zuerst die Ressource, dann die Standortzweige von innen nach aussen, zuletzt **Alle Standorte**. Eine Ressourcenausnahme bleibt an dieser Ressource, auch wenn sie verschoben wird. Prüfen Sie Ortsauswahlen deshalb nach Strukturänderungen.

Öffnungszeiten haben stattdessen genau **einen Standort mit allem darunter oder eine Ressource**, ohne solche Ortsausnahmen. Dort entscheidet die [Rangfolge der Öffnungszeiten]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Zeiten/Oeffnungszeiten/_index.md#welche-öffnungszeiten-gelten" >}}).

## «Trotzdem buchen durch» festlegen

Jede Zeitregel hat eine eigene Ausnahme für Benutzergruppen:

- **Niemand**: Die Regel sperrt alle gewöhnlichen Buchenden.
- **bestimmte Gruppen**: Mitglieder der ausgewählten Gruppen sind von dieser Regel ausgenommen.
- **Alle ausser bestimmten Gruppen**: Mitglieder der genannten Gruppen bleiben gesperrt, auch wenn sie zugleich einer anderen Gruppe angehören.

Eine geleerte Gruppenauswahl wird zu **Niemand**. Die Ausnahme richtet sich beim gewöhnlichen Buchen nach der **handelnden Person**, nicht automatisch nach der organisierenden Person. Aufrufe ohne zugeordnete Gruppen erhalten keine Ausnahme. Für Outlook gelten die [gesonderten Regeln für neue Raumeinladungen und vorhandene Räume]({{< relref "Betrieb/Synchronisation/ResourceSync/_index.md" >}}).

Gelten mehrere Sperrzeiten oder Feiertage gleichzeitig, müssen Buchende von **jeder** passenden Sperre ausgenommen sein. Eine Ausnahme hebt weder andere Sperren noch fehlende Buchungsrechte auf. Für Öffnungszeiten gilt die Gruppenausnahme der Regel, die den jeweiligen Tag bestimmt.

## Sicher bearbeiten und speichern

Vollständige Änderungen an Sperrzeiten, Feiertagen und Öffnungszeiten speichern pro Karte automatisch; Namen in der obersten Zeile nach einer kurzen Schreibpause. Es gibt keinen gemeinsamen Speicherschritt für die ganze Seite. Bearbeiten Sie die hervorgehobenen Wörter direkt in der Karte, am Computer ebenso wie auf dem Telefon. **Regel hinzufügen** steht unter der jeweiligen Liste.

Neue Entwürfe sind aktiv. Stellen Sie sie vor dem Vervollständigen auf **Inaktiv**, wenn sie noch nicht wirken sollen. Beachten Sie beim Hinzufügen eines [Wochenplans]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Zeiten/Oeffnungszeiten/_index.md#einen-plan-oder-einzelne-daten-einrichten" >}}) die sofort gespeicherten Anfangszeiten. Kontrollieren Sie Name, Orte, Zeiten und Gruppen, warten Sie auf den Speicherabschluss und aktivieren Sie die Regel erst nach der Prüfung. Fehlende Angaben und Fehler müssen zuerst behoben werden. Warten Sie auch vor einem Bereichswechsel oder dem Schliessen des Browsers, bis die Speicherung abgeschlossen ist.

Eingaben mit **Übernehmen**, etwa die Zeiten einer Öffnungszeitenzeile, bleiben bis zur Bestätigung im geöffneten Wort. **Abbrechen** oder **Escape** verwirft nur die dort noch nicht übernommenen Eingaben. Eine einzelne Auswahl kann dagegen direkt übernommen werden und automatisch speichern. Prüfen Sie deshalb nach jeder Änderung den Speicherstatus. Das Verwerfen eines offenen Worts setzt andere erfolgreich gespeicherte Änderungen nicht zurück.

Bei **Jemand hat diese Regel inzwischen geändert** übernimmt cordivo den aktuellen gespeicherten Stand und verwirft die betroffenen ausstehenden Schreibvorgänge. Prüfen Sie die Karte und erfassen Sie Ihre gewünschte Änderung erneut. Eine inzwischen gelöschte Regel verschwindet. Schliessen Sie einen noch offenen Zeitdialog, bevor Sie den aktuellen Kartenstand prüfen. Scheitert das Nachladen, verwenden Sie **Erneut versuchen**; verlassen Sie sich nicht auf den veralteten Stand.

{{% alert title="Löschen betrifft die ganze Regel" color="warning" %}}
Öffnen Sie **Weitere Aktionen → Regel löschen** und bestätigen Sie die Rückfrage mit **Regel löschen**. Das entfernt die gemeinsame Regel für alle ihre Orte. Verwenden Sie **Inaktiv**, wenn Sie die Angaben behalten möchten. Einen nie gespeicherten Entwurf entfernen Sie mit **Regel verwerfen**. Das Verwerfen eines offenen Entwurfs macht bereits erfolgreich gespeicherte Änderungen nicht rückgängig.
{{% /alert %}}

Beim Löschen eines Standorts oder einer Ressource werden deren Verweise aus gemeinsamen Regeln entfernt; die übrigen Orte bleiben erhalten. Öffnungszeiten verschwinden mit ihrem einzigen Ort. Eine verbleibende Sperrzeit oder ein Feiertag ohne Ziel sperrt nichts. Eine Gruppe, die in einer Regel genannt ist, lässt sich dagegen nicht löschen, solange der Verweis besteht.
