# Save Manager User Guide

[简体中文](使用说明.md) | **English**

A lightweight Windows desktop save-directory manager built with Python's standard-library Tkinter, requiring no third-party Python packages.

## Launch

On Windows 11, double-click `存档管家-图标更新版.exe` (or the original `存档管家.exe`) directly—no separate Python install is needed. Keep `存档管家.ini` and `存档管家图标.png` in the same folder as the executable; the `icon` folder stores downloaded game cover thumbnails.

If running from source, install Python 3.10 or newer (with Tcl/Tk enabled in the Windows installer), then double-click `存档管家.py` or run:

```powershell
py 存档管家.py
```

## Features

- Scans user directories including `Roaming`, `Local`, `LocalLow`, `Documents`, `Documents\My Games`, `Saved Games`, `Public Documents`, `Public Documents\Steam\RUNE`, `Steam userdata`, and custom user-added folders.
- Walks up to four directory levels under the locations above. Prioritizes folders whose names, files, or Steam Cloud paths match save-game patterns while excluding caches, logs, configs, and common non-game software data (e.g., Feishu/Lark, Jianying/CapCut, WeChat, Adobe, Everything/Voidtools). Uncertain entries keep a question-mark icon instead of claiming a confirmed match.
- Game name detection skips numeric save slots and names like `quicksave`/`save`, walking up to find the game folder name (for example, `DeathStranding\1638\quicksave4`). Under `RUNE` and `GSE Saves`, immediate numeric subfolders are queried as Steam AppIDs against the Steam Store.
- Double-click a game entry or click "Open" (`打开`) in the details pane to open its save directory in File Explorer. Checkboxes on the right support multi-select; when at least one game is selected, the red "Delete Selected" (`删除所选`) button moves the corresponding save directories to the Windows Recycle Bin after confirmation (game install folders are never deleted). Use "Add Save Folder" (`添加存档目录`) for other release-group folders or custom paths.
- Playtime is accumulated from observed Windows processes and stored in `%LOCALAPPDATA%\SaveLibrary\library.json`. Tracking starts only after the first run of this tool and may not auto-match if the game name and executable name differ.
- Folder names are matched online via Steam Store search, preferring locally cached Steam client icons when available and otherwise downloading Steam artwork. If Steam cannot confirm a name, it attempts an exact-title lookup on Chinese or English Wikipedia for a page thumbnail. Uncertain entries show a question-mark placeholder. Downloaded images are cached in the `icon` folder next to the app; thumbnails are resized to square images using Windows PowerShell / `System.Drawing`.
- Multiple save directories belonging to the same game are merged into a single row. Matched games are sorted newest-first by last modified time; unmatched items go into a collapsed "Unknown" (`未知`) section. The last modified time is shown after the game title. The list-to-details ratio defaults to roughly 58:42 with a draggable splitter and persistent scrollbar. The list rescans automatically after moving items to the Recycle Bin.
- During scanning and organization, a centered progress dialog ("正在检索游戏名称和图标") locks main-window interaction until icons load and sorting finishes. Unmatched games move into "Unknown" once scanning completes so lookups never hang indefinitely.
- Window size, position, maximize state, and splitter position are saved automatically to `存档管家.ini` next to the app and restored on next launch. Checkboxes and UI fonts have been enlarged for readability.
- Open "Settings" (`设置`) at the top to adjust global font size via a slider; font size, checkbox size, and sidebar width scale together and persist in `存档管家.ini`.

## Save Location References

Windows has no universal save directory. Scanning covers common user data roots informed by Steam's userdata layout and the Ludusavi/PCGamingWiki manifest. Actual locations vary by game, storefront, username, install location, and release group—use manual folder addition to cover edge cases.

- [Steam Support: Steam Cloud file locations](https://help.steampowered.com/en/faqs/view/68d2-35ab-09a9-7678)
- [Steamworks: Steam Cloud path variables](https://partner.steamgames.com/doc/features/cloud)
- [Ludusavi manifest (PCGamingWiki save location database)](https://github.com/mtkennerly/ludusavi-manifest)
- [MediaWiki PageImages API (game page thumbnails)](https://www.mediawiki.org/wiki/API:Pageimages)
- [Feishu: Windows local data directory notes](https://www.feishu.cn/hc/en-US/articles/808650135488-add-feishu-to-your-antivirus-software-s-allowlist) · [Jianying project directory reference](https://www.zhihu.com/en/answer/1767225093) · [WeChat `xwechat_files` directory reference](https://filepathgeek.com/posts/wechat-chat-files-location/)

Detection relies on folder and file heuristics because game save formats are not standardized. Manually added folders or their subfolders are only added to the game save list if they match save-data patterns. Entries without an available Steam/Wikipedia page, with heavily abbreviated folder names, or scanned offline keep the question-mark marker.
