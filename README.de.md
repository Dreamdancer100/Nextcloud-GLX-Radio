🌍 Sprachen: [🇺🇸 English](https://github.com/Dreamdancer100/Nextcloud-GLX-Radio/blob/main/README.md) | [🇩🇪 Deutsch](https://github.com/Dreamdancer100/Nextcloud-GLX-Radio/blob/main/README.de.md#)

<div align="center">

# 📻 GLX-Radio für Nextcloud

### Internetradio direkt in deiner privaten Cloud 🎧

*Eine eigene Nextcloud-App mit aufgeräumtem Dark-UI, durchgehend laufendem Player, eigenen Ordner-Kategorien und direkter Anbindung an radio-browser.info.* ⚡

![Nextcloud](https://img.shields.io/badge/Nextcloud-App-0082C9?logo=nextcloud&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-8.0%2B-777BB4?logo=php&logoColor=white)
![Lizenz](https://img.shields.io/badge/Lizenz-AGPL--3.0--or--later-blue)
![Erstellt von](https://img.shields.io/badge/erstellt%20von-Dreamdancer100-8b0000)

</div>

---

> 🌐 **Sprach-Hinweis:** Die App-Oberfläche ist derzeit **nur auf Deutsch**. An einer englischen Übersetzung / einem In-App-Sprachumschalter wird gearbeitet.

---

## 📖 Über GLX-Radio für Nextcloud

### Deine Radiosender, direkt in Nextcloud

GLX Radio ist eine schlanke Radio-App für Nextcloud. Du hörst deine Lieblingssender direkt in deiner Cloud, ganz ohne zusätzliches Programm. Die App passt sich dem Aussehen von Nextcloud an und läuft im Browser am PC und am Handy.

### Tausende Sender und deine Favoriten

Durchsuche tausende Sender aus der freien Datenbank radio-browser.info nach Name oder Genre und führe deine persönliche Favoritenliste, gespeichert pro Benutzer und sortiert in eigenen Ordnern. Senderlogos können aus deinem eigenen Nextcloud-Ordner kommen.

### Spielt weiter, während du arbeitest

Der Player oben spielt weiter, während du in andere Nextcloud-Apps wechselst. Zusammen mit GLX Fullscreen Apps startet das Radio als Verknüpfung auf dem Handy-Startbildschirm ganz ohne Nextcloud-Kopfleiste.

### Kostenlos und offen

GLX Radio ist kostenlos und Open Source unter der AGPL, für Nextcloud 31 bis 34. Eigenständige Versionen ohne Nextcloud gibt es als GLX Radio Windows und GLX Radio macOS.

---

## 📸 Überblick, installation & Screenshots

### 1️⃣ Haupt-Ansicht (Übersicht)

Die Hauptoberfläche hat einen **durchgehend laufenden Player** oben, der weiterspielt, auch wenn du zwischen den Ansichten wechselst – dazu eigene Ordner-Kategorien in der Seitenleiste, Live-Stream-Status, detaillierte Sender-Infos und deine meistgehörten Sender als Statistik. 🎶

<p align="center">
  <img src="screenshots/01-overview.jpg" alt="GLX-Radio Übersicht" width="850">
</p>

---

### 2️⃣ Externe Radiosender

Durchsuche und entdecke beliebte externe Radiosender ca. 40000 live Sendet aus 
**`radio-browser.info`** (nach Beliebtheit sortiert) und füge sie mit einem Klick direkt zu deinen Favoriten hinzu. 🔍➕

<p align="center">
  <img src="screenshots/02-external-radio-stations.jpg" alt="Externe Radiosender" width="850">
</p>

---

### 3️⃣ Einstellungen

Sender-Logos konfigurieren, deinen eigenen Nextcloud-Ordner für Icons verknüpfen (z. B. `/RadioLogos`), eigene Sortier-Ordner für die Seitenleiste anlegen und die App-Konfiguration verwalten. ⚙️

<p align="center">
  <img src="screenshots/03-settings-page.jpg" alt="Einstellungen" width="850">
</p>

---

### 4️⃣ Eingebaute Hilfe & Anleitung (Benutzung)

Ausführliche eingebaute Anleitung zu allem – Streams abspielen, eigene Sender manuell hinzufügen, Favoriten bearbeiten/löschen, Ordner verwalten sowie Export-/Import-Optionen. 📖

<p align="center">
  <img src="screenshots/04-app-description.jpg" alt="App-Beschreibung & Benutzung" width="850">
</p>

---

## ✨ Funktionen

- ▶️ **Durchgehender Player:** Abspielen, Pausieren, durch die Favoriten springen, Lautstärke regeln und Live-Titelinfo sehen – nahtlos über alle Ansichten hinweg.
- 🌐 **Externe Radio-Anbindung:** Live-Suche über `radio-browser.info` – tausende Sender entdecken.
- 🗂️ **Eigene Ordner & Seitenleiste:** Favoriten in eigene Kategorien einordnen (z. B. *Trance & Techno*, *80er*).
- 🖼️ **Logo-Verwaltung:** Eigene Icons per URL zuweisen oder Bilddateien direkt aus deinem Nextcloud-Speicher wählen.
- 💾 **Export & Import:** Senderliste und Ordnerstruktur sicher als Datei sichern oder wiederherstellen.
- 📊 **Meistgehört-Statistik:** Behalte deine liebsten und meistgehörten Sender im Blick.

---

<!-- glx-inhalt:start -->
## 🔍 Was steckt drin

Stand: GLX-Radio **2.2.0** vom 05.11.2026, für **Nextcloud 31 bis 34** (PHP 8.0 oder neuer). Die App ist kostenlos.

### 🧭 Das Seitenmenü

| Punkt | Was dort passiert |
|---|---|
| **Radio** | Deine Favoriten mit laufender Nummer |
| **Eigene Sender-Ordner** | Je Ordner ein eigener Punkt, zeigt nur die Sender dieses Ordners |
| **Suche** | Sendername oder Genre, in deinen Favoriten und in radio-browser.info |
| **Externe Radiosender** | Die beliebtesten deutschen Sender live von radio-browser.info, mit eigener Suche und „Mehr laden“ |
| **Eigener Sender** | Name, Stream-Link, Logo und Ordner eintragen |
| **Exportieren / Importieren** | Alle Favoriten mit Ordnern als Datei sichern und wieder einspielen |
| **Benutzung** | Kurzanleitung zu allen Funktionen |
| **Einstellungen** | Sender-Logos, Logo-Ordner, Sender-Ordner |
| **Equalizer** | Klang einstellen |
| **Mini-Player** | Kleines Player-Fenster öffnen |

Dazu kommen die Kästen **Sender-Infos** und **Meist gespielt**.

### 📻 Player

- **Kopfzeile, die immer sichtbar bleibt:** Logo, Sendername, laufender Titel, Play/Pause, Vor/Zurück durch die Favoriten, Ton aus, Lautstärke
- **Sender-Infos:** Genre, Bitrate, Codec, Land, Sprache und Verbindungsqualität
- **Meist gespielt:** deine häufigsten Sender mit Zähler
- **Kleines Player-Fenster:** etwa halbe Bildschirmbreite, nur der Player. Es ist eine Fernbedienung, der Ton läuft im Hauptfenster weiter. Ein Knopf auf dem Senderlogo klappt darunter die Liste deiner eigenen Sender auf.
- **Läuft im Browser:** im GLX Browser, in Chrome, Edge, Firefox oder Safari, am PC genauso wie auf iPhone, iPad und Android

### 🔁 Der eingebaute Durchreicher (Stream-Proxy)

- Sender laufen über deine Nextcloud, damit auch **unverschlüsselte Streams** (http) in der Cloud (https) spielen
- Löst **Wiedergabelisten** selbst auf: `.m3u`, `.m3u8`, `.pls`, `.asx`
- Liest den **laufenden Titel** aus dem Stream (Icy-Metadaten), wenn der Sender ihn mitschickt

### ⭐ Favoriten und Ordnung

- **Favoriten** per Stern aus Suche und Externe Radiosender
- **Zahnrad je Sender:** Name, Stream-Link, Logo, Ordner, **Platz in der Liste** und Sender löschen (mit Ja/Nein-Abfrage)
- **Reihenfolge** über die Platznummer. Vor und Zurück im Player blättern genau in dieser Reihenfolge.
- **Sender-Ordner** anlegen und löschen. Beim Löschen eines Ordners bleiben die Sender erhalten.
- **Sender-Logos** als Bild-Link oder direkt aus deinen Nextcloud-Dateien (Logo-Ordner, Vorgabe `/RadioLogos`). Logos lassen sich auch ganz ausschalten.
- **Export und Import** als Datei, fehlende Ordner werden beim Import neu angelegt
- Favoriten und Einstellungen liegen **je Nextcloud-Benutzer** auf deinem eigenen Server

### 🎚️ Equalizer

- **10 Bänder:** 31 Hz · 62 Hz · 125 Hz · 250 Hz · 500 Hz · 1 kHz · 2 kHz · 4 kHz · 8 kHz · 16 kHz, je ±12 dB
- **Vorverstärkung** von −12 bis +6 dB
- **11 Vorgaben:** Flach · Rock · Pop · Jazz · Klassik · Dance · Bass-Anhebung · Höhen-Anhebung · Sprache · Loudness · Nachtmodus
- **Eigene Vorgaben** speichern, „Alles auf Null“

### 📱 iPhone, Apple Watch und CarPlay

- Sperrbildschirm, Apple Watch und CarPlay zeigen **Sender-Logo als Cover**, Sendername und laufenden Titel
- Play/Pause und Lautstärke lassen sich dort bedienen, Vor/Zurück blättert durch deine Sender
- Unterbricht eine andere App die Wiedergabe (zum Beispiel eine Ansage oder ein Telefonat), versucht GLX-Radio danach **bis zu 15 Minuten lang** von selbst weiterzuspielen

### 🤝 Zusammenspiel

- **GLX Radio Windows** ist aus dieser App entstanden und kann alles, was sie kann, als eigenes Programm ohne Nextcloud. Die Sicherungsdatei aus „Exportieren“ lässt sich dort direkt laden, so ziehen Favoriten und Ordner auf den PC um.
<!-- glx-inhalt:end -->

---

## 🧩 Voraussetzungen

- ☁️ Nextcloud (kompatibel mit den aktuellen Hauptversionen)
- 🐘 PHP 8.0 oder höher

## Manuelle Installation per ZIP-Datei (SFTP / SSH)

Falls diese App manuell als benutzerdefinierte App (`custom_apps`) installiert werden soll, folge dieser Anleitung.

### Voraussetzungen in Nextcloud aktivieren
Stelle sicher, dass in deiner `config/config.php` das Verzeichnis für benutzerdefinierte Apps aktiv ist. 
Wenn du dich nicht mit Texteditoren wie `nano` im SSH-Terminal auskennst, 
kannst du diesen Eintrag ganz einfach mit dem folgenden SSH-Befehl automatisch einfügen lassen:

```bash
sudo -u www-data php /var/www/nextcloud/occ config:system:set apps_paths 1 path --value="/var/www/nextcloud/custom_apps" &&
sudo -u www-data php /var/www/nextcloud/occ config:system:set apps_paths 1 url --value="/custom_apps" &&
sudo -u www-data php /var/www/nextcloud/occ config:system:set apps_paths 1 writable --value=true --type=boolean
```

*Zur Information – so sieht die Struktur danach in deiner `config/config.php` aus:*

```php
'apps_paths' => array (
   0 => array (
     'path' => '/var/www/nextcloud/apps',
     'url' => '/apps',
     'writable' => false,
   ),
   1 => array (
     'path' => '/var/www/nextcloud/custom_apps',
     'url' => '/custom_apps',
     'writable' => true,
   ),
),
```

### Erstmalige Installation
1. Verbinde dich per SFTP mit deinem Server.
2. Navigiere in das Verzeichnis `/var/www/nextcloud/`. Falls der Ordner `custom_apps` dort noch nicht existiert,
3. erstelle ihn bitte genau so geschrieben in diesem Verzeichnis.
4. Lade die ZIP-Datei (z. B. `glxradio-app_2.1.3.zip` – das neueste Release von GitHub oder der Homepage)
5. in den Ordner `custom_apps` hoch.
6. Achte bei zukünftigen Versionen auf die Versionsnummer im Dateinamen (z. B. `glxradio-app_2.1.4.zip`).
7. Wichtig: Damit die App funktioniert, muss der entpackte Ordnername immer `glxradio` bleiben.
   Führe den folgenden kombinierten Befehl per SSH aus. Dieser schaltet den Wartungsmodus an,
   prüft die Version, löscht alte Reste, entpackt die App sauber in das richtige Verzeichnis, setzt die Rechte, startet PHP-FPM neu, aktiviert die App und schaltet den Wartungsmodus wieder aus:

```bash
sudo -u www-data php /var/www/nextcloud/occ maintenance:mode --on && cd /var/www/nextcloud/custom_apps && unzip -p
glxradio-app_2.1.3.zip glxradio/appinfo/info.xml | grep version && sudo -u www-data php /var/www/nextcloud/occ app:disable
glxradio && rm -rf /var/www/nextcloud/custom_apps/glxradio && unzip -o glxradio-app_2.1.3.zip -d /var/www/nextcloud/custom_apps/ &&
chown -R www-data:www-data /var/www/nextcloud/custom_apps/glxradio && systemctl restart php8.4-fpm &&
sudo -u www-data php /var/www/nextcloud/occ app:enable glxradio && sudo -u www-data php /var/www/nextcloud/occ maintenance:mode --off
```

Danach solltest du eine Erfolgsmeldung im Terminal-Fenster sehen:

```bash
glxradio enabled
```

6. Lade anschließend deine Nextcloud-Seite im Browser einmal mit der Tastenkombination **Strg + F5** komplett neu. Danach ist das GLX Radio Icon in deinem Nextcloud-Menü vorhanden.

### Update der App
Um eine neuere Version der App einzuspielen, lade dir die neue ZIP-Datei (z. B. `glxradio-app_2.1.4.zip`) 
per SFTP in den `custom_apps` Ordner und führe diesen angepassten 
Befehl in einem Rutsch aus (ersetze `glxradio-app_2.1.3.zip` mit z.B.: `glxradio-app_2.1.4.zip` im Befehl einfach durch deinen neuen Dateinamen):

```bash
sudo -u www-data php /var/www/nextcloud/occ maintenance:mode --on && cd /var/www/nextcloud/custom_apps && unzip -p
glxradio-app_2.1.4.zip glxradio/appinfo/info.xml | grep version && sudo -u www-data php /var/www/nextcloud/occ
app:disable glxradio && rm -rf /var/www/nextcloud/custom_apps/glxradio && unzip -o glxradio-app_2.1.4.zip -d
/var/www/nextcloud/custom_apps/ && chown -R www-data:www-data /var/www/nextcloud/custom_apps/glxradio &&
systemctl restart php8.4-fpm && sudo -u www-data php /var/www/nextcloud/occ app:enable glxradio &&
sudo -u www-data php /var/www/nextcloud/occ maintenance:mode --off
```

*Tipp: Nach der erfolgreichen Installation kannst du die hochgeladenen ZIP-Dateien im Ordner `custom_apps` 
per SFTP löschen, um Datenmüll zu vermeiden. Die entpackte und installierte App liegt einsatzbereit im Ordner `/var/www/nextcloud/custom_apps/glxradio`.*


## 🔗 Mehr über diese APP

👉 **[GLX-Radio auf gordonx.de](https://gordonx.de/glx-radio-nextcloud-app/)** — Beschreibung, Bilder & Download.

---

<!-- glx-family:start -->
## 🧭 Die GLX Programmfamilie

GLX Radio Nextcloud gehört zu diesen GLX Programmgruppen:

**GLX Radio** · [Gruppe anzeigen](https://github.com/search?q=user%3ADreamdancer100+topic%3Aglx-radio&type=repositories)
- [GLX Radio Windows](https://github.com/Dreamdancer100/GLX-Radio-Windows) – Internetradio für Windows
- [GLX Radio macOS](https://github.com/Dreamdancer100/GLX-Radio-macOS) – Internetradio für macOS

**Nextcloud-Apps & Helfer** · [Gruppe anzeigen](https://github.com/search?q=user%3ADreamdancer100+topic%3Aglx-nextcloud&type=repositories)
- [GLX Mail Guard](https://github.com/Dreamdancer100/GLX-Mail-Guard) – Nextcloud-App: eine Sperrliste für alle Mailkonten
- [GLX Photo Manager](https://github.com/Dreamdancer100/GLX-Photo-Manager-Nextcloud-App-) – Nextcloud-App, die Fotosammlungen ordnet und aufräumt
- [GLX Fullscreen Apps](https://github.com/Dreamdancer100/Nextcloud-GLX-Fullscreen-Apps) – Nextcloud-App: Apps im Vollbild nutzen
- [GLX Mail Reload](https://github.com/Dreamdancer100/Nextcloud-GLX-Mail-Reload) – Nextcloud-App, die Nextcloud Mail aktuell hält
- [GLX Passwords](https://github.com/Dreamdancer100/GLX-Passwords) – Firefox-Passwortassistent für Nextcloud Passwords
- [GLX Senden An](https://github.com/Dreamdancer100/GLX-Senden-An) – Firefox-Add-on, das Bilder per Rechtsklick in deine Nextcloud schickt

🔎 [Alle GLX Programme auf GitHub](https://github.com/search?q=user%3ADreamdancer100+topic%3Aglx-tools&type=repositories)
<!-- glx-family:end -->

---

## 📄 Lizenz

Dieses Projekt steht unter der Lizenz **AGPL-3.0-or-later**. Details in der Datei [LICENSE](LICENSE).

---

<div align="center">

Mit ❤️ erstellt von **Dreamdancer100**

</div>
