# 《WanChai Connection》— 中文漢化補丁（xdelta / VCDIFF）

**WanChai Connection**（ワンチャイコネクション，日版，世嘉 Saturn / Sega Saturn，1994-11-22，
SEGA 發行／Micronet 開發，商品編號 GS-9007）
**繁體中文（香港）** 漢化補丁。

> 📀 遊戲為 **雙碟版**（Disc A + Disc B），兩碟合共一個完整遊戲。

> ⚠️ **本 repo 不包含任何 ROM 資料。** 你需要自己擁有正版日版光碟，
> 再用本 repo 的補丁自行打 patch。

---

## 1. 補丁下載

補丁係 **xdelta（VCDIFF）** 格式，因為要 patch 嘅係整隻 CD 影像（`.bin`），
唔係細至可以用 IPS 嘅程度。

補丁檔喺 **Releases**（唔喺 repo 檔案區，因為每個 150–161MB，超過 GitHub
單檔 100MB 限制）：

🔗 **https://github.com/PSPNDSGBASP/wanchai-connection-zh/releases/tag/v1.0**

| 碟 | 補丁檔 | 大小 |
|---|---|---|
| Disc A | `WanChai.Connection.HK-TC-Full.Disc.A.xdelta` | 150,313,446 bytes |
| Disc B | `WanChai.Connection.HK-TC-Full.Disc.B.3A.3C.xdelta` | 161,413,395 bytes |

### 補丁校驗（SHA-256）

| 補丁 | SHA-256 |
|---|---|
| Disc A | `8293cf87971bd41867d8cf21dbd53e3e0839e86f6e89cac1e47fd5176d7b93d3` |
| Disc B | `77f06a814db363eca9779f32876119c64601fbe065854978f249d109d23d5b97` |

（同目錄亦有 `SHA256SUMS.txt`，可用 `sha256sum -c SHA256SUMS.txt` 一次過核對。）

---

## 2. 原版 ROM

| | Disc A | Disc B |
|---|---|---|
| 補丁製作時所用原版 | `WanChai Connection (Japan) (Disc A).bin` | `WanChai Connection (Japan) (Disc B) (3A, 3C).bin` |

> ⚠️ **Disc B 請留意**：補丁係對住 `WanChai Connection (Japan) (Disc B) (3A, 3C).bin`
> 呢個 **雙 track 命名** 嘅 dump 製作。若你手上嘅 Disc B dump 唔係同一個 dump
> （檔名／光碟 dump 版本唔同），patch 會 fail 或者出亂碼。
> 建議先試 patch，輸出結果唔正常就檢查返 base ROM 係咪同款。

> ⚠️ 請使用**自己 dump 出嚟嘅乾淨原版** `.bin`。
> 唔好用 emulator 內置嘅 track 檔、亦唔好用已 patch 過嘅檔案做 base。

---

## 3. 點打補丁

### 用法 A：Rom Patcher JS（網頁版 —— 唔使裝任何嘢）⭐ 推薦

Rom Patcher JS 支援 **xdelta / VCDiff**（含 DJW secondary compressor），
所以可以直接喺瀏覽器度打，**完全唔使上傳你嘅 ROM**。

1. 開 <https://www.romhacking.net/patch/>
   （Rom Patcher JS 官方站：<https://www.marcrobledo.com/RomPatcher.js/>，
   GitHub：<https://github.com/marcrobledo/RomPatcher.js>）
2. 撳 **「Apply Patch」** 分頁
3. **ROM 欄**揀你嘅乾淨原版 `.bin`
   （Disc A 補丁 → Disc A 嘅 `.bin`；Disc B 補丁 → Disc B 嘅 `.bin`）
4. **Patch 欄**揀下載咗嘅 `.xdelta`
5. 撳 **「Apply patch」**，再撳輸出連結下載漢化版 `.bin`
6. 兩碟都打完 → 用 emulator 載入漢化版

> 💡 呢個版本嘅 Rom Patcher JS 全部喺瀏覽器本地做，**唔會上傳你嘅 ROM**，
> 檔案唔會離開你部機。
> ⚠️ 但 150MB 補丁 + 幾百 MB ROM 喺瀏覽器入面要食唔少記憶體，
> 手機可能會爆 mem，建議用電腦。

### 用法 B：xdelta3（command line，功能最齊）

下載 <https://github.com/jmacd/xdelta>（Windows 有 `xdelta3.exe`，
Linux/Mac 用 `brew install xdelta` 或自行編譯）。

```bash
# Disc A
xdelta3 -d -f "WanChai Connection (Japan) (Disc A).bin" \
        "WanChai.Connection.HK-TC-Full.Disc.A.xdelta" \
        "WanChai Connection (HK-TC-Full) (Disc A).bin"

# Disc B
xdelta3 -d -f "WanChai Connection (Japan) (Disc B) (3A, 3C).bin" \
        "WanChai.Connection.HK-TC-Full.Disc.B.3A.3C.xdelta" \
        "WanChai Connection (HK-TC-Full) (Disc B).bin"
```

> 想輸出到 stdout（唔產生中間檔）：`xdelta3 -d -s source.bin patch.xdelta > out.bin`

### 用法 C：Rom Patcher JS 跑喺 Node.js（批次／自動化）

```bash
git clone https://github.com/marcrobledo/RomPatcher.js.git
cd RomPatcher.js && npm install
node index.js patch "原版.bin" "WanChai.Connection.HK-TC-Full.Disc.A.xdelta"
```

---

## 4. 注意事項

- **Disc A 補丁只可以用喺 Disc A，Disc B 補丁只可以用喺 Disc B。**
- 唔可以用已 patch 過嘅 ROM 做 base。
- GitHub 會把檔名入面嘅括號／逗號轉成 `.`，所以 Release 上面
  `WanChai.Connection.HK-TC-Full.Disc.B.(3A, 3C).xdelta` 顯示為
  `WanChai.Connection.HK-TC-Full.Disc.B.3A.3C.xdelta`（內容一模一樣）。
- 補丁係整碟級改寫，輸出嘅 `.bin` 同原版 **唔同大小** 嘅話唔好驚，
  正常情況下應與原版同 size。
- 補丁只改寫有漢化嘅部分，其餘區域保持原版不變。
- 漢化文字採用 **繁體中文（香港）** 用語（HK-TC）。

---

## 5. 版權

補丁內的翻譯文字、中文字型及 xdelta 補丁由 **Ashley Yan** 創作，
以 **CC BY-NC-SA 4.0** 授權（詳見 `LICENSE` 及 `translation/CREDIT.txt`）。

遊戲本體《WanChai Connection》版權屬原版權方，本 repo **不包含**原版 ROM，
亦與原版權方無任何關聯或認可。
