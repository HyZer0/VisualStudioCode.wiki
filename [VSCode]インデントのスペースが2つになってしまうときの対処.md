## 通常の設定の場合

1. 歯車マーク > 設定 > 設定の検索にて以下を記載
    ```
    @ext:yzhang.markdown-all-in-one
    ```
2. 以下の項目を編集し「inherit」に変更する
    * Markdown > Extension > List: Indentaion Size
3. 修正がされていれば、完了

## Markdown All in One が拡張機能として追加されている場合

1. 以下の設定に変更すること（デフォルト: `adaptive`）
    ```
    "markdown.extension.list.indentationSize": "inherit"
    ```