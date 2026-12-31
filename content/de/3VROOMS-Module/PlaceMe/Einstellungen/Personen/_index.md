---
title: "Personen und eigenes Profil in cordivo verwalten"
linkTitle: "Personen und Profil"
weight: 10
description: 'Personen suchen, Angaben und persönliche Vorgaben speichern sowie Personen anlegen, deaktivieren und aktivieren'
---

In cordivo öffnen Sie Ihr eigenes Profil und die Personenverwaltung auf derselben Art von Seite. Ihre Rechte bestimmen, welche Angaben Sie sehen und ändern können. Die Personenverwaltung ist von der [Personenverwaltung in der klassischen ROOMS-Oberfläche]({{< relref "3VROOMS/Einstellungen/Personen/_index.md" >}}) zu unterscheiden.

Die klassische Oberfläche zeigt die gemeinsamen Personen- und Profilangaben schreibgeschützt. **In Cordivo öffnen** führt zur betreffenden Person beziehungsweise zum eigenen **Profil**, auch ohne Personenverwaltungsrecht für das eigene Profil. Speichern Sie noch offene klassische Eingaben vor dem Wechsel. Klassische Zusatzfunktionen bleiben dort verfügbar; das Speichern einer solchen Angabe übernimmt keine Änderungen an den schreibgeschützten gemeinsamen Feldern.

## Wo finde ich mein Profil?

Öffnen Sie am Computer das Kontomenü über Ihr Profilbild und wählen Sie **Profil**. Auf dem Telefon wählen Sie **Mehr → Profil**. Es öffnet sich **Dein Profil**. Für die eigenen Angaben einer aktiven Person sind weder ein Personenverwaltungsrecht noch das Einstellungsrecht erforderlich.

Nicht bearbeitbare, ausgefüllte Angaben stehen unter **Ändert die Administration**, auf breiten Bildschirmen rechts, sonst unter dem Formular. Dazu gehören je nach Rechten beispielsweise Organisation und Standardkostenträger. Dort sehen Sie auch Ihre Gruppen; sie lassen sich auf dieser Seite nicht ändern. Für **Abgleich** und die dazugehörige Exchange-Adresse benötigen Sie auch im eigenen Profil das passende Personenänderungsrecht; siehe **Kalender und Outlook** weiter unten.

Die E-Mail-Adresse ist im eigenen Profil bearbeitbar. Übernimmt Ihre Organisation Name und E-Mail-Adresse bei der Anmeldung aus einem Verzeichnis, kann die nächste Anmeldung eine eigene Änderung ersetzen. Lassen Sie in diesem Fall die zugrunde liegenden Kontodaten durch Ihre Administration ändern.

Bei [SCIM-Provisionierung]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Integrationen/_index.md#personen-und-gruppen-provisionieren" >}}) führt das Verzeichnis die übertragenen Angaben. Eine lokale Änderung kann beim nächsten Übertragen ersetzt werden, auch wenn das Feld bearbeitbar ist. Lassen Sie solche Korrekturen im Verzeichnis vornehmen. Die **externe ID** setzt das passende Personenänderungsrecht voraus; die eigene Profilbearbeitung allein genügt nicht. Solange importierte Gruppenmitgliedschaften bestehen, lässt sie sich nicht leeren; diese Mitgliedschaften muss zuerst das führende Verzeichnis beenden.

## Voraussetzung für die Personenverwaltung

Für **Einstellungen → Personen** benötigen Sie **Darf Sektion 'Einstellungen' nutzen** (105) und mindestens eines der folgenden globalen Rechte:

{{< bootstrap-table "table table-striped" >}}
| Recht | Wirkung in cordivo |
| --- | --- |
| **Darf Personen sehen** (88) | Personen auflisten und ihre sichtbaren Angaben lesen. |
| **Darf Personen editieren (intern)** (63) | Aktive interne Personen bearbeiten; erlaubt auch das Lesen der Personenliste. |
| **Darf Personen editieren (extern)** (64) | Aktive externe Personen bearbeiten; erlaubt auch das Lesen der Personenliste. |
| **Darf Personen erstellen** (1) | Neue Personen anlegen, inaktive Personen bearbeiten sowie Personen deaktivieren und aktivieren; erlaubt auch das Lesen der Personenliste. Zum Bearbeiten einer aktiven Person ist in der Personenverwaltung weiterhin das passende interne oder externe Änderungsrecht nötig. |
{{< /bootstrap-table >}}

Unter **Einstellungen → Personen** gelten diese Verwaltungsrechte auch für Ihre eigene Person. Das Öffnen Ihres eigenen Datensatzes gibt dort keine zusätzlichen Änderungsmöglichkeiten. Für Ihre selbst bearbeitbaren persönlichen Angaben verwenden Sie **Profil**, wenn Ihnen das passende Verwaltungsrecht fehlt.

Für die Zuordnung einer Organisation und den Standardkostenträger gelten zusätzliche Rechte: **Darf Firmen mit Personen verwalten** (65) beziehungsweise **Darf Kostenträger anpassen** (82). Auch die Verwaltungsrechte für interne und externe Firmen können eine Organisationszuordnung erlauben; die ausgewählte Organisation wird beim Speichern geprüft. Die Administration vergibt die Rechte unter [Rollen und Rechte]({{< relref "3VROOMS/Einstellungen/Sicherheitsdaten/Rollen/RechteVerwalten/_index.md" >}}).

## Eine Person finden und die Liste exportieren

Die Stammdaten einer Firma oder Abteilung pflegen Sie unter [**Menschen → Organisationen**]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Organisationen/_index.md" >}}). Deren Personenabschnitt und der Abschnitt **Organisationen** der administrativen Personenseite erlauben mit den passenden Rechten dieselben Zugehörigkeitsaktionen.

1. Öffnen Sie **Einstellungen → Personen**.
2. Wählen Sie eine Ansicht: **Mitarbeitende**, **Externe**, **Inaktive** oder **Ohne Organisation**. Ohne eigene Standardansicht beginnt die Liste mit **Mitarbeitende**. Diese Ansicht filtert nach internen Personen, nicht zusätzlich nach aktivem Status. Ergänzen Sie bei Bedarf den Filter **Status**.
3. Nutzen Sie die Suche für Vorname, Nachname, E-Mail, Telefon, Mobile oder externe ID. Mit **+ Filter** schränken Sie die Treffer beispielsweise nach Status, Sprache, Organisation oder **Gruppen** ein. **Organisation ist innerhalb** schliesst untergeordnete Organisationen ein.
4. Öffnen Sie die Person über ihren Namen oder ihre Zeile. Über **Personen** oberhalb der geöffneten Seite kehren Sie zur Liste mit derselben Ansicht, denselben Filtern, derselben Suche und Seite zurück.

Am Computer zeigt die Tabelle zunächst **Name**, **Organisation**, **E-Mail**, **Telefon** und **Status**. Über die Spaltenauswahl ergänzen und ordnen Sie weitere Angaben. **Name** zeigt **Vorname Nachname** und sortiert nach diesem angezeigten Namen. Die Personenauswahl in anderen Formularen behält dagegen ihre Sortierung nach Nachname. Auf dem Telefon zeigt die Liste kompakte Zeilen mit Name und Organisation; inaktive Personen sind gekennzeichnet.

**Organisation** nennt in der Liste und im CSV-Export alle aktuellen Organisationen einer Person, getrennt durch **·**. Frühere oder erst künftige Zugehörigkeiten gehören nicht zu dieser Anzeige. Die Überschrift der geöffneten Personenseite und ihr einzelnes Organisationsfeld beziehen sich dagegen auf die erste aktuelle Organisation. Mit den unten genannten Zugehörigkeitsrechten ersetzt **Organisationen** dieses einzelne Feld und zeigt die vollständigen Zeiträume.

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
| **Person** und **Kontakt** | Unter anderem Name, Initialen, Funktion, E-Mail, Mobile und Adresse. Die Teile der persönlichen Adresse sind einzeln optional; beispielsweise darf nur der Ort ausgefüllt sein. Die Telefonnummer setzt eine Organisationszuordnung voraus. |
| **Organisation** | Organisation, Standardkostenträger, Personalnummer und externe ID. Kostenträger mit Anteilen bleiben hier schreibgeschützt; die Aufteilung lässt sich in cordivo nicht ändern. |
| **Buchen** | **Standardstandorte** und **Personen** als persönliche Suchvorgaben, **Personenzahl aus den Teilnehmenden übernehmen** und **Dauer beim Schnellbuchen**. Eine eigene Suchauswahl oder gespeicherte Ansicht kann andere Kriterien vorgeben. Die Vorgaben erweitern keine Buchungsrechte. |
| **Kalender und Outlook** | **Arbeitszeit** und **Wochenbeginn** für die Kalenderdarstellung sowie die zugänglichen Outlook-Einstellungen. Die Arbeitszeit wird in ganzen Stunden gewählt; **Übliche Zeit** verwendet die angezeigte Organisationsvorgabe. Sie ist keine Öffnungszeit der Ressource. |
| **Mitteilungen** | Persönliche Mail-, Erinnerungs- und Outlook-Auswahl je buchbarer Ressourcenart sowie **Erinnerung vor dem Ende einer Serie**. |
| **Sprache und Region** | Sprache, Zeitzone und Format für Datum und Zeit. **Wie die Sprache** verwendet das zur Sprache passende Format. |
{{< /bootstrap-table >}}

Diese persönlichen Angaben werden auch von der klassischen ROOMS-Oberfläche verwendet. Prüfen Sie nach dem Speichern die betroffene Suche oder Kalenderansicht; ihre eigene Auswahl wird dadurch nicht pauschal zurückgesetzt.

### Weitere Angaben

Unter **Weitere Angaben** erscheinen die für Sie sichtbaren eigenen Personenfelder in der Reihenfolge der Einstellungen. Das gilt auch im eigenen Profil. Aktive Felder mit dem Anzeigeort **Formular** können Sie bearbeiten, wenn Sie sowohl die Person als auch das Feld ändern dürfen. Ein Feldrecht allein ersetzt das Personenänderungsrecht nicht; im eigenen aktiven Profil gilt die eigene Bearbeitungsmöglichkeit zusammen mit dem Feldzugriff.

Ausgefüllte Felder mit dem Anzeigeort **Details** bleiben auch nach dem Zurückziehen sichtbar, soweit Ihre Leserechte dies erlauben. Reine Detailfelder sind schreibgeschützt. Ohne Änderungsrecht zeigt die Seite die sichtbaren ausgefüllten Werte als Text. Fehlt eine erwartete Angabe, lassen Sie Anzeigeort und **Sichtbar für** durch die Administration prüfen.

Ändern Sie die zugänglichen Werte und wählen Sie **Speichern**. **Text** und **Langer Text** erlauben höchstens **4000 Zeichen**, bei einer engeren Feldvorgabe entsprechend weniger. Pflichtangaben und Formatfehler stehen am Feld; kürzen Sie einen zu langen Text vor dem erneuten Speichern. Bei einem **Ja/Nein**-Pflichtfeld zählt auch **Nein** als Antwort. Bei gleichzeitigen Änderungen gilt die oben beschriebene Konfliktbehandlung je Feld. Die Definitionen verwaltet die berechtigte Administration unter [**Einstellungen → System → Felder → Personen**]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Felder/_index.md#personenfelder-einrichten" >}}).

### Buchen

**Personenzahl aus den Teilnehmenden übernehmen** steuert, ob das Buchungsformular beim Ändern der Teilnehmendenliste die Personenzahl anpasst. Ist die Auswahl ausgeschaltet, bleibt die Personenzahl dabei unverändert; prüfen und erfassen Sie sie selbst. Die Einstellung richtet sich nach der Person, die das Formular bedient, nicht nach einer abweichenden organisierenden Person.

**Dauer beim Schnellbuchen** ist die persönliche Vorgabe für Schnellbuchungen über Türschild, Apps und Outlook-Add-in, wenn kein Ende gewählt wird. Wählen Sie eine angebotene Dauer oder **Bis zur nächsten Buchung oder Tagesende**. Die Dauerwahl unter **Jetzt frei** in cordivo ist davon unabhängig.

Beide Einstellungen können Sie im eigenen Profil selbst ändern. Wählen Sie danach **Speichern** und prüfen Sie die Wirkung in einem neu geöffneten Buchungsformular.

### Kalender und Outlook

cordivo speichert die Outlook-Vorgaben, führt aber keinen laufenden Kalenderabgleich aus. **Abgleich testen** prüft den direkten Kalenderzugriff und kann weiterhin einen echten Testeintrag schreiben; ein erfolgreicher Test aktiviert keine automatische Synchronisation.

Mit dem passenden Personenänderungsrecht wählen Sie unter **Abgleich** die Art des Outlook-Abgleichs und ergänzen bei einer Exchange-Anbindung über EWS die dazugehörige Adresse. Das gilt auch für die eigene Person, sowohl unter **Profil** als auch unter **Einstellungen → Personen**. Für aktive interne Personen ist **Darf Personen editieren (intern)** (63), für aktive externe Personen **Darf Personen editieren (extern)** (64) erforderlich. Die Berechtigung, die eigenen allgemeinen Profilangaben zu ändern, genügt dafür nicht. Speichern Sie die Auswahl ausdrücklich.

Bei eingerichtetem Abgleich erscheinen **Eigene Buchungen in Outlook eintragen** und **Mail an mich, wenn der Abgleich nicht klappt**; bei einer anderen Person sind die Beschriftungen entsprechend angepasst. Unter **Mitteilungen** legt **In Outlook** die Auswahl je Ressourcenart fest. Ohne Abgleich fehlen diese Outlook-Schalter. Die Einrichtung ist unter [Synchronisation auf einer Person aktivieren]({{< relref "Betrieb/Synchronisation/Rooms/SyncAufPersonAktivieren/_index.md" >}}) beschrieben.

#### Bei einem Konflikt in Outlook

Diese Auswahl erscheint bei eingerichtetem Abgleich. Sie legt fest, was geschieht, wenn ROOMS eine Änderung aus Outlook nicht übernehmen kann, etwa weil der Raum zur neuen Zeit besetzt ist:

- **Outlook auf den Stand von Cordivo zurücksetzen:** Der Termin in Outlook erhält wieder Zeit und Ort der ROOMS-Buchung.
- **Buchung annullieren:** ROOMS annulliert die Raumbuchung und entfernt den Raum aus dem Outlook-Termin. Die Besprechung bleibt in Outlook bestehen. Die Auswahl bedeutet deshalb nicht, dass der Termin samt Teilnehmenden gelöscht wird.

Zum Ändern benötigen Sie dasselbe Personenänderungsrecht wie für **Abgleich**, auch im eigenen Profil. Ohne dieses Recht ist die Einstellung nur lesbar. Speichern Sie eine Änderung bewusst; beachten Sie die [Folgen für einzelne Termine und Serien]({{< relref "Betrieb/Synchronisation/Troubleshooting/_index.md#serien-raumbuchung-und-besprechung-unterscheiden" >}}).

#### Kommende Buchungen beim Wechsel eintragen

**Kommende Buchungen in Exchange Online eintragen** erscheint direkt unter **Abgleich**, solange Sie den gespeicherten Modus auf **Exchange Online (EWS)** geändert, aber noch nicht gespeichert haben. Die Auswahl veranlasst das einmalige Eintragen der kommenden Buchungen in den neuen Kalender; sie ist kein dauerhaft eingeschalteter Abgleichschalter. Beim Wechsel von **Microsoft 365** ist sie eingeschaltet und gesperrt. Prüfen Sie vor einem Kalenderwechsel mit Ihrer Administration beziehungsweise dem Support die bestehende Einrichtung und speichern Sie anschliessend den Wechsel samt Auswahl.

#### Microsoft 365 verbinden und trennen

Bei Microsoft 365 bezieht sich die Verbindungskarte auf den gespeicherten Abgleich, nicht auf eine noch ungespeicherte Auswahl. Verlangt Ihre Organisation eine persönliche Freigabe, speichern Sie zuerst alle offenen Änderungen und warten Sie, bis der Speichervorgang abgeschlossen ist. Ist die persönliche Verbindung noch nicht hergestellt, erscheint **Verbinden** erst, wenn keine Änderung offen ist und kein Speichervorgang läuft; bis dahin fordert die Karte zum Speichern auf. Wählen Sie anschliessend im eigenen Profil **Verbinden** und schliessen Sie die Anmeldung beziehungsweise Freigabe bei Microsoft ab. Die Aktion führt aus cordivo zu Microsoft.

**Trennen** steht nur im eigenen **Profil** zur Verfügung, nicht auf einer über **Einstellungen → Personen** geöffneten Personenseite, auch wenn Sie dort Ihre eigene Person verwalten. Die Aktion beendet diese persönliche Verbindung unmittelbar; dafür müssen Sie nicht erst **Speichern** wählen. Ohne Verbindung fehlt der benötigte Kalenderzugriff. Trennen Sie nur bewusst und prüfen Sie danach den Verbindungsstand.

Verwaltet die Organisation den Zugriff zentral, steht die persönliche Verbindungsaktion nicht zur Verfügung. Bei **Nicht mit Microsoft 365 verbunden** prüft die berechtigte Administration, ob die Microsoft-365-Freigabe das betroffene Postfach einschliesst. Ohne die entsprechenden Berechtigungen wenden Sie sich an die Administration. Die Karte ist kein Nachweis, dass jede einzelne Buchung bereits erfolgreich abgeglichen wurde; prüfen Sie dafür den [Abgleichstand der Buchung]({{< relref "3VROOMS-Module/PlaceMe/_index.md#kalender-abgleich-prüfen-und-anstossen" >}}).

#### Abgleich testen

Mit **Abgleich testen** prüfen Sie unter **Einstellungen → Personen** den gespeicherten Outlook-Abgleich einer Person, auch der eigenen. Im eigenen **Profil** steht der Test nicht zur Verfügung. Erforderlich ist das Personenänderungsrecht für **Abgleich** und der Zugang zur Personenverwaltung. Der Test erscheint bei vollständig ausgefüllter gespeicherter Konfiguration: E-Mail-Adresse und Abgleichmodus sowie bei EWS die passende Exchange-Adresse. Eine ausgefüllte Konfiguration allein beweist noch keinen Kalenderzugriff.

Der Test schreibt tatsächlich in den Outlook-Kalender der Person: Er legt einen Eintrag **TEST** zehn Jahre in der Zukunft an, ändert ihn und versucht, ihn wieder zu löschen. Ändern Sie während des Tests weder E-Mail-Adresse noch Abgleichmodus oder Exchange-Adresse.

1. Öffnen Sie unter **Einstellungen → Personen** die gewünschte Person und gehen Sie zu **Kalender und Outlook**.
2. Speichern Sie Änderungen an E-Mail-Adresse, **Abgleich** oder Exchange-Adresse und warten Sie auf den Abschluss. Bei solchen offenen Änderungen ist der Teststart gesperrt; **Speichere zuerst. Der Test prüft den gespeicherten Abgleich.** erklärt den Grund.
3. Wählen Sie **Abgleich testen**. Die Aktion startet den Test sofort, ohne einen weiteren Klick auf **Speichern**. Während **Test läuft** können Sie keinen zweiten Test starten. Sie können die Seite verlassen und später zurückkehren; speichern Sie andere offene Formulareingaben vorher separat.
4. Prüfen Sie das Ergebnis und alle fünf Schritte: **Einstellungen prüfen**, **Testeintrag anlegen**, **Testeintrag ändern**, **Auf die Rückmeldung von Exchange warten** und **Testeintrag löschen**. Die Prüfung kann mehrere Minuten dauern.

Am Testtag zeigt die Seite Ergebnis und Schritte, später die datierte Zusammenfassung **Zuletzt getestet am …**. **Nochmals testen** beziehungsweise **Abgleich testen** startet eine neue Prüfung und ersetzt das bisherige Ergebnis. Starten Sie nach einer Änderung der Einrichtung einen neuen Test, statt sich auf ein älteres Ergebnis zu verlassen.

{{< bootstrap-table "table table-striped" >}}
| Ergebnis oder Hinweis | Was ist zu tun? |
| --- | --- |
| **Der Abgleich ist richtig eingerichtet.** | Alle fünf Testschritte haben geklappt. Das prüft den Zugriff und die Rückmeldung für diesen Testeintrag, nicht die Raumbuchungsregeln oder den Abgleichstand sämtlicher Buchungen. |
| **Der Abgleich funktioniert nur in eine Richtung.** | Die Rückmeldung aus Exchange fehlt. Lassen Sie insbesondere die Erreichbarkeit von ROOMS für Exchange-Rückmeldungen und die Firewall durch die Administration prüfen. |
| **Der Abgleich ist nicht richtig eingerichtet.** | Lesen Sie den gescheiterten Schritt und gegebenenfalls **Meldung von Exchange**. Lassen Sie Adresse, Kalenderberechtigungen, Erreichbarkeit und Abgleichdienst prüfen und testen Sie danach erneut. |
| **Der Test liess sich nicht abschliessen.** | Bei gleichzeitig laufenden Tests ist dies noch kein Nachweis einer falschen Einrichtung. Warten Sie und testen Sie erneut, ohne parallel einen weiteren Test zu starten. |
| **Testeintrag löschen** ist gescheitert | Prüfen Sie in Outlook den angezeigten Tag und löschen Sie einen verbliebenen Eintrag **TEST** von Hand. Prüfen Sie auch nach einem abgebrochenen Test, ob ein Testeintrag zurückgeblieben ist. |
{{< /bootstrap-table >}}

Bleibt die Anzeige unerwartet auf einem alten Ergebnis oder unvollständig stehen, laden Sie die Seite nach dem Speichern offener Eingaben neu und prüfen Sie den Stand erneut. Ziehen Sie bei wiederholtem Scheitern die Administration oder den Support bei.

### Mitteilungen

Die folgenden Schalter speichern persönliche Vorgaben. cordivo versendet weder Mails noch Erinnerungen und verarbeitet keine Outlook-Einträge. Eine gewählte Vorgabe oder eine vorbereitete Mail bestätigt deshalb keinen Versand.

Die Zeilen beziehen sich auf die Ressourcenarten, die die Person buchen darf, einschliesslich eigener Ressourcenarten. Pro Zeile wählen Sie **Mail**, **Erinnerung** mit dem gewünschten Vorlauf oder **Keine** und, bei eingerichtetem Abgleich, **In Outlook**. Speichern Sie diese Auswahl mit der Leiste am Seitenende.

Mit **Erinnerung vor dem Ende einer Serie** wählen Sie, wie viele Tage vor dem Beginn der letzten Buchung eine Erinnerungsmail vorgesehen ist. **Keine** verhindert das erneute Einplanen dieser Serienende-Erinnerung. Sie können die Vorgabe im eigenen Profil selbst ändern und ausdrücklich speichern; sie ist von der Erinnerung vor einer einzelnen Buchung zu unterscheiden. Eine Profiländerung passt bereits eingeplante Erinnerungen nicht automatisch an: Ein zuvor gespeicherter Erinnerungsauftrag kann bestehen bleiben, wird von cordivo aber nicht verschickt. Bei einer erneuten Buchungsänderung wird die Erinnerung anhand der dann geltenden Vorgabe neu geplant, sofern die Voraussetzungen der Buchung und der Benachrichtigung erfüllt sind.

Die persönlichen Einstellungen ersetzen weder die eingerichteten Benachrichtigungsvorlagen noch die Voraussetzungen der jeweiligen Buchung. Eine aktivierte Mail oder Erinnerung ist keine Zustellgarantie. Bei einer nur lesbaren anderen Person kann der Abschnitt fehlen, obwohl Einstellungen gespeichert sind; lassen Sie diese bei Bedarf durch eine berechtigte Administration prüfen.

## Eine neue Person anlegen

1. Öffnen Sie **Einstellungen → Personen** und wählen Sie **Neue Person**. Erforderlich ist **Darf Personen erstellen** (1).
2. Geben Sie **Vorname**, **Nachname** und **Sprache** an. Ergänzen Sie bei Bedarf **E-Mail** und, wenn angeboten und erlaubt, **Organisation**.
3. Ergänzen Sie die angebotenen eigenen Personenfelder. Der Dialog zeigt die aktiven, für Sie sichtbaren **Formular**-Felder in Einstellungsreihenfolge und berücksichtigt die Standardwerte. Prüfen Sie vorbelegte Werte. Leer gelassene Datumsfelder übernehmen beim Anlegen den konfigurierten Standardwert, sofern vorhanden. Nicht mehr angebotene Auswahloptionen werden nicht als Standardwert übernommen.
4. Prüfen Sie die Angaben und wählen Sie **Anlegen**. Bei **Diese Angabe fehlt.** ergänzen Sie das genannte Pflichtfeld; korrigieren Sie Formatfehler direkt am Feld. Gruppen, Kostenträger und Einstellungen stammen aus der Vorlage für neue Personen; ohne angegebene Personalnummer wird eine erzeugt.
5. Prüfen Sie die anschliessend geöffnete Personenseite und ergänzen Sie die zugänglichen Angaben. Speichern Sie weitere Änderungen ausdrücklich.

Das Anlegen einer Person richtet im Anlegedialog keine Anmeldung mit Passwort oder sonstige Zugangsmittel ein. Öffnen Sie danach mit den erforderlichen Rechten **Anmeldungen → Anmeldung hinzufügen** auf der Personenseite.

## Organisationen und Gruppen auf der Personenseite

Diese beiden Verwaltungsabschnitte gehören zur über **Einstellungen → Personen** geöffneten Person, nicht zum eigenen **Profil**. Der Zugang zur Personenliste bleibt Voraussetzung; die Mitgliedschaftsrechte allein öffnen sie nicht.

### Organisationen

Mit **Personen zuordnen** (65; klassisch **Darf Firmen mit Personen verwalten**) und **Interne Organisationen verwalten** (3) beziehungsweise **Externe Organisationen verwalten** (22) erscheint **Organisationen**. Suchen Sie mit **Organisation suchen** oder wählen Sie **Zeitraum → Alle**, **Aktuell**, **Künftig** oder **Früher**. Die Liste zählt Zugehörigkeitszeiträume, nicht nur aktuelle Organisationen.

**Organisation zuordnen** legt einen neuen Zeitraum an. **… → Zeitraum ändern**, **Zugehörigkeit beenden** und **Geplante Zuordnung zurücknehmen** betreffen den gewählten Zeitraum; die Änderungsrechte werden je Organisationsart geprüft. Es gelten dieselben [Datumsgrenzen, Wechselbestätigungen und Importsperren wie auf der Organisationsseite]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Organisationen/_index.md#personen-und-zugehörigkeiten-verwalten" >}}). Diese Aktionen speichern sofort. **Verwerfen** am Seitenende macht sie nicht rückgängig und speichert auch keine anderen offenen Personenfelder.

### Gruppen

Mit **Darf Benutzergruppen verwalten** (2) erscheint **Gruppen** unabhängig vom Personenänderungsrecht. Wählen Sie **Gruppen hinzufügen**, suchen und markieren Sie mehrere Gruppen und bestätigen Sie **Hinzufügen**. Über **… → Entfernen** merken Sie das Entfernen einer manuellen Mitgliedschaft vor. **Aus der Schnittstelle** mit Schloss bleibt geschützt. Die vollständige Liste bietet Suche und Herkunftsfilter; **Änderungen anzeigen** macht auch ausgeblendete vorgemerkte Änderungen auffindbar und einzeln rückgängig.

Gruppenänderungen gelten erst mit **Speichern** am Seitenende. Dabei speichert cordivo zuerst geänderte Personenfelder, danach die Gruppen. Bei **Teilweise gespeichert** sind Personenfelder bereits übernommen, Gruppenänderungen aber noch offen. Prüfen und speichern Sie diese erneut; **Verwerfen** setzt bereits gespeicherte Felder nicht zurück. Beachten Sie die [Folgen für Berechtigungen und deren Zwischenspeicher]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Gruppen/_index.md#speichern-und-gleichzeitige-änderungen" >}}).

## Anmeldungen verwalten

Unter **Anmeldungen** verwalten Sie die Zugangsmittel der geöffneten Person. Für aktive interne Personen benötigen Sie **Darf Personen editieren (intern)** (63), für aktive externe Personen **Darf Personen editieren (extern)** (64). Das gilt auch für Ihre eigene Person im **Profil**. **Darf Personen sehen** allein genügt nicht. Anmeldungen inaktiver Personen, der Personenvorlage und des Systemkontos bleiben unveränderbar.

Wer sich selbst über das Formular registriert hat, kann im eigenen aktiven Profil die eigene manuelle Anmeldung **Benutzername und Passwort** bearbeiten. Diese Ausnahme erlaubt weder weitere Anmeldungen hinzuzufügen oder zu entfernen noch eine Passwort-Mail auszulösen.

### Eine Anmeldung hinzufügen oder ändern

1. Wählen Sie **Anmeldung hinzufügen** und die angebotene Art: **Benutzername und Passwort**, **Windows-Konto**, **Externes Konto**, **PIN** oder **QR-Code**. PIN wird nur angeboten, wenn die Installation die PIN-Anmeldung erlaubt; pro Person sind höchstens eine PIN und ein QR-Code vorgesehen.
2. Erfassen Sie bei einer Passwortanmeldung den Benutzernamen und zweimal dasselbe Passwort. Beim Bearbeiten lässt **Neues Passwort (optional)** das bisherige Passwort bestehen, wenn Sie es leer lassen. Die Passwortregeln der Installation und bereits verwendete Namen werden geprüft.
3. Bei einem Windows- oder externen Konto tragen Sie die Kontobezeichnung ein. Dies ordnet ein vorhandenes Konto zu; es legt kein Konto beim Anbieter an.
4. Prüfen Sie die Angaben und bestätigen Sie die Dialogaktion. Sie speichert die Anmeldung sofort, unabhängig von **Speichern** am Seitenende.

**Neue PIN erzeugen** und **Neuen QR-Code erzeugen** ersetzen das bisherige Zugangsmittel nach Bestätigung. Die neue sechsstellige PIN wird nur einmal angezeigt: Notieren beziehungsweise übermitteln Sie sie sicher, bevor Sie **Ich habe sie notiert** wählen. Einen vorhandenen bearbeitbaren QR-Code öffnen Sie mit **QR-Code anzeigen** erneut. Behandeln Sie ihn wie ein Passwort: Wer den Code sieht, kann sich damit anmelden. Geben Sie PIN oder QR-Code nicht in Tickets oder Screenshots weiter.

### Einen Link zum Festlegen des Passworts senden

Öffnen Sie **… → Link zum Festlegen des Passworts senden** an der gewünschten Passwortanmeldung. Prüfen Sie Anmeldung und die angezeigte **gespeicherte E-Mail-Adresse** und bestätigen Sie **Senden**. Ein offener E-Mail-Entwurf der Personenseite wird nicht verwendet. Das bisherige Passwort bleibt bis zur Neufestlegung gültig.

Eine fehlende E-Mail-Adresse, ein mehrdeutiger Benutzername oder eine fehlende passende Benachrichtigungsvorlage **Passwort vergessen** kann den Versand verhindern. Wird inzwischen eine andere Adresse oder Kontobezeichnung angezeigt, prüfen und bestätigen Sie erneut bewusst. cordivo verschickt diese Passwort-Mail nicht, auch wenn der Dialog das Senden bestätigt. Verwenden Sie die Aktion nicht als wiederholten Zustellversuch; klären Sie den Zugang mit Ihrer Administration.

### Eine Anmeldung entfernen

Prüfen Sie bei **… → Entfernen** die verbleibenden Browseranmeldungen. Importierte und unbekannte Anmeldearten bleiben unveränderbar. Die letzte aktuell nutzbare Browseranmeldung und die letzte Anmeldung mit Administrationszugang sind geschützt. PIN und QR-Code ersetzen keine Browseranmeldung. Auch das Umbenennen eines letzten entsprechenden Windows- oder externen Kontos kann gesperrt sein; fügen Sie zuerst eine weitere passende Anmeldung hinzu.

{{% alert title="Zugangsmittel ändern sich sofort" color="warning" %}}
Bestätigte Änderungen, Erneuern und Entfernen gelten sofort. **Verwerfen** der Personenseite nimmt sie nicht zurück. Prüfen Sie bei einer Fehlermeldung oder gleichzeitig geänderten Anmeldung den neu geladenen Stand, bevor Sie erneut bestätigen.
{{% /alert %}}

## Deaktivieren und wieder aktivieren

{{% alert title="Deaktivieren annulliert keine Buchungen" color="warning" %}}
Die Person kann cordivo nach dem Deaktivieren nicht mehr nutzen. Ihre Buchungen bleiben unverändert. Prüfen und bearbeiten Sie weiterzuführende oder nicht mehr benötigte Buchungen separat; deaktivieren Sie die Person nicht als Ersatz für deren Annullierung.
{{% /alert %}}

Mit **Darf Personen erstellen** (1) und dem Änderungsrecht für die aktive Person öffnen Sie deren Seite aus der Personenliste und wählen im Menü **Mehr → Deaktivieren**. Lesen Sie die Rückfrage und bestätigen Sie **Deaktivieren** oder wählen Sie **Aktiv lassen**. Die Aktion speichert den Aktivstatus separat; andere offene Feldeingaben sind damit nicht gespeichert.

Zum Wiederaktivieren öffnen Sie die Person über die Ansicht **Inaktive** und wählen **Mehr → Aktivieren**. Diese Aktion wird ohne weitere Rückfrage gespeichert. Inaktive Personen können nur mit **Darf Personen erstellen** (1) bearbeitet werden. Die Personenverwaltung in cordivo bietet keine Löschaktion.

## Wenn sich eine Änderung nicht speichern lässt

- **Fehler am Feld:** Ergänzen oder korrigieren Sie den genannten Wert. Auch eine bestehende ungültige E-Mail-Adresse kann das Speichern einer anderen Änderung verhindern; lassen Sie sie bei Bedarf durch die Administration bereinigen. Die persönliche Adresse muss nicht vollständig ausgefüllt sein.
- **Diese Änderung darfst du nicht speichern:** Prüfen Sie, ob die erforderlichen Rechte weiterhin bestehen und ob die Person inzwischen deaktiviert wurde.
- **Keine Verbindung:** Prüfen Sie die Verbindung und den gespeicherten Personenstand, bevor Sie den Vorgang wiederholen. Ein fehlgeschlagener Hinweis ist kein Beleg, dass noch nichts gespeichert wurde.

Gruppenmitgliedschaften verwalten Sie auch unter [**Einstellungen → Gruppen**]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Gruppen/_index.md#mitglieder-hinzufügen-und-entfernen" >}}). Ein sichtbarer Gruppenname im eigenen Profil ist keine Bearbeitungsfunktion. Rollenzuordnungen verwalten Sie unter **Berechtigungen**. Türzugang, Stellvertretungen und weitere hier nicht angebotene Personenfunktionen lassen sich auf dieser Seite nicht ändern; ziehen Sie bei Bedarf die Betreuung bei.
