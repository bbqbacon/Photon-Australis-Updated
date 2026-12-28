<div align="center">

# <img width="36" height="36" align="absmiddle" alt="Green Firefox-Style Circular Logo(1)" src="https://github.com/user-attachments/assets/3c213d04-43ff-4f8c-be9d-ad24dbb395bf" /> Photon-Australis-Updated

Updating [wilfredwee's Photon Australis](https://github.com/wilfredwee/photon-australis) theme for modern Firefox, built on [WaveFox](https://github.com/QNetITQ/WaveFox) 

[![Firefox CSS](https://img.shields.io/badge/Firefox-CSS_Theme-FF7139?style=for-the-badge&logo=firefox&logoColor=white)](https://github.com/bbqbacon/Photon-Australis-Updated/releases)
[![WaveFox](https://img.shields.io/badge/Base-WaveFox-20123A?style=for-the-badge)](https://github.com/QNetITQ/WaveFox)
[![Release](https://img.shields.io/github/v/release/bbqbacon/Photon-Australis-Updated?style=for-the-badge&color=0060DF)](https://github.com/bbqbacon/Photon-Australis-Updated/releases)

</div>

---

## Previews


| 2020 Dark Theme | 2014 Dark Theme |
| :---: | :---: |
| <img width="1563" height="1192" alt="Screenshot 2026-11-28 110053" src="https://github.com/user-attachments/assets/08e53f14-d201-4951-92e2-4f94fdbde748" /> | <img width="1583" height="1218" alt="Screenshot 2026-11-28 110140" src="https://github.com/user-attachments/assets/15fdec79-69de-4bbb-ad21-56b844a6a340" /> |

| 2020 Light Theme | 2014 Light Theme |
| :---: | :---: |
| <img width="1585" height="1226" alt="Screenshot 2026-11-28 110359" src="https://github.com/user-attachments/assets/1f460f26-e746-4dd5-bde6-066eab29546a" /> | <img width="1574" height="1210" alt="Screenshot 2026-11-28 110256" src="https://github.com/user-attachments/assets/733ec341-926e-47cb-9309-771dfc518881" /> |

<details>
<summary><b>  View Original Photon-Australis Reference</b></summary>
<br>
<img width="2048" height="1280" alt="image" src="https://github.com/user-attachments/assets/9dec21b4-dab7-4565-891f-0ee5a173c743" />
<br><br>
<img width="1973" height="1540" alt="screen-1" src="https://github.com/user-attachments/assets/a855af96-4e66-4784-a529-127dba82b3d8" />
</details>

---

##  Installation & Setup

### 1. Enable Custom User Stylesheets
1. Open `about:config` in Firefox and accept the warning.
2. Search for `toolkit.legacyUserProfileCustomizations.stylesheets` and set it to **`true`**.
3. Ensure `sidebar.verticalTabs` is set to **`false`** if you are using horizontal tabs.

### 2. Required WaveFox `about:config` Settings
Set or create the following preferences in `about:config` so attached tabs, rounding, and icons render properly (if a preference doesn't exist yet, select **Boolean** or **Number** and click `+`):

| Preference | Type | Value | Why? |
| :--- | :---: | :---: | :--- |
| `WaveFox.HorizontalTabs.AttachedTabs` | Boolean | **`true`** | Attaches horizontal tabs to the toolbar so tab curves/rounding apply properly |
| `WaveFox.HorizontalTabs.AttachedTabs.Shape` | Number | **`5`** | Closest tab shape setting (`1`–`5` supported in WaveFox) |
| `WaveFox.Toolbar.Roundings` | Number | **`1`** | Required for toolbar button and bar rounding (`1`–`5` supported in WaveFox) |
| `svg.context-properties.content.enabled` | Boolean | **`true`** | Required so SVG icons inherit theme colors properly |
| `WaveFox.Icons` | Number | **`1`** | Required icon pack key (`1` = `firefox-csshacks`, `2` = `Firefox-UI-Fix` / Lepton) |
#### Optional Keys (Only When `WaveFox.Icons` = `2`)
These keys only apply when `WaveFox.Icons` is set to **`2`** (third-party `Firefox-UI-Fix` / Lepton icons):
* `userChrome.icon.panel_full` or `userChrome.icon.panel_photon`
* `userChrome.icon.library`
* `userChrome.icon.panel`
* `userChrome.icon.menu`
* `userChrome.icon.context_menu`
* `userChrome.icon.global_menu`
* `userChrome.icon.global_menubar`
* `userChrome.icon.1-25px_stroke`
* `userChrome.icon.account_image_to_right`
* `userChrome.icon.account_label_to_right`
* `userChrome.icon.menu.full`
* `userChrome.icon.global_menu.mac`

> For more customization options, check out [WaveFox's GitHub repository](https://github.com/QNetITQ/WaveFox).

### 3. Apply the Theme
1. Download the theme files from [**Releases**](https://github.com/bbqbacon/Photon-Australis-Updated/releases).
2. Open `about:support` in Firefox, find **Profile Folder**, and click **Open Folder**.
3. Place the `chrome` folder (containing `userChrome.css` and the `modules/` subfolder) directly inside your active profile directory—make sure the file is named `userChrome.css` and not `userChrome.css.txt`.
4. If updating or testing on a fresh profile/VM, open `about:support` and click **Clear startup cache…**, then restart Firefox.
if you need the themes that were used in previews here are the links

-Photon Dark Theme [Dark Theme](https://addons.mozilla.org/hu/firefox/addon/photon-dark-theme_/)


-Photon Light Theme[Light Theme](https://addons.mozilla.org/hu/firefox/addon/photon-light-borderless/)


-Photon System Default theme [System Theme](https://addons.mozilla.org/en-US/firefox/addon/classicsystemtheme/) not my work


if you see any problems share them whit me in the issues tab please
