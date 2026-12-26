---
title: "Standorte in cordivo verwalten"
linkTitle: "Standorte"
weight: 5
description: 'Standorte finden, Angaben und geerbte Vorgaben prüfen sowie Standorte anlegen, verschieben oder löschen'
---

Unter **Einstellungen → Ressourcen → Standorte** verwalten Sie die Orte, an denen Ressourcen liegen. Die Standortseite zeigt auch, welche Vorgaben dort gelten und von welchen übergeordneten Standorten sie stammen. Diese Anleitung gilt für cordivo (PlaceMe); die [klassische Standortverwaltung]({{< relref "3VROOMS/Einstellungen/BasisdatenfuerRessourcen/Standorte/_index.md" >}}) ist davon getrennt.

## Voraussetzung

- Sie besitzen **Darf Sektion 'Einstellungen' nutzen** (105) und mindestens eines der globalen Rechte **Darf Standorte anzeigen/editieren** (5) oder **Darf Standorte erstellen/löschen** (6).
- Mit Recht **5** bearbeiten und verschieben Sie nur Standorte, an denen Sie zusätzlich das standortbezogene Recht **Darf Standort bearbeiten** (1003) besitzen. Andere Standorte können Sie hier lesen.
- Mit Recht **6** dürfen Sie Standorte anlegen und löschen sowie alle Standorte bearbeiten. Dafür ist das lokale Bearbeitungsrecht nicht zusätzlich erforderlich.
- Zum Verschieben benötigen Sie Bearbeitungsrechte am zu verschiebenden Standort und am gewählten Zielstandort. Einen Standort zum Hauptstandort machen dürfen Sie mit Recht **6**.

Die Administration vergibt die Rechte unter [Rollen und Rechte]({{< relref "3VROOMS/Einstellungen/Sicherheitsdaten/Rollen/RechteVerwalten/_index.md" >}}). Ein Ressourcenverwaltungsrecht oder **Darf Konfiguration System verwalten** allein ersetzt die Standortrechte nicht.

## Einen Standort finden

1. Öffnen Sie **Einstellungen → Standorte**, auf dem Telefon über **Mehr → Einstellungen**.
2. Klappen Sie Standortzweige mit dem Pfeil auf oder verwenden Sie **Alle aufklappen**. Die Suche findet Standorte auch in geschlossenen Zweigen; Treffer zeigen ihren übergeordneten Pfad.
3. Öffnen Sie den Standort über seinen Namen oder seine Zeile. **Standorte** führt von der Seite zurück zum Baum.

Am Computer zeigt der Baum **Standort**, **Ressourcen**, **Zeitzone**, **Verantwortlich** und **Plan**. Die Ressourcenzahl umfasst auch Ressourcen in Unterstandorten. Die Spalten sortieren den Baum nicht um. Auf dem Telefon erscheinen kompakte Zeilen mit Ressourcenzahl und Zeitzone. Im Menü **…** führt **Seine Ressourcen** mit dem passenden Ressourcenverwaltungsrecht zur gefilterten Ressourcenliste.

## Angaben bearbeiten und speichern

Unter **Allgemein** bearbeiten Sie:

{{< bootstrap-table "table table-striped" >}}
| Angabe | Bedeutung |
| --- | --- |
| **Bezeichnung** | Pflichtangabe in der Systemsprache. Über die Sprachauswahl pflegen Sie die Bezeichnung in weiteren eingerichteten Sprachen. |
| **Beschreibung** | Freiwilliger Text mit eigener Sprachauswahl. Ein Platzhalter aus der Systemsprache ist keine gespeicherte Übersetzung. |
| **Liegt in** | Direkter übergeordneter Standort oder **Hauptstandort**. Die Zuordnung ändern Sie mit **Verschieben**, nicht durch das Speichern der übrigen Angaben. |
| **Zeitzone** | Pflichtangabe; gilt für die Ressourcen an diesem Standort. Prüfen Sie die Zeitzone bewusst und behandeln Sie sie nicht nur als Anzeigepräferenz. |
| **Verantwortlich** | Zugeordnete Person; die Auswahl lässt sich auch entfernen. |
{{< /bootstrap-table >}}

Speichern Sie Ihre Eingaben ausdrücklich mit **Speichern** am Seitenende und prüfen Sie **Gespeichert**. Ohne Bearbeitungsrecht zeigt die Seite die gespeicherten Werte ohne Speicherleiste. **Auf einen Blick** fasst Ressourcen, Unterstandorte und kommende Buchungen zusammen und zeigt, ob der Standort einen Plan hat. Pläne lesen oder bearbeiten Sie in der klassischen ROOMS-Oberfläche, nicht auf dieser Standortseite.

### Wenn jemand gleichzeitig speichert

Änderungen an unterschiedlichen Feldern kann cordivo zusammenführen. Bei **Inzwischen von jemand anderem gespeichert** zeigt es an den betroffenen Feldern den inzwischen gespeicherten Wert. Übernehmen Sie ihn am jeweiligen Feld oder behalten Sie Ihre Eingabe bewusst mit erneutem **Speichern**. Prüfen Sie danach das Ergebnis. Laden Sie den Browser nicht neu, wenn Sie ungespeicherte Eingaben behalten möchten.

Dieser Abgleich gilt für die cordivo-Seite. Ein veraltetes Formular der klassischen Oberfläche kann neuere Angaben überschreiben. Vermeiden Sie deshalb parallele Bearbeitung desselben Standorts in beiden Oberflächen.

## «Was hier gilt» lesen

Der Abschnitt fasst **Öffnungszeiten**, **Sperrzeiten**, **Feiertage**, **Anlassarten**, **Mails** und **Berechtigungen** zusammen. Angaben wie **Von Bern** oder **Von Bern und hier** nennen die Herkunft. Berechtigungen werden als Benutzergruppe mit Rolle angezeigt. Die Zusammenfassung kann weitere Einträge nur als Anzahl nennen; sie ist keine vollständige Bearbeitungsliste.

**Was hier gilt** dient zum Lesen. Öffnungszeiten, Sperrzeiten und Feiertage verwalten Sie unter [**Einstellungen → Zeiten**]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Zeiten/_index.md" >}}), Berechtigungen unter [**Einstellungen → Berechtigungen**]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Berechtigungen/_index.md" >}}), jeweils mit den dort erforderlichen Rechten. **Altes Rooms** kennzeichnet verbleibende klassische Vorgaben wie Mails und Anlassarten; diese ändern Sie in der [klassischen Standortverwaltung]({{< relref "3VROOMS/Einstellungen/BasisdatenfuerRessourcen/Standorte/NeuerStandort/_index.md" >}}). Die Standortzusammenfassung ist keine vollständige Regelübersicht. **Keine kommenden** bei Sperrzeiten bedeutet nicht, dass es keine vergangenen Einträge gibt.

## Einen Standort anlegen

1. Wählen Sie **Neuer Standort** oder im Menü **…** eines bestehenden Standorts **Standort darunter anlegen**.
2. Erfassen Sie die **Bezeichnung** in der Systemsprache. Prüfen Sie **Liegt in**; leer bedeutet Hauptstandort.
3. Prüfen Sie die erforderliche **Zeitzone**. Bei einem gewählten übergeordneten Standort wird dessen Zeitzone übernommen; Sie können eine andere wählen.
4. Klicken Sie auf **Anlegen**. Nach **Angelegt** öffnet sich die Standortseite. Ergänzen Sie dort bei Bedarf Beschreibung, Übersetzungen und verantwortliche Person und speichern Sie diese Angaben.

Der neue Unterstandort übernimmt die weitergegebenen Standortvorgaben. Ein neuer Hauptstandort erhält die für **Ganze Organisation** vergebenen Berechtigungen. Prüfen Sie **Was hier gilt**, bevor Sie Ressourcen dort einrichten.

## Einen Standort verschieben

{{% alert title="Zugriff und Buchbarkeit vorher prüfen" color="warning" %}}
Ein Verschieben betrifft den ganzen Standortzweig mit seinen Ressourcen. Öffnungszeiten, Sperrzeiten, Feiertage, Mails, Anlassarten und Berechtigungen können sich ändern. Personen können dadurch Zugriff erhalten oder verlieren, auch Sie selbst. Stimmen Sie den Wechsel mit den zuständigen Standortverantwortlichen ab und vermeiden Sie gleichzeitige Struktur- und Regeländerungen.
{{% /alert %}}

1. Speichern Sie offene Angaben des Standorts. Öffnen Sie **Verschieben** neben **Liegt in** oder im Menü **…** des Standorts.
2. Wählen Sie unter **Neu in** den Zielstandort. Die Auswahl enthält bearbeitbare Standorte und schliesst den verschobenen Standort sowie seine Unterstandorte aus. Mit Recht **6** können Sie die Auswahl für einen Hauptstandort leeren.
3. Warten Sie auf die Vorschau und prüfen Sie die geänderten Vorgaben, besonders die Warnung zu wegfallenden Berechtigungen. Ohne erfolgreich geladene Vorschau lässt sich der Wechsel nicht ausführen.
4. Bestätigen Sie erst dann mit **Verschieben**. Prüfen Sie nach **Verschoben** die neue Lage und **Was hier gilt** sowie die betroffenen Ressourcen und Zugriffe.

Eigene Vorgaben und bewusst geänderte oder entfernte geerbte Zuordnungen im verschobenen Zweig werden beim Wechsel berücksichtigt. Gestoppte oder entfernte örtliche Berechtigungen werden nicht allein deshalb wiederhergestellt, weil der neue Zweig dieselbe Rolle an dieselbe Gruppe weitergibt. Davon getrennt gelten für **Ganze Organisation** vergebene Berechtigungen auch an einem zu einem Hauptstandort verschobenen Standort und darunter. Behandeln Sie einen älteren Eintrag **Nur hier** nicht als Ausnahme von einer solchen organisationsweiten Zuweisung. Die gespeicherte Zeitzone des Standorts wird durch das Verschieben nicht automatisch durch die Zeitzone des Ziels ersetzt.

Bei **Jemand hat … inzwischen geändert** wird der Wechsel abgelehnt und die Vorschau neu geladen. Lesen Sie die neuen Folgen, bevor Sie nochmals bestätigen. Die Vorschau ersetzt die Kontrolle nach dem Wechsel nicht: Vorgaben am Ziel können sich unabhängig davon ändern. In der klassischen ROOMS-Oberfläche können zwischengespeicherte Berechtigungen noch bis zum Ablauf ihres Caches gelten. Behandeln Sie den Wechsel deshalb nicht als sofortigen vollständigen Zugriffsentzug in allen Oberflächen; lassen Sie dringende Zugriffssperren durch die Administration prüfen.

## Einen Standort löschen

In cordivo ist **Löschen** gesperrt, solange dem Standort oder einem Unterstandort noch Ressourcen, Anlässe, Buchungsanfragen oder Raumeinheiten zugeordnet sind. Auch kommende, nicht annullierte Bestellungen ohne Raumbuchung sperren die Löschung, einschliesslich abgelehnter Bestellungen. Das Menü nennt den Grund. Auch inaktive Ressourcen sind Ressourcen. Standort-Deaktivierung und ein erzwungenes **Endgültig löschen** werden hier nicht angeboten.

Das blosse [Entfernen als Lieferort]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/CateringServices/_index.md#lieferorte-ohne-buchung-einrichten" >}}) löst diese Sperre nicht und annulliert keine Bestellung. Nach einer zulässigen Standortlöschung entfallen dessen Lieferorteinträge; historische Bestellungen behalten die gespeicherte Ortsbezeichnung.

{{% alert title="Der ganze Zweig und seine Pläne gehen verloren" color="warning" %}}
Das bestätigte Löschen entfernt den Standort mit seinen Unterstandorten und deren eigenen Vorgaben, darunter Berechtigungen und Mailvorlagen. Die gelöschten Orte werden aus den Ortsauswahlen und Ausnahmen von Regeln entfernt. Gemeinsame Sperrzeiten und Feiertage bleiben für ihre übrigen Orte erhalten; Öffnungszeiten werden mit ihrem einzigen Ort gelöscht. Auch die zugehörigen Pläne sowie verweisende Flächen in anderen Plänen werden gelöscht. Prüfen Sie den gesamten Zweig; das Schliessen des Dialogs macht ein bereits erfolgreiches Löschen nicht rückgängig. Wechseln Sie nicht zum klassischen erzwungenen Löschen, um einen Sperrgrund zu umgehen.
{{% /alert %}}

1. Öffnen Sie **… → Löschen** und lesen Sie, welche Unterstandorte, Pläne und verweisenden Planflächen mitgehen.
2. Wenn Sie diese Daten behalten möchten, wählen Sie **Behalten**. Bestätigen Sie andernfalls bewusst mit **Löschen** und prüfen Sie **Gelöscht** sowie den Standortbaum.

Hat sich der Stand seit der Vorschau geändert, wird das Löschen abgelehnt. Der Dialog zeigt nach erneutem Laden, was jetzt mitgeht. Prüfen Sie dies vor einer weiteren Bestätigung. Besteht inzwischen eine sperrende Zuordnung, schliesst sich der Dialog mit **Inzwischen hängt etwas an …**. Klären Sie diese Zuordnung, statt das Löschen wiederholt auszulösen.
