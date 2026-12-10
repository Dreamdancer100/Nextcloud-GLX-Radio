🌍 Sprachen: [🇺🇸 English](https://github.com/Dreamdancer100/Nextcloud-GLX-Radio/blob/main/README.md#) | [🇩🇪 Deutsch](https://github.com/Dreamdancer100/Nextcloud-GLX-Radio/blob/main/README.de.md)

<div align="center">

# 📻 GLX-Radio for Nextcloud

### Internet radio streaming, right inside your private cloud 🎧

*A custom Nextcloud app with a clean dark UI, a persistent top player, custom folder organization, and direct integration with radio-browser.info.* ⚡

![Nextcloud](https://img.shields.io/badge/Nextcloud-App-0082C9?logo=nextcloud&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-8.0%2B-777BB4?logo=php&logoColor=white)
![License](https://img.shields.io/badge/License-AGPL--3.0--or--later-blue)
![Made by](https://img.shields.io/badge/made%20by-Dreamdancer100-8b0000)

</div>

---

> 🌐 **Language note:** The app interface is currently **German only**. An English translation / in-app language switch is in the works.

---

## 📖 About GLX-Radio for Nextcloud

### Your radio stations, right in Nextcloud

GLX Radio is a slim radio app for Nextcloud. Listen to your favourite internet radio stations directly in your cloud, without an extra program. The app follows the look of Nextcloud and works in desktop and mobile browsers.

### Thousands of stations and your favourites

Search thousands of stations from the free radio-browser.info database by name or genre and keep your personal favourites list, saved per user and sorted into your own folders. Station logos can come from your own Nextcloud folder.

### Keeps playing while you work

The player at the top keeps playing while you switch to other Nextcloud apps. Together with GLX Fullscreen Apps the radio starts as a home-screen shortcut on your phone without the Nextcloud header.

### Free and open

GLX Radio is free and open source under the AGPL, for Nextcloud 31 to 34. Standalone versions without Nextcloud are available as GLX Radio Windows and GLX Radio macOS.

---

## 📸 Overview & Screenshots

### 1️⃣ Main Dashboard (Overview)

The main interface features a **persistent top player** that keeps playing even when you navigate through different views — plus custom folder organization in the sidebar, live stream status, detailed station info, and your most-played statistics. 🎶

<p align="center">
  <img src="screenshots/01-overview.jpg" alt="GLX-Radio Overview" width="850">
</p>

---

### 2️⃣ External Radio Stations

Search and explore popular external radio stations live from **`radio-browser.info`** (sorted by popularity) and add them straight to your favorites with a single click. 🔍➕

<p align="center">
  <img src="screenshots/02-external-radio-stations.jpg" alt="External Radio Stations" width="850">
</p>

---

### 3️⃣ Settings Page

Configure station logos, link your custom Nextcloud storage folder for icons (e.g., `/RadioLogos`), create custom sorting folders for your sidebar, and manage app configuration. ⚙️

<p align="center">
  <img src="screenshots/03-settings-page.jpg" alt="Settings Page" width="850">
</p>

---

### 4️⃣ Built-in Help & Instructions (Benutzung)

Comprehensive built-in instructions covering everything — playing streams, adding custom stations manually, editing/deleting favorites, managing folders, and export/import options. 📖

<p align="center">
  <img src="screenshots/04-app-description.jpg" alt="App Description & Usage" width="850">
</p>

---

## ✨ Features

- ▶️ **Persistent Top Player:** Play, pause, skip through favorites, control volume, and view real-time track info seamlessly across views.
- 🌐 **External Radio Integration:** Live search via `radio-browser.info` to discover thousands of stations.
- 🗂️ **Custom Folders & Sidebar:** Organize your favorites into custom categories (e.g., *Trance & Techno*, *80's*).
- 🖼️ **Logo Management:** Assign custom icons via URL or pick image files directly from your Nextcloud storage.
- 💾 **Export & Import:** Securely back up or restore your station list and folder structure as a file.
- 📊 **Most-Played Statistics:** Keep track of your favorite and most frequently listened stations.

---

<!-- glx-inhalt:start -->
## 🔍 What's inside

As of GLX-Radio **2.2.0** (05.11.2026), for **Nextcloud 31 to 34** (PHP 8.0 or newer). The app is free.

### 🧭 The side menu

| Item | What it does |
|---|---|
| **Radio** | Your favorites with running numbers |
| **Your station folders** | One item per folder, showing only that folder's stations |
| **Search** | Station name or genre, in your favorites and in radio-browser.info |
| **External radio stations** | The most popular German stations live from radio-browser.info, with their own search and "Load more" |
| **Own station** | Enter name, stream link, logo and folder |
| **Export / Import** | Save all favorites with folders to a file and load them back |
| **Usage** | Short guide to all features |
| **Settings** | Station logos, logo folder, station folders |
| **Equalizer** | Adjust the sound |
| **Mini player** | Open a small player window |

Plus the **Station info** and **Most played** boxes.

### 📻 Player

- **Header that always stays visible:** logo, station name, current title, play/pause, previous/next through your favorites, mute, volume
- **Station info:** genre, bitrate, codec, country, language and connection quality
- **Most played:** your most frequent stations with a counter
- **Small player window:** about half the screen width, only the player. It is a remote control; the sound keeps playing in the main window. A button on the station logo folds out the list of your own stations below it.
- **Runs in the browser:** in the GLX Browser, Chrome, Edge, Firefox or Safari, on the PC as well as on iPhone, iPad and Android

### 🔁 The built-in stream proxy

- Stations play through your Nextcloud, so **unencrypted streams** (http) also play in the cloud (https)
- Resolves **playlists** by itself: `.m3u`, `.m3u8`, `.pls`, `.asx`
- Reads the **current title** from the stream (Icy metadata) when the station sends it

### ⭐ Favorites and order

- **Favorites** with the star from search and external radio stations
- **Gear per station:** name, stream link, logo, folder, **position in the list** and delete station (with a yes/no prompt)
- **Order** by position number. Previous and Next in the player step through exactly this order.
- **Station folders** can be created and deleted. Deleting a folder keeps its stations.
- **Station logos** as an image link or straight from your Nextcloud files (logo folder, default `/RadioLogos`). Logos can also be switched off completely.
- **Export and import** as a file; missing folders are created on import
- Favorites and settings are stored **per Nextcloud user** on your own server

### 🎚️ Equalizer

- **10 bands:** 31 Hz · 62 Hz · 125 Hz · 250 Hz · 500 Hz · 1 kHz · 2 kHz · 4 kHz · 8 kHz · 16 kHz, each ±12 dB
- **Preamp** from −12 to +6 dB
- **11 presets:** Flat · Rock · Pop · Jazz · Classical · Dance · Bass boost · Treble boost · Speech · Loudness · Night mode
- **Save own presets**, "All to zero"

### 📱 iPhone, Apple Watch and CarPlay

- Lock screen, Apple Watch and CarPlay show the **station logo as cover**, station name and current title
- Play/pause and volume can be used there; previous/next steps through your stations
- If another app interrupts playback (for example a navigation announcement or a phone call), GLX-Radio tries to resume by itself for **up to 15 minutes**

### 🤝 Working together

- **GLX Radio Windows** grew out of this app and can do everything it can, as a standalone program without Nextcloud. The backup file from "Export" loads there directly, so favorites and folders move to your PC.
<!-- glx-inhalt:end -->

---

## 🧩 Prerequisites

- ☁️ Nextcloud (compatible with current major versions)
- 🐘 PHP 8.0 or higher

## Manual Installation via ZIP File (SFTP / SSH)

If you want to install this app manually as a custom app (`custom_apps`), follow these instructions.

### Enable Prerequisites in Nextcloud
Ensure that your `config/config.php` is configured to allow custom apps. 
If you are not comfortable using text editors like `nano` inside the SSH terminal, 
you can easily inject this configuration automatically using the following SSH command:

```bash
sudo -u www-data php /var/www/nextcloud/occ config:system:set apps_paths 1 path --value="/var/www/nextcloud/custom_apps" &&
sudo -u www-data php /var/www/nextcloud/occ config:system:set apps_paths 1 url --value="/custom_apps" &&
sudo -u www-data php /var/www/nextcloud/occ config:system:set apps_paths 1 writable --value=true --type=boolean
```

*For information – this is how the structure will look inside your `config/config.php` afterwards:*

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

### First-Time Installation
1. Connect to your server via SFTP.
2. Navigate to the `/var/www/nextcloud/` directory. If the `custom_apps` folder does not exist yet,
3. please create it inside this directory exactly as written.
4. Upload the ZIP file (e.g., `glxradio-app_2.1.3.zip` – the latest release from GitHub or the homepage)
5. into the `custom_apps` folder.
6. For future versions, pay attention to the version number in the filename (e.g., `glxradio-app_2.1.4.zip`).
7. Important: For the app to function properly, the extracted folder name must always remain `glxradio`.
   Execute the following chained command via SSH. This enables maintenance mode,
   checks the version, removes old remains, extracts the app cleanly into the correct directory,
   fixes permissions, restarts PHP-FPM, enables the app, and turns maintenance mode off:

```bash
sudo -u www-data php /var/www/nextcloud/occ maintenance:mode --on && cd /var/www/nextcloud/custom_apps && unzip -p
glxradio-app_2.1.3.zip glxradio/appinfo/info.xml | grep version && sudo -u www-data php /var/www/nextcloud/occ app:disable
glxradio && rm -rf /var/www/nextcloud/custom_apps/glxradio && unzip -o glxradio-app_2.1.3.zip -d /var/www/nextcloud/custom_apps/ &&
chown -R www-data:www-data /var/www/nextcloud/custom_apps/glxradio && systemctl restart php8.4-fpm &&
sudo -u www-data php /var/www/nextcloud/occ app:enable glxradio && sudo -u www-data php /var/www/nextcloud/occ maintenance:mode --off
```

Afterwards, you should see a success message in your terminal window:

```bash
glxradio enabled
```

6. Finally, completely reload your Nextcloud page in the browser using the shortcut **Ctrl + F5**. The GLX Radio icon will then appear in your Nextcloud menu.

### Updating the App
To update the app to a newer version, upload the new ZIP file (e.g., `glxradio-app_2.1.4.zip`) 
per SFTP into the `custom_apps` folder and run this chained 
command in one single go (simply replace `glxradio-app_2.1.3.zip` with e.g.: `glxradio-app_2.1.4.zip` in the command with your new filename):

```bash
sudo -u www-data php /var/www/nextcloud/occ maintenance:mode --on && cd /var/www/nextcloud/custom_apps && unzip -p
glxradio-app_2.1.4.zip glxradio/appinfo/info.xml | grep version && sudo -u www-data php /var/www/nextcloud/occ
app:disable glxradio && rm -rf /var/www/nextcloud/custom_apps/glxradio && unzip -o glxradio-app_2.1.4.zip -d
/var/www/nextcloud/custom_apps/ && chown -R www-data:www-data /var/www/nextcloud/custom_apps/glxradio &&
systemctl restart php8.4-fpm && sudo -u www-data php /var/www/nextcloud/occ app:enable glxradio &&
sudo -u www-data php /var/www/nextcloud/occ maintenance:mode --off
```

*Tip: After a successful installation, you can delete the uploaded ZIP files inside the `custom_apps` folder 
via SFTP to avoid accumulation of data trash. The extracted and installed app is located and ready to use inside the folder `/var/www/nextcloud/custom_apps/glxradio`.*



---

## 🔗 More about this app

👉 **[GLX-Radio on gordonx.de](https://gordonx.de/glx-radio-nextcloud-app/)** — description, screenshots and download.

---

<!-- glx-family:start -->
## 🧭 The GLX program family

GLX Radio Nextcloud belongs to these GLX program groups:

**GLX Radio** · [show group](https://github.com/search?q=user%3ADreamdancer100+topic%3Aglx-radio&type=repositories)
- [GLX Radio Windows](https://github.com/Dreamdancer100/GLX-Radio-Windows) – internet radio player for Windows
- [GLX Radio macOS](https://github.com/Dreamdancer100/GLX-Radio-macOS) – internet radio player for macOS

**Nextcloud apps & helpers** · [show group](https://github.com/search?q=user%3ADreamdancer100+topic%3Aglx-nextcloud&type=repositories)
- [GLX Mail Guard](https://github.com/Dreamdancer100/GLX-Mail-Guard) – Nextcloud app: one block list for all mail accounts
- [GLX Photo Manager](https://github.com/Dreamdancer100/GLX-Photo-Manager-Nextcloud-App-) – Nextcloud app that sorts and cleans up photo collections
- [GLX Fullscreen Apps](https://github.com/Dreamdancer100/Nextcloud-GLX-Fullscreen-Apps) – Nextcloud app: run apps in fullscreen
- [GLX Mail Reload](https://github.com/Dreamdancer100/Nextcloud-GLX-Mail-Reload) – Nextcloud app that keeps Nextcloud Mail up to date
- [GLX Passwords](https://github.com/Dreamdancer100/GLX-Passwords) – Firefox password assistant for Nextcloud Passwords
- [GLX Senden An](https://github.com/Dreamdancer100/GLX-Senden-An) – Firefox add-on that sends images to your Nextcloud

🔎 [All GLX programs on GitHub](https://github.com/search?q=user%3ADreamdancer100+topic%3Aglx-tools&type=repositories)
<!-- glx-family:end -->

---

## 📄 License

This project is licensed under the **AGPL-3.0-or-later** license. See the [LICENSE](LICENSE) file for details.

---

<div align="center">

Made with ❤️ by **Dreamdancer100**

</div>
