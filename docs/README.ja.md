# BaseOffice

[English](../README.md) · [简体中文](README.zh-CN.md) · **日本語** · [한국어](README.ko.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [العربية](README.ar.md)

[公式サイト](https://office.lttac.cn/en/) · [リリース](https://github.com/hewei2723/BaseOffice/releases) · [課題一覧](https://github.com/hewei2723/BaseOffice/issues)

BaseOfficeは、Android と HarmonyOS 向けの文書閲覧・編集アプリです。Office 文書、PDF、電子書籍、Markdown、ソースコードに対応しています。ファイルの解析と描画は端末上で行うため、オフラインでも閲覧、全文検索、ハイライトが可能です。Word の段落、表計算ファイル、プレーンテキスト、Markdown を編集できます。

旧形式の Office ファイル（DOC、XLS、PPT）を直接読み込み、ページ、ワークシート、スライドの元のレイアウトを表示します。事前の形式変換や Microsoft Office、WPS Office のインストールは不要です。

このリポジトリでは、インストールパッケージとリリースノートの公開、課題の管理を行っています。BaseOffice は無料で広告のないクローズドソースのアプリです。端末内のファイルはログインせずに閲覧できます。

## 画面例

| ホーム | ファイル管理 | Excel |
| :---: | :---: | :---: |
| [![最近開いた文書の一覧](../media/appgallery/en/01-home.png)](../media/appgallery/en/01-home.png) | [![ファイルとフォルダーの整理](../media/appgallery/en/02-files.png)](../media/appgallery/en/02-files.png) | [![登山計画をまとめたワークシート](../media/appgallery/en/03-office.png)](../media/appgallery/en/03-office.png) |

| 電子書籍 | ハイライトとメモ | ソースコード |
| :---: | :---: | :---: |
| [![EPUB 形式の電子書籍の閲覧画面](../media/appgallery/en/04-reading.png)](../media/appgallery/en/04-reading.png) | [![テキスト選択時の注釈メニュー](../media/appgallery/en/05-notes.png)](../media/appgallery/en/05-notes.png) | [![構文の色分けを適用したコード表示](../media/appgallery/en/06-text.png)](../media/appgallery/en/06-text.png) |

## インストール

| プラットフォーム | 最小対応バージョン | 配布先 |
| --- | --- | --- |
| Android | Android 5.0 | [公式サイトの APK](https://office.lttac.cn/en/) |
| Android | Android 7.0 | [Google Play](https://play.google.com/store/apps/details?id=cn.lttac.office) |
| HarmonyOS | HarmonyOS 5.0 | [Huawei AppGallery](https://appgallery.huawei.com/app/detail?id=cn.lttac.office) |

Android 版のパッケージ名は `cn.lttac.office` です。公式サイトで配布する APK のサイズは約 4 MB です。

## 旧形式の Office 文書との互換性

ファイルに保存された文字書式、画像の位置、表の構造などを読み取り、元のレイアウトに沿って表示します。

| 形式 | 表示内容 | 編集と保存 |
| --- | --- | --- |
| Word (`.doc`) | 段落の書式、挿絵、表、改ページを維持してページ単位で表示します。 | 段落の編集後は `.docx` 形式で別名保存します。 |
| Excel (`.xls`) | 行と列の構成、セルの書式、シートの区切りを維持します。 | 編集後は `.xlsx` 形式で別名保存します。 |
| PowerPoint (`.ppt`) | スライドごとにテキストと画像の位置関係を維持します。 | プレビューとスライドショーのみ対応します。 |

Word では上部のツールバーで、元のレイアウトと画面幅に合わせて文章を折り返す閲覧モードを切り替えられます。Excel では、カード表示で 1 行分の見出しと値を縦に並べて確認できます。複数の行を比較するにはグリッド表示に戻します。

## 対応ファイル形式と機能

| 種類 | 拡張子 | 主な機能 |
| --- | --- | --- |
| Word | `.doc`、`.docx` | ページ表示、画面幅に合わせた折り返し、目次、本文検索、段落編集 |
| Excel・区切りテキスト | `.xls`、`.xlsx`、`.xlsm`、`.csv`、`.tsv` | 複数シート、並べ替え、フィルター、セル編集、行と列の操作。XLSM は読み取り専用 |
| PowerPoint | `.ppt`、`.pptx` | サムネイル、拡大縮小、全画面表示、アニメーションの段階再生 |
| PDF | `.pdf` | 目次、全文検索、テキストの選択とコピー、ハイライト |
| 電子書籍 | `.epub`、`.mobi`、`.prc`、`.azw`、`.azw3` | 目次、挿絵、脚注、全文検索、読書位置の記録 |
| ヘルプファイル | `.chm` | 目次、本文と画像の表示、全文検索 |
| テキスト・Markdown | `.txt`、`.md`、`.log` | テキスト編集、TXT の章の自動認識、Markdown の表・数式・ローカル画像の表示 |
| ソースコード・設定ファイル | `.py`、`.js`、`.kt`、`.json`、`.xml`、`.ini`、`.yaml` | 構文の色分け、行番号、テキスト編集 |
| ベクター画像 | `.svg` | オフライン表示、拡大縮小、背景の切り替え |

### 互換性に関する注意事項

- Excel の数式はファイルに保存された計算結果を表示します。再計算は行いません。
- PowerPoint の一部の複雑な画面切り替えは簡略化されます。埋め込み音声と動画の再生には対応していません。
- PDF の検索とコピーにはテキスト層が必要です。画像のみのスキャン文書には、事前に文字認識（OCR）を行ってください。
- パスワードで保護された Word、Excel、PowerPoint、PDF ファイルは、パスワード入力後に読み取り専用で開きます。

## ファイル管理と端末内での処理

システムのファイル選択画面から開くか、ファイル管理、メール、メッセージアプリの「他のアプリで開く」で BaseOffice を選択します。ホーム画面では履歴、フォルダー、種類別に文書を整理し、ファイル名と本文を検索できます。

解析、レイアウト処理、検索は端末内で完結し、処理のために文書をサーバーに送信することはありません。更新の確認や Git のクローン、プル、プッシュにはネットワーク接続が必要です。 [プライバシーポリシー](https://liteoffice.hewei2723.workers.dev/)

## 不具合報告・機能の要望

不具合や機能の要望は [GitHub Issues](https://github.com/hewei2723/BaseOffice/issues) で受け付けています。互換性の問題を報告する際は、端末名、OS とアプリのバージョン、ファイル形式、再現手順、期待した結果、実際の結果を記載してください。レイアウトの問題はページ番号、シート名、セルの位置も明記してください。添付する画像やサンプルからは機密情報を削除してください。
