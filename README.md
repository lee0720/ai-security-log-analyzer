# 🛡️ AI Security Log Analyzer

**機械学習を活用したセキュリティログ分析・異常検知ツール**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)

## 🌐 Live Demo

**[AI Security Log Analyzerを体験する](https://ai-security-log-analyzer-lee0720.streamlit.app/)**

サンプルログをダウンロードすることで、実際のログデータを準備することなく、分析機能を体験できます。

## 📖 プロジェクト概要

AI Security Log Analyzerは、サーバーログを解析・可視化し、不審なアクセスの調査を支援するWebアプリケーションです。

Pythonによるデータ処理と、機械学習アルゴリズムであるIsolation Forestを組み合わせ、通常とは異なるアクセス傾向を持つIPアドレスを抽出します。

セキュリティ運用やSOC（Security Operation Center）におけるログ分析を題材とした個人開発プロジェクトです。

## 🎯 開発背景・目的

サイバーセキュリティの現場では、膨大なログの中から不正アクセスの兆候を発見することが重要です。

しかし、手作業によるログ分析には、以下の課題があります。

- 大量のログを確認するための時間的コスト
- 人的要因による異常の見落とし
- アクセス傾向の把握の難しさ
- 固定された閾値による検知の限界

これらの課題に対し、ログ分析の自動化・可視化・機械学習による異常検知を組み合わせたツールを開発しました。

## ✨ 主な機能

| 機能 | 内容 |
|---|---|
| ログアップロード | CSV形式のログファイルを読み込み |
| IPアドレス分析 | IPアドレスごとのアクセス回数を集計 |
| アクセスランキング | アクセス頻度を棒グラフで可視化 |
| ステータスコード分析 | HTTPステータスコードの分布を円グラフで表示 |
| エラーログ抽出 | エラーや認証失敗などに関連する文字列を抽出 |
| AI異常検知 | Isolation Forestによる外れ値検知 |
| アラート表示 | 異常と判定されたIPアドレスを表示 |
| サンプルログ | 動作確認用ログのダウンロード |

## 🧠 異常検知の仕組み

本アプリケーションでは、教師なし機械学習アルゴリズムのIsolation Forestを採用しています。

1. ログデータからIPv4アドレスを抽出
2. IPアドレスごとのアクセス回数を集計
3. アクセス回数を特徴量としてモデルに入力
4. Isolation Forestによる外れ値判定
5. 異常と判定されたIPアドレスを一覧表示

Isolation Forestは、データの分割を繰り返すことで、他のデータから孤立しやすい外れ値を検出するアルゴリズムです。

現在の実装では、contaminationを0.05に設定し、異常候補の抽出を行っています。

## 🏗️ システム構成

```mermaid
flowchart TD
    A[CSVログファイル] --> B[Streamlit Web UI]
    B --> C[Pandasによる前処理]
    C --> D[IPアドレス分析]
    C --> E[ステータスコード分析]
    C --> F[エラーログ抽出]
    D --> G[Isolation Forest]
    D --> H[分析ダッシュボード]
    E --> H
    F --> H
    G --> H
```

## 🛠️ 使用技術

| 技術 | 使用目的 |
|---|---|
| Python | アプリケーション開発 |
| Streamlit | Web UIの構築 |
| Pandas | ログの加工・集計 |
| Scikit-learn | 機械学習による異常検知 |
| Plotly | インタラクティブなグラフ表示 |
| 正規表現 | IPアドレス・ステータスコードの抽出 |
| Git / GitHub | ソースコード管理 |
| Streamlit Community Cloud | Webアプリケーションの公開 |

## 📂 ディレクトリ構成

```text
ai-security-log-analyzer/
├── app.py
├── analysis.py
├── anomaly_detection.py
├── requirements.txt
├── sample_log.csv
├── sample_log/
└── README.md
```

- app.py：Web UI・分析結果の表示
- analysis.py：ログの読み込み・集計・抽出
- anomaly_detection.py：機械学習による異常検知
- requirements.txt：依存ライブラリの管理
- sample_log.csv：動作確認用ログデータ

## 💡 開発時に工夫したポイント

### 1. 機械学習による異常検知

固定されたアクセス回数だけで判定するのではなく、データ全体の分布をもとに異常候補を抽出する方式を採用しました。

### 2. セキュリティを意識した分析

アクセス頻度に加えて、HTTPステータスコードやエラー関連の文字列を確認できるようにし、複数の観点からログを調査できる構成にしました。

### 3. 分かりやすいUI

グラフによる可視化やアラート表示を実装し、分析結果を直感的に把握できるようにしました。

### 4. 保守性を考慮したプログラム構成

UI、ログ分析、異常検知の処理を別ファイルに分離し、機能追加や修正を行いやすい構成にしました。

## 🚀 ローカルでの起動方法

### 1. リポジトリの取得

```bash
git clone https://github.com/lee0720/ai-security-log-analyzer.git
cd ai-security-log-analyzer
```

### 2. ライブラリのインストール

```bash
python -m pip install -r requirements.txt
```

### 3. アプリケーションの起動

```bash
python -m streamlit run app.py
```

ブラウザから以下のURLにアクセスしてください。

http://localhost:8501

## 🔍 想定ユースケース

- セキュリティログ分析の学習
- SOC業務の基礎理解
- 不審なアクセスの一次調査
- Pythonを用いたログ分析の実践
- 機械学習のセキュリティ分野への応用

## ⚠️ 注意事項

本ツールは学習・検証を目的としたアプリケーションです。

現在の異常検知はIPアドレスごとのアクセス回数を特徴量としており、異常判定が必ずしもサイバー攻撃を意味するわけではありません。

また、すべてのログ形式に対応しているわけではありません。

公開デモには、機密情報や個人情報を含む実際の業務ログをアップロードしないでください。

## 📈 今後のアップデート構想

- [ ] 時系列によるアクセス傾向の分析
- [ ] 複数の特徴量を利用した異常検知
- [ ] 対応ログ形式の拡充
- [ ] 分析結果のレポート出力
- [ ] AWS環境へのデプロイ
- [ ] 自動テスト・入力値検証の強化
- [ ] セキュリティダッシュボードの高度化

## 👨‍💻 Developer

GitHub: [lee0720](https://github.com/lee0720)

Python・ネットワーク・クラウド・サイバーセキュリティを中心に学習し、学んだ技術を活用したアプリケーション開発に取り組んでいます。

---

**Technology × Security × AI**

セキュリティ運用の効率化を目指した個人開発プロジェクト。
