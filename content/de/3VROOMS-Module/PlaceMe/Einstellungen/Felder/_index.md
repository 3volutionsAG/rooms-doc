---
title: "Eigene Buchungsfelder verwalten"
linkTitle: "Buchungsfelder"
weight: 15
description: 'Eigene Angaben für Buchungen einrichten, Sichtbarkeit und Pflichtangaben festlegen und Felder zurückziehen'
---

Eigene Felder ergänzen eine Buchung um Angaben, die Ihre Organisation benötigt. Sie bestimmen den Datentyp, die Beschriftung, die Anzeigeorte und wer einen Wert sehen oder ändern darf. Die Reihenfolge der Felder gilt auch im Formular und in den Details.

## Voraussetzung und Zugang

Sie benötigen beide globalen Rechte **Darf Sektion 'Einstellungen' nutzen** (105) und **Darf Konfiguration System verwalten** (26). Öffnen Sie **Einstellungen → Buchungen → Felder** in cordivo.

Diese Verwaltung betrifft **Buchungsfelder**, nicht zusätzliche Felder für Personen oder das eigene Profil. Die klassische ROOMS-Oberfläche bietet keinen allgemeinen Editor für hier konfigurierte Felder. Leiten Sie aus einer Anzeige in cordivo keine Bearbeitungsmöglichkeit in Outlook oder anderen Oberflächen ab.

## Ein Feld hinzufügen

{{% alert title="Gespeicherte Änderungen gelten sofort" color="warning" %}}
Stimmen Sie neue Pflichtangaben, Sichtbarkeitsänderungen und Serienfelder vor dem Speichern ab. Sie können das nächste Bearbeiten vorhandener Buchungen beeinflussen. Das Speichern eines Feldes füllt bestehende Buchungen nicht nachträglich aus.
{{% /alert %}}

1. Wählen Sie **Feld hinzufügen** und erfassen Sie die **Beschriftung**.
2. Prüfen Sie den vorgeschlagenen **Schlüssel** und wählen Sie den **Typ**. Der Schlüssel beginnt mit einem Buchstaben von A bis Z und enthält nur solche Buchstaben, Ziffern und Unterstriche, höchstens 64 Zeichen. Er muss auch gegenüber zurückgezogenen Feldern eindeutig sein; Gross- und Kleinschreibung unterscheidet keine zwei Schlüssel.
3. Öffnen Sie mit **Weiter** das Feldpanel. Ergänzen Sie Beschriftung und Hilfetext in **DE**, **EN** und **FR**, soweit benötigt. Bei einer Auswahl erfassen Sie zuerst die Optionen.
4. Legen Sie unter **Erscheint in** die Anzeigeorte sowie unter **Wer es sieht** und **Wer es ändert** den Zugriff fest. Prüfen Sie **Pflicht**, Formate und **Gilt für die ganze Serie**, bevor Sie speichern.
5. Wählen Sie **Speichern** und warten Sie auf **Feld angelegt.** Prüfen Sie danach mit einer berechtigten und einer eingeschränkten Person die Anzeige und eine abgestimmte Testbuchung. Eine abgeschlossene Testbuchung wird tatsächlich gespeichert.

**Schlüssel und Typ bleiben nach dem Speichern unveränderlich.** Beschriftungen können Sie ändern, ohne den Schlüssel zu ändern. Ein aktives Feld in Gebrauch benötigt mindestens einen Anzeigeort. Soll es nicht mehr erfasst werden, ziehen Sie es zurück statt alle Anzeigeorte zu entfernen.

## Typen und Eingabevorgaben

{{< bootstrap-table "table table-striped" >}}
| Typ | Verwendung und Vorgaben |
| --- | --- |
| **Text**, **Langer Text** | Eine oder mehrere Zeilen. **Höchstens** begrenzt die Zeichenzahl. Ein **Muster** ist ein regulärer Ausdruck; erfassen Sie eine verständliche **Meldung, wenn es nicht passt** und prüfen Sie passende und unpassende Beispiele unter **Ausprobieren**. |
| **Ganze Zahl**, **Dezimalzahl** | Numerischer Wert mit optionalem Bereich **Von** / **Bis**. Die untere Grenze darf nicht grösser sein als die obere. |
| **Datum** | Ein Kalendertag ohne Uhrzeit. |
| **Datum und Zeit** | Ein Zeitpunkt; beachten Sie beim Erfassen und Anzeigen die Zeitzone der Buchungsmaske. |
| **Ja/Nein** | Eine ausdrückliche Antwort. Bei einem Pflichtfeld genügt auch **Nein**; eine unbeantwortete Angabe ist etwas anderes. |
| **Auswahl** | Genau eine Option aus einer Liste, keine Mehrfachauswahl. Jede Option hat einen festen Schlüssel und eine Beschriftung. Bereits gespeicherte Optionen können Sie aus dem Angebot nehmen; vorhandene Werte behalten ihre Bedeutung. |
{{< /bootstrap-table >}}

Auswahloptionen erfassen Sie im Editor mit deutscher Beschriftung. Die Feldbeschriftung und der Hilfetext haben eigene Sprachregister. Engere Längen-, Muster- oder Bereichsvorgaben bereinigen vorhandene Werte nicht automatisch; prüfen Sie die Folgen für die nächste Änderung eines Werts.

## Anzeige und Zugriff festlegen

Unter **Erscheint in** wählen Sie **Formular**, **Details**, **Liste und Spalten**, **Filter**, **Mails und Dokumente** oder **Schnittstelle**. Ein Anzeigeort allein erteilt kein Leserecht. Die Platzierung in Mails und Dokumenten stellt das Feld als Platzhalter bereit; sie fügt den Wert nicht automatisch in jede Vorlage ein.

Für **Wer es sieht** stehen zur Verfügung:

- **Wer die Details sieht**: wie die übrigen vollständigen Buchungsangaben.
- **Alle, die Titel und Zeit sehen**: zusätzlich auch Personen ohne vollständige Details, aber nicht Personen, die nur **Belegt** sehen.
- **Wer ein Recht hat**: wählen Sie die erforderlichen Rechte aus. Prüfen Sie besonders sorgfältig, ob damit vertrauliche Angaben sichtbar werden.

Für **Wer es ändert** wählen Sie **Wer die Buchung ändern darf** oder **Wer ein Recht hat**. Ein zusätzliches Feldrecht ersetzt das Änderungsrecht an der Buchung und den Zugriff auf deren vollständige Details nicht. Fehlende Rechte oder eine Ableitung durch eine [Wertregel]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Buchungsregeln/_index.md#werte-vorbelegen-oder-ableiten" >}}) können den Wert schreibgeschützt lassen.

**Pflicht** gilt für Personen, die das Feld ändern dürfen. Soll eine Angabe nur unter bestimmten Bedingungen erforderlich sein, verwenden Sie eine [Buchungsprüfung]({{< relref "3VROOMS-Module/PlaceMe/Pruefungen/_index.md" >}}).

## Was sehen Buchende?

Im Formular erscheinen die freigegebenen Felder unter **Weitere Angaben**. Pflichtangaben und Formatfehler müssen vor dem Abschluss korrigiert werden. Falls die kompakte Buchung nicht alle benötigten Angaben anbietet, öffnen Sie **Mehr Angaben** in der Kalenderzeile beziehungsweise **Alle Angaben** im Panel. Im Detailpanel und auf der Buchungsseite werden ausgefüllte, für Sie sichtbare Angaben angezeigt; längere Texte lassen sich mit **Mehr zeigen** ausklappen.

Für **Liste und Spalten** freigegebene Felder können in **Übersichten** als Spalten gewählt, sortiert und im CSV-Export ausgegeben werden. Für **Filter** freigegebene Felder bieten ihrem Typ entsprechende Vergleiche, auch für leere Werte und Zahlen- oder Datumsbereiche. Die Feldsichtbarkeit gilt auch dort. Eine fehlende Spalte oder ein fehlender Filter kann daher an Platzierung oder Rechten liegen.

{{% alert title="Serienfelder wirken über den geöffneten Termin hinaus" color="warning" %}}
**Gilt für die ganze Serie** bedeutet eine Änderung für diesen und die folgenden noch nicht begonnenen Termine. Das gilt auch, wenn Sie beim Bearbeiten **Nur dieser Termin** wählen. Prüfen Sie den Hinweis am Feld und den betroffenen Serienumfang vor dem Speichern. Unverändert gelassene Serienfelder behalten die Werte der jeweiligen Termine.
{{% /alert %}}

Eine Kopie oder ein ergänzter Serientermin übernimmt die eigenen Angaben seiner Vorlage. Kontrollieren Sie diese vor dem Speichern; insbesondere können geerbte Angaben für den neuen Termin unpassend sein. Mitgebuchte Teilräume zeigen die Angaben ihrer Hauptbuchung statt eigener unabhängiger Werte.

## Ändern, Konflikte und Zurückziehen

Öffnen Sie ein Feld, ändern Sie seine Eigenschaften und wählen Sie ausdrücklich **Speichern**. **Abbrechen** speichert die Eingaben im Panel nicht. Speichern Sie vor dem Wechsel zu einem anderen Feld oder Einstellungsbereich; eine Rückfrage ist kein allgemeiner Schutz für jede ungespeicherte Änderung. Umordnen in der Liste, Zurückziehen und Wiederaktivieren sind eigene Speicheraktionen.

Bei **Jemand hat die Felder inzwischen geändert.** wurde Ihre Speicherung nicht übernommen. Prüfen Sie den nun gespeicherten Stand. Hat jemand dasselbe Feld geändert, zeigt das Panel dessen aktuellen Stand; erfassen Sie Ihre Änderung erneut. Wiederholen Sie das Speichern erst nach diesem Vergleich.

Mit **Zurückziehen** und der anschliessenden Bestätigung entfernen Sie das Feld aus dem Formular. Es wird nicht gelöscht: Gespeicherte Werte bleiben in den dafür freigegebenen Details, Listen und Filtern gemäss den Leserechten erhalten. **Wieder aktivieren** bietet das Feld erneut an. Eine bereits gespeicherte Auswahloption nehmen Sie ebenfalls aus dem Angebot, statt ihren Schlüssel für eine andere Bedeutung wiederzuverwenden.

Bei **Kommt aus einem alten Plugin** ist das Zurückziehen gesperrt. Verändern Sie solche bestehenden Vorgaben nicht als Umgehung einer Buchungssperre; stimmen Sie die Änderung mit Ihrer ROOMS-Betreuung ab. Kundenindividuelle Erweiterungen und ihre Ablösung sind nicht Teil dieser Anleitung.
