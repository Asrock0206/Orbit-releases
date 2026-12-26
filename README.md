# Orbit 更新檔

這裡只放 Orbit（Windows 上的 Android 模擬器）的更新檔，不含原始碼，也**不含 Android 系統檔**，單獨下載無法使用。

已經有 Orbit 的電腦：開啟 `Orbit.exe` → 按右上角「檢查更新」。

0.1 版沒有更新按鈕，第一次要手動換：
1. 關掉所有模擬器和多開器。
2. 到 [Releases](../../releases/latest) 下載 `Orbit.exe` 和 `gfxstream_backend.dll`。
3. 覆蓋到原本的 Orbit 資料夾。模擬器裡的 App 和資料不會動到。

更新時只從這裡下載檔案並核對 SHA-256，不會上傳任何資料。

`gfxstream_backend.dll` 編譯自 Google 的 [gfxstream](https://android.googlesource.com/platform/hardware/google/gfxstream)（有修改），授權見 `LICENSE-gfxstream.txt`。
