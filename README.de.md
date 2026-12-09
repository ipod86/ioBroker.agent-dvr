![Logo](admin/agent-dvr.png)
# ioBroker.agent-dvr

[![NPM version](https://img.shields.io/npm/v/iobroker.agent-dvr.svg)](https://www.npmjs.com/package/iobroker.agent-dvr)
[![Downloads](https://img.shields.io/npm/dm/iobroker.agent-dvr.svg)](https://www.npmjs.com/package/iobroker.agent-dvr)
![Number of Installations](https://iobroker.live/badges/agent-dvr-installed.svg)

## agent-dvr Adapter für ioBroker

Verbindet ioBroker mit [AgentDVR](https://www.ispyconnect.com): erkennt automatisch alle Kameras, spiegelt jede Geräteeigenschaft als Datenpunkt, stellt Schaltflächen für alle gängigen Befehle bereit (Aufnahme, Scharf, PTZ, …), liefert Push-getriggerte Galerie-Updates bei neuen Aufnahmen, erzeugt ein responsives HTML-Galerie-Widget pro Kamera und enthält ein eingebautes Live-Dashboard mit kameraindividueller Stream-Auswahl (MJPEG, MP4/FLV mit Ton oder go2rtc WebRTC).

> Dies ist eine Community-Integration, nicht mit iSpyConnect verbunden oder von iSpyConnect unterstützt. Bitte Probleme über den [GitHub-Issue-Tracker dieses Repositories](https://github.com/ipod86/ioBroker.agent-dvr/issues) melden, nicht über iSpyConnect-Support-Kanäle.

## Voraussetzungen

- ioBroker mit `iobroker.web` Adapter
- **AgentDVR ≥ 7.8.0.0** — ältere Versionen haben eine Regression im `streamFile.cgi`-Endpunkt (fehlerhafte Chunked-Kodierung, falscher MIME-Typ), die die Wiedergabe von Aufzeichnungen im integrierten Dashboard verhindert. Der Entwickler hat bestätigt, dass der Fix in Version 7.8.0.0 enthalten ist.

## Highlights

### Widgets (Web-Komponenten) für AURA, vis-2, devices und andere Visualisierungen
Aufnahmen-Galerie, Live-Kachel und Live-Übersicht gibt es auch als Web-Komponenten (`@iobroker/web-components`). AURA (ab 0.106.0, empfohlen ab 0.112.0), vis-2 (ab 2.20.7), der Geräte-Adapter devices (ab 4.3.0) und jede andere Visualisierung, die Web-Komponenten unterstützt, bieten sie in ihrer Widget-Auswahl an – ohne HTML-Bindung. Sie zeichnen direkt im Browser statt die HTML-Datenpunkte anzuzeigen, ein Aktualisieren schließt daher nie einen offenen Player. Kamera und Widget werden aus einer Liste des Adapters gewählt (AURA ab 0.113.2, vis-2 ab 2.20.10); ältere Versionen und andere Visualisierungen zeigen stattdessen ein Textfeld für die Objekt-ID. Bereits eingerichtete Widgets laufen unverändert weiter.
- **Agent DVR Aufnahmen** – die Aufnahmen-Galerie einer Kamera, mit Suche und Tag-Filter, eingebautem Player oder externer Player-URL
- **Agent DVR Live-Kamera** – die Live-Kachel einer Kamera; das Vorschaubild erneuert sich im Browser, ein Klick öffnet den Livestream
- **Agent DVR Live-Übersicht** – die Live-Kacheln aller Kameras einer Instanz
- **Quelle**: entweder *Widget aus den Adapter-Einstellungen* (alle Einstellungen des Widget-Tabs der Instanz) oder *Eigene Einstellungen hier* – jede Widget-Einstellung der Instanz (Modus, Anzahl, Thumbnail-Größe, Tags, Sortierung, Suche, Standard-Tag, kompaktes Layout, Player, Seitenverhältnis, Aktualisierungsintervall, Farben, Eckenradius) pro Widget
- übernimmt auf Wunsch die Farben aus dem Theme der Visualisierung
- braucht keine Zugangsdaten: Bilder und Videos nutzen dieselben AgentDVR-Links wie die HTML-Widgets; die Daten kommen aus `widget_config` und `<cam>.widget_data`

### Benachrichtigungen (Kamera offline, Person/Tier/Fahrzeug erkannt, neue Aufnahme)
- Eigener Reiter **Benachrichtigungen**: jede Art lässt sich einzeln einschalten – Kamera offline, Kamera wieder online, Agent-DVR-Server offline/online, Person, Tier, Fahrzeug oder sonstige Erkennung, neue Aufnahme – pro Kamera per Haken-Liste abschaltbar
- Die Benachrichtigungen gehen an das ioBroker-Benachrichtigungssystem (Glocke im Admin); der Adapter **notification-manager** leitet sie weiter, z. B. an Telegram oder E-Mail – im Adapter selbst muss kein Messenger eingerichtet werden
- **Kamera offline** wird gemeldet, wenn eine in Agent DVR eingeschaltete Kamera die eingestellte Zeit nicht verbunden ist (Standard 10 Minuten). Ohne Verbindung gibt es kein Bild und keine Bewegungserkennung; kurze Aussetzer wie ein Kamera-Neustart werden nicht gemeldet
- Neue Datenpunkte pro Kamera: `status.offlineSince` und `status.offlineAlarm` für eigene Skripte und Visualisierungen

### Aufnahmen im ioBroker-Dateispeicher und als Telegram-Video
- **Letzte Aufnahmen im ioBroker-Dateispeicher bereitstellen** (standardmäßig aus): jede neue Aufnahme einer Kamera wird von AgentDVR geladen und pro Kamera als `rec1` … `rec3` abgelegt – mit Dateipfad, `iobfile://`-URI und http-URL in `<cam>.recordings.*`, genau wie die Alarmfotos
- auf Wunsch als **MP4** (verlustfreies Umpacken mit ffmpeg, keine Neukodierung) – spielt überall, auch direkt in Telegram
- **`sendRecording`** schickt die letzte, eine gespeicherte oder eine beliebige Aufnahme direkt als Video an Telegram (oder eine andere Instanz); **`getRecording`** stellt sie als Datei für eigene Skripte bereit
- Details: [Aufnahmen im Dateispeicher](#aufnahmen-im-dateispeicher)

## Funktionen

- Automatische Erkennung aller AgentDVR-Kameras beim Start (Mikrofone ausgenommen)
- Alle Geräteeigenschaften als Datenpunkte gespiegelt (aus der API flachgeklopft)
- Schaltflächen pro Gerät: Aufnahme, Snapshot, Erkennung, Scharf/Unscharf, Ein/Aus, Objekterkennung, Zeitplan Ein/Aus, Detektor Ein/Aus, Empfindlichkeit (Min/Max/Gain), Bereinigen, …
- Systemschaltflächen: Scharf/Unscharf, Alle Ein/Aus, Konfiguration neu laden, Speicherverwaltung, Neustart, …
- **Profilauswahl** — beschreibbares Dropdown, das das aktuelle AgentDVR-Profil widerspiegelt (Zuhause / Weg / Nacht / eigene)
- **Snapshot als Base64** — `snapshot_b64`-Zustand pro Kamera, per Schaltfläche oder automatisch bei jedem Poll aktualisierbar
- PTZ-Steuerung mit Halte-Schaltern (links, rechts, oben, unten, diagonal, Zoom, Stopp, Mitte)
- Stream-URLs pro Kamera (Snapshot, Foto, MJPEG, MP4)
- Webhook-Endpunkt für Echtzeit-Updates — per AgentDVR-Action aufrufbar, löst sofortigen vollständigen Poll aus
- HTML-Aufnahme-Widget pro Kamera (`widget_recordings`) und Live-Einzelkachelansicht (`widget_live`) — reines HTML/CSS oder JS-Modus mit Suche und Tag-Filter
- Übersichts-Widget, das alle Kameras in einem HTML-Zustand kombiniert
- **Eingebautes Live-Dashboard** unter `http://<iobroker>:<webport>/agent-dvr.0/` — keine zusätzliche App nötig:
  - Kameraindividuelle Stream-Auswahl: MJPEG, MP4/FLV mit Ton oder go2rtc WebRTC/MSE
  - Kamera-Filter-Schaltfläche im Header (Trichter-Symbol) — öffnet ein Popover mit Checkboxen pro Kamera und einem „Alle"-Toggle; Badge zeigt Anzahl verborgen Kameras; Zustand im localStorage gespeichert
  - Echtzeit-Bewegungs- und Alarm-Indikatoren (gelber / oranger Kachelrahmen) via Socket.io
  - Vollbildansicht mit PTZ-Overlay, Aufnahme-, Ton- und nativer Browser-Vollbild-Schaltfläche; Header blendet sich nach 3 s Inaktivität aus
  - Aufnahmen-Tab mit Raster-, Timeline- und Ereignisprotokoll-Ansicht, Suche, ausklappbarem Tag-Filter und Video-Player mit Vor-/Zurück-Navigation
  - Aufnahme löschen direkt aus dem Video-Player-Modal (ab AgentDVR v7.7.8.0+)
  - Aufnahmen-Anzeigeeinstellungen — ⚙ Zahnrad im Auswahl-/Löschen-Balken; Schieberegler für Rasterspaltengröße, maximale Aufnahmen-Anzahl und Badge-Toggle — alles im localStorage gespeichert
  - Kamerafarben werden aus AgentDVR gelesen und für Timeline-Balken und Aufnahme-Punkte verwendet
  - PTZ-Presets — gespeicherte Positionen im PTZ-Overlay anzeigen und anfahren (ab AgentDVR v7.7.8.0+)
  - Statuszeile zeigt Kameraanzahl im Live-Bereich und Aufnahmen-/Ereignisanzahl im Aufnahmen-Bereich
  - Automatischer Reconnect für alle Stream-Typen nach Netzwerkunterbrechung oder Tab-Wechsel
  - Farbdesign vollständig über die Adapter-Konfiguration anpassbar

## Konfiguration

### Tab: Verbindung

| Einstellung | Beschreibung | Standard |
|-------------|-------------|---------|
| AgentDVR IP | IP-Adresse des AgentDVR-Servers | — |
| Port | AgentDVR HTTP-Port | `8090` |
| Benutzername | Optionaler HTTP-Basic-Auth-Benutzername | — |
| Passwort | Optionales HTTP-Basic-Auth-Passwort | — |
| Poll-Intervall (s) | Wie oft Daten von AgentDVR abgerufen werden (5–3600) | `30` |
| HTTP-Timeout (ms) | Timeout pro API-Anfrage (1000–30000) | `8000` |

### Tab: Funktionen

**Steuerung**

| Einstellung | Beschreibung | Standard |
|-------------|-------------|---------|
| System-Steuertasten | Scharf/Unscharf/Neustart/…-Tasten und Profilauswahl anlegen | `ja` |
| PTZ-Steuertasten | PTZ-Halte-Schalter pro Kamera anlegen | `ja` |
| Stream-URLs generieren | URL-Zustände (Snapshot, MJPEG, MP4) pro Kamera anlegen | `ja` |
| Snapshot als Base64 | Aktuelles Bild bei jedem Poll automatisch als Base64 speichern | `nein` |

**Ereignisse**

| Einstellung | Beschreibung | Standard |
|-------------|-------------|---------|
| Ereignis-Datenpunkte | Aufnahme-Metadaten (neuestes Ereignis, Anzahl, Tags, …) pro Kamera spiegeln | `ja` |
| Alarmfotos speichern | Das Foto jedes Webhook-Alarms im Dateispeicher ablegen (siehe [Alarmfotos](#alarmfotos)) | `ja` |
| Web-Instanz für Foto-Links | Web-Instanz für die `url*`-Links von Alarmfotos und Aufnahmen | automatisch |

**Aufnahmen im Dateispeicher** — siehe [Aufnahmen im Dateispeicher](#aufnahmen-im-dateispeicher)

| Einstellung | Beschreibung | Standard |
|-------------|-------------|---------|
| Letzte Aufnahmen im ioBroker-Dateispeicher bereitstellen | Jede neue Aufnahme laden und pro Kamera vorhalten | `nein` |
| Kameras | Alle Kameras oder eine Auswahl (die Liste braucht eine laufende Instanz) | alle |
| Anzahl gespeicherter Aufnahmen pro Kamera | 1, 2 oder 3 (`rec1` = neueste) | `1` |
| Maximalgröße (MB) | Größere Aufnahmen werden mit Info-Log übersprungen; gilt auch für `sendRecording`/`getRecording` | `50` |
| Download-Timeout (s) | Download und Umwandlung einer Aufnahme (10–900) | `120` |
| Als MP4 bereitstellen | MKV mit ffmpeg in MP4 umpacken (ohne Neukodierung); ohne ffmpeg bleibt es MKV | `ja` |
| ffmpeg-Pfad | Leer = automatische Suche | — |

**Anzeige**

| Einstellung | Beschreibung | Standard |
|-------------|-------------|---------|
| Übersichts-Widget | Einen HTML-Zustand mit allen Kamerakacheln zusammengefasst anlegen | `ja` |

**Proxy**

| Einstellung | Beschreibung | Standard |
|-------------|-------------|---------|
| Medien-Proxy | MJPEG-Streams, Snapshots, Aufnahmen-Vorschaubilder und Videos über ioBroker leiten | `nein` |

**Debug**

| Einstellung | Beschreibung | Standard |
|-------------|-------------|---------|
| Rohe API-JSON speichern | Die vollständige getObjects-Antwort unter `system.raw_getObjects` ablegen | `nein` |

### Tab: Dashboard

**Standardansicht**

| Einstellung | Beschreibung | Standard |
|-------------|-------------|---------|
| Standardansicht | Welcher Tab beim Öffnen des Dashboards aktiv ist: Live oder Aufnahmen | `Live` |
| Offline-Kameras anzeigen | Kamerakacheln auch dann anzeigen, wenn die Kamera offline ist | `ja` |
| Max. Aufnahmen gesamt | Maximale Gesamtanzahl Aufnahmen, die das Dashboard über alle Kameras hinweg anzeigt (neueste zuerst). Unabhängig vom Widget-Limit. | `200` |

**Kameraraster**

| Einstellung | Beschreibung | Standard |
|-------------|-------------|---------|
| Spalten | Anzahl der Rasterspalten (0 = automatisch anhand der Kachelbreite) | `0` |
| Buttons immer sichtbar | Aufnahme-/PTZ-Tasten dauerhaft anzeigen statt nur beim Hover | `nein` |
| Tag-Badge Position | Ecke, in der das Kamera-Namens-Badge auf der Kachel erscheint | `unten rechts` |

**Stream**

| Einstellung | Beschreibung | Standard |
|-------------|-------------|---------|
| Refresh-Intervall (s) | Wie oft das Dashboard Kameradaten neu lädt (10–600) | `60` |
| Automatisch wiederverbinden | MJPEG-, MP4/FLV- und go2rtc-Streams bei Fehler oder Tab-Wechsel automatisch neu verbinden | `ja` |

**Farbdesign** — 7 Farbfelder zur Anpassung der Oberfläche:

| Einstellung | Beschreibung |
|-------------|-------------|
| Hintergrund | Seiten-/Raster-Hintergrundfarbe |
| Kachel (Surface) | Hintergrundfarbe der Kamerakacheln |
| Akzent | Hervorhebungs- / aktive Elementfarbe |
| Text | Primäre Textfarbe |
| Rahmen | Rahmenfarbe der Kacheln |
| Online-Indikator | Farbe des Online-Statuspunkts |
| Offline-Indikator | Farbe des Offline-Statuspunkts |

**Stream-Zuweisung**

Hier wird jeder Kamera individuell eine Stream-Quelle zugewiesen. Das Dropdown listet alle von AgentDVR erkannten Kameras (Mikrofone werden nicht angezeigt).

| Option | Beschreibung |
|--------|-------------|
| MJPEG *(AgentDVR)* | Klassischer MJPEG-Stream von AgentDVR — geringste Latenz, kein Ton |
| MP4 / FLV mit Ton *(AgentDVR)* | FLV-Stream über ioBroker proxied mit flv.js — inklusive Ton, korrektes Seitenverhältnis |
| *Streamname* *(go2rtc)* | WebRTC/MSE-Stream von go2rtc — flüssig, geringe Latenz, Ton-Unterstützung |

**Welche Variante?**

| | MJPEG | MP4 / FLV | go2rtc |
|---|---|---|---|
| Weg zum Browser | direkt von AgentDVR (mit Medien-Proxy über ioBroker) | immer über ioBroker | immer über ioBroker (WebSocket) |
| Start / Latenz | sofort, sehr gering | einige Sekunden Anlauf und Puffer | schnell, gering |
| Ton | nein | ja | ja |
| Datenmenge | hoch (Einzelbilder) | gering (H.264) | gering (H.264) |
| Last auf ioBroker | keine (ohne Medien-Proxy) | jeder Stream läuft durch den Webserver | WebSocket-Weiterleitung |
| Browser | alle | braucht Media Source (flv.js); ältere iPhones/iPads in Safari können scheitern | alle aktuellen |
| Zusätzliche Software | nein | nein | go2rtc-Server |

Empfehlung: MJPEG für die schnelle Übersicht im Heimnetz, MP4 wenn Ton gebraucht wird oder die Bandbreite knapp ist, go2rtc für die beste Qualität, wenn ohnehin ein go2rtc-Server läuft.

> **Hinweis: höchstens 6 Streams pro Server.** Browser öffnen über normales HTTP höchstens 6 gleichzeitige Verbindungen zum selben Server (Adresse + Port). Jede MJPEG- und jede MP4-Kachel hält eine solche Verbindung dauerhaft offen. Ab der 7. Kachel zum selben Server bleibt die Kachel leer — ohne Fehlermeldung und ohne Logeintrag. MJPEG ohne Medien-Proxy zählt beim AgentDVR-Server, MP4 (und MJPEG mit Medien-Proxy) beim ioBroker-Server. Abhilfe bei mehr als 6 Kameras: Kameras auf beide Varianten verteilen (z. B. 6× MJPEG direkt + Rest MP4), einzelne Kameras auf go2rtc stellen (WebSocket, zählt nicht mit) oder Kameras im Filter ausblenden.

Die go2rtc-Streamnamen werden automatisch vom go2rtc-Server abgerufen, wenn das Admin-UI geöffnet ist. Falls der Browser go2rtc nicht direkt erreichen kann (z. B. Mixed-Content bei HTTPS), holt der Adapter sie serverseitig als Fallback.

**go2rtc-URL** *(erscheint nur, wenn mindestens eine Kamera einen go2rtc-Stream nutzt)*

| Einstellung | Beschreibung | Beispiel |
|-------------|-------------|---------|
| go2rtc-URL | Basis-URL der go2rtc-Instanz | `http://192.168.1.10:1984` |

> **Hinweis:** go2rtc muss bereits installiert und die Streams dort konfiguriert sein. Der Adapter liest nur die Stream-Liste und proxied den WebSocket — er konfiguriert go2rtc nicht.

### Tab: Widget (Galerie-Widget pro Kamera)

**Allgemein**

| Einstellung | Beschreibung | Standard |
|-------------|-------------|---------|
| Widget aktivieren | HTML-Galerie-Widget pro Kamera erzeugen | `ja` |
| Widget-Modus | `Kein JS` — reines HTML/CSS, überall einbettbar; `JS` — vollständige Interaktivität mit Suche und Tag-Filter | `Kein JS` |

**Layout**

| Einstellung | Beschreibung | Standard |
|-------------|-------------|---------|
| Max. Einträge | Maximale Anzahl der im Widget angezeigten Aufnahmen | `20` |
| Min. Spaltenbreite (px) | Mindestbreite einer Thumbnail-Spalte | `150` |
| Max. Modal-Breite (px) | Maximale Breite des Video-Wiedergabe-Modals | `900` |

**Tags**

| Einstellung | Beschreibung | Standard |
|-------------|-------------|---------|
| Tags anzeigen | Aufnahme-Tags auf jedem Thumbnail anzeigen | `ja` |
| Tag-Badge Position | Ecke, in der Tags auf dem Thumbnail erscheinen | `unten links` |

**Filter**

| Einstellung | Beschreibung | Standard |
|-------------|-------------|---------|
| Neueste zuerst | Aufnahmen absteigend nach Datum sortieren | `ja` |
| Suche anzeigen | Textsuchfeld im JS-Modus einblenden | `nein` |
| Kompakt-Modus | Dichteres Layout mit kleineren Thumbnails | `nein` |
| Standard-Tag | Diesen Tag-Filter beim Laden des Widgets vorauswählen | — |
| Vorschaugröße | `Klein` / `Mittel` / `Groß` | `Mittel` |

**Player**

| Einstellung | Beschreibung | Standard |
|-------------|-------------|---------|
| Live-Seitenverhältnis | Seitenverhältnis der Live-Vorschau, z. B. `16/9` | — |
| Player-URL | Benutzerdefinierte URL für den Video-Player im Widget | — |

**Farbdesign** — 5 Farbfelder + Border-Radius:

| Einstellung | Beschreibung |
|-------------|-------------|
| Karten-Hintergrund | Hintergrundfarbe der Widget-Karten |
| Tag-Hintergrund | Hintergrundfarbe der Tag-Chips |
| Tag-Text | Textfarbe der Tag-Chips |
| Akzent | Hervorhebungsfarbe |
| Modal-Hintergrund | Hintergrundfarbe des Video-Modals |
| Border-Radius (px) | Abrundungsradius der Kartenecken | `4` |

### Tab: Benachrichtigungen

Jeder Punkt ist optional und anfangs aus. Die Benachrichtigungen gehen an das ioBroker-Benachrichtigungssystem; den Adapter **notification-manager** installieren und dort bei *Agent DVR* wählen, wohin welche Art geht (Telegram, E-Mail, …).

| Einstellung | Beschreibung | Standard |
|-------------|-------------|---------|
| Kamera offline | Eine in Agent DVR eingeschaltete Kamera ist die eingestellte Zeit nicht verbunden | `nein` |
| Kamera wieder online | Nur nach einer Offline-Benachrichtigung, mit der Dauer des Ausfalls | `nein` |
| Agent-DVR-Server offline / wieder online | Der Agent-DVR-Server antwortet die eingestellte Zeit nicht | `nein` |
| Offline nach (Minuten) | Ausfalldauer, ab der gemeldet wird (1–1440) | `10` |
| Person / Tier / Fahrzeug erkannt | Erkennungs-Tags von Agent DVR (`people`, `dog_cat`, `vehicle`, …) | `nein` |
| Sonstige Erkennungen | Alle anderen Tags, z. B. von eigenen KI-Modellen (reine Bewegung `detected`, von Hand ausgelöst `trigger` und `timelapse` sind keine Erkennung und werden nicht gemeldet) | `nein` |
| Neue Aufnahme | Agent DVR hat eine neue Aufnahme gemacht | `nein` |
| Kameras | Liste aller Kameras mit Haken; Kameras ohne Haken senden keine Benachrichtigungen. Neue Kameras sind automatisch angehakt, Umbenennen in Agent DVR schadet nicht | alle angehakt |

Erkennungen und neue Aufnahmen brauchen *Ereignis-Datenpunkte* oder das Widget (Reiter Funktionen).

### Tab: Erweitert

| Einstellung | Beschreibung | Standard |
|-------------|-------------|---------|
| Max. Rekursionstiefe | Wie viele Ebenen tief das API-JSON in Datenpunkte umgewandelt wird (1–10) | `6` |
| Max. Array-Einträge | Maximale Anzahl der gespiegelten Array-Elemente pro Eigenschaft (1–500) | `30` |
| Tags dynamisch | Für jeden eindeutigen Aufnahme-Tag automatisch einen Datenpunkt anlegen | `nein` |
| Tags ignorieren (kommagetrennt) | Aufnahme-Tags, die bei Ereignis-Datenpunkten ausgeschlossen werden | — |
| Tag-Filter (kommagetrennt) | Nur Aufnahmen mit diesen Tags als Ereignis-Datenpunkte anlegen | — |

## Live-Dashboard

Das eingebaute Live-Dashboard ist erreichbar unter `http://<iobroker>:<webport>/agent-dvr.0/`.
Eine zweite Instanz ist unter `/agent-dvr.1/` erreichbar, eine dritte unter `/agent-dvr.2/` usw.

**Funktionen:**
- Kameraindividuelle Stream-Auswahl: MJPEG, MP4/FLV mit Ton (via flv.js) oder go2rtc WebRTC/MSE
- Kamera-Filter-Schaltfläche (Trichter-Symbol, oben rechts im Header) — öffnet ein Popover mit Checkboxen pro Kamera und „Alle"-Toggle; Badge zeigt Anzahl verborgener Kameras; Zustand im localStorage gespeichert
- Vollbildansicht mit PTZ-Overlay, Aufnahme-, Ton- und nativer Browser-Vollbild-Schaltfläche; Header blendet sich nach 3 s Inaktivität aus
- Echtzeit-Bewegungs- (gelber Rahmen) und Alarm-Indikatoren (oranger Rahmen) via Socket.io
- Automatischer Reconnect: MJPEG und FLV bei Fehler; go2rtc bei unerwartetem WebSocket-Close oder 10 s ohne Bild
- Aufnahmen-Tab mit Raster-, Timeline- und Ereignisprotokoll-Ansicht, Suche, ausklappbarem Tag-Filter und Video-Player mit Vor-/Zurück-Navigation
- Tag-Filter splittet AgentDVRs kommagetrennte Tags in einzelne Chips — jeder Tag einzeln filterbar
- Aufnahme löschen aus dem Video-Player-Modal oder per Mehrfachauswahl (Langer Druck → Checkbox-Modus, Sammel-Löschen, ab AgentDVR v7.7.8.0+)
- Aufnahmen-Anzeigeeinstellungen — ⚙ Zahnrad im Auswahl-/Löschen-Balken; Schieberegler für Rasterspaltengröße, Override für maximale Aufnahmen und Badge-Toggle — alles im localStorage gespeichert
- „Neue Aufnahmen"-Badge am Aufnahmen-Tab — zeigt an, wie viele Aufnahmen seit dem letzten Tab-Besuch hinzugekommen sind; der Ausgangswert wird im localStorage des Browsers gespeichert und ist gerätebezogen (nicht geräte- oder browserübergreifend synchronisiert)
- Kamerafarben werden aus AgentDVR gelesen und für Timeline-Balken und Aufnahme-Punkte verwendet
- PTZ-Presets — gespeicherte Positionen im PTZ-Overlay anzeigen und anfahren; ein Selektor-Datenpunkt pro Kamera (ab AgentDVR v7.7.8.0+)
- Statuszeile zeigt Kameraanzahl, CPU-/RAM-Auslastung und freien Festplattenspeicher
- Farbdesign über die Adapter-Konfiguration einstellbar

### go2rtc WebRTC-Streams

[go2rtc](https://github.com/AlexxIT/go2rtc) liefert flüssige, latenzarme WebRTC/MSE-Streams mit Ton.

**Einrichtung:**
1. go2rtc installieren und starten, Kamera-Streams in der go2rtc-Konfiguration einrichten.
2. Im Adapter-Admin → Tab *Dashboard* → *Stream-Zuweisung* für jede Kamera den gewünschten go2rtc-Streamnamen aus dem Dropdown wählen.
3. Die **go2rtc-URL** eintragen, die unterhalb der Tabelle erscheint (z. B. `http://192.168.1.10:1984`).
4. Speichern und Adapter neu starten. Der Adapter proxied den WebSocket-Traffic über ioBroker, um Browser-CORS-Probleme zu umgehen.

## Medien-Proxy

Der Adapter kann alle Medien über ioBroker leiten, sodass der Browser keine direkte Verbindung zu AgentDVR benötigt. Den **Medien-Proxy** aktivierst du im Tab „Funktionen".

| Was wird geleitet | Proxy aus | Proxy an |
|-------------------|-----------|----------|
| MJPEG-Livestream | direkte AgentDVR-URL | `/agent-dvr.0/api/mjpeg?oid=…` |
| Snapshot | direkte AgentDVR-URL | `/agent-dvr.0/api/snap?oid=…` |
| Aufnahmen-Vorschaubilder | direkte AgentDVR-URL | `/agent-dvr.0/api/thumb?oid=…` |
| Aufnahmen-Videos | direkte AgentDVR-URL | `/agent-dvr.0/api/media?oid=…` |
| FLV-Livestream | **immer über ioBroker** | **immer über ioBroker** |
| go2rtc-WebSocket | **immer über ioBroker** | **immer über ioBroker** |

FLV und go2rtc laufen unabhängig von der Einstellung immer über ioBroker — der Browser kann diese Endpunkte aus technischen Gründen nicht direkt ansprechen (Browser-Cross-Origin-Beschränkung).

### Wann einschalten

- Du rufst das Dashboard von außerhalb deines Heimnetzes auf, wo AgentDVR vom Browser aus nicht direkt erreichbar ist
- Nur ioBroker ist nach außen erreichbar (z. B. über einen Reverse-Proxy oder VPN nur zu ioBroker)

### Wann ausgelassen lassen

- Browser und AgentDVR sind im gleichen Netzwerk (lokaler Zugriff)
- Direktverbindung ist schneller — kein Umweg, geringere Latenz
- Weniger Last auf dem ioBroker-Server — Streams müssen nicht durch Node.js laufen

### Sicherheit

Dieser Adapter speichert deine AgentDVR-Admin-Zugangsdaten und stellt `system.control.purge`, `system.control.restart` und `system.control.unblockExternal` als per Knopfdruck schreibbare Zustände bereit — wer den ioBroker-Web-Port erreichen kann, kann damit Aufnahmen löschen, AgentDVR neu starten oder dessen externe Zugriffssperre deaktivieren. **Stelle sicher, dass `iobroker.web` eine Authentifizierung aktiviert hat, bevor ioBroker außerhalb deines LANs erreichbar gemacht wird** (direkt oder über einen Reverse-Proxy) — das ist bei vielen ioBroker-Installationen nicht der Standard.

> Die Einstellung wird sofort nach dem Speichern wirksam — kein Neustart erforderlich.

## Datenpunkte

`<cam>` steht für `cam_<oid>_<name>`, z. B. `cam_8_Reolink`.

### System

| Datenpunkt | Typ | R/W | Beschreibung |
|-----------|-----|-----|-------------|
| `system.online` | boolean | R | Verbindung zu AgentDVR aktiv |
| `system.lastUpdate` | string | R | ISO-Zeitstempel des letzten erfolgreichen Polls |
| `system.lastPoll` | number | R | Unix-Zeitstempel des letzten Polls |
| `system.cameraCount` | number | R | Anzahl erkannter Kameras |
| `system.disk_free_gb` | number | R | Freier Speicherplatz in GB |
| `system.settings.*` | verschieden | R | Flachgeklopfte AgentDVR-Servereinstellungen |
| `system.stats.*` | verschieden | R | CPU-/RAM-/Festplatten-Statistiken |
| `system.status.*` | verschieden | R | Systemstatus (scharf, Geräte, Version, …) |
| `system.raw_getObjects` | string | R | Rohe getObjects-JSON (wenn aktiviert) |

### Systemsteuerung *(erfordert „System-Steuertasten")*

| Datenpunkt | Typ | R/W | Beschreibung |
|-----------|-----|-----|-------------|
| `system.control.arm` | Taste | W | System scharf schalten |
| `system.control.disarm` | Taste | W | System unscharf schalten |
| `system.control.allOn` | Taste | W | Alle Geräte einschalten |
| `system.control.allOff` | Taste | W | Alle Geräte ausschalten |
| `system.control.reloadConfig` | Taste | W | AgentDVR-Konfiguration neu laden |
| `system.control.reloadObjects` | Taste | W | Objekte neu laden |
| `system.control.runStorageMgmt` | Taste | W | Speicherverwaltung ausführen |
| `system.control.blockExternal` | Taste | W | Externen Zugriff sperren |
| `system.control.unblockExternal` | Taste | W | Externen Zugriff freigeben |
| `system.control.restart` | Taste | W | AgentDVR neu starten |
| `system.control.refresh` | Taste | W | Sofortigen Poll erzwingen |
| `system.profile.selector` | number | R/W | Aktiver Profilindex — Dropdown (0 = Zuhause, 1 = Weg, …) |
| `system.profile.list` | string | R | Verfügbare Profile als JSON-Array |

### Pro Kamera

| Datenpunkt | Typ | R/W | Beschreibung |
|-----------|-----|-----|-------------|
| `<cam>.name` | string | R | Kameraname |
| `<cam>.data.online` | boolean | R | Kamera ist in Agent DVR eingeschaltet |
| `<cam>.data.connected` | boolean | R | Stream ist verbunden |
| `<cam>.status.online` | boolean | R | Kamera ist in Agent DVR eingeschaltet (sagt nichts über die Erreichbarkeit) |
| `<cam>.status.connected` | boolean | R | Kamera erreichbar: Agent DVR bekommt ihr Bild (Rolle `indicator.reachable`) |
| `<cam>.status.offlineSince` | number | R | Zeitpunkt, seit dem die Kamera nicht verbunden ist (leer, wenn verbunden) |
| `<cam>.status.offlineAlarm` | boolean | R | Länger als die eingestellte Zeit nicht verbunden (Reiter Benachrichtigungen) |
| `<cam>.data.recording` | boolean | R | Nimmt gerade auf |
| `<cam>.data.detected` | boolean | R | Bewegung/Objekt erkannt |
| `<cam>.data.detectorActive` | boolean | R | Bewegungserkennung aktiv |
| `<cam>.data.alertsActive` | boolean | R | Alarme aktiv |
| `<cam>.data.alerted` | boolean | R | Alarm gerade ausgelöst |
| `<cam>.data.scheduleActive` | boolean | R | Zeitplan aktiv |
| `<cam>.data.width` / `height` | number | R | Stream-Auflösung |
| `<cam>.data.*` | verschieden | R | Alle weiteren Geräteeigenschaften von AgentDVR |
| `<cam>.snapshot_b64` | string | R | Aktuelles Bild als `data:image/jpeg;base64,…` (Rolle `media.picture`) |
| `<cam>.control.record` | Taste | W | Aufnahme starten |
| `<cam>.control.recordStop` | Taste | W | Aufnahme stoppen |
| `<cam>.control.recordRestart` | Taste | W | Aufnahme neu starten |
| `<cam>.control.triggerRecord` | Taste | W | Aufnahme auslösen (läuft bis Timeout) |
| `<cam>.control.snapshot` | Taste | W | AgentDVR anweisen, Snapshot auf Disk zu speichern |
| `<cam>.control.refreshSnapshotB64` | Taste | W | Aktuelles Bild abrufen und in `snapshot_b64` schreiben |
| `<cam>.control.detect` | Taste | W | Bewegungserkennung auslösen |
| `<cam>.control.alertOn` | Taste | W | Alarme aktivieren |
| `<cam>.control.alertOff` | Taste | W | Alarme deaktivieren |
| `<cam>.control.switchOn` | Taste | W | Kamera einschalten |
| `<cam>.control.switchOff` | Taste | W | Kamera ausschalten |
| `<cam>.control.objectDetectOn` | Taste | W | Objekterkennung einschalten *(nur Kameras)* |
| `<cam>.control.objectDetectOff` | Taste | W | Objekterkennung ausschalten *(nur Kameras)* |
| `<cam>.control.scheduleOn` | Taste | W | Gerätezeitplan aktivieren |
| `<cam>.control.scheduleOff` | Taste | W | Gerätezeitplan deaktivieren |
| `<cam>.control.detectorOn` | Taste | W | Bewegungsmelder aktivieren |
| `<cam>.control.detectorOff` | Taste | W | Bewegungsmelder deaktivieren |
| `<cam>.control.sensitivityMin` | Zahl 0–100 | R/W | Empfindlichkeit — untere Schwelle *(nur Kameras)* |
| `<cam>.control.sensitivityMax` | Zahl 0–100 | R/W | Empfindlichkeit — obere Schwelle *(nur Kameras)* |
| `<cam>.control.sensitivityGain` | Zahl 0–100 | R/W | Empfindlichkeit — Verstärkung *(nur Kameras)* |
| `<cam>.control.recOnAlert` | Taste | W | „Bei Alarm aufnehmen" aktivieren |
| `<cam>.control.recOnDetect` | Taste | W | „Bei Erkennung aufnehmen" aktivieren |
| `<cam>.control.purge` | Taste | W | Alle Aufnahmen dieser Kamera löschen |

### PTZ *(erfordert „PTZ-Steuertasten")*

| Datenpunkt | Typ | R/W | Beschreibung |
|-----------|-----|-----|-------------|
| `<cam>.control.ptz.left` | Schalter | R/W | Links schwenken (halten = weiter bewegen) |
| `<cam>.control.ptz.right` | Schalter | R/W | Rechts schwenken |
| `<cam>.control.ptz.up` | Schalter | R/W | Nach oben neigen |
| `<cam>.control.ptz.down` | Schalter | R/W | Nach unten neigen |
| `<cam>.control.ptz.upLeft` | Schalter | R/W | Diagonal oben-links |
| `<cam>.control.ptz.upRight` | Schalter | R/W | Diagonal oben-rechts |
| `<cam>.control.ptz.downLeft` | Schalter | R/W | Diagonal unten-links |
| `<cam>.control.ptz.downRight` | Schalter | R/W | Diagonal unten-rechts |
| `<cam>.control.ptz.zoomIn` | Schalter | R/W | Heranzoomen |
| `<cam>.control.ptz.zoomOut` | Schalter | R/W | Herauszoomen |
| `<cam>.control.ptz.stop` | Taste | W | PTZ-Bewegung stoppen |
| `<cam>.control.ptz.center` | Taste | W | Mitte-/Ausgangsposition anfahren |
| `<cam>.control.ptz.preset` | Zahl | R/W | Preset-Selektor — Index schreiben um die Position anzufahren; States-Enum enthält die Preset-Namen (ab AgentDVR v7.7.8.0+) |

### Stream-URLs *(erfordert „Stream-URLs generieren")*

| Datenpunkt | Typ | R/W | Beschreibung |
|-----------|-----|-----|-------------|
| `<cam>.urls.snapshot` | string | R | URL zum aktuellen JPEG-Snapshot *(nur Kameras)* |
| `<cam>.urls.photo` | string | R | URL zum Foto-Endpoint *(nur Kameras)* |
| `<cam>.urls.mjpeg` | string | R | URL zum MJPEG-Livestream *(nur Kameras)* |
| `<cam>.urls.mp4` | string | R | URL zum MP4-Livestream *(nur Kameras)* |
| `<mic>.urls.audio_mp3` | string | R | URL zum MP3-Audiostream *(nur Mikrofone)* |
| `<mic>.urls.audio_ogg` | string | R | URL zum OGG-Audiostream *(nur Mikrofone)* |

### Ereignisse / Galerie

| Datenpunkt | Typ | R/W | Beschreibung |
|-----------|-----|-----|-------------|
| `<cam>.events.*` | verschieden | R | Metadaten der letzten Aufnahme — erfordert „Ereignis-Datenpunkte" |
| `<cam>.recordings.*` | verschieden | R | Gespeicherte Aufnahmen (`file1`, `uri1`, `url1`, `name1`, `ts1`, …) — erfordert „Letzte Aufnahmen im ioBroker-Dateispeicher bereitstellen" |
| `<cam>.widget_recordings` | string | R | HTML-Aufnahmegalerie — erfordert „Galerie-Widget" |
| `<cam>.widget_live` | string | R | HTML-Live-Einzelkachel der Kamera — erfordert „Galerie-Widget"; Standbild wird bei jedem Adapter-Poll aktualisiert |
| `<cam>.widget_data` | string | R | Aufnahmen als JSON für die Web-Komponenten (die letzten 500) — erfordert „Galerie-Widget" oder „Ereignis-Datenpunkte" |

## Webhook

Der Adapter stellt einen Webhook-Endpunkt bereit, der einen sofortigen vollständigen Poll auslöst:

```
GET http://<iobroker>:<webport>/agent-dvr.0/webhook
```

`agent-dvr.0` durch die tatsächliche Instanznummer ersetzen (`agent-dvr.1` usw.) wenn mehrere Instanzen laufen.

Diese URL als **Action** in AgentDVR eintragen (Kamera → Bearbeiten → Alarme → Actions → URL), um bei abgeschlossenen Aufnahmen oder Alarmen sofortige Aktualisierungen zu erhalten. Der Adapter holt dann sofort alle Kameradaten, Aufnahmen und Systemstats neu — ohne auf den nächsten Poll-Zyklus warten zu müssen.

Gibt `{"ok":true}` bei Erfolg zurück.

### Schneller Alarm pro Kamera

Kamera-ID anhängen, damit der Adapter weiß, welche Kamera ausgelöst hat:

```
GET http://<iobroker>:<webport>/agent-dvr.0/webhook?oid={ID}&ot={OT}
```

`{ID}` und `{OT}` sind AgentDVR-Tags und werden von AgentDVR ersetzt. Der Adapter setzt dann **sofort** `<cam>.events.webhook` kurz auf `true` — noch bevor Daten abgeholt werden — und fragt danach alles ab. Die Action auf *Bewegung erkannt* legen. Mit aktivierten Alarmfotos wird das Foto sofort gespeichert — den passenden Trigger zeigt [Bilder für VIS und Skripte](#bilder-für-vis-und-skripte). AgentDVR ruft die Action oft mehrfach pro Bewegung auf; weitere Aufrufe derselben Kamera innerhalb von 20 s aktualisieren nur die Daten und lösen nicht erneut aus. `<cam>.events.webhookParams` enthält alle Parameter des letzten Aufrufs als JSON (plus `ts`), geschrieben vor dem Puls und auch während der Sperrzeit — beliebige AgentDVR-Tags an die URL hängen (z. B. `&ai={AI}&zone={ZONE}&name={NAME}`) und im eigenen Skript auswerten.

Ohne `oid` löst der Webhook nur einen vollständigen Poll aus. URL-Parameter landen auf Debug-Ebene im Log der Web-Instanz.

Für die Web-Instanz, die die Action aufruft, `http` verwenden — selbst signierte Zertifikate lehnt AgentDVR ohne Meldung ab.

### Alarmfotos

Mit **Alarmfotos speichern** (Standard: an) legt jeder Webhook-Aufruf mit `?oid={ID}` zusätzlich das aktuelle Foto in voller Auflösung (`photo.jpg`) im ioBroker-Dateispeicher ab. Pro Kamera bleiben die letzten 3 Fotos erhalten:

| Datenpunkt | Inhalt |
|---|---|
| `<cam>.alertPhotos.grab1` … `grab3` | Absoluter Dateipfad des Fotos (`grab1` = neuestes) |
| `<cam>.alertPhotos.url1` … `url3` | http(s)-Link über die Web-Instanz, z. B. `http://192.168.1.10:8082/agent-dvr.0/photos/cam_8_Reolink/grab1.jpg` — für TV-, Kiosk- oder andere Apps, die nur Web-Links annehmen |
| `<cam>.alertPhotos.uri1` … `uri3` | ioBroker-Datei-URI, z. B. `iobfile://agent-dvr.0/cam_8_Reolink/grab1.jpg` |
| `<cam>.alertPhotos.ts1` … `ts3` | Zeitpunkt des Fotos |

Dateien: `<namespace>/<cam>/grab1.jpg` … `grab3.jpg` (z. B. `agent-dvr.0/cam_8_Reolink/grab1.jpg`). Bei jedem neuen Foto rotieren sie (grab1 → grab2 → grab3). `ts1` wird **zuletzt** geschrieben, wenn die Datei fertig ist — auf `ts1` triggern und das Foto per Telegram senden, ohne HTTP-Abfrage (siehe [Telegram](#telegram)). Der Dateipfad in `grab1`–`grab3` gilt nur, wenn der Dateispeicher auf der lokalen Platte liegt (Standard); `uri1`–`uri3` funktionieren mit jedem Speicher.

### Übersicht *(erfordert „Übersichts-Widget")*

| Datenpunkt | Typ | R/W | Beschreibung |
|-----------|-----|-----|-------------|
| `widget_live_overview` | string | R | HTML-Kachelraster aller Kameras — Standbilder werden bei jedem Adapter-Poll aktualisiert |
| `widget_config` | string | R | Widget-Einstellungen, Kameras und Texte als JSON für die Web-Komponenten (immer geschrieben, ohne Zugangsdaten) |

## Aufnahmen im Dateispeicher

Mit **Letzte Aufnahmen im ioBroker-Dateispeicher bereitstellen** (Tab *Funktionen*, standardmäßig aus) lädt der Adapter jede neue Aufnahme einer Kamera von AgentDVR, sobald sie in der Aufnahmeliste erscheint (in dem Moment, in dem `<cam>.events.new` pulst — *Ereignis-Datenpunkte* müssen also an sein), und legt sie im ioBroker-Dateispeicher ab. Der Download landet im Arbeitsspeicher, nie in einer temporären Datei. Wie bei den Alarmfotos bleiben pro Kamera die letzten 1, 2 oder 3 Aufnahmen erhalten (Einstellung *Anzahl gespeicherter Aufnahmen pro Kamera*, Standard 1):

| Datenpunkt | Inhalt |
|---|---|
| `<cam>.recordings.file1` … `file3` | Absoluter Dateipfad, z. B. `/opt/iobroker/iobroker-data/files/agent-dvr.0/cam_8_Reolink/rec1.mp4` (`1` = neueste) |
| `<cam>.recordings.uri1` … `uri3` | ioBroker-Datei-URI, z. B. `iobfile://agent-dvr.0/cam_8_Reolink/rec1.mp4` |
| `<cam>.recordings.url1` … `url3` | http(s)-URL über die Web-Instanz, z. B. `http://192.168.1.10:8082/agent-dvr.0/recordings/cam_8_Reolink/rec1.mp4` (Spulen möglich) |
| `<cam>.recordings.name1` … `name3` | Ursprünglicher AgentDVR-Dateiname, z. B. `8_2026-11-12_15-55-29_931.mkv` |
| `<cam>.recordings.ts1` … `ts3` | Zeitpunkt der Aufnahme |

Dateien: `<namespace>/<cam>/rec1.mp4` (bzw. `.mkv`) … `rec3`. Bei jeder neuen Aufnahme rücken sie nach (rec1 → rec2 → rec3), die älteste wird gelöscht. Wird die Anzahl verringert, werden die überzähligen Dateien und Datenpunkte beim nächsten Start entfernt. Der Speicherplatz bleibt fest: Anzahl × Maximalgröße pro Kamera. Aufnahmen über der *Maximalgröße* (Standard 50 MB) werden mit einem Info-Log übersprungen. `ts1` wird **zuletzt** geschrieben, wenn die Datei vollständig ist — als Trigger verwenden.

**Einschränkung Dateispeicher:** `file1`–`file3` enthalten nur dann einen Pfad, wenn der ioBroker-Dateispeicher auf der lokalen Platte liegt (Standard: Datei-/jsonl-Objekt-DB). Mit Redis oder einer anderen nicht dateibasierten Objekt-DB bleiben sie leer — dann `uri*` (Telegram ab 6, Skripte) oder `url*` verwenden, die mit jedem Speicher funktionieren.

### Was passiert, wenn…

- **…die Option eingeschaltet wird:** beim nächsten Start (Speichern der Einstellungen startet die Instanz neu) bekommt jede ausgewählte Kamera ihre aktuelle letzte Aufnahme, wenn Platz 1 leer ist oder eine ältere enthält — eine Kamera nach der anderen, mit Größenlimit. Danach wird jede neue Aufnahme abgelegt, sobald sie erscheint.
- **…eine Kamera neu ausgewählt wird:** wie oben, sie bekommt sofort ihre aktuelle letzte Aufnahme.
- **…in AgentDVR eine Kamera hinzukommt:** sie erscheint beim nächsten Poll (die Kameraliste in den Einstellungen kommt live von der laufenden Instanz); mit *Alle Kameras* wird sie wie die anderen befüllt und gespeichert.
- **…eine Kamera abgewählt wird:** beim nächsten Start werden ihre `recordings`-Datenpunkte und ihre Dateien `rec1`–`rec3` und `send.*` gelöscht.
- **…die Option ausgeschaltet wird:** beim nächsten Start werden die `recordings`-Datenpunkte und die `rec*`/`send.*`-Dateien aller Kameras gelöscht.
- **…eine Kamera aus AgentDVR entfernt wird:** ihre Datenpunkte werden wie bisher entfernt, und ihr ganzer Ordner im Dateispeicher (`agent-dvr.0/<cam>/` — Aufnahmen, `send.*` und Alarmfotos) wird gelöscht. Meldet AgentDVR plötzlich gar keine Kamera, wird nichts gelöscht (vermutlich ein Aussetzer).
- **…eine ausgewählte Kamera nicht mehr existiert:** die Einstellungen zeigen sie als *„<cam> (nicht mehr in AgentDVR)“*, damit man sie abwählen kann; der Adapter ignoriert sie einfach.

`send.mp4|mkv` (von `sendRecording`/`getRecording` für Aufnahmen, die in keinem Platz liegen) bleibt bestehen, bis die Aufnahmen der Kamera aufgeräumt werden — eine Datei pro Kamera, wird jedes Mal überschrieben.

### MP4 und ffmpeg

AgentDVR nimmt als MKV auf. Mit **Als MP4 bereitstellen** (Standard: an) packt der Adapter die MKV mit ffmpeg in MP4 um — nur der Container ändert sich, Video und Ton werden kopiert, das dauert deutlich unter einer Sekunde. HEVC-Videos (H.265) bekommen das `hvc1`-Tag, damit Apple-Geräte und Telegram sie abspielen. Passt der Audio-Codec nicht in MP4, wird ohne Ton umgepackt (einmal geloggt). Ohne ffmpeg wird die MKV unverändert bereitgestellt (ein Info-Log).

ffmpeg wird **nicht** mitgeliefert. Der Adapter sucht es beim Start und auf Anforderung: Einstellung *ffmpeg-Pfad* → `ffmpeg` über `PATH` → `/usr/bin/ffmpeg`, `/usr/local/bin/ffmpeg`, `/opt/homebrew/bin/ffmpeg`, `C:\ffmpeg\bin\ffmpeg.exe`, `%ProgramFiles%\ffmpeg\bin\ffmpeg.exe`. Das Ergebnis steht in `info.ffmpeg` (z. B. `6.1.1 (/usr/bin/ffmpeg)` oder `not found`) und in den Einstellungen neben der MP4-Option, mit einem Knopf **Erneut suchen**. ffmpeg mit dem Paketmanager des Systems installieren:

| System | Befehl |
|---|---|
| Debian, Ubuntu, Raspberry Pi OS | `apt install ffmpeg` |
| Alpine (Docker) | `apk add ffmpeg` |
| Fedora | `dnf install ffmpeg` |
| macOS (Homebrew) | `brew install ffmpeg` |
| Windows | `winget install ffmpeg` |

Den Befehl wie auf dem System üblich als Administrator/root ausführen. Danach in den Einstellungen *Erneut suchen* drücken (oder die Instanz neu starten).

### Aufnahmen verschicken: `sendRecording` und `getRecording`

`sendRecording` stellt eine Aufnahme im Dateispeicher des Adapters bereit und schickt sie als Video an eine Messenger-Instanz. Eine bereits gespeicherte Aufnahme (`recordings.*`) wird direkt verwendet; jede andere wird in den Arbeitsspeicher geladen, auf Wunsch in MP4 umgewandelt und in eine feste Datei pro Kamera geschrieben, `agent-dvr.0/<cam>/send.mp4` (bzw. `.mkv`), die jedes Mal überschrieben wird — der Speicherplatz bleibt also fest:

```js
sendTo('agent-dvr.0', 'sendRecording', {
    camera: 'cam_8_Reolink',      // Ordner-ID, AgentDVR-oid (8) oder Kameraname
    recording: 'last',            // 'last' (neueste in AgentDVR), 1-3 (gespeicherter Platz) oder ein AgentDVR-Dateiname
    target: 'telegram.0',         // Instanz, die das Video bekommt
    caption: 'Bewegung an der Haustür',
    // user: 'Max', chatId: 123, // optional, wird an Telegram durchgereicht
    // mp4: true,                 // optional, übersteuert „Als MP4 bereitstellen"
}, res => {
    if (!res.ok) log(res.error, 'warn'); // z. B. zu groß für Telegram
});
```

Die Nachricht an das Ziel ist `{ text: 'iobfile://agent-dvr.0/<cam>/<datei>', type: 'video', fileName: '<name>.mp4', width, height, duration, caption, user, chatId }` — Telegram ab Version 6 liest die Datei selbst aus dem Dateispeicher. `width`, `height` und `duration` liest der Adapter aus der Videodatei: Telegram erkennt sie bei größeren Bot-Uploads nicht selbst und zeigt das Video im Chat sonst bis zum Öffnen im falschen Seitenverhältnis. Andere Ziele bekommen stattdessen den absoluten Dateipfad (bzw. die URI, wenn der Dateispeicher nicht auf der lokalen Platte liegt). Die Antwort ist `{ ok, error?, fileName, format, mime, size, uri, url, file, width, height, duration }`. Eine Aufnahme, die AgentDVR noch schreibt, wird verschickt, sobald sie fertig ist. **Telegram-Bots können nur Dateien bis 50 MB senden**; größere Aufnahmen werden mit einer klaren Fehlermeldung abgelehnt — schon vor dem Download, wenn AgentDVR die Größe bereits listet.

> **Über den ioBroker-Nachrichtenbus gehen keine Videodaten.** Große Nachrichten (zig MB) können die States-DB und damit den ganzen ioBroker blockieren. Deshalb gibt der Adapter nur den Dateiverweis weiter und verweigert jede Nachricht oder Antwort mit Binärdaten.

Jede neue Aufnahme an Telegram schicken (ohne Blockly):

```js
on({ id: 'agent-dvr.0.cam_8_Reolink.events.new', val: true }, () => {
    sendTo('agent-dvr.0', 'sendRecording', { camera: 'cam_8_Reolink', recording: 'last', target: 'telegram.0', caption: 'Neue Aufnahme' });
});
```

Ist der Dateispeicher eingeschaltet, stattdessen auf `recordings.ts1` triggern und die gespeicherte Kopie senden (`recording: 1`):

```js
on({ id: 'agent-dvr.0.cam_8_Reolink.recordings.ts1', change: 'ne', ack: true }, () => {
    sendTo('agent-dvr.0', 'sendRecording', { camera: 'cam_8_Reolink', recording: 1, target: 'telegram.0', caption: 'Neue Aufnahme' });
});
```

> **Tipp: das richtige Seitenverhältnis im Chat.** Schickst du die Videodatei selbst an Telegram (Telegram-Block in Blockly, `recordings.file1`/`uri1`), zeigt Telegram größere Videos in der Chat-Vorschau oft im falschen Format (z. B. 3:4), bis man sie öffnet — Telegram liest die Bildgröße bei größeren Bot-Uploads nicht selbst aus. `sendRecording` liest Breite, Höhe und Dauer aus der Videodatei und gibt sie mit, so läuft das Video im Chat sofort im Seitenverhältnis der Kamera. Nichts einzustellen — es klappt einfach, wenn du `sendRecording` nimmst.

`getRecording` nimmt dieselben `camera`, `recording` und `mp4`, stellt die Aufnahme genauso bereit und liefert nur, wo sie liegt: `{ ok, error?, fileName, mime, format, size, uri, url, file, width, height, duration }`. Die Datei liest das Skript selbst, z. B.:

```js
sendTo('agent-dvr.0', 'getRecording', { camera: 'cam_8_Reolink', recording: 'last' }, res => {
    if (!res.ok) return log(res.error, 'warn');
    // res.uri = 'iobfile://agent-dvr.0/cam_8_Reolink/send.mp4', res.url = http-Link, res.file = lokaler Pfad
    readFile('agent-dvr.0', res.uri.replace('iobfile://agent-dvr.0/', ''), (err, data) => { /* … */ });
});
```

## Bilder für VIS und Skripte

### Welches Bild woher

| Bild | Datenpunkt / URL | Größe | Zeitpunkt |
|---|---|---|---|
| Livebild klein | `<cam>.urls.snapshot` (`grab.jpg`) | Vorschau | jetzt |
| Livebild groß | `<cam>.urls.photo` (`photo.jpg`) | volle Auflösung, ca. 1 s Ladezeit | jetzt |
| Livestream | `<cam>.urls.mjpeg`, `<cam>.urls.mp4` | Video | live |
| Letzte Aufnahme – Vorschaubild | `<cam>.events.last.thumb` | max. 320×180 (Grenze von AgentDVR) | bester Moment der Aufnahme, zeigt das erkannte Objekt |
| Letzte Aufnahme – Video | `<cam>.events.last.video` | Video | nach der Aufnahme |
| Alarmfotos | `<cam>.alertPhotos.grab1` … `grab3` | volle Auflösung | Moment des Alarms (Webhook mit `oid`) |

Die URLs aus `urls.*` und `events.last.*` zeigen direkt auf AgentDVR. Sie funktionieren nur im lokalen Netz — die Telegram-Server kommen nicht daran. Entweder vorher per HTTP-Anfrage laden (Antworttyp `arraybuffer`) oder die Alarmfotos nehmen, die schon in ioBroker liegen.

### Welcher Trigger wofür

| Trigger | Löst aus | Wofür |
|---|---|---|
| `<cam>.alertPhotos.ts1` | Foto gespeichert, ca. 1–2 s nach dem Alarm | **Alarmfoto senden** (empfohlen) |
| `<cam>.events.webhook` | sofort beim Webhook-Aufruf | Bild selbst holen |
| `<cam>.events.new` | neue Aufnahme gelistet | Vorschaubild der Aufnahme |
| `<cam>.events.detected_<tag>` | KI-Tag einer neuen Aufnahme, z. B. `detected_people` — auch wenn AgentDVR den Tag erst später ergänzt | nur bei Personen benachrichtigen |

> **`events.webhook` nicht für das gespeicherte Alarmfoto verwenden.** Der Webhook-Puls kommt, *bevor* das neue Foto abgeholt und gespeichert ist. In diesem Moment zeigen `alertPhotos.grab1` / `uri1` / `url1` noch auf das Foto des **vorherigen** Alarms — ein Fernseher oder eine Telegram-Nachricht zeigt dann ein altes Bild (unter Umständen Stunden alt). Für alles, was `alertPhotos.*` nutzt, immer auf `alertPhotos.ts1` triggern. `events.webhook` ist nur für Skripte gedacht, die sich in diesem Moment selbst ein Bild holen (z. B. `urls.photo` oder einen eigenen Kamera-Snapshot).

Als Bedingung **„größer als letzter“** (Blockly) bzw. `change: 'gt'` verwenden. Der Adapter schreibt seine Datenpunkte bei jedem Poll neu, „wurde aktualisiert“ löst deshalb bei jedem Poll aus. `status.alerted` ist meist zu kurz, um von einem Poll gesehen zu werden, und taugt nicht als Trigger.

### Telegram

Blockly: Trigger auf `<cam>.alertPhotos.ts1` mit „größer als letzter“, Telegram-Baustein mit *Wert von* `<cam>.alertPhotos.uri1` als Text.

- **Telegram 6 oder neuer:** `uri1` (`iobfile://…`) verwenden. Telegram liest das Foto direkt aus dem ioBroker-Dateispeicher und sendet es als Foto — funktioniert mit jeder Speicherart.
- **Ältere Telegram-Versionen:** `grab1` (lokaler Dateipfad) verwenden. Ein Text, der ein vorhandener lokaler `.jpg`-Pfad ist, wird als Foto gesendet.

Den Dateiinhalt selbst zu senden (z. B. *Datei lesen* → Telegram) funktioniert in Blockly **nicht**: Rohdaten werden nur mit ausdrücklichem `type: 'photo'` als Foto gesendet.

JavaScript:

```js
on({ id: 'agent-dvr.0.cam_8_Reolink.alertPhotos.ts1', change: 'gt' }, () => {
    sendTo('telegram.0', { text: getState('agent-dvr.0.cam_8_Reolink.alertPhotos.uri1').val });
});
```

Die Datei selbst im Skript lesen: `readFile('agent-dvr.0', 'cam_8_Reolink/grab1.jpg', (err, data) => { … })`.

### VIS / Dashboards

Die Alarmfotos liefert die Web-Instanz aus — der fertige Link steht in `<cam>.alertPhotos.url1` … `url3`. Der Adapter nimmt eine aktive Web-Instanz (bevorzugt `http`, weil TV-Apps selbst signierte Zertifikate oft ablehnen) und die IPv4-Adresse des Hosts. Die Web-Instanz lässt sich in den Einstellungen auch fest wählen (*Funktionen → Web-Instanz für Foto-Links*). Ändert sich eine Web-Instanz (Port, https, Bind-Adresse, aktiviert) oder die Host-Adresse, werden die Links automatisch neu geschrieben. Die Links bleiben bei jedem neuen Foto gleich und können einmal in einer App eingetragen werden:

```
http://<iobroker>:<webport>/agent-dvr.0/photos/<cam>/grab1.jpg
```

z. B. `http://192.168.1.10:8082/agent-dvr.0/photos/cam_8_Reolink/grab1.jpg` (ebenso `grab2.jpg`, `grab3.jpg`). In einem Bild-Widget verwenden und bei Änderung von `alertPhotos.ts1` neu laden. Das gilt auch, wenn der Link an einen Fernseher oder eine andere App geschickt wird: auf `alertPhotos.ts1` senden, nicht auf `events.webhook` — sonst lädt die App das vorherige Foto. Für ein Livebild `urls.snapshot` oder `urls.photo` mit Aktualisierungsintervall nehmen.

## Changelog

<!--
	Placeholder for the next version (at the beginning of the line):
	### **WORK IN PROGRESS**
-->
### 0.11.0 (2026-12-02)
* (ipod86) feat: Web-Komponenten – Kamera und Widget aus einer Liste wählbar (selectSendTo; AURA ab 0.113.2, vis-2 ab 2.20.10), eingerichtete Widgets laufen weiter

### 0.10.0 (2026-11-16)
* (ipod86) Neu: Tab „Benachrichtigungen“ – Kamera offline/wieder online, Server offline, Erkennung von Person/Tier/Fahrzeug/Sonstigem, neue Aufnahme über das ioBroker-Benachrichtigungssystem (notification-manager), jeweils einzeln wählbar
* (ipod86) Neu: pro Kamera wählbar, welche benachrichtigt (Häkchenliste, bleibt beim Umbenennen in Agent DVR erhalten)
* (ipod86) Neu: `status.offlineSince` und `status.offlineAlarm` je Kamera
* (ipod86) Fix: `status.connected` hat jetzt die Rolle `indicator.reachable` (Kamera erreichbar), `status.online` bedeutet „in Agent DVR eingeschaltet“

### 0.9.1 (2026-11-13)
* (ipod86) fix: Aufnahmen wurden gespeichert, während AgentDVR sie noch schrieb (Video abgeschnitten) — der Adapter wartet jetzt, bis die Aufnahme fertig ist
* (ipod86) fix: `sendRecording` gibt Breite, Höhe und Dauer an Telegram mit — größere Videos wurden im Chat im falschen Seitenverhältnis gezeigt; `sendRecording`/`getRecording` warten außerdem, bis eine Aufnahme fertig ist
* (ipod86) feat: Nachrichten `getCameras` und `getWidgets` für die Web-Komponenten (Vorbereitung für Auswahllisten statt Objektbaum)

### 0.9.0 (2026-11-12)
* (ipod86) feat: die letzten 1–3 Aufnahmen pro Kamera im ioBroker-Dateispeicher (`recordings.file/uri/url/name/ts`), auf Wunsch als MP4 über ffmpeg
* (ipod86) feat: `sendRecording` / `getRecording` schicken eine Aufnahme als Video an Telegram oder stellen sie als Datei für Skripte bereit
* (ipod86) feat: Erstbefüllung beim Einschalten; Aufnahmen und Dateien werden beim Abschalten, Abwählen oder Entfernen der Kamera aufgeräumt
* (ipod86) feat: ffmpeg-Erkennung mit Status in den Einstellungen und `info.ffmpeg`
* (ipod86) fix: die Einstellungsseite nutzt alle 11 Sprachen

### 0.8.1 (2026-11-12)
* (ipod86) fix: Live-Übersicht (Web-Komponente) passt ihre Kacheln an die Widget-Größe an (kein Scrollen, kein Leerraum); Option „An die Widget-Größe anpassen“
* (ipod86) chore: Beschreibung und Suchbegriffe nennen die Widgets für vis-2, AURA und andere Visualisierungen

### 0.8.0 (2026-11-12)
* (ipod86) feat: Widgets (Web-Komponenten) für AURA (ab 0.106.0), vis-2 (ab 2.20.7), devices (ab 4.3.0) und andere Visualisierungen – Aufnahmen-Galerie, Live-Kachel und Live-Übersicht, mit den Widget-Einstellungen des Adapters oder eigenen

### 0.7.0 (2026-10-29)
* (ipod86) feat: `alertPhotos.url1–3` mit festem http(s)-Link zu jedem Foto, für TV-/Kiosk-Apps, die nur Web-Links annehmen; Web-Instanz wählbar, Links folgen Änderungen an den Web-Instanzen
* (ipod86) feat: `<cam>.events.webhookParams` mit allen Parametern des letzten Webhook-Aufrufs als JSON

<!-- markdownlint-disable-next-line MD024 -->
### 0.6.0 (2026-10-29)
* (ipod86) fix: `events.detected_*` wird jetzt auch gesetzt, wenn AgentDVR den KI-Tag (z. B. `people`) erst nachträglich zur Aufnahme hinzufügt
* (ipod86) feat: Webhook mit `?oid={ID}&ot={OT}` setzt sofort `<cam>.events.webhook` (20 s Sperrzeit pro Kamera) für das schnellstmögliche Alarmfoto
* (ipod86) feat: Alarmfotos — bei Webhook-Aufruf mit `oid` wird das Foto in voller Auflösung im Dateispeicher abgelegt, letzte 3 pro Kamera (`alertPhotos.grab1–3`, `ts1–3`)
* (ipod86) feat: Alarmfotos für VIS unter `/agent-dvr.0/photos/<cam>/grab1.jpg`; neuer README-Abschnitt, wie man an Bilder für VIS und Skripte kommt
* (ipod86) feat: `alertPhotos.uri1–3` mit der `iobfile://`-Adresse jedes Fotos, direkt mit Telegram 6 sendbar

<!-- markdownlint-disable-next-line MD024 -->
### 0.5.5 (2026-10-08)
* (ipod86) fix: Live-Vorschau-Video wird nicht mehr gestreckt/verzerrt angezeigt — AgentDVRs Live-Stream presst das komplette Bild in ein festes Containerformat, unabhängig vom echten Seitenverhältnis der Kamera; jetzt korrigiert (`object-fit:fill`) statt verzerrt gezeigt
* (ipod86) feat: Einstellbares Aktualisierungsintervall für die Live-Kachel (`widgetLiveRefreshSec`) — Abwägung zwischen aktuellem Vorschaubild und einem dauerhaft offenen Video-Modal, da das Neuschreiben des Widget-States das Modal zurücksetzt
* (ipod86) feat: Optionaler Live-Kachel-Modus mit vollständigem JS (`widgetLiveMode`) — aktualisiert nur das Vorschaubild per kleinem eingebettetem Skript, ein offenes Video-Modal schließt sich dann nie, unabhängig vom Aktualisierungsintervall (erfordert Skriptausführung, gleicher Kompromiss wie beim bestehenden JS-Modus der Galerie)
* (ipod86) feat: Live-Widgets nutzen jetzt dieselben Theme-Farben, Thumbnail-Größe und Kompakt-Einstellung wie das Aufnahmen-Widget, vorher nur dort wirksam
* (ipod86) refactor: Widget-Einstellungen neu strukturiert in klar abgegrenzte Abschnitte Allgemein / Aufnahmen-Widget / Live-Widget / Farben mit echter zweistufiger Überschriften-Hierarchie statt eines langen Abschnitts, dessen Unterpunkte wie eigene Kategorien wirkten

### 0.5.4 (2026-10-08)
* (ipod86) fix: Live-Widget-Schnappschuss bei Einzelkamera wurde nie aktualisiert (fehlender Cache-Busting-Zeitstempel + signaturbasierte Dedup übersprang das Neuschreiben des States)
* (ipod86) fix: Live-Video-Element erhält jetzt vor Wiedergabebeginn das korrekte Seitenverhältnis statt der Standard-Platzhaltergröße des Browsers
* (ipod86) fix: Live-/Aufnahmevideo wird nicht mehr verzerrt in eine falsch proportionierte Box gestreckt — stattdessen Letterboxing (`object-fit:contain`)

### 0.5.3 (2026-10-04)
* (ipod86) fix: ensuredFolders-Cache wird beim Löschen von Objekten mitbereinigt, verhindert veraltete "no existing object"-Warnungen bei wiederentdeckten Laufwerken/Kameras

### 0.5.2 (2026-08-05)
* (ipod86) feat: `overview`-Datenpunkt in `widget_live_overview` umbenannt für konsistentes Namensschema

### 0.5.1 (2026-08-05)
* (ipod86) feat: Instanz-eigenes URL-Routing — jede Adapter-Instanz erhält einen eigenen URL-Namespace (`agent-dvr.0/`, `agent-dvr.1/`, …)
* (ipod86) feat: Aufnahme-Widget-Datenpunkt pro Kamera von `widget` zu `widget_recordings` umbenannt; neuer Datenpunkt `widget_live` mit Live-Einzelkachel der Kamera

### 0.5.0 (2026-08-03)
* (ipod86) feat: Kamera-Chip-Leiste durch kompakten Header-Filter-Button ersetzt — Trichter-Icon öffnet Popover mit Checkboxen und Drag-to-Reorder; Reihenfolge im localStorage gespeichert
* (ipod86) feat: Neue-Aufnahmen-Badge am Aufnahmen-Tab — zeigt Anzahl neuer Aufnahmen seit letztem Besuch; browser- und gerätebezogen im localStorage gespeichert
* (ipod86) feat: Aufnahmen-Anzeigeeinstellungen — ⚙ Zahnrad im Auswahl-/Löschen-Balken; Schieberegler für Rasterspaltengröße, maximale Aufnahmen und Badge-Toggle (alles im localStorage)
* (ipod86) feat: Erstbesuchs-Hinweis-Modals für Live-Ansicht (Filter & Sortierung) und Aufnahmen-Tab (Gesten, Zahnrad, Badge)
* (ipod86) feat: Webhook-Endpunkt `/agent-dvr.0/webhook` löst sofortigen vollständigen Poll aus — als AgentDVR-Action konfigurierbar für Echtzeit-Updates
* (ipod86) feat: PTZ-Presets — gespeicherte Positionen im PTZ-Overlay anzeigen und anfahren; Selektor-Datenpunkt `<cam>.control.ptz.preset` pro Kamera (ab AgentDVR v7.7.8.0+)
* (ipod86) feat: Ereignisprotokoll-Ansicht im Aufnahmen-Bereich (Uhr-Icon neben Raster und Timeline)
* (ipod86) feat: Aufnahme löschen direkt aus dem Video-Player-Modal (Papierkorb, 2-Klick-Bestätigung, ab AgentDVR v7.7.8.0+)
* (ipod86) feat: Mehrfachauswahl im Aufnahmen-Bereich — langer Druck aktiviert Checkbox-Modus, Sammel-Löschen und „Alle auswählen"-Schaltfläche
* (ipod86) feat: neue Einstellung `dashMaxRec` — begrenzt die Gesamtanzahl Aufnahmen im Dashboard über alle Kameras (unabhängig vom Widget-Limit, Standard 200)
* (ipod86) feat: Tag-Filter splittet kommagetrennte Tags in einzelne Chips für kameraübergreifende Filterung pro Tag
* (ipod86) feat: Kamerafarbe aus AgentDVR lesen und für Timeline-Balken und Aufnahme-Punkte verwenden
* (ipod86) feat: Statuszeile zeigt CPU-Auslastung, RAM-% und freien Speicher sowie freien Festplattenspeicher
* (ipod86) feat: Farben-auf-Werkseinstellung-Schaltfläche im Tab „Live-Dashboard" der Adapter-Einstellungen
* (ipod86) refactor: pro-Kamera pushTrigger-Datenpunkte durch globalen Webhook ersetzt
* (ipod86) fix: Neue-Aufnahmen-Badge jetzt korrekt sichtbar (display:none CSS-Fallback behoben)
* (ipod86) fix: Aufnahme-Schaltfläche an die rechteste Position in Raster-Kacheln und Vollbild-Panel verschoben
* (ipod86) fix: Kamera-Filter-Button ändert sein Aussehen nicht mehr wenn Kameras ausgeblendet sind
* (ipod86) fix: Header-Z-Index angehoben, damit das Filter-Popover über dem Hauptinhalt gerendert wird
* (ipod86) fix: Pruning-Regex für Drive-Objekte korrigiert; veraltete Drive-Einträge werden jetzt korrekt entfernt
* (ipod86) fix: gelöschte Aufnahmen erscheinen nach dem nächsten Adapter-Poll nicht mehr erneut
* (ipod86) fix: Videofehler-Hinweis um AgentDVR-Auto-Konvertierungs-Hinweis in allen 11 Sprachen erweitert
* (ipod86) fix: FLV-Stream- und Raster-Kachel-Skalierung korrigiert
* (ipod86) fix: Apostroph im italienischen i18n-String hat die gesamte Seiten-JS gebrochen
* (ipod86) fix: AgentDVR-Antwort „Command not found" beim Löschen wird jetzt erkannt und als Fehler angezeigt

### 0.4.3 (2026-07-19)
* (ipod86) fix: Poll-Schleife von setInterval auf setTimeout umgestellt (verhindert parallele Polls)
* (ipod86) fix: httpTimeoutMs=0 wird jetzt korrekt auf 1000 ms geclampt statt auf Standardwert zu fallen
* (ipod86) fix: go2rtcEnabled-Flag wird in fetchGo2rtcStreams jetzt berücksichtigt
* (ipod86) fix: nicht verwendeter isSupportedLang-Export aus widget-i18n entfernt

[Ältere Changelog-Einträge in CHANGELOG_OLD.md](CHANGELOG_OLD.md)

## Lizenz
MIT License

Copyright (c) 2026 ipod86 <david@graef.email>

Hiermit wird unentgeltlich jeder Person, die eine Kopie der Software und der zugehörigen Dokumentationen (die „Software") erhält, die Erlaubnis erteilt, sie uneingeschränkt zu nutzen, inklusive und ohne Ausnahme mit dem Recht, sie zu verwenden, zu kopieren, zu ändern, zusammenzuführen, zu veröffentlichen, zu verteilen, zu unterlizenzieren und/oder zu verkaufen, und Personen, denen diese Software überlassen wird, diese Rechte zu verschaffen, unter den folgenden Bedingungen: Der obige Urheberrechtsvermerk und dieser Erlaubnishinweis sind in allen Kopien oder Teilkopien der Software beizulegen.

DIE SOFTWARE WIRD OHNE JEDE AUSDRÜCKLICHE ODER IMPLIZIERTE GARANTIE BEREITGESTELLT, EINSCHLIEßLICH DER GARANTIE ZUR BENUTZUNG FÜR DEN VORGESEHENEN ODER EINEM BESTIMMTEN ZWECK SOWIE JEGLICHER RECHTSVERLETZUNG, JEDOCH NICHT DARAUF BESCHRÄNKT. IN KEINEM FALL SIND DIE AUTOREN ODER COPYRIGHTINHABER FÜR JEGLICHEN SCHADEN ODER SONSTIGE ANSPRÜCHE HAFTBAR ZU MACHEN, OB INFOLGE DER ERFÜLLUNG EINES VERTRAGES, EINES DELIKTES ODER ANDERS IM ZUSAMMENHANG MIT DER SOFTWARE ODER SONSTIGER VERWENDUNG DER SOFTWARE ENTSTANDEN.
