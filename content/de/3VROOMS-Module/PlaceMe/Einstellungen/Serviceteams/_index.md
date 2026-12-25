---
title: "Serviceteams für Aufträge einrichten"
linkTitle: "Serviceteams"
weight: 35
description: 'Mitglieder für die Arbeit vor Ort zusammenstellen, Zuweisen und Selbstübernahme regeln und Löschfolgen prüfen'
---

Ein **Serviceteam** erledigt Aufträge, beispielsweise für Hausdienst, Technik oder Catering. Seine Mitglieder sehen die Aufträge des Teams und erledigen ihre zugewiesene Arbeit. Unter **Wer zuweisen darf** bestimmen Sie, welche Mitglieder zusätzlich Aufträge erstellen und verteilen. Örtliche Rollenrechte sind für diese Auftragsarbeit nicht erforderlich. Buchungsdetails und Buchungsaktionen behalten ihre eigenen Zugriffsregeln.

## Voraussetzung

Für **Einstellungen → Serviceteams** benötigen Sie die globalen Rechte **Darf Sektion 'Einstellungen' nutzen** (105) und **Darf Benutzergruppen verwalten** (2). Zum Pflegen der Mitglieder auf der Teamseite ist kein zusätzliches Personenverwaltungsrecht erforderlich. Die Freigabe zum Zuweisen von Aufträgen allein erlaubt keine Teamverwaltung.

Serviceteams und [gewöhnliche Gruppen]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Gruppen/_index.md" >}}) sind getrennt. Ein Team wird als Serviceteam angelegt; eine Gruppe lässt sich nicht umwandeln. Beide teilen denselben Namensraum: Ein Name darf weder bei einer anderen Gruppe noch bei einem anderen Serviceteam bereits verwendet sein.

## Ein Team finden

Öffnen Sie **Einstellungen → Ressourcen → Serviceteams**, am Telefon zuerst **Mehr → Einstellungen**. **Ressourcen** bezeichnet die Rubrik der Einstellungsleiste. Suchen Sie nach dem Namen des Teams oder eines Mitglieds und öffnen Sie das Team.

Am Computer zeigt die Liste **Serviceteam**, **Mitglieder**, **Freie Aufträge**, **Offen** und **Kommt vor bei**. **Freie Aufträge** nennt die Arbeitsverteilung: **Übernimmt das Team selbst** oder **Teilt die Disposition ein**. Am Telefon stehen Teamname, Mitgliederanzahl und offene Aufträge in kompakten Zeilen. Eine leere Suchliste bedeutet nicht, dass es keine weiteren Teams gibt; leeren oder ändern Sie die Suche.

## Ein Serviceteam anlegen

1. Wählen Sie **Neues Serviceteam**, geben Sie einen eindeutigen **Namen** mit höchstens 200 Zeichen ein und wählen Sie **Anlegen**. Damit ist das Team angelegt; die Mitglieder ergänzen Sie auf seiner Seite.
2. Wählen Sie unter **Mitglieder** **Mitglieder hinzufügen**, suchen und markieren Sie die gewünschten Personen und bestätigen Sie mit **Hinzufügen** beziehungsweise der angezeigten Anzahl.
3. Richten Sie unter **Wer verteilt die Arbeit** die Selbstübernahme und **Wer zuweisen darf** wie unten beschrieben ein. Ein neues Team hat noch keine Mitglieder oder Personen zum Zuweisen; die Selbstübernahme ist ausgeschaltet.
4. Wählen Sie **Speichern** am Seitenende und warten Sie auf **Gespeichert**. Erst damit gelten die vorgemerkten Mitglieder und Verteilungseinstellungen.
5. Lassen Sie ein freigegebenes Mitglied einen Auftrag für dieses Team erstellen und einem aktiven Mitglied zuweisen. Prüfen Sie mit der zuständigen Person unter [**Aufgaben → Aufträge → Meine Arbeit**]({{< relref "3VROOMS-Module/PlaceMe/Aufgaben/Auftraege/_index.md" >}}), ob die Arbeit sichtbar ist. Eine Zuweisung ist noch keine Fertigmeldung.

Die Seite enthält **Allgemein**, **Mitglieder**, **Wer verteilt die Arbeit** und **Wo es vorkommt**. Auf breiten Bildschirmen fasst **Auf einen Blick** den gespeicherten Stand zusammen. Buchungsgrenzen, **Buchen füreinander** und die Aufnahme neuer Personen über die Personenvorlage gehören zur gewöhnlichen Gruppe, nicht zu diesem Editor.

### Mitglieder ändern

Unter **Mitglieder** suchen Sie bereits zugeordnete Personen. **Alle … Mitglieder anzeigen** öffnet bei längeren Listen die vollständige Liste. **Mitglieder hinzufügen** sucht dagegen mögliche neue Mitglieder. Eine manuelle Zuordnung entfernen Sie über **… → Entfernen**; die Person selbst bleibt erhalten. Änderungen gelten erst nach **Speichern**.

Eine Mitgliedschaft **Aus der Schnittstelle** mit Schloss lässt sich hier nicht entfernen. Klären Sie sie im führenden System. Wer aus dem Team entfernt wird, verliert auch die dortige Freigabe zum Zuweisen. Prüfen Sie vorher offene Zuständigkeiten und organisieren Sie die Weiterarbeit.

{{% alert title="Zusätzliche Berechtigungen beachten" color="warning" %}}
Ein Serviceteam kann auch bei Berechtigungen oder Regeln gewählt sein; solche Auswahlen kennzeichnen es als **Serviceteam**. Hat das Team zusätzlich Rollen, erhalten neue Mitglieder auch diese Rechte. Prüfen Sie den Hinweis bei den Mitgliedern und die [Berechtigungszuweisungen]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Berechtigungen/_index.md" >}}), bevor Sie den Personenkreis ändern. Die Teamseite ist kein Rolleneditor.
{{% /alert %}}

## Wer verteilt die Arbeit?

- **Mitglieder dürfen freie Aufträge selbst übernehmen** zeigt freie Arbeit des Teams unter **Meine Arbeit → Zum Übernehmen**. Das Ausschalten entzieht bereits verteilte Arbeit nicht der zuständigen Person.
- Unter **Wer zuweisen darf** wählen Sie mit **Mitglied wählen** die gewünschten Teammitglieder und übernehmen die Auswahl. Diese Personen sehen die Aufträge des Teams in der **Disposition**, können neue erstellen und die Arbeit zuweisen. Die Freigabe gilt für das Team, nicht für einzelne Standorte. Entfernen aus dieser Auswahl entzieht nur die Freigabe zum Zuweisen, nicht die Mitgliedschaft.

Speichern Sie beide Einstellungen mit **Speichern** am Seitenende. Die Selbstübernahme und das Zuweisen sind unabhängig: Auch bei ausgeschalteter Selbstübernahme kann die Disposition zuweisen. Ohne Selbstübernahme und ohne jemanden unter **Wer zuweisen darf** warnt die Seite: **Im Moment kann niemand Aufträge dieses Teams verteilen. Freie Aufträge bleiben liegen.**

Für Fertigmeldungen und Lieferübergaben muss der Auftrag der handelnden Person zugewiesen sein. Die Cateringvorbereitung darf dagegen jedes Mitglied des zuständigen Teams bestätigen. Wer verteilen darf, bestätigt fremde Arbeit nicht stellvertretend als erledigt. Die [Auftragsanleitung]({{< relref "3VROOMS-Module/PlaceMe/Aufgaben/Auftraege/_index.md" >}}) beschreibt Übernehmen, Zuweisen und die physischen Fertigmeldungen.

## Verwendungen und Speichern prüfen

Unter **Wo es vorkommt** lesen Sie, wo das Team in Regeln, bei Dienstleistern oder weiteren Zuordnungen verwendet wird. Beim [Dienstleister]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/CateringServices/_index.md#lieferteam-und-benachrichtigungen-einrichten" >}}) wählen Sie **Team für Lieferungen**; Ortsausnahmen stehen unter **Regeln → Aufträge → Lieferungen zuteilen**. Die Verwendungen ändern Sie an der genannten Stelle. [Auftragsregeln]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Auftraege/_index.md" >}}) wählen das zuständige Serviceteam; die Regel selbst fügt keine Mitglieder hinzu. **Offene Aufträge ansehen** führt, soweit angeboten, zur Auftragsansicht mit Teamfilter. Der Link erteilt keinen Zugang zu den Aufträgen.

Name, Mitglieder, Selbstübernahme und Personen zum Zuweisen speichern nicht automatisch. Warten Sie vor dem Verlassen oder Neuladen auf **Gespeichert**. **Verwerfen** nimmt nur offene Eingaben zurück. Bei **Inzwischen von jemand anderem gespeichert** prüfen Sie die markierten Angaben und den gespeicherten Wert. Mit **Übernehmen** setzen Sie ihn in Ihren Entwurf; ohne Übernahme behalten Sie beim erneuten Speichern bewusst Ihren eigenen Wert.

## Ein Serviceteam löschen

{{% alert title="Erledigte Aufträge bleiben danach unzugänglich" color="warning" %}}
Nach dem Löschen kann niemand mehr die Aufträge dieses Teams öffnen, auch nicht die erledigten. Die Personen bleiben erhalten. Prüfen Sie vorab, ob der Zugriff auf den bisherigen Arbeitsverlauf weiterhin benötigt wird. Verwenden Sie die klassische Gruppenlöschung nicht als Umweg: Dort werden Serviceteams als Gruppen angezeigt, ohne die offenen Aufträge als Löschsperre zu prüfen.
{{% /alert %}}

1. Speichern oder verwerfen Sie offene Eingaben. Prüfen Sie Mitglieder, offene Arbeit, zusätzliche Berechtigungen und **Wo es vorkommt**. Löschen Sie das Team nur, wenn dessen bisherige Aufträge nicht mehr geöffnet werden müssen.
2. Öffnen Sie **Mehr → Löschen**. Offene Aufträge, Berechtigungszuweisungen oder Verwendungen, auch in inaktiven Regeln, sperren das Löschen. Lesen Sie den Menühinweis und stimmen Sie die nötigen Änderungen ab, statt Zuordnungen nur zur Freigabe der Löschung zu entfernen.
3. Lesen Sie im Bestätigungsdialog die Folgen. Bestätigen Sie nur bei beabsichtigter Löschung **Löschen**. Bei einer zwischenzeitlichen Ablehnung prüfen Sie den aktuellen Stand erneut.

Das Umstellen einer Regel auf ein anderes Team ersetzt keine Prüfung der bereits bestehenden Arbeit oder offener Klärungsfälle. Bereinigen Sie diese mit der Disposition, bevor Sie das bisherige Team entfernen.
