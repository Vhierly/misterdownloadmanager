### Fixed

- **Resizable windows with a drawn title bar keep the client height asked for** ([#2728](https://github.com/anefzaoui/misterdownloadmanager/issues/2728)): a resizable dialog in Metro and the other drawn-title-bar themes opened 7 px taller than asked on Windows 11 (and kept that extra height after resizing) because `WM_GETMINMAXINFO` still added the top sizing border's height to `ptMinTrackSize` even though the drawn title bar already uses that strip as client area.
