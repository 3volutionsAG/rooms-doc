---
title: "Personen konfigurieren"
linkTitle: "Personen konfigurieren"
weight: 3
description: "Synchronisation auf Personen aktivieren und die SyncModi korrekt einsetzen."
---

{{% alert title="Voraussetzung (häufige Fehlerquelle)" color="info" %}}
Die häufigsten Fehler auf Personenprofilen sind:

- veraltete SyncModi aus alten Dokumentationen übernommen
- `Microsoft365` gewählt, aber die primäre SMTP-Adresse fehlt oder ist falsch
- `.asmx`-URL bei `EWS1`, `EWS2` oder `O365` vergessen
- Annahme, dass `Microsoft365` ebenfalls eine `Sync-URL` braucht - das ist **nicht** so
{{% /alert %}}

Die Synchronisation wird pro Person aktiviert - idealerweise über einen Benutzerdatenimport.

**Pfad:** cordivo → **Einstellungen → Personen** → Person öffnen → **Kalender und Outlook**. Die klassische Personenbearbeitung zeigt die gemeinsamen Synchronisationseinstellungen schreibgeschützt. Für den Abgleichmodus benötigen Sie das passende Personenänderungsrecht, auch im eigenen Profil; siehe [Kalender und Outlook]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Personen/_index.md#kalender-und-outlook" >}}).

## SyncModi

{{< bootstrap-table "table table-striped" >}}
| SyncModus | Technologie | Typischer Einsatz | Sync-URL |
|-----------|-------------|-------------------|----------|
| `EWS1` | EWS | Exchange On-Premises, Slot 1 | erforderlich |
| `EWS2` | EWS | Exchange On-Premises, Slot 2 | erforderlich |
| `O365` | EWS | Exchange Online, bestehendes / legacy Setup | erforderlich |
| `Microsoft365` | Graph API | Exchange Online, Graph-basiertes Setup | nicht relevant |
{{< /bootstrap-table >}}

## `Sync-URL`

- bei `EWS1`, `EWS2` und `O365` muss die URL auf die passende **EWS `.asmx`-Schnittstelle** zeigen
- bei `O365` ist das in der Regel:

```text
https://outlook.office365.com/EWS/Exchange.asmx
```

- bei `Microsoft365` wird **keine** `Sync-URL` verwendet

## E-Mail-Alias beim Speichern

Beim Speichern einer aktiven Person mit Exchange-Synchronisation kann ROOMS einen Alias durch die primäre SMTP-Adresse ersetzen, sofern die Synchronisation nicht deaktiviert ist und der Postfachzugriff möglich ist. Bei `Microsoft365` mit `Delegated` wird die Adresse auch nach erfolgreicher Benutzerzustimmung geprüft. Die betroffene Person erhält bei einer Korrektur eine Warnmeldung mit der bisherigen und der neuen Adresse sowie der Aufforderung, den Administrator zu kontaktieren. Details und Prüfpunkte stehen unter [E-Mail-Alias und automatische Adresskorrektur]({{< relref "Betrieb/Synchronisation/Troubleshooting/_index.md#e-mail-alias-und-automatische-adresskorrektur" >}}).

## Zusätzliche Felder / Einstellungen

Unter **Mitteilungen** wählen Sie **In Outlook** für die gewünschten Ressourcenarten und speichern die Auswahl ausdrücklich.

### Kommende Buchungen beim Wechsel eintragen {#buchungen-beim-anpassen-der-synchronisationseinstellungen-neu-abgleichen}

Beim noch ungespeicherten Wechsel auf **Exchange Online (EWS)** bietet cordivo **Kommende Buchungen in Exchange Online eintragen** an. Beim Wechsel von **Microsoft 365** ist diese Auswahl eingeschaltet und gesperrt. Kontaktieren Sie vor einem Kalenderwechsel den Support und prüfen Sie die [Folgen und Voraussetzungen]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Personen/_index.md#kommende-buchungen-beim-wechsel-eintragen" >}}).

### Eigene Buchungen mit Kalender synchronisieren

Wenn diese Einstellung aktiviert ist, ist die Checkbox zur Synchronisation bei neuen Buchungen standardmässig aktiviert.

### Mail bei Synchronisationsfehler

Diese Einstellung sollte in der Regel aktiviert werden, damit Benutzer über Probleme mit der Synchronisation informiert werden.

## UX bei `Microsoft365`

### `AppOnly`

- Benutzer müssen nichts verbinden
- es gibt keinen Connect-/Disconnect-Flow
- nach dem Setzen von `SyncModus = Microsoft365` startet die Provisionierung im Hintergrund

### `Delegated`

- Benutzer müssen den Kalender einmalig verbinden
- ROOMS kann den Consent-Dialog beim Login oder nach dem Speichern der Person automatisch auslösen
- solange kein Consent erteilt wurde, startet für diese Person kein Graph-Sync

Weitere Details dazu: [Microsoft 365 (Graph API)]({{< relref "Betrieb/Synchronisation/Microsoft365/_index.md" >}})
