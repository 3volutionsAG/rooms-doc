---
title: "Ressourcen in cordivo verwalten"
linkTitle: "Ressourcen"
weight: 20
description: 'Ressourcen suchen, anlegen und pflegen, Buchbarkeit einstellen und den Outlook-Abgleich prüfen'
---

Unter **Einstellungen → Ressourcen** verwalten Sie die Ressourcen, die Sie bearbeiten dürfen. Eine Ressource öffnet sich als eigene Seite mit Stammdaten, Buchbarkeit und Outlook-Einstellungen. Die [klassische Ressourcenverwaltung]({{< relref "3VROOMS/Einstellungen/Ressourcen/_index.md" >}}) zeigt die gemeinsamen Angaben schreibgeschützt und verweist mit **In Cordivo öffnen** zur Bearbeitung. Ressourcen legen Sie in cordivo an und löschen sie dort.

## Voraussetzung

- **Darf Sektion 'Einstellungen' nutzen** (105).
- Das globale Verwaltungsrecht der Ressourcenart: **Darf Ressourcetyp Raum verwalten** (7), **Darf Ressourcetyp Equipment verwalten** (8), **Darf Ressourcetyp Arbeitsplatz verwalten** (9), **Darf Ressourcetyp Parkplatz verwalten** (10), **Darf Ressourcetyp Fahrzeug verwalten** (111) oder **Darf benutzerdefinierte Ressourcentypen verwalten** (140).
- Das standortbezogene Recht **Darf Ressource bearbeiten** (1006) auf der Ressource oder ihrem Standort. Bei fixem Equipment kann dieses Recht auch vom zugehörigen Raum stammen. Zum Anlegen und für einen Standortwechsel benötigen Sie es am Zielstandort.

Die Liste enthält nur Ressourcen, die diese Bearbeitungsrechte erfüllen. Ein Konfigurationsrecht allein genügt nicht. Für eigene Sperrzeiten benötigen Sie zusätzlich **Zeiten verwalten** (1018) auf der Ressource oder ihrem Standort; für Türzuordnungen zusätzlich **Darf Konfiguration System verwalten** (26). Die Administration vergibt Rechte unter [Rollen und Rechte]({{< relref "3VROOMS/Einstellungen/Sicherheitsdaten/Rollen/RechteVerwalten/_index.md" >}}).

## Eine Ressource finden und die Liste exportieren

1. Öffnen Sie **Einstellungen → Ressourcen**.
2. Wählen Sie **Räume**, **Arbeitsplätze**, **Parkplätze**, **Equipment** oder **Inaktive**. Ohne eigene Standardansicht beginnt die Liste mit **Räume**. Die Ansichten nach Art enthalten auch inaktive Ressourcen; ergänzen Sie bei Bedarf **Status → Aktiv**.
3. Nutzen Sie die Suche und **+ Filter**, beispielsweise für **Art**, **Standort**, **Verantwortlich**, **Plätze**, **Hat Postfach**, **Hat Fotos** oder die vorhandene Ausstattung. Fahrzeuge und benutzerdefinierte Ressourcen finden Sie über den Filter **Art**.
4. Öffnen Sie die Ressource über ihren Namen oder ihre Zeile, auf dem Telefon durch Antippen. **Ressourcen** oberhalb der Detailseite führt zur bisherigen Liste zurück.

Am Computer lassen sich Spalten auswählen und ordnen, darunter **Kurzname**, **Telefon**, **Kommende Buchungen** und die Ausstattungsarten. Nicht jede Spalte ist sortierbar. Auf dem Telefon zeigt die Liste kompakte Zeilen mit Art und Standort; inaktive Ressourcen sind gekennzeichnet.

Die Liste verwendet das [Ansichtskonzept von cordivo]({{< relref "3VROOMS-Module/PlaceMe/_index.md#ansichten-speichern-und-teilen" >}}). Ressourcenansichten sind von Personen- und Buchungsansichten getrennt. **CSV exportieren** exportiert die passenden Treffer mit den gewählten Spalten und der gewählten Sortierung, nicht nur die sichtbare Seite. Teilen Sie einen Export nur mit den dafür vorgesehenen Personen.

## Angaben ändern und speichern

1. Öffnen Sie die gewünschte Ressource. Auf breiten Bildschirmen führt das Verzeichnis zu den Abschnitten; **Auf einen Blick** zeigt ergänzende gespeicherte Angaben.
2. Ändern Sie die zugänglichen Felder. **Bezeichnung** und **Beschreibung** werden je Sprache gepflegt; leere Übersetzungen zeigen die Systemsprache als Platzhalter. **Kurzname** ist die eindeutige Ressourcen-ID der klassischen Oberfläche, nicht das Outlook-Postfach.
3. Prüfen Sie **Geändert: …** am unteren Rand und wählen Sie **Speichern**. Die Seite speichert nicht automatisch. Korrigieren Sie gemeldete Pflichtangaben oder ungültige Werte.
4. Warten Sie auf **Gespeichert**. Bleiben Änderungen offen, prüfen und speichern Sie diese ebenfalls.

Unter **Allgemein** und **Ort** bearbeiten Sie auch Telefon, Info-Link, Standort und verantwortliche Person. **Ausstattung** ordnet vorhandene Gliederungen zu, etwa Raumtyp oder Ausstattung. Die Katalogeinträge selbst werden hier nicht angelegt.

Das Feld **Standort** bietet auch neue, leere Standorte an, an denen Sie Ressourcen platzieren dürfen. Suchen Sie nach dem Standortnamen oder dem zugehörigen Pfad, etwa **Bern › OG 01**. Ein Recht nur an einer einzelnen Ressource berechtigt nicht zum Platzieren weiterer Ressourcen an deren Standort. Der gespeicherte Standort bleibt bei dieser Ressource dennoch angezeigt und auswählbar. Die Standortfilter der Buchungssuche bieten dagegen nur Standorte mit buchbaren Ressourcen an.

Bei fixem Equipment und Teilräumen stammen Standort und Aktivstatus vom übergeordneten Raum. Die gesperrte Angabe nennt alle zugehörigen Räume; mit dem passenden Bearbeitungsrecht können Sie diese öffnen. Gehört ein Teilraum zu mehreren Räumen, stimmen Sie Standortwechsel und Aktivierung für den ganzen Verbund ab: Der Teilraum folgt dem zuletzt geänderten übergeordneten Raum. Ein Standortwechsel des Raums nimmt seine untergeordneten Ressourcen mit und ersetzt geerbte Rechte durch die Vorgaben des Zielstandorts; eigene Rechte bleiben erhalten. Die Zeitregeln des neuen Standortzweigs werden wirksam, während ausdrücklich an der Ressource festgelegte Regeln und Ausnahmen an ihr bleiben. Fixes Equipment hat keine eigenen Zeitbeschränkungen. Prüfen Sie Zugang und Buchbarkeit vor dem Speichern.

**Verwerfen** nimmt nur ungespeicherte Eingaben zurück. Beim Verlassen innerhalb von cordivo fragt die Seite bei offenen Änderungen nach; **Weiter bearbeiten** behält den Entwurf. Speichern Sie vor dem Neuladen oder Schliessen des Browsers und verlassen Sie sich nicht auf eine Wiederherstellung.

### Wenn jemand gleichzeitig speichert

Änderungen an unterschiedlichen Feldern kann cordivo zusammenführen und speichern. Bei abweichenden Änderungen desselben Feldes erscheint **Inzwischen von jemand anderem gespeichert** mit dem gespeicherten Wert. **Übernehmen** setzt diesen Wert in Ihren Entwurf. Möchten Sie Ihren eigenen Wert behalten, prüfen Sie ihn und speichern Sie erneut bewusst. Prüfen Sie bei Listen wie Fotos, Bestuhlungen oder Sperrzeiten die ganze betroffene Liste, nicht nur den zuletzt bearbeiteten Eintrag.

Eine zwischenzeitliche Buchung ist keine Änderung der Ressourcenangaben. Sie können den geöffneten Ressourcenentwurf auch dann speichern, wenn inzwischen jemand den Raum gebucht hat. Die Prüfung tatsächlicher Änderungen an der Ressource bleibt bestehen.

Für Türen gilt eine eigene Konfliktbehandlung; siehe [Türzuordnungen speichern]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Tueren/_index.md#türen-zuordnen" >}}).

### Lange Ressourcenlisten öffnen

Die eingebetteten Listen zeigen zunächst bis zu drei passende Einträge. Nutzen Sie bei längeren Listen die Suche und **Alle … anzeigen**; bei Sperrzeiten führt **Alle Sperrzeiten** zur vollständigen Liste. Beim Rückweg zur Ressource bleiben offene Eingaben erhalten. Auch in der vollständigen Liste übernimmt erst **Speichern** die Änderungen an Ausstattung, Fotos, Dokumenten, Bestuhlungen, eigenen Sperrzeiten, fixem Equipment und Teilräumen. **Neues Equipment → Anlegen** speichert dagegen das neue Gerät samt Zuordnung sofort. Berechtigungen haben ebenfalls eigene sofortige Bestätigungen; Türzuordnungen werden separat nach den Ressourcendaten gespeichert.

## Fotos und Dokumente pflegen

Fügen Sie Dateien in den getrennten Abschnitten **Fotos** und **Dokumente** hinzu. Beachten Sie das angezeigte Dateigrössenlimit und die zugelassenen Fotoformate Ihrer Installation. Dateinamen müssen über Fotos und Dokumente hinweg eindeutig sein, auch bei unterschiedlicher Gross-/Kleinschreibung.

Dateien laden bereits beim Hinzufügen hoch. Währenddessen sehen Sie Prozentanzeige und Fortschrittsbalken; ein Foto erscheint nach erfolgreichem Upload als Vorschaukachel. Eine zu grosse Datei wird beim Hinzufügen abgelehnt. Bei Fotos prüft ROOMS auch den tatsächlichen Bildinhalt: Das Umbenennen einer Datei in eine zugelassene Endung genügt nicht. Die Meldung nennt die erlaubten Fotoformate.

**Speichern** wartet auf laufende Uploads und übernimmt die Änderungen anschliessend; bei einer Datei erscheint **Wartet auf 1 Datei …**. Bei **Liess sich nicht hochladen.** wählen Sie **Erneut versuchen** und speichern nach erfolgreichem Upload erneut. Entfernen oder ersetzen Sie abgelehnte Dateien. Solange eine hinzugefügte Datei fehlgeschlagen oder abgelehnt ist, werden die Ressourcenänderungen nicht gespeichert. Ein Upload allein übernimmt die Datei noch nicht in die Ressource.

- Das erste Foto ist das **Titelbild**. Ändern Sie die Reihenfolge durch Ziehen oder mit **Als Titelbild**, **Nach vorne** und **Nach hinten**.
- Dokumente bieten **Herunterladen**, **Nur intern zeigen** beziehungsweise **Auch extern zeigen** und **Entfernen**. Neue Dokumente sind zunächst **Auch extern sichtbar**. Prüfen Sie diese Auswahl, bevor Sie vertrauliche Unterlagen speichern.
- Hinzufügen, Entfernen, Reihenfolge und Sichtbarkeit werden erst mit **Speichern** am Seitenende übernommen.

## Buchbarkeit einstellen

{{< bootstrap-table "table table-striped" >}}
| Einstellung | Bedeutung |
| --- | --- |
| **Eine Buchung dauert** | Mindest- und Höchstdauer; **0** bedeutet keine entsprechende Begrenzung. Die belegte Zeit einschliesslich Vor- und Nachlauf zählt. Eine tatsächlich angewendete Exchange-Höchstdauer ersetzt die lokale Höchstdauer. |
| **Frei halten** | Minuten vor und nach der Buchung. Bei Outlook-Abgleich sind diese Werte gesperrt und wirken nicht; die gespeicherten Vorgaben bleiben für einen späteren Betrieb ohne Abgleich erhalten. |
| **Check-in verlangen** | Gilt für organisierende Personen in Gruppen, die Check-in verlangen. Ohne eine solche Gruppe weist die Seite darauf hin, dass der Schalter nichts bewirkt. |
| **Einchecken ab** | Wie viele Minuten vor Beginn eingecheckt werden kann. |
| **Ohne Check-in** | Wie viele Minuten nach Beginn die Freigabe ohne Check-in vorgesehen ist. Prüfen Sie den tatsächlichen Buchungsstatus; die Vorgabe ist keine Bestätigung einer bereits erfolgten Freigabe. |
| **Verlängern** | Vorgabe für das automatische Verlängerungsintervall neuer Buchungen; **0** schaltet es aus. Weitere Buchungs- und Verfügbarkeitsprüfungen bleiben wirksam. |
| **Teams-Besprechung** | Vorgabe für neue Buchungen, keine nachträgliche Ergänzung bestehender Buchungen. |
| **Mehrfach buchbar** | Erlaubt mehrere Buchungen zur gleichen Zeit. Andere Buchungsregeln und Rechte bleiben wirksam. |
{{< /bootstrap-table >}}

Speichern Sie die Änderungen ausdrücklich. Das Ausschalten von **Check-in verlangen** blendet die zugehörigen Zeitfelder aus, ohne deren gespeicherte Werte zu löschen. Die Seite nennt die Gruppen, die Check-in verlangen. Diese Zuordnung ändern Sie mit Gruppenverwaltungsrecht unter **Einstellungen → Gruppen → Wofür → Check-in verlangen** und **Speichern**, nicht an der Ressource. Die [Buchungsaktionen in cordivo]({{< relref "3VROOMS-Module/PlaceMe/_index.md#einchecken" >}}) sind davon getrennt.

## Bestuhlungen und Sperrzeiten pflegen

**Bestuhlungen** stehen bei Räumen zur Verfügung. Fügen Sie vorhandene Bestuhlungstypen hinzu und wählen Sie die Standardbestuhlung. Die erste hinzugefügte wird Standard. Bevor Sie den Standard entfernen, bestimmen Sie eine andere Bestuhlung als Standard; die letzte Standardbestuhlung lässt sich hier deshalb nicht entfernen. **Gültigkeit ändern** begrenzt die Zuordnung mit **Ab** und **Bis**; leere Grenzen sind unbefristet. Kapazitäten stammen aus dem Katalog, Preise werden hier nicht bearbeitet.

**Sperrzeiten** sind in **Kommende** und **Vergangene** gegliedert. Mit **Zeiten verwalten** können Sie eigene Einträge über **Sperrzeit hinzufügen**, **Ändern** und **Entfernen** bearbeiten. Erfassen Sie Bezeichnung, Beginn und Ende. Bei einer Wiederholung betreffen **Ändern** und **Diesen Tag entfernen** nur dieses Vorkommen, nicht das ganze Muster. Feiertage und gemeinsame Regeln für mehrere Orte stehen mit Schloss und Begründung; der Link **Sperrzeiten** beziehungsweise **Feiertage** führt mit dem nötigen Zugang zur Regel unter [Zeiten]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Zeiten/_index.md" >}}). Dort ändern Sie auch Wiederholungsmuster und Gruppen-Ausnahmen. Bei fixem Equipment können keine neuen eigenen Sperrzeiten angelegt werden.

Beim Eintragen oder Ändern einer eigenen Sperrzeit zeigt der Dialog an, wie viele noch nicht beendete Buchungen in dieser Zeit liegen. Nach **Hinzufügen** beziehungsweise **Übernehmen** steht der Hinweis auch im Abschnitt **Sperrzeiten** für die neu hinzugefügten und geänderten Zeitfenster, bis die Ressource gespeichert ist. **Buchungen ansehen** öffnet die sichtbaren Treffer in einem neuen Tab, sofern Sie Zugang zum Buchungsbereich haben. Grenzen und fehlende Sichtrechte erklärt [Bestehende Buchungen prüfen]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Zeiten/Sperrzeiten/_index.md#bestehende-buchungen-prüfen" >}}).

Beide Bereiche gehören zum Entwurf der Ressource. Schliessen Sie Änderungen mit **Speichern** am Seitenende ab. Der Buchungshinweis verhindert das Speichern nicht; bestehende Buchungen werden weder verschoben noch annulliert. Stimmen Sie nötige Änderungen mit der zuständigen Buchungsadministration ab.

## Workflow wählen und prüfen {#ablauf-wählen-und-prüfen}

Unter **Workflow** wählen Sie einen vorhandenen Workflow. Die Vorschau zeigt die Schritte des gewählten Workflows, die Gruppen mit dem jeweiligen Statuswechselrecht und die Empfänger von Mitteilungen getrennt voneinander. Eine eingetragene Gruppe allein garantiert keinen Versand: Beachten Sie Hinweise auf fehlende Mailvorlagen. Lange Gruppenlisten lassen sich vollständig anzeigen.

Die angezeigte Anzahl nennt die Ressourcen, die den Workflow verwenden. Den Workflow selbst mit seinen Ereignissen pflegen Sie in der klassischen Oberfläche unter [Workflows]({{< relref "3VROOMS/Einstellungen/BasisdatenfuerRessourcen/Workflows/_index.md" >}}). **Genehmigungsregeln ansehen** führt bei passenden Regeln und dem nötigen Zugang zu den Genehmigungsregeln; es ändert den Workflow nicht.

1. Wählen Sie den vorgesehenen Workflow und prüfen Sie dessen Schritte und Empfänger.
2. Wählen Sie **Speichern**. Sind kommende oder auf Bestätigung wartende Buchungen betroffen, zeigt die Rückfrage deren Anzahl und die Folgen.
3. Prüfen Sie die Rückfrage vor dem Bestätigen. Bestehende Buchungen behalten ihren Status; wartende Buchungen werden durch den Wechsel nicht automatisch bestätigt.
4. Warten Sie auf **Gespeichert** und prüfen Sie offene Buchungen separat.

Bei **Workflow lässt sich noch nicht wechseln** könnten offene Buchungen im neuen Workflow nicht mehr bestätigt werden. Lassen Sie diese mit den nötigen Buchungsrechten zuerst bestätigen oder annullieren, oder wählen Sie einen passenden Workflow. **Buchungen ansehen** erscheint nur, wenn Sie die betroffenen Buchungen in der Liste sehen dürfen; die gefilterte Liste kann zusätzlich mitbelegte Buchungen eines zusammengelegten Raums enthalten. Fehlt der Link, wenden Sie sich an die zuständige Buchungsadministration.

Die Prüfung erfolgt auch beim Speichern und berücksichtigt dabei zwischenzeitlich gespeicherte Buchungen. Eine abgebrochene Rückfrage oder ein abgelehnter Wechsel lässt Ihre ungespeicherten Eingaben offen. Prüfen Sie wartende Buchungen nach einem erfolgreichen Wechsel separat; ihr Status bleibt erhalten.

### Erinnerungen und Verfall einstellen

Unter **Workflow → Erinnern und verfallen** stellen Sie bei Räumen vier Zeiten ein. Andere Ressourcenarten bieten unter **Erinnern** nur **Provisorische Buchungen**.

{{< bootstrap-table "table table-striped" >}}
| Einstellung | Bedeutung |
| --- | --- |
| **Reservierung verfällt nach** | Gültigkeitsdauer ab dem Zeitpunkt der Reservierung, nicht ab Buchungsbeginn. |
| **Reservierte Buchungen** | Zeitvorgabe für die Erinnerung an Personen vor Beginn einer reservierten Buchung. Deren persönliche Erinnerungseinstellung ist zusätzlich relevant. |
| **Provisorische Buchungen** | Erinnerung vor Beginn an die beim gewählten Workflow angezeigten Gruppen. Dabei zählt der Vorlauf mit. Nennt die Seite keine Empfängergruppe, löst ein Zeitwert allein keine Gruppenerinnerung aus. |
| **Alle Buchungen** | Zeitvorgabe für die Erinnerung an Personen vor Buchungsbeginn. |
{{< /bootstrap-table >}}

Wählen Sie **Min.**, **Std.** oder **Tage** und erfassen Sie eine Dauer, die ganzen Minuten entspricht. Ein Einheitenwechsel erhält die Dauer. **Aus** schaltet nur die betreffende Zeit aus; die übrigen Zeiten bleiben unverändert. Schliessen Sie Änderungen mit **Speichern** ab. Die klassischen Angaben zeigen die entsprechenden Minuten schreibgeschützt.

Für den Versand sind passende Notifikationsvorlagen erforderlich. Die Einstellungen der Ressource sind von [persönlichen Erinnerungen]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Personen/_index.md#mitteilungen" >}}) zu unterscheiden. Das Speichern der Ressource ist kein Versandtest und plant bereits vorgemerkte Erinnerungen nicht neu; **Aus** ist deshalb kein Rückruf schon vorgemerkter Nachrichten.

## Fixes Equipment zuordnen oder lösen

**Fixes Equipment** bezeichnet eigene Geräte-Ressourcen, die mit dem Raum gebucht werden, nicht die Gliederungsangaben unter **Ausstattung**. Zum Ändern benötigen Sie zusätzlich zu den Bearbeitungsrechten am Raum **Darf Ressourcetyp Equipment verwalten** (8). Ohne dieses Recht bleibt vorhandenes fixes Equipment lesbar. **Öffnen** steht nur mit Bearbeitungszugang zum jeweiligen Gerät zur Verfügung.

1. Öffnen Sie am Raum **Fixes Equipment → Equipment hinzufügen**.
2. Suchen und wählen Sie ein oder mehrere sichtbare Geräte am Standort des Raums oder an übergeordneten Standorten. Ein gesperrter Eintrag nennt den Grund, etwa eine feste Zuordnung zu einem anderen Raum, kommende Buchungen oder einen abweichenden Aktivstatus.
3. Übernehmen Sie die Auswahl mit **Hinzufügen** beziehungsweise **… hinzufügen** und prüfen Sie die Liste.
4. Wählen Sie **Speichern** und warten Sie auf **Gespeichert**.

Beim Zuordnen übernimmt das Gerät Standort, Aktivstatus und Berechtigungen des Raums. Seine eigenen Berechtigungszuweisungen werden entfernt; eigene Vor- und Nachlaufzeiten entfallen. Gespeicherte Kosten vergangener Buchungen bleiben erhalten. Prüfen Sie die Folgen für Zugriff und Preisberechnung vor dem Speichern.

Zum Lösen wählen Sie am Gerät **… → Lösen**, lesen und bestätigen die Rückfrage und speichern anschliessend die Ressource. Das Gerät bleibt bestehen und gehört auch bei bereits geplanten Buchungen nicht mehr fest zum Raum. Ohne weitere übergeordnete Zuordnung gelten wieder Sperrzeiten, Feiertage und Berechtigungen seines Standorts. Prüfen Sie diese und die selbständige Buchbarkeit des Geräts.

Vor **Speichern** können Sie einzelne Zuordnungsänderungen über **Änderungen anzeigen → Rückgängig** zurücknehmen. **Verwerfen** nimmt den ungespeicherten Ressourcenentwurf zurück.

### Ein neues Gerät direkt am Raum anlegen

**Equipment hinzufügen → Neues Equipment** steht zusätzlich mit **Darf Ressource bearbeiten** (1006) am gespeicherten Standort des Raums zur Verfügung. Erfassen Sie die verlangten Angaben und prüfen Sie den Hinweis, bevor Sie **Anlegen** wählen: Das Gerät und seine Zuordnung werden **sofort gespeichert**. Das Gerät hat den Aktivstatus des Raums und kann damit sofort aktiv sein.

Andere offene Änderungen am Raum bleiben ungespeichert; **Verwerfen** macht die bereits angelegte Gerätezuordnung nicht rückgängig. Bei einem noch nicht gespeicherten Standortwechsel entsteht das Gerät am gespeicherten Standort und zieht erst mit dem später gespeicherten Raum um.

## Teilräume verwalten

Ein zusammengelegter Raum besteht aus einzeln nutzbaren Teilräumen; die klassische Oberfläche nennt diese **Virtuelle Räume**. Eine Buchung des ganzen Raums belegt seine Teile mit. Eine Teilraumbuchung belegt auch den zugehörigen ganzen Raum, andere Teile können separat frei bleiben. Bei **Mehrfach buchbar** gilt keine ausschliessliche Belegung des betreffenden Raums.

Für **Teilräume** benötigen Sie neben den Rechten am Raum **Zusammengelegte Räume** (127; klassisch **Darf virtuelle Räume editieren**). Ohne dieses Recht ist der Abschnitt ausgeblendet. Ein Raum, der selbst Teilraum ist, kann hier keine weiteren Teilräume verwalten.

1. Wählen Sie **Teilräume → Teilraum hinzufügen**.
2. Wählen Sie ein oder mehrere sichtbare Räume am gleichen Standort mit gleichem Aktivstatus. Ein Raum mit eigenen Teilräumen ist gesperrt; der Raum selbst kann nicht sein eigener Teilraum sein.
3. Übernehmen Sie die Auswahl und prüfen Sie die Änderungen. Zum Lösen einer bestehenden Zuordnung verwenden Sie **… → Entfernen** und bestätigen die Rückfrage. Der entfernte Raum bleibt als eigene Ressource bestehen.
4. Prüfen Sie die Folgen für kommende Buchungen und wählen Sie erst dann **Speichern**. Warten Sie auf **Gespeichert** und kontrollieren Sie die Belegungen.

{{% alert title="Bestehende Belegungen mitprüfen" color="warning" %}}
Das Speichern führt auch kommende Buchungen der betroffenen ganzen Räume und Teilräume nach. Neue Teile werden nur belegt, soweit sie zur betreffenden Zeit frei sind; vorhandene Teilraumbuchungen bleiben erhalten. Erfolgreiches Speichern der Zuordnung garantiert deshalb nicht, dass jede bestehende Buchung bereits alle neu zugeordneten Räume belegt.

Belegungen entfernter Teile werden für noch nicht begonnene Belegungen freigegeben. Ein zusätzlich über eine Gliederung oder Klassifizierung mitgebuchter Raum kann belegt bleiben. Prüfen Sie die betroffenen Termine im Kalender und bearbeiten Sie Konflikte separat. Die Nachführung selbst versendet keine Änderungsmitteilungen und gleicht die Änderungen nicht mit Outlook ab.
{{% /alert %}}

Der wiederkehrende Abgleich ergänzt fehlende Belegungen, entfernt aber keine bestehenden Belegungen. Verwenden Sie ihn nicht als Ersatz für die Kontrolle nach einer geänderten Zuordnung. Bei mehreren Zuordnungen eines Teilraums zeigt **Ort** alle übergeordneten Räume; Standort und Aktivstatus ändern Sie dort, nicht am Teilraum selbst.

## Berechtigungen an der Ressource verwalten

Zusätzlich zu den Rechten für die Ressourcenverwaltung benötigen Sie das globale Recht **Berechtigungen an Ressourcen** (13; klassisch **Darf Berechtigungen für Ressourcen verwalten**). Damit erscheint **Berechtigungen** auch ohne **Bericht Berechtigungen** (59). Für die zentrale Liste **Alle Berechtigungen** und **Prüfen** bleibt dagegen das Leserecht **59** erforderlich. Ohne **Rollen verwalten** (4) dürfen Sie nur Rollen vergeben oder entfernen, die Sie an diesem Ort selbst haben.

Die Liste zeigt **Gruppe**, **Rolle** und **Woher**:

- **Hier** bezeichnet eine direkt an der Ressource vergebene Berechtigung. Mit den passenden Rechten hat sie ein Menü **… → Entfernen**.
- **Von …** mit Schloss nennt die Herkunft einer geerbten Berechtigung. Sie lässt sich hier nicht entfernen; bearbeiten Sie die ursprüngliche Zuweisung unter [**Einstellungen → Berechtigungen**]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Berechtigungen/_index.md" >}}).
- **Für alle Standorte** bezeichnet eine organisationsweite Zuweisung mit örtlichen Rechten. **Nur Rechte ohne Ort** bezeichnet dagegen keine zusätzliche örtliche Berechtigung. Beachten Sie auch Hinweise auf Rollen, die Rechte ohne Ort enthalten: Diese Rechte sind nicht auf die Ressource beschränkt.

### Eine direkte Berechtigung hinzufügen oder entfernen

1. Wählen Sie **Berechtigung hinzufügen**, sofern eine am Ort vergebbare Rolle vorhanden ist.
2. Wählen Sie **Gruppe** und **Rolle** und lesen Sie die Erklärung der Rolle. Gruppen zum **Buchen füreinander** sind für Berechtigungen gesperrt. **Wo** bleibt fest auf dieser Ressource; **Auch für alles darunter** gibt es hier nicht.
3. Prüfen Sie die Wirkung und bestätigen Sie mit **Hinzufügen**. Die Zuweisung ist damit gespeichert, unabhängig von offenen Stammdatenänderungen.
4. Zum Entfernen prüfen Sie die direkte Zuweisung **Hier**, öffnen **… → Entfernen**, lesen die Folgen und bestätigen nur bei beabsichtigtem Rechteentzug.

Hinzufügen und Entfernen behalten einen offenen Entwurf der Ressource bei. **Verwerfen** am Seitenende macht diese bereits bestätigten Berechtigungsänderungen nicht rückgängig. Nach dem Entfernen können vom Standort geerbte oder über andere Gruppen erteilte Rechte bestehen bleiben. Prüfen Sie die betroffenen Zugriffe; die [Hinweise zu Rechteentzug und Zwischenspeichern]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Berechtigungen/_index.md#eine-berechtigung-entfernen" >}}) gelten auch hier.

Fixes Equipment hat keinen eigenen Berechtigungsabschnitt. Unter **Ort** erklärt die Seite, von welchem übergeordneten Raum es seine Berechtigungen bezieht. Verwalten Sie die Zuweisungen an diesem Raum.

## Outlook einrichten

cordivo speichert die folgenden Outlook-Vorgaben, führt aber keinen laufenden Kalenderabgleich aus. Ein erfolgreicher Verbindungstest prüft den Kalenderzugriff, nicht die automatische Verarbeitung von Buchungen. Auch Add-in und Türschilder werden durch diese Einstellungen nicht angebunden.

Unter **Outlook** erfassen Sie das **Postfach** und wählen **Abgleich**. Angeboten werden die eingerichteten Modi, etwa **Microsoft 365**, **Exchange Online (EWS)** oder **Exchange 1/2 (EWS)**, sowie der bereits gespeicherte Modus. Bei EWS gehört die passende **Exchange-Adresse** dazu. Eine angebotene Auswahl beweist noch keinen funktionierenden Kalenderzugriff. Stimmen Sie die Einrichtung mit der Administration ab; siehe [Synchronisation]({{< relref "Betrieb/Synchronisation/_index.md" >}}).

**Im Outlook-Add-in** steuert unabhängig davon **Buchbar**, **Nur sichtbar** oder **Ausgeblendet**. Bei gewähltem Abgleich bestimmen Sie zusätzlich **In Outlook belegt als**, beispielsweise **Beschäftigt**.

{{% alert title="Folgen des Kalenderabgleichs prüfen" color="warning" %}}
Beim Einschalten entfällt der Vor- und Nachlauf, auch für Bestuhlungen und Bestellungen. Angewendete Exchange-Regeln bestimmen unter anderem Höchstdauer, Buchungshorizont, Serien und Überschneidungen. Die organisierende Person benötigt Kalenderabgleich. Prüfen Sie die angezeigten Folgen und speichern Sie bewusst.

Aktivieren Sie **Verwaiste Termine im Raumkalender löschen** nur nach Prüfung der Postfachberechtigungen: Kann ROOMS Organisatorpostfächer nicht lesen, können auch echte Termine aus dem Raumkalender gelöscht werden.
{{% /alert %}}

Verhindert eine Pflicht-Klassifikation ohne Standardwert das Speichern, lässt sich dieser Standard in cordivo nicht festlegen. Klären Sie die Konfiguration mit Ihrer Betreuung.

### Buchungsregeln aus Exchange verstehen

**Buchungsregeln aus Exchange** zeigt den gespeicherten Abrufstand mit Datum und den Spalten **Regel**, **Gilt** und **Festgelegt in**. Das ist keine Live-Abfrage. Beachten Sie den Hinweis zu noch fehlenden, gescheiterten oder veralteten Abrufen und dazu, ob die gemeldeten Regeln tatsächlich angewendet werden. Bei veralteten oder nicht angewendeten Regeln gilt die lokale Höchstdauer; ein angezeigter Exchange-Wert allein beweist keine wirksame Beschränkung. Regeln ändern Sie in Exchange, nicht in dieser Tabelle. Ein Abgleichtest aktualisiert diese Regeln nicht.

### Abgleich testen

Der Test steht für eine aktive Ressource mit vollständig gespeicherten Outlook-Einstellungen zur Verfügung. Er schreibt tatsächlich in deren Kalender: Er legt einen einstündigen Eintrag **TEST** rund zehn Jahre in der Zukunft an und versucht, ihn wieder zu löschen. Anders als beim Personentest wird der Eintrag nicht zusätzlich geändert.

1. Öffnen Sie die Ressource und gehen Sie zu **Outlook**.
2. Speichern Sie Änderungen an **Postfach**, **Abgleich** und **Exchange-Adresse** und warten Sie auf den Speicherabschluss. Bei solchen offenen Änderungen ist der Teststart gesperrt.
3. Wählen Sie **Abgleich testen**. Während **Test läuft** können Sie keinen weiteren Test über diesen Kasten starten. Ändern Sie währenddessen weder die Einrichtung noch den Aktivstatus der Ressource. Die Prüfung kann mehrere Minuten dauern; sie läuft auch nach dem Verlassen der Seite weiter.
4. Prüfen Sie alle vier Schritte: **Einstellungen prüfen**, **Testeintrag anlegen**, **Auf die Rückmeldung von Exchange warten** und **Testeintrag löschen**.

Am Testtag erscheinen Ergebnis und Schritte, später **Zuletzt getestet am …**. Ein Erfolg belegt Zugriff und Rückmeldung für diesen Testeintrag, nicht den Abgleichstand aller Buchungen oder die Annahme jeder Raumeinladung. Nach Änderungen an der Einrichtung laden Sie den gespeicherten Stand neu und testen erneut.

Eine einzelne Zeitüberschreitung bei der Rückmeldung beweist noch keine fehlerhafte Einrichtung. Prüfen Sie den Teststand und die Bereinigung und starten Sie bei Bedarf mit **Nochmals testen** einen neuen Test. Bei wiederholt fehlender Exchange-Rückmeldung oder einem gescheiterten Schritt lässt die Administration Postfachzugriff, Adressen, Erreichbarkeit und Abgleichdienst prüfen. Ein bekannter verbliebener Testeintrag wird beim neuen Test erneut zur Bereinigung vorgesehen; das garantiert seine Entfernung nicht.

{{% alert title="Zurückgebliebene Testeinträge entfernen" color="warning" %}}
Scheitert **Testeintrag löschen**, prüfen Sie den angezeigten Tag im Raumkalender und entfernen Sie einen verbliebenen Eintrag **TEST** von Hand. Prüfen Sie dies auch nach einem abgebrochenen Test. Wiederholen Sie Tests nicht parallel oder als Ersatz für die Kontrolle der Bereinigung.
{{% /alert %}}

## Anlegen, deaktivieren und löschen

### Eine neue Ressource anlegen

1. Wählen Sie in der Liste **Neue Ressource**.
2. Erfassen Sie **Art**, **Bezeichnung**, **Beschreibung**, **Kurzname** (eindeutig), **Standort** und **Workflow**. Sie können nur Arten mit dem passenden Verwaltungsrecht anlegen; am Zielstandort benötigen Sie das Recht **Darf Ressource bearbeiten**.
3. Wählen Sie **Anlegen**. Die Ressource entsteht **inaktiv** und ihre Detailseite öffnet sich.
4. Ergänzen Sie die Angaben und speichern Sie. Aktivieren Sie die Ressource erst, wenn ihre Einrichtung geprüft ist.

Die Art lässt sich nach dem Anlegen nicht ändern. Den gewählten Workflow ändern Sie anschliessend unter **Workflow** auf dieser Seite. Bei Überschreitung der Ressourcenlizenz verlangt die Aktivierung eine Bestätigung; sie kann trotzdem ausgeführt werden. Für **Neues Equipment** an einem bestehenden Raum gilt dagegen die oben beschriebene sofortige Zuordnung mit dem Aktivstatus des Raums.

### Deaktivieren und wieder aktivieren

Öffnen Sie **Mehr → Deaktivieren**, lesen Sie die Folgen und bestätigen Sie. Die Aktion speichert den Aktivstatus separat; offene Formularänderungen sind damit nicht gespeichert. **Aktivieren** schaltet eine inaktive Ressource wieder ein. Fixes Equipment und Teilräume folgen dem übergeordneten Raum.

{{% alert title="Deaktivieren annulliert keine Buchungen" color="warning" %}}
Die Ressource und ihre untergeordneten Ressourcen werden für neue Buchungen deaktiviert; vorhandene Buchungen bleiben bestehen. Prüfen Sie über **Mehr → Buchungen in «Übersichten»**, welche kommenden Buchungen separat bearbeitet werden müssen. Inaktive Ressourcen zählen nicht zum Ressourcen-Lizenzlimit.
{{% /alert %}}

### Endgültig löschen

**Mehr → Löschen** ist nur möglich, wenn keine gespeicherten Buchungsreferenzen und keine sperrenden Verknüpfungen bestehen. Das betrifft auch vergangene Buchungen. Weitere Sperren sind beispielsweise Preise, Benachrichtigungen, Firmen, Fragenkataloge, Türschild, Türen, Outlook-Abgleich und Planungsregeln. Die deaktivierte Aktion nennt den Grund. Deaktivieren Sie eine weiterhin referenzierte Ressource, statt Verknüpfungen nur zum Erzwingen einer Löschung zu entfernen.

Beim bestätigten Löschen gehen unter anderem Fotos, Dokumente, Ausstattung und Bestuhlungen endgültig verloren. Die Ressource wird aus den Ortsauswahlen und Ausnahmen von Regeln entfernt; gemeinsame Sperrzeiten und Feiertage bleiben für ihre übrigen Orte erhalten, ihre eigenen Öffnungszeiten werden gelöscht. Zugeordnetes fixes Equipment bleibt als eigene Ressource ohne diesen Raum erhalten. Ist es danach keiner anderen übergeordneten Ressource mehr zugeordnet, gelten die Zeitregeln seines Standorts und es übernimmt dessen Rechte; andernfalls bleibt es fixes Equipment. Buchungen werden nicht mit der Ressource gelöscht. Die klassische Ressourcenliste verweist für das Löschen auf cordivo.

## Preise und Bestuhlungskosten verwalten

Mit zusätzlichem Recht **Darf Konfiguration System verwalten** (26) zeigt die Ressourcenseite die für sie geltenden Preisregeln und **Preis prüfen**. Öffnen Sie eine Regel oder verwenden Sie **Preisregel hinzufügen**. Für Bestuhlungspreise wählen Sie die betreffende Bestuhlung beziehungsweise deren Preisregeln. Es handelt sich um dieselben Regeln wie unter [**Einstellungen → Regeln → Preise**]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Preise/_index.md" >}}), nicht um eine lokale Preiskopie.

Regeländerungen speichern automatisch und unabhängig vom Ressourcenentwurf. Neue Regeln beginnen ausgeschaltet. Prüfen Sie Umfang, Reihenfolge, Mehrwertsteuer und die Preisprobe vor dem Einschalten. **Preis prüfen** verwendet die gespeicherten Angaben; speichern Sie einen geänderten Ressourcenentwurf zuerst. Eine Bestuhlung kann einen eigenen Zuschlag zusätzlich zum Raumpreis erhalten, auch als Standard oder als Abweichung vom Standard.

## Welche Angaben lassen sich nicht bearbeiten? {#welche-angaben-verwalte-ich-in-der-klassischen-oberfläche}

Fehlermeldung, externe ID, Türschild und die Definition der Workflows lassen sich in cordivo nicht bearbeiten. Auch die klassische **Equipment Schnellerfassung** ist kein Erstellungsweg in cordivo. Preise, Bestuhlungskosten und deren Annullierungsbedingungen verwalten Sie als Preisregeln, Feiertage und Öffnungszeiten unter **Zeiten**. Gespeicherte Informationen können unter **Auf einen Blick** stehen, ohne dort bearbeitbar zu sein. Türen über eine cordivo-Verbindung ordnen Sie im Abschnitt **Türen** dieser Seite zu; siehe [Türen und Check-in-Regeln]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Tueren/_index.md" >}}). Für nicht angebotene Änderungen ziehen Sie die Betreuung bei; die separate Anleitung für ROOMS ist kein Ausweichweg innerhalb einer Cordivo-Installation.
