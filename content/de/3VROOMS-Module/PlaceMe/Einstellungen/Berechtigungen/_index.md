---
title: "Rollen und Berechtigungen in cordivo verwalten"
linkTitle: "Berechtigungen"
weight: 16
description: 'Rollen mit ihren Rechten pflegen, an Gruppen vergeben und die Rechte einer Person an einem Ort prüfen'
---

Unter **Einstellungen → Berechtigungen** in der Rubrik **Menschen** finden Sie drei Bereiche: **Berechtigungen**, **Rollen** und **Prüfen**. Auf dem Telefon beginnen Sie mit **Mehr → Einstellungen → Berechtigungen** und wählen danach den Bereich.

- Eine **Rolle** bündelt Rechte unter einem Namen.
- Eine **Berechtigung** gibt einer Gruppe eine Rolle für die ganze Organisation, einen Standort oder eine Ressource. Die Personen erhalten die Rechte über ihre Gruppenmitgliedschaften.
- **Prüfen** erklärt die Rechte einer Person und ihre Herkunft, ohne etwas zu ändern.

Die Arbeit an Aufträgen richtet sich dagegen nach den [Serviceteams]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Serviceteams/_index.md" >}}): Mitgliedschaft erlaubt Lesen und Ausführen, **Wer zuweisen darf** bestimmt die Disposition. Dafür vergeben Sie keine örtlichen Auftragsrechte in einer Rolle.

Die [klassische Rollenverwaltung]({{< relref "3VROOMS/Einstellungen/Sicherheitsdaten/Rollen/_index.md" >}}) verwendet dieselben Rollen und Berechtigungen, hat aber andere Bedienelemente. Vermeiden Sie gleichzeitige Änderungen am selben Gegenstand in beiden Oberflächen.

## Voraussetzung

Zusätzlich zu **Darf Sektion 'Einstellungen' nutzen** (105) gelten folgende globalen Rechte. Die Nummern dienen zur Zuordnung zur [klassischen Rechteliste]({{< relref "3VROOMS/Einstellungen/Sicherheitsdaten/Rollen/RechteVerwalten/_index.md" >}}); cordivo zeigt die Rechte mit kürzeren Namen.

{{< bootstrap-table "table table-striped" >}}
| Aufgabe | Erforderliches Recht |
| --- | --- |
| Rollen und ihre Rechte lesen und vergleichen | **Rollen verwalten** (4; klassisch **Darf Rollen verwalten**) oder **Bericht Berechtigungen** (59; klassisch **Darf Report 'Berechtigungen' sehen**) |
| Rollen anlegen, umbenennen, kopieren, löschen oder ihre Rechte ändern | **Rollen verwalten** (4) |
| Die Berechtigungsliste lesen, exportieren und **Prüfen** verwenden | **Bericht Berechtigungen** (59) |
| Berechtigungen an Standorten hinzufügen oder entfernen | **Berechtigungen an Standorten** (12; klassisch **Darf Berechtigungen für Standorte verwalten**) |
| Berechtigungen an Ressourcen hinzufügen oder entfernen | **Berechtigungen an Ressourcen** (13; klassisch **Darf Berechtigungen für Ressourcen verwalten**) |
| **Ganze Organisation** vergeben, entfernen oder Einträge **Zusammenfassen** | Beide Rechte **12 und 13** |
{{< /bootstrap-table >}}

Zum Arbeiten mit der zentralen Berechtigungsliste benötigen Sie das Leserecht **59** zusätzlich zu den betreffenden Änderungsrechten. Davon getrennt können Sie mit Recht **13** die Berechtigungen direkt auf einer [Ressourcenseite]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Ressourcen/_index.md#berechtigungen-an-der-ressource-verwalten" >}}) lesen und dort direkte Zuweisungen ändern, sofern Sie die Ressourcenseite öffnen dürfen. Das gibt keinen Zugang zur zentralen Liste oder zu **Prüfen**. Ohne **Rollen verwalten** dürfen Sie nur Rollen vergeben oder entfernen, die Sie am betreffenden Ort selbst haben. Für **Ganze Organisation** muss die eigene Rolle entsprechend organisationsweit gelten; eine gemischte Rolle, die Sie nur ohne örtliche Zuweisung haben, genügt nicht für ihre Rechte an Orten. Ein Konfigurationsrecht allein ersetzt diese Rechte nicht.

## Rollen finden und Rechte ändern

Öffnen Sie **Rollen** und suchen Sie nach dem Rollennamen. Die Liste zeigt die Anzahl der Rechte sowie die zugeordneten Gruppen und Personen. **Nur ganze Organisation** kennzeichnet eine Rolle mit mindestens einem Recht ohne Ort.

1. Öffnen Sie eine Rolle über ihren Namen oder ihre Zeile.
2. Wählen Sie einen Bereich oder suchen Sie mit **Rechte suchen** über die Bereiche hinweg. Die Bereichszahlen zeigen die enthaltenen Rechte. Auf schmalen Bildschirmen wählen Sie den Bereich über eine Auswahlliste.
3. Aktivieren oder deaktivieren Sie die benötigten Rechte. Ohne Änderungsrecht lesen Sie dieselbe Seite, können die Auswahl aber nicht ändern. Die Auswahl enthält nur Rechte mit Wirkung in cordivo. Bereits zugewiesene Rechte ohne Wirkung bleiben gespeichert, sind hier aber weder sichtbar noch bearbeitbar.
4. Lesen Sie den Hinweis vor dem Speichern: Er nennt die betroffenen Gruppen und Personen. Auf breiten Bildschirmen prüfen Sie zusätzlich unter **Auf einen Blick**, wo die Rolle vergeben ist.
5. Wählen Sie **Speichern** am Seitenende und warten Sie auf **Gespeichert**. **Verwerfen** setzt nur ungespeicherte Rechteänderungen zurück.

{{% alert title="Eine Rollenänderung betrifft alle ihre Zuweisungen" color="warning" %}}
Ein hinzugefügtes oder entferntes Recht verändert die Rolle für alle Gruppen, denen sie zugewiesen ist. Stimmen Sie weitreichende Änderungen mit den zuständigen Administratoren ab. Für abweichende Aufgaben kann eine eigene Rolle geeigneter sein als eine Änderung der gemeinsam verwendeten Rolle.
{{% /alert %}}

### Rechte an Orten und Rechte ohne Ort

**Rechte an Orten** gelten dort, wo die Gruppe die Rolle hat. **Rechte ohne Ort** sind nicht auf einen ausgewählten Raum oder Standort begrenzt. Eine Rolle mit solchen Rechten vergibt cordivo deshalb nur für **Ganze Organisation**, auch wenn sie zusätzlich Rechte an Orten enthält.

Ist eine Rolle an einzelnen Orten vergeben, lässt sich ihr kein zusätzliches Recht ohne Ort geben. Verwenden Sie dafür eine getrennte Rolle für die ganze Organisation. Entfernen Sie bestehende Zuweisungen nicht ungeprüft, nur um die Auswahl freizugeben.

**Zeiten verwalten** (1018) ist ein Recht an Orten und umfasst **Öffnungszeiten, Sperrzeiten und Feiertage gemeinsam**. Es erfordert weder das Recht zum Bearbeiten der Standortstammdaten noch das zum Bearbeiten der Ressourcenstammdaten. Prüfen Sie bei organisationsweiten Zuweisungen alle betroffenen Gruppen und Personen; das Recht lässt sich nicht auf nur eine dieser drei Zeitarten beschränken. Für eine Regel mit mehreren Orten brauchen Bearbeitende Rechte im gesamten Geltungsbereich einschliesslich Ausnahmen. Die [Zeitenanleitung]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Zeiten/_index.md#voraussetzung" >}}) erklärt auch den Unterschied zwischen einer einzelnen Ortsberechtigung und rekursiver Verwaltung.

Ausnahmen beim Buchen pflegen Sie nicht als eigenes Feiertags- oder Öffnungszeitenrecht in der Rolle, sondern über **Trotzdem buchen durch** an der jeweiligen Zeitregel. Die dazu ausgewählten Gruppen erteilen keine allgemeinen zusätzlichen Buchungsrechte.

### Rollen anlegen, kopieren und umbenennen

Mit **Neue Rolle** geben Sie einen noch nicht verwendeten **Namen** mit höchstens 200 Zeichen ein. Gross-/Kleinschreibung und Leerzeichen am Anfang oder Ende machen keinen eigenen Namen aus. Prüfen Sie die vorbelegte Auswahl:

- **Kopie einer Rolle** übernimmt die Rechte der gewählten Ausgangsrolle, einschliesslich vorhandener zeitlicher Gültigkeiten, aber keine Berechtigungszuweisungen an Gruppen.
- **Keinen Rechten** beginnt mit einer leeren Rolle.

Mit **Rolle anlegen** wird die Rolle angelegt und ihre Seite geöffnet. Prüfen und speichern Sie dort allfällige Rechteänderungen. Die neue Rolle erteilt noch niemandem Rechte; vergeben Sie sie anschliessend unter **Berechtigungen**.

Auf einer Rollenseite finden Sie unter **Mehr** auch **Kopieren** und **Umbenennen**. Umbenennen ändert den Namen derselben Rolle, nicht ihre Rechte oder Gruppenzuweisungen. Diese Aktionen haben eigene Dialoge; **Verwerfen** der Rechteänderungen macht sie nicht rückgängig.

### Rollen vergleichen

Markieren Sie in der Rollenliste zwei oder drei Rollen und wählen Sie **Vergleichen**. Alternativ beginnen Sie auf einer Rollenseite mit **Mehr → Mit anderer Rolle vergleichen** und ergänzen eine weitere Rolle.

**Rollen vergleichen** zeigt die Rollen nebeneinander mit einer Zusammenfassung je Bereich. Öffnen Sie einen Bereich und wählen Sie **Nur Unterschiede** oder **Alle**. Auf schmalen Bildschirmen lässt sich die Vergleichstabelle seitlich verschieben. Das Entfernen einer Spalte entfernt die Rolle nur aus dem Vergleich, nicht aus ROOMS. Der Vergleich ändert keine Rechte.

### Eine Rolle löschen

**Mehr → Löschen** ist nur verfügbar, wenn die Rolle nirgends vergeben ist. Andernfalls nennt das Menü die betroffenen Gruppen. Prüfen Sie zuerst den Bedarf und die Zuweisungen unter **Berechtigungen**; deren Entfernen kann Personen Rechte entziehen. Bestätigen Sie eine beabsichtigte Rollenlöschung im eigenen Dialog. Sie entfernt die Rolle mit ihren Rechten.

## Berechtigungen lesen und exportieren

Öffnen Sie den Bereich **Berechtigungen**. Die Tabelle zeigt **Gruppe**, **Rolle**, **Wo** und **Gilt für**. Einträge für **Ganze Organisation** stehen oben. Weitergegebene Kopien einer Berechtigung erscheinen nicht als lauter unabhängige Zuweisungen.

{{< bootstrap-table "table table-striped" >}}
| Anzeige | Bedeutung |
| --- | --- |
| **Ganze Organisation / Überall** | Die Rolle ist organisationsweit vergeben. Auch neue Hauptstandorte und zu Hauptstandorten verschobene Standorte werden berücksichtigt. Beachten Sie einen allfälligen Hinweis **Gibt nur die Rechte ohne Ort**. |
| Standort / **Mit allem darunter** | Die Rolle gilt am Standort und wird an darunterliegende Standorte und Ressourcen weitergegeben, auch an später angelegte. |
| Standort / **Nur hier** | Die Rolle gilt am Standort und seinen direkten Ressourcen, nicht automatisch an allen Unterstandorten. |
| Ressource / **Nur hier** | Die Rolle gilt an dieser Ressource. Fest zugeordnetes Equipment bezieht die Berechtigungen von seiner übergeordneten Ressource. |
{{< /bootstrap-table >}}

Bei einer örtlichen Zuweisung **Mit allem darunter** können bestehende Zuweisungen **Nur hier** derselben Gruppe und Rolle die Weitergabe in einem Unterzweig begrenzen. Prüfen Sie die tatsächlich wirksamen Rechte mit **Prüfen**. Diese örtliche Begrenzung ist von einer Zuweisung für **Ganze Organisation** zu unterscheiden.

Unter **+ Filter** grenzen Sie nach **Gruppe**, **Rolle**, **Wo** oder **Gilt für** ein. **Wo** wählt den Ort des Eintrags, nicht sämtliche dort wirksamen Rechte einer Person. Für diese Frage verwenden Sie **Prüfen**.

**CSV exportieren** exportiert die passenden Einträge mit den gewählten Spalten und der Sortierung, nicht nur die sichtbare Tabellenseite. Der Export enthält Informationen über Zugriffsrechte und Gruppen. Speichern und teilen Sie ihn nur gemäss den Vorgaben Ihrer Organisation.

### Hinweise auf weiter reichende Berechtigungen

**Berechtigungen gelten weiter, als sie aussehen** weist auf bestehende örtliche Zuweisungen hin, deren Rolle Rechte ohne Ort enthält. Diese Rechte wirken in der ganzen Organisation, auch wenn der Eintrag nur einen Raum nennt. Bei einer gemischten Rolle bleiben deren Rechte an Orten auf die entsprechenden örtlichen Zuweisungen begrenzt.

**Gibt nur die Rechte ohne Ort** bei **Ganze Organisation** bedeutet: Dieser bestehende Eintrag gibt nicht zusätzlich die örtlichen Rechte der gemischten Rolle. Weitere örtliche Einträge können daneben stehen. Prüfen Sie für den konkreten Zugriff die betreffende Person und Ressource.

Enthält eine so zugewiesene Rolle ausschliesslich Rechte ohne Ort und besitzen Sie die erforderlichen Änderungsrechte, bietet der Hinweis **Zusammenfassen** an. Lesen Sie den Dialog vor der Bestätigung: Die örtlichen Einträge dieser Gruppe und Rolle werden durch einen organisationsweiten Eintrag ersetzt. Die damit erteilten Rechte ändern sich nicht. Eine gemischte Rolle lässt sich so nicht zusammenfassen.

Von einer [Gruppenseite]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Gruppen/_index.md#was-darf-die-gruppe" >}}) kann **Auf «Berechtigungen» ändern** diese Liste mit dem passenden Gruppenfilter öffnen. Hinweise auf weiter reichende Berechtigungen betreffen dann die gefilterte Gruppe. **Neue Berechtigung** schlägt diese Gruppe vor; Sie können die Auswahl im Dialog ändern. Prüfen Sie Gruppe und Geltungsbereich vor der Bestätigung.

## Eine Berechtigung hinzufügen

{{% alert title="Geltungsbereich vor dem Hinzufügen prüfen" color="warning" %}}
**Ganze Organisation** erteilt die Rolle organisationsweit. Ein älterer Eintrag **Nur hier** ist keine zuverlässige Ausnahme davon. Wählen Sie diese Reichweite nur, wenn die ganze Gruppe die Rolle überall erhalten soll. Prüfen Sie besonders Rollen mit Rechten zur Administration oder Einsicht in fremde Daten.
{{% /alert %}}

1. Wählen Sie **Neue Berechtigung**.
2. Wählen Sie die **Gruppe** und die **Rolle**. Gruppen mit **Buchen füreinander** können keine Berechtigungszuweisung erhalten; ändern Sie diesen Verwendungszweck nicht ungeprüft.
3. Prüfen Sie **Wo**. Wählen Sie **Ganze Organisation**, einen Standort oder eine Ressource. Bei einer Rolle mit Rechten ohne Ort bleibt die Auswahl auf **Ganze Organisation** beschränkt. Für fest zugeordnetes Equipment verwalten Sie die Berechtigung an dessen übergeordneter Ressource.
4. Bei einem Standort prüfen Sie **Auch für alles darunter**. Lesen Sie allfällige Hinweise zu vorhandenen oder geerbten Berechtigungen; eine bereits abgedeckte Zuweisung lässt sich nicht nochmals hinzufügen.
5. Bestätigen Sie mit **Hinzufügen** und prüfen Sie den neuen Eintrag sowie die betroffenen Personen unter **Prüfen**. Hier ist kein zusätzliches Speichern am Seitenende erforderlich.

Für eine organisationsweite Rolle mit Rechten an Orten muss mindestens ein Standort vorhanden sein. Fehlt er, legen Sie zuerst den benötigten Standort an.

## Eine Berechtigung entfernen

{{% alert title="Rechteentzug und verbleibende Zugriffe prüfen" color="warning" %}}
**Entfernen** kann der ganzen Gruppe Rechte entziehen; bei **Ganze Organisation** betrifft dies die organisationsweite Zuweisung. Andere Berechtigungen oder Gruppenmitgliedschaften können dieselben Rechte weiterhin erteilen. Prüfen Sie die Personen und die betroffenen Orte, statt aus einem entfernten Eintrag auf einen vollständigen Rechteentzug zu schliessen.
{{% /alert %}}

1. Prüfen Sie **Gruppe**, **Rolle**, **Wo** und **Gilt für** des Eintrags.
2. Öffnen Sie sein Menü **… → Entfernen** und lesen Sie den Geltungsbereich im Bestätigungsdialog.
3. Bestätigen Sie mit **Entfernen**, wenn die Folgen beabsichtigt sind. Prüfen Sie **Entfernt** und anschliessend die verbliebenen Rechte. Weitergegebene Zuordnungen dieses Eintrags können ebenfalls wegfallen; andere verbleibende Zuweisungen können wieder wirksam werden.

Erscheint **Die Berechtigungen haben sich inzwischen geändert**, wählen Sie **Neu laden**, prüfen Sie die aktuelle Liste und beginnen Sie die beabsichtigte Aktion erneut. Wiederholen Sie die Bestätigung nicht ungeprüft.

Die klassische Oberfläche kann bisherige Rechte noch aus ihrem Zwischenspeicher verwenden. Eine gespeicherte Änderung oder ein Browser-Neuladen ist deshalb kein Nachweis eines sofortigen Rechteentzugs in allen Oberflächen. Ziehen Sie für zeitkritische Zugriffssperren die Administration oder den Support bei und prüfen Sie die tatsächlichen Zugriffe.

## Rechte einer Person prüfen

1. Öffnen Sie **Prüfen** und wählen Sie eine **Person**.
2. Wählen Sie unter **Wo** den Standort oder die Ressource. **Ganze Organisation** zeigt nur die Rechte **Ohne Ort**, nicht eine Prüfung aller einzelnen Ressourcen.
3. Unter **Was sie darf** sehen Sie erteilte Rechte nach Bereichen. Die Herkunft nennt Gruppe, Rolle und Ort der Zuweisung. **und … weitere** öffnet weitere Gründe für dasselbe Recht.
4. Wechseln Sie auf **Alles**, um auch fehlende Rechte zu sehen. Die Anzeige nennt eine vorhandene Rolle, die das Recht enthält, oder meldet, dass es noch keine solche Rolle gibt.

Ein Rollenvorschlag ist keine Zuweisung und keine Aufforderung, ungeprüft sämtliche Rechte dieser Rolle zu erteilen. Ändern Sie Rollen, Mitgliedschaften und Berechtigungen in den jeweiligen Bereichen. **Prüfen** bewertet die gespeicherten Rechte am gewählten Ort; ob eine konkrete Buchung gelingt, hängt zusätzlich von Zeitraum, Gültigkeitsgrenzen, Buchungsregeln und weiteren Voraussetzungen ab.
