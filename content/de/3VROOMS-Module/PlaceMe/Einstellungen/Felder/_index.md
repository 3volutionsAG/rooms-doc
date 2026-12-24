---
title: "Eigene Felder für Buchungen und Personen verwalten"
linkTitle: "Eigene Felder"
weight: 15
description: 'Felder unter System einrichten, Buchungsregeln direkt am Feld bearbeiten und Personenfelder für Formular und Details freigeben'
---

Eigene Felder ergänzen Buchungen oder Personen um Angaben, die Ihre Organisation benötigt. Sie bestimmen den Datentyp, die Beschriftung, die Anzeigeorte und wer einen Wert sehen oder ändern darf. Buchungs- und Personenfelder werden getrennt verwaltet; ein gleich benanntes Feld überträgt keine Werte zwischen beiden Objekten.

## Voraussetzung und Zugang

Sie benötigen beide globalen Rechte **Darf Sektion 'Einstellungen' nutzen** (105) und **Darf Konfiguration System verwalten** (26). Öffnen Sie **Einstellungen → System → Felder** in cordivo. Unter **Felder für** wählen Sie **Buchungen** oder **Personen**. Die Auswahl zeigt die Anzahl aktiver Felder je Objekt.

Die folgenden Abschnitte beschreiben **Buchungsfelder**. Für die Konfiguration und die Grenzen von Personenfeldern siehe [Personenfelder einrichten](#personenfelder-einrichten). Die klassische ROOMS-Oberfläche bietet keinen allgemeinen Editor für hier konfigurierte Buchungsfelder. Leiten Sie aus einer Anzeige in cordivo keine Bearbeitungsmöglichkeit in Outlook oder anderen Oberflächen ab.

## Ein Feld hinzufügen

{{% alert title="Gespeicherte Änderungen gelten sofort" color="warning" %}}
Stimmen Sie neue Pflichtangaben, Sichtbarkeitsänderungen und Serienfelder vor dem Speichern ab. Sie können das nächste Bearbeiten vorhandener Buchungen beeinflussen. Das Speichern eines Feldes füllt bestehende Buchungen nicht nachträglich aus.
{{% /alert %}}

1. Wählen Sie unter **System → Felder → Buchungen** die Aktion **Feld hinzufügen**. Erfassen Sie im Dialog **Neues Feld** die deutsche **Beschriftung** und wählen Sie den **Typ**.
2. Öffnen Sie mit **Weiter** das Feldpanel. Ergänzen Sie Beschriftung und Hilfetext in **DE**, **EN** und **FR**, soweit benötigt. Bei einer Auswahl erfassen Sie zuerst die Optionen.
3. Legen Sie unter **Erscheint in** die Anzeigeorte sowie unter **Sichtbar für** und **Bearbeitbar für** den Zugriff fest. Prüfen Sie **Pflichtfeld**, Formate und **Gilt für die ganze Serie**, bevor Sie speichern.
4. Wählen Sie **Speichern** und warten Sie auf **Feld angelegt.**
5. Prüfen Sie danach mit einer berechtigten und einer eingeschränkten Person die Anzeige und eine abgestimmte Testbuchung. Eine abgeschlossene Testbuchung wird tatsächlich gespeichert.

cordivo erzeugt die technische Kennung beim Speichern aus der deutschen Beschriftung. Für ein hier hinzugefügtes Feld sind die Kennungen vorhandener, zurückgezogener und gelöschter Felder belegt. Sie müssen keine Kennung eingeben. Nach dem Speichern können Sie sie unter **Technische Angaben → Kennung** schreibgeschützt nachsehen, etwa für Vorlagen.

**Kennung und Typ bleiben nach dem Speichern unveränderlich.** Beschriftungen können Sie ändern, ohne die Kennung zu ändern. Ein aktives Feld in Gebrauch benötigt mindestens einen Anzeigeort. Soll es nicht mehr erfasst werden, ziehen Sie es zurück statt alle Anzeigeorte zu entfernen.

## Typen und Eingabevorgaben

{{< bootstrap-table "table table-striped" >}}
| Typ | Verwendung und Vorgaben |
| --- | --- |
| **Text**, **Langer Text** | Eine oder mehrere Zeilen mit höchstens **4000 Zeichen**. Unter **Höchstens** können Sie eine kleinere Grenze setzen. Bleibt die Angabe leer, gelten weiterhin 4000 Zeichen. Ein **Muster** ist ein regulärer Ausdruck; erfassen Sie eine verständliche **Meldung, wenn es nicht passt** und prüfen Sie passende und unpassende Beispiele unter **Ausprobieren**. |
| **Ganze Zahl**, **Dezimalzahl** | Numerischer Wert mit optionalem Bereich **Von** / **Bis**. Die untere Grenze darf nicht grösser sein als die obere. |
| **Datum** | Ein Kalendertag ohne Uhrzeit. |
| **Datum und Zeit** | Ein Zeitpunkt; beachten Sie beim Erfassen und Anzeigen die Zeitzone der Buchungsmaske. |
| **Ja/Nein** | Eine ausdrückliche Antwort. Bei einem Pflichtfeld genügt auch **Nein**; eine unbeantwortete Angabe ist etwas anderes. |
| **Auswahl** | Genau eine Option aus einer Liste, keine Mehrfachauswahl. Jede Option hat eine Beschriftung je Sprache und eine automatisch erzeugte, feste Kennung. Bereits gespeicherte Optionen können Sie aus dem Angebot nehmen; vorhandene Werte behalten ihre Bedeutung. |
{{< /bootstrap-table >}}

Unter **Optionen** wählen Sie **Option hinzufügen** und erfassen die deutsche Beschriftung. Mit den dortigen Registern **DE**, **EN** und **FR** übersetzen Sie die Optionen unabhängig von Feldbeschriftung und Hilfetext. Eine neue Option beginnt auf **DE**. Fehlt eine Übersetzung, zeigt cordivo die deutsche Beschriftung; im Editor steht sie als Platzhalter. Die Kennung einer neuen Option entsteht beim Speichern und bleibt auch erhalten, wenn Sie die Option aus dem Angebot nehmen.

Engere Längen-, Muster- oder Bereichsvorgaben bereinigen vorhandene Werte nicht automatisch; prüfen Sie die Folgen für die nächste Änderung eines Werts.

## Standardwerte für Datumsfelder

Bei **Datum** und **Datum und Zeit** legen Sie im Feldpanel unter **Standardwert** fest, was eine neue Buchung in einem leer gelassenen Feld übernimmt:

{{< bootstrap-table "table table-striped" >}}
| Typ | Auswahl und Bedeutung |
| --- | --- |
| **Datum** | **Keiner**: kein Standardwert. **Heute**: der Tag, an dem die Buchung angelegt wird, in der Zeitzone des Ressourcenstandorts. **Ein festes Datum**: der gewählte Kalendertag für jede neue Buchung. |
| **Datum und Zeit** | **Keiner**: kein Standardwert. **Jetzt**: der Zeitpunkt, an dem die Buchung angelegt wird. **Ein fester Zeitpunkt**: derselbe gewählte Zeitpunkt für jede neue Buchung. |
{{< /bootstrap-table >}}

**Heute** und **Jetzt** beziehen sich auf das Anlegen der Buchung, nicht auf ihren geplanten Beginn. Bei einem festen Zeitpunkt erfassen Sie Tag und Uhrzeit in der Zeitzone Ihres Profils; ist diese im Browser nicht verwendbar, gilt die Browserzeitzone. Prüfen Sie die Eingabe und wählen Sie ausdrücklich **Speichern**. Bei unlesbaren Eingaben oder einem Hinweis zur Zeitumstellung korrigieren Sie die betroffene Angabe, bevor Sie erneut speichern.

Der Standardwert wird beim Speichern der neuen Buchung eingesetzt, wenn das Feld leer bleibt. Das gilt auch für ein Datums-Pflichtfeld: Es muss beim Anlegen nicht manuell ausgefüllt werden. Ein selbst eingetragener Wert bleibt erhalten, soweit keine Wertregel ihn ableitet. Eine passende Wertregel zur Vorbelegung hat Vorrang vor dem Standardwert des Feldes.

Bestehende Buchungen behalten ihre Werte, auch leere. Wer das Feld bearbeiten darf, kann den gespeicherten Wert ändern oder leeren, sofern Pflichtangaben und Wertregeln dies zulassen. Ein **Heute**- oder **Jetzt**-Wert wird bei späteren Änderungen der Buchung nicht laufend aktualisiert. Die Standardwerte gelten auch beim Anlegen in der klassischen ROOMS-Oberfläche; daraus folgt dort kein allgemeiner Feldeditor.

Bei einem Feld aus einem alten Plugin ist der angezeigte Standardwert gesperrt und bleibt beim Speichern erhalten. Stimmen Sie Änderungen solcher Vorgaben mit Ihrer ROOMS-Betreuung ab.

## Anzeige und Zugriff festlegen

Unter **Erscheint in** wählen Sie **Formular**, **Details**, **Liste und Spalten**, **Filter**, **Mails und Dokumente** oder **Schnittstelle**. Ein Anzeigeort allein erteilt kein Leserecht. Die Platzierung in Mails und Dokumenten stellt das Feld als Platzhalter bereit; sie fügt den Wert nicht automatisch in jede Vorlage ein.

Für **Sichtbar für** stehen zur Verfügung:

- **Alle, die die Details sehen**: wie die übrigen vollständigen Buchungsangaben.
- **Alle, die Titel und Zeit sehen**: zusätzlich auch Personen ohne vollständige Details, aber nicht Personen, die nur **Belegt** sehen.
- **Nur mit einem bestimmten Recht**: wählen Sie unter **Rechte** mindestens ein Recht aus. Prüfen Sie besonders sorgfältig, ob damit vertrauliche Angaben sichtbar werden.

Für **Bearbeitbar für** wählen Sie **Alle, die die Buchung bearbeiten dürfen** oder **Nur mit einem bestimmten Recht** und die zugehörigen **Rechte**. Ein zusätzliches Feldrecht ersetzt das Änderungsrecht an der Buchung und den Zugriff auf deren vollständige Details nicht. Fehlende Rechte oder eine Ableitung durch eine [Wertregel]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Buchungsregeln/_index.md#werte-vorbelegen-oder-ableiten" >}}) können den Wert schreibgeschützt lassen.

**Pflichtfeld** gilt für Personen, die das Feld ändern dürfen. Soll eine Angabe nur unter bestimmten Bedingungen erforderlich sein, verwenden Sie eine [Buchungsprüfung]({{< relref "3VROOMS-Module/PlaceMe/Pruefungen/_index.md" >}}).

## Was sehen Buchende?

Im Formular erscheinen die freigegebenen Felder unter **Weitere Angaben**. Pflichtangaben und Formatfehler müssen vor dem Abschluss korrigiert werden. Bei **Höchstens … Zeichen.** kürzen Sie den Text auf die angezeigte Grenze, bevor Sie erneut speichern. Falls die kompakte Buchung nicht alle benötigten Angaben anbietet, öffnen Sie **Mehr Angaben** in der Kalenderzeile beziehungsweise **Alle Angaben** im Panel. Im Detailpanel und auf der Buchungsseite werden ausgefüllte, für Sie sichtbare Angaben angezeigt; längere Texte lassen sich mit **Mehr zeigen** ausklappen.

Für **Liste und Spalten** freigegebene Felder können in **Übersichten** als Spalten gewählt, sortiert und im CSV-Export ausgegeben werden. Für **Filter** freigegebene Felder bieten ihrem Typ entsprechende Vergleiche, auch für leere Werte und Zahlen- oder Datumsbereiche. Die Feldsichtbarkeit gilt auch dort. Eine fehlende Spalte oder ein fehlender Filter kann daher an Platzierung oder Rechten liegen.

{{% alert title="Serienfelder wirken über den geöffneten Termin hinaus" color="warning" %}}
**Gilt für die ganze Serie** bedeutet eine Änderung für diesen und die folgenden noch nicht begonnenen Termine. Das gilt auch, wenn Sie beim Bearbeiten **Nur dieser Termin** wählen. Prüfen Sie den Hinweis am Feld und den betroffenen Serienumfang vor dem Speichern. Unverändert gelassene Serienfelder behalten die Werte der jeweiligen Termine.
{{% /alert %}}

Eine Kopie oder ein ergänzter Serientermin übernimmt die eigenen Angaben seiner Vorlage. Kontrollieren Sie diese vor dem Speichern; insbesondere können geerbte Angaben für den neuen Termin unpassend sein. Mitgebuchte Teilräume zeigen die Angaben ihrer Hauptbuchung statt eigener unabhängiger Werte.

## Regeln direkt am Buchungsfeld bearbeiten

Öffnen Sie ein bereits gespeichertes Buchungsfeld und wählen Sie **Regeln** neben **Feld**. Das Register zeigt zwei Gruppen:

- **Werte**: Regeln, die dieses Feld vorbelegen oder ableiten. Das Zielfeld ist hier fest vorgegeben. Die Anzeige nennt ihre Positionen auf der Seite **Werte**; die erste passende Regel je Feld gilt.
- **Prüfungen**: Regeln, deren Bedingungen dieses Buchungsfeld lesen. Jede passende Prüfung kann die Buchung ablehnen. Es werden nicht automatisch sämtliche anderen Regelarten angezeigt, die das Feld ebenfalls verwenden könnten.

Die Regelanzahl unter einem Feld in der Liste zählt diese Wert- und Prüfregeln zusammen, auch inaktive. Sie ist kein Nachweis, dass das Feld von keiner anderen Konfiguration verwendet wird.

1. Öffnen Sie das Register **Regeln** und prüfen Sie die vorhandenen Karten und ihre Geltungsbereiche.
2. Bearbeiten Sie die hervorgehobenen Wörter einer Karte oder wählen Sie **Regel hinzufügen** unter **Werte** beziehungsweise **Prüfungen**, um eine Regel für dieses Feld hinzuzufügen. Diese Aktionen stehen erst zur Verfügung, wenn das aktive Feld in der Regelauswahl angeboten wird. Eine neue Regel kommt ans Ende ihrer jeweiligen Regelseite. Stellen Sie den Entwurf vor dem Vervollständigen auf **Inaktiv**, wenn er noch nicht wirken soll.
3. Vervollständigen Sie das Ergebnis und die Bedingungen. Bestätigen Sie Eingaben und Mehrfachauswahlen mit **Übernehmen**, wo angeboten. Eine neue Wertregel beginnt ohne Bedingung; Ressourcen, Vorgänge und Benutzergruppen begrenzen sie weiterhin. Prüfen Sie eine neue Prüfregel samt Meldung und Bedingung für dieses Feld.
4. Warten Sie auf **Gespeichert**. Für die Reihenfolge und den Vergleich mit anderen Regeln öffnen Sie den Link **Werte** oder **Prüfungen** über der jeweiligen Gruppe. Prüfen Sie insbesondere allgemeine Wertregeln oberhalb spezieller Fälle.

{{% alert title="Regeln speichern unabhängig vom Feld" color="warning" %}}
Hier bearbeiten Sie dieselben zentralen Regeln wie unter **Regeln → Buchungen**, keine Kopien. Vollständige Regeländerungen speichern automatisch und wirken nach erfolgreicher Speicherung. **Abbrechen** im Register **Feld** verwirft nur ungespeicherte Feldeigenschaften, nicht bereits gespeicherte Regeländerungen. Auch **Schliessen** ist kein Rückgängigmachen. Warten Sie vor dem Verlassen auf **Gespeichert** und prüfen Sie die [Speicherstatus und Konflikte]({{< relref "3VROOMS-Module/PlaceMe/Farben/_index.md#speicherstatus-und-konflikte" >}}).
{{% /alert %}}

## Ändern, Konflikte und Zurückziehen

Öffnen Sie ein Feld, ändern Sie seine Eigenschaften im Register **Feld** und wählen Sie ausdrücklich **Speichern**. **Abbrechen** speichert diese Feldeigenschaften nicht; bereits gespeicherte Regeln bleiben erhalten. Speichern Sie vor dem Wechsel zu einem anderen Feld oder Einstellungsbereich; eine Rückfrage ist kein allgemeiner Schutz für jede ungespeicherte Änderung. Umordnen in der Liste, Zurückziehen und Wiederaktivieren sind eigene Speicheraktionen.

Bei **Jemand hat die Felder inzwischen geändert.** wurde Ihre Speicherung nicht übernommen. Prüfen Sie den nun gespeicherten Stand. Hat jemand dasselbe Feld geändert, zeigt das Panel dessen aktuellen Stand; erfassen Sie Ihre Änderung erneut. Wiederholen Sie das Speichern erst nach diesem Vergleich.

Mit **Zurückziehen** und der anschliessenden Bestätigung entfernen Sie das Feld aus dem Formular. Es wird nicht gelöscht: Gespeicherte Werte bleiben in den dafür freigegebenen Details, Listen und Filtern gemäss den Leserechten erhalten. **Wieder aktivieren** bietet das Feld erneut an. Eine bereits gespeicherte Auswahloption nehmen Sie ebenfalls aus dem Angebot, statt ihren Schlüssel für eine andere Bedeutung wiederzuverwenden.

Bei **Kommt aus einem alten Plugin** ist das Zurückziehen gesperrt. Verändern Sie solche bestehenden Vorgaben nicht als Umgehung einer Buchungssperre; stimmen Sie die Änderung mit Ihrer ROOMS-Betreuung ab. Kundenindividuelle Erweiterungen und ihre Ablösung sind nicht Teil dieser Anleitung.

## Ein zurückgezogenes Feld endgültig löschen

**Zurückziehen** bewahrt die Werte und erlaubt **Wieder aktivieren**. **Löschen** entfernt dagegen das Feld endgültig aus den Einstellungen. Verwenden Sie es nur für entbehrliche Felder, etwa ein unbenutztes Testfeld. Ein aktives Feld müssen Sie zuerst zurückziehen.

Ein hier neu hinzugefügtes Feld erhält eine andere Kennung als ein gelöschtes Feld, auch bei gleicher Beschriftung. Alte Werte oder Übersichtsverweise auf die gelöschte Kennung werden diesem neuen Feld nicht zugeordnet. Soll das bestehende Feld erhalten bleiben, lassen Sie es zurückgezogen und verwenden Sie bei Bedarf **Wieder aktivieren** statt **Löschen**.

1. Öffnen Sie das Feld unter **Zurückgezogen**. Prüfen Sie, ob Sie es endgültig entfernen oder später wieder aktivieren möchten.
2. Wählen Sie **Löschen**. Solange Buchungen Werte enthalten oder deren Anzahl noch nicht geladen ist, bleibt die Aktion gesperrt. Bei vorhandenen Werten nennt das Panel die Anzahl der Buchungen.
3. Prüfen Sie **Feld «…» löschen?** und bestätigen Sie nur das gewünschte Feld mit **Löschen**. **Behalten** schliesst die Rückfrage ohne Löschung.
4. Warten Sie auf **Feld «…» gelöscht.** Das Panel schliesst sich und das Feld verschwindet aus der Liste.

Das Löschen kann auch bei null aktuellen Werten abgelehnt werden. Das Panel nennt den Grund:

- Ein Buchungsverlauf enthält noch einen Wert des Felds.
- Die Konfiguration der klassischen ROOMS-Oberfläche führt das Feld noch. Klären Sie dies mit Ihrer ROOMS-Betreuung.
- Eine Regel verwendet es.
- Eine gespeicherte Ansicht verwendet es als Filter, Spalte oder Sortierung. Bei einer privaten Ansicht einer anderen Person bleibt deren Name verborgen; die besitzende Person muss die Verwendung dort entfernen.

Entfernen Sie keine benötigten Regeln, Ansichten oder Verlaufsdaten nur, um eine Löschung zu erzwingen. Lassen Sie das Feld im Zweifel zurückgezogen. Bei einer zwischenzeitlichen Änderung prüfen Sie den aktuellen Stand, bevor Sie die Aktion erneut ausführen.

## Personenfelder einrichten

Unter **Einstellungen → System → Felder → Personen** verwalten Sie die Definitionen eigener Personenfelder. Die Werte erfassen Sie unter **Neue Person**, auf der Seite einer Person oder im eigenen **Profil**; siehe [Weitere Angaben]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Personen/_index.md#weitere-angaben" >}}). Anzeigeorte und Feldzugriff bestimmen, was dort angeboten wird.

1. Wählen Sie **Feld hinzufügen**, erfassen Sie die deutsche **Beschriftung** und wählen Sie den **Typ**.
2. Öffnen Sie mit **Weiter** das Panel und ergänzen Sie Beschriftungen, Hilfetexte und gegebenenfalls Auswahloptionen in **DE**, **EN** und **FR**. Wählen Sie **Formular** für die Eingabe und bei Bedarf **Details** für die Anzeige gespeicherter Werte. Legen Sie **Sichtbar für**, **Bearbeitbar für**, **Pflichtfeld** und die Eingabevorgaben fest.
3. Wählen Sie **Speichern** und warten Sie auf **Feld angelegt.** Die Definition ist damit gespeichert, aber noch kein Wert auf einer Person erfasst.
4. Prüfen Sie die Felder in **Neue Person** und auf einer Personenseite mit den vorgesehenen Berechtigungen. **Anlegen** erstellt tatsächlich eine Person; stimmen Sie einen solchen Test vorher ab.

Für Personenfelder gelten dieselben [Typen und Eingabevorgaben](#typen-und-eingabevorgaben), insbesondere die Obergrenze von **4000 Zeichen** für **Text** und **Langer Text**. Eine kleinere Grenze unter **Höchstens** gilt auch hier. Zusätzlich beachten Sie:

- **Sichtbar für** bietet **Alle, die die Person sehen** oder **Nur mit einem bestimmten Recht**. **Bearbeitbar für** bietet **Alle, die die Person bearbeiten dürfen** oder ein bestimmtes Recht. Ein Feldrecht ersetzt weder den Zugriff auf die Person noch deren Bearbeitungsberechtigung.
- Personenfelder haben weder **Gilt für die ganze Serie** noch ein Register **Regeln**.
- **Pflichtfeld** verlangt eine Angabe von Personen, die das Feld bearbeiten dürfen. Sorgen Sie dafür, dass diese das Feld sehen und im **Formular** ausfüllen können. Das Aktivieren der Pflicht füllt bestehende Personen nicht nachträglich aus. Prüfen Sie neue Pflichtangaben auch an bestehenden Personen, bevor Sie sie allgemein einsetzen.
- Bei **Datum** und **Datum und Zeit** bietet **Standardwert** nur **Keiner** oder einen festen Tag beziehungsweise Zeitpunkt. **Heute** und **Jetzt** stehen nicht zur Wahl.
- **Zurückziehen** entfernt das Feld aus der Eingabe, löscht vorhandene Werte aber nicht. Ausgefüllte Werte bleiben mit **Details** und dem entsprechenden Leserecht auf der Personenseite sichtbar.
