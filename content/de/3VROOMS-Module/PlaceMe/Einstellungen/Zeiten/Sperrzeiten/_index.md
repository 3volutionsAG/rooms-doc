---
title: "Sperrzeiten pflegen"
linkTitle: "Sperrzeiten"
weight: 2
description: 'Einzelne und wiederkehrende Sperrzeiten für Ressourcen und Standortzweige festlegen'
---

Sperrzeiten verhindern Buchungen in den gewählten Zeiträumen, beispielsweise während Wartung oder Betriebsferien. Sie gelten auch innerhalb sonst offener Zeiten. Rechte, Ortsauswahl, Gruppen-Ausnahmen und automatische Speicherung erklärt [Zeiten verwalten]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Zeiten/_index.md" >}}).

## Eine Sperrzeit einrichten

1. Öffnen Sie **Einstellungen → Zeiten → Sperrzeiten** und wählen Sie **Regel hinzufügen**. Stellen Sie den Entwurf auf **Inaktiv**, falls er noch nicht wirken soll.
2. Erfassen Sie **Name der Sperrzeit** mindestens in der Systemsprache. Buchende sehen den Namen; verwenden Sie keine vertraulichen internen Angaben. Übersetzungen ergänzen Sie über die Sprachauswahl.
3. Wählen Sie die Orte und bei Bedarf Ausnahmen. Wählen Sie einen Standort **und darunter**, wenn auch seine Räume betroffen sein sollen.
4. Öffnen Sie **Zeit wählen**. Erfassen Sie Beginn und Ende oder **Ganztägig** und bestätigen Sie mit **Übernehmen**. Über **+ Zeit** ergänzen Sie weitere Zeitfenster derselben Regel. Vorhandene Datums-, Wiederholungs- und Uhrzeitangaben öffnen Sie direkt im Satz der Karte.
5. Prüfen Sie **Trotzdem buchen durch**, den Speicherabschluss und die dargestellten Zeiträume. Aktivieren Sie die geprüfte Regel und kontrollieren Sie die Buchbarkeit an den betroffenen Ressourcen.

Ein Zeitfenster kann einen eigenen Namen tragen; dieser geht bei der Anzeige dem Namen der ganzen Sperrzeit vor. Die eingegebenen Uhrzeiten gelten lokal am Ressourcenstandort. Eine ganztägige Sperre reicht von 00:00 bis 00:00 des Folgetags; die Anzeige benennt die betroffenen ganzen Tage.

## Bestehende Buchungen prüfen

Beim Eintragen oder Ändern einer **aktiven** Sperrzeit zeigt cordivo unter der Karte beispielsweise **3 Buchungen liegen in dieser Zeit**. Dafür müssen Orte und Zeitfenster angegeben sein. Das blosse Öffnen der Seite löst die Prüfung nicht aus; bei inaktiven Regeln erscheint der Hinweis nicht.

Die Zahl umfasst noch nicht beendete, nicht annullierte Buchungen in den betroffenen Zeiträumen, einschliesslich Vor- und Nachlauf sowie betroffener verbundener Räume. Mit **Buchung ansehen** beziehungsweise **Buchungen ansehen** öffnen Sie die gefilterte Buchungsliste in einem neuen Tab. Dafür benötigen Sie zusätzlich **Darf Sektion 'Reservieren' nutzen** (100) oder **Darf Sektion 'Listen' nutzen** (103); die Sichtrechte der einzelnen Buchungen gelten weiterhin.

- **Fehlende Sichtrechte:** Die Gesamtzahl enthält auch Buchungen, die Sie nicht sehen dürfen. Der Hinweis nennt deren Anzahl, verrät aber weder Titel noch Personen. Der Link zeigt nur die für Sie sichtbaren Buchungen; sind alle verborgen, fehlt er. Ziehen Sie die zuständige Buchungsadministration bei.
- **Viele Treffer:** Der Link öffnet höchstens die ersten 500 sichtbaren Buchungen, nach Beginn geordnet. Gibt es mehr, heisst er **Die ersten 500 ansehen**; die Gesamtzahl bleibt vollständig innerhalb des geprüften Zeitraums.
- **Wiederholung ohne Ende:** Die Vorschau ist zeitlich begrenzt, in der Regel auf ein Jahr ab heute beziehungsweise dem späteren Beginn der Wiederholung. **Gezählt bis …** nennt den letzten geprüften Tag. Bei einer Wiederholung mit festem Ende wird bis zu diesem Ende geprüft.

Warten Sie nach einer Änderung auf die aktuelle Prüfung. Findet sie keine Buchung, erscheint kein Hinweis. **Cordivo konnte nicht prüfen, ob Buchungen in dieser Zeit liegen.** ist dagegen keine Entwarnung; kontrollieren Sie die betroffenen Buchungen separat.

{{% alert title="Bestehende Buchungen bleiben bestehen" color="warning" %}}
Der Hinweis verhindert die Speicherung der Sperrzeit nicht. Unter **Zeiten** speichern vollständige Änderungen weiterhin automatisch. cordivo verschiebt oder annulliert keine Buchung aufgrund der Sperrzeit. Klären Sie mit den Verantwortlichen, welche Buchungen mit den nötigen Buchungsrechten verschoben oder annulliert werden müssen.
{{% /alert %}}

## Wiederkehrende Sperrzeiten

Öffnen Sie ein Zeitfenster und wählen Sie **Wiederholen**. Legen Sie Muster und Abstand fest, beispielsweise wöchentlich an ausgewählten Wochentagen. Begrenzen Sie die Wiederholung mit einem Enddatum oder einer Anzahl, wenn sie nicht unbefristet gelten soll. Das Enddatum schliesst den letzten möglichen **Starttag** ein.

Mit den angebotenen Ausnahmetagen lassen Sie einzelne Wiederholungen aus. Eine Ausnahme verlängert eine nach Anzahl begrenzte Wiederholung nicht. Kontrollieren Sie die Vorschau der kommenden Zeiträume, besonders bei einem abweichenden ersten Tag, mehrtägigen Sperren und Wiederholungen über den Jahreswechsel. Eine lokale Uhrzeit bleibt auch bei Sommer- und Winterzeit eine lokale Uhrzeit, keine feste UTC-Uhrzeit.

Das Ändern des wiederkehrenden Zeitfensters betrifft dessen weitere Wiederholungen. Prüfen Sie vor dem Entfernen, ob Sie nur ein Vorkommen ausnehmen oder die ganze Wiederholung entfernen wollen. Das Entfernen des letzten Zeitfensters lässt einen unvollständigen, nicht speicherbaren Entwurf zurück; die bisher gespeicherte Sperre bleibt wirksam. Stellen Sie einen vollständigen Entwurf wieder her und speichern Sie **Inaktiv**, oder verwenden Sie **Regel löschen**, wenn die Sperre nicht mehr wirken soll. Eine gespeicherte Regel ohne zutreffenden Ort sperrt nichts.

## Nur eine Ressource sperren

Auf der [Ressourcenseite]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Ressourcen/_index.md#bestuhlungen-und-sperrzeiten-pflegen" >}}) können Sie mit den dort benötigten Rechten eigene Sperrzeiten der Ressource bearbeiten. Für standortübergreifende Regeln, mehrere Orte und Wiederholungsmuster verwenden Sie diese zentrale Seite. Eine standortweite Sperre lässt sich nicht durch das Löschen einer anderen lokalen Sperre aufheben.

Die ungefilterte zentrale Liste kann eine aktive Sperrzeit einer einzelnen Ressource als Verweis auf deren Ressourcenseite zeigen. Öffnen Sie bei einer Wiederholung dort das Vorkommen mit **Ändern** und folgen Sie **Ganze Wiederholung unter «Zeiten» ändern** zur gefilterten Regelkarte. Speichern oder verwerfen Sie offene Ressourcenänderungen vor dem Wechsel.

Ein Eintrag **Gilt nur für Buchungen über das Portal** wirkt nur in diesem dafür vorgesehenen Buchungskontext. Er ist keine allgemeine Sperre für alle ROOMS-Buchungen.
