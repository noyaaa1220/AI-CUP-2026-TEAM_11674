# AI-CUP-2026-TEAM_11674 歷史模型下載與使用說明

本文件說明如何下載、驗證及使用 TEAM_11674 的 r20 歷史模型權重與相關材料。

- **版本：** `r20-1.0.0`
- **模型權重：** 33 份
- **模型包大小：** 1,715,503,444 bytes（約 1.60 GiB）

## 1. 下載檔案

請前往 [GitHub Release — r20-1.0.0](https://github.com/noyaaa1220/AI-CUP-2026-TEAM_11674/releases/tag/r20-1.0.0)，在 Assets 區域下載以下三個檔案，並存放於同一資料夾。

| 檔案 | 說明 |
| --- | --- |
| [TEAM_11674-models.zip](https://github.com/noyaaa1220/AI-CUP-2026-TEAM_11674/releases/download/r20-1.0.0/TEAM_11674-models.zip) | 33 份歷史模型權重 |
| [model_manifest.json](https://github.com/noyaaa1220/AI-CUP-2026-TEAM_11674/releases/download/r20-1.0.0/model_manifest.json) | 模型路徑、檔案大小及 SHA-256 校驗資訊 |
| [SHA256SUMS.txt](https://github.com/noyaaa1220/AI-CUP-2026-TEAM_11674/releases/download/r20-1.0.0/SHA256SUMS.txt) | 附件的 SHA-256 校驗表 |

請勿將 GitHub 自動產生的 Source code (zip) 或 Source code (tar.gz) 誤認為模型權重包。

### Linux 指令下載（選用）

```bash
mkdir -p TEAM_11674-download
cd TEAM_11674-download

BASE="https://github.com/noyaaa1220/AI-CUP-2026-TEAM_11674/releases/download/r20-1.0.0"

for FILE in TEAM_11674-models.zip model_manifest.json SHA256SUMS.txt; do
    curl --fail --location --output "$FILE" "$BASE/$FILE" || exit 1
done
```

Windows 使用者也可直接透過瀏覽器開啟上述下載連結。

## 2. 驗證檔案完整性

下載完成後，請先確認 ZIP 和 Manifest 的 SHA-256 與下方的預期值完全一致，再進行解壓縮。

| 檔案 | 預期 SHA-256 |
| --- | --- |
| `TEAM_11674-models.zip` | `93c4969b45a445012cabe4cab137fbc5834765ec062b88f32b7071612f5b33a1` |
| `model_manifest.json` | `29fdcba1608c0816efe1ffcaf1da0175acc8f0bf0d2af8805a2c7a86a346ea94` |

### Linux

在下載的檔案所在資料夾執行：

```bash
sha256sum TEAM_11674-models.zip model_manifest.json
sha256sum -c SHA256SUMS.txt
```

比對上表的預期值，並確認校驗結果皆為 `OK`。

### Windows（PowerShell）

在下載的檔案所在資料夾執行：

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

## 3. 解壓縮模型權重

確認檔案完整後，將模型 ZIP 解壓縮至新的資料夾。請至少預留 4 GiB 空間給 ZIP 與解壓副本。

Linux：

```bash
unzip TEAM_11674-models.zip -d extracted_models
```

Windows PowerShell：

```powershell
Expand-Archive -LiteralPath .\TEAM_11674-models.zip -DestinationPath .\extracted_models
```

解壓後的模型根目錄為：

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

## 4. 使用模型與外部骨幹

這份 ZIP 是歷史模型權重包，**不包含可獨立執行完整推論所需的全部程式碼、設定、資料及外部骨幹**。

若要使用歷史權重進行完整推論，須取得與 r20 相容的推論程式及設定，依該程式的模型路徑設定指向對應的 `weights/frontend/` 子目錄，並確認模型架構、折數及輸入規格相符。

### Meta DINOv3 外部骨幹

所需的 Meta DINOv3 ViT-L/16（LVD-1689M）骨幹不包含於此權重包中。使用者如有需要，請先閱讀 [上游授權條款](https://github.com/facebookresearch/dinov3/blob/main/LICENSE.md)，並依 [Meta 官方專案](https://github.com/facebookresearch/dinov3) 的程序取得。

檔名：

```text
dinov3_vitl16_pretrain_lvd1689m-8aa4cbdd.pth
```

既有版本 SHA-256：

```text
8aa4cbddda325040fc78db2c272754af6ebe8ff2c55f6ec4f1964d8890f66035
```

請依上游條款自行管理外部骨幹。

## 5. 第 0 折面板定位結果復算

若需核對既有面板定位結果，可使用另外提供的 [程式碼與單折復算包](https://pv-inspection-11674.pv-inspection-8b46b4d8.workers.dev/downloads/TEAM_11674.zip)。

- 程式碼版本：`a4de380c6ce9e3344b006ca31446ef965b733fe8`
- 程式碼 ZIP 的 SHA-256：`b25d7a364b1a0fbb14cf77b3183d4113b44eb2a7c7178d59a6925363b0383495`

確認該 ZIP 完整後，解壓並進入 `TEAM_11674` 目錄，使用 Python 3.11 執行：

```bash
python3 -I -B -X utf8 scripts/run.py check
python3 -I -B -X utf8 scripts/fold0.py --train official_labels --output ./results/fold0
```

請指定尚不存在的輸出資料夾。

歷史復算結果（IR、EO 各 277 張）：

| 項目 | F1 Score |
| --- | ---: |
| IR 面板定位 | 0.918332 |
| EO 面板定位 | 0.937388 |

驗收時，請確認結果檔內的 `passed` 為 `true`。

**注意：** 第 0 折復算使用固定預測與官方訓練標註，不會載入上述模型權重或重新執行推論，因此不能作為從原始影像到最終 F6 的完整推論驗證。

## 6. 使用限制與版本說明

- 本模型包供 r20 歷史結果核對與復現相關工作使用。
- 部分模型使用回分衍生監督，原 KD 模型曾使用 V1 衍生偽標記，因此本包不可標示為純官方訓練模型或用作新一輪訓練監督。
- 不可混入後期 39 份模型包的權重或設定。
