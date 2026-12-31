---
title: "Einstellungen in cordivo finden"
linkTitle: "Einstellungen"
weight: 5
description: 'Einstellungsbereiche über die gruppierte Leiste oder die Suche öffnen und auf schmalen Bildschirmen navigieren'
---

In cordivo (PlaceMe) wählen Sie Einstellungsbereiche in einer gruppierten Leiste. Die Leiste lässt sich am Computer auf Symbole einklappen. Diese Navigation gehört zu cordivo; die Menüpfade der klassischen ROOMS-Oberfläche sind davon getrennt.

## Voraussetzung

- Sie sind in cordivo angemeldet und besitzen das globale Recht **Darf Sektion 'Einstellungen' nutzen** (105).
- Für **Personen** benötigen Sie zusätzlich ein Personenlese-, Personenänderungs- oder Personenerstellungsrecht; die [Anleitung zu Personen und Profil]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Personen/_index.md" >}}) nennt die einzelnen Rechte. Ohne diese Rechte fehlt der Eintrag. Das eigene **Profil** bleibt davon getrennt erreichbar.
- Für **Gruppen** und **Serviceteams** benötigen Sie zusätzlich **Darf Benutzergruppen verwalten** (2). Dieses Recht erlaubt auch das Ändern der Mitgliedschaften; für den weiterführenden Link zur Personenliste gelten deren eigene Leserechte.
- Für **Organisationen** benötigen Sie **Interne Organisationen verwalten** (3) oder **Externe Organisationen verwalten** (22). Die [Organisationsanleitung]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Organisationen/_index.md" >}}) erklärt die zusätzlichen Rechte für Personen und Preisregeln sowie die Folgen von Kostenänderungen und Löschen.
- Für **Catering und Services**, einschliesslich Dienstleistern, Kategorien, Angeboten und Verfügbarkeitsregeln, benötigen Sie zusätzlich **Catering und Services verwalten** (35). Preisregeln benötigen unabhängig davon das Konfigurationsrecht 26.
- Unter **Berechtigungen** lesen und vergleichen Sie Rollen mit **Darf Rollen verwalten** (4) oder **Darf Report 'Berechtigungen' sehen** (59). Für die Zuweisungsliste und **Prüfen** ist Recht **59** erforderlich. Die [Berechtigungsanleitung]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Berechtigungen/_index.md#voraussetzung" >}}) trennt diese Leserechte von den Rechten zum Ändern der Rollen und Zuweisungen.
- Für **Ressourcen** benötigen Sie zusätzlich ein globales Verwaltungsrecht der Ressourcenart und zum Bearbeiten das standortbezogene Recht **Darf Ressource bearbeiten** (1006). Die [Ressourcenanleitung]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Ressourcen/_index.md#voraussetzung" >}}) nennt die einzelnen Rechte. **Darf Konfiguration System verwalten** allein genügt dafür nicht.
- Für **Standorte** benötigen Sie **Darf Standorte anzeigen/editieren** (5) oder **Darf Standorte erstellen/löschen** (6). Die [Standortanleitung]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Standorte/_index.md#voraussetzung" >}}) erklärt die zusätzlichen lokalen Bearbeitungsrechte und die Rechte zum Verschieben, Anlegen und Löschen.
- Für **Zeiten** benötigen Sie das örtliche Recht **Zeiten verwalten** (1018). Es umfasst Öffnungszeiten, Sperrzeiten und Feiertage; jede Änderung benötigt Rechte für alle Orte der Regel, einschliesslich Ausnahmen. Die [Zeitenanleitung]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Zeiten/_index.md" >}}) erklärt den Geltungsbereich.
- Für **Buchungen**, **Aufträge**, **Preise**, **Farben**, **Allgemein**, **Felder**, **Integrationen**, **Exportdateien**, **Automationen** und **Anwendungen**, einschliesslich der Suche nach Kategorien und Systemeinstellungen, benötigen Sie zusätzlich **Darf Konfiguration System verwalten** (26). Ohne dieses Recht fehlen diese Bereiche in der Leiste und ihre Treffer in der Suche.

Die Administration vergibt die Rechte unter [Rollen und Rechte]({{< relref "3VROOMS/Einstellungen/Sicherheitsdaten/Rollen/RechteVerwalten/_index.md" >}}).

## Wo finde ich die Einstellungen?

Öffnen Sie am Computer das Zahnrad **Einstellungen**, auf dem Telefon **Mehr → Einstellungen**. Wählen Sie in der Leiste den gewünschten Eintrag:

{{< bootstrap-table "table table-striped" >}}
| Gruppe | Einträge |
| --- | --- |
| **Menschen** | **Personen**, **Gruppen**, **Organisationen**, **Berechtigungen** |
| **Ressourcen** | **Ressourcen**, **Standorte**, **Zeiten**, **Catering und Services**, **Serviceteams**, **Anlässe** |
| **Regeln** | **Buchungen**, **Aufträge**, **Preise**, **Farben** |
| **Austausch** | **Integrationen**, **Automationen**, **Exportdateien**, **Anwendungen** |
| **System** | **Allgemein**, **Felder** |
{{< /bootstrap-table >}}

Ein sichtbarer Eintrag allein bedeutet nicht, dass dort Daten verwaltet werden können. Zeigt die Seite **Noch nicht umgesetzt**, steht diese Verwaltung in cordivo nicht zur Verfügung. Eine klassische ROOMS-Oberfläche gehört nicht zur Cordivo-Installation; klären Sie benötigte Änderungen mit Ihrer Betreuung.

- Unter **Personen** suchen und verwalten Sie [Personen und deren persönliche Vorgaben]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Personen/_index.md" >}}). Personenfelder und Gruppenänderungen speichern Sie ausdrücklich mit **Speichern** am Seitenende; Zugehörigkeits- und Anmeldeaktionen haben eigene, sofort speichernde Bestätigungen. Ihr eigenes **Profil** öffnen Sie im Kontomenü, auf dem Telefon unter **Mehr → Profil**.
- Unter **Gruppen** verwalten Sie [Mitglieder, Verwendungszwecke und Buchungsgrenzen]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Gruppen/_index.md" >}}). Änderungen speichern Sie ausdrücklich mit **Speichern**. Importierte Mitgliedschaften sind gesperrt; Verweise in Regeln verhindern die Gruppenlöschung.
- Unter **Ressourcen → Serviceteams** richten Sie [Teams für Aufträge, ihre Mitglieder und **Wer zuweisen darf**]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Serviceteams/_index.md" >}}) ein. Änderungen speichern Sie ausdrücklich mit **Speichern**. Die Mitgliedschaft erlaubt die Auftragsarbeit unabhängig von örtlichen Rollenrechten.
- Unter **Organisationen** verwalten Sie [Firmen, Ämter und Abteilungen, ihre Adressen und Kosten]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Organisationen/_index.md" >}}). Änderungen speichern Sie ausdrücklich mit **Speichern**. Im Personenabschnitt verwalten Sie mit den zusätzlichen Rechten Zugehörigkeitszeiträume; bestätigte Zugehörigkeitsaktionen gelten sofort. Organisationspreise und Rabatte pflegen Sie mit Konfigurationsrecht als Preisregeln. Präferenzen und Raumzutritt lassen sich in cordivo nicht ändern.
- Unter **Berechtigungen** wählen Sie **Berechtigungen**, **Rollen** oder **Prüfen**. Hier [pflegen Sie Rollen, vergeben sie an Gruppen und prüfen die Rechte einer Person]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Berechtigungen/_index.md" >}}). Rechteänderungen einer Rolle speichern Sie ausdrücklich mit **Speichern**; Hinzufügen, Entfernen und Zusammenfassen von Berechtigungen sind eigene bestätigte Aktionen.
- Unter **System → Felder** wählen Sie **Buchungen** oder **Personen** und verwalten [eigene Felder, deren Anzeigeorte und Zugriffsrechte]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Felder/_index.md" >}}). Feldeigenschaften speichern Sie ausdrücklich mit **Speichern**. Im Register **Regeln** eines gespeicherten Buchungsfelds speichern Regeländerungen dagegen automatisch.
- Unter **Regeln → Buchungen** wählen Sie **Buchungsfenster**, **Genehmigung**, **Prüfungen**, **Werte**, **Gesperrte Aktionen**, **Mails** oder **Türen**. Jeder Bereich zeigt eine kurze Erklärung und seine Regelanzahl. **Genehmigung** enthält **Bestätigung verlangen** und **Wählbare Status**, jeweils mit eigenen Regeln. Die [Buchungsregeln]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Buchungsregeln/_index.md" >}}) und [Prüfungen]({{< relref "3VROOMS-Module/PlaceMe/Pruefungen/_index.md" >}}) speichern automatisch.
- Unter **Farben** wählen Sie [**Buchungsfarben** oder **Ressourcenfarben**]({{< relref "3VROOMS-Module/PlaceMe/Farben/_index.md" >}}).
- Unter **Regeln → Aufträge** wählen Sie [**Geräte bringen**, **Raum einrichten** oder **Lieferungen zuteilen**]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Auftraege/_index.md" >}}). Vollständige Regeländerungen speichern automatisch; neue Regeln beginnen ausgeschaltet. **Regel prüfen** zeigt bei Geräte- und Einrichtungsregeln mögliche Arbeit für einen Tag, ohne sie auszulösen. Übernahmedialoge erlauben die ausdrücklich bestätigte Nachplanung kommender Termine beziehungsweise Lieferungen.
- Unter **Regeln → Preise** wählen Sie [**Tarife**, **Rabatte** oder **Annullierung**]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Preise/_index.md" >}}). Vollständige Regeländerungen speichern automatisch; neue Regeln beginnen ausgeschaltet. **Preis prüfen** berechnet ein Beispiel, ohne zu buchen.
- Unter **Catering und Services** pflegen Sie [Dienstleister, Kategorien, Angebote und Pakete sowie ihre Verfügbarkeit]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/CateringServices/_index.md" >}}). Stammdaten speichern Sie ausdrücklich mit **Speichern**. Vollständige Verfügbarkeits- und Preisregeln speichern unabhängig davon automatisch; warten Sie auf **Gespeichert**.
- Unter **System → Allgemein** wählen Sie eine Kategorie der Systemeinstellungen. Hier liegen auch die Vorgaben zum Beenden von Buchungen und zum Informieren der Lieferanten. Änderungen speichern Sie ausdrücklich mit **Speichern**. **Aktualisieren** ist das Symbol mit dem kreisförmigen Pfeil im Inhaltskopf. Auf dem Telefon erreichen Sie es nach dem Öffnen einer Kategorie.
- Unter **Integrationen**, **Exportdateien** und **Automationen** richten Sie [Verbindungen, Buchungsdateien und ihren Versand per SFTP]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Integrationen/_index.md" >}}) getrennt ein. Auswahl, Spalten und Format gehören zur Exportdatei; Zielordner, Dateiname, Zeitplan und Pausieren zur Automation. Die Übersicht enthält die Verbindungen von cordivo, keine Übersicht der alten ROOMS-Anbindungen.
- Unter **Ressourcen** suchen und pflegen Sie [Ressourcen, deren Buchbarkeit und Outlook-Abgleich]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Ressourcen/_index.md" >}}). Änderungen speichern Sie ausdrücklich am Seitenende. Bei Räumen ordnen Sie im Abschnitt **Türen** mit zusätzlichem Konfigurationsrecht [Türen über eine Verbindung zu]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Tueren/_index.md" >}}); die Regeln dafür liegen unter **Buchungen → Türen**. Den zugewiesenen Workflow wählen und prüfen Sie unter **Workflow** an der Ressource. Preise verwalten Sie als Preisregeln; die Definitionen der Workflows und weitere nicht angebotene Angaben lassen sich in cordivo nicht ändern.
- Unter **Anwendungen** verwalten Sie [Anmeldungen anderer Anwendungen, deren Rückleitungsadressen, Berechtigungen und Geheimnisse]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Anwendungen/_index.md" >}}). Änderungen an Adressen und Berechtigungen speichern Sie ausdrücklich; Erneuern und Sperren sind eigene Aktionen.
- Unter **Standorte** finden Sie den [Standortbaum und die Standortseiten]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Standorte/_index.md" >}}). Allgemeine Angaben speichern Sie ausdrücklich. **Was hier gilt** zeigt Standortvorgaben zum Lesen; Zeiten verwalten Sie unter **Zeiten**, Berechtigungen unter **Berechtigungen**, weitere übernommene Vorgaben sind nur lesbar. Verschieben und Löschen haben eigene Bestätigungsdialoge mit den Folgen.
- Unter **Zeiten** wählen Sie [**Öffnungszeiten**, **Sperrzeiten** oder **Feiertage**]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Zeiten/_index.md" >}}). Alle drei Zeitarten bearbeiten Sie direkt an ihren Karten. Vollständige Änderungen speichern automatisch; Eingaben mit **Übernehmen** müssen Sie zuvor bestätigen.

Unter **URLs & Identität** finden Sie **Adresse von Cordivo** (171), den gemeinsamen Wert für Anmeldung und Links nach cordivo. Beachten Sie die [Anleitung zum Festlegen der Adresse und zum erforderlichen API-Neustart]({{< relref "3VROOMS/Einstellungen/System/GlobaleParameter/_index.md#adresse-von-cordivo-festlegen" >}}). Funktioniert die Anmeldung nicht, lassen Sie die Adresse und die Backend-Konfiguration durch den Betrieb prüfen.

Das persönliche **Erscheinungsbild** wählen Sie am Computer im Kontomenü über Ihr Profilbild, auf dem Telefon unter **Mehr**. Es gehört nicht zur Einstellungsleiste.

## Lange Listen innerhalb einer Seite

Listen wie Personen einer Organisation, Gruppenmitglieder, Standardstandorte, Ressourcen-Ausstattung, Adressen, Bestuhlungen oder Rückleitungsadressen zeigen zunächst bis zu drei passende Einträge. Suchen Sie im jeweiligen Abschnitt nach bereits zugeordneten Einträgen; **Hinzufügen** sucht dagegen mögliche Neuzugänge. **Alle … anzeigen** öffnet die vollständige Liste mit den dort angebotenen Filtern, Sortierung und weiteren Seiten. Der Rückweg nennt die übergeordnete Person, Organisation oder Ressource und führt zum Ausgangsabschnitt zurück.

Suchen, Filtern und Blättern grenzen nur die Anzeige ein. Sie entfernen keine Zuordnungen und speichern keinen Entwurf. Vorschau und vollständige Liste teilen die offenen Änderungen. **Änderungen anzeigen** führt, wo angeboten, auch zu Änderungen ausserhalb der aktuellen Treffer. Prüfen Sie weiterhin die Speicherregel der jeweiligen Anleitung: **Übernehmen** kann nur den Seitenentwurf ändern; bestätigte Zugehörigkeits-, Anmelde- und Berechtigungsaktionen speichern separat sofort. Eine leere Trefferliste ist kein Nachweis eines leeren Gesamtbestands; löschen Sie die Suche oder ändern Sie den Filter. Bei einem Ladefehler verwenden Sie die angebotene Wiederholung.

Feste Schaltergruppen wie persönliche Mitteilungen bleiben zusammen sichtbar. Datumssätze in Zeitregeln behalten ihren eigenen Editor; **… weitere Daten** beziehungsweise **… weiteren Tagen** öffnet eine durchsuchbare Tagesauswahl und führt nach der Wahl zurück in den Satz. Das Aufdecken eines Tages speichert selbst keine Änderung.

## Mehr Platz durch Einklappen

Mit **Leiste einklappen** neben der Überschrift **Einstellungen** reduzieren Sie die Leiste auf Symbole. Zeigen Sie auf ein Symbol oder erreichen Sie es mit der Tabulatortaste, um seinen Namen zu sehen. Mit **Leiste aufklappen** zeigen Sie die Namen und Gruppen wieder an.

cordivo merkt sich diese Wahl pro Person in diesem Browser, sofern der Browser das Speichern zulässt. Die Wahl bleibt beim Wechsel zwischen Einstellungsbereichen und nach dem Neuladen erhalten; sie wird nicht auf andere Browser übertragen. Die Lupe **Einstellungen durchsuchen** klappt die Leiste auf und setzt den Cursor ins Suchfeld.

## Eine Einstellung suchen

{{% alert title="Offene Änderungen vor der Navigation speichern" color="warning" %}}
Speichern Sie Änderungen unter **System → Allgemein** und prüfen Sie **Keine ungespeicherten Änderungen**, bevor Sie einen anderen Bereich öffnen. Speichern Sie auch offene Feldeigenschaften unter **System → Felder**, Rückleitungsadressen oder Berechtigungen unter **Anwendungen**, **Exportdateien** und **Automationen**, Ressourcendaten und Türzuordnungen unter **Ressourcen** sowie Angaben unter **Standorte**, **Personen**, **Gruppen**, **Serviceteams**, **Organisationen** und Rechteänderungen unter **Berechtigungen → Rollen**. Auf einem schmalen Bildschirm führt auch das Öffnen der Suche mit **Strg + K** beziehungsweise **Cmd + K** zur Einstellungsübersicht. Ungespeicherte Eingaben können dabei verloren gehen. Für automatisch speichernde Farb-, Preis-, Auftrags- und Buchungsregeln, auch im Feldpanel, warten Sie auf **Gespeichert**. Dienstleister- und Angebotsangaben einschliesslich Grundpreisen speichern Sie ausdrücklich vor dem Verlassen; bei Verfügbarkeitsregeln warten Sie unabhängig davon auf **Gespeichert**. Das Verwerfen von Feldeigenschaften macht bereits gespeicherte Regeländerungen nicht rückgängig. Bestätigen Sie bei Zeitregeln Eingaben mit **Übernehmen**, wo angeboten, und warten Sie ebenfalls auf den Speicherabschluss. Das gilt auch für Öffnungszeiten.
{{% /alert %}}

1. Klicken Sie in der aufgeklappten Leiste auf **Einstellungen durchsuchen**. Bei eingeklappter Leiste verwenden Sie die Lupe. Alternativ drücken Sie innerhalb der Einstellungen **Strg + K**, auf dem Mac **Cmd + K**.
2. Geben Sie einen Suchbegriff ein, beispielsweise `smtp`. Die Treffer ersetzen die Gruppen und sind nach **Bereiche**, **Kategorien** und **Systemeinstellungen** gegliedert. Die Suche berücksichtigt Namen und Beschreibungen; bei Systemeinstellungen auch den Kategorienamen. Gross- und Kleinschreibung wird nicht unterschieden.
3. Öffnen Sie einen Treffer mit einem Klick oder wählen Sie ihn im Suchfeld mit den Pfeiltasten und Enter. Eine gefundene Systemeinstellung öffnet sich in ihrer Kategorie und wird hervorgehoben. Nach dem Öffnen ist das Suchfeld leer.

**Nichts gefunden für «…»** bedeutet, dass der Suchbegriff keinen passenden Treffer in der verfügbaren Auswahl ergibt. Verkürzen oder ändern Sie den Begriff. Mit **Escape** im Suchfeld oder bei einem fokussierten Treffer leeren Sie die Suche und zeigen die Gruppen wieder an.

## Auf dem Telefon oder in einem schmalen Fenster navigieren

Bei wenig Bildschirmbreite zeigt cordivo die Einstellungsleiste als eigene Seite; sie lässt sich dort nicht einklappen. Nach dem Öffnen eines Eintrags sehen Sie dessen Seite statt der Leiste. Bei **Allgemein** öffnen Sie zuerst eine Kategorie; **Buchungen**, **Aufträge**, **Preise**, **Farben**, **Zeiten** und **Berechtigungen** haben eine zusätzliche Bereichsauswahl. Unter **Felder** wählen Sie zuerst **Buchungen** oder **Personen**.

Verwenden Sie den Zurück-Pfeil mit dem Namen des übergeordneten Bereichs, um zur Kategorie- oder Bereichsauswahl zurückzukehren. Von dort führt **Einstellungen** zurück zur gruppierten Leiste. **Strg + K** beziehungsweise **Cmd + K** öffnet auf einem schmalen Einstellungsbildschirm die Leiste und fokussiert die Suche. Eine am Computer eingeklappte Leiste verhindert die Navigation auf dem Telefon nicht.
