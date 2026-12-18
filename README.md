# DAPO-Math-17k（DAPO-Math-17K）

Hugging Face 資料集 [BytedTsinghua-SIA/DAPO-Math-17k](https://huggingface.co/datasets/BytedTsinghua-SIA/DAPO-Math-17k) 的完整複本。整份 299.4 MB，一個 repo 放得下，沒有分 part。

## 資料集

| 項目 | 說明 |
|---|---|
| 內容 | 競賽數學題 |
| 訓練步驟 | 文字 RL |
| 規模 | 17,398 題 |
| 用到的訓練框架 | verl，25 支腳本；Molt 的 Qwen3-4B 快速範例 |
| 授權 | Apache-2.0 |

授權是 2026-12-17 從資料集頁面查的；「頁面沒標示」代表頁面沒寫授權，使用前要先確認。原作者的說明和引用方式在 `DAPO-Math-17k/README.md`（Hugging Face 上的 dataset card，原樣保留）。

## 來源

[BytedTsinghua-SIA/DAPO-Math-17k](https://huggingface.co/datasets/BytedTsinghua-SIA/DAPO-Math-17k)，revision `65877096c24ffa7abc4e4fa5edb95cf3413a5674`，2026-12-18 下載，收錄 2 個檔案、299,364,000 bytes，內容沒有修改。每個檔案都核對了位元組數；Git LFS 檔案的 SHA-256 和 Hugging Face 公布的值相同，其他小檔案的 git blob SHA-1 和 Hugging Face 的值相同。`SHA256SUMS` 是下載時算的。

沒有收錄 Hugging Face 的 `.gitattributes`：它只是 Hugging Face 端的 Git LFS 設定，放進來反而會讓有裝 git-lfs 的電腦誤判檔案。

## 收錄範圍

| 檔案（`DAPO-Math-17k/` 底下） | 大小（bytes） | 放在 |
|---|---|---|
| `README.md` | 145 | DAPO-Math-17k |
| `data/dapo-math-17k.parquet` | 299,363,855 | DAPO-Math-17k |

超過 49 MiB 的檔案切成 49 MiB 的分割檔（`檔名.part00`、`.part01`……）；分割檔超過 100 個的，編號用三位數（`.part000`……）。另外有：

- `MANIFEST.tsv`：每個檔案的路徑、大小、SHA-256、核對方式、存放位置和 Hugging Face 下載網址。
- `SHA256SUMS`：合併後各檔案的 SHA-256。

## 還原

下載後合併分割檔：

```bash
git clone --depth 1 https://github.com/chihyu-wang-tsmc/DAPO-Math-17k.git
cd DAPO-Math-17k
for p in $(find DAPO-Math-17k -name '*.part00' -o -name '*.part000'); do f=${p%.part*}; cat "$f".part* > "$f" && rm "$f".part*; done
sha256sum -c SHA256SUMS
```

合併後的 `DAPO-Math-17k/` 和 Hugging Face 上的檔案結構相同，可以用 `datasets.load_dataset("./DAPO-Math-17k")` 讀，或直接讀裡面的檔案。
