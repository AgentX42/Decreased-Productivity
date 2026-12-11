# Decreased Productivity - Window Mode

A Firefox fork of Decreased Productivity that lets you customize the appearance of websites and toggle cloaking for an individual tab, a browser window, or all windows.

**Firefox installation:** [Download the signed Firefox add-on from Releases](https://github.com/AgentX42/Decreased-Productivity/releases) (the first signed release is pending Mozilla approval).

## Original project

Based on Decreased Productivity by Andrew Young (andryou), with contributions from the original project contributors.

- [Original add-on on GitHub](https://github.com/andryou/Decreased-Productivity)
- [Original Add-On Featured on Lifehacker](https://lifehacker.com/5666312/decreased-productivity-for-chrome-camouflages-your-non+work-browsing)

## Features

- Pinnable Firefox toolbar button with a mode indicator in its context menu.
- Tab mode: toggle the current tab independently.
- Window mode: toggle all applicable tabs in the current window; new tabs inherit that window's state.
- Global mode: toggle all applicable tabs in all windows.
- Domain exceptions: **Exclude from Cloaking**, **Enforce Cloaking**, and **Remove Exception**.
- Customize fonts, colors, image opacity, page titles, favicons, and custom CSS.
- Five appearance modes: Paranoid, SFW0 (labeled SFW), SFW1, SFW2, and NSFW.
- Configurable keyboard shortcuts, including Ctrl+F12 to toggle and Alt+P for Paranoid mode.
- Import and export settings, and open links/images in cloaked tabs from the context menu.
- Retains the original project's existing translations; the new mode labels and updated domain terminology are available in English.

## To Use

### Install permanently

1. Download the Mozilla-signed .xpi from the [Releases page](https://github.com/AgentX42/Decreased-Productivity/releases) once it is available.
2. In Firefox, open about:addons and select Install Add-on From File from the gear menu.
3. Select the .xpi and approve the Firefox installation prompt.
4. Pin the extension from Firefox's Extensions menu.

### Try a development build

1. Download the ZIP of the window-mode branch and extract it.
2. Open about:debugging#/runtime/this-firefox in Firefox.
3. Click Load Temporary Add-on and select manifest.json from the extracted folder.
4. The temporary add-on is removed when Firefox restarts.

### Use the extension

Right-click the toolbar coffee cup to choose Tab, Window, or Global mode, then click the icon to toggle cloaking. Selecting Global mode enables cloaking across all applicable windows. Use the Domain exceptions submenu to override the selected mode for particular websites. Open Options to customize appearance and shortcuts.

The extension changes page appearance; it is not an access-control, privacy, or security tool. Its settings and domain exceptions are stored locally; it does not transmit user data to a server.

## License

GNU General Public License v3.0 only, as specified for the original Firefox add-on. See [LICENSE](LICENSE). Original copyrights and third-party library licenses remain in effect.
