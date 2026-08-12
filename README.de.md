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

## 📸 Überblick, installation & Screenshots

### 1️⃣ Haupt-Ansicht (Übersicht)

Die Hauptoberfläche hat einen **durchgehend laufenden Player** oben, der weiterspielt, auch wenn du zwischen den Ansichten wechselst – dazu eigene Ordner-Kategorien in der Seitenleiste, Live-Stream-Status, detaillierte Sender-Infos und deine meistgehörten Sender als Statistik. 🎶

<p align="center">
  <img src="https://raw.githubusercontent.com/Dreamdancer100/Nextcloud-GLX-Radio/main/overview.png" alt="GLX-Radio Übersicht" width="850">
</p>

---

### 2️⃣ Externe Radiosender

Durchsuche und entdecke beliebte externe Radiosender ca. 40000 live Sendet aus 
**`radio-browser.info`** (nach Beliebtheit sortiert) und füge sie mit einem Klick direkt zu deinen Favoriten hinzu. 🔍➕

<p align="center">
  <img src="https://raw.githubusercontent.com/Dreamdancer100/Nextcloud-GLX-Radio/main/external%20radio%20stations.png" alt="Externe Radiosender" width="850">
</p>

---

### 3️⃣ Einstellungen

Sender-Logos konfigurieren, deinen eigenen Nextcloud-Ordner für Icons verknüpfen (z. B. `/RadioLogos`), eigene Sortier-Ordner für die Seitenleiste anlegen und die App-Konfiguration verwalten. ⚙️

<p align="center">
  <img src="https://raw.githubusercontent.com/Dreamdancer100/Nextcloud-GLX-Radio/main/settings%20page.png" alt="Einstellungen" width="850">
</p>

---

### 4️⃣ Eingebaute Hilfe & Anleitung (Benutzung)

Ausführliche eingebaute Anleitung zu allem – Streams abspielen, eigene Sender manuell hinzufügen, Favoriten bearbeiten/löschen, Ordner verwalten sowie Export-/Import-Optionen. 📖

<p align="center">
  <img src="https://raw.githubusercontent.com/Dreamdancer100/Nextcloud-GLX-Radio/main/app%20description.png" alt="App-Beschreibung & Benutzung" width="850">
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

## 🧩 Voraussetzungen

- ☁️ Nextcloud (kompatibel mit den aktuellen Hauptversionen)
- 🐘 PHP 8.0 oder höher

## Manuelle Installation per ZIP-Datei (SFTP / SSH)

Falls diese App manuell als benutzerdefinierte App (`custom_apps`) installiert werden soll, folgen Sie dieser Anleitung.

### Voraussetzungen in Nextcloud
Stelle sicher, dass in deiner `config/config.php` das Verzeichnis für benutzerdefinierte Apps aktiv ist:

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
1. Verbinden dich per SFTP mit deinem Server.
2. Navigieren in das Verzeichnis `/var/www/nextcloud/custom_apps/` wenn dieses nicht vorhanden ist erstelle Bitte in dem ordner nextcloud den Ordner `custom_apps` genau so geschrieben.
3. Lade die zip Datei `glxradio-app_2.1.3.zip` in diesen Ordner hoch. bzw. die neueste Release hier von Github oder von meiner Homepage.
4. ersetze die versions nummer aus zB.: `glxradio-app_2.1.3.zip` wird dann zB.: `glxradio-app_2.1.4.zip` wichtig damit die App funktioniert muss der name glxradio bleiben.
5. Führe den folgenden kombinierten Befehl per SSH aus das (aktiviert den Wartungsmodus, entpackt die App, setzt die Rechte, aktiviert die App und schaltet den Wartungsmodus wieder aus):
6. Danach sollte in deiner Nextcloud (vorher einmal deinen Browser die seite mit Strg. + F5 neu laden. Dann sollte das GLX Radio icon in deinem Nextcloud Menü vorhanden sein.

```bash
cd /var/www/nextcloud/custom_apps
unzip -p glxradio-app_2.1.3.zip glxradio/appinfo/info.xml | grep version
sudo -u www-data php /var/www/nextcloud/occ app:disable glxradio
rm -rf /var/www/nextcloud/apps/glxradio
unzip -o glxradio-app_2.1.3.zip -d /var/www/nextcloud/apps/
chown -R www-data:www-data /var/www/nextcloud/apps/glxradio
systemctl restart php8.4-fpm
sudo -u www-data php /var/www/nextcloud/occ app:enable glxradio
```
---
Danach solltest du eine erfolgsmeldung im terminal Fenster sehen 
```bash
glxradio enabled
```
---
### Update der App
Um eine neuere Version der App einzuspielen, lade dir die neue `glx-app_version.zip` per SFTP in den `custom_apps`-Ordner und führe diesen kombinierten Befehl aus:

```bash
cd /var/www/nextcloud/custom_apps
unzip -p glxradio-app_2.1.3.zip glxradio/appinfo/info.xml | grep version
sudo -u www-data php /var/www/nextcloud/occ app:disable glxradio
rm -rf /var/www/nextcloud/apps/glxradio
unzip -o glxradio-app_2.1.3.zip -d /var/www/nextcloud/apps/
chown -R www-data:www-data /var/www/nextcloud/apps/glxradio
systemctl restart php8.4-fpm
sudo -u www-data php /var/www/nextcloud/occ app:enable glxradio
```
---
nach der installation kannst du per sftp auch alle zip dateien in custom_apps löschen wenn du keinen Daten Müll haben möchtest
---

## 🔗 Mehr über diese APP

👉 **[GLX-Radio auf gordonx.de](https://gordonx.de/glx-radio-nextcloud-app/)** — Beschreibung, Bilder & Download.

---

## 📄 Lizenz

Dieses Projekt steht unter der Lizenz **AGPL-3.0-or-later**. Details in der Datei [LICENSE](LICENSE).

---

<div align="center">

Mit ❤️ erstellt von **Dreamdancer100**

</div>
