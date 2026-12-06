<div align="center">

# <img width="36" height="36" align="absmiddle" alt="Green Firefox-Style Circular Logo(1)" src="https://github.com/user-attachments/assets/3c213d04-43ff-4f8c-be9d-ad24dbb395bf" /> Photon-Australis-Updated

**Updating [wilfredwee's Photon Australis](https://github.com/wilfredwee/photon-australis) theme for modern Firefox, built on [WaveFox](https://github.com/QNetITQ/WaveFox) :]**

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
| `WaveFox.HorizontalTabs.AttachedTabs.Shape` | Number | **`5`** | Closest tab shape setting for this Australis/WaveFox setup |
| `WaveFox.Toolbar.Roundings` | Number | **`1`** | Required for toolbar button and bar rounding |
| `svg.context-properties.content.enabled` | Boolean | **`true`** | Allows SVG toolbar and menu icons to inherit theme colors properly |
| `WaveFox.Icons` | Number | **`1`** | Enables iconized menus/context styles (`1` = `firefox-csshacks`, `2` = `Firefox-UI-Fix`) |

> For more customization options, check out [WaveFox's GitHub repository](https://github.com/QNetITQ/WaveFox).

### 3. Apply the Theme
1. Download the theme files from [**Releases**](https://github.com/bbqbacon/Photon-Australis-Updated/releases).
2. Open `about:support` in Firefox, find **Profile Folder**, and click **Open Folder**.
3. Place the `chrome` folder (containing `userChrome.css` and the `modules/` subfolder) directly inside your active profile directory—make sure the file is named `userChrome.css` and not `userChrome.css.txt`.
4. If updating or testing on a fresh profile/VM, open `about:support` and click **Clear startup cache…**, then restart Firefox.

### 4. Circular Back / Forward / Reload Styling (`userChrome.css`)
Make sure your `@import` lines use valid preference names (for example `-moz-pref("sidebar.verticalTabs", true)` without stray characters) and keep your circular navigation button rules intact in light and dark mode:

```css
/* --- Base Circular Layout for Back, Forward & Reload --- */
#back-button .toolbarbutton-icon,
#forward-button .toolbarbutton-icon,
#reload-button .toolbarbutton-icon {
  border-radius: 50% !important;
  padding: 6px !important;
  width: 30px !important;
  height: 30px !important;
  box-sizing: border-box !important;
  transition: background-color 0.15s ease !important;
}

/* --- LIGHT MODE --- */
@media (prefers-color-scheme: light) {
  #back-button .toolbarbutton-icon {
    border: 1px solid #707070 !important;
    background-color: transparent !important;
  }

  #back-button:hover .toolbarbutton-icon {
    border-color: #333333 !important;
    background-color: rgba(0, 0, 0, 0.08) !important;
  }

  #forward-button:hover:not([disabled]) .toolbarbutton-icon,
  #reload-button:hover:not([disabled]) .toolbarbutton-icon {
    background-color: rgba(0, 0, 0, 0.08) !important;
  }
}

/* --- DARK MODE --- */
@media (prefers-color-scheme: dark) {
  #back-button .toolbarbutton-icon {
    border: 1px solid rgba(255, 255, 255, 0.1) !important;
    background-color: #525252 !important;
  }

  #back-button:hover .toolbarbutton-icon {
    background-color: #636363 !important;
  }

  #forward-button:hover:not([disabled]) .toolbarbutton-icon,
  #reload-button:hover:not([disabled]) .toolbarbutton-icon {
    background-color: rgba(255, 255, 255, 0.12) !important;
  }
}
