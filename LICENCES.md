# Licences

## quick/quick.txt

速成候選表。每行一個兩字母碼，候選依詞頻排。

內容係 tboard app 內建嗰份詞庫（同 `app/src/main/assets/quick.txt` 逐 byte 一樣）。檔案由
`tools/derive_quick_dict.py` 轉換 OmuType 嘅 `quick_words.bin`、`cangjie.bin`、`quick_ms.bin`
而成；每碼收錄首字有該碼嘅詞，依權重排，再補返 fallback 表認得而詞表冇嘅字。

授權（跟 OmuType 自己嘅 LICENCES.md）：

- 倉頡、速成碼：Unicode Han Database (Unihan), © 1991–2026 Unicode, Inc.,
  [Unicode License v3](https://www.unicode.org/license.txt).
- 排序用嘅詞頻：[words.hk 粵典](https://words.hk/faiman/analysis/) word counts, public
  domain（鳴謝）。只用計數，冇收錄原文。

只公開呢一個檔案；app 其他打包資料（`char_grams.txt` 等）嘅來源包括非商業同 share-alike
授權，唔喺呢個 repo 發佈。
