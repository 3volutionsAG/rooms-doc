---
title: "Personen und eigenes Profil in cordivo verwalten"
linkTitle: "Personen und Profil"
weight: 10
description: 'Personen suchen, Angaben und persönliche Vorgaben speichern sowie Personen anlegen, deaktivieren und aktivieren'
---

In cordivo öffnen Sie Ihr eigenes Profil und die Personenverwaltung auf derselben Art von Seite. Ihre Rechte bestimmen, welche Angaben Sie sehen und ändern können. Die Personenverwaltung ist von der [Personenverwaltung in der klassischen ROOMS-Oberfläche]({{< relref "3VROOMS/Einstellungen/Personen/_index.md" >}}) zu unterscheiden.

## Wo finde ich mein Profil?

Öffnen Sie am Computer das Kontomenü über Ihr Profilbild und wählen Sie **Profil**. Auf dem Telefon wählen Sie **Mehr → Profil**. Es öffnet sich **Dein Profil**. Für die eigenen Angaben einer aktiven Person sind weder ein Personenverwaltungsrecht noch das Einstellungsrecht erforderlich.

Nicht bearbeitbare, ausgefüllte Angaben stehen unter **Ändert die Administration**, auf breiten Bildschirmen rechts, sonst unter dem Formular. Dazu gehören je nach Rechten beispielsweise Organisation und Standardkostenträger. Dort sehen Sie auch Ihre Gruppen; sie lassen sich auf dieser Seite nicht ändern. Für **Abgleich** und die dazugehörige Exchange-Adresse benötigen Sie auch im eigenen Profil das passende Personenänderungsrecht; siehe **Kalender und Outlook** weiter unten.

Die E-Mail-Adresse ist im eigenen Profil bearbeitbar. Übernimmt Ihre Organisation Name und E-Mail-Adresse bei der Anmeldung aus einem Verzeichnis, kann die nächste Anmeldung eine eigene Änderung ersetzen. Lassen Sie in diesem Fall die zugrunde liegenden Kontodaten durch Ihre Administration ändern.

## Voraussetzung für die Personenverwaltung

Für **Einstellungen → Personen** benötigen Sie **Darf Sektion 'Einstellungen' nutzen** (105) und mindestens eines der folgenden globalen Rechte:

{{< bootstrap-table "table table-striped" >}}
| Recht | Wirkung in cordivo |
| --- | --- |
| **Darf Personen sehen** (88) | Personen auflisten und ihre sichtbaren Angaben lesen. |
| **Darf Personen editieren (intern)** (63) | Aktive interne Personen bearbeiten; erlaubt auch das Lesen der Personenliste. |
| **Darf Personen editieren (extern)** (64) | Aktive externe Personen bearbeiten; erlaubt auch das Lesen der Personenliste. |
| **Darf Personen erstellen** (1) | Neue Personen anlegen, inaktive Personen bearbeiten sowie Personen deaktivieren und aktivieren; erlaubt auch das Lesen der Personenliste. Zum Bearbeiten einer aktiven anderen Person ist weiterhin das passende interne oder externe Änderungsrecht nötig. |
{{< /bootstrap-table >}}

Für die Zuordnung einer Organisation und den Standardkostenträger gelten zusätzliche Rechte: **Darf Firmen mit Personen verwalten** (65) beziehungsweise **Darf Kostenträger anpassen** (82). Auch die Verwaltungsrechte für interne und externe Firmen können eine Organisationszuordnung erlauben; die ausgewählte Organisation wird beim Speichern geprüft. Die Administration vergibt die Rechte unter [Rollen und Rechte]({{< relref "3VROOMS/Einstellungen/Sicherheitsdaten/Rollen/RechteVerwalten/_index.md" >}}).

## Eine Person finden und die Liste exportieren

1. Öffnen Sie **Einstellungen → Personen**.
2. Wählen Sie eine Ansicht: **Mitarbeitende**, **Externe**, **Inaktive** oder **Ohne Organisation**. Ohne eigene Standardansicht beginnt die Liste mit **Mitarbeitende**. Diese Ansicht filtert nach internen Personen, nicht zusätzlich nach aktivem Status. Ergänzen Sie bei Bedarf den Filter **Status**.
3. Nutzen Sie die Suche für Vorname, Nachname, E-Mail, Telefon, Mobile oder externe ID. Mit **+ Filter** schränken Sie die Treffer beispielsweise nach Status, Sprache oder Organisation ein. **Organisation ist innerhalb** schliesst untergeordnete Organisationen ein.
4. Öffnen Sie die Person über ihren Namen oder ihre Zeile. Über **Personen** oberhalb der geöffneten Seite kehren Sie zur Liste mit derselben Ansicht, denselben Filtern, derselben Suche und Seite zurück.

Am Computer zeigt die Tabelle zunächst **Name**, **Organisation**, **E-Mail**, **Telefon** und **Status**. Über die Spaltenauswahl ergänzen und ordnen Sie weitere Angaben. **Name** zeigt Vorname und Nachname, sortiert aber nach Nachname und danach Vorname. Auf dem Telefon zeigt die Liste kompakte Zeilen mit Name und Organisation; inaktive Personen sind gekennzeichnet.

Die Liste verwendet das [Ansichtskonzept von cordivo]({{< relref "3VROOMS-Module/PlaceMe/_index.md#ansichten-speichern-und-teilen" >}}). Eigene Personenansichten sind von Buchungsansichten getrennt. Speichern Sie eine angepasste Auswahl als eigene Ansicht, wenn Sie sie wiederverwenden möchten.

**CSV exportieren** exportiert die passenden Treffer in der gewählten Sortierung und mit den ausgewählten Spalten, nicht nur die gerade sichtbare Seite. Personenlisten enthalten persönliche Daten. Speichern und teilen Sie einen Export nur gemäss den Datenschutzvorgaben Ihrer Organisation.

## Angaben ändern und speichern

1. Öffnen Sie Ihr **Profil** oder die gewünschte Person unter **Einstellungen → Personen**.
2. Ändern Sie die zugänglichen Felder. Das Verzeichnis auf breiten Bildschirmen führt zu den einzelnen Abschnitten. Ein Schloss erklärt, wer eine gesperrte Angabe ändern darf. Ohne Änderungsrecht erscheinen die verfügbaren ausgefüllten Angaben als Text.
3. Prüfen Sie die Leiste **Geändert: …** am unteren Rand und wählen Sie **Speichern**. Die Seite speichert nicht automatisch. Fehlende Pflichtangaben oder ungültige Werte werden am betroffenen Feld angezeigt.
4. Warten Sie auf **Gespeichert**. Bleibt danach **Geändert: …** sichtbar, sind weitere Eingaben noch offen und müssen ebenfalls gespeichert werden.

**Verwerfen** nimmt die noch nicht gespeicherten Eingaben zurück, nicht bereits gespeicherte Änderungen. Beim Verlassen innerhalb von cordivo fragt die Seite bei offenen Änderungen nach; **Weiter bearbeiten** behält sie. Speichern Sie vor dem Neuladen oder Schliessen des Browsers und verlassen Sie sich nicht auf eine Wiederherstellung des Entwurfs.

### Wenn jemand gleichzeitig speichert

Änderungen an unterschiedlichen Feldern kann die Seite zusammenführen und speichern. Wurde dasselbe Feld unterschiedlich geändert, erscheint **Inzwischen von jemand anderem gespeichert** und am Feld **Gespeichert ist: …**. Prüfen Sie beide Werte. **Übernehmen** setzt den angezeigten gespeicherten Wert in Ihren Entwurf; möchten Sie stattdessen Ihren Wert verwenden, prüfen beziehungsweise bearbeiten Sie ihn und speichern Sie erneut bewusst.

Bei einem Konflikt in **Mitteilungen** übernimmt **Übernehmen** die gespeicherten Einstellungen der betreffenden Ressourcenart zusammen, nicht nur einen einzelnen Schalter. Prüfen Sie deshalb auch Mail, Erinnerung und **In Outlook** dieser Zeile vor dem nächsten Speichern.

## Persönliche Vorgaben einstellen

{{< bootstrap-table "table table-striped" >}}
| Abschnitt | Angaben und Bedeutung |
| --- | --- |
| **Person** und **Kontakt** | Unter anderem Name, Initialen, Funktion, E-Mail, Mobile und Adresse. Die Telefonnummer setzt eine Organisationszuordnung voraus. |
| **Organisation** | Organisation, Standardkostenträger, Personalnummer und externe ID. Kostenträger mit Anteilen bleiben hier schreibgeschützt; ändern Sie die Aufteilung in der klassischen ROOMS-Oberfläche. |
| **Buchen** | **Standardstandorte** und **Personen** als persönliche Vorgaben für **Buchen** und **Jetzt frei**. Eine eigene Suchauswahl oder gespeicherte Ansicht kann andere Kriterien vorgeben. Die Vorgaben erweitern keine Buchungsrechte. |
| **Kalender und Outlook** | **Arbeitszeit** und **Wochenbeginn** für die Kalenderdarstellung sowie die zugänglichen Outlook-Einstellungen. Die Arbeitszeit wird in ganzen Stunden gewählt; **Übliche Zeit** verwendet die angezeigte Organisationsvorgabe. Sie ist keine Öffnungszeit der Ressource. |
| **Mitteilungen** | Persönliche Mail-, Erinnerungs- und Outlook-Auswahl je buchbarer Ressourcenart. |
| **Sprache und Region** | Sprache, Zeitzone und Format für Datum und Zeit. **Wie die Sprache** verwendet das zur Sprache passende Format. |
{{< /bootstrap-table >}}

Diese persönlichen Angaben werden auch von der klassischen ROOMS-Oberfläche verwendet. Prüfen Sie nach dem Speichern die betroffene Suche oder Kalenderansicht; ihre eigene Auswahl wird dadurch nicht pauschal zurückgesetzt.

### Kalender und Outlook

Mit dem passenden Personenänderungsrecht wählen Sie unter **Abgleich** die Art des Outlook-Abgleichs und ergänzen bei einer Exchange-Anbindung über EWS die dazugehörige Adresse. Das gilt auch für die eigene Person, sowohl unter **Profil** als auch unter **Einstellungen → Personen**. Für aktive interne Personen ist **Darf Personen editieren (intern)** (63), für aktive externe Personen **Darf Personen editieren (extern)** (64) erforderlich. Die Berechtigung, die eigenen allgemeinen Profilangaben zu ändern, genügt dafür nicht. Speichern Sie die Auswahl ausdrücklich.

Bei eingerichtetem Abgleich erscheinen **Eigene Buchungen in Outlook eintragen** und **Mail an mich, wenn der Abgleich nicht klappt**; bei einer anderen Person sind die Beschriftungen entsprechend angepasst. Unter **Mitteilungen** legt **In Outlook** die Auswahl je Ressourcenart fest. Ohne Abgleich fehlen diese Outlook-Schalter. Die Einrichtung ist unter [Synchronisation auf einer Person aktivieren]({{< relref "Betrieb/Synchronisation/Rooms/SyncAufPersonAktivieren/_index.md" >}}) beschrieben.

Bei Microsoft 365 bezieht sich die Verbindungskarte auf den gespeicherten Abgleich, nicht auf eine noch ungespeicherte Auswahl. Verlangt Ihre Organisation eine persönliche Freigabe, speichern Sie zuerst alle offenen Änderungen und warten Sie, bis der Speichervorgang abgeschlossen ist. Ist die persönliche Verbindung noch nicht hergestellt, erscheint **Verbinden** erst, wenn keine Änderung offen ist und kein Speichervorgang läuft; bis dahin fordert die Karte zum Speichern auf. Wählen Sie anschliessend im eigenen Profil **Verbinden** und schliessen Sie die Anmeldung beziehungsweise Freigabe bei Microsoft ab. Die Aktion führt aus cordivo zu Microsoft.

**Trennen** beendet diese persönliche Verbindung unmittelbar; dafür müssen Sie nicht erst **Speichern** wählen. Ohne Verbindung fehlt der benötigte Kalenderzugriff. Trennen Sie nur bewusst und prüfen Sie danach den Verbindungsstand.

Verwaltet die Organisation den Zugriff zentral, steht die persönliche Verbindungsaktion nicht zur Verfügung. Bei **Nicht mit Microsoft 365 verbunden** prüft die berechtigte Administration, ob die Microsoft-365-Freigabe das betroffene Postfach einschliesst. Ohne die entsprechenden Berechtigungen wenden Sie sich an die Administration. Die Karte ist kein Nachweis, dass jede einzelne Buchung bereits erfolgreich abgeglichen wurde; prüfen Sie dafür den [Abgleichstand der Buchung]({{< relref "3VROOMS-Module/PlaceMe/_index.md#kalender-abgleich-prüfen-und-anstossen" >}}).

### Mitteilungen

Die Zeilen beziehen sich auf die Ressourcenarten, die die Person buchen darf, einschliesslich eigener Ressourcenarten. Pro Zeile wählen Sie **Mail**, **Erinnerung** mit dem gewünschten Vorlauf oder **Keine** und, bei eingerichtetem Abgleich, **In Outlook**. Speichern Sie diese Auswahl mit der Leiste am Seitenende.

Die persönlichen Einstellungen ersetzen weder die eingerichteten Benachrichtigungsvorlagen noch die Voraussetzungen der jeweiligen Buchung. Eine aktivierte Mail oder Erinnerung ist keine Zustellgarantie. Bei einer nur lesbaren anderen Person kann der Abschnitt fehlen, obwohl Einstellungen gespeichert sind; lassen Sie diese bei Bedarf durch eine berechtigte Administration prüfen.

## Eine neue Person anlegen

1. Öffnen Sie **Einstellungen → Personen** und wählen Sie **Neue Person**. Erforderlich ist **Darf Personen erstellen** (1).
2. Geben Sie **Vorname**, **Nachname** und **Sprache** an. Ergänzen Sie bei Bedarf **E-Mail** und, wenn angeboten und erlaubt, **Organisation**.
3. Prüfen Sie die Angaben und wählen Sie **Anlegen**. Gruppen, Kostenträger und Einstellungen stammen aus der Vorlage für neue Personen; ohne angegebene Personalnummer wird eine erzeugt.
4. Prüfen Sie die anschliessend geöffnete Personenseite und ergänzen Sie die zugänglichen Angaben. Speichern Sie weitere Änderungen ausdrücklich.

Das Anlegen einer Person richtet auf dieser Seite keine Anmeldung mit Passwort oder sonstige Zugangsmittel ein. Verwenden Sie für die Zugangsverwaltung die dafür vorgesehenen Funktionen der klassischen ROOMS-Oberfläche.

## Deaktivieren und wieder aktivieren

{{% alert title="Deaktivieren annulliert keine Buchungen" color="warning" %}}
Die Person kann cordivo nach dem Deaktivieren nicht mehr nutzen. Ihre Buchungen bleiben unverändert. Prüfen und bearbeiten Sie weiterzuführende oder nicht mehr benötigte Buchungen separat; deaktivieren Sie die Person nicht als Ersatz für deren Annullierung.
{{% /alert %}}

Mit **Darf Personen erstellen** (1) und dem Änderungsrecht für die aktive Person öffnen Sie deren Seite aus der Personenliste und wählen im Menü **Mehr → Deaktivieren**. Lesen Sie die Rückfrage und bestätigen Sie **Deaktivieren** oder wählen Sie **Aktiv lassen**. Die Aktion speichert den Aktivstatus separat; andere offene Feldeingaben sind damit nicht gespeichert.

Zum Wiederaktivieren öffnen Sie die Person über die Ansicht **Inaktive** und wählen **Mehr → Aktivieren**. Diese Aktion wird ohne weitere Rückfrage gespeichert. Inaktive Personen können nur mit **Darf Personen erstellen** (1) bearbeitet werden. Die Personenverwaltung in cordivo bietet keine Löschaktion.

## Wenn sich eine Änderung nicht speichern lässt

- **Fehler am Feld:** Ergänzen oder korrigieren Sie den genannten Wert. Auch bestehende ungültige E-Mail- oder unvollständige Adressangaben können das Speichern einer anderen Änderung verhindern; lassen Sie diese Angaben bei Bedarf durch die Administration bereinigen.
- **Diese Änderung darfst du nicht speichern:** Prüfen Sie, ob die erforderlichen Rechte weiterhin bestehen und ob die Person inzwischen deaktiviert wurde.
- **Keine Verbindung:** Prüfen Sie die Verbindung und den gespeicherten Personenstand, bevor Sie den Vorgang wiederholen. Ein fehlgeschlagener Hinweis ist kein Beleg, dass noch nichts gespeichert wurde.

Für Logins, Passwort, PIN, Türzugang, Stellvertretungen, Gruppen- und Rollenzuordnungen sowie weitere hier nicht angebotene Personenfunktionen verwenden Sie die klassische ROOMS-Oberfläche. Ein sichtbarer Gruppenname im Profil ist keine Bearbeitungsfunktion.
