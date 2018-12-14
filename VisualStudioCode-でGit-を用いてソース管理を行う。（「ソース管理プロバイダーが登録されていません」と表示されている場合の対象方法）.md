# VisualStudioCode でGit を用いてソース管理を行う。
1. [git](https://git-scm.com/downloads) をダウンロード
2. エクスプローラーでgit.exe のPath を確認
    * 大体の場合、以下に存在するが確認が必要
        ```
        C:\Program Files\Git\bin\git.exe
        ```
3. VisualStudioCode で左下の歯車マークをクリック
4. 「設定」をクリック
5. 設定の検索バーで「git.path」を入力
6. 「settings.json で編集」をクリック
7. 確認した、git.exe のPath を以下のように追記し、保存
    ```
    "git.path": "C:\\Program Files\\Git\bin\\git.exe"
    ```
    * 入力する際"\\"は、上記のようにエスケープする事