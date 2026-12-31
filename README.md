<p align="center"><img src="images/icon.png" width="96" alt="Orbit"></p>
<h1 align="center">Orbit</h1>
<p align="center">從頭用 Rust 寫的 Windows Android 模擬器，為多開和長時間掛機而做</p>

![模擬器視窗](images/desktop.png)

## 特色

**省資源**
- **記憶體用多少佔多少**：設定的是上限，不會一開機就佔滿；沒人操作時自動把空出來的還給電腦。
- **顯示記憶體大約減半**：遊戲的 ASTC 壓縮貼圖直接轉成顯示卡認得的 BC7，不再解成四倍大的原圖（OpenGL 模式）。
- **縮到最小時少做工**：看不到的畫面不搬，CPU 用得更少。

**開得快、好多開**
- **開機約 8 秒**（測試機：Ryzen 7 5700X）。
- **連結複製**：複製出來的模擬器共用系統、App 和遊戲，只多存改過的部分。
- **一次管全部**：全部啟動、全部關閉、排列視窗、每台各自的記憶體、核心數、解析度和顯示卡。

**順手**
- 電腦鍵盤直接打字，支援 Windows 的中文輸入法；每個遊戲可以各存一套按鍵對應。
- Ctrl＋滾輪縮放、拖 APK 進視窗就安裝、共用資料夾、截圖、錄影、虛擬定位、老闆鍵。
- 更新率 30～240，Vulkan、OpenGL、2D 三種繪圖方式可以切換。
- 能執行只有 ARM64 版的 App。

**手機遠端**
- 用手機看模擬器畫面、聽聲音、直接用手指操作，也能啟動和關閉模擬器、改每台的設定、看模組、聊天。
- 手機會顯示電腦的 Orbit 版本，不能配合時才提醒；Android App 可以直接更新電腦上的 Orbit（兩邊都要 0.17.2 以上）。
- **Android**：下載 [OrbitRemote.apk](https://github.com/E1024181016/Orbit-releases/releases/latest/download/OrbitRemote.apk)（Android 7 以上），在家裡同一個 Wi-Fi 就能用。之後 App 會自己檢查新版，按一下就更新。
- **iPhone**（iOS 15 以上）：不用安裝。多開器按「遠端」→「在外面也能用」→「配對新手機」，用相機掃 QR Code，再加到主畫面。可以打字，也能輸入中文。
- 在外面用、iPhone 版和掃碼配對，需要跟提供 Orbit 給你的人拿通行密碼。iOS 15 只能直接連線，有些網路（例如用別支手機分享的）會看不到畫面。
- 手機要先配對（核對兩邊的 6 位數字），連線全程加密，預設關閉。

**可以擴充**
- **模組**：把自己的工具放進資料夾，就能跟著指定的模擬器一起啟動，管理畫面直接開在 Orbit 裡。
- **命令列**：`orbit list`、`launch`、`quit`、`installapp`、`runapp`…，方便寫批次檔。
- **故障通知**：模擬器出狀況時，發訊息到你自己的 Discord。
- **Hyper-V 開關**：需要時可以直接在多開器裡開或關（重開機後生效）。

## 一張圖看完

<img src="images/features.png" width="760" alt="Orbit 特色介紹：自行研發技術、手機遠端、模組、多開管理、效能、安全、操作、穩定性">

## 畫面

多開器

![多開器](images/manager.png)

七種介面風格，也可以換上自己的背景圖

![介面風格](images/themes.png)

每一項設定都有說明

<img src="images/settings.png" width="520" alt="設定">

## 需要什麼

- 64 位元的 Windows 10 或 11，Intel 或 AMD 處理器，BIOS 要開虛擬化
- Windows 的「Windows Hypervisor Platform」功能，**不需要 VirtualBox**
- 建議 8 GB 以上記憶體；有獨立顯示卡比較順

## 下載前請先看

這裡**只放 Orbit 的程式，不含 Android 系統檔**，單獨下載還不能玩遊戲。

- **已經有 Orbit**：開啟 `Orbit.exe`，按右上角「檢查更新」。
- **0.1 版沒有更新按鈕**：到 [Releases](../../releases/latest) 下載 `Orbit-Setup.exe`，選原本的 Orbit 資料夾，按「更新」。App 和資料不會動到。

更新時只從這裡下載檔案並核對 SHA-256，不會上傳任何資料。

## 授權

- `gfxstream_backend.dll` 編譯自 Google 的 [gfxstream](https://android.googlesource.com/platform/hardware/google/gfxstream)（有修改），授權見 `LICENSE-gfxstream.txt`。
- ASTC 貼圖解碼改寫自 [Mesa](https://gitlab.freedesktop.org/mesa/mesa)（MIT 授權），授權見 `LICENSE-mesa-astc.txt`。
- 遠端聲音的壓縮使用 [libopus](https://opus-codec.org)（BSD 授權，有小幅修改），授權見 `LICENSE-opus.txt`。
- iPhone 的直接連線使用 [str0m](https://github.com/algesten/str0m)（MIT／Apache-2.0 授權）。

這裡不含原始碼。
