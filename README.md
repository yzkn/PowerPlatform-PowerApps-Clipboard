# PowerPlatform-PowerApps-Clipboard

Power Apps のキャンバスアプリから、クリップボードにテキストをコピーする見本です。文字列、一覧の行、見出し付きの表をコピーできます。

![アプリの画面](Images/App02.png)

## 導入

1. [Solutions/Hirano_1_1_0_0.zip](Solutions/Hirano_1_1_0_0.zip) を Power Apps の [ソリューション] でインポートします。
2. アプリ `Hirano` を開きます。

データソースとコネクタは使いません。一覧のデータは、`Screen1` の `OnVisible` に書いた見本です。

## 使い方

| ボタン | コピーする内容 |
| :--- | :--- |
| [コピー] | 左の欄に入力した文字列 |
| [行をコピー] | 一覧の 1 行。列をタブで区切る |
| [見出し付きの表をコピー] | 見出しと一覧のすべての行。列をタブ、行を改行で区切る |

行と表は、Excel などの表計算ソフトに貼り付けられる形式です。タブ、改行、引用符を含む値は、列や行がずれないように引用符で囲みます。

## コピーの式

```powerapps-dot
With(
    {t: TextInput1.Text},
    IfError(
        Copy(t),
        Notify("コピーできませんでした。" & FirstError.Message, NotificationType.Error),
        Notify("コピーしました。", NotificationType.Success)
    )
)
```

成功の通知は `IfError` の 3 番目の引数に書きます。コピーできた場合だけ表示されます。

## コピーできない場合

コピーできなかった場合は、その内容が画面の右下に表示されます。選択して Ctrl + C を押すと、手動でコピーできます。

| 状況 | 対処 |
| :--- | :--- |
| SharePoint、Power BI、Teams に埋め込んだアプリ | `Copy` 関数に対応していない。アプリをブラウザーで直接開く |
| 自分の Web ページの `iframe` に埋め込んだアプリ | `iframe` に `allow="clipboard-write"` を付ける |
| ブラウザーがクリップボードへのアクセスを確認した | 許可する |

`Copy` 関数を使用できるかどうかは、アプリを表示する環境によって決まります。詳細については、[Copy 関数](https://learn.microsoft.com/ja-jp/power-platform/power-fx/reference/function-copy)を参照してください。Power Apps のモバイルアプリでの動作は確認していません。

## ファイル

| パス | 内容 |
| :--- | :--- |
| `Solutions/Hirano_1_1_0_0.zip` | ソリューション |
| `Solutions/src` | ソリューションを展開したソース |
| `Apps/Hirano_20230428223751.zip` | 以前のバージョン。アプリだけのパッケージ |
| `Images/App02.png` | 1.1.0.0 の画面 |
| `Images/App01.png` | 以前のバージョンの画面 |

---

Copyright (c) 2023 YA-androidapp(https://github.com/YA-androidapp) All rights reserved.
