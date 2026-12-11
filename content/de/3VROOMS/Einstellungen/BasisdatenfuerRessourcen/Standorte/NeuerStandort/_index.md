---
title: "Neuen Haupt-Standort anlegen"
linkTitle: "Neuen Haupt-Standort anlegen"
weight: 1
description: ''
---

Diese Anleitung gilt für die klassische ROOMS-Oberfläche. Das Anlegen und Bearbeiten in cordivo beschreibt [Standorte in cordivo verwalten]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Standorte/_index.md" >}}).

In der Übersicht der Standort Pfade erstellen Sie einen neuen Hauptstandort, indem Sie auf den untenstehenden Button _Haupt-Standort erstellen_ klicken.
In dem Feld, welches sich öffnet, tragen Sie folgende Informationen ein:

* Stammdaten
* Plan
* Berechtigungen
* Sperrzeiten
* Feiertage
* Notifikationen
* Buchungsanfragen.


Die geänderten oder neu eingetragenen Daten speichern Sie über den untenstehenden Button _Speichern_.

{{< imgproc Standorte_neu_erstellen Resize "960x" >}}
Standort neu erstellen
{{< /imgproc >}}

### Daten zu Standorten einfügen und ändern


Die folgenden Daten können Sie für die Standort-Bestimmung einfügen und ändern:

#### Stammdaten

{{< bootstrap-table "table table-striped" >}}
| Feld         | Funktion         |
| ------------- |-------------  |
| Name          | Den Namen des Standorts eintragen |
| Bezeichnung    | Die Bezeichnung des Standorts eintragen     |
| Beschreibung  |      |
| Übergeordneter Standort    |      |
| Verantwortliche Person    | Die verantwortliche Person für diese Ressource eintragen   |
| Zeitzone    |   z.B. UTC + 01:00 Amsterdam   |
| Datei-/Verzeichnis-Browser (für Plan)    |      |
| Zugewiesener Plan    | Z.B. einen Anfahrtsplan als Bilddatei einfügen     |
{{< /bootstrap-table >}}

##### Übergeordneten Standort ändern

Ein Wechsel des **Übergeordneten Standorts** verschiebt auch die Unterstandorte und beeinflusst deren Ressourcen. Die vom neuen Standortzweig weitergegebenen Zeiten und Berechtigungen können sich von den bisherigen unterscheiden. Eigene Vorgaben sowie bewusst geänderte oder entfernte geerbte Zuordnungen bleiben berücksichtigt; gestoppte oder entfernte Berechtigungen werden durch eine gleichartige Berechtigung am neuen Ort nicht automatisch wiederhergestellt. Prüfen Sie vor dem Wechsel die betroffenen Zeiten, Gruppen und Rollen. Eine Vorschau der Folgen bietet der [Verschiebedialog in cordivo]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Standorte/_index.md#einen-standort-verschieben" >}}).

{{% alert title="Ergebnis nach dem Speichern prüfen" color="warning" %}}
Im klassischen Editor kann die neue Standortzuordnung bereits gespeichert sein, obwohl das anschliessende Übertragen der geerbten Vorgaben fehlschlägt. Kontrollieren Sie bei einer Fehlermeldung deshalb die tatsächliche Lage und die Vorgaben im betroffenen Zweig und lassen Sie Abweichungen durch die Administration klären. Speichern Sie nicht wiederholt in der Annahme, der gesamte Wechsel sei zurückgenommen worden. Vermeiden Sie parallele Bearbeitung desselben Standorts, besonders mit länger geöffneten klassischen Formularen: Diese können neuere Angaben überschreiben.
{{% /alert %}}

#### Plan


Sie können einem Standort einen oder mehrere Pläne zuweisen. Ebenfalls können Sie über die Toolbox einzelne Räume eintragen, die zur Buchung bereit stehen.

Einen Plan erstellen wird detailliert im Kapitel Plan beschrieben:
[Plan](/3vrooms/plan/)

{{< imgproc Standorte_Plan Resize "960x" >}}
Standort Plan bearbeiten
{{< /imgproc >}}

#### Berechtigungen


Sie sehen die bereits ausgewählten Berechtigungen oder fügen neue hinzu. Mit Aktivierung der Checkbox in der Liste können Sie bestehende Berechtigungen löschen oder bearbeiten.

{{< imgproc Standorte_Berechtigungen Resize "960x" >}}
Standort Berechtigung bearbeiten
{{< /imgproc >}}


Eine neue Berechtigung für den Standort fügen Sie über den untenstehenden Button _hinzufügen_ ein. Es öffnet sich ein Feld mit einer Liste von zur Verfügung stehenden Berechtigungen. Zum Hinzufügen wählen Sie einen oder mehrere Berechtigungen mit der Checkbox aus und klicken den Button _hinzufügen_.

{{< imgproc Standort_berechtigung_hinzufügen Resize "960x" >}}
Standort Berechtigung hinzufügen
{{< /imgproc >}}

Haben Sie Berechtigungen hinzugefügt, aktualisiert sich die Liste automatisch.

#### Sperrzeiten


Fügen Sie Sperrzeiten zu einem Standort hinzu, bearbeiten Sie diese oder löschen Sie Sperrzeiten aus der Liste.
Sehen Sie die bereits bestehenden Sperrzeiten in der Liste, können Sie diese über Aktivieren der Checkbox bearbeiten.


Wollen Sie neue Sperrzeiten zu einem Standort hinzufügen, klicken Sie auf den Button "hinzufügen". Es öffnet sich ein neues Fenster. In diesem tragen Sie folgende Informationen ein:

* Bezeichnung
* Sperrzeit (von/bis)
* Vererben (aktivieren ja/nein)
* Nur Portal Integration relevant (aktivieren ja/nein)

Schalten Sie **Vererben** bei einer geerbten Sperrzeit aus, bleibt die Sperrzeit an diesem Standort bestehen. Das Ausschalten ist kein Löschen der lokalen Sperre. Prüfen Sie nach dem Speichern die Sperrzeiten am Standort, an seinen Ressourcen und darunter.

{{< imgproc Standort_Sperrzeit_hinzufügen Resize "960x" >}}
Standort Sperrzeiten hinzufügen
{{< /imgproc >}}

#### Feiertage


Zu einer Ressource können Sie Feiertage hinzufügen.
Ein Feiertag wirkt sich so aus, dass die Ressourcen zwar buchbar sind, diese aber durch zu definierende Symbole, Farben und Meldungen z.B. im Kalender, Plan, Suchresultat, etc. erkennbar sind.
Im Reservationsprozess wird ein Warnhinweis ausgegeben.


Sie sehen die bereits hinzugefügten Feiertage in Listenform. Diesen können Sie über die Checkbox wieder entfernen.


Sie fügen einen neuen Feiertag hinzu, indem Sie auf den untenstehenden Button "hinzufügen" klicken. Es öffnet sich ein Feld. In diesem wählen Sie einen oder mehrere Feiertage über das Aktivieren der Checkbox aus.

Die Option **Rekursiv** ist beim Hinzufügen standardmässig aktiviert. Sie legt fest, ob die ausgewählten Feiertage auch an untergeordnete Standorte und deren Ressourcen weitergegeben werden. Ohne **Rekursiv** gilt diese Zuordnung für den gewählten Standort und seine direkt zugeordneten Ressourcen; sie wird nicht an untergeordnete Standorte weitergegeben. Festes Equipment ist von der Übernahme der Standortfeiertage ausgenommen.

Sie legen die Vererbung je Standortzuordnung fest. Derselbe Feiertag kann deshalb in einem Standortzweig rekursiv und in einem anderen nicht rekursiv zugeordnet sein. Bestätigen Sie die Auswahl mit **Hinzufügen** und speichern Sie anschliessend den Standort mit **Speichern**.

{{< imgproc Standort_Feiertage_hinzufügen Resize "960x" >}}
Einen oder mehrere Feiertage hinzufügen
{{< /imgproc >}}


Die Liste aktualisiert sich automatisch. Die hinzugefügten Feiertage sehen Sie in der Startübersicht.

{{< imgproc Standort_Feiertage_Ansicht_Liste Resize "960x" >}}
Ansicht der eingetragenen Feiertage in der Liste
{{< /imgproc >}}

#### Notifikationen


Sie erfassen und verwalten eine Vorlage für Notifikationsvorlage für die verschiedenen Anwendungszwecken.
Legen Sie fest, an wen die Notifikationen versendet werden sollen.


Sie sehen im Startmodus, welche Notifikationstypen bereits eingetragen sind. Sollten Sie keine ausgewählt haben, ist die Liste leer. Sie fügen neue Notifikationen über den unten stehenden Butto _Hinzufügen_ hinzu.

{{< imgproc Standort_Notifikationen Resize "960x" >}}
Standort Notifikationen bearbeiten
{{< /imgproc >}}

Eine genaue Beschreibung der Notifikationen und möglichen Eingabefelder finden Sie hier: [Notifikationen](/3vrooms/einstellungen/persönlicheeinstellungen/notifikation/)

#### Buchungsanfrage


Sie legen hier fest, welche Gruppen eine Buchungsanfrage erhalten sollen, die Sie für den Standort auswählen. Das „Verschicken“ der Anfrage wird im Actionpanel bestätigt.
Eine E-Mail wird an die Benutzer der  Benutzergruppe, welche dem Anlasstyp hinterlegt worden ist, verschickt. Die Notifikation hierfür legen Sie bei Notifikationen fest.


Sie fügen neue Buchungsanfragen über den untenstehenden Button _hinzufügen_ hinzu. Wählen Sie eine oder mehrere Anlasstypen aus und bestätigen Sie Ihre Eingabe mit "hinzufügen".

{{< imgproc Standort_Buchungsanfrage_hinzufügen Resize "960x" >}}
Eine Buchungsanfrage hinzufügen
{{< /imgproc >}}


Die hinzugefügten Buchungsanfragen sehen Sie in der automatisch aktualisierten Liste.
