# tboard-dicts

tboard 鍵盤（Android）嘅離線詞庫，俾 app 檢查更新用。一個分類一個 folder，每個 folder 入面
係可以直接畀 app 讀嘅 `.txt`。

| Folder | 內容 | App 用喺邊 |
|---|---|---|
| `quick/` | 速成（倉頡首尾碼）候選字同詞 | 中文速成鍵盤 |

## App 點攞更新

設定 › 鍵盤 › 詞庫 › 速成詞庫 › 更新網址，貼 raw URL：

```
https://raw.githubusercontent.com/simonlkch/tboard-dicts/main/quick/quick.txt
```

撳「檢查更新」。App 會比較 `#version`，新過手上嗰份先會下載，寫入暫存檔再改名覆蓋，
所以中途失敗會保留舊詞庫。

## 檔案格式

```
#version 2026-12-09
#codes 641
a	日|日更|日子|日本|…
b	月|用|…
```

- `#version`：ISO 日期。用字串比較，一定要 `YYYY-MM-DD`。
- `#codes`：跟住有幾多行碼。App 用佢擋截斷檔（下載唔完整會靜靜哋少幾行，parse 唔會出錯）。
- 每行 `<碼>\t<候選...>`，候選用 `|` 分隔，單字或詞都可以，順序就係候選順序。
- 大細寫冇所謂，app 會 lowercase。

加新分類就開新 folder，並喺呢度加一行；格式唔同就跟返該 folder 自己嘅 `README.md`。

## 授權

- `quick/quick.txt`：由 [rime-cangjie](https://github.com/rime/rime-cangjie)（速成碼）同
  [rime-essay](https://github.com/rime/rime-essay)（排序頻率）產生；倉頡字母系統本身來自
  [Unicode Han Database (Unihan)](https://www.unicode.org/reports/tr38/)，© Unicode, Inc.，
  [Unicode License v3](https://www.unicode.org/license.txt)。詳見 [LICENCES.md](LICENCES.md)。
