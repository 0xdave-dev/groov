# Groov

適用於 macOS、Windows 和 Ubuntu 的黑膠唱盤音樂播放器。支援本機音樂、StreetVoice 單曲、專輯與播放清單，以及桌面佈景主題。

**[下載 Groov for macOS（DMG）](https://github.com/0xdave-dev/groov/releases/latest/download/Groov-macos-arm64.dmg)**  
**[下載 Groov for Windows（x64 安裝檔）](https://github.com/0xdave-dev/groov/releases/download/v0.5.2/Groov-windows-x64.exe)**  
**[下載 Groov for Ubuntu 24.04（x86-64 DEB）](https://github.com/0xdave-dev/groov/releases/download/v0.5.2/Groov-ubuntu-amd64.deb)**

Mac 需要 Apple Silicon 與 macOS 13 或更新版本。打開 DMG 後，將 Groov 拖曳到「應用程式」，再從該資料夾啟動。安裝視窗使用 Finder 原生背景，圖示名稱會隨 macOS 淺色與深色模式自動調整。

Windows 需要 64 位元 Windows 10 或 11，以及 [WebView2](https://developer.microsoft.com/microsoft-edge/webview2/)（多數系統已內建）。執行安裝檔後可從開始功能表開啟。安裝檔不含音樂；歌單保存在 `%APPDATA%\Groove`。Windows 版目前不提供自動更新。

Ubuntu 需要 64 位元 Ubuntu 24.04。下載後可用軟體安裝程式開啟，或執行 `sudo apt install ./Groov-ubuntu-amd64.deb` 安裝。Ubuntu 版目前不提供自動更新。

從 0.5.0 起，Groov 會自動檢查新版並提醒，也可透過右上角或 Groov 選單的「檢查更新…」手動檢查。0.4.1 使用者需先手動安裝一次新版。

版本說明及 SHA-256 檢查碼請見 [Releases](https://github.com/0xdave-dev/groov/releases)。更新檔使用 Sparkle EdDSA 簽章。目前 App 尚未經 Apple Developer ID 公證，macOS 可能要求確認開啟。

Groov 直接讀取使用者選取的本機音樂原檔。安裝檔不含個人音樂或歌單。

本儲存庫提供 Groov 的安裝檔、版本說明與自動更新清單。Groov 為專有軟體，原始碼存放於私人儲存庫。第三方元件遵循各自授權，相關聲明附於 App bundle。
