---
title: "Feiertage pflegen und importieren"
linkTitle: "Feiertage"
weight: 3
description: 'Benannte Feiertage mit ihren Orten und Gruppen-Ausnahmen erfassen, aus Dateien ergänzen oder kopieren'
---

Ein Feiertag ist eine Sperre mit benannten Tagen. Derselbe Feiertag kann für viele Orte gelten; eine Änderung seiner Tage oder Gruppen-Ausnahmen betrifft den gesamten Geltungsbereich. Voraussetzungen und Ortsauswahl stehen unter [Zeiten verwalten]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Zeiten/_index.md" >}}).

## Feiertage erfassen und ändern

1. Öffnen Sie **Einstellungen → Zeiten → Feiertage** und wählen Sie **Regel hinzufügen**. Stellen Sie den Entwurf auf **Inaktiv**, wenn er noch nicht wirken soll.
2. Erfassen Sie den Namen mindestens in der Systemsprache und wählen Sie die Orte. Prüfen Sie **Trotzdem buchen durch**.
3. Ergänzen Sie direkt an der Karte über **+ Tag** ein Datum. Öffnen Sie den Namen des Tags, ergänzen Sie bei Bedarf Übersetzungen und bestätigen Sie mit **Übernehmen**. Über **Einmalig** beziehungsweise **Jedes Jahr** wählen Sie die angebotene Wiederholung. Prüfen Sie bei Tagen mit Uhrzeiten auch den angezeigten Beginn und das Ende am selben oder nächsten Tag.
4. Warten Sie nach jeder Änderung auf den Speicherabschluss. Die Karte speichert vollständige Änderungen automatisch. Aktivieren Sie den Feiertag nach der Prüfung. Mit **Alle zeigen** sehen Sie weitere kommende Tage; vergangene Tage bleiben gespeichert, auch wenn die Karte sie nicht anzeigt.

Ein Feiertag ohne Tage bleibt als Definition erhalten, sperrt aber nichts. Übersetzungen pflegen Sie über die Sprachauswahl. Zum Entfernen öffnen Sie das Datum und wählen **Tag entfernen**. Das Entfernen eines mit **Jedes Jahr** wiederholten Tags entfernt dessen jährliche Wiederholung, nicht nur den Termin des aktuellen Jahres.

## Tage aus einer Datei importieren

Importieren ergänzt neue Tage; vorhandene Tage werden dadurch nicht pauschal ersetzt. Unterstützt sind **ICS** und **CSV** mit Datum und Name. Der Import ist auf **1000 Einträge** begrenzt.

1. Öffnen Sie einen bearbeitbaren, bereits gespeicherten Feiertag und wählen Sie an dessen Karte **Importieren**, danach **Datei wählen**. Ist die Liste leer, legen Sie zuerst mit **Regel hinzufügen** einen Feiertag mit Name und Ort an und warten auf dessen Speicherung. Zum Vorbereiten ohne sofortige Sperrwirkung speichern Sie diese Karte zunächst **Inaktiv** und importieren danach in diesen bestehenden Feiertag.
2. Wählen Sie im Importdialog den bestehenden Feiertag oder legen Sie einen neuen an. Bei einem neuen Feiertag bestimmen Sie Name und Orte; er wird bei der Übernahme **Aktiv** mit **Trotzdem buchen durch: Niemand** angelegt. Diese neue Regel sperrt nach erfolgreicher Übernahme unmittelbar. Für eine vorherige Prüfung ohne Wirkung verwenden Sie stattdessen eine bereits gespeicherte inaktive Karte.
3. Wählen Sie **Sprache der Namen** und gehen Sie mit **Weiter** zur Vorschau.
4. Prüfen Sie jeden Eintrag: **Neu** wird ergänzt, **Schon da** ist im ausgewählten Feiertag bereits vorhanden, **Nicht lesbar** wird nicht übernommen. Kontrollieren Sie insbesondere Datumsgrenzen und die Orte bei Dateien mit Zeitzonen.
5. Korrigieren Sie unerwartete oder unlesbare Einträge in der Quelldatei. Wenn die Vorschau stimmt, bestätigen Sie mit **N Tage übernehmen** und prüfen Sie die gespeicherten Tage und den Geltungsbereich.

Eine einfache unbefristete jährliche ICS-Wiederholung kann als **Jedes Jahr** übernommen werden. Andere Wiederholungen werden nicht als allgemeine Kalender-Serie importiert; **Nur der erste Tag** weist auf die Übernahme nur des ersten verwendbaren Termins hin. Auch der 29. Februar wird nicht als solche jährliche Wiederholung übernommen. Ergänzen oder korrigieren Sie die benötigten Tage bewusst, statt von einer vollständigen Serienübernahme auszugehen.

Die Prüfung auf vorhandene Tage erfolgt innerhalb des gewählten Feiertags anhand des lokalen Zeitraums und des Namens in der Importsprache. Ein gleicher Name allein macht einen Tag nicht zum Duplikat. Unklare Zeitzonen oder mehrdeutige beziehungsweise nicht vorhandene Uhrzeiten an einer Zeitumstellung können einen Import verhindern. Die Vorschau ist massgebend; ändern Sie nicht die Standortzeitzone nur, um die Datei einlesen zu können.

## Für andere Orte kopieren

Verwenden Sie **Weitere Aktionen → Kopieren** an der Feiertagskarte, wenn die gleichen Tage an anderen Orten mit eigenen Einstellungen gelten sollen, beispielsweise mit anderen Gruppen unter **Trotzdem buchen durch**.

1. Warten Sie, bis die Ausgangskarte gespeichert ist, und öffnen Sie **Weitere Aktionen → Kopieren**.
2. Wählen Sie die Orte der Kopie. Prüfen Sie **[Orte] im Original ausnehmen**; diese Option ist, wenn verfügbar, zunächst eingeschaltet.
3. Prüfen Sie die angezeigten Folgen und bestätigen Sie mit **Kopieren**.
4. Kontrollieren Sie Original und Kopie einschliesslich Aktivstatus, Tagen und Gruppen-Ausnahmen. Die Kopie übernimmt diese Vorgaben zunächst und ist danach unabhängig bearbeitbar.

{{% alert title="Überlappende Feiertage können weiter sperren" color="warning" %}}
Bleibt das Original an den kopierten Orten wirksam, müssen Buchende auch von dessen Sperre ausgenommen sein. Eine grosszügigere Ausnahme nur in der Kopie genügt dann nicht. Eine schreibgeschützte Vorlage dürfen Sie an eigene verwaltete Orte kopieren; das Original bleibt dabei unverändert.
{{% /alert %}}
