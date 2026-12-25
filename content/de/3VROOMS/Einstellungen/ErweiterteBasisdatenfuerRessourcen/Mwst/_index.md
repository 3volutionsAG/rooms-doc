---
title: "Mehrwertsteuer (Mwst)"
linkTitle: "Mehrwertsteuer"
weight: 8
description: "Mit Mehrwertsteuersätzen verwalten Sie zentral, welche Steuersätze auf Dokumenten und Berichten angezeigt werden."
---

{{% alert title="Voraussetzung (häufige Fehlerquelle)" color="info" %}}
Für das Erstellen/Bearbeiten von Mehrwertsteuersätzen benötigen Sie:

- das Recht **„Darf Mehrwertsteuersätze verwalten"**

Details: [`Einstellungen → Sicherheitsdaten → Rollen → Rechte verwalten`](/3vrooms/einstellungen/sicherheitsdaten/rollen/rechteverwalten/).
{{% /alert %}}

Die **Mehrwertsteuer (Mwst)** ist eine Kategorie, unter der Sie mehrere **MWSt-Satz**-Einträge verwalten können. Diese Mwst-Sätze definieren die verschiedenen Steuersätze und deren Gültigkeitszeiträume, die **auf Dokumenten und Berichten** angezeigt werden (z.B. auf Rechnungen, Angeboten, Berichten). Durch zentrale Verwaltung stellen Sie sicher, dass überall einheitlich die richtigen Steuersätze verwendet werden.

## Wo finde ich die Mehrwertsteuer-Verwaltung?

Sie finden die Administration unter:

`Einstellungen` → `Erweiterte Basisdaten für Ressourcen` → `MWSt`

## Begriffe kurz erklärt

- **Bezeichnung**: Aussagekräftiger Name der Mehrwertsteuer-Kategorie (z.B. „Normalsatz"), wird in Benutzeroberflächen angezeigt und ist **mehrsprachig** (Übersetzungen möglich).
- **Code**: Ein kurzes Kürzel (z.B. „A", „B", „C"), das für die Referenzierung aus anderen Systemen verwendet wird (z.B. bei Datenimports, API-Integrationen oder Schnittstellen zu Buchhaltungssystemen).
- **MWSt-Satz**: Ein einzelner Steuersatz mit einem Prozentsatz und einem „Gültig ab"-Datum. Ein Mwst kann mehrere MWSt-Satz-Einträge haben, um unterschiedliche Steuersätze für verschiedene Zeiträume zu unterstützen.
- **Gültig ab**: Das Datum, ab dem ein MWSt-Satz gültig ist. Frühere Mwst-Sätze werden automatisch ungültig.
- **Steuersatz in %**: Der prozentuale Steuersatz eines MWSt-Satz (z.B. 19, 7, 0).

## Mehrwertsteuer einrichten

### 1) Mehrwertsteuer anlegen

1. Öffnen Sie `MWSt`.
2. Erstellen Sie einen neuen Eintrag für die Mehrwertsteuer-Kategorie und vergeben Sie:
   - eine **Bezeichnung** (z.B. „Normalsatz"),
   - einen **Code** (z.B. „A").
3. Speichern Sie die Mehrwertsteuer.

**Tipp:** Nach dem Speichern wird die Kategorie in der Liste angezeigt und kann jederzeit bearbeitet werden.

### 2) MWSt-Satz-Einträge hinzufügen

1. Öffnen Sie die neu erstellte Mehrwertsteuer-Kategorie.
2. Fügen Sie **MWSt-Satz**-Einträge hinzu, indem Sie:
   - ein **Gültig ab**-Datum setzen (z.B. 01.01.2024),
   - den **Steuersatz in %** eingeben (z.B. 19).
3. Speichern Sie den MWSt-Satz-Eintrag.

**Hinweis:** Sie können mehrere MWSt-Satz-Einträge pro Mehrwertsteuer-Kategorie hinzufügen, um unterschiedliche Steuersätze für verschiedene Zeiträume zu verwalten. Der jeweils aktuelle Satz ist derjenige mit dem neuesten „Gültig ab"-Datum, das nicht in der Zukunft liegt.

{{< imgproc Mwst Resize "960x" >}}
Übersicht einer „MWSt“
{{< /imgproc >}}

### 3) Mehrwertsteuer in Preisregeln zuweisen {#3-mehrwertsteuer-in-tarifkategorien-zuweisen}

Öffnen Sie in cordivo **Einstellungen → Regeln → Preise → Tarife**. Ergänzen Sie im Tarifsatz die Mehrwertsteuerzuordnung und warten Sie auf **Gespeichert**. Dafür benötigen Sie zusätzlich zum Einstellungszugang **Darf Konfiguration System verwalten** (26). Prüfen Sie den berechneten Betrag mit **Preis prüfen**; siehe [Preisregeln]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Preise/_index.md" >}}).

### 4) Mehrwertsteuer einem Angebot zuweisen {#4-mehrwertsteuer-in-angebotszonen-angeboten-verwenden}

1. Öffnen Sie in cordivo **Einstellungen → Ressourcen → Catering und Services** mit Einstellungszugang 105 und **Catering und Services verwalten** (35).
2. Öffnen Sie beim Dienstleister das betreffende Angebot oder Paket.
3. Wählen Sie dessen **MwSt.-Satz**. Ohne Zuordnung lässt sich das Angebot nicht bestellen. Für ein Paket gilt ein gemeinsamer Satz, nicht ein eigener Satz je Bestandteil.
4. Wählen Sie **Speichern** und prüfen Sie den Preis. Eine vorhandene Zuordnung ersetzt keine passende Verfügbarkeitsregel.

### 5) Mehrwertsteuer für Bestuhlungspreise zuweisen {#5-mehrwertsteuer-in-ressourcen-bestuhlung-zuweisen}

Die Mehrwertsteuerzuordnung gehört zum Tarif der Bestuhlung unter **Preise → Tarife** in cordivo. Eine Bestuhlung ist eine eigene Preisposition zusätzlich zum Raumpreis. Prüfen Sie in der Preisprobe Raum und Bestuhlung zusammen. Die [Zuordnung der Bestuhlung zum Raum]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Ressourcen/_index.md#bestuhlungen-und-sperrzeiten-pflegen" >}}) bleibt davon getrennt.
## Wichtige Regeln

### Erforderliche Felder – Mehrwertsteuer

Für einen gültigen Mehrwertsteuer-Eintrag müssen folgende Felder ausgefüllt sein:

- **Bezeichnung**: Name der Mehrwertsteuer-Kategorie (mehrsprachig)
- **Code**: Kurzes Kürzel (z.B. „A", „B", „C")

### Erforderliche Felder – MWSt-Satz

Für einen gültigen MWSt-Satz-Eintrag müssen folgende Felder ausgefüllt sein:

- **Gültig ab**: Das Datum, ab dem dieser Steuersatz gültig ist (erforderlich)
- **Steuersatz in %**: Der tatsächliche Prozentsatz (z.B. 19, 7, 0)

Wenn Sie versuchen, einen in Verwendung befindlichen Mehrwertsteuer-Eintrag zu löschen, erhalten Sie eine Fehlermeldung.

### Code-Eindeutigkeit

Der **Code** einer Mehrwertsteuer-Kategorie muss **eindeutig** sein:

- Sie **können nicht** zwei unterschiedliche Mehrwertsteuer-Einträge mit demselben Code erstellen.
- Eine Mehrwertsteuer-Kategorie kann jedoch mehrere **MWSt-Satz**-Einträge mit unterschiedlichen Steuersätzen und „Gültig ab"-Daten haben (z.B. „Normalsatz" mit 19 % gültig ab 01.01.2025 und 19,5 % gültig ab 01.01.2026).

Das System prüft diese Regel beim Speichern und verhindert doppelte Codes.

## Fehlerbehandlung

### „Mehrwertsteuer wird verwendet und kann nicht gelöscht werden"

**Problem:** Sie versuchen, einen MWSt-Satz zu löschen, aber das System sagt, er sei noch in Verwendung.

**Lösung:**

1. Prüfen Sie, in welchen **Preisregeln** und **Angeboten** die Mehrwertsteuer noch verwendet wird. Beachten Sie auch bereits vereinbarte Preise bestehender Buchungen.
2. Klären Sie mit der zuständigen Administration, welche Zuordnungen weiterhin benötigt werden. Entfernen Sie keine Preisvereinbarungen oder benötigten Einträge nur zum Erzwingen der Löschung.
3. Versuchen Sie das Löschen nur erneut, wenn keine benötigten Referenzen verbleiben. Eine Änderung der Preisregel entfernt keine Vereinbarung bestehender Buchungen.

### „Ungültiger Prozentsatz" oder „Datum existiert bereits"

**Problem:** Das System zeigt eine Validierungsmeldung beim Speichern eines MWSt-Satz-Eintrags.

**Lösung:**

- **Prozentsatz:** Stellen Sie sicher, dass Sie einen gültigen Prozentwert eingeben (z.B. 0–100, oder gemäss Landesgesetzgebung).
- **Gültig ab:** Dieses Feld ist erforderlich und muss mit einem gültigen Datum ausgefüllt sein. Innerhalb einer Mehrwertsteuer-Kategorie können nicht mehrere Mwst-Sätze mit dem gleichen „Gültig ab"-Datum existieren. Wenn Sie versuchen, ein Datum zu speichern, das bereits für diese Kategorie verwendet wird, wird das System dies verhindern.

## Hilfreiche Links

- [Preisregeln]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Preise/_index.md" >}}) – Tarife und deren Mehrwertsteuerzuordnung prüfen.
- [Catering und Services einrichten]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/CateringServices/_index.md" >}}) – Angebote, Pakete und deren Mehrwertsteuerzuordnung pflegen.
- [`Rechte verwalten`](/3vrooms/einstellungen/sicherheitsdaten/rollen/rechteverwalten/) – Wie Sie die Berechtigung „Mehrwertsteuer verwalten" vergeben.
