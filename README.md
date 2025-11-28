# VSCode＋GitHub Copilot で Overleaf の LaTeX を編集する手順書

この手順では、  
**VSCode（Overleaf Workshop）＋ GitHub Copilot を使って、Overleaf の LaTeX プロジェクトを編集する方法**をまとめています。

---

## 1. VSCode に Overleaf Workshop をインストールする

1. VSCode を開く  
2. 拡張機能（Extensions）で **「Overleaf Workshop」** を検索  
3. インストール  
4. 左のアクティビティバーに **葉っぱのアイコン（Overleaf マーク）** が表示されれば成功

---

## 2. Overleaf 側で Cookie を取得する

1. Overleaf の任意のプロジェクトをブラウザで開く  
2. **F12** で開発者ツール（Developer Tools）を開く  
3. 上部タブから **Network（ネットワーク）** を選択  
4. プロジェクトページを **一度リロード（重要！）**  
   - ※リロードしないと **project** が表示されません  
5. Network のリストにある **「project」** をクリック  
6. 「Headers」タブ → **Request Headers** 内の **cookie** を探す  
7. cookie の値（URL を含む文字列）を **コピー**

---

## 3. Cookie を VSCode の Overleaf Workshop に貼り付ける

1. VSCode で Overleaf Workshop の設定画面を開く  
2. 「Cookie を貼り付ける項目」に、先ほど取得した Cookie をそのまま貼り付ける  
3. 設定を保存すると、VSCode と Overleaf が連携される

これで VSCode 側から Overleaf のプロジェクトが読み込めるようになります。

---

## 4. GitHub Copilot を使って .tex を編集する

Overleaf プロジェクトを VSCode で開くと、  
`.tex` ファイル編集時に GitHub Copilot が以下のような補完を行ってくれます。

- 数式環境の補完  
- section / subsection の構造提案  
- figure / table / align などの環境補完  
- BibTeX エントリ補完  
- フォーマットの自動提案  

編集内容は **自動的に Overleaf と同期** されます。

---

## 5. 完了！

VSCode の補完機能、GitHub Copilot の提案、Overleaf のクラウド同期  
この三つが組み合わさることで、快適で強力な LaTeX 編集環境が整います。

---
