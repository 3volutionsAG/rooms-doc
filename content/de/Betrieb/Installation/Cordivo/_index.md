---
title: "Cordivo unter Windows installieren"
linkTitle: "Cordivo installieren"
weight: 45
description: 'Frontend, Backend und Hintergrunddienst von Cordivo mit IIS einrichten und den Betrieb prüfen'
---

Cordivo besteht aus **Frontend**, **Backend** und **Hintergrunddienst**. Die klassische ROOMS-Website ist kein Bestandteil dieser Installation. Das Cordivo-Setup verwendet eigene Verzeichnisse und den Windows-Dienst **Cordivo Worker**; es ersetzt oder deinstalliert eine vorhandene ROOMS-Installation nicht. Eine Installation neben ROOMS ist kein eingerichteter Parallelbetrieb. Stimmen Sie Datenbank, Adressen und die Inbetriebnahme mit Ihrer Betreuung ab.

## Voraussetzung

- Windows Server x64, ein lokales Administrationskonto für die Installation und vorbereiteter IIS.
- ASP.NET Core für **.NET 10 x64 ab 10.0.14**. Beide IIS-Sites benötigen das **ASP.NET Core Hosting Bundle**; für einen reinen Worker-Server genügt die passende ASP.NET Core Runtime. Die reine .NET Runtime genügt nicht.
- Für das Frontend **Node.js 26 x64 ab 26.15.0**. Eine andere Hauptversion erfüllt diese Voraussetzung nicht.
- Je eine HTTPS-Adresse und ein Zertifikat für Frontend und Backend. Das Frontend muss das Backend auch vom Server aus erreichen können.
- Ein dediziertes Windows-Konto mit den erforderlichen Datei- und Datenbankrechten für den Hintergrunddienst.
- Die zur Installation gehörende Datenbank, Lizenzen und Backend-Konfiguration, abgestimmt mit der Betreuung. Diese Anleitung beschreibt keine Datenübernahme aus ROOMS.

Installieren Sie IIS vor dem Hosting Bundle, damit dessen IIS-Modul registriert wird. Die Komponenten können auf getrennten Servern liegen. Installieren Sie den Hintergrunddienst **genau einmal pro Cordivo-Installation**.

## Das passende Installationspaket wählen

- **`Cordivo_Setup_<Version>.exe`** ist der reguläre Einstieg. Die EXE lädt fehlendes Hosting Bundle und Node.js von deren Herstellern und startet danach die MSI-Seiten. Sie ersetzt kein Node.js einer anderen Hauptversion. Lassen Sie in diesem Fall die benötigte Version durch den Betrieb bereitstellen.
- **`Cordivo_<Version>.msi`** dient der Softwareverteilung oder der Installation einzelner Komponenten. Es installiert die Laufzeitvoraussetzungen nicht selbst und nennt fehlende Voraussetzungen.
- Für einen Server ohne Internetzugriff führen Sie die EXE auf einem erreichbaren Rechner mit **`/layout <Ordner>`** aus und übertragen den vollständigen Ordner auf den Zielserver.

Halten Sie die .NET- und Node.js-Laufzeiten durch Sicherheitsupdates aktuell. Das Setup ist kein automatischer Update-Dienst für diese Laufzeiten.

## Installieren

1. Starten Sie das Paket als Administration und akzeptieren Sie die Lizenzvereinbarung.
2. Wählen Sie die für diesen Server vorgesehenen Komponenten **Frontend**, **Backend** und **Hintergrunddienst**. Die Konfigurationskomponenten gehören auf jeden beteiligten Server.
3. Prüfen Sie die Zielverzeichnisse. Verwenden Sie keine Verzeichnisse einer bestehenden ROOMS-Installation.
4. Geben Sie für den Hintergrunddienst das Windows-Konto im Format `DOMÄNE\Benutzer` und dessen Kennwort an. Bei einer unbeaufsichtigten MSI-Installation übergeben Sie **`SERVICE_USER`** und **`SERVICE_PASSWORD`** über die geschützte Softwareverteilung. Kennwörter gehören nicht in Tickets oder ungeschützte Skripte.
5. Lassen Sie den Dienst während der Einrichtung ausgeschaltet und schliessen Sie die Installation ab. Konfigurieren und prüfen Sie die Komponenten vor dem Start.

Die Standardpfade sind:

{{< bootstrap-table "table table-striped" >}}
| Bestandteil | Standardpfad |
| --- | --- |
| Zentrale Konfiguration | `C:\Program Files\microfast\Cordivo\Configuration` |
| Hintergrunddienst | `C:\Program Files\microfast\Cordivo Worker` |
| Backend | `C:\inetpub\wwwroot\Cordivo Backend` |
| Frontend | `C:\inetpub\wwwroot\Cordivo Frontend` |
{{< /bootstrap-table >}}

## Konfiguration verteilen

Individuelle Werte gehören in **`appsettings.operator.json`** im zentralen Konfigurationsverzeichnis. Die ausgelieferte **`appsettings.json`** wird beim Installieren ersetzt. Führen Sie die mit Cordivo ausgelieferte **`Config.bat`** unverändert aus. Sie verwendet die registrierten Cordivo-Verzeichnisse. Verwenden Sie weder die `Config.bat` noch die XML-Konfigurationsdateien einer ROOMS-Installation.

Backend und Worker erhalten die JSON-Konfiguration und die Lizenzdateien in ihr jeweiliges `config`-Verzeichnis. Beide benötigen dieselbe **`ConnectionString`** auf oberster JSON-Ebene und denselben **`DataProtection:EncryptionKey`**. Bewahren Sie den vorhandenen Verschlüsselungsschlüssel geschützt auf und ersetzen Sie ihn nicht bei einem Update oder zur Fehlerbehebung. Geben Sie keine gemeinsamen `Urls`- oder `Kestrel`-Listener für beide Prozesse vor.

Für das Frontend ergänzen Sie in der zentralen Operator-Datei:

```json
{
  "Frontend": {
    "BackendUrl": "https://backend.cordivo.example.ch",
    "SessionPassword": "<zufälliges Geheimnis mit mindestens 32 Zeichen>"
  },
  "IdentityServer": {
    "RoomsClientSecret": "<zur Backend-Anmeldung passendes Clientsecret>"
  }
}
```

`Config.bat` erstellt daraus **`config\settings.json`** des Frontends. Diese Datei enthält nur die drei Frontend-Einstellungen, nicht die Datenbankverbindung, Backend-Schlüssel oder Lizenzen. Kopieren Sie die vollständige Backend-Konfiguration nicht in das Frontend. Auch die Frontend-Datei enthält Geheimnisse und muss vor unberechtigtem Zugriff geschützt sein.

## IIS und Adressen einrichten

1. Richten Sie Frontend und Backend als getrennte IIS-Sites mit eigenen HTTPS-Bindings und je einem Application Pool mit **No Managed Code** ein. Zeigen Sie auf das jeweilige Installationsverzeichnis.
2. Setzen Sie den Frontend-Pool auf **AlwaysRunning** und seinen Leerlaufzeitwert auf **0**. Das IIS-Modul startet das Frontend mit dem installierten Node.js.
3. Stimmen Sie die Cookie-Domäne ab: Frontend und Backend teilen das Anmelde-Cookie. Verwenden Sie beispielsweise `cordivo.example.ch` und `backend.cordivo.example.ch`. Bei benachbarten Namen wie `cordivo.example.ch` und `cordivo-backend.example.ch` ist **`PlaceMe:CookieDomain`** passend zu setzen, beispielsweise `.example.ch`. Dann erhalten alle Hosts dieser Domäne das Cookie; verwenden Sie nur eine entsprechend vertrauenswürdige Domäne.
4. Hinterlegen Sie die öffentliche Frontend-Adresse unter **Adresse von Cordivo** (Systemeinstellung 171) und starten Sie das Backend nach der Änderung neu.
5. Starten Sie nach der Verteilung mit `Config.bat` die betroffenen Application Pools und den Dienst neu. Einstellungen werden beim Prozessstart gelesen.

Das Frontend verwendet die vertrauenswürdigen Zertifizierungsstellen des Windows-Zertifikatsspeichers. Fehlen seine Einstellungen, antwortet es mit **503** und nennt die fehlenden Angaben. Wird Node.js in ein anderes Verzeichnis verschoben, reparieren Sie die Cordivo-Installation, damit der IIS-Startpfad wieder stimmt.

## Betrieb prüfen

- Öffnen Sie die Frontend-Adresse und prüfen Sie Anmeldung, Buchung und Datei-Upload unter IIS.
- Kontrollieren Sie den Windows-Dienst **Cordivo Worker**. Sein lokaler Health Check liegt unter **`http://127.0.0.1:5280/healthz`**. Ein erreichbarer Endpunkt allein bestätigt nicht den fachlichen Erfolg aller Jobs.
- Prüfen Sie die tatsächlich gespeicherte Buchung, die Aufträge der Serviceteams und die eingerichteten eigenen Automationen getrennt.
- Bei Fehlern prüfen Sie die Logs der betroffenen Komponente und die Ereignisanzeige; geben Sie keine Konfigurationsgeheimnisse in Support-Anfragen weiter.

{{% alert title="Funktionsumfang bei der Inbetriebnahme prüfen" color="warning" %}}
Cordivo führt keine klassischen Service-Sessions aus: Mails, Outlook-Abgleich, Teams, Add-in, Türschilder, Lektionsimporte und alte Importe oder Exporte werden dadurch nicht betrieben. Sichtbare Versandoptionen und erfolgreiche Verbindungstests aktivieren diese Verarbeitung nicht. Buchungsablauf, No-show, automatische Verlängerung, Aufbewahrung, Aufträge und die eigenen Automationen werden vom Cordivo Worker getrennt bearbeitet. Prüfen Sie den benötigten Ablauf mit Ihrer Betreuung, statt die ROOMS-Betriebsanweisungen auf Cordivo zu übertragen.
{{% /alert %}}
