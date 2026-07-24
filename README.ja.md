# Video Link Getter

[English](README.md) | 日本語 | [简体中文](README.zh-CN.md)

Bilibili、Douyin、Kuaishouのページから動画タイトルとリンクを取得し、CSVファイルへ保存する小規模なPythonデスクトップツールです。

## 主な機能

- TkinterによるデスクトップUI
- Bilibili投稿者ページからの取得
- 手動認証を含むDouyin投稿者ページからの取得
- 手動ログイン後のKuaishou Creator Centerからの取得
- pandasによるCSV出力
- Seleniumによるブラウザ操作
- Beautiful SoupによるHTML解析

## 出力ファイル

| プラットフォーム | 出力 |
| --- | --- |
| Bilibili | `bilibili_videos_info.csv` |
| Douyin | `douyin_videos_info.csv` |
| Kuaishou | `kuaishou_videos_info.csv` |

BilibiliとDouyinではタイトルと動画リンクを保存します。Kuaishouでは公開日時も保存します。

## 技術スタック

- Python 3
- Selenium
- pandas
- Beautiful Soup 4
- Tkinter
- Google Chrome

## インストール

1. リポジトリをクローンします。

   ```bash
   git clone https://github.com/1xiaohuozi/Video-link-getter.git
   cd Video-link-getter
   ```

2. Python依存関係をインストールします。

   ```bash
   python -m pip install selenium pandas beautifulsoup4
   ```

3. Google Chromeをインストールし、Seleniumから互換性のあるChrome WebDriverを起動できることを確認します。

## 使い方

```bash
python main.py
```

- **Bilibili：** 投稿者プロフィールURLを入力して取得を開始します。
- **Douyin：** 投稿者プロフィールURLを入力し、Chrome上の認証を完了してからダイアログを確定します。
- **Kuaishou：** ブラウザでKuaishou Creator Centerへログインし、ダイアログを確定して処理を続けます。

CSVファイルは現在の作業ディレクトリに保存されます。

## 注意事項

- 各プラットフォームのページ構造に依存するCSSセレクターを使用しています。
- 特にDouyinのクラス名や画面構成は変わる可能性があります。動作しない場合は開発者ツールで現在の投稿者ページを確認し、`main.py`のセレクターを更新してください。
- 10〜15秒の固定待機時間を使用しているため、読み込みが遅い環境では調整が必要です。
- アクセス権のあるページ・データにのみ使用し、各サービスのルールを守ってください。
- リポジトリ内に独立したライセンスファイルはありません。
