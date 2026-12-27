# AI CUP 2026 TEAM_11674｜雙相機太陽能板巡檢

本專案結合紅外線（IR）與可見光（EO）影像，進行太陽能板定位、熱斑與裂紋辨識及根因分析。本儲存庫提供 r20 歷史模型權重的下載、完整性驗證與使用說明；程式碼、操作說明及第 0 折復算資料另由專案網站提供。

- **版本：** `r20-1.0.0`
- **歷史模型權重：** 33 份
- **模型包大小：** 1,715,503,444 bytes（約 1.60 GiB）

## 專案網站與下載入口

**[TEAM_11674 專案網站](https://pv-inspection-11674.pv-inspection-8b46b4d8.workers.dev/#home)**

| 入口 | 用途 |
| --- | --- |
| [程式碼](https://pv-inspection-11674.pv-inspection-8b46b4d8.workers.dev/#overview) | 瀏覽程式碼、資料夾結構及檔案 |
| [README 與操作說明](https://pv-inspection-11674.pv-inspection-8b46b4d8.workers.dev/#readme) | 查看本機復算指令及完整使用說明 |
| [程式與模型下載](https://pv-inspection-11674.pv-inspection-8b46b4d8.workers.dev/#downloads) | 下載程式 ZIP、Git bundle、校驗表與模型權重 |
| [第 0 折實測結果](https://pv-inspection-11674.pv-inspection-8b46b4d8.workers.dev/#results) | 查看 IR、EO 面板定位結果 |
| [GitHub Release — r20-1.0.0](https://github.com/noyaaa1220/AI-CUP-2026-TEAM_11674/releases/tag/r20-1.0.0) | 下載完整模型權重、Manifest 與附件校驗表 |

### 應該下載哪個檔案？

| 使用目的 | 需要下載 |
| --- | --- |
| 查看原始碼與操作說明 | 開啟專案網站的「程式碼」及「README」 |
| 在 CPU 上復算第 0 折面板定位 | `TEAM_11674.zip`；不需要模型權重 |
| 取得 33 份歷史模型權重 | GitHub Release 內的 `TEAM_11674-models.zip`、`model_manifest.json`、`SHA256SUMS.txt` |
| 保留原始程式的 Git 提交歷史 | 專案網站上的 `TEAM_11674.bundle`（選用） |

## 1. 透過網站下載及開始使用

1. 開啟 [專案網站首頁](https://pv-inspection-11674.pv-inspection-8b46b4d8.workers.dev/#home)。
2. 在上方點選「下載」進入 [程式與模型下載頁](https://pv-inspection-11674.pv-inspection-8b46b4d8.workers.dev/#downloads)。
3. 若要復算第 0 折面板定位，點選「下載 TEAM_11674.zip」。
4. 若要查看原始程式或說明，可點選「程式碼」或「README」。
5. 若要取得歷史模型，建議前往下方的 GitHub Release 下載模型 ZIP 及兩份校驗附件。
6. 若要查看復算成績，可開啟 [第 0 折實測結果](https://pv-inspection-11674.pv-inspection-8b46b4d8.workers.dev/#results)。

### 專案網站下載檔案

- [TEAM_11674.zip](https://pv-inspection-11674.pv-inspection-8b46b4d8.workers.dev/downloads/TEAM_11674.zip)：原始碼、固定預測及 554 份官方訓練標註，供第 0 折復算。
- [TEAM_11674.bundle](https://pv-inspection-11674.pv-inspection-8b46b4d8.workers.dev/downloads/TEAM_11674.bundle)：Git 提交歷史（選用）。
- [網站版本 SHA256SUMS.txt](https://pv-inspection-11674.pv-inspection-8b46b4d8.workers.dev/downloads/SHA256SUMS.txt)：網站三種 ZIP／bundle 的校驗表。
- [TEAM_11674-models.zip](https://pv-inspection-11674.pv-inspection-8b46b4d8.workers.dev/downloads/TEAM_11674-models.zip)：歷史模型權重 ZIP 的另一個下載入口。

網站與 GitHub Release 各有自己的 `SHA256SUMS.txt`，校驗表所涵蓋的檔案不同，請依下載來源分開存放，勿互相覆蓋。網站所列模型 ZIP 與 GitHub Release 模型 ZIP 的預期 SHA-256 相同。

## 2. 從 GitHub Release 下載模型權重

請在 [GitHub Release — r20-1.0.0](https://github.com/noyaaa1220/AI-CUP-2026-TEAM_11674/releases/tag/r20-1.0.0) 的 Assets 區域下載以下三個檔案，並存放於同一資料夾。

| 檔案 | 說明 |
| --- | --- |
| [TEAM_11674-models.zip](https://github.com/noyaaa1220/AI-CUP-2026-TEAM_11674/releases/download/r20-1.0.0/TEAM_11674-models.zip) | 33 份歷史模型權重 |
| [model_manifest.json](https://github.com/noyaaa1220/AI-CUP-2026-TEAM_11674/releases/download/r20-1.0.0/model_manifest.json) | 模型路徑、大小及 SHA-256 校驗資訊 |
| [SHA256SUMS.txt](https://github.com/noyaaa1220/AI-CUP-2026-TEAM_11674/releases/download/r20-1.0.0/SHA256SUMS.txt) | Release 附件的 SHA-256 校驗表 |

GitHub 自動產生的 Source code (zip) 或 Source code (tar.gz) 不是模型權重包，也不等同於專案網站的 `TEAM_11674.zip`。

### Linux 指令下載（選用）

```bash
mkdir -p TEAM_11674-download
cd TEAM_11674-download

BASE="https://github.com/noyaaa1220/AI-CUP-2026-TEAM_11674/releases/download/r20-1.0.0"

for FILE in TEAM_11674-models.zip model_manifest.json SHA256SUMS.txt; do
    curl --fail --location --output "$FILE" "$BASE/$FILE" || exit 1
done
```

Windows 使用者亦可透過瀏覽器開啟上述下載連結。

## 3. 驗證檔案完整性

下載完成後，請確認 ZIP 與 Manifest 的 SHA-256 完全符合下方預期值，再進行解壓縮。

| 檔案 | 預期 SHA-256 |
| --- | --- |
| `TEAM_11674-models.zip` | `93c4969b45a445012cabe4cab137fbc5834765ec062b88f32b7071612f5b33a1` |
| `model_manifest.json` | `29fdcba1608c0816efe1ffcaf1da0175acc8f0bf0d2af8805a2c7a86a346ea94` |

### Linux

在 GitHub Release 下載檔案所在資料夾執行：

```bash
sha256sum TEAM_11674-models.zip model_manifest.json
sha256sum -c SHA256SUMS.txt
```

比對上表的預期值，並確認校驗結果皆為 `OK`。

### Windows（PowerShell）

在下載檔案所在資料夾執行：

```powershell
(Get-Item .\TEAM_11674-models.zip).Length
Get-FileHash -Algorithm SHA256 -LiteralPath .\TEAM_11674-models.zip, .\model_manifest.json
```

ZIP 的檔案大小應為 `1715503444` bytes，SHA-256 應與上表完全一致（不區分英文字母大小寫）。

### 逐一驗證 33 份模型（Python 3）

以下程式使用 Python 標準函式庫，不需要 GPU、第三方套件或預先解壓縮模型。

將程式儲存為 `verify_models.py`，放在下載檔案所在資料夾：

```python
import hashlib
import json
import zipfile
from pathlib import Path

manifest = json.loads(Path("model_manifest.json").read_text(encoding="utf-8"))
items = {entry["path"]: entry for entry in manifest["files"]}

if len(manifest["files"]) != 33 or len(items) != 33:
    raise SystemExit("FAIL: manifest")

with zipfile.ZipFile("TEAM_11674-models.zip") as archive:
    if len(archive.infolist()) != 33 or set(archive.namelist()) != set(items):
        raise SystemExit("FAIL: archive members")

    for name, entry in items.items():
        digest = hashlib.sha256()
        with archive.open(name) as stream:
            for chunk in iter(lambda: stream.read(1024 * 1024), b""):
                digest.update(chunk)

        if archive.getinfo(name).file_size != entry["bytes"]:
            raise SystemExit("FAIL: size - " + name)
        if digest.hexdigest() != entry["sha256"]:
            raise SystemExit("FAIL: SHA-256 - " + name)

print("OK: 33/33")
```

執行：

```bash
python3 verify_models.py
```

Windows 若使用 Python Launcher，可執行 `py -3 verify_models.py`。

預期結果為 `OK: 33/33`。若任何校驗失敗，請停止使用該下載副本並重新取得正確的檔案。

## 4. 解壓縮模型與目錄結構

確認檔案完整後，將模型 ZIP 解壓縮至新的資料夾。請至少預留 4 GiB 空間給 ZIP 與解壓副本。

Linux：

```bash
unzip TEAM_11674-models.zip -d extracted_models
```

Windows PowerShell：

```powershell
Expand-Archive -LiteralPath .\TEAM_11674-models.zip -DestinationPath .\extracted_models
```

解壓後的模型根目錄：

```text
extracted_models/
└── weights/
    └── frontend/
        ├── seg/
        ├── dino/
        │   ├── A/
        │   └── B/
        ├── kd/
        └── siamese/
```

| 模型目錄 | 數量 | 用途 |
| --- | ---: | --- |
| `seg/` | 3 | IR 640、IR 1280、EO 1600 面板定位 |
| `dino/A/`、`dino/B/` | 10 | 偽彩廣角熱斑兩路模型，各 5 折 |
| `kd/` | 5 | 近拍與灰階廣角的歷史學生模型 |
| `siamese/` | 15 | EO 孿生裂紋模型，三個種子各 5 折 |
| **合計** | **33** | |

請保留所有子目錄與原始檔名。不同折數可能使用相同檔名，不可將權重直接集中至同一目錄。保留既有 DINO A／B 路徑；歷史訓練名稱與重播槽名存在對調。

## 5. 本機復算第 0 折面板定位（CPU）

若要核對競賽的既有第 0 折面板定位結果，請下載網站的 [TEAM_11674.zip](https://pv-inspection-11674.pv-inspection-8b46b4d8.workers.dev/downloads/TEAM_11674.zip)。

- 程式碼版本：`a4de380c6ce9e3344b006ca31446ef965b733fe8`
- 程式碼 ZIP 的 SHA-256：`b25d7a364b1a0fbb14cf77b3183d4113b44eb2a7c7178d59a6925363b0383495`
- 執行環境：Python 3.11、CPU、Python 標準函式庫（無需 GPU、模型權重或原始影像）。

### 操作步驟

1. 驗證程式 ZIP 的 SHA-256。
2. 解壓縮 `TEAM_11674.zip`。
3. 在終端機進入解壓後的 `TEAM_11674` 目錄。
4. 確認 Python 版本後，執行資料檢查與面板定位復算。

```bash
python3 --version
python3 -I -B -X utf8 scripts/run.py check
python3 -I -B -X utf8 scripts/fold0.py --train official_labels --output ./results/fold0
```

Windows 可將上述指令前方的 `python3` 改為 `py -3.11`（須已安裝 Python 3.11）。

請指定尚不存在的輸出資料夾。執行完成後開啟 `results/fold0/fold0.json`，確認 `passed` 為 `true`。

### 歷史復算結果

| 影像類型 | 張數 | F1 Score |
| --- | ---: | ---: |
| IR（紅外線） | 277 | 0.918332 |
| EO（可見光） | 277 | 0.937388 |

亦可在 [專案網站的實測結果頁](https://pv-inspection-11674.pv-inspection-8b46b4d8.workers.dev/#results) 查看結果，以及 [README 說明頁](https://pv-inspection-11674.pv-inspection-8b46b4d8.workers.dev/#readme) 查看指令。

**注意：** 本步驟使用固定預測與官方訓練標註，不會載入歷史模型權重或重新執行模型推論，因此不能作為從原始影像到最終 F6 的完整推論驗證。

## 6. 使用歷史模型與外部骨幹

模型 ZIP 不包含可獨立執行完整推論所需的全部程式碼、設定、資料及外部骨幹。若要使用歷史權重進行完整推論，須取得與 r20 相容的推論程式及設定，依該程式的模型路徑設定指向對應的 `weights/frontend/` 子目錄，並確認模型架構、折數及輸入規格相符。

### Meta DINOv3 外部骨幹

Meta DINOv3 ViT-L/16（LVD-1689M）不包含於此權重包中。使用者如有需要，請先閱讀 [上游授權條款](https://github.com/facebookresearch/dinov3/blob/main/LICENSE.md)，並依 [Meta 官方專案](https://github.com/facebookresearch/dinov3) 的程序取得。

檔名：

```text
dinov3_vitl16_pretrain_lvd1689m-8aa4cbdd.pth
```

既有版本 SHA-256：

```text
8aa4cbddda325040fc78db2c272754af6ebe8ff2c55f6ec4f1964d8890f66035
```

請依上游條款自行管理外部骨幹。

## 7. 使用限制與版本說明

- 本模型包供 r20 歷史結果核對及復現相關工作使用。
- 部分模型使用回分衍生監督，原 KD 模型曾使用 V1 衍生偽標記，因此本包不可標示為純官方訓練模型或用作新一輪訓練監督。
- 不可混入後期 39 份模型包的權重或設定。
