---
title: "Öffnungszeiten festlegen"
linkTitle: "Öffnungszeiten"
weight: 1
description: 'Wochenpläne, Saisonpläne und abweichende Daten für Standorte und Ressourcen sicher einrichten'
---

Öffnungszeiten bestimmen die offenen Zeiten eines Standorts mit allem darunter oder einer einzelnen Ressource. Ohne eine zutreffende Öffnungszeitenvorgabe ist offen; Sperrzeiten, Feiertage und andere Buchungsregeln gelten trotzdem. Voraussetzungen und Gruppen-Ausnahmen beschreibt [Zeiten verwalten]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Zeiten/_index.md" >}}).

## Welche Öffnungszeiten gelten?

Für jeden Tag wird zuerst der **engste Ort mit einer Vorgabe für diesen Tag** bestimmt: die Ressource vor ihrem Standort, dieser vor den weiter oben liegenden Standorten. Erst an diesem entscheidenden Ort gilt die Rangfolge:

1. **Daten** für den einzelnen Tag;
2. ein laufender **Saisonplan**;
3. der **Wochenplan**.

So kann ein eigener Wochenplan der Ressource einer Datumsregel an einem übergeordneten Standort vorgehen. Die Ausnahme **Trotzdem buchen durch** kommt von der entscheidenden Regel; eine ausgenommene Person fällt nicht auf die Öffnungszeiten eines weiter entfernten Orts zurück.

## Einen Plan oder einzelne Daten einrichten

1. Öffnen Sie **Einstellungen → Zeiten → Öffnungszeiten** und wählen Sie **Regel hinzufügen**.
2. Wählen Sie **Wochenplan**, **Saisonplan** oder **Daten** und den Ort. Eine Regel hat genau einen Standort mit allem darunter oder eine Ressource, keine Liste von Ortsausnahmen.
3. Bearbeiten Sie die Tage mit **Zu Zeiten offen**, **Ganztags offen** oder **Geschlossen**. Im Wochenplan können Sie mit **Wie [übergeordneter Ort]** dessen Vorgabe verwenden. Ergänzen Sie bei Bedarf mehrere Zeitfenster am selben Tag, beispielsweise für eine Mittagspause.
4. Prüfen Sie den Ort und **Trotzdem buchen durch** und bestätigen Sie mit **Speichern**. Solange **Zeiten ändern** offen ist, warten auch dort geänderte Orts- und Gruppenangaben auf dieses Speichern.
5. Kontrollieren Sie den gespeicherten Plan und die Buchbarkeit an betroffenen Tagen. Testen Sie insbesondere abweichende Daten, Wochenenden und Grenzen eines Saisonplans.

Ausserhalb von **Zeiten ändern** speichern Ortswahl, Gruppen-Ausnahmen und Aktivstatus automatisch. **Abbrechen** verwirft den noch offenen Planentwurf, nicht frühere erfolgreiche Speicherungen. Die [gemeinsamen Hinweise zu Konflikten und Löschung]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Zeiten/_index.md#sicher-bearbeiten-und-speichern" >}}) gelten ebenfalls.

### Wochenplan

Ein Ort hat höchstens einen Wochenplan. Er beschreibt die gewöhnlichen Wochentage und gilt auch für vergangene Tage. Ein Tag ohne eigene Wochenvorgabe übernimmt die Vorgabe eines übergeordneten Orts; ohne solche Vorgabe ist offen. Verwenden Sie **Geschlossen**, wenn an diesem Wochentag ausdrücklich geschlossen sein soll.

### Saisonplan

Ein Saisonplan ist ein Wochenplan mit **Beginn und Ende**, beide Tage eingeschlossen. Er ersetzt in diesem Zeitraum die **ganze Woche**: Ein Wochentag ohne Zeiten ist geschlossen, nicht vom normalen Wochenplan übernommen.

Beispiel: Der Wochenplan öffnet Montag bis Samstag von 08:00–18:00. Ein Saisonplan für Juli und August öffnet nur Montag bis Freitag von 09:00–16:00. Samstags ist in diesem Zeitraum geschlossen.

Am selben Ort dürfen sich Saisonpläne nicht überschneiden. Auch deaktivierte Pläne belegen ihren Zeitraum; eine Deaktivierung erlaubt keinen zweiten überlappenden Plan.

### Einzelne Daten

Mit **Daten** überschreiben Sie einzelne Tage, beispielsweise den 24. Dezember mit 08:00–12:00 oder einen einzelnen Sonntag mit **Geschlossen**. Zwei Datumsregeln am selben Ort dürfen nicht denselben Tag enthalten, auch nicht in deaktivierten Regeln. Ein Tag kann nicht zugleich offene Zeiten und **Geschlossen** enthalten.

## Mittagspausen und Zeiten über Mitternacht

Die **gesamte eigentliche Buchung** muss innerhalb offener Zeit liegen, nicht nur Beginn und Ende. Bei 08:00–12:00 und 13:00–17:00 wird eine Buchung von 11:00–14:00 abgewiesen. Aneinandergrenzende oder überlappende offene Zeitfenster gelten dagegen als zusammenhängend offen.

Ein Nachtfenster gehört zu seinem **Starttag**. Samstag 22:00–06:00 reicht bis Sonntagmorgen. Eine frühere Ende-Uhrzeit bedeutet den Folgetag; für einen ganzen offenen Tag verwenden Sie **Ganztags offen**, nicht gleiche Beginn- und Ende-Uhrzeiten.

Nur eine für den Folgetag entscheidende **Datumsregel mit Geschlossen** schneidet einen solchen Überhang ab 00:00 ab. Ein geschlossener Sonntag im Wochen- oder Saisonplan allein beendet das Samstagsfenster nicht vorzeitig. Prüfen Sie solche Ausnahmen auch am betroffenen Folgetag.

Die Uhrzeiten gelten in der Zeitzone der Ressource. Ein Standortplan kann deshalb für Ressourcen in mehreren Zeitzonen zu unterschiedlichen UTC-Zeiträumen führen. Eine Änderung der Öffnungszeiten kann auch das Speichern eines bestehenden Termins mit unveränderten Zeiten verhindern, sofern dessen handelnde Person nicht ausgenommen ist.
