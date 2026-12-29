---
title: "cordivo (PlaceMe): Ressourcen suchen, buchen und Buchungen verwalten"
linkTitle: "cordivo (PlaceMe)"
weight: 40
description: 'In cordivo freie Zeitfenster finden, Buchungen verwalten und Ansichten speichern oder teilen'
---

Die separate Weboberfläche cordivo ist auch unter dem Namen PlaceMe bekannt. Unter **Buchen** suchen Sie Ressourcen und freie Zeitfenster, unter **Übersichten** verwalten Sie vorhandene Buchungen. Die Suche und die gespeicherten Listen in der klassischen ROOMS-Oberfläche sind davon getrennt.

Administratoren verwalten unter **Einstellungen → Farben** die [Buchungs- und Ressourcenfarben]({{< relref "3VROOMS-Module/PlaceMe/Farben/_index.md" >}}). Die Farbregeln gelten auch für die klassische ROOMS-Oberfläche. Unter **Einstellungen → Buchungen** richten Sie [eigene Felder]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Felder/_index.md" >}}), [Prüfungen]({{< relref "3VROOMS-Module/PlaceMe/Pruefungen/_index.md" >}}) und [Vorgaben für Werte, Status, Aktionen, Mails und Beenden]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Buchungsregeln/_index.md" >}}) ein. Dafür sind zusätzliche Einstellungs- und Konfigurationsrechte erforderlich.

## Voraussetzung

- Sie sind in cordivo angemeldet.
- Für die beiden Navigationseinträge benötigen Sie **Darf Sektion 'Reservieren' nutzen** oder **Darf Sektion 'Listen' nutzen**.
- Die Ressourcenauswahl berücksichtigt aktive Ressourcen und Ihre globalen Buchungsrechte für den Ressourcentyp. Im Suchzeitraum benötigen Sie auf der Ressource **Darf Reservationen lesen** oder ein gültiges provisorisches beziehungsweise definitives Buchungsrecht. Leserechte allein erlauben keine Buchung.
- Für eine neue Buchung benötigen Sie **Darf prov. Reservationen buchen** oder **Darf def. Reservationen buchen** für die Ressource und den gewählten Zeitraum. Der Workflow muss einen passenden Anfangsstatus anbieten. Beim Speichern werden Berechtigungen und Buchungsregeln erneut geprüft. Ein Suchtreffer allein garantiert keinen erfolgreichen Abschluss.
- Zum Auswählen oder Wechseln einer Bestuhlung benötigen Sie das globale Recht **Darf Reservationen mit Bestuhlungen buchen** (ID 28). Bei einer vorhandenen Buchung benötigen Sie auch das Bearbeitungsrecht. Ohne Bestuhlung benötigen Sie beim Erstellen und Bearbeiten einer Raumbuchung **Darf Reservationen ohne Bestuhlung erstellen** (ID 168). Ohne **Darf Reservationen ohne Personenanzahl buchen** (ID 94) müssen Sie eine Personenanzahl angeben.
- Zum Hinzufügen oder Entfernen von Teilnehmenden benötigen Sie das globale Recht **Darf Teilnehmer editieren** (ID 57). Bei einer vorhandenen Buchung müssen Sie diese auch bearbeiten und die vollständigen Buchungsdetails sehen dürfen. Ohne Änderungsrecht bleibt eine sichtbare Teilnehmendenliste schreibgeschützt. Bei eingeschränkten Detailrechten wird sie ausgeblendet.

Die Administration verwaltet diese Rechte unter [Rollen und Rechte]({{< relref "3VROOMS/Einstellungen/Sicherheitsdaten/Rollen/RechteVerwalten/_index.md" >}}).

## Anmelden und eine abgelaufene Sitzung erneuern

Öffnen Sie die cordivo-Webadresse oder einen direkten Link zu einer Seite. Ohne aktive Sitzung werden Sie zur Anmeldung Ihrer Organisation weitergeleitet. Nach erfolgreicher Anmeldung öffnet cordivo die aufgerufene Seitenadresse wieder. Nach **Abmelden** erscheint **Du bist abgemeldet.**; über **Anmelden** können Sie sich erneut anmelden.

Erscheint während der Arbeit **Deine Sitzung ist abgelaufen**, wählen Sie **Neu anmelden**. Auf dem Telefon steht diese Aufforderung am unteren Bildschirmrand. Bei der erneuten Anmeldung gehen ungespeicherte Eingaben verloren; die Rückkehr zur Seitenadresse stellt keinen Buchungsentwurf wieder her. Prüfen Sie danach die Buchungsliste beziehungsweise den gespeicherten Buchungsstand, bevor Sie eine Aktion erneut ausführen.

Bei **Für dich ist noch nichts freigeschaltet.** prüfen Sie das angezeigte Konto. Ist es das falsche, wählen Sie **Abmelden** und melden sich mit dem richtigen Konto an. Andernfalls wenden Sie sich an die ROOMS-Administration Ihrer Organisation. Kann die Sitzung wegen eines Verbindungsfehlers nicht geprüft werden, verwenden Sie nach Prüfung der Verbindung **Erneut versuchen**.

## Wo finde ich die Funktionen?

Öffnen Sie die cordivo-/PlaceMe-Webadresse Ihrer Organisation und wählen Sie in der Navigation:

- **Buchen**, um Ressourcen und passende freie Zeitfenster zu suchen.
- **Übersichten**, um vorhandene Buchungen zu filtern, zu öffnen und im erlaubten Umfang zu bearbeiten oder zu annullieren.
- **Aufgaben**, um Buchungen zu bestätigen, Bestellungen zu entscheiden oder [Aufträge Ihrer Teams vor Ort zu erledigen]({{< relref "3VROOMS-Module/PlaceMe/Aufgaben/_index.md" >}}). Die Register erscheinen nach Ihren jeweiligen Rechten. Für Aufträge sind keine Buchungsrechte erforderlich.

Unter **Start** finden Sie **Heute**, **Kommende**, **Wartet auf andere**, **Vergangene** und **Serien**. Unter **Serien** öffnen Sie Ihre organisierten ROOMS-Serien mit kommenden Terminen; siehe [Serien buchen und verwalten]({{< relref "3VROOMS-Module/PlaceMe/Serien/_index.md" >}}). Auf dem Telefon öffnen Sie **Start** in der unteren Navigation und **Übersichten** über **Mehr → Übersichten**. Auch die Buchungskarte auf **Heute** öffnet die jeweilige Buchung.

Über das Zahnrad gelangen Sie zu **Einstellungen**, sofern Sie das Recht **Darf Sektion 'Einstellungen' nutzen** besitzen. Die [Anleitung zu den Einstellungen]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/_index.md" >}}) erklärt die gruppierte Leiste, das Einklappen, die Suche und die Navigation auf dem Telefon. Das persönliche **Erscheinungsbild** wählen Sie am Computer im Kontomenü über Ihr Profilbild, auf dem Telefon unter **Mehr**: **System**, **Hell** oder **Dunkel**. Die Auswahl gilt für diesen Browser. **System** richtet sich nach dem Gerät.

Über **Profil** im Kontomenü, auf dem Telefon **Mehr → Profil**, ändern Sie Ihre [persönlichen Angaben, Buchungsvorgaben und Mitteilungen]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Personen/_index.md" >}}). Dafür benötigen Sie kein Personenverwaltungsrecht. Berechtigte Personen öffnen die Personenliste unter **Einstellungen → Personen**.

Bei wenig Platz am Computer zeigt die obere Leiste zunächst nur das cordivo-Zeichen statt des ganzen Logos. Weitere Navigationseinträge finden Sie bei Bedarf unter **Mehr**. Die aktuelle Seite, das vorhandene Einstellungszahnrad und das Kontomenü bleiben direkt erreichbar. Eine Aufgabenanzahl steht gegebenenfalls beim Eintrag **Aufgaben** im Menü.

## Einen Raum unter Heute sofort buchen

**Start → Heute → Jetzt frei** schlägt freie Räume anhand Ihrer persönlichen Standardstandorte und Standardkapazität vor. Fehlende Vorgaben schränken die Suche nicht entsprechend ein. Die Vorschläge übernehmen nicht die zuletzt verwendete Ansicht unter **Buchen**.

Ein Klick auf eine Dauer kann die Buchung unmittelbar erstellen. Dafür benötigen Sie zusätzlich das globale Recht **Darf Schnellreservationen durchführen** (ID 112); die Ressource muss Schnellbuchungen erlauben. Die Schnellbuchung erhält einen Titel nach dem Muster **Gebucht für [Name]** und den ersten erlaubten definitiven, sonst provisorischen, sonst temporären Status. Möchten Sie Titel oder Status selbst wählen, verwenden Sie **Buchen** und prüfen Sie die Angaben vor dem Abschluss.

1. Prüfen Sie Raum, Standort und **Frei bis …**. Die angezeigten Vorschläge sind keine vorläufigen Reservierungen.
2. Wählen Sie **30 Min.** oder **1 Std.**. Nicht mögliche Dauern werden nicht angeboten. Die Buchung beginnt ab der nächsten vollen Minute. Für eine andere Zeit öffnen Sie am Computer **Andere Zeit**; **Alle Räume anzeigen**, auf dem Telefon **Alle Räume**, führt zu **Buchen**.
3. Kann der Raum mit Ihren Vorgaben direkt gebucht werden, ist die Buchung jetzt gespeichert. Andernfalls oder bei fehlenden Pflichtangaben öffnet sich die vorausgefüllte Buchungsseite, auf dem Telefon zunächst der Eingabebereich. Ergänzen und prüfen Sie dort die Angaben vor dem Buchen.
4. Prüfen Sie die Erfolgsmeldung. Eine provisorische oder temporäre Buchung ist keine definitive Bestätigung. Beachten Sie eine angezeigte Bestätigungsfrist.

{{% alert title="Rückgängig annulliert die Buchung" color="warning" %}}
Die Erfolgsmeldung bietet **Rückgängig** nur an, wenn die soeben erstellte Schnellbuchung annulliert werden darf und die Vorschau keine Kosten ergibt; sonst bietet sie **Öffnen**. **Rückgängig** annulliert die gespeicherte Buchung ohne weitere Rückfrage. Auch zwischenzeitliche Änderungen können davon betroffen sein. Prüfen Sie bei Unsicherheit zuerst die Buchung über die Buchungsliste. Die Gebührenfreiheit wird beim Ausführen erneut geprüft; entstehen inzwischen Kosten, wird die Rücknahme abgewiesen. Eine Annullierung nimmt bereits veranlasste Nachrichten nicht zurück.
{{% /alert %}}

Ist der Raum inzwischen belegt oder fehlt die Bestätigung, prüfen Sie vor einem erneuten Versuch die Buchungsliste. Verwenden Sie **Buchen**, wenn kein passender Vorschlag vorhanden ist.

## Eigene Buchungen und Einladungen unter Start finden {#eigene-buchungen-unter-start-finden}

**Heute**, **Kommende** und **Vergangene** zeigen Ihre eigenen Buchungen und Buchungen, zu denen Sie als Teilnehmende eingeladen sind. Als eigene gelten Buchungen, bei denen Sie erstellende, organisierende oder verantwortliche Person sind. Für eine Einladung muss der Teilnehmendeneintrag mit Ihrer ROOMS-Person verknüpft sein; ein blosser Name oder eine E-Mail-Adresse genügt nicht. Unterbuchungen einer Raumkombination erscheinen nicht als eigene Einträge. Es gelten weiterhin die Leserechte für die Buchung.

In **Kommende**, **Wartet auf andere** und **Vergangene** stehen auch Ihre [Bestellungen ohne Raumbuchung]({{< relref "3VROOMS-Module/PlaceMe/Bestellen/_index.md" >}}). Diese belegen keinen Raum. **Start → Heute → Etwas bestellen**, am Computer auch **Kommende → Etwas bestellen**, öffnet den eigenständigen Bestellablauf, sofern ein Lieferort für Sie verfügbar ist.

Einladungen stehen zeitlich einsortiert zwischen Ihren eigenen Buchungen und sind mit **eingeladen von …** statt eines Status gekennzeichnet. Genannt wird die organisierende Person, nicht die erstellende. Sind Sie zugleich erstellende, organisierende oder verantwortliche Person, erscheint die Buchung als eigene. Auf **Heute** zählt die Begrüssung beides als **Termine**, nicht aber Bestellungen ohne Raumbuchung. Bei einer Einladung unter **Als Nächstes** öffnet **Ansehen** das Buchungspanel; die nächste Bestellung ersetzt diese Buchungskarte nicht.

| Liste | Inhalt |
| --- | --- |
| **Kommende** | Noch nicht beendete Buchungen, einschliesslich laufender Buchungen, sowie Bestellungen mit künftiger Lieferzeit, zeitlich aufsteigend. |
| **Wartet auf andere** | Eigene, noch nicht beendete provisorische und temporäre Buchungen sowie eigene kommende Bestellungen mit offener Kostenfreigabe, keine blossen Einladungen. Dazu gehören auch Buchungen, die Sie selbst bestätigen könnten; die Liste bestimmt nicht, wer entscheiden darf. |
| **Vergangene** | Beendete Buchungen und Bestellungen ab erreichter Lieferzeit, zeitlich absteigend. |

Unter **Kommende** und **Vergangene** ist **Alle** vorausgewählt. **Von mir** beschränkt die Buchungen auf Ihre eigenen; Ihre Bestellungen bleiben enthalten. Annullierte Einträge sind zunächst ausgeblendet. Mit **Annullierte** zeigen Sie diese zusätzlich an. **Suchen** durchsucht auch noch nicht geladene Einträge der gewählten Auswahl und findet annullierte Einträge auch bei ausgeschaltetem Schalter. Bei Bestellungen werden unter anderem Artikel, Lieferort, genaue Ortsangabe und Bemerkung durchsucht. Die Suche wechselt nicht in die andere Zeitliste. **Wartet auf andere** hat weder Auswahl **Alle / Von mir** noch Suchfeld oder Annullierte-Schalter. Für Ihre eigenen Bestätigungsaufgaben verwenden Sie **Aufgaben → Zu bestätigen**, für Kostenfreigaben **Aufgaben → Bestellungen**.

Zunächst werden bis zu **50 Einträge** geladen. Mit **Weitere 50 laden** ergänzen Sie die Liste. **… von … Einträgen** zählt die gefilterte Auswahl; die Zahlen an den Reitern **Kommende** und **Wartet auf andere** bleiben unabhängig von Suche, **Von mir** und Annullierte-Schalter und zählen keine annullierten Einträge. Die Wochenübersicht auf **Heute** ersetzt diese Listen nicht: Sie zeigt höchstens 100 noch anstehende eigene Buchungen, Einladungen und Bestellungen der laufenden Woche und fehlt auf dem Telefon. Bestellzeiten richten sich nach der Zeitzone des Lieferorts, Buchungszeiten nach Ihrer Profilzeitzone.

Bei vielen Suchtreffern zeigt **… von mehr als 1'000 Einträgen** eine Untergrenze statt der genauen Anzahl. Mit **Weitere 50 laden** können Sie weiterhin zusätzliche Treffer anzeigen. **Suchen** erlaubt bis zu **200 Zeichen**. Unter **Vergangene** werden auch ältere Einträge durchsucht; die automatische Dreimonatsgrenze aus **Übersichten** gilt hier nicht.

### Eine Einladung ansehen

Öffnen Sie eine Einladung in einer dieser Listen oder auf **Heute**. Ohne Bearbeitungsrecht zeigt das Panel **Du bist eingeladen** und nennt die organisierende Person als Kontakt für Änderungen. **Alle Angaben** öffnet die vollständige schreibgeschützte Seite. Das Stiftsymbol und **Weitere Aktionen** fehlen im Einladungspanel; auch auf der vollständigen Seite fehlt **Weitere Aktionen**. Die Einladung allein erteilt kein Änderungsrecht.

**Einchecken** bleibt verfügbar, wenn die Buchung und die Check-in-Regeln dies erlauben. Sind Sie zugleich für die Cateringgenehmigung zuständig, können Sie unter **Alle Angaben → Catering und Services** die Bestellung freigeben oder ablehnen. Diese Entscheidung erlaubt keine allgemeine Buchungsbearbeitung. Dürfen Sie die eingeladene Buchung ohnehin bearbeiten, öffnet sie sich mit den üblichen Bearbeitungsaktionen statt mit dem Einladungshinweis.

## Ein freies Zeitfenster suchen

1. Öffnen Sie **Buchen**. Ohne vorgegebene Ansicht oder Zeit startet die Suche für eine Stunde ab der nächsten halben Stunde, frühestens um 08:00. Würde sie nach 20:00 enden, wird morgen 08:00–09:00 vorgeschlagen.
2. Öffnen Sie das Feld für den **Zeitraum**. Wählen Sie beispielsweise **Heute**, **Morgen** oder **Nächste 7 Tage**. Solche Vorgaben und relative Texteingaben wie `in 2 Wochen` oder `+3` wandern mit dem Datum. Getippte Kalenderdaten wie `20.5` oder `11. Januar 2027` und im Kalender gewählte Daten sind fest. Auch Zeiträume wie `18. Mai bis 5. Juni` sind möglich. Eine getippte Angabe bestätigen Sie mit Enter, einen Kalenderzeitraum mit dem zweiten angeklickten Tag. Das Suchfenster umfasst höchstens **62 Kalendertage**, einschliesslich Anfangs- und Enddatum.
3. Öffnen Sie das **Tägliche Zeitfenster** und prüfen Sie **Von** und **Bis**. Normalerweise muss die Ressource während des ganzen täglichen Fensters frei sein. Mit **Kürzer als das Zeitfenster** geben Sie eine kürzere **Benötigte Dauer** an, beispielsweise eine Stunde zwischen 13:00 und 18:00.
4. Prüfen Sie die Zeitzone unten im Zeitfenster über **Zeiten in … → Ändern**. Datum und Uhrzeit beziehen sich auf diese Zone. Auf dem Telefon öffnen Zeitraum und Zeitfenster einen gemeinsamen Eingabebereich.
5. Schränken Sie die Ressourcen mit der Textsuche und **Filter** ein, beispielsweise nach Standort oder Ressourcentyp. Aktive Kriterien erscheinen als einzelne Filterfelder.
6. Prüfen Sie die Ergebnisse: Ressourcen mit einem passenden buchbaren Zeitraum stehen zuerst, weitere passende Ressourcen unter **Zur gewünschten Zeit nicht verfügbar**. Mit **Nur verfügbare** blenden Sie Ressourcen ohne passenden Zeitraum aus. Wählen Sie bei Bedarf **Liste** statt **Kalender**.

Ein angebotener Buchungszeitraum bedeutet, dass innerhalb des Suchfensters ein zusammenhängender Zeitraum der benötigten Dauer gefunden wurde. Pro verfügbarer Ressource wird der früheste passende Zeitraum vorgeschlagen. Die Ressource muss nicht an allen Tagen oder über das gesamte Datumsfenster frei sein. Das tägliche Zeitfenster wird für jeden Kalendertag separat angewendet.

Ohne andere Vorgabe im Seitenlink ist **Nur verfügbare** ausgeschaltet. Die Auswahl bleibt beim Wechsel zwischen **Kalender** und **Liste** erhalten und steht im Seitenlink. Bleibt die Suche mit eingeschaltetem Schalter leer, schalten Sie ihn aus, um auch passende zugängliche Ressourcen ohne Buchungsvorschlag zu sehen.

Die Suche berücksichtigt die längste zugewiesene Vorbereitungsfrist des Raums und seiner mitgebuchten Teilräume. Der vorgeschlagene Beginn liegt frühestens nach Ablauf dieser Frist ab dem Suchzeitpunkt. **Jetzt frei** lässt Räume aus, deren Frist für den unmittelbaren Beginn nicht reicht. Bei virtuellen Räumen werden auch Öffnungszeiten, Sperrzeiten und Feiertage der Teilräume mit deren jeweiligen Buchungsrechten geprüft. Ein älterer Suchvorschlag kann beim Speichern trotzdem abgewiesen werden; die Fristen und Regeln werden dann erneut geprüft.

**Ganzer Tag** erweitert das tägliche Suchfenster und behält die bisherige benötigte Dauer. Das bedeutet nicht, dass die Ressource den ganzen Tag frei sein muss. Belegungen, Öffnungszeiten und Ressourcenregeln gelten weiterhin.

**Zur gewünschten Zeit nicht verfügbar** bedeutet, dass kein passender buchbarer Zeitraum gefunden wurde. Das kann an einer Belegung, am Buchungsfenster, an weiteren Regeln oder an fehlenden Buchungsrechten liegen. Ein leerer Zeitstrahl allein beweist deshalb keine Buchbarkeit. Ohne Buchungsvorschlag öffnen Sie im Kalender über den Ressourcennamen die Rauminformationen, in der Liste über **Details**. Damit wird keine Buchung begonnen. Ändern Sie bei Bedarf Suchzeit oder Kriterien. Die Anzeige erweitert weder Ihre Rechte noch die Auswahl auf inaktive Ressourcen.

Im **Kalender** können Sie bei einer solchen Ressource auch eine andere freie Stelle wählen oder einen Zeitraum markieren. Dafür benötigen Sie Buchungsrechte für den gewählten Zeitpunkt; ein fehlender Suchvorschlag allein sperrt die Kalenderauswahl nicht. Zeitlich begrenzte Rechte und das Recht zum Buchen in der Vergangenheit gelten weiterhin, gegebenenfalls unter Berücksichtigung des Vorlaufs. Bekannte Belegungen und Beschränkungen können die Auswahl verhindern. Sind die Kalenderdaten für den gewählten Ausschnitt noch nicht geladen, kann sich trotzdem ein Entwurf öffnen. Erst die erfolgreiche Buchungsaktion bestätigt, dass der gewählte Zeitraum gebucht wurde.

Bei Ressourcen mit Buchungsrecht kennzeichnen hinterlegte Bereiche mit **Buchbar ab …** oder **Buchbar bis …** die Grenzen aus dem Buchungsfenster und zeitlich begrenzten Buchungsrechten. Die Hinweise betreffen den **Beginn einer neuen Buchung**, nicht die Belegung des Raums. Sie nennen den ersten oder letzten buchbaren Tag; bei einer Grenze innerhalb des Tages steht zusätzlich die Uhrzeit in der angezeigten Kalenderzeitzone dabei. Auch eine deshalb abgewiesene Kalenderauswahl nennt die Grenze. Wählen Sie einen zulässigen Beginn und prüfen Sie weiterhin Belegungen und die übrigen Buchungsregeln.

Mit **Jetzt** wird das Zeitfenster anhand der aktuellen Uhrzeit neu gesetzt. Die Uhrzeit läuft während der geöffneten Seite nicht fortlaufend mit. Die Pfeile beim Zeitraum verschieben ihn um seine Länge und wählen dabei feste Daten. Zeitraum und Zeitfenster stehen auch im Seitenlink. Prüfen Sie diese nach dem Öffnen eines Links oder einer gespeicherten Ansicht.

Weitere Ergebnisse werden beim Scrollen nachgeladen. Die angezeigte Ressourcenanzahl bezieht sich auf bereits geladene Ergebnisse.

{{% alert title="Suchvorschlag und Prüfung beim Speichern" color="info" %}}
Die Raumsuche berücksichtigt das [Buchungsfenster]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Buchungsregeln/_index.md#buchungsfenster" >}}) und Buchungsprüfungen, deren Ergebnis schon aus Zeitpunkt, Dauer, Ihren Rechten oder Ressourcenangaben feststeht. Verhindern diese Regeln jeden passenden Beginn, bleibt ein ansonsten passender zugänglicher Raum unter **Zur gewünschten Zeit nicht verfügbar** sichtbar; mit **Nur verfügbare** wird er ausgeblendet. Bei flexibler Suche kann ein späterer erlaubter Beginn im freien Intervall angeboten werden; feste Zeiten werden nicht eigenständig verschoben. Prüfungen, die erst Ihre weiteren Eingaben wie Titel, Status oder Personenzahl benötigen, bleiben beim Speichern wirksam. Prüfen Sie den tatsächlich angebotenen Zeitraum.
{{% /alert %}}

### Liste und Kalender

Die Seite öffnet standardmässig mit **Kalender**. Sie können zu **Liste** wechseln. **Plan** ist deaktiviert.

#### Raumkombinationen im Kalender erkennen

- **Verbund** kennzeichnet einen kombinierten Raum.
- **Teilraum** steht unter dem Namen eines zugehörigen Teilraums. Jeder Raum hat eine eigene Kalenderzeile mit seiner Belegung. Sie können ihn über einen passenden Buchungsvorschlag oder eine erlaubte freie Stelle in seiner Kalenderzeile einzeln auswählen.

Innerhalb desselben Verfügbarkeitsbereichs stehen bereits geladene Teilräume eingerückt nach ihrem Verbund. Verfügbare und unter **Zur gewünschten Zeit nicht verfügbar** aufgeführte Räume bleiben getrennt. Ist in diesem Bereich kein zugehöriger Verbund geladen, bleibt die Kennzeichnung **Teilraum** ohne Einrückung sichtbar. Das kann etwa an einem Filter liegen oder daran, dass der Verbund noch nicht geladen ist oder im anderen Verfügbarkeitsbereich steht. Beim Nachladen kann sich die Reihenfolge entsprechend ändern.

Gehört ein Teilraum zu mehreren angezeigten Verbünden, steht er nur einmal, beim ersten bereits geladenen Verbund in der Suchreihenfolge desselben Verfügbarkeitsbereichs. Die Kennzeichnung berücksichtigt nur Verknüpfungen zwischen aktiven Räumen, für die Sie im Suchzeitraum Lese- oder Buchungsrechte haben. Sie ist keine vollständige Übersicht aller eingerichteten Raumverknüpfungen.

Die Gruppierung fasst keine Belegungen zusammen. Prüfen Sie die Zeile des gewünschten Raums. Die Wirkung einer Buchung auf verknüpfte Räume ist unter **Kombinierte und verknüpfte Räume** beschrieben.

Unterbuchungen erkennen Sie im Kalender an einem Verknüpfungssymbol, einem gestrichelten Rand und einer zurückhaltenderen Darstellung, sofern Sie den Buchungstitel sehen dürfen. Diese Blöcke lassen sich weder verschieben noch an den Rändern zeitlich verändern. Öffnen Sie zum Bearbeiten die Hauptbuchung wie unter **Kombinierte und verknüpfte Räume** beschrieben.

#### Den Zeitstrahl einstellen

Ohne andere Vorgabe in einem Link oder einer gespeicherten Ansicht öffnet der Kalender mit **Arbeitszeit**. Dafür gelten **Arbeitsbeginn** und **Arbeitsende** aus Ihren persönlichen ROOMS-Einstellungen. Fehlende Angaben werden durch die Vorgaben Ihrer Organisation ergänzt. Ergibt sich daraus kein gültiger Zeitraum, verwendet cordivo gültige Organisationsvorgaben oder 08:00–17:00. Die dargestellte Arbeitszeit ist keine Öffnungszeit der Ressource und ändert weder Suchkriterien noch Buchungsrechte.

Am Computer steht die Zoomauswahl in der Ergebniszeile über dem Zeitstrahl. Ein Klick auf die aktuelle Stufe öffnet das Menü:

| Bereich | Zoomstufen |
| --- | --- |
| **Ein Tag** | **4 Stunden**, **6 Stunden**, **Arbeitszeit**, **12 Stunden**, **Ganzer Tag** |
| **Mehrere Tage** | **2 Tage**, **3 Tage**, **Arbeitswoche**, **Woche**, **2 Wochen**, **Monat** |

- **Plus / Näher zoomen** zeigt die nächste nähere Stufe, **Minus / Weiter weg zoomen** die nächste weitere. Auch **Strg + Mausrad** und eine Zoomgeste mit zwei Fingern wechseln die Stufe.
- In der Zeile darüber öffnen Sie neben **Kalender / Plan / Liste** das Menü für die Spanne. **Tag** wählt **Arbeitszeit**; **Arbeitswoche**, **Woche** und **Monat** wählen ihre gleichnamige Zoomstufe.
- Unter **Eigene Stunden …** geben Sie **Von und bis** ein und wählen **Übernehmen**. Das Ende muss nach dem Beginn am selben Tag liegen. `24:00` ist als Ende möglich. Diese Stunden füllen die Breite des Zeitstrahls.
- Auf dem Telefon öffnen Sie das Feld für Zeitraum und Zeitfenster. Die Zoomauswahl steht dort unter **Spanne**. Im Zeitstrahl können Sie seitlich scrollen und mit zwei Fingern zoomen.

Bei den Stufen für einen Tag bleiben die übrigen Stunden durch seitliches Scrollen erreichbar. Stunden ausserhalb Ihrer Arbeitszeit sind zurückhaltend hinterlegt, die Beschriftung ist gedämpft. Auch dort können Sie im Rahmen Ihrer Rechte und der Ressourcenregeln buchen. Von **2 Tage** bis **2 Wochen** zeigt jeder Tag nur Ihre Arbeitszeit mit den eingestellten Minuten. **Monat** zeigt ganze Tage. Für Buchungen ausserhalb der dargestellten Arbeitszeit wählen Sie **Arbeitszeit** oder **Ganzer Tag** in der Zoomauswahl und scrollen bei Bedarf zur gewünschten Uhrzeit.

Die Zoomstufe bestimmt den Ausschnitt, nicht die Länge des Suchzeitraums. Ändern Sie im Tagesausschnitt das tägliche Suchfenster oder wählen **Jetzt**, verschiebt sich der Ausschnitt bei Bedarf zur Suchzeit. Ist das Fenster breiter als der Ausschnitt, wird sein Anfang angezeigt. Beim Öffnen einer Ansicht mit eigenen Stunden beginnt der Ausschnitt dagegen bei deren eingestelltem Beginn. Scrollen Sie über die Grenze des Suchzeitraums hinaus, folgt der Suchzeitraum dem angezeigten Tag und behält seine Länge. Prüfen Sie deshalb das Datum vor einer Buchung. Ein gezogener Buchungszeitraum bleibt auf den Tag begrenzt, an dem das Ziehen begonnen hat.

**Ganzer Tag** in der Zoomauswahl zeigt 00:00–24:00. Die gleichnamige Aktion im täglichen Suchfenster ändert dagegen die Suchkriterien.

Der Kalender zeigt Belegungen und Ressourcenbeschränkungen. Provisorische und temporäre Buchungen haben einen gestrichelten Rand. Belegungen ohne sichtbare Details sind schraffiert, gegebenenfalls mit **Privat** gekennzeichnet. Schmale Blöcke zeigen nur den Text, der hineinpasst. Weitere Angaben finden Sie im Hinweis beim Zeigen auf den Block, soweit Sie diese sehen dürfen. Die Farbe allein bestimmt weder Status noch Verfügbarkeit.

Beschränkungen, die Ihre Buchung verhindern, erscheinen grau mit Verbotszeichen. Sperrzeiten, Feiertage oder Zeiten ausserhalb der Öffnungszeiten, von denen Sie durch **Trotzdem buchen durch** der jeweiligen Regel ausgenommen sind, erscheinen hell bernsteinfarben mit oberer Linie und Infosymbol. Das Band nennt den Feiertag, **Geschlossen** oder den Grund der Sperrzeit, soweit genügend Platz vorhanden ist. Bei einer erlaubten Überschreitung nennen die Buchungszeile, das Panel und die vollständige Buchungsseite den Grund mit **Du darfst trotzdem buchen.** Das hebt andere Buchungsregeln nicht auf. Die Administration pflegt diese Vorgaben unter [Zeiten]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Zeiten/_index.md" >}}); für Lektionsbuchungen gilt zusätzlich die unten beschriebene Jobmanager-Ausnahme.

Ein Klick auf eine vorhandene Buchung öffnet das Buchungspanel. Im Zeitstrahl liegt es über dem Kalender, ohne dessen Breite oder Massstab zu ändern. Eine davon verdeckte Buchung wird bei Bedarf in den sichtbaren Ausschnitt gescrollt. Escape oder ein Klick neben das Panel schliesst es. Welche Titel und Personendaten sichtbar sind und welche Aktionen angeboten werden, hängt von Ihren Rechten ab. Eine geöffnete oder gerade gebuchte Ressource behält ihren Platz bis zur Änderung der Suchkriterien. Prüfen Sie deshalb auch die aktualisierte Belegung, nicht nur die Gruppenzuordnung.

## Buchungen unter Übersichten ordnen und exportieren

Unter **Übersichten** grenzen Sie vorhandene Buchungen mit Filtern und **Buchungen durchsuchen** ein. Die Ergebnisanzahl bezieht sich auf die passende Auswahl über alle Seiten; bei vielen Suchtreffern ist sie zunächst eine Untergrenze. Welche Buchungen und Angaben Sie sehen, richtet sich weiterhin nach Ihren Leserechten.

### Textsuche und Suchzeitraum prüfen

**Buchungen durchsuchen** erlaubt bis zu **200 Zeichen**. Gross- und Kleinschreibung wird nicht unterschieden. Beispielsweise finden **Müller**, **Mueller** und **muller** dieselben Namen; Bindestriche und Apostrophe werden beim Textvergleich ignoriert. Mehrere durch Leerzeichen getrennte Suchbegriffe müssen alle passen, dürfen aber in unterschiedlichen durchsuchbaren Angaben vorkommen.

Ohne eigenen Filter auf **Beginn**, **Ende** oder **Zeitraum** durchsucht die Textsuche Buchungen ab Tagesbeginn vor drei Kalendermonaten in Ihrer Profilzeitzone sowie alle zukünftigen Buchungen. Massgebend ist der Buchungsbeginn. **seit …** bei der Ergebnisanzahl nennt das verwendete Datum. Mit **Auch ältere durchsuchen** beziehen Sie frühere Buchungen ein. Das ist auch bei einer leeren Trefferliste möglich. Vorhandene Filter und Ihre Leserechte gelten weiterhin.

Ein Filter auf **Beginn**, **Ende** oder **Zeitraum** bestimmt den Zeitraum anstelle dieser automatischen Grenze, auch innerhalb einer Filtergruppe. Ohne Textsuche gilt die automatische Dreimonatsgrenze nicht. Die Wahl **Auch ältere durchsuchen** bleibt bei weiteren Texteingaben erhalten, bis Sie das Suchfeld leeren. Sie steht wie die Textsuche im Seitenlink, wird aber nicht in einer Ansicht gespeichert.

Bei vielen Treffern erscheint beispielsweise **Mehr als 1'000 Buchungen** statt einer genauen Gesamtzahl. Mit **Genau zählen** ermitteln Sie die genaue Anzahl der aktuellen Auswahl; währenddessen steht **Zählt …**. Dies erweitert den Suchzeitraum nicht. Nach Änderungen am Suchtext, an den Filtern oder an der gewählten Ansicht wird die Anzahl wieder zunächst begrenzt ermittelt. Die Zählgrenze beschränkt weder das Weiterblättern noch den CSV-Export.

### Offene Cateringfreigaben finden

Wählen Sie im Filter **Bestellung genehmigt → ist → Wartet auf Freigabe**. Er findet Buchungen mit Bestellung und noch offener Kostenentscheidung für eine Gruppe oder eine gespeicherte persönliche Freigabe. Annullierte oder gesperrte Buchungen zählen nicht dazu. **ist nicht → Wartet auf Freigabe** umfasst auch Buchungen ohne Bestellung; verwenden Sie für eine ausschliessliche Bestellliste zusätzlich **Hat Bestellungen → ist → Ja**.

### Einen abgelehnten Filter korrigieren

Enthält eine Ansicht oder ein Seitenlink einen unbekannten oder entfernten Filter, wird die Suche abgelehnt statt ohne dieses Kriterium ausgeführt. Unter **Übersichten** und **Buchen** nennt die Fehlermeldung den betroffenen Filter. Sein Filterfeld ist mit **(nicht mehr verfügbar)** gekennzeichnet und lässt sich entfernen, aber nicht bearbeiten. Entfernen Sie es und ergänzen Sie bei Bedarf einen angebotenen Ersatz. Prüfen Sie danach die gesamte Auswahl: Ohne das entfernte Kriterium können mehr Buchungen beziehungsweise Ressourcen erscheinen. Soll die Korrektur dauerhaft gelten, speichern Sie Ihre eigene Ansicht oder erstellen Sie eine eigene Kopie der geteilten Ansicht.

### Durch die Ergebnisse blättern

Passen die Treffer nicht auf eine Seite, erscheint unten die **Seitennavigation** mit dem angezeigten Bereich, beispielsweise **51–100 von 312 Buchungen**. Am Computer wählen Sie eine Seitenzahl oder **Vorherige Seite / Nächste Seite**. **Zeilen pro Seite** bietet **25**, **50** und **100**; ohne andere Vorgabe werden 50 Zeilen angezeigt. Die Auswahl wird in diesem Browser pro Person für weitere Übersichten behalten, gehört aber nicht zur gespeicherten Ansicht. Eine Zeilenanzahl im geöffneten Seitenlink hat Vorrang.

Auf dem Telefon stehen die beiden Pfeile und **Seite … von …** zur Verfügung. Dort werden ohne andere Vorgabe im Seitenlink 50 Buchungen pro Seite angezeigt. Passt die Auswahl auf eine Seite, fehlt die Seitennavigation. Ist die Gesamtzahl nur als Untergrenze bekannt, steht auch hier **mehr als**, beispielsweise **Seite 3 von mehr als 20**. Am Computer bezeichnen die angezeigten Seitenzahlen dann keine abschliessende letzte Seite; mit **Nächste Seite** können Sie weitere Treffer laden.

Beim Blättern bleiben die bisherigen Zeilen stehen, bis die angeforderte Seite geladen ist; danach beginnt die Liste oben. Die Seite steht im Seitenlink. Nach dem Öffnen und Schliessen einer Buchung bleiben Sie auf derselben Seite. Ändern Sie Filter, Textsuche, Sortierung oder die gewählte Ansicht, beginnt die Liste auf Seite 1.

### Spalten wählen, ordnen und sortieren

Am Computer öffnet **Spalten** über der Tabelle die Spaltenauswahl. Ohne gespeicherte Spaltenvorgabe zeigt die Tabelle **Titel**, **Beginn**, **Ende**, **Ressource**, **Standort** und **Status**. Zusätzlich können Sie **Organisiert von**, **Angelegt von**, **Dauer**, **Buchungsnummer**, **Anzahl Personen**, **Ressource: Art**, **Bestuhlung** und **Abgleich** einblenden. Die Spaltentitel entsprechen den Bezeichnungen der Feldauswahl und der CSV-Kopfzeile. **Bestuhlung** zeigt die gewählte Bestuhlung; Personen erscheinen als **Vorname Nachname**.

- Aktivieren oder deaktivieren Sie die gewünschten Spalten. Die Tabelle übernimmt die Auswahl sofort.
- Ziehen Sie eine Spalte am Griff in der Auswahl oder ihren Kopf in der Tabelle an die gewünschte Stelle. **Titel** bleibt immer eingeblendet und an erster Stelle.
- Ziehen Sie die Grenze zwischen den Spaltenköpfen, um die Breite anzupassen. Ein Doppelklick passt sie an den Kopf und den längsten Eintrag der **aktuell geladenen Zeilen** an, nicht an alle Treffer.
- **Standard wiederherstellen** unten in der Spaltenauswahl setzt Auswahl, Reihenfolge und Breiten auf die sechs Standardspalten zurück. Die Schaltfläche bleibt beim Scrollen sichtbar und ist bei bereits geltendem Standard deaktiviert. Zum Zurückholen Ihrer gespeicherten Spalten verwenden Sie stattdessen **Verwerfen**.

Ein Klick auf einen Spaltenkopf sortiert aufsteigend, ein weiterer absteigend. Der Pfeil kennzeichnet die aktuelle Sortierung; sie gilt für alle Seiten. Buchungen ohne Wert in der sortierten Spalte stehen aufsteigend wie absteigend zuletzt, auch bei einer gespeicherten Sortierung. Ein Titel, den Sie nicht sehen dürfen, zählt dabei als leer. **Dauer** sortiert nach der tatsächlichen Dauer, Personen nach dem angezeigten Namen und Auswahlfelder wie **Status** oder **Bestuhlung** nach ihrer Bezeichnung. **Abgleich** lässt sich nicht sortieren. Auf dem Telefon bleibt die kompakte Buchungsliste; die Sortierung wählen Sie unter **Optionen**. Spaltenwahl und CSV-Export stehen dort nicht zur Verfügung.

Bei wenig Platz können Sie die Tabelle seitlich scrollen; **Titel** bleibt sichtbar. **Spalten** und **CSV exportieren** können nur als Symbole erscheinen.

Spaltenauswahl, Reihenfolge und Breiten gehören zur Ansicht. **Geändert: Spalten** weist auf ungespeicherte Anpassungen hin. Sichern Sie diese mit **Speichern** gemäss **Ansichten speichern und teilen**. Warten Sie auf **Gespeichert**, bevor Sie die Spalten weiter anpassen: Änderungen während des laufenden Speicherns können durch den gespeicherten Stand ersetzt werden. Bei einer geteilten Ansicht sehen andere deren gespeicherte Spalten, erhalten dadurch aber keine zusätzlichen Leserechte. Die Zeilenzahl und aktuelle Seite werden nicht mit der Ansicht gespeichert.

### Alle passenden Buchungen als CSV herunterladen

1. Prüfen Sie Filter, Textsuche und Suchzeitraum sowie Sortierung, eingeblendete Spalten und ihre Reihenfolge. Soll die Textsuche auch frühere Buchungen einbeziehen, wählen Sie vor dem Export **Auch ältere durchsuchen**. Diese aktuellen Einstellungen bestimmen den Export; sie müssen dafür nicht zuerst als Ansicht gespeichert werden.
2. Wählen Sie am Computer **CSV exportieren**. Die Datei enthält **alle passenden Buchungen im gewählten Suchzeitraum**, auch mehr als 1'000 und nicht nur die aktuelle Seite, mit den eingeblendeten Spalten in derselben Reihenfolge. **Genau zählen** ist dafür nicht erforderlich. Die erste Zeile enthält die Spaltenüberschriften. Während der Erstellung ist die Exportaktion gesperrt. **CSV exportiert** nennt danach die exportierte Buchungsanzahl und bei automatischem Suchzeitraum zusätzlich **seit …** mit dem tatsächlich verwendeten Datum.
3. Öffnen Sie die heruntergeladene Datei in Ihrer Tabellenkalkulation und prüfen Sie die Auswahl. Der Dateiname enthält den Namen der gewählten Ansicht und das Datum in Ihrer Zeitzone; ohne gewählte Ansicht beginnt er mit **Übersichten**. Falls das Programm nach dem Importformat fragt, wählen Sie **UTF-8** und das Listentrennzeichen Ihres ROOMS-Zahlenformats, bei **de-CH** üblicherweise das Semikolon.

Datum und Uhrzeit richten sich nach Ihrer Profilzeitzone und Ihrem Zahlenformat. Von Mitternacht bis Mitternacht reichende Buchungen erscheinen als Datum ohne Uhrzeit, sofern dies in Ihrer Zeitzone zutrifft. Die Spalte **Dauer** enthält im CSV Stunden und Minuten als `h:mm`, beispielsweise `1:45`, statt des lesbaren Texts der Tabelle. Leere Angaben bleiben leere Zellen. Auswahlfelder wie **Status** und **Bestuhlung** enthalten die Bezeichnung, nicht den technischen Schlüssel. In **Abgleich** steht **Angehalten** für die Tabellenanzeige **Abgleich angehalten**. Eingebaute Spaltentitel und Wörter wie **Ja/Nein** folgen der Oberflächensprache; übersetzbare Stammdaten und eigene Feldbezeichnungen verwenden die angeforderte Datensprache.

Der Export wahrt dieselben Leserechte wie die Liste. Er legt keine verborgenen Personen- oder Buchungsdetails offen. Auch eine exportierte Abgleichanzeige ist kein Live-Vergleich mit Outlook; beachten Sie **Kalender-Abgleich prüfen und anstossen**. Geben Sie die Datei nur an berechtigte Personen weiter: Die heruntergeladene Kopie bleibt ausserhalb der ROOMS-Zugriffskontrolle bestehen.

## Buchung erstellen

1. Wählen Sie im Kalender eine freie Stelle oder markieren Sie einen Zeitraum. Am Computer öffnet sich die Buchung direkt unter der Ressourcenzeile. In der **Liste** öffnet **Wählen** die vollständige Buchungsseite. Das gilt auch für die untereinander angeordnete Kalenderdarstellung in einem schmaleren Computerfenster. Auf dem Telefon öffnet sich ein Eingabebereich am unteren Bildschirmrand.
2. Prüfen Sie Ressource, Datum, Beginn und Ende in der angezeigten Zeitzone. Ein Klick verwendet die gesuchte Dauer. Innerhalb des markierten Suchfensters bleibt der Vorschlag darin und kann nahe dessen Ende früher beginnen als die angeklickte Stelle.
3. Geben Sie den **Titel** ein und prüfen oder ergänzen Sie **Personen**. In der Kalenderzeile öffnen Sie mit dem entsprechenden Recht über **Teilnehmende** die Einladungsliste direkt in der Zeile. **Mehr Angaben**, **Catering** und **Dazu buchen** führen mit Ihren Eingaben auf die vollständige Buchungsseite, bei Zusatzleistungen direkt zum betreffenden Bereich.
4. Ergänzen Sie bei Bedarf auf der vollständigen Seite die **Beschreibung**, **Personen** und **Bestuhlung**. Den Titel bearbeiten Sie direkt in der Überschrift. Bei einem Raum ohne Standardbestuhlung müssen Sie eine Bestuhlung auswählen, sofern Sie nicht ohne Bestuhlung buchen dürfen. Auf dem Telefon öffnet **Alle Angaben** die vollständige Seite. Verlangt der Raum weitere Angaben, führt **Weiter zu den Pflichtangaben** aus der Kalenderzeile direkt zur benötigten Eingabe.
5. Prüfen Sie Pflichtangaben, Kosten, Zusatzbuchungen und den angebotenen Status. Wählen Sie bei Bedarf über den Pfeil neben der Buchungsaktion **Buchen als** einen anderen erlaubten Status. Prüfen Sie auch die Versandzeile, beispielsweise **In Outlook, Bestätigung an dich**; ein Klick öffnet **Beim Buchen** mit den Optionen unter **Benachrichtigungen und Outlook**. Wählen Sie erst danach die Buchungsaktion, beispielsweise **Definitiv buchen** oder **Provisorisch buchen**. Erst diese Aktion erstellt die Buchung. **Wählen**, die Statusauswahl und das Öffnen weiterer Angaben allein reservieren keine Ressource.
6. Prüfen Sie die Erfolgsmeldung und öffnen Sie bei Bedarf mit **Öffnen** die gespeicherte Buchung. Die Meldung unterscheidet definitive, provisorische und temporäre Buchungen. Prüfen Sie Ressource, Zeitraum, Titel und Status auch in der Buchungsliste.

In der Kalenderzeile können Sie mit Enter buchen und mit Escape verwerfen. **Zurück** auf der vollständigen Seite führt zur vorherigen Zeile beziehungsweise Liste. Beim Zurückkehren zur Zeile bleiben der auf der Seite gewählte Raum, die Zeit und Ihre Eingaben erhalten, auch wenn nicht alle Angaben in der Zeile sichtbar sind.

Wählen Sie eine andere Ressource direkt im Kalender oder in der Liste, bleiben die allgemeinen Eingaben erhalten; Bestuhlung, weitere Angaben, Catering und Zusatzressourcen werden dabei zurückgesetzt. Verwenden Sie für einen Raumwechsel mit Prüfung der übernehmbaren Angaben **Wechseln** auf der vollständigen Seite wie unter **Raum im Buchungsentwurf wechseln** beschrieben.

### Mobiles Equipment ohne Raum buchen

Unter **Buchen → Liste** können Sie ein einzelnes mobiles Equipmentstück ohne Raum buchen. Wählen Sie im **Filter** unter **Art** **Equipment**, suchen Sie das gewünschte Stück und einen freien Zeitraum und öffnen Sie mit **Wählen** die Buchungsseite. Prüfen Sie die Angaben und schliessen Sie mit der angebotenen Buchungsaktion ab. Dafür benötigen Sie **Darf Reservationen für Ressourcetyp Equipment buchen** (ID 18) sowie die gültigen Buchungsrechte auf der Ressource.

Die Buchung belegt das ausgewählte Stück. Die Verfügbarkeitsprüfung berücksichtigt sowohl eigenständige Buchungen als auch Mitbuchungen desselben Stücks mit einem Raum. Zum Ändern oder Annullieren öffnen Sie die gespeicherte Buchung beispielsweise unter **Start → Kommende**. Die jeweils zulässigen Check-in-, Freigabe-, Terminierungs- und No-show-Aktionen richten sich nach den Einstellungen und Rechten der Buchung.

Eine eigenständige Auswahl nach Kategorie und Menge gehört nicht zu diesem Ablauf; wählen Sie das konkrete Stück. Fest im Raum installiertes Equipment gehört zur Raumbuchung und wird nicht separat gebucht. Persönliche Ressourcen entstehen aus einer Zuteilung und lassen sich hier weder neu buchen noch als gewöhnliche Buchung bearbeiten oder annullieren.

### Tag und Zeitfenster eingeben

Unter **Wann** beziehungsweise auf der vollständigen Seite unter **Zeit** wählen Sie **Tag** und **Zeitfenster**. Sie können Datum und Uhrzeit auswählen oder Kurzangaben tippen, beispielsweise `20.5`, `930`, `15-17` oder `15 2h`. Enter oder das Verlassen des Felds übernimmt verstandenen Text. Ungültiger Text bleibt mit einer Erklärung stehen und verhindert das Speichern. Korrigieren Sie ihn oder verwerfen Sie die Eingabe mit Escape.

Die Uhrzeitlisten bieten Vorschläge in 15-Minuten-Schritten. Eine Änderung von **Von** behält die Dauer bei, eine Änderung von **Bis** setzt ein neues Ende. Liegt **Bis** nicht nach **Von**, zeigt **+1 Tag** das Ende am nächsten Tag. Mit **Mehrere Tage** erhalten Beginn und Ende je ein Datum und eine Uhrzeit. Prüfen Sie diese besonders bei Buchungen über Mitternacht.

**Ganzer Tag** in der Buchungsmaske bucht die gewählten Tage vollständig, von 00:00 am ersten Tag bis 00:00 nach dem letzten Tag. Massgebend ist Ihre Profilzeitzone. Die Uhrzeitfelder und der Tagesstreifen werden ausgeblendet. Prüfen Sie die Tage und die Zeitzone vor dem Speichern, besonders bei abweichender Suchzeitzone. Ein erneuter Klick stellt die vorherigen Uhrzeiten wieder her. Anders als **Ganzer Tag** in der Suche bedeutet diese Auswahl eine ganztägige Buchung.

Schraffierte Uhrzeitvorschläge sind belegt und nicht auswählbar. Schraffierte Kalendertage können Sie auswählen, um eine andere Uhrzeit zu suchen. Vollständig gesperrte Tage sind nicht auswählbar. **vorbei** kennzeichnet vergangene Uhrzeiten, erteilt aber kein Recht zum Buchen in der Vergangenheit.

{{% alert title="Verfügbarkeitsanzeige ist keine Reservierung" color="warning" %}}
Die Anzeige berücksichtigt Vor- und Nachlaufzeiten, soweit sie für die Ressource gelten. Ohne geladene Verfügbarkeitsdaten fehlen Markierungen und Freizeithinweis. Eine fehlende Markierung beweist deshalb nicht, dass der Raum frei ist. Prüfen Sie die angezeigten Zeiten und die Rückmeldung beim Speichern. Andere Buchungen oder Regeln können den Abschluss weiterhin verhindern.
{{% /alert %}}

### Status beim Buchen wählen

Konfigurierte [Statusregeln]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Buchungsregeln/_index.md#status-und-aktionen-begrenzen" >}}) können das Angebot anhand der eingegebenen Werte einschränken oder die Buchung provisorisch setzen. Prüfen Sie die Buchungsaktion nach Änderungen eigener Felder erneut. Wenn die Status nicht geladen werden können, verwenden Sie **Neu laden**; ein früher sichtbarer Status garantiert keinen erfolgreichen Abschluss.

Die Buchungsaktion zeigt den gewählten Anfangsstatus: **Definitiv buchen**, **Provisorisch buchen**, **Unverbindlich buchen** oder bei einem eigenen Statusnamen **Buchen als «[Statusname]»**. Ohne eigene Wahl wird zuerst ein erlaubter definitiver, sonst ein provisorischer, sonst ein temporärer Status vorgeschlagen. Innerhalb derselben Art gilt der erste angebotene Status.

Sind mehrere Status erlaubt, öffnet der Pfeil neben der Aktion das Menü **Buchen als** – in der Kalenderzeile, auf der vollständigen Seite und auf dem Telefon. Fehlen in der Kalenderzeile Pflichtangaben, führt dort zunächst **Weiter zu den Pflichtangaben** auf die vollständige Seite. Das Menü enthält die für Ihre Person, Ressource und Buchungszeit erlaubten Anfangsstatus in der Workflow-Reihenfolge. Wählen Sie einen Eintrag und prüfen Sie die geänderte Buchungsaktion. Die Auswahl allein bucht noch nicht. Bei genau einem Status fehlt der Pfeil; ohne erlaubten Status ist Buchen gesperrt. Prüfen Sie dann Zeitraum und Ressource.

Die Erläuterung im Menü nennt die Wirkung des Status. Bei einem provisorischen Status kann sie die benachrichtigten Gruppen nennen; daraus folgt nicht, wer bestätigen darf. Bei einem temporären Status zeigt sie eine allfällige Frist für die Annullation ohne Bestätigung. **Läuft nicht ab.** bedeutet, dass keine solche Frist eingerichtet ist. Die Annullation erhält die Buchung und ihren Verlauf. Beachten Sie die [Grenzen der automatischen Verarbeitung temporärer Buchungen]({{< relref "3VROOMS/Einstellungen/BasisdatenfuerRessourcen/Status/_index.md#temporäre-buchungen" >}}). Prüfen Sie nach dem Buchen und nach einem Fristablauf den gespeicherten Status: Eine temporäre Reservierung ist keine definitive Bestätigung, und eine angezeigte Frist bestätigt keine Freigabe des Raums.

Statusnamen und zulässige Übergänge bestimmt Ihre Organisation. Bei gespeicherten Buchungen ergänzt ein Symbol den Statusnamen: eine Uhr für temporär, ein gestrichelter Kreis für provisorisch, ein Häkchen im Kreis für definitiv und ein Verbotszeichen für annulliert. Die Auswahl beim Erstellen ist kein allgemeiner Statuswechsel für bestehende Buchungen; dafür gelten die Bestätigungsaktionen weiter unten.

Bei einer Raumbuchung kann Ihre Standardkapazität als Personenanzahl vorgeschlagen werden. Passt sie zu keiner Bestuhlung eines Raums mit Standardbestuhlung, wird deren Mindestpersonenzahl vorgeschlagen. Fehlt Ihre Standardkapazität und müssen Sie eine Personenanzahl angeben, wird ebenfalls diese Mindestpersonenzahl vorgeschlagen. Je nach Konfiguration bleibt das Feld leer. Prüfen Sie die Anzahl vor dem Abschluss.

### Bestuhlung bei Raumbuchungen

Mit dem Recht **Darf Reservationen mit Bestuhlungen buchen** (ID 28) wählen Sie auf der vollständigen Seite im Bereich **Bestuhlung** eine der angebotenen Karten. Jede Karte zeigt den Namen und, soweit vorhanden, den Personenbereich. Ohne eigene Auswahl ist die automatisch vorgeschlagene Bestuhlung ausgewählt. **Passend zur Personenzahl gewählt.** kennzeichnet diesen Vorschlag. Das bedeutet nicht, dass ohne Bestuhlung gebucht wird.

Neben der Überschrift steht die für die aktuelle Buchung wirksame Umbauzeit vor Beginn beziehungsweise nach Ende, sobald die Zeiten vorliegen. Sie gilt für die ausgewählte Bestuhlung und wird nicht für jede ungewählte Karte separat angezeigt. Der Tagesstreifen und die Verfügbarkeitsprüfung berücksichtigen diese Vor- und Nachlaufzeiten. Ein Bestuhlungswechsel kann deshalb mit einer anderen Belegung kollidieren, obwohl Beginn und Ende der eigentlichen Buchung gleich bleiben. Wählen Sie eine andere Zeit oder Bestuhlung und prüfen Sie die Rückmeldung beim Speichern.

Bei einem Raum mit Standardbestuhlung und ohne eigene Auswahl weist cordivo der neuen Buchung automatisch eine Bestuhlung zu:

- Passt die angegebene Personenanzahl zur Standardbestuhlung, wird diese verwendet.
- Andernfalls wird die günstigste Bestuhlung gewählt, zu der die Personenanzahl passt. Bei gleichem Preis wird die kleinere Bestuhlung bevorzugt.
- Bei Räumen mit Vorlaufzeit kann eine andere passende Bestuhlung mit kürzerer Vorlaufzeit nötig sein. Beginnt die Vorlaufzeit der gewählten Bestuhlung spätestens in der aktuellen Minute, wird nach der günstigsten passenden Alternative gesucht, deren Vorlaufzeit frühestens in dieser Minute beginnt. Ohne passende Alternative bleibt die zuvor gewählte Bestuhlung bestehen. Die übrigen Buchungsregeln werden weiterhin geprüft.

Passt die Personenanzahl nicht zur Bestuhlung, verhindert die Prüfung beim Speichern den Abschluss. Korrigieren Sie die Anzahl oder wählen Sie mit dem erforderlichen Recht eine andere passende Bestuhlung. Ein Raum ohne Standardbestuhlung erhält keine automatische Bestuhlung. Wählen Sie dort eine Bestuhlung oder verwenden Sie das Recht zum Buchen ohne Bestuhlung.

Ohne eigene Zeitangabe wird bei nicht synchronisierten Ressourcen jeweils die längere Vor- beziehungsweise Nachlaufzeit aus Ressource und Bestuhlung verwendet. Die Zeiten werden nicht addiert. Bei einem Bestuhlungswechsel folgen die bisherigen Standardzeiten der neuen Bestuhlung. Abweichende eigene Zeiten bleiben erhalten. Bei synchronisierten Ressourcen verlängern diese Zeiten die Belegung nicht.

Beim Bearbeiten bleibt die gespeicherte Bestuhlung erhalten, solange Sie keine andere wählen. Eine geänderte Personenanzahl muss zu ihr passen und löst keine automatische Neuwahl aus. Ohne Bearbeitungs- oder Bestuhlungsrecht wird die Bestuhlung angezeigt, soweit Sie die vollständigen Buchungsdetails sehen dürfen. Eine inzwischen nicht mehr angebotene, gespeicherte Bestuhlung bleibt mit **Nicht mehr im Angebot** sichtbar und kann erhalten bleiben. Die Auswahl bietet keine Aktion zum Entfernen der Bestuhlung.

Eine kostenpflichtige Bestuhlung wird mit ihrem Namen und der zugewiesenen Mehrwertsteuer in den Buchungskosten berücksichtigt. Mit dem Kostenleserecht sehen Sie diese unter **Kosten**. Die Benachrichtigung an einen eingerichteten Bestuhlungsdienst wird separat von der allgemeinen Buchungs-Änderungsmail verarbeitet. Beachten Sie den Abschnitt **Benachrichtigungen und Outlook**.

### Teilnehmende hinzufügen oder entfernen

Beim Erstellen in der Kalenderzeile öffnet **Teilnehmende** das Eingabefeld direkt in der Zeile. Auf dem Telefon steht dasselbe Feld im Erstellbereich. Bei wenig Platz fasst **+N** weitere ausgewählte Personen zusammen; beim Fokussieren des Felds sehen Sie alle Einträge. Auf der vollständigen Buchungsseite verwenden Sie den Bereich **Personen**. Aus dem Panel einer vorhandenen Buchung führt **Teilnehmende** dorthin, am Computer ebenso wie auf dem Telefon. Das Detailpanel fasst die sichtbare Liste zusammen. Auf der vollständigen Seite stehen die einzelnen Namen beziehungsweise E-Mail-Adressen.

1. In der Kalenderzeile beziehungsweise im Erstellbereich geben Sie mindestens zwei Zeichen eines Namens oder einer E-Mail-Adresse ein. Es erscheinen höchstens fünf Vorschläge aktiver Personen. Auf der vollständigen Buchungsseite wählen Sie unter **Personen → Teilnehmende** **Personen hinzufügen** und suchen im Dialog. Prüfen Sie bei gleichen Namen Abteilung, Firma oder E-Mail-Adresse, soweit vorhanden.
2. Wählen Sie die gewünschten Personen. Auf der vollständigen Seite bleibt die Auswahl über mehrere Suchanfragen erhalten: Kontrollieren Sie sie mit **Prüfen** und übernehmen Sie sie mit **… hinzufügen**. Für externe Personen geben Sie die vollständige E-Mail-Adresse ein und wählen den angebotenen Gast beziehungsweise die externe Person. Ein Suchtext allein fügt niemanden hinzu.
3. Entfernen Sie einen bearbeitbaren Eintrag in der Kalenderzeile über das Kreuz, auf der vollständigen Seite über **… → Entfernen**. Einträge, die in der klassischen ROOMS-Oberfläche nur mit Namen und ohne Person oder E-Mail-Adresse gespeichert wurden, bleiben hier gesperrt. Bearbeiten Sie diese in der klassischen Oberfläche.
4. Prüfen Sie **Personen**, **davon extern** und die Bestuhlung. Wählen Sie erst danach die angebotene Buchungsaktion beziehungsweise **Speichern**. Hinzufügen und Entfernen ändern zunächst nur den Entwurf. Die Einladungen werden nach erfolgreichem Speichern gemäss **Benachrichtigungen und Outlook** verarbeitet.

Fügen Sie die organisierende Person nicht zusätzlich als Teilnehmende hinzu. Die organisierende Person und das Postfach eines synchronisierten Raums werden von ROOMS verwaltet. Dieselbe Person oder externe Adresse darf nicht doppelt eingeladen werden. Auch eine externe Adresse, die bereits einer ausgewählten Person gehört, wird beim Speichern abgewiesen. Korrigieren Sie ungültige Adressen oder inzwischen inaktive beziehungsweise nicht mehr vorhandene neu gewählte Personen anhand der Feldmeldung.

In der Kalenderzeile und im Erstellbereich auf dem Telefon verändert das Hinzufügen oder Entfernen von Teilnehmenden die Gesamtanzahl **Personen** nicht. Auf der vollständigen Seite kann dies Ihre persönliche Einstellung **Anzahl Personen anhand von Teilnehmer berechnen** übernehmen: Gezählt werden die Liste und die organisierende Person. Beim ersten Hinzufügen wird eine leere Anzahl auf zwei gesetzt. Weitere Anpassungen erfolgen, wenn die bisherige Anzahl um genau eins von der neuen Listengrösse einschliesslich organisierender Person abweicht. Eine Mehrfachauswahl wird dafür als aufeinanderfolgende einzelne Hinzufügungen beziehungsweise Entfernungen ausgewertet. Eine anders gesetzte Anzahl bleibt bestehen. Ohne diese Einstellung bleibt die Anzahl unverändert. **davon extern** wird durch die Liste nicht automatisch angepasst. Prüfen Sie beide Zahlen selbst.

**Die Teilnehmeranzahl ist für die gewählte Bestuhlung zu gross.** ist ein Hinweis zur Liste einschliesslich organisierender Person und verhindert für sich allein das Speichern nicht. Die separat eingegebene Gesamtanzahl **Personen** muss trotzdem zur Bestuhlung passen. Eine entsprechende Prüfmeldung beim Speichern erfordert eine Korrektur der Anzahl oder Bestuhlung.

### Lange Listen im Buchungsformular

**Teilnehmende**, gespeicherte **Anhänge** und die Positionen unter **Catering und Services** zeigen zunächst bis zu drei passende Einträge. Bei längeren Listen suchen Sie im jeweiligen Bereich oder öffnen **Alle … anzeigen**. Der Rückweg nennt die Buchung und behält Ihre Eingaben bei. Suchen und Blättern entfernen keine Personen, Dateien oder Bestellpositionen. Änderungen speichern Sie weiterhin mit der Buchungsaktion beziehungsweise **Speichern**, nicht mit dem Öffnen oder Schliessen der Liste. **Erinnerungen** bleiben zusammen sichtbar und haben keine solche vollständige Listenansicht.

### Kombinierte und verknüpfte Räume

Buchen Sie einen kombinierten Raum, werden seine verknüpften Teilräume als Unterbuchungen mitgebucht. Bei der Buchung eines Teilraums werden auch die zugehörigen übergeordneten Raumkombinationen belegt. Ein anderer Teilraum kann weiterhin separat buchbar sein. Die Verknüpfungen werden eine Ebene nach unten und oben berücksichtigt, nicht beliebig tief.

Für neu hinzukommende Unterbuchungen benötigen Sie Buchungsrechte auf den betroffenen Ressourcen. Auch deren Buchungsregeln werden geprüft. Eine Ablehnung nennt den betroffenen Raum. Das kann auch beim Speichern einer älteren Buchung geschehen, wenn fehlende Unterbuchungen ergänzt werden.

Öffnen Sie eine Unterbuchung in der Liste oder im Kalender, zeigt PlaceMe die Hauptbuchung, sofern Sie diese sehen dürfen. Im Kalender gilt das auch dann, wenn die Zeile der Hauptbuchung ausgefiltert oder noch nicht geladen ist. Prüfen Sie deshalb deren Ressource und Buchungsnummer. Ohne Zugriff auf die Hauptbuchung bleibt die Unterbuchung schreibgeschützt sichtbar und bietet keine eigenen Aktionen. Das gilt auch für kombinierte Buchungen, die in der klassischen ROOMS-Oberfläche erstellt wurden. Unterbuchungen können Sie hier nicht unabhängig bearbeiten oder verschieben.

{{% alert title="Änderungen betreffen die Raumkombination" color="warning" %}}
Zeit, Titel, private Kennzeichnung und die allgemeinen beziehungsweise vertraulichen Bemerkungen werden von der Hauptbuchung auf ihre Unterbuchungen übertragen. Freigeben und Terminieren beenden auch die Unterbuchungen. Annullieren und No-show annullieren sie mit. Einchecken der Hauptbuchung kennzeichnet auch ihre Unterbuchungen als eingecheckt. Eine gesperrte Unterbuchung verhindert diesen Check-in. Prüfen Sie vor einer Aktion, ob sie für die ganze Kombination gelten soll.
{{% /alert %}}

### Pflichtangaben, Kosten und Kostenträger

Verlangt der Raum weitere Informationen, führt **Weiter zu den Pflichtangaben** aus der Kalenderzeile auf die vollständige Seite. Im Erstellbereich auf dem Telefon erscheinen **Pflichtangaben**. Auf der vollständigen Seite stehen unter **Weitere Angaben** die Klassifikationen und Fragen des Raums. Eine Klassifikation kann zusätzliche Fragen oder mitzubuchende Ressourcen auslösen. Ergänzen Sie **(Pflicht)** beziehungsweise die für den gewählten Status geltenden **(Pflicht ab …)** vor dem Abschluss. Fehlende Angaben werden auch beim Bearbeiten geprüft. Bereits beantwortete Fragen können nach ihrer Änderungsfrist schreibgeschützt sein; beachten Sie **Nicht mehr änderbar seit …**.

Mit **Darf Kosten sehen** (ID 154) zeigt das Panel eine Kostenzusammenfassung, die vollständige Seite unter **Kosten** die Positionen und das **Total**. Bei gespeicherten Buchungen benötigen Sie auch Zugriff auf die vollständigen Details. Die Beträge werden anhand der [Preisregeln]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Preise/_index.md" >}}) berechnet, nicht manuell eingegeben. **Kostenlos** steht für einen berechneten Nullbetrag; **–** ist kein Nachweis einer kostenlosen Buchung. Eine Kostenvorschau bestätigt weder Verfügbarkeit noch erfolgreiche Buchung. Bei **Nach Verbrauch** ist die Summe vor Erfassung des Verbrauchs vorläufig; sie kann zunächst eine Einheit enthalten.

Die gespeicherte Buchung hält Preise, Rabatte und Annullierungsbedingungen fest. Eine spätere Änderung der Preisregeln allein berechnet sie nicht neu. Änderungen an Ressource, Zeitraum, organisierender Person, Personenanzahl, Bestuhlung oder einem von aktiven Preisregeln verwendeten eigenen Buchungsfeld können die betroffenen Positionen neu berechnen. Eine reine Titel- oder Bemerkungsänderung allein erhält den vereinbarten Preis. Bei zusätzlicher Bestellmenge behält die bisherige Menge ihre Vereinbarung; die zusätzliche Menge wird separat bepreist.

Prüfen Sie unter **Kosten** auch **Falls du annullierst** sowie bei Änderungen **Bisher** und **Neu**. Ein prozentualer Annullierungsbetrag bezieht sich auf den vereinbarten Preis nach Rabatt. Unter **Catering und Services** stehen die Zeilen vor Rabatt; den Abzug und das Total zeigt **Kosten**. Eine Lieferpauschale zählt je Buchung und Dienstleister einmal. Ein fehlender Positionspreis wird an der betroffenen Zeile genannt; behandeln Sie eine noch laufende Berechnung nicht als kostenlose Bestellung.

Ändert sich das Preisangebot vor dem Speichern, verlangt cordivo mit Kostenleserecht eine erneute Bestätigung. Prüfen Sie Positionen, Total und Annullierungsbedingungen, auch wenn das Total gleich bleibt. Ohne Bestätigung wird die Aktion nicht abgeschlossen. Bei erneuter Änderung kann eine weitere Bestätigung nötig werden. Fehlt ein erforderlicher Preis, bleibt der Abschluss gesperrt; wenden Sie sich mit der betroffenen Ressource, Zeit und Organisation an die Preisadministration.

Mit **Darf Kostenträger anpassen** (ID 82) wählen Sie unter **Kosten → Kostenträger** einen angebotenen Kostenträger. Suchen Sie nach Nummer, Beschreibung oder Geschäftsbereich. **Kostenträger aufteilen** ergänzt weitere Zeilen. Bei mehreren verrechenbaren Anteilen muss deren Summe **100 %** ergeben. **Nicht verrechenbar** kennzeichnet entsprechend eingerichtete Kostenträger. Ohne Kostenleserecht können Sie mit dem Anpassungsrecht die Zuordnung ändern, ohne Beträge zu sehen. Bei vorhandenen Buchungen gelten zusätzlich die Bearbeitungsrechte.

### Catering und Services bestellen

Sie benötigen die Rechte zum Erstellen beziehungsweise Bearbeiten der Buchung. Was Sie bestellen dürfen, bestimmen die [Verfügbarkeitsregeln]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/CateringServices/_index.md#verfügbarkeit-mit-regeln-festlegen" >}}) für Angebot, Ort, Personengruppen, Lieferzeit und Bestellfrist. Ohne passende Regel ist keine Onlinebestellung möglich. Für gespeicherte Bestellungen gelten zusätzlich die angezeigten Änderungssperren und die Sichtbarkeit der vollständigen Buchungsdetails.

1. Öffnen Sie beim Erstellen **Catering** aus der Kalenderzeile beziehungsweise auf dem Telefon aus dem Erstellbereich. Sie gelangen zum Bereich **Catering und Services** auf der vollständigen Seite. Ist noch nichts ausgewählt und sind Angebote verfügbar, öffnet sich die Angebotsauswahl direkt. Bei einer vorhandenen Buchung wählen Sie zuerst **Bearbeiten** und dort **Catering und Services**. Der Cateringbereich im Detailpanel zeigt den Bestellstand, kein Bestellformular.
2. Falls die Auswahl nicht geöffnet ist, wählen Sie **Angebote ansehen** (Pluszeichen). Wählen Sie Dienstleister und Kategorie oder suchen Sie nach einem Angebot. Fotos und Details helfen bei der Auswahl; angebotene Dokumente öffnen Sie beim Artikel. Wählen Sie **Hinzufügen**, bei einem Paket **Auswählen**, und passen Sie Menge und Paketbestandteile an. Weggelassene Teile ändern Inhalt und Preis.
3. Prüfen Sie Lieferzeit und Ort. Mit **Ändern** bearbeiten Sie diese Angaben, mit **Fertig** schliessen Sie die Felder. Bestehende abweichende Liefer- oder Abholangaben bleiben je Zeile sichtbar. Leeren Sie **Ort**, gilt wieder der Standardlieferort des Raums.
4. Prüfen Sie die ganze Bestellung, Preise, Fristen und Mengen-/Wertbedingungen. Am Computer steht die Bestellung neben den Angeboten; am Telefon öffnen Sie **Bestellung ansehen**. Erlaubte Mengen können getrennte Bereiche sein, etwa **5 bis 10 oder 20 bis 60 Stück**. Ergänzen oder korrigieren Sie die angezeigten fehlenden Voraussetzungen.
5. Wählen Sie **Übernehmen** beziehungsweise **… Positionen übernehmen**. Damit übernehmen Sie die Auswahl erst in den Buchungsentwurf. Prüfen Sie dort den Hinweis zur Kostenfreigabe und wählen Sie erst danach die Buchungsaktion beziehungsweise **Speichern**. Die Auswahl allein bestellt noch nichts. Beim Schliessen mit offenen Änderungen verwirft **Verwerfen** die Auswahl; **Weiter bestellen** kehrt zurück.

**Bestellbar bis …** nennt die Frist der Bestellung. Nach Ablauf können Hinzufügen oder Erhöhen gesperrt sein, während Reduzieren oder Entfernen vor der Lieferung weiterhin möglich ist. Massgeblich sind die angebotenen Aktionen. Das Recht **Ohne Bestellfrist** (96) der handelnden Person kann Frist und Lieferzeitfenster ausser Betracht lassen, ersetzt aber keine passende Regel für Ort und Person und erlaubt keine Bestellung **Nur auf Anfrage**. Zeitlich nicht mehr online bestellbare Angebote können mit dem Anfragehinweis des Dienstleisters sichtbar bleiben; klären Sie diese direkt mit ihm.

**Gehört zu …** kennzeichnet zwingend mitbestellte Leistungen; diese lassen sich nicht frei ändern oder entfernen. **In Rooms angepasst** kennzeichnet hier schreibgeschützte, in der klassischen Oberfläche individuell angepasste Positionen.

Bei einer Zeit- oder Raumänderung nennt die Vorschau Bestellungen und Paketbestandteile, die am neuen Ziel oder Zeitpunkt nicht geliefert werden. Prüfen Sie diese Folgen vor dem Speichern und danach den gespeicherten Inhalt. Eine abgelaufene Bestellfrist allein entfernt eine bestehende Position beim Verschieben nicht. Nach einer geänderten Personenanzahl bleiben bestehende Bestellmengen erhalten: **Die Mengen der Bestellung bleiben, wie sie sind.** Prüfen und korrigieren Sie diese selbst. Nicht jede Zeile übernimmt eine geänderte Lieferzeit oder einen neuen Ort; gesperrte und zwingende Leistungen behalten ihre jeweiligen Vorgaben.

#### Gespeicherte Bestellung lesen

Öffnen Sie die gespeicherte Buchung. Im Detailpanel zeigt **Catering** die Positionen nach Dienstleister mit Mengen, gewählten Paketbestandteilen und Lieferangaben. Bei mehr als fünf Positionen blendet **Alle … Positionen anzeigen** die übrigen ein; **Weniger Positionen anzeigen** verkürzt die Liste wieder. Ein Paket zählt dabei mit seinen Bestandteilen als eine Position. Bei einer abgelehnten Bestellung steht stattdessen der Ablehnungshinweis mit den angebotenen Folgeaktionen.

Mit **Darf Kosten sehen** (154) sehen Sie Positionsbeträge, zusätzliche Pauschalen oder Rabatte und **Summe**. Ohne dieses Recht bleiben die Positionen ohne Beträge lesbar. **Nach Verbrauch** kennzeichnet eine offene Menge; ein daneben angezeigter Betrag ist der bereits in der Summe berücksichtigte Betrag, keine Bestätigung des abschliessenden Verbrauchs. Solange Verbrauch offen ist, ergänzt die Summe **und Verbrauch**.

#### Genehmigung anfragen und Bestellstatus prüfen

Die [Kostenfreigaberegeln]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/CateringServices/_index.md#kostenfreigabe-einrichten" >}}) bestimmen anhand von Ort und Betrag die zuständige Gruppe. Es zählt die Bestellsumme einschliesslich Lieferpauschalen und Rabatten, getrennt pro Währung. Ab dem Betrag der passenden Regel ist eine Freigabe nötig; passt keine aktive Regel, entfällt die regelbasierte Freigabe. Sie wählen keine genehmigende Person.

Vor dem Abschluss nennt der Hinweis die zuständige Gruppe. Bei Serien können je Termin unterschiedliche Gruppen zuständig sein. Sind Sie selbst aktives Mitglied der zuständigen Gruppe, geben Sie Ihre Bestellung mit dem Bestellen frei; es wird keine zusätzliche Anfrage verschickt. Massgebend ist die Person, die tatsächlich speichert, nicht die Person, für die sie bucht. Ist die Gruppe leer, lässt sich eine neu freigabepflichtige Bestellung nicht aufgeben. Lassen Sie die Administration die Mitgliedschaft klären; den Raum können Sie ohne Catering buchen.

Die gespeicherte Buchung unterscheidet:

- **Wartet auf [Gruppe]:** Die Bestellung wartet auf die zuständige Gruppe. Die gespeicherte Raumbuchung ist damit keine Cateringfreigabe.
- **Freigegeben:** Die Bestellung ist genehmigt. Die Bestätigung des Buchungsstatus bleibt davon getrennt.
- **Abgelehnt:** Die ausstehende Bestellung ist abgelehnt; der Buchungsstatus bleibt bestehen. Die Buchung zeigt die Begründung und, soweit ermittelbar, wer wann abgelehnt hat. Mit dem erforderlichen Bearbeitungszugang führt **Neu bestellen** zu **Catering und Services**. Wählen und speichern Sie die neue Bestellung; die Aktion stellt entfernte Positionen nicht wieder her.

Bereits zugesagte Mengen bleiben bestellt, wenn eine spätere Änderung abgelehnt wird; die verbleibende Bestellung kann deshalb weiterhin als freigegeben erscheinen. Lesen Sie den tatsächlichen Inhalt und die Entscheidungsrückmeldung, statt eine Ablehnung mit einer vollständigen Absage gleichzusetzen.

Für Catering ohne Raumbedarf verwenden Sie [**Etwas bestellen**]({{< relref "3VROOMS-Module/PlaceMe/Bestellen/_index.md" >}}). Dort entsteht eine eigenständige Bestellung mit eigenen Änderungs- und Annullierungsaktionen, keine Buchung.

Änderungen an Positionen, ein höheres Total oder ein bestellungswirksamer Raum- oder Zeitwechsel können eine neue Freigabe auslösen. Es zählt die neue Summe; dadurch kann eine andere Gruppe zuständig werden oder die Freigabepflicht entfallen. Auch der Wegfall eines Rabatts kann das Total erhöhen. Eine reine Kostenreduktion bei unveränderter zuständiger Gruppe erhält eine bestehende Freigabe. Prüfen Sie den Grund und die Gruppe in der Vorschau und danach den gespeicherten Bestellstand. Eine geänderte Personenanzahl allein passt die Bestellmengen nicht an.

Ändern Sie als Mitglied der zuständigen Gruppe gezielt eine wartende Bestellung, kann das Speichern sie zugleich freigeben. Beachten Sie **Mit dem Speichern gibst du die Bestellung frei.** Ein blosses Verschieben einer wartenden Buchung ist keine Freigabe. In der klassischen Oberfläche erscheint der Hinweis nach **Menge aktualisieren**; bei Änderungen der ganzen Serie fehlt dieser Hinweis. Prüfen Sie deshalb auch dort nach dem Speichern den Status.

#### Dienstleister über den Bestellstand informieren

Bei eingerichteten Dienstleisterbenachrichtigungen berücksichtigen cordivo und die klassische ROOMS-Oberfläche je **Dienstleister und Buchung** den Buchungs- und Genehmigungsstatus, die Lieferanteneinstellung und bereits zum Versand verarbeitete Bestellnachrichten:

- Liegt für den Dienstleister noch keine entsprechend verarbeitete Bestellung vor, wird eine neue Bestellung angekündigt.
- Liegt sie bereits vor, werden relevante Änderungen oder eine erneute Genehmigung als Bestelländerung angekündigt.
- Bleibt für den Dienstleister keine zu meldende Bestellung übrig, wird eine Absage veranlasst, sofern dort eine Bestellung als verarbeitet gilt. Das betrifft auch entfernte letzte Positionen oder eine Annullierung. Eine noch ausstehende neue Bestellmail wird stattdessen entfernt. Ob der Wechsel von definitiv zu provisorisch eine Absage oder eine Änderung auslöst, hängt von **Dienstleister bei provisorischen Buchungen informieren** ab.

Die Administration legt unter [**Einstellungen → System → Allgemein → Catering & Bestellungen**]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Buchungsregeln/_index.md#allgemeine-vorgaben-für-beenden-und-bestellungen" >}}) fest, ob Lieferanten bereits über provisorische Bestellungen informiert werden. Mit dieser Einstellung können auch Bestellungen bei noch ausstehender Genehmigung gemeldet werden; ein Wechsel zurück zu provisorisch wird dann als Änderung statt als Absage behandelt. Die Einstellung ist keine Zusage einer Mail für jede einzelne Änderung.

Ausstehende Nachrichten werden auf den aktuellen Bestellstand abgestimmt. Wird die Bestellung erneut genehmigt, bevor ihre Absage verarbeitet ist, wird die ausstehende Absage durch die passende Bestellnachricht ersetzt. **Mail an** und **Erinnerung** beim [Dienstleister]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/CateringServices/_index.md#lieferteam-und-benachrichtigungen-einrichten" >}}) sowie eine passende Vorlage bestimmen Empfänger und Versandvorlauf. Die Änderungshistorie in der Dienstleistermail enthält die Änderungen seiner Bestellung, keine vertraulichen Buchungsbemerkungen. Weitere Inhalte hängen von der eingerichteten Mailvorlage ab. Eine Dienstleistermail ist kein Lieferauftrag: Die [Arbeit des Serviceteams]({{< relref "3VROOMS-Module/PlaceMe/Aufgaben/Auftraege/_index.md#cateringlieferungen-vorbereiten-und-übergeben" >}}) entsteht bei definitiver Buchung und freigegebenen Kosten separat.

{{% alert title="Verarbeitete Nachricht ist kein Zustellnachweis" color="warning" %}}
Auch eine endgültig fehlgeschlagene Zustellung kann als verarbeitet gelten. Stimmen Sie kurzfristige Absagen sowie fehlende oder unerwartete Nachrichten direkt mit dem Dienstleister ab. Prüfen Sie dabei die tatsächlich noch zu liefernden Positionen, nicht nur den Genehmigungsstatus. Das Nachführen einer ausstehenden Nachricht garantiert keine erfolgreiche Zustellung.
{{% /alert %}}

{{% alert title="Absage und installationsspezifische Regeln beachten" color="warning" %}}
Annullieren und No-show annullieren auch die Bestellung; es können Gebühren entstehen. Prüfen Sie die Folgen im Dialog. Dienstleistermails hängen von Status, Genehmigung, Vorlagen und bereits ausstehenden Nachrichten ab. Eine gespeicherte Absage ist kein Nachweis einer bereits zugestellten Mail. Verwendet Ihre Installation eine eigene Genehmigungsregel, kann cordivo den Abschluss weiterhin mit einem Hinweis auf ROOMS ablehnen. Verwenden Sie in diesem Fall die klassische Oberfläche.
{{% /alert %}}

### Cateringbestellung freigeben oder ablehnen

Entscheiden dürfen aktive Mitglieder der zuständigen Gruppe sowie deren direkte Stellvertretungen. Wer nur als Stellvertretung handelt, darf nicht selbst an der Bestellung beteiligt sein: als erstellende, organisierende oder verantwortliche Person oder als letzte bearbeitende Person der Bestellung. Eine eigene Mitgliedschaft in der zuständigen Gruppe erlaubt dagegen auch die Freigabe einer eigenen Bestellung. Für gespeicherte persönliche Freigaben entscheidet die eingetragene aktive Person oder ihre direkte Stellvertretung. Die genannten Beteiligungsgrenzen gelten dabei für beide.

Die Kostenentscheidung erfolgt in cordivo, auch für Bestellungen aus der klassischen ROOMS-Oberfläche. Ein Recht zum Bestätigen oder Bearbeiten der Raumbuchung ist dafür nicht erforderlich; die Aufgabe erlaubt keine allgemeine Buchungsbearbeitung. Die Bestellung muss noch ausstehen, Positionen enthalten und die Buchung darf weder gesperrt noch annulliert sein. Die Entscheidung gilt für die ganze ausstehende Änderung, nicht für einzelne frei wählbare Positionen. Wer zuerst entscheidet, entscheidet für alle. Ein bereits geöffnetes Aufgabenpanel zeigt danach die getroffene Entscheidung und die entscheidende Person statt der Entscheidungsknöpfe.

Unter **Aufgaben → Bestellungen** finden Sie Ihre ausstehenden Bestellgenehmigungen. **Zu bestätigen** erscheint zusätzlich mit dem Buchungsbestätigungsrecht, **Aufträge** mit dem entsprechenden Teamzugang. Die Zahl bei **Aufgaben** fasst die verfügbaren Aufgabenarten zusammen. Auf **Start → Heute → Zu erledigen** erscheinen bis zu drei Buchungsbestätigungen und **Catering freigeben** gemischt nach Dringlichkeit: zuerst die früheste Frist, sonst der früheste Beginn. **Ansehen** öffnet die betreffende Bestellung unter **Aufgaben → Bestellungen**.

Die Liste enthält auch [Bestellungen ohne Raumbuchung]({{< relref "3VROOMS-Module/PlaceMe/Bestellen/_index.md#kostenfreigabe-und-lieferung" >}}). Deren Panel nennt Lieferort und Lieferzeit statt Raum und Buchungszeitraum. Prüfen Sie in beiden Fällen die Hinweise zu bereits definitiv zugesagten und zusätzlich angefragten Mengen. Während einer zulässigen Entscheidung sehen Sie die dafür nötigen Kosten auch ohne das allgemeine Recht **Darf Kosten sehen**; daraus entsteht kein dauerhaftes Kostenleserecht.

1. Öffnen Sie bei der Bestellung **Ansehen**. Prüfen Sie Buchung, Raum, Zeitraum, bestellende Person und die Positionen. Das Panel zeigt **Summe nach dem Freigeben** sowie vorhandene **Kostenträger**. **Nach Verbrauch** kennzeichnet noch nicht abschliessend bezifferte Positionen.
2. Prüfen Sie durchgestrichene Positionen, deren Lieferzeit und **Summe nach dem Freigeben**. Nicht zugesagte Positionen mit vergangener Lieferzeit fallen beim Freigeben weg; die Bestellfrist allein ist dafür nicht massgeblich. Bei einer erhöhten, bereits zugesagten Position entfällt nach vergangener Lieferzeit nur die zusätzliche Menge. Prüfen Sie auch die angezeigten verbleibenden Mengen. Bliebe nach dem Freigeben nichts übrig, wird die Freigabe nicht angeboten; lesen Sie den Hinweis und entscheiden Sie mit **Ablehnen**.
3. Wählen Sie **Freigeben** beziehungsweise **Ohne [Produkt] freigeben** oder **Ohne … Positionen freigeben**. Dies entfernt zu späte Positionen und genehmigt die übrigen in einem Schritt, ohne zusätzliche Rückfrage und ohne Kommentarfeld. Für eine Ablehnung wählen Sie **Ablehnen**, erfassen unter **Warum lehnst du ab?** eine Begründung und bestätigen **Bestellung ablehnen**. Ohne Begründung ist die Ablehnung gesperrt. Prüfen Sie den angezeigten Hinweis auf bereits zugesagte Mengen: Diese bleiben mit ihrem Preis bestellt, auch wenn die spätere Änderung abgelehnt wird. Die Raumbuchung bleibt bestehen.
4. Prüfen Sie die Rückmeldung und die verbleibende Bestellung. Ist inzwischen eine weitere Lieferzeit vergangen, nennt die Meldung die entfallenen Positionen. Bleibt keine freizugebende Position, entsteht keine neue freigegebene Bestellung. Wurde die Bestellung zwischenzeitlich geändert, prüfen Sie den neu geladenen Stand und die genannte ändernde Person und entscheiden erneut. Ist bereits entschieden oder die Aufgabe neu zugewiesen, wird Ihre alte Entscheidung nicht zusätzlich ausgeführt.

Bei einer Buchung mit Zahlung kann cordivo die Entscheidung ablehnen, wenn dabei Positionen wegfallen: etwa beim Ablehnen oder beim Freigeben nach vergangener Lieferzeit. Voraussetzung ist dann die unten beschriebene [Einrichtung für Rechnungs- oder Kostenstellenzahlungen](#buchungen-mit-rechnung-oder-kostenstellenzahlung). Ohne passende Einrichtung kann eine Freigabe ohne entfallende Positionen weiterhin gespeichert werden; die Zahlung bleibt dabei unverändert. Wird Ihre Entscheidung abgewiesen, lassen Sie die Administration den Zahlungs- und Bestellweg klären. Die klassische Oberfläche bietet keine alternative Kostenentscheidung.

Über **Alle Angaben** im Aufgabenpanel gelangen Sie zum Bereich **Catering und Services** auf der vollständigen Buchungsseite; dort können Sie ebenfalls entscheiden. Speichern Sie vorhandene eigene Änderungen zuerst, wenn **Speichere zuerst deine Änderungen.** erscheint. Eine blosse Genehmigungsaufgabe gibt keinen Zugriff auf vertrauliche oder sonst nicht benötigte Buchungsangaben.

Bei eingerichteten Benachrichtigungen erhalten die aktiven Mitglieder der zuständigen Gruppe die Anfrage per Mail mit Link zur Aufgabe in cordivo; Stellvertretungen werden nicht zusätzlich angeschrieben. Die aktuelle Mitgliedschaft bestimmt den Zugang zu offenen Aufgaben: Neue Mitglieder können sie übernehmen, ausgetretene Mitglieder verlieren diesen Zugang. Eine Regeländerung allein weist eine bestehende offene Anfrage nicht einer anderen Gruppe zu. Die Entscheidung wird gemäss den eingerichteten Empfängerregeln gemeldet. Fehlende Vorlagen oder Mailadressen können eine Nachricht verhindern. Prüfen Sie die Entscheidung in cordivo; Speichern und Freigeben sind kein Zustellnachweis und keine Liefergarantie.

### Zusatzressourcen dazu buchen

Unter **Dazu buchen** wählen Sie Equipment und andere angebotene Zusatzressourcen. **Nach Typ** benötigt **Darf Reservationen mit Ressourcen buchen (aggregiert)** (ID 86), **Einzeln** benötigt **Darf Reservationen mit Ressourcen buchen (einzeln)** (ID 25). Zusätzlich gelten die Buchungsrechte für Ressourcentyp und Ressource sowie bei einer vorhandenen Buchung das Bearbeitungsrecht.

- **Nach Typ:** Prüfen Sie die gewünschte Menge und die freie Anzahl. Fixe Ausstattung ist in der Menge enthalten.
- **Einzeln:** Wählen Sie die konkrete verfügbare Ressource und prüfen Sie Standort und Belegung.
- **Fest im Raum** kennzeichnet fixe Ausstattung. **Wegen …** kennzeichnet eine über eine Klassifikation mitgebuchte Ressource. Solche geschützten Einträge lassen sich nicht wie frei gewählte Zusatzressourcen entfernen.

Die Auswahl wird erst mit der Buchung gespeichert. Reichen bei einer Mengenbestellung die freien Stücke nicht aus, kann die Raumbuchung mit der verfügbaren Teilmenge erfolgreich sein. Prüfen Sie deshalb auch nach dem Abschluss den Hinweis auf fehlende Stücke und die tatsächlich gebuchten Ressourcen. Eine erfolgreiche Raumbuchung bestätigt nicht die volle gewünschte Equipmentmenge.

Wird eine bereits mitgebuchte Ressource am geänderten Zeitpunkt belegt, zeigt die Vorschau die betroffenen Ressourcen. Mit vollständigen Detailrechten nennt sie die Namen, sonst nur die Anzahl. Prüfen Sie **Ohne … speichern** beziehungsweise **Ohne die belegten Ressourcen speichern**, bevor Sie deren Entfernung bestätigen. Das gilt auch bei einem gleichzeitigen Raum- und Zeitwechsel. Die übrigen übernehmbaren Zusatzressourcen bleiben mitgebucht. **Zeit behalten** stellt bei einer reinen Zeitänderung die gespeicherten Zeiten wieder her. Eine neu gewählte, belegte Ressource müssen Sie dagegen vor dem Speichern entfernen oder durch eine verfügbare ersetzen. Annullieren und No-show geben auch die mitgebuchten Ressourcen frei.

### Personen, Anhänge und Erinnerungen ergänzen

Unter **Personen → Organisierende Person** wählen Sie mit **Darf Reservationen mit Organisator buchen** (ID 62) auf der Ressource eine angebotene aktive Person. Ohne dieses Recht ist das Feld schreibgeschützt. Ohne **Darf Organisator aus allen Benutzerkreisen sehen** (ID 136) ist die Auswahl auf Ihre Benutzerkreise beschränkt. Auch die übrigen Buchungs- und Drittpersonenrechte werden beim Speichern geprüft.

{{% alert title="Organisatorwechsel betrifft Outlook und Einladungen" color="warning" %}}
Bei einer mit Outlook abgeglichenen Buchung wird die Absage des bisherigen Termins veranlasst. Ob für die neue organisierende Person ein neuer Termin angelegt wird, hängt von deren Synchronisationseinstellungen und der Ressource ab. Teilnehmende können Absage und neue Einladung erhalten. Prüfen Sie Person und Hinweis vor dem Speichern und danach den Kalenderstand; ein Organisatorwechsel ist keine reine Namenskorrektur.
{{% /alert %}}

Mit **Darf Person Verantwortlicher auf Reservation setzen** (ID 117) suchen oder entfernen Sie die **Verantwortliche Person**. **Wie organisierende Person** bedeutet, dass keine abweichende verantwortliche Person gesetzt ist. Eine gewählte verantwortliche Person ersetzt die organisierende Person als Empfängerin der entsprechend eingerichteten Buchungsbenachrichtigungen; sie übernimmt damit nicht automatisch den Outlook-Termin.

Unter **Anhänge** wählen Sie **Datei hinzufügen** oder ziehen Dateien in den Bereich. Beachten Sie die angezeigte Grenze je Datei und verwenden Sie eindeutige Dateinamen, auch bei unterschiedlicher Gross-/Kleinschreibung. Das Kreuz entfernt einen gespeicherten Anhang beim nächsten erfolgreichen **Speichern**, nicht schon beim Anklicken. Prüfen Sie vor dem Speichern, welche Dateien entfallen. Herunterladen hat eine eigene Berechtigungsprüfung; eine sichtbare Dateibezeichnung allein erlaubt nicht automatisch den Download.

Eine hinzugefügte Datei lädt sofort hoch; Prozentanzeige und Balken zeigen den Fortschritt. Eine Datei über der angezeigten Grenze wird bereits beim Hinzufügen abgelehnt. Ein abgeschlossener Upload speichert die Buchung noch nicht. Lösen Sie die Buchungsaktion aus, während Dateien hochladen, wartet cordivo auf diese und speichert anschliessend. Bei einer Datei erscheint beispielsweise **Wartet auf 1 Anhang …**.

Bei **Liess sich nicht hochladen.** wählen Sie **Erneut versuchen** und speichern nach dem erfolgreichen Upload erneut. Entfernen oder ersetzen Sie abgelehnte Dateien und korrigieren Sie andere Meldungen, etwa doppelte Dateinamen. Solange eine hinzugefügte Datei fehlgeschlagen oder abgelehnt ist, wird die Buchung nicht gespeichert. Das Kreuz bei einer neu hinzugefügten Datei nimmt sie aus dem Entwurf und bricht einen laufenden Upload ab. Verlassen Sie die Seite nicht, bevor die Buchung erfolgreich gespeichert ist; ein Upload allein sichert Ihren Entwurf nicht.

Unter **Erinnerungen** kann **Erinnerung in Outlook** angeboten werden. **Wie in Outlook eingestellt** lässt die persönliche Outlook-Vorgabe gelten und schaltet Erinnerungen nicht ausdrücklich aus. Mit **Darf Reminder sehen** (ID 147) können Sie bei eingerichteter Standortvorlage eine **Erinnerung per Mail** ergänzen: **Erinnerung hinzufügen**, Zeitpunkt, **An**, **Text**, dann **Hinzufügen** und die Buchung speichern. Bereits verschickte Einträge sind als **Verschickt** gekennzeichnet und nicht entfernbar. Zum Entfernen einer noch ausstehenden gespeicherten Mailerinnerung benötigen Sie zusätzlich das globale Recht **Darf Reservationen und Serien löschen (eigene)** (ID 52), wenn Sie organisieren; andernfalls benötigen Sie **Darf Reservationen und Serien löschen (fremde)** (ID 53) auf der Ressource. Versand erfolgt im Hintergrund.

### Verfügbare Angaben und Grenzen

Unter **Weitere Angaben** füllen Sie die [eigenen Buchungsfelder Ihrer Organisation]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Felder/_index.md#was-sehen-buchende" >}}) aus. Pflicht- und Formatmeldungen müssen vor dem Abschluss korrigiert werden. Ein Schloss kennzeichnet fehlende Änderungsrechte oder eine Ableitung durch Regeln. Beachten Sie den Hinweis auf die folgenden Serientermine: Bestimmte Felder wirken auch bei **Nur dieser Termin** über die geöffnete Buchung hinaus. Details, Listen, Filter und CSV-Ausgabe zeigen nur die dafür freigegebenen Felder gemäss Ihren Leserechten.

Die vollständige Seite bietet Titel, Beschreibung, Datum und Uhrzeit, Personenanzahlen, eine private Kennzeichnung und Bemerkungen für Teilnehmende. Vertrauliche Bemerkungen sowie Vor- und Nachlaufzeiten sind von Ihren Rechten und der Ressource abhängig. Bei synchronisierten Ressourcen stehen keine Vor- und Nachlaufzeiten zur Eingabe zur Verfügung.

Die vollständige Seite erreichen Sie aus der Kalenderzeile über **Mehr Angaben**, aus dem Panel über **Alle Angaben** beziehungsweise **Bearbeiten**. Sie bietet ausserdem **Dazu buchen**, **Catering und Services**, **Kosten**, **Erinnerungen**, **Weitere Angaben** und **Anhänge**, soweit Ihre Rechte und die Ressource diese anbieten. Über **Wiederholung** erstellen Sie mit dem entsprechenden Recht eine [Serie]({{< relref "3VROOMS-Module/PlaceMe/Serien/_index.md" >}}). Mit **Folgt** gekennzeichnete Bedienelemente sind deaktiviert.

cordivo verarbeitet Einzelbuchungen und ROOMS-Serien einschliesslich kombinierter Räume, Bestuhlungen, Bestellungen, Zusatzressourcen und Anhängen im beschriebenen Umfang. Serien können Sie erstellen, ab einem Termin ändern, ausgewählte Termine annullieren und unter den dort beschriebenen Voraussetzungen ergänzen. Auch einzelne Buchungen eines Anlasses oder einer Lektion können Sie im unten beschriebenen Umfang verwalten. Für Buchungen mit Zahlungen gelten die unten beschriebenen Voraussetzungen und Einschränkungen. Persönliche Ressourcen und bestimmte Ressourcen- oder Installationseinstellungen können den Abschluss ausschliessen. Temporäre Reservierungen haben eigene Bestätigungsaktionen und sind nicht wie eine gewöhnliche provisorische oder definitive Buchung bearbeitbar. Die Meldung beim Speichern nennt den Grund einer Ablehnung.

Bei einer Buchung mit vorhandenem **Teams-Meeting** können Sie die einzelne Buchung beziehungsweise einen einzelnen Serientermin bearbeiten, annullieren und die jeweils zulässigen Buchungsaktionen ausführen. Eine gemeinsame Änderung über **Dieser und alle folgenden** ist bei Teams-Meetings ausgeschlossen; verwenden Sie dafür die klassische ROOMS-Oberfläche. Das Annullieren ausgewählter Serientermine ist davon getrennt und prüft jeden Termin einzeln. Prüfen Sie nach einer Änderung auch den Kalender beziehungsweise das Meeting: Die Verarbeitung erfolgt im Hintergrund. Für ein eigenständiges Meeting ohne Outlook-Verknüpfung ist der eingerichtete und laufende [Teams-Dienst]({{< relref "Betrieb/TeamsIntegration/_index.md#teams-ohne-exchange-synchronisation" >}}) erforderlich; eine erfolgreich gespeicherte Buchung allein bestätigt keine Anpassung in Teams.

### Raum im Buchungsentwurf wechseln

Öffnen Sie auf der vollständigen Seite neben dem Raum **Wechseln** und wählen Sie einen angebotenen freien Raum. **Details** zeigt nur die Rauminformation. Prüfen Sie vor dem Übernehmen die angekündigten Folgen und bestätigen Sie gegebenenfalls **Raum wechseln**. **Raum behalten** schliesst die Rückfrage ohne Wechsel.

Allgemeine Eingaben und Anhänge bleiben erhalten. Bestuhlung, Klassifikationen und Antworten, Bestellungen und Zusatzressourcen werden nur übernommen, soweit der neue Raum sie zulässt. Unpassende Angaben oder Leistungen können entfallen, Equipmentmengen reduziert und neue Vorgaben ergänzt werden. Prüfen Sie deshalb Bestuhlung, Pflichtangaben, Status und Kosten nach dem Wechsel erneut. Die Raumauswahl allein erstellt keine Buchung; schliessen Sie erst nach dieser Prüfung mit der Buchungsaktion ab. Für bereits gespeicherte Buchungen gelten zusätzlich die Regeln unter **In einen anderen Raum wechseln**.

## Buchung bearbeiten oder annullieren

1. Öffnen Sie die Buchung unter **Übersichten**, im Kalender unter **Buchen** oder auf **Heute**.
2. Prüfen Sie Buchungsnummer, Ressource, Zeitraum und Status im Panel. Unter dem Titel stehen der Status und gegebenenfalls **Eingecheckt** oder **No-show** sowie die Buchungsnummer. Bei annullierten Buchungen wird **Eingecheckt** ausgeblendet. Ist die Buchung als No-show markiert, ergänzt **No-show** den annullierten Status. Wählen Sie oben rechts das Stiftsymbol **Bearbeiten**, um die vollständige Seite zu öffnen. Wenn Sie die vollständigen Buchungsdetails sehen, aber nicht bearbeiten dürfen, öffnet dort **Alle Angaben** die schreibgeschützte Seite. Bei eingeschränkten Leserechten fehlt diese Aktion. Sichtbar bleiben nur die erlaubten Angaben, beispielsweise unter **Belegt**.
3. Ändern Sie die verfügbaren Angaben und prüfen Sie vor **Speichern** die Versandzeile. Ein Klick öffnet **Beim Speichern**, beispielsweise für Ihre Bestätigung oder die angebotene Outlook-Empfängerauswahl. Danach speichern Sie die Änderung; es erscheint wieder das Detailpanel. Mit **Zurück** kehren Sie zur Ausgangsseite zurück. Die angebotenen Aktionen ersetzen die Prüfung beim Speichern nicht. Auch eine sichtbare Aktion kann für eine nicht unterstützte Buchung abgewiesen werden.

Zum Annullieren öffnen Sie oben rechts im Panel das Dreipunktmenü **Weitere Aktionen** und wählen **Buchung annullieren**. Auf der vollständigen Seite steht dasselbe Menü neben dem Titel. Prüfen Sie die angezeigte Buchung, allfällige Annullierungskosten sowie die Folgen für Bestellungen und Zusatzressourcen, bevor Sie **Buchung annullieren** bestätigen. Bei einer unterstützten Vorauszahlung gilt stattdessen der unten beschriebene Ablauf **Annullieren und erstatten**. **Behalten** schliesst die Rückfrage ohne Annullierung. Bearbeiten und Annullieren richten sich nach den jeweiligen Buchungsrechten. Eine direkt geöffnete Buchungsseite lässt sich neu laden. Ungespeicherte Feldeingaben sind dadurch nicht gesichert.

Vor **Speichern** prüfen Sie **Status nach dem Speichern** und die Folgen der Änderung. Eine bisher definitive Buchung kann erneut provisorisch werden, beispielsweise nach einer Zeit- oder Ressourcenänderung. Dann kann die Aktion **Ändern und neu bestätigen lassen** heissen. Das Speichern ist in diesem Fall keine definitive Bestätigung.

Nach erfolgreichem Speichern zeigt cordivo den gespeicherten Stand. Verlieren Sie durch die Änderung das Leserecht, beispielsweise nach der Übergabe an eine andere organisierende Person, kann anschliessend **Buchung nicht gefunden** erscheinen. Das bedeutet in diesem Fall nicht, dass das Speichern fehlgeschlagen ist. Wiederholen Sie die Buchung oder Änderung nicht auf Verdacht; lassen Sie den gespeicherten Stand durch die neu zuständige oder eine berechtigte Person prüfen.

### Buchungen mit Rechnung oder Kostenstellenzahlung

cordivo kann vorhandene Buchungen mit Rechnungs- oder Kostenstellenzahlung bearbeiten, wenn die Administration **Zahlungen in Cordivo** für den betreffenden Ressourcentyp passend zur Verrechnung Ihrer Installation eingerichtet hat. Ein Zahlungsprovider allein genügt nicht. Ohne diese Einrichtung, bei einer nicht unterstützten Zahlungsart oder einer eigenen, nicht unterstützten Zahlungsexport-Erweiterung verwenden Sie die klassische ROOMS-Oberfläche. Die üblichen Rechte, Zeitfenster und weiteren Buchungsregeln gelten zusätzlich; eine Zahlungseinrichtung hebt beispielsweise eine installationsspezifische Bearbeitungssperre nicht auf.

Für zugelassene Buchungen ohne Vorauszahlung gelten folgende Folgen:

- **Ändern:** Ändern sich Betrag, Zahlungspositionen oder belastete Kostenstellen, wird die bisherige Zahlung storniert und bei einem verbleibenden Betrag eine verknüpfte neue Zahlung angelegt. Das gilt auch bei gleichem Gesamtbetrag mit einer anderen Kostenstellenaufteilung. Bleibt die Belastung unverändert, entsteht keine neue Zahlung. Eine Buchung mit Kostenstellenzahlung benötigt beim Ändern mindestens einen Kostenträger.
- **Annullieren:** Die Zahlung wird storniert. Bleibt eine Gebühr, entsteht dafür eine verknüpfte Gebührenzahlung; ohne Gebühr keine. Bei einer zuvor provisorischen Buchung werden die Zahlungen entfernt. Eine nur vorbereitete Zahlung ohne Zahlungsstatus übernimmt die Annullierungspositionen, ohne als offene Zahlung eröffnet zu werden.
- **No-show und Fristablauf:** Ein manuelles oder automatisches No-show sowie der automatische Ablauf einer temporären Buchung behandeln die Zahlung wie eine Annullierung. Die jeweiligen Fristen und Einstellungen müssen erfüllt sein.
- **Automatische Verlängerung, Freigeben und Beenden:** Der Preis wird anhand der geänderten Zeit berechnet. Die Zahlung folgt denselben Regeln wie bei einer Zeitänderung.

{{% alert title="Exportierte Zahlungen und verbleibende Grenzen" color="warning" %}}
Bei einer gewöhnlichen Änderung bleibt eine bereits exportierte Zahlung unverändert, auch wenn sich der Buchungspreis ändert. Beim Annullieren wird sie für die Gegenbuchung im nächsten Export bereitgestellt. Das Speichern der Buchung bestätigt keinen abgeschlossenen Export. Prüfen Sie die [Zahlungsdetails in der klassischen Oberfläche]({{< relref "3VROOMS/Buchen/BuchungErstellen/Detailbuchung/RechnungZahlung/_index.md" >}}) und stimmen Sie Korrekturen mit der Verrechnungsstelle ab.

**Einchecken** bleibt für Buchungen mit Zahlung ausgeschlossen. Auch externe Zahlungsdienste wie Saferpay werden auf diesem Weg nicht unterstützt. Gemeinsame Serienänderungen und die [Serienannullierung]({{< relref "3VROOMS-Module/PlaceMe/Serien/_index.md#termine-annullieren" >}}) lassen Termine mit Zahlungen aus beziehungsweise lehnen sie ab. Die unten beschriebene einzelne Erstattung über den Simulator ist davon getrennt. Verwenden Sie für die übrigen nicht unterstützten Aktionen die klassische ROOMS-Oberfläche, jedoch nicht zur Umgehung einer offenen Erstattung.
{{% /alert %}}

### Vorausbezahlte Buchung annullieren und erstatten

Für diesen Ablauf steht **Zahlungsanbieter (Simulator)** zur Verfügung. Er bewegt **kein echtes Geld**. Voraussetzung ist eine definitive Buchung mit einer bereits als bezahlt gespeicherten Vorauszahlung über diese Verbindung sowie Ihr Annullierungsrecht für die Buchung. **Zahlungen in Cordivo** für Rechnungen und Kostenstellen ist dafür nicht erforderlich. Das Bezahlen beim Buchen und Erstattungen über echte Anbieter wie Saferpay gehören nicht zu diesem Ablauf.

1. Öffnen Sie die gespeicherte Buchung und prüfen Sie die Zeile **Zahlung**. Sie zeigt den Zahlungs- beziehungsweise Erstattungsstand und bei einer bezahlten Buchung den Verbindungsnamen. Beträge sehen Sie mit **Darf Kosten sehen** (ID 154); ohne dieses Recht bleiben die Statusangaben sichtbar.
2. Wählen Sie **Weitere Aktionen → Buchung annullieren**. Bei einem vorausbezahlten Serientermin heisst die Aktion **Termin annullieren**; sie betrifft nur diesen Termin und öffnet keine gemeinsame Serienannullierung.
3. Prüfen Sie **Bezahlt**, **Geht zurück** und die angekündigten Folgen. Bestätigen Sie erst danach **Annullieren und erstatten**. cordivo fordert zuerst die Erstattung an und annulliert erst nach deren Bestätigung. **Behalten** schliesst ohne Ausführung.
4. Prüfen Sie die Rückmeldung und den gespeicherten Buchungsstand. Eine gestartete Erstattung allein bestätigt weder die Annullierung noch die Freigabe des Raums.

#### Erstattungsstand und nächste Aktion

| Anzeige | Bedeutung und Vorgehen |
| --- | --- |
| **Nicht erstattet** | Der Anbieter hat abgelehnt oder cordivo konnte die Anfrage nicht senden. Die Buchung bleibt bestehen. Prüfen Sie den angezeigten Grund; bei einem Verbindungsproblem ziehen Sie die Administration bei. |
| **Erstattung offen** | Es liegt keine eindeutige Antwort vor. Die Buchung bleibt bestehen. Mit Annullierungsrecht wählen Sie im Hinweis **Erneut versuchen**: cordivo klärt dieselbe Erstattung und erstattet höchstens einmal. |
| **Erstattung läuft** | Eine Anfrage wird bereits verarbeitet. Warten Sie deren Ergebnis ab. Bleibt die Anzeige stehen, laden Sie die Buchung neu und prüfen den aktuellen Hinweis, bevor Sie weiterarbeiten. |
| **Erstattet, aber nicht annulliert** | Die Erstattung ist bestätigt, die Buchung gilt jedoch noch. Wird **Annullierung abschliessen** angeboten, schliessen Sie damit nur die Annullierung ab; es wird nicht nochmals erstattet. Nennt der Hinweis eine zwischenzeitliche Änderung im alten ROOMS, bleibt die Buchung gesperrt und diese Abschlussaktion fehlt. Ziehen Sie den Support bei. |
| **erstattet am …** in der Zeile **Zahlung** | Die Erstattung ist mit der Annullierung abgeschlossen. Prüfen Sie zusätzlich den annullierten Buchungsstatus. Beim Simulator ist dies kein Nachweis einer echten Geldbewegung. |

{{% alert title="Offene Erstattung nicht umgehen" color="warning" %}}
Solange eine Erstattung oder deren Annullierung offen ist, sind Änderungen und No-show in cordivo gesperrt; die gewöhnliche Annullierungsaktion wartet ebenfalls. Verwenden Sie die angebotene Wiederholungs- beziehungsweise Abschlussaktion im Hinweis. Auch die [einzelne Annullierung im alten ROOMS]({{< relref "3VROOMS/Listen/BuchungenSuchen/Anzeigenbereich/WeitereFunktionen/_index.md#vorauszahlung-über-eine-zahlungsverbindung-erstatten" >}}) verwendet dieselbe Erstattung. Die Speicherprüfung im alten ROOMS schützt die betroffenen Buchungen auch bei Hintergrund- und Sonderaktionen vor Änderungen und Löschen. Versuchen Sie keine Umgehung durch Statuswechsel, Löschen, No-show oder Änderungen in Outlook. Externe Eingriffe in die gespeicherten Buchungsdaten können dennoch eine bestätigte Erstattung ohne abgeschlossene Annullierung zurücklassen. Fehlt eine passende Aktion oder bleibt die Klärung erfolglos, ziehen Sie den Support bei. Eine erstattete Zahlung bedeutet für sich allein nicht, dass der Raum frei ist.
{{% /alert %}}

Die Administration prüft Anfragen unter [**Integrationen → Verbindung → Verlauf**]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Integrationen/_index.md#zahlungsverbindung-und-erstattungen-prüfen" >}}). Eine zur Trennung vorgemerkte Zahlungsverbindung kann bestehende Zahlungen weiterhin erstatten. Auch wenn Typ oder Vorauszahlungseinstellung des Zahlungsanbieters zwischenzeitlich geändert wurden, bleibt für eine über diese Verbindung bezahlte Buchung die ursprüngliche Zahlungsverbindung massgebend. Das erweitert die Erstattung nicht auf tatsächlich über Saferpay bezahlte Buchungen. Ändern Sie die Anbieterzuordnung nicht als Fehlerbehebung.

### Eine Buchung eines Anlasses oder einer Lektion bearbeiten

Öffnen Sie die vorhandene Buchung wie unter **Buchung bearbeiten oder annullieren** beschrieben. Sie bearbeiten damit die einzelne Buchung, nicht den gesamten Anlass oder Job. Das Erstellen eines Anlasses oder einer Lektion gehört nicht zu diesem Ablauf.

- **Anlass:** Liegt die geänderte Buchung ausserhalb des Anlasszeitraums, wird dieser auf die gültigen Buchungen erweitert. Ein früheres Ende oder eine Annullierung verkürzt den Anlasszeitraum nicht. Die Annullierung einer einzelnen Buchung annulliert weder den Anlass noch dessen übrige Buchungen oder Anmeldungen. Mitgebuchte Ressourcen und Bestellungen der annullierten Buchung sind dagegen betroffen.
- **Lektion:** Die Raumzuordnung wird mit der gespeicherten Buchung nachgeführt. Wird die letzte gültige Buchung der Lektion annulliert, wird deren Raum- und Anlasszuordnung aufgehoben; die Lektion selbst bleibt bestehen. Für Annullieren und, soweit zulässig, No-show einer aus einem Fremdsystem importierten Lektion benötigen Sie zusätzlich **Darf erweiterte Jobmanager-Funktionalität verwenden** (ID 146). Bei einer Lektion aus einer Reservationsanfrage gilt diese zusätzliche Anforderung nicht.
- **DidacAdmin mit Jobmanager-Lizenz:** Bearbeiten und Statusänderungen benötigen zusätzlich **Darf Reservationen aus Fremdsystem bearbeiten** (ID 138). Beginn, Ende, Titel und bei Raumbuchungen Personenanzahl dürfen Sie nicht frei gegenüber den Lektionsvorgaben ändern. Unveränderte gespeicherte Werte können bestehen bleiben; eine Änderung dieser Felder muss den Vorgaben der Lektion entsprechen. **No-show**, **Freigeben** und **Terminieren** sind unabhängig von zusätzlichen Rechten ausgeschlossen. Annullieren bleibt mit den erforderlichen Rechten möglich. Einchecken richtet sich nach den üblichen Check-in-Regeln.

Die sonstigen Buchungsrechte und Ressourcenregeln bleiben wirksam. Verlangt die Lektion einen Spezialraum, wählen Sie einen entsprechend eingerichteten Raum. Bei aktivierter Einstellung **Ignoriere Sperrzeiten bei JobManager** und vorhandener Jobmanager-Lizenz werden Sperrzeiten bei der Prüfung einer Lektionsbuchung und ihrer mitgebuchten Ressourcen ausgelassen, auch in der Vorschau und Equipmentauswahl. Diese Ausnahme hebt weder andere Belegungen noch Öffnungszeiten oder Feiertagsregeln auf.

Eine gemeinsame Serienänderung über **Dieser und alle folgenden** ist ab einer Anlass- oder Lektionsbuchung ausgeschlossen. Solche verknüpften Termine können auch bei einer Änderung ab einem anderen Termin nicht mitgehen. Das Annullieren ausgewählter Serientermine prüft die Rechte dagegen je Termin; siehe [Serien buchen und verwalten]({{< relref "3VROOMS-Module/PlaceMe/Serien/_index.md" >}}).

### Einen einzelnen Termin einer Serie bearbeiten

Öffnen Sie den gewünschten Termin wie eine Einzelbuchung. Bei einer ROOMS-Serie zeigt das Panel die Wiederholung und **Alle Termine**. Auf der vollständigen Bearbeitungsseite ist **Nur dieser Termin** die Vorgabe. Prüfen Sie diese Auswahl und das gespeicherte Datum vor dem Ändern. Für mehrere Termine verwenden Sie bewusst **Dieser und alle folgenden** gemäss [Serien buchen und verwalten]({{< relref "3VROOMS-Module/PlaceMe/Serien/_index.md" >}}). Bei einzeln übernommenen Terminen einer Outlook-Serie kann stattdessen nur **Termin einer Serie** mit einem Hinweis auf die Einzeltermin-Bearbeitung erscheinen.

Mit **Nur dieser Termin** ändern Sie die geöffnete Buchung; als serienweit gekennzeichnete eigene Felder können zusätzlich folgende, noch nicht begonnene Termine ändern. Prüfen Sie den Hinweis am Feld. Verschieben im Kalender, Einchecken, Freigeben, Terminieren, Bestätigen, Ablehnen und No-show gelten jeweils nur für den betreffenden Termin. Es gelten dieselben aktionsbezogenen Rechte, Zeitfenster und weiteren Buchungsregeln wie bei Einzelbuchungen. Zum Annullieren öffnet **Weitere Aktionen → Annullieren …** bei einer ROOMS-Serie die Auswahl **Was annullieren?**; wählen Sie dort ausdrücklich **Nur diesen Termin**. Fehlen die vollständigen Serieninformationen, kann das Menü weiterhin **Termin annullieren** anbieten. Prüfen Sie Umfang, Gebühren, Bestellungen und Zusatzressourcen vor der abschliessenden Bestätigung.

Bei einer mit Outlook verknüpften ROOMS-Serie ist **Organisierende Person** gesperrt, auch bei einem Raumwechsel. Meldet die Zeitprüfung **Am … ist schon ein Termin dieser Serie.**, wählen Sie einen anderen Tag. Bei Organisierenden mit gültiger Exchange-Konfiguration darf die ROOMS-Serie höchstens einen aktiven Termin pro UTC-Kalendertag enthalten. Beim abgewiesenen Ziehen springt der Termin an seine gespeicherte Position zurück. Werden gerade Änderungen aus Outlook für einen Termin der ROOMS-Serie übernommen, warten Sie deren Abschluss vor Feldänderungen, Freigeben oder Terminieren ab.

Bei funktionierendem Outlook-Abgleich wird eine Änderung als Ausnahme dieses Termins übertragen. Für Aktualisierungen muss der Termin vollständig verknüpft sein, bei einer ROOMS-Serie auch die zugehörige Outlook-Serie. Annullieren veranlasst die Entfernung des einzelnen Outlook-Vorkommens, sofern dieses verknüpft ist und kein Rückabgleich aussteht. No-show gibt dagegen den Raum frei und erhält den Besprechungstermin ohne Raum in der Outlook-Serie. Einchecken allein verändert den Outlook-Termin nicht. Diese Aktionen reparieren keine fehlende Kalenderverknüpfung. Prüfen Sie nach der Verarbeitung den betroffenen Termin und die Raumbelegung in beiden Systemen; bei Abweichungen verwenden Sie **Kalender-Abgleich prüfen und anstossen** oder ziehen den Support bei.

### In einen anderen Raum wechseln

Auf der vollständigen Bearbeitungsseite öffnen Sie beim Raum **Wechseln** und wählen einen angebotenen freien Raum. **Details** öffnet die Rauminformation; es wechselt den Raum nicht. Kann die Auswahl nicht geprüft werden, verwenden Sie **Erneut prüfen** unter dem Raum. Ein Ziehen auf eine andere Raumzeile kann den Wechsel unmittelbar speichern; bei anzuzeigenden Folgen erscheint eine Rückfrage, bei fehlenden Pflichtangaben die vollständige Seite.

Prüfen Sie die Vorschau vor **Raum wechseln und speichern**: Der neue Raum kann eine andere Bestuhlung, Vor- und Nachlaufzeiten, einen anderen Status, Kosten, Klassifikationen und Pflichtfragen haben. Seine Raumverknüpfungen werden berücksichtigt. Nicht mehr passende Bestellungen und mobiles Equipment ausserhalb des neuen Standortbereichs können entfallen, automatische Leistungen des neuen Raums hinzukommen. Der Raumwechsel kann neue Preise und Annullierungsbedingungen auslösen. Prüfen Sie die Kosten und eine allfällige erneute Preisbestätigung vor dem Abschluss.

{{% alert title="Raumwechsel kann Eingaben und Zusatzbuchungen verwerfen" color="warning" %}}
Ungespeicherte Änderungen an **Dazu buchen** und **Catering und Services** werden beim Raumwechsel verworfen. Die Catering-Bearbeitung ist während des Raumwechsels schreibgeschützt. Kontrollieren Sie alle angekündigten Folgen und ergänzen Sie die neuen Pflichtangaben, bevor Sie **Raum wechseln und speichern** wählen. **Raum behalten** nimmt die Raumauswahl zurück und stellt diese Entwurfseingaben wieder her. Nach erfolgreichem Speichern prüfen Sie Raum, Status, Bestellungen, Zusatzressourcen und gegebenenfalls Outlook erneut.
{{% /alert %}}

Sind mitgebuchte Ressourcen zur neuen Zeit belegt, bietet die Seite stattdessen **Ohne … speichern** an. Damit speichern Sie den Wechsel ohne diese Ressourcen. Ohne vollständige Detailrechte nennt die Folgenprüfung nur deren Anzahl, auch bei Ressourcen, die am neuen Ort entfallen. Prüfen Sie die Folgen trotzdem vor dem Bestätigen.

## Buchung bestätigen, ablehnen oder an die Bestätigung erinnern

Öffnen Sie die Buchung im Detailpanel oder auf der vollständigen Seite. Mit vollständigen Leserechten und den passenden Bearbeitungs- und Statusrechten werden **Definitiv bestätigen** oder bei geeigneten temporären Reservierungen **Provisorisch bestätigen** angeboten. Prüfen Sie zuerst die gespeicherten Angaben und **Status danach**. Die Bestätigungsaktion wird direkt ausgeführt, ohne weitere Rückfrage. Ungespeicherte Feldeingaben werden dabei nicht übernommen; speichern Sie gewünschte Änderungen vorher.

**Ablehnen und annullieren** benötigt zusätzlich das Annullierungsrecht und öffnet **Buchung ablehnen?**. Sie können eine **Mitteilung zur Absage** erfassen. Prüfen Sie vor der Bestätigung auch mögliche Gebühren und Zusatzbuchungen: Ablehnen annulliert die Buchung und ist nicht bloss eine Rückgabe zur Überarbeitung. Dieser Dialog zeigt keine eigene Kostenvorschau.

Unter **Aufgaben → Zu bestätigen** sehen Sie die Buchungen, die Sie bestätigen dürfen. Termine einer Serie erscheinen einzeln mit einem Wiederholungssymbol neben dem Titel; die Entscheidung gilt für die ausgewählten Termine, nicht automatisch für die ganze Serie. **Meine Gruppen** grenzt die Liste ein. Prüfen Sie die Einträge vor einer Sammelbestätigung über **Alle … bestätigen** beziehungsweise **… bestätigen**. Einzelne Bestätigungen können fehlschlagen, während andere erfolgreich sind; prüfen Sie danach die Rückmeldungen und verbleibenden Einträge.

Als erstellende oder organisierende Person können Sie bei einer noch nicht beendeten, ausstehenden Buchung die zuständigen Workflow-Gruppen erinnern, sofern Sie nicht selbst bestätigen dürfen und die Benachrichtigung eingerichtet ist. Die Aktion heisst **[Gruppenname] erinnern** oder **An die Bestätigung erinnern**. **Heute erinnert** bedeutet, dass für den aktuellen lokalen Tag bereits eine Erinnerung berücksichtigt ist. Die Erinnerung bestätigt die Buchung nicht und verlängert keine temporäre Reservierungsfrist.

## Buchung im Kalender verschieben

Ziehen Sie eine bearbeitbare Buchung auf eine andere Uhrzeit oder verändern Sie ihre Ränder, um Beginn oder Ende anzupassen. Beim Ziehen auf eine andere Raumzeile können Sie Raum und Zeit gemeinsam ändern. Ohne anzuzeigende Folgen kann der Wechsel unmittelbar speichern. Erscheint **Raum wechseln?**, prüfen Sie die Folgen und bestätigen Sie **Raum wechseln** beziehungsweise bei belegten Zusatzressourcen **Ohne … speichern**. **Raum behalten** verwirft diesen Vorschlag; die Buchung bleibt am bisherigen Ort und zur bisherigen Zeit. Fehlen Pflichtangaben, öffnet sich die vollständige Seite für den Raumwechsel. Ergänzen und speichern Sie dort wie unter **In einen anderen Raum wechseln** beschrieben.

{{% alert title="Vor dem Ziehen die Folgen prüfen" color="warning" %}}
Verschieben und Grössenänderung innerhalb desselben Raums können unmittelbar speichern. Ändert sich der Status oder betrifft die Änderung Catering beziehungsweise belegte Zusatzressourcen, erscheint zuerst **Zeit ändern?** mit den Folgen. **Zeit behalten** verwirft den Zeitvorschlag. Prüfen Sie insbesondere eine erneute Bestätigung und entfernte Zusatzressourcen. Die Erfolgsmeldung kann **Rückgängig** anbieten; bei einem Raumwechsel oder beim Entfernen belegter Zusatzressourcen wird dies nicht angeboten. Auch eine Rücknahme muss die aktuellen Buchungsregeln erfüllen.
{{% /alert %}}

Bei eingeschränkten Detailrechten nennt die Folgenprüfung für Zusatzressourcen nur Anzahlen statt Namen. Meldet cordivo **Inzwischen ist mehr belegt, als du bestätigt hast.**, prüfen Sie eine erneut angebotene Folgenprüfung und bestätigen Sie nur, wenn diese gewollt ist. Wird stattdessen **Neu prüfen** angeboten, verwenden Sie diese Aktion. Führt sie nicht zu einer aktualisierten Rückfrage, öffnen Sie die Buchung separat und bearbeiten Sie Raum und Zeit dort. Nach dem Speichern weist ein Dreieck auf fehlende Zusatzressourcen hin: Die Raumbuchung ist dabei gespeichert, aber nicht vollständig mit dem gewünschten Equipment versorgt.

Scheitert das Speichern oder wurde die Buchung inzwischen geändert, öffnet sich die vollständige Buchungsseite mit dem vorgeschlagenen Zeitraum und der Meldung. Prüfen und korrigieren Sie die Angaben. Wenn Sie die Seite ohne erfolgreiches Speichern verlassen, wird der Vorschlag verworfen und der Kalender neu geladen.

## Einchecken, freigeben, terminieren oder No-show melden

Öffnen Sie die Buchung unter **Übersichten**, im Kalender unter **Buchen** oder auf **Heute**. Im Panel und auf der vollständigen Seite stehen die zulässigen Aktionen. Diese können auch verfügbar sein, wenn Sie die Buchungsfelder nicht bearbeiten dürfen. Gesperrte oder annullierte Buchungen bieten diese Aktionen nicht an.

**Einchecken**, **Freigeben** und **Terminieren** stehen unten, jeweils nur während ihres zulässigen Zeitfensters. Ohne eine dieser Aktionen hat das Detailpanel keine Fusszeile. **No-show** finden Sie zusammen mit **Buchung annullieren** unter **Weitere Aktionen** beim Titel. Das Menü zeigt nur zulässige Einträge und fehlt, wenn keiner verfügbar ist. Auf dem Telefon gilt dieselbe Aufteilung im Buchungsbereich am unteren Bildschirmrand.

Die Aktionen beziehen sich auf die zuletzt gelesene, gespeicherte Buchung, nicht auf Ihre ungespeicherten Feldeingaben. Speichern Sie gewünschte Feldänderungen vorher und prüfen Sie Ressource, Titel und Zeitraum in der Rückfrage. Die Prüfung kann eine Aktion auch dann ablehnen, wenn die Schaltfläche sichtbar ist. Beachten Sie die Meldung und prüfen Sie den aktualisierten Buchungsstand, bevor Sie es erneut versuchen.

### Einchecken

Mit **Einchecken** bestätigen Sie, dass die Buchung genutzt wird. Die Ressource muss Check-in verwenden und die organisierende Person muss einer Benutzergruppe mit Check-in für Einzelbuchungen angehören. Sie müssen die vollständigen Buchungsdetails sehen dürfen. Das Check-in-Zeitfenster richtet sich nach dem Beginn und den auf der Ressource eingestellten Vorausminuten. Es endet mit dem Buchungsende.

Ein bereits bestätigter Check-in kann nicht erneut ausgeführt werden. Ist für die organisierende Person **Check-In-Delegation erzwingen** (ID 169) wirksam, muss eine andere Person einchecken. Ein allgemeines Bearbeitungsrecht oder ein zusätzliches Check-in-Recht ist dafür nicht erforderlich.

Wählen Sie **Einchecken**. Danach zeigt die Maske **Eingecheckt** an. Im Scheduling-Kalender kennzeichnet ein Symbol die eingecheckte Buchung, soweit deren Details für Sie sichtbar sind. Für eine installationsspezifische Türsteuerung gelten deren eigene Einrichtungs- und Betriebsanweisungen. Lehnt cordivo den Check-in wegen dieser Anbindung ab, lassen Sie die Voraussetzungen durch Ihre ROOMS-Betreuung prüfen; wechseln Sie nicht zur Umgehung der Meldung in eine andere Oberfläche.

Hat die Administration in cordivo eine Türzuordnung und eine passende Check-in-Regel eingerichtet, zeigt die Rückmeldung zusätzlich das Ergebnis der Türanfrage. Der verfügbare Connector **Türsystem (Simulator)** öffnet keine echten Türen. Auch bei einer fehlgeschlagenen, teilweisen oder unklaren Türöffnung bleibt der Check-in gespeichert. Wiederholen Sie ihn nicht auf Verdacht; prüfen Sie den gespeicherten Zustand und wenden Sie sich für den Zugang an den Empfang. Siehe [Türzuordnung, Regeln und Rückmeldungen]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Tueren/_index.md" >}}).

### Freigeben oder terminieren

Die Aktionen ändern je nach Zeitpunkt das Buchungsende oder die verbleibende Nachlaufzeit und beenden die automatische Verlängerung. Prüfen Sie besonders die Wirkung auf den Nachlauf:

| Aktion | Wirkung | Zeitfenster |
| --- | --- | --- |
| **Freigeben** | Die Nachlaufzeit entfällt. Die Ressource wird ab dem neuen Ende frei. | Ab Buchungsbeginn bis zum Ende der Nachlaufzeit. Nicht während der Vorlaufzeit. |
| **Beenden** (Terminieren) | Während der Buchung bleibt die Nachlaufzeit reserviert und folgt auf das neue Ende. Im Vor- oder Nachlauf gelten die unten beschriebenen Wirkungen. | Gemäss Einstellung **Beenden**: zwischen Buchungsbeginn und Buchungsende oder auch im Vor- und Nachlauf. |

Die Administration legt dieses Zeitfenster unter [**Einstellungen → System → Allgemein → Buchungen**]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Buchungsregeln/_index.md#allgemeine-vorgaben-für-beenden-und-bestellungen" >}}) fest. **Beenden im Vorlauf** bedeutet: Die Buchung findet nicht statt, der Raum wird ab jetzt ohne Nachlauf frei. Im Nachlauf bleiben Beginn und Ende der eigentlichen Buchung unverändert; nur der Nachlauf wird beendet. Prüfen Sie den angezeigten Umfang, auch für mitgebuchte Ressourcen. Konfigurierte Regeln können Freigeben oder Beenden zusätzlich sperren und erteilen keine weiteren Rechte.

Für jede Freigabe benötigen Sie das globale Recht **Darf Reservationen freigeben (eigene)** (ID 90). Für eine fremde Buchung benötigen Sie zusätzlich **Darf Reservationen freigeben (fremde)** (ID 91) auf der Ressource. Entsprechend erfordert jede Terminierung **Darf Reservationen terminieren (eigene)** (ID 49), bei fremden Buchungen zusätzlich **Darf Reservationen terminieren (fremde)** (ID 50). Bei einer fremden privaten Buchung ist zum Terminieren auch **Darf Reservationen für Dritte buchen (privat)** (ID 73) erforderlich. Als eigene Buchung gilt hier eine Buchung, bei der Sie erstellende, organisierende oder verantwortliche Person beziehungsweise deren Stellvertretung sind.

1. Wählen Sie **Freigeben** oder **Beenden**.
2. Prüfen Sie die Buchung und die angezeigte Wirkung auf die Nachlaufzeit.
3. Falls **Endet um** angeboten wird, lassen Sie das Feld für ein sofortiges Ende leer oder wählen Sie eine Uhrzeit. Dafür ist zusätzlich **Darf Reservationen freigeben mit Zeitpunkt** (ID 131) beziehungsweise **Darf Reservationen terminieren mit Zeitpunkt** (ID 130) erforderlich. Die Uhrzeit bezieht sich auf die Zeitzone der Buchungsmaske und ihr nächstes Vorkommen ab jetzt, gegebenenfalls nach Mitternacht. Sie muss im zulässigen verbleibenden Zeitfenster liegen. Beim Beenden im Nachlauf kann sie bis zum verbleibenden Nachlauf reichen. Beim Beenden im Vorlauf wird keine Zeitauswahl angeboten; beim Freigeben im Nachlauf ist nur die sofortige Freigabe möglich.
4. Bestätigen Sie **Freigeben** oder **Beenden** und prüfen Sie das neue Ende beziehungsweise Nachlaufende. Mit **Abbrechen** schliessen Sie die Rückfrage ohne diese Aktion.

Der Zeitpunkt der Beendigung wird auf die nächste volle Minute aufgerundet. Die Buchung bleibt bestehen und die Preise werden neu berechnet. Das ist keine Annullierung. Falls gerade Änderungen aus Outlook übernommen werden, warten Sie deren Abschluss ab und versuchen Sie die Aktion danach erneut.

### Als No-show markieren

Verwenden Sie **No-show**, wenn eine Buchung nicht wahrgenommen wird. Sie benötigen **Darf Reservationen als No Show kennzeichnen** (ID 120) auf der Ressource, nicht die Annullierungsrechte. Auf Ihrer eigenen persönlichen Ressource können Sie keine Buchung als No-show markieren. Die Buchung muss begonnen haben, und es darf noch niemand eingecheckt haben. Bereits markierte Buchungen können nicht erneut markiert werden. Diese Zeit- und Check-in-Bedingungen beziehen sich auf cordivo; verwenden Sie eine andere Oberfläche nicht als Umweg für eine bereits genutzte Buchung.

{{% alert title="No-show annulliert die Buchung" color="warning" %}}
Die Aktion setzt nicht nur eine Kennzeichnung. Sie annulliert die Buchung, gibt die Ressource frei und berechnet die geltenden Annullierungsgebühren. Bei der Berechnung mit Annullierungsgebühren entfallen manuelle Zuschläge und Rabatte. Prüfen Sie die Buchung vor der Bestätigung. Verwenden Sie zum vorzeitigen Beenden einer tatsächlich genutzten Buchung **Freigeben** oder **Beenden**.
{{% /alert %}}

Wählen Sie **Weitere Aktionen → No-show**, prüfen Sie die Rückfrage und bestätigen Sie **Als No-show markieren**. **Behalten** schliesst die Rückfrage ohne Annullierung. Danach zeigt die Maske den annullierten Status und **No-show**. Die annullierte Buchung belegt die Ressource im Scheduling-Kalender nicht mehr.

Bei installationsspezifischen Freigabe-, Terminierungs- oder No-show-Regeln kann PlaceMe die Aktion mit einem Hinweis auf ROOMS ablehnen. Verwenden Sie in diesem Fall die klassische ROOMS-Oberfläche.

## Meldungen beim Speichern

Allgemeine Rückmeldungen erscheinen am Computer unten links, auf dem Telefon oberhalb der unteren Navigation beziehungsweise der festen Buchungsaktionen. Sie unterscheiden drei Ergebnisse:

| Zeichen | Bedeutung |
| --- | --- |
| Häkchen | Die Aktion ist abgeschlossen. |
| Dreieck | Die Aktion ist abgeschlossen, aber mit Einschränkung, beispielsweise fehlendem Equipment. Prüfen Sie die Buchung und die fehlenden Leistungen. |
| Kreis mit Ausrufezeichen | Die Aktion wurde nicht abgeschlossen. Beachten Sie den Grund und die angebotene Korrektur. |

Fehler, Teilerfolge und Reservierungsmeldungen mit Ablaufhinweis bleiben bis zum Schliessen über das Kreuz oder eine Meldungsaktion stehen. Gewöhnliche Erfolgsmeldungen verschwinden üblicherweise nach fünf Sekunden, mit **Rückgängig** nach acht Sekunden. Eine temporäre Reservierung ohne Ablaufhinweis verwendet ebenfalls die gewöhnliche Erfolgsmeldung.

Am Computer klappt der Meldungsstapel beim Zeigen darauf oder bei Tastaturfokus auf; dabei pausiert die Anzeigedauer der Meldungen gemeinsam. Auf einem Touchgerät ohne Zeigefunktion ist der Stapel aufgeklappt. Neue Meldungen können die älteste zeitlich begrenzte Meldung ersetzen. Meldungen ohne Zeitbegrenzung bleiben erhalten. **Escape** schliesst alle Meldungen, wenn der Tastaturfokus innerhalb des Meldungsbereichs liegt; ausserhalb davon bleiben sie stehen, etwa beim Schliessen eines Menüs oder Dialogs.

Das Schliessen einer Meldung annulliert keine Buchung; eine darin angebotene Aktion wie **Rückgängig** kann dagegen eine gespeicherte Buchung verändern.

Feld- und Seitenfehler stehen direkt bei der betroffenen Eingabe beziehungsweise über dem Formular. Ein abgewiesenes Ziehen im Kalender zeigt seinen Grund am Ziel der Geste. Scheitert eine Schnellbuchung unter **Jetzt frei**, steht der Grund beim Raum; über **Andere Zeit** wechseln Sie zur Eingabe.

Konfigurierte [Buchungsprüfungen]({{< relref "3VROOMS-Module/PlaceMe/Pruefungen/_index.md#was-sehen-buchende-bei-einer-ablehnung" >}}) können das Anlegen oder Ändern auch bei einem freien Raum verhindern. Lesen Sie alle angezeigten Regelmeldungen und korrigieren Sie die Angaben. Bei einer unklaren Vorgabe wenden Sie sich an Ihre Administration.

- **Ungültige Angaben:** Prüfen Sie die Zusammenfassung und die markierten Felder. Die Meldung erklärt die verletzte Buchungsregel, beispielsweise eine überschrittene Höchstdauer oder eine unpassende Personenanzahl. Meldungen ohne zugehöriges Eingabefeld stehen in der Zusammenfassung. Eine Feldmeldung verschwindet beim Ändern des Felds. Ob die Korrektur genügt, wird beim nächsten Speichern geprüft.
- **Öffnungszeiten oder Vorbereitungsfrist verletzt:** Wählen Sie einen späteren Beginn beziehungsweise einen erlaubten Zeitraum oder eine andere Ressource. Die Öffnungszeiten werden auch beim Speichern unveränderter Zeiten geprüft. Ein gespeicherter Termin kann deshalb nach einer Änderung der Öffnungszeiten eine Korrektur erfordern, sofern Sie von der entscheidenden Regel nicht durch **Trotzdem buchen durch** ausgenommen sind.
- **Buchungsfenster verletzt:** Prüfen Sie den in der Meldung genannten frühesten oder spätesten Starttag und wählen Sie einen zulässigen Beginn. Die Grenze zählt Kalendertage am Ressourcenstandort und kann auch von mitgebuchten Ressourcen stammen. Eine grosszügigere andere Gruppenregel hebt eine strengere zutreffende Regel nicht auf.
- **Zeitraum inzwischen belegt oder gesperrt:** Auf der vollständigen Seite nennt die Meldung den betroffenen Raum und Zeitraum. Sie können unter **Zeit ändern** die Uhrzeit anpassen oder einen vorgeschlagenen freien Raum mit **Nehmen** auswählen. **Alle … freien Räume** öffnet die weitere Auswahl; auch **Wechseln** neben dem Raum steht zur Verfügung. Die Vorschläge berücksichtigen Zeitraum, Personenanzahl, Ressourcentyp und die anwendbaren Suchfilter. Prüfen Sie vor dem Wechsel die genannten Angaben oder Leistungen, die der andere Raum nicht übernehmen kann. Die Auswahl speichert noch nicht: Prüfen Sie die aktualisierten Angaben und wählen Sie die Buchungsaktion beziehungsweise **Raum wechseln und speichern**. Ohne passenden Vorschlag ändern Sie Zeit oder Suchkriterien. In der Kalenderzeile steht nur die Meldung; wählen Sie eine andere freie Stelle oder öffnen Sie die vollständige Seite. Auf dem Telefon führt **Andere Zeit wählen** zurück zur Zeitauswahl; über **Alle Angaben** erreichen Sie die Raumvorschläge auf der vollständigen Seite.
- **Buchung inzwischen geändert:** Bei einem Bearbeitungskonflikt ist Ihre Speicherung nicht übernommen worden. Der Hinweis nennt, soweit verfügbar, Zeitpunkt und Person der letzten Änderung. Das schliesst Änderungen aus der klassischen ROOMS-Oberfläche ein. Prüfen Sie die angezeigten Änderungen und wählen Sie **Neuen Stand laden**. Ihre bearbeiteten Angaben bleiben erhalten; unveränderte Angaben übernimmt cordivo aus dem neuen Stand. Prüfen Sie das Ergebnis vor dem erneuten Speichern, besonders wenn beide Personen dieselbe Angabe geändert haben. Beim Raumwechsel wird der gewählte Raum mit der beibehaltenen Zeit und Personenanzahl erneut geprüft. Dürfen Sie den neuen Stand nicht mehr bearbeiten, endet der Raumwechsel: Der gespeicherte Stand wird angezeigt, und ein Hinweis erklärt, dass die Verschiebung nicht gespeichert ist. Ein Neuladen der Browserseite ist nicht diese Aktion und schützt Ihre ungespeicherten Eingaben nicht.
- **Bearbeitung in ROOMS oder Übernahme aus Outlook:** Warten Sie, bis die andere Bearbeitung beziehungsweise Synchronisation abgeschlossen ist, und versuchen Sie es erneut.
- **Aktion nicht unterstützt:** Beachten Sie den angegebenen Grund und verwenden Sie gegebenenfalls die klassische ROOMS-Oberfläche.

Bleibt eine Bestätigung aus oder tritt ein Verbindungsfehler auf, prüfen Sie vor einem erneuten Buchungsversuch die Buchungsliste. So vermeiden Sie eine doppelte Buchung, falls der erste Versuch bereits gespeichert wurde.

## Benachrichtigungen und Outlook

### Beim Buchen oder Speichern wählen

Die Versandzeile neben der Buchungs- beziehungsweise Speicheraktion fasst die Auswahl zusammen, beispielsweise **In Outlook, Bestätigung an dich**, **Ohne Bestätigung an dich** oder **Outlook informiert alle 3 Personen**. Sie steht auf der vollständigen Buchungsseite im Fussbereich, beim Erstellen in der Kalenderzeile am Ende von **Dazu** und auf dem Telefon über der Buchungsaktion. Führt die Kalenderzeile zunächst zu den Pflichtangaben, prüfen Sie die Auswahl auf der vollständigen Seite.

Klicken Sie auf die Zeile, um **Beim Buchen** beziehungsweise **Beim Speichern** zu öffnen. Prüfen und ändern Sie die angebotenen Optionen vor der Buchungsaktion beziehungsweise **Speichern**. Das Öffnen und Ändern der Optionen allein speichert noch nichts. Ohne eigene Auswahl gelten die persönlichen Vorgaben und die eingerichteten Empfängerregeln. Änderungen hier gelten für diesen Abschluss, nicht als neue persönliche Vorgaben. **Vorgaben ändern** öffnet die persönlichen Einstellungen separat.

| Option | Wirkung und Grenzen |
| --- | --- |
| **In deinem Outlook-Kalender eintragen** | Wird nur für eine neue Buchung angeboten, wenn der Kalenderabgleich der organisierenden Person und der Ressourcentyp dies unterstützen. Bei einer Buchung für eine andere Person ist deren Kalender massgebend. Verlangt der Raum den Abgleich, zeigt **Immer** mit Schloss den Grund; Ausschalten ist dann nicht möglich. Beim Bearbeiten entfernt diese Auswahl keinen bestehenden Outlook-Termin. |
| **Bestätigung an dich** | Bestimmt Ihre eigene Bestätigungs- oder Änderungsmail. Ausgeschaltet unterdrückt sie auch direkt an Sie adressierte persönliche Workflow-Mails, nicht aber die Nachrichten an andere eingerichtete Empfänger, etwa die organisierende oder verantwortliche Person. Eingeschaltet können Sie die eigene Mail auch bei ausgeschalteter persönlicher Mailvorgabe anfordern. Eine passende Benachrichtigungsvorlage und eine gültige Mailadresse bleiben erforderlich. Outlook-Einladungen, Gruppen- und Dienstleistermails werden dadurch nicht ausgeschaltet. |
| **Mit ICS-Datei** | Wählt den Kalenderdatei-Anhang der Bestätigungs- beziehungsweise Änderungsmail. Die Option erscheint nur, wenn die ICS-Auswahl für Ihre Installation eingeschaltet ist, und ist ohne **Bestätigung an dich** deaktiviert. Fehlt die Option, gilt weiterhin Ihre persönliche ICS-Vorgabe; das Fehlen allein beweist nicht, dass die Mail keinen Kalenderanhang enthält. |
| **Outlook benachrichtigt** | Erscheint beim Bearbeiten eines bereits verknüpften, über **EWS** abgeglichenen Termins, wenn nur Teilnehmende hinzugefügt oder entfernt werden, die übrigen Outlook-Terminangaben gleich bleiben und mindestens eine bereits eingeladene Person eingeladen bleibt. **Nur die geänderten Personen** ist vorausgewählt: neu hinzugefügte erhalten die Einladung, entfernte die Absage. Mit **Alle N Personen** erhalten auch bereits eingeladene Personen eine Aktualisierung. |

Über **Microsoft Graph** gibt es keine Empfängerwahl: Ändern Sie bei einem bereits verknüpften Termin nur die Teilnehmenden, informiert Exchange die hinzugefügten und entfernten Personen. Die Versandzeile zeigt **Outlook informiert N Personen** und zählt diese Änderungen, nicht alle Teilnehmenden. Bleibt über **EWS** niemand aus der bisherigen Teilnehmendenliste eingeladen, fehlt die Wahl ebenfalls; die Versandzeile zählt die hinzugefügten und entfernten Personen.

Ändern Sie neben der Teilnehmendenliste auch Raum, Beginn, Ende, Titel, organisierende Person, Privatkennzeichnung, Outlook-Erinnerung oder die Ganztagsangabe, steht die Auswahl **Nur die geänderten Personen** nicht zur Verfügung. Die Versandzeile nennt dann gegebenenfalls **Outlook informiert alle N Personen**. Eine zusätzliche ROOMS-Bestätigung und Outlook-Einladungen sind getrennte Nachrichten.

Schalten Sie bei einer neuen Buchung Outlook aus, wird sie beim Erstellen nicht in Outlook eingetragen. Diese Auswahl gilt nur für das Erstellen und wird nicht als dauerhafte Abwahl gespeichert. Die gespeicherte Buchung zeigt bei entsprechend eingerichtetem Kalenderabgleich **Nicht eingetragen**. **In Outlook eintragen** kann die Buchung nachträglich zum Abgleich anmelden, sofern die Voraussetzungen unter **Kalender-Abgleich prüfen und anstossen** erfüllt sind. Auch späteres **Speichern** kann einen Outlook-Termin anlegen: Dann gelten die Synchronisationseinstellungen der organisierenden Person und die Anforderungen des Raums.

### Welche weiteren Nachrichten entstehen?

Bestätigungen, Änderungs- und Annullierungsmails sowie Erinnerungen richten sich nach den eingerichteten Benachrichtigungen und Empfängereinstellungen. Ohne ausdrückliche Anforderung einer eigenen Bestätigung löst nicht jede Feldänderung eine Änderungsmail aus. Eine reine Titeländerung genügt dafür beispielsweise nicht. Auch die Bestuhlungswahl allein ist kein Auslöser. Ändern sich dabei die Gesamtkosten oder weitere relevante Angaben, kann dennoch eine Buchungs-Änderungsmail entstehen. Die Versandzeile ist keine vollständige Vorschau aller Empfänger- und Dienstleistermails; reine Kostenänderungen sind darin nicht zuverlässig berücksichtigt.

Wird die Buchung in den Exchange-Kalender der organisierenden Person übernommen, verarbeitet Exchange die Einladungen gemäss den oben beschriebenen Regeln.

Ohne Übernahme in diesen Kalender veranlasst cordivo für neu hinzugefügte Teilnehmende eine ROOMS-Mail mit Kalenderdatei, sofern die Buchung definitiv ist und die passende Teilnehmenden-Benachrichtigung mit Vorlage eingerichtet ist. Bei einer neuen definitiven Buchung ist dies die Teilnehmendenbestätigung, bei einer Änderung die Teilnehmenden-Änderungsmail. Bei provisorischen Buchungen wird diese Mail nicht allein durch das Hinzufügen versendet. Das Hinzufügen oder Entfernen kann bei definitiven Buchungen auch die allgemeine Buchungs-Änderungsmail auslösen. Prüfen Sie daher die Empfängereinstellungen vor dem Speichern und setzen Sie eine entfernte Person nicht mit einer garantiert zugestellten Absage gleich.

Bei einer Raumkombination werden Benachrichtigungen und Erinnerungen über die Hauptbuchung verarbeitet. Die Raumliste in der Buchungsmail kann die mitgebuchten Räume aufführen. Unterbuchungen erzeugen keine eigenen Buchungsmails, Erinnerungen oder separaten Outlook-Termine.

Ist die Benachrichtigung für Änderungen am selben Tag eingerichtet, verarbeitet PlaceMe bei Erstellen, Annullieren und relevanten Änderungen einer Raumbuchung auch die Mail an die konfigurierten Empfangsadressen, beispielsweise die Rezeption. Sie enthält eine Tabelle der alten und neuen Werte mit markierten Änderungen. Entscheidend ist der noch bevorstehende Belegungsbeginn einschliesslich Vorlaufzeit am aktuellen **UTC-Kalendertag**, nicht allein das lokal angezeigte Buchungsdatum. Bei Änderungen muss zusätzlich der Auslöser für eine Buchungs-Änderungsmail erfüllt sein.

Für Bestuhlung und Equipment richtet die Administration benötigte Mails über die **Buchungsregeln → Mails** und Arbeit vor Ort über die [Auftragsregeln]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Auftraege/_index.md" >}}) ein. Ein Bestuhlungswechsel oder eine Gerätebuchung ist für sich allein weder ein Arbeitsauftrag noch ein Nachweis einer versandten oder zugestellten Nachricht. Prüfen Sie die eingerichteten Auslöser und stimmen Sie kurzfristige Änderungen direkt mit dem zuständigen Team ab.

Bei relevanten Änderungen oder einer Annullierung einer Anlassbuchung kann zusätzlich die eingerichtete Anlass-Änderungsmail entstehen. **Bestätigung an dich** unterdrückt ausgeschaltet beim Speichern nur Ihre eigene Anlassmail, nicht die Nachrichten an die übrigen eingerichteten Empfänger.

Bei eingerichteter Exchange-Synchronisation werden unterstützte Buchungen entsprechend den Einstellungen der organisierenden Person und der Ressource im Kalender erstellt, aktualisiert oder entfernt. Versand und Synchronisation laufen im Hintergrund. Eine gespeicherte Buchung bedeutet nicht, dass die E-Mail bereits zugestellt oder Outlook bereits aktualisiert ist.

**Einchecken** allein löst keine Buchungs-Änderungsmail aus. **Freigeben** und **Terminieren** behandeln das neue Ende als Buchungsänderung. Ein Terminieren während einer automatischen Verlängerung kann zusätzlich die konfigurierte Konfliktbenachrichtigung auslösen. **No-show** löst die eingerichteten Annullierungsreaktionen aus. Erinnerungen richten sich nach dem neuen Buchungsstand, bei einer Annullierung werden ausstehende Erinnerungen und die automatische Verlängerung entfernt.

Einchecken, Freigeben und Terminieren legen nicht allein aufgrund Ihrer persönlichen Kalendereinstellung einen neuen Outlook-Termin an. Eine Kalenderaktualisierung setzt eine bestehende Verknüpfung oder eine Ressource mit verpflichtender Kalendersynchronisation voraus und hängt von den übrigen Synchronisationseinstellungen ab.

## Kalender-Abgleich prüfen und anstossen

Öffnen Sie eine vorhandene Buchung im Panel. Unter dem Titel steht bei Buchungen mit Kalender-Abgleich der Stand für **Outlook**. Auch die vollständige Buchungsseite zeigt ihn an. In der Buchungsliste und im Kalender unter **Buchen** kennzeichnet ein zusätzliches Symbol **Nicht eingetragen**, **Verknüpfung fehlt** oder **Abgleich angehalten**, sofern Sie die vollständigen Buchungsdetails sehen dürfen.

Die Anzeige beschreibt den in ROOMS gespeicherten Verknüpfungs- und Verarbeitungsstand. Sie ist **kein Live-Vergleich** der Kalender. **Abgeglichen** bestätigt insbesondere nicht, dass jeder Serientermin im Raumkalender vorhanden ist oder alle Inhalte übereinstimmen. Fehlt eine Anzeige, ist das ebenfalls kein Nachweis eines erfolgreichen Abgleichs.

{{< bootstrap-table "table table-striped" >}}
| Anzeige | Bedeutung und nächster Schritt |
| --- | --- |
| **Abgeglichen** | ROOMS führt die Buchung als verknüpft. Prüfen Sie bei einer konkreten Abweichung trotzdem den Termin und die Raumbelegung in beiden Systemen. |
| **Wird abgeglichen** | ROOMS hat ausstehende Verarbeitung erkannt. Warten Sie deren Abschluss ab, bevor Sie erneut eingreifen. Die Anzeige verspricht keine Abschlusszeit. |
| **Nicht eingetragen** | ROOMS führt die Buchung nicht als vollständig im zugehörigen Kalender eingetragen. Das allein annulliert eine ansonsten gültige ROOMS-Buchung nicht. Im Panel kann **In Outlook eintragen** angeboten werden. |
| **Verknüpfung fehlt** | Der Termin wurde an Outlook geschickt, die Rückverknüpfung steht aber aus. Änderungen aus Outlook können so nicht zuverlässig übernommen werden. Mit dem globalen Recht **Darf Konfiguration System verwalten** (26) kann im Panel **Erneut verknüpfen** angeboten werden. |
| **Abgleich angehalten** | Der Abgleich für die Buchung oder Serie ist deaktiviert. Änderungen werden nicht regulär weiter abgeglichen. Prüfen Sie beide Stände. Im Panel kann **Abgleich wieder aufnehmen** angeboten werden. Bei einer angehaltenen Serie nennt der Hinweis den Serienbezug. |
{{< /bootstrap-table >}}

### Eintragen, wieder aufnehmen oder erneut verknüpfen

Für diese Aktionen müssen Sie die vollständigen Buchungsdetails sehen dürfen. **Eintragen** und **Abgleich wieder aufnehmen** hängen zusätzlich von der eingerichteten Synchronisation der organisierenden Person und der Ressource ab. Sie werden nur für geeignete, nicht annullierte Buchungen mit noch bevorstehendem Belegungsbeginn einschliesslich Vorlaufzeit angeboten. Ein allgemeines Bearbeitungsrecht ist dafür nicht ausschlaggebend. Unterbuchungen bieten keine unabhängigen Abgleich-Aktionen.

Prüfen Sie vor dem Auslösen die Buchung und bei einer Serie die betroffenen Termine. **Eintragen** und **Abgleich wieder aufnehmen** können die ganze Serie betreffen, auch wenn kein eigener Serienhinweis angezeigt wird. **Erneut verknüpfen** stösst bei einer Serie die Verarbeitung über ihren ersten aktiven Termin an und ist keine isolierte Reparatur des gerade geöffneten Termins. Wählen Sie erst nach dieser Prüfung die angebotene Schaltfläche im Panel. Die Aktion stösst Hintergrundverarbeitung an, nicht den sofortigen Abschluss. Laden Sie die Buchung nach deren Verarbeitung erneut und prüfen Sie den Stand in beiden Kalendern. Bleibt eine Abweichung bestehen oder fehlt eine passende Aktion, ziehen Sie die Administration beziehungsweise den Support bei. Wiederholtes Auslösen ersetzt keine Prüfung der Ursache.

### Gezielt einen Stand übernehmen

Mit **Darf Konfiguration System verwalten** (26) können bei einer verknüpften, nicht gesperrten Outlook-Buchung unter **Weitere Aktionen** im Abschnitt **Abgleich mit Outlook** folgende Aktionen verfügbar sein:

- **Outlook überschreiben:** Der gespeicherte Stand aus cordivo wird nach Outlook übertragen. Diese Aktion steht für Einzelbuchungen zur Verfügung.
- **Cordivo überschreiben:** Der Stand aus Outlook wird nach ROOMS übernommen. Bei einer Serie betrifft die Übernahme die ganze Serie, nicht nur den geöffneten Termin. Die erforderlichen vollständigen Leserechte müssen auch für den ersten aktiven Termin vorliegen.

{{% alert title="Die gewählte Richtung ersetzt Änderungen" color="warning" %}}
Änderungen auf der überschriebenen Seite können verloren gehen. Prüfen Sie vor der Auswahl beide Stände und bei einer Serie alle betroffenen Termine. Speichern Sie gewünschte Feldeingaben zuerst. Nicht gespeicherte Feldeingaben werden nicht als Quelle übernommen. **Outlook überschreiben** verwendet den gespeicherten cordivo-Stand, **Cordivo überschreiben** den Stand aus Outlook. Beim Überschreiben von Outlook können Eingeladene eine Aktualisierung erhalten, wenn sich der Termin ändert.
{{% /alert %}}

Wählen Sie erst danach die passende Richtung, prüfen Sie den Bestätigungsdialog und bestätigen Sie die gleichnamige Aktion. **Abbrechen** löst sie nicht aus. Die Bestätigung beauftragt den Abgleich im Hintergrund. Prüfen Sie nach dessen Abschluss die Buchung, die Einladungen und die tatsächliche Raumbelegung. Die Übernahme eines Standes ist keine Garantie, fehlende Raumtermine einer Serie wiederherzustellen. Weitere Prüfschritte finden Sie unter [Problembehandlung der Kalender-Synchronisation]({{< relref "Betrieb/Synchronisation/Troubleshooting/_index.md" >}}).

### Buchungen nach Abgleich filtern

Mit **Darf Konfiguration System verwalten** (26) finden Sie unter **Übersichten → Filter → Status und Workflow → Abgleich** die Werte **Abgeglichen**, **Wird abgeglichen**, **Verknüpfung fehlt**, **Nicht eingetragen** und **Angehalten**. Wählen Sie beispielsweise die drei Problemstände, kombinieren Sie diese mit einem passenden Zeitraum und speichern oder pinnen Sie die Suche gemäss **Ansichten speichern und teilen**. Der Filter berücksichtigt nur Buchungen mit einem für Sie sichtbaren Abgleichstand. Auch ein ausschliessender Vergleich schliesst Buchungen ohne solchen Stand nicht automatisch ein. Er erweitert keine Leserechte und ist kein entsprechender Ressourcenfilter unter **Buchen**.

Für eine zusätzliche farbliche Kennzeichnung im cordivo-Kalender und in der Buchungsliste kann die Administration eine [Buchungsfarbregel mit der Bedingung Abgleich]({{< relref "3VROOMS-Module/PlaceMe/Farben/_index.md#abgleich-als-bedingung" >}}) einrichten. Die Farbe ersetzt weder den Hinweis noch die Prüfung der Kalender.

## Versionen für eine Supportanfrage angeben

Öffnen Sie am Computer im Kontomenü **Über Cordivo**, auf dem Telefon **Mehr → Über Cordivo**. Das Fenster zeigt **Cordivo**, **Rooms-Server** und unter **Verbunden mit** den verbundenen Server-Host. Mit **Versionen kopieren** übernehmen Sie die verfügbaren Angaben in die Zwischenablage und können sie Ihrer Supportanfrage beifügen. **Kopiert** bestätigt die Übernahme. Ist Kopieren im Browser gesperrt, markieren und kopieren Sie die Angaben selbst.

**–** bei **Rooms-Server** bedeutet, dass keine Serverversion geliefert wurde; im kopierten Text fehlt diese Zeile. Die angezeigte Cordivo-Version finden Sie auch im Kontomenü und am Seitenende, auf dem Telefon am Ende von **Mehr**.

## Standort und weitere Filter verwenden

Die Filter in **Buchen** und **Übersichten** verwenden dieselbe Bedienung. Mit **Filter** fügen Sie Kriterien hinzu. Die verfügbaren Kriterien richten sich nach dem jeweiligen Bereich. Zeitraumvorgaben wie **Heute** wandern mit dem Datum. Getippte Kalenderdaten und im Kalender gewählte Daten bleiben fest. Unter **Buchen** wandern auch relative Texteingaben wie `in 2 Wochen` oder `+3` mit.

Wählen Sie ein aktives Filterfeld, um es zu bearbeiten, oder sein Kreuz, um es zu entfernen. Auf dem Telefon können Sie die Filterzeile seitlich scrollen. Ein weich auslaufender Rand zeigt, dass in dieser Richtung weiterer Filtertext folgt; wischen Sie, um ihn zu lesen. Textsuche, Ergebnisanzahl und die Aktion zum Aktualisieren stehen über den Ergebnissen. Das Kreuz **Suche löschen** im Suchfeld leert nur den Suchtext. **Alle Filter entfernen**, sofern angeboten, entfernt dagegen auch den Suchtext.

### Fehlende Namen und nicht bearbeitbare Filter

Während cordivo einen Filterwert nachlädt, steht **Wird geladen …** anstelle des Namens. **Name nicht geladen** bezeichnet einen fehlgeschlagenen Ladevorgang, nicht zwingend einen gelöschten Eintrag. Ein nicht mehr verfügbarer Wert zeigt seinen noch bekannten Namen mit **(nicht verfügbar)**; ohne bekannten Namen erscheint **Gelöschter Wert (nicht verfügbar)**. Prüfen und ersetzen oder entfernen Sie den Wert bei unerwarteten Ergebnissen. Die Anzeige allein entfernt die Filterbedingung nicht. Geteilte Ansichten speichern die Auswahl, nicht die dazu angezeigten Namen; andere Personen können deshalb eine andere Namensanzeige sehen.

Ein Link kann eine Bedingung enthalten, die sich nicht als einzelnes Filterfeld bearbeiten lässt. cordivo weist darauf hin, wenn ein solcher Filter aktiv ist; Sortieren, Textsuche und Export behalten ihn bei. Lässt sich der Filter nicht anwenden, beachten Sie die Fehlermeldung statt die leere Anzeige als fehlende Buchungen zu deuten. **Gesamten Filter entfernen** entfernt diese nicht bearbeitbare Bedingung, lässt separat angezeigte Kriterien und den Suchtext aber stehen. Das ist von **Alle Filter entfernen** zu unterscheiden. Prüfen Sie danach die verbleibenden Kriterien und Ergebnisse. Solange eine nicht bearbeitbare Bedingung vorhanden ist, lassen sich die Ansicht und ihre Einstellungen nicht speichern; je nach Bedingung ist auch das Hinzufügen weiterer Filter gesperrt.

### Standorte auswählen

Standorte in Suchergebnissen und Buchungen werden als Namen mit Kommas angezeigt, beispielsweise **Bern, Aarbergergasse 20**. Gemeinsame oberste Ebenen der Standorte mit aktiven Ressourcen können entfallen; mindestens die letzte Ebene bleibt sichtbar.

So wählen Sie einen Standort im Filter:

1. Öffnen Sie **Filter → Standort**. Ohne Suchtext zeigt die Auswahl eine Hierarchieebene. Gemeinsame oberste Ebenen der angebotenen Standorte können entfallen.
2. Öffnen Sie mit dem Pfeil neben einem Standort dessen Unterstandorte. Der Pfad über der Auswahl führt zu früheren Ebenen oder **Alle Standorte** zurück. Klicken Sie zum Auswählen auf die Standortzeile, nicht auf den Pfeil. Die Zeile des geöffneten Standorts mit **Alles in …** wählt diesen Standort mitsamt seinen Unterstandorten.
3. Alternativ geben Sie unter **Standort suchen** Teile des Namens, Gebäudes oder Orts ein. Die Suche durchsucht die angebotene Hierarchie unabhängig von der geöffneten Ebene. Alle eingegebenen Wörter müssen im Namen oder im angezeigten übergeordneten Standort passen. Treffer zeigen den Standortnamen und darunter seine Lage; passende Textteile sind fett hervorgehoben. Bei **Suche genauer, um weitere zu sehen.** grenzen Sie den Suchtext weiter ein. Leeren Sie den Suchtext, um zur geöffneten Ebene zurückzukehren.
4. Wählen Sie die gewünschten Standorte, prüfen Sie **ist innerhalb** beziehungsweise **ist nicht innerhalb** und übernehmen Sie die Auswahl mit **Filter**, beim Bearbeiten mit **Aktualisieren**.

**ist innerhalb** umfasst den gewählten Standort und seine Unterstandorte. **ist nicht innerhalb** schliesst diesen gesamten Teilbaum aus. Unterstandorte eines ausgewählten Standorts zeigen ein graues Häkchen und lassen sich nicht zusätzlich einzeln wählen. Soll nur ein Teil davon gelten, entfernen Sie zuerst die Auswahl des übergeordneten Standorts. Die Angaben unter einer Standortzeile nennen die Anzahl der direkt darunterliegenden Standorte und gegebenenfalls die Anzahl ausgewählter Standorte in diesem Teilbaum.

Unter **Übersichten** stammen die Standortvorschläge aus den für Sie sichtbaren Buchungen. Ein bereits gesetzter Standortfilter kann trotzdem seinen Namen anzeigen, wenn Sie dort Ressourcen sehen dürfen, aber keine Buchung sichtbar ist. Das bedeutet nicht, dass dieser Standort auch als neuer Vorschlag angeboten wird oder passende Buchungen vorhanden sind. Bereits ausgewählte Standorte bleiben ohne Suchtext abwählbar, auch wenn die normale Hierarchienavigation sie nicht als Vorschlag erreicht.

Die Filter grenzen nur die für Sie zugänglichen Ergebnisse ein. Eine geteilte Ansicht erteilt keine zusätzlichen Leserechte oder Buchungsrechte.

Unter **Übersichten → Filter → Ressource** wählen Sie konkrete Ressourcen aus der Liste. **ist** beschränkt die Buchungen auf die gewählten Ressourcen; **ist nicht** schliesst sie aus. Sie können mehrere Ressourcen auswählen.

## Ansichten speichern und teilen

1. Stellen Sie Filter, Sortierung und unter **Buchen** die Darstellung **Kalender** oder **Liste** ein. Im Kalender wählen Sie auch die gewünschte Zoomstufe oder eigene Stunden, unter **Übersichten** die Spalten mit Reihenfolge und Breiten. Die Textsuche gehört in beiden Bereichen nicht zur gespeicherten Ansicht. Wählen Sie **Alle Ansichten → Neue Ansicht anlegen**.
2. Geben Sie unter **Name** einen eindeutigen Namen ein und prüfen Sie die Vorschau der Filter und Darstellung.
3. Aktivieren Sie bei Bedarf **Mit anderen teilen**, damit andere die Ansicht auswählen und abonnieren können. Ohne diese Auswahl bleibt sie persönlich. Legen Sie mit **Anpinnen** und **Als Standard verwenden** Ihre persönlichen Vorgaben fest.
4. Entscheiden Sie unter **Buchen**, ob die Ansicht mit **Zeit mitspeichern** auch einen mitwandernden Zeitraum und das Zeitfenster behalten soll. Prüfen Sie die angezeigte Beschreibung und wählen Sie **Speichern**.

**Anpinnen** zeigt die Ansicht als Reiter. **Alle Ansichten** enthält angepinnte, eigene und mit Ihnen geteilte Ansichten und nennt bei geteilten Ansichten die teilende Person. **Als Standard verwenden** bestimmt Ihren persönlichen Standard im jeweiligen Bereich. Ansichten für **Buchen** und **Übersichten** sind getrennt. Eine Kalenderansicht speichert auch die Zoomstufe oder die eingegebenen eigenen Stunden. **Arbeitszeit** verwendet beim Öffnen die Arbeitszeit der jeweils betrachtenden Person, auch in einer geteilten Ansicht. Die seitliche Scrollposition wird nicht mitgespeichert und kennzeichnet die Ansicht nicht als geändert.

Wählen Sie eine geteilte Ansicht aus. Unter **Alle Ansichten → Ansichten verwalten** oder den **Aktionen der Ansicht** können Sie sie mit **Ansicht abonnieren** übernehmen oder Ihre persönlichen Einstellungen ändern. **Als eigene Ansicht speichern** steht in den Aktionen der Ansicht und direkt unter **Alle Ansichten**. **Abo beenden** entfernt Ihr Abonnement, nicht die Ansicht der Eigentümerin oder des Eigentümers. **Aktuelle Ansicht** im Menü verlässt die gespeicherte Ansicht und behält die aktuellen Kriterien.

Nur die Eigentümerin oder der Eigentümer kann die gespeicherte Definition, ihren Namen und ihre Freigabe ändern oder die Ansicht löschen. Änderungen an einer geteilten Definition betreffen auch die Personen, die diese verwenden. **Ansicht löschen** verlangt eine Bestätigung und entfernt eine geteilte Ansicht auch für andere. Speichern Sie für eigene Abweichungen eine eigene Ansicht.

Ein Punkt am Reiter und **Geändert** kennzeichnen Abweichungen an Filtern, Sortierung, unter **Buchen** an der Darstellung und unter **Übersichten** an den Spalten. Die Textsuche zählt in beiden Bereichen nicht dazu. Beim Wechsel zu einer anderen Ansicht erscheint eine Rückfrage für geänderte Filter, Sortierung oder Spalten, nicht allein für ein anderes Layout, eine andere Zoomstufe, Zeit oder Textsuche. Entscheiden Sie, ob Sie die Änderungen verwerfen oder mit einer der angebotenen Speicheraktionen erhalten möchten. Freie Filterkriterien ohne ausgewählte gespeicherte Ansicht können beim Wechsel ohne Rückfrage ersetzt werden. Speichern Sie solche Kriterien vorher, wenn Sie sie behalten möchten.

Die Textsuche bleibt beim Wechseln der Ansicht und bei **Verwerfen** auf der Seite erhalten. Auch ein mit einer älteren Ansicht gespeicherter Suchtext wird beim Öffnen nicht angewendet. Prüfen und leeren Sie bei unerwartet wenigen Ergebnissen das Suchfeld; ein erneutes Speichern der Ansicht sichert diesen Text nicht.

### Eine Ansicht speichern oder verwerfen {#eine-ansicht-unter-buchen-speichern-oder-verwerfen}

Am Computer stehen die Filter in **Buchen** und **Übersichten** direkt unter den Ansichtsreitern in einem eigenen Bereich. An dessen rechtem Ende bleibt **Speichern** an derselben Stelle, auch während der Verarbeitung und der kurzen Bestätigung **Gespeichert**. Unter **Buchen** stehen Tag und Zeitfenster darunter zusammen mit **Kalender / Plan / Liste**, Spanne und Sortierung. Die Textsuche steht bei den Ergebnissen.

**Geändert: Filter**, **Sortierung**, unter **Buchen** auch **Darstellung** oder unter **Übersichten** **Spalten** nennt die Abweichungen von der gewählten Ansicht. Zoom und Spanne gehören gemeinsam zur **Darstellung**. Bei wenig Platz steht nur **Geändert**; der Hinweis beim Zeigen darauf nennt die Bereiche. Tag, Zeitfenster und Textsuche kennzeichnen die Ansicht nicht als geändert.

- Bei einer geänderten eigenen Ansicht aktualisiert **Speichern** deren Filter und Sortierung, unter **Buchen** auch die Darstellung, unter **Übersichten** die Spalten mit Reihenfolge und Breiten. Die aktuell gewählte Zeit wird dabei nicht in die Ansicht übernommen; beachten Sie **Zeit in einer Ansicht unter Buchen**.
- Ohne ausgewählte Ansicht oder nach einer Änderung an der Ansicht einer anderen Person öffnet **Speichern** das Fenster **Neue Ansicht**. Die fremde Definition bleibt unverändert. Ist nichts Speicherbares geändert, ist die Schaltfläche deaktiviert.
- **Verwerfen** stellt Filter und Sortierung der gewählten Ansicht wieder her, unter **Buchen** auch die Darstellung, unter **Übersichten** die Spalten mit Reihenfolge und Breiten. Aktueller Tag, Zeitfenster und Textsuche bleiben erhalten. Wird nur eine Spaltenänderung verworfen, bleibt auch die aktuelle Ergebnisseite erhalten.
- Für eine Kopie Ihrer eigenen Ansicht verwenden Sie die **Aktionen der Ansicht → Als neue Ansicht speichern**. Bei einer Ansicht einer anderen Person finden Sie **Als eigene Ansicht speichern** auch direkt unter **Alle Ansichten**.

Auf dem Telefon bleibt das Speichersymbol rechts neben den seitlich scrollbar angeordneten Filtern stehen. Es öffnet einen kleinen Bereich mit den geänderten Bestandteilen sowie **Speichern** und **Verwerfen**. Die beschriebenen Speicherregeln gelten auch dort. **Zeit mitspeichern** wählen Sie ausdrücklich im Ansichtsfenster, nicht mit der gewöhnlichen Speicheraktion.

### Zeit in einer Ansicht unter Buchen

**Zeit mitspeichern** ist bei einer neuen Ansicht ausgeschaltet. Ohne gespeicherte Zeit verwendet sie beim Öffnen die aktuelle Vorgabe **Heute** und **Jetzt** mit der oben beschriebenen Abendregel. Mit eingeschaltetem Schalter speichert sie einen mitwandernden Tag oder Zeitraum und feste Uhrzeiten, **Jetzt** oder **Ganzer Tag** samt benötigter Dauer. **Jetzt** setzt das Fenster beim Öffnen anhand der Uhr neu. Feste Kalenderdaten lassen sich nicht in einer Ansicht speichern. Der deaktivierte Schalter erklärt den Grund. Die Zeitzone wird ebenfalls nicht in der Ansicht gespeichert.

Eine Änderung von Tag, Zeitfenster, Dauer oder Zeitzone zählt nicht als ungespeicherte Ansichtsänderung. **Speichern** aktualisiert die übrige Definition und lässt die bisher gespeicherte Zeit bestehen. Um diese zu ersetzen, öffnen Sie **Ansicht bearbeiten** und wählen **Durch die gewählte Zeit ersetzen: …** beziehungsweise aktivieren **Zeit mitspeichern**. Prüfen Sie vor dem Speichern die Zeitbeschreibung. Die aktuell auf der Seite gewählte Zeit bleibt dabei erhalten.
