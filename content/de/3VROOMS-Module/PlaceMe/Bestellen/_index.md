---
title: "Etwas bestellen, ohne einen Raum zu buchen"
linkTitle: "Ohne Raum bestellen"
weight: 12
description: 'Catering und Services an einen Lieferort bestellen, den Bestellstand prüfen und eine Bestellung ändern oder annullieren'
---

Mit **Etwas bestellen** bestellen Sie beispielsweise Kaffee an den Empfang oder Verpflegung an einen Arbeitsplatz. Die Bestellung hat einen Lieferort und einen Lieferzeitpunkt. Sie erstellt keine Raumbuchung und belegt keinen Raum. Für Catering zu einer Raumbuchung verwenden Sie dagegen [Catering und Services im Buchungsformular]({{< relref "3VROOMS-Module/PlaceMe/_index.md#catering-und-services-bestellen" >}}).

## Voraussetzung und Einstieg

- Sie sind in cordivo angemeldet und besitzen eines der Rechte **Darf Sektion 'Reservieren' nutzen** (100) oder **Darf Sektion 'Listen' nutzen** (103).
- Die Administration hat [Lieferorte ohne Buchung]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/CateringServices/_index.md#lieferorte-ohne-buchung-einrichten" >}}) eingerichtet. Mindestens einer davon muss nach den Dienstleisterregeln für Sie verfügbar sein, damit **Etwas bestellen** erscheint.
- Angebote, Preise, Lieferzeiten, Personengruppen und Bestellfristen müssen passen. Ein eingerichteter Lieferort allein garantiert keine bestellbaren Artikel.

Öffnen Sie **Start → Heute → Etwas bestellen**. Am Computer steht die Aktion auch unter **Start → Kommende**. Auf dem Telefon verwenden Sie **Heute**. Die folgende Anleitung gilt für cordivo, nicht als Bestellablauf der klassischen ROOMS-Oberfläche.

## Eine Bestellung aufgeben

1. Wählen Sie den **Lieferort**. Eine vorgeschlagene Auswahl ist noch keine Bestellung. Ergänzen Sie bei Bedarf **Genauer Ort**, beispielsweise das Büro oder den Empfang.
2. Prüfen und ändern Sie unter **Lieferung** Tag und Uhrzeit. Massgebend ist die Zeitzone des Lieferorts, auch beim späteren Öffnen der Bestellung.
3. Wählen Sie Dienstleister und Kategorie oder suchen Sie einen Artikel. Fügen Sie Angebote hinzu und prüfen Sie Mengen, Mindestanforderungen und bei Paketen die gewählten Bestandteile. Das Hinzufügen allein speichert noch nichts.
4. Prüfen Sie Ihre ganze Bestellung, Preise und allfällige Lieferkosten. Wählen Sie einen angebotenen **Kostenträger**, soweit erforderlich und erlaubt. Der Hinweis zur **Kostenfreigabe** nennt die zuständige Gruppe; Sie wählen keine genehmigende Person. Ergänzen Sie bei Bedarf eine **Bemerkung** für die Küche.
5. Wählen Sie am Computer **Für … bestellen**. Auf dem Telefon öffnen Sie zuerst **Bestellung ansehen** und bestätigen in **Deine Bestellung** mit **Bestellen**. Erst diese Aktion gibt die Bestellung auf. Eine noch laufende oder fehlgeschlagene Preisprüfung muss zuerst abgeschlossen beziehungsweise korrigiert werden.
6. Prüfen Sie die Erfolgsmeldung und das geöffnete Bestellpanel: Lieferort, Zeit, Positionen und Status. Fehlt eine eindeutige Rückmeldung, prüfen Sie vor einem erneuten Bestellen **Start → Kommende**.

### Kosten und Kostenträger

Mit **Darf Kosten sehen** (154) sehen Sie die Beträge. Zusätzliche Lieferkosten stehen als eigene Zeilen bei der Summe. **Nach Verbrauch** bedeutet, dass der tatsächliche Verbrauch und damit die abschliessenden Kosten noch nicht feststehen. Ein daneben angezeigter Betrag ist bereits in der Summe enthalten, aber kein abschliessender Verbrauchsbetrag. Bei offenen Mengen ergänzt die Summe **und Verbrauch**. Ändert sich der angezeigte Betrag während des Bestellens, prüfen Sie den neuen Betrag und bestätigen erneut.

Der **Kostenträger** ist freiwillig. Mit **Darf Kostenträger anpassen** (82) wählen oder entfernen Sie ihn; eine Aufteilung auf mehrere Kostenträger ist hier nicht vorgesehen. Eine persönliche Vorgabe kann bereits eingesetzt sein. Zusätzliche installationsspezifische Prüfungen für Raumbuchungen, etwa eine Kostenträgerpflicht, gelten nicht automatisch für diese Bestellung.

## Bestellungen wiederfinden und den Stand lesen

Ihre Bestellungen stehen unter **Start → Kommende** neben den Buchungen. Nach der Lieferzeit finden Sie sie unter **Vergangene**. **Wartet auf andere** zeigt kommende Bestellungen mit offener Kostenfreigabe. Annullierte Einträge blenden Sie unter **Kommende** oder **Vergangene** mit **Annullierte** ein. Öffnen Sie einen Eintrag für das Bestellpanel; **Aktivität** zeigt die gespeicherten Aktionen.

| Status | Bedeutung |
| --- | --- |
| **Bestellt** | Es ist keine Kostenentscheidung offen. Lesen Sie bei einer abgelehnten Änderung zusätzlich, welche zuvor zugesagten Mengen bestehen bleiben. |
| **Kostenfreigabe offen** | Die zuständige Gruppe muss entscheiden. Eine neue, noch nicht freigegebene Menge ist noch kein ausführbarer Lieferauftrag. |
| **Abgelehnt** | Die Bestellung wurde abgelehnt. Lesen Sie die Begründung. Die Positionen bleiben sichtbar; die Ablehnung ist keine Lieferung. |
| **Annulliert** | Die Bestellung ist abgesagt. Bereits übergebene Ware wird dadurch nicht zurückgenommen. |

Die bestellende Person, zulässige Mitglieder der Freigabegruppe und deren zulässige direkte Stellvertretungen sowie Personen mit **Catering und Services verwalten** (35) können eine berechtigt geöffnete Bestellung lesen. Die Genehmigungsaufgabe allein erlaubt kein Ändern oder Annullieren. Während einer zulässigen Kostenentscheidung sieht die entscheidende Person die dafür nötigen Beträge auch ohne das allgemeine Kostenleserecht.

## Ändern oder annullieren

Die bestellende Person oder eine Person mit **Catering und Services verwalten** (35) kann die Bestellung im erlaubten Umfang ändern oder annullieren. Beachten Sie die im Panel genannte Frist: Für die ganze Bestellung zählt die früheste wirksame Änderungsfrist ihrer Positionen, ohne eigene Frist die Lieferzeit. **Ohne Bestellfrist** (96) kann die zeitliche Grenze aufheben, ersetzt aber weder passende Regeln noch ein bestellbares Angebot und hebt **Nur auf Anfrage** nicht auf.

### Angaben oder Positionen ändern

1. Öffnen Sie die Bestellung und wählen Sie das Stiftsymbol **Bearbeiten**.
2. Ändern Sie Ort, Zeit, Artikel oder weitere Angaben. Prüfen Sie den vollständigen Inhalt und die Preise erneut. Sind bisherige Artikel oder Paketbestandteile am neuen Ort oder Zeitpunkt nicht zulässig, korrigieren Sie die Auswahl. Eine unzulässige Auswahl verhindert das Speichern; die betroffenen Positionen werden nicht stillschweigend entfernt.
3. Prüfen Sie die Kostenfreigabe und wählen Sie **Speichern**. Änderungen an Artikeln, Mengen, Lieferort einschliesslich **Genauer Ort**, Lieferzeit oder eine Kostenerhöhung können eine erneute Freigabe auslösen. Eine reine Bemerkungs- oder Kostenträgeränderung tut dies nicht. Sind Sie Mitglied der zuständigen Gruppe, kann eine gezielte Bestelländerung mit dem Speichern zugleich freigeben; prüfen Sie den Hinweis vorher.
4. Prüfen Sie danach den gespeicherten Stand und Status. Bei einer zwischenzeitlichen Änderung verwenden Sie **Neuen Stand laden**, prüfen den aktuellen Inhalt und geben Ihre Änderungen erneut ein. Das Verwerfen eines offenen Entwurfs annulliert keine gespeicherte Bestellung.

### Eine Bestellung absagen

Öffnen Sie **… → Bestellung annullieren**, prüfen Sie den aktuellen Stand und bestätigen Sie bewusst **Annullieren**. Vollständig übergebene Bestellungen lassen sich nicht annullieren. Bei einer Teilübergabe bleiben die bestätigten Übergaben bestehen; die offene Restlieferung wird aufgehoben. Stimmen Sie kurzfristige Absagen und bereits vorbereitete Ware direkt mit dem Dienstleister ab. Eine gespeicherte Annullierung bestätigt keine zugestellte Absagemail.

## Kostenfreigabe und Lieferung

cordivo versendet keine Anfragen, Bestätigungen oder Absagen per Mail. Prüfen Sie Entscheidungen in **Aufgaben → Bestellungen** und informieren Sie Dienstleister direkt. Gespeicherte Mailvorgaben aktivieren keinen Versand. Aufträge der Serviceteams werden davon unabhängig verarbeitet.

Die [Kostenfreigaberegeln]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/CateringServices/_index.md#kostenfreigabe-einrichten" >}}) bestimmen anhand des Lieferorts und der Summe einschliesslich Lieferkosten und Rabatten die zuständige Gruppe. Als aktives Mitglied geben Sie Ihre Bestellung mit dem Bestellen frei. Massgebend ist die tatsächlich speichernde Person. Ist eine benötigte Gruppe leer, lässt sich die Bestellung nicht aufgeben; wenden Sie sich an die Administration.

Mitglieder der zuständigen Gruppe oder zulässige direkte Stellvertretungen entscheiden unter **Aufgaben → Bestellungen** oder im berechtigt geöffneten Bestellpanel. Wer ausschliesslich als Stellvertretung entscheidet, darf nicht selbst an der Bestellung beteiligt sein. Wer zuerst entscheidet, entscheidet für alle. Prüfen Sie bereits zugesagte und neu hinzukommende Mengen. **Ablehnen** verlangt eine Begründung. Nach verstrichener Lieferzeit können neue Mengen beim Freigeben entfallen; bleibt nichts freigebbar, steht nur **Ablehnen** zur Verfügung. Die genauen Beteiligungsgrenzen und Schritte stehen unter [Bestellungen freigeben oder ablehnen]({{< relref "3VROOMS-Module/PlaceMe/_index.md#cateringbestellung-freigeben-oder-ablehnen" >}}).

Bereits einem Lieferteam definitiv zugesagte Mengen können während einer erneuten Kostenfreigabe oder nach Ablehnung der Zusatzmenge bestehen bleiben. Eine offene Freigabe oder abgelehnte Änderung ist deshalb nicht automatisch eine vollständige Absage. Ohne solche Zusagen gilt diese Mengenerhaltung nicht.

Bei eingerichtetem Lieferteam entsteht aus der freigegebenen Bestellung ein [Lieferauftrag]({{< relref "3VROOMS-Module/PlaceMe/Aufgaben/Auftraege/_index.md#cateringlieferungen-vorbereiten-und-übergeben" >}}) mit Lieferort, genauer Ortsangabe, Zeit, bestellender Person und Bemerkung. Dienstleistermails benötigen die eingerichteten Empfänger und Vorlagen. Weder eine gespeicherte Bestellung noch eine Mail bestätigt die tatsächliche Übergabe.

Wird die Bestellung wegen einer installationsspezifischen Genehmigungsregel abgewiesen, lassen Sie die Administration den passenden Bestellweg klären. Das Anlegen einer Raumbuchung ist kein Ersatz für eine erfolgreich aufgegebene Bestellung ohne Raum.
