# 《WanChai Connection》— 中文漢化 IPS 補丁

**WanChai Connection**（ワンチャイコネクション，日版，世嘉 Saturn / Sega Saturn，1994-11-22，
SEGA 發行／Micronet 開發，商品編號 GS-9007）
繁體中文（台港）漢化 IPS 補丁。

> 📀 遊戲為 **雙碟版**（Disc A + Disc B），兩碟合共一個完整遊戲。

> ⚠️ **本 repo 不包含任何 ROM 資料。** 你需要自己擁有正版日版光碟，
> 再用本 repo 的 IPS 補丁自行打 patch。

兩個碟各自對應一個補丁，唔可以只打其中一個。

---

## 1. 漢化補丁（IPS）

| 碟 | 補丁檔 | 對應原版 ROM |
|---|---|---|
| Disc A | `patches/WanChai_Connection_ZH-TW_DiscA_v1.0.ips` | `WanChai Connection (Japan) (Disc A).bin` |
| Disc B | `patches/WanChai_Connection_ZH-TW_DiscB_v1.0.ips` | `WanChai Connection (Japan) (Disc B).bin` |

兩個補丁都係標準 IPS 格式（`PATCH` … `EOF`），offset 係 **絕對檔案位置**
（直接對應 `.bin` 內嘅 byte offset）。

### 補丁校驗（SHA-256）

| 補丁 | 大小 | SHA-256 |
|---|---|---|
| `WanChai_Connection_ZH-TW_DiscA_v1.0.ips` | （待填） | （待填） |
| `WanChai_Connection_ZH-TW_DiscB_v1.0.ips` | （待填） | （待填） |

---

## 2. 原版 ROM 校驗（一定要對得上先打補丁）

| | Disc A | Disc B |
|---|---|---|
| 檔名 | `WanChai Connection (Japan) (Disc A).bin` | `WanChai Connection (Japan) (Disc B).bin` |
| 大小 | （待填） | （待填） |
| MD5 | （待填） | （待填） |
| SHA-1 | （待填） | （待填） |

> Saturn 嘅 `.bin` 通常係 CD 影像（2048-byte sector），唔好同 emulator 內置
> 嘅純 track 檔搞混。請用你自己 dump 出嚟嘅原版 `.bin`。

---

## 3. 點打補丁

### 用法 A：Rom Patcher JS（網頁版 —— 最簡單，唔使裝任何嘢）⭐ 推薦

1. 開 <https://www.romhacking.net/patch/>（Rom Patcher JS）
   （或直接用 GitHub 版：<https://github.com/btimofeev/RomPatcherJS>）
2. 撳上方 **「Apply Patch / 執行補丁」** 分頁
3. **ROM 欄**揀你嘅乾淨日版 `.bin`（Disc A 就揀 Disc A 嘅 `.bin`）
4. **Patch 欄**揀下載咗嘅 `.ips`（Disc A 對 Disc A 補丁，Disc B 對 Disc B 補丁）
5. 撳 **「Apply patch / 執行補丁」**，再撳輸出連結下載
6. 完！出嚟嘅 `.bin` 就係漢化版

> 💡 Rom Patcher JS 全部喺瀏覽器本地做，**唔會上傳你嘅 ROM**，
> 檔案唔會離開你部機。

### 用法 B：內置工具（只用 Python 3，冇其他 dependency）

```bash
# 睇補丁資訊
python3 tools/ips_tool.py info patches/WanChai_Connection_ZH-TW_DiscA_v1.0.ips

# 打補丁：原版 ROM + 補丁 → 漢化 ROM
python3 tools/ips_tool.py apply "WanChai Connection (Japan) (Disc A).bin" \
        patches/WanChai_Connection_ZH-TW_DiscA_v1.0.ips "WanChai Connection (Japan) (Disc A)_ZH-TW.bin"

python3 tools/ips_tool.py apply "WanChai Connection (Japan) (Disc B).bin" \
        patches/WanChai_Connection_ZH-TW_DiscB_v1.0.ips "WanChai Connection (Japan) (Disc B)_ZH-TW.bin"

# 校驗輸出
python3 tools/ips_tool.py verify "WanChai Connection (Japan) (Disc A)_ZH-TW.bin"
```

### 用法 C：Floating IPS / Lunar IPS

兩個都支援 IPS。留意 Floating IPS 對「輸出比原版大」嘅情況要撳
「Allow creating larger file / 允許擴大檔案」。

---

## 4. 注意事項

- **Disc A 補丁只可以用喺 Disc A，Disc B 補丁只可以用喺 Disc B。**
- 兩個語言/版本嘅補丁 **唔可以互相 patch**，亦唔可以用已 patch 過嘅 ROM 做 base。
- 補丁只改寫部分數據，其餘區域保持原版不變。
- 漢化文字採用 **繁體中文（台港）** 用語。

---

## 5. 版權

補丁內的翻譯文字、中文字型及 IPS 補丁由 **Ashley Yan** 創作，
以 **CC BY-NC-SA 4.0** 授權（詳見 `LICENSE` 及 `translation/CREDIT.txt`）。

遊戲本體《WanChai Connection》版權屬原版權方，本 repo **不包含**原版 ROM，
亦與原版權方無任何關聯或認可。
