# Licences

## quick/quick.txt

速成候選表。每行一個兩字母碼，候選依詞頻排。

由 tboard 嘅 `spike/build_quick_dict.py` 產生：`Rime cangjie5` 基本表攞每字嘅速成碼
（首尾字母），`rime-essay` 攞字頻排序；單字以外嘅詞候選由同一個頻率表過濾出嚟。
呢份檔案同 tboard app 內建嗰份逐 byte 一樣。

授權：

- 倉頡碼表：[rime-cangjie](https://github.com/rime/rime-cangjie)（Rime cangjie5 基本表）。
- 字頻：[rime-essay](https://github.com/rime/rime-essay)。
- 倉頡字母系統本身屬 Unicode Han Database (Unihan) 範圍，© Unicode, Inc.，
  [Unicode License v3](https://www.unicode.org/license.txt)。

只公開呢一個檔案；app 其他打包資料（`char_grams.txt` 等）嘅來源包括非商業同 share-alike
授權，唔喺呢個 repo 發佈。
