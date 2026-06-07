# HUE Mirai Lab — 調合計算補助ツール

**by CROSS hair × scalp**

HUE Miraiカラーライン専用の調合計算補助ツールです。  
比率と％を同時に使えるスマホ対応Webアプリです。

> ⚠️ 本ツールはCROSS hair × scalpが独自に作成した計算補助ツールです。メーカー公式ツールではありません。最終判断は施術者が行ってください。

---

## ファイル構成

```
/
├── index.html        ← メインアプリ（計算機本体）
├── manifest.json     ← PWA設定
├── sw.js             ← Service Worker（オフライン対応）
├── icons/
│   ├── icon-192.png  ← ホーム画面アイコン
│   └── icon-512.png  ← PWAアイコン
└── README.md
```

---

## Vercelで公開する手順

### 1. GitHubにアップロード

1. [github.com](https://github.com) でアカウント作成（まだなければ）
2. 「New repository」でリポジトリ作成（名前例：`hue-mirai-lab`）
3. このフォルダのファイルをすべてアップロード

### 2. Vercelと連携

1. [vercel.com](https://vercel.com) にGitHubアカウントでログイン
2. 「Add New → Project」
3. 作成したGitHubリポジトリを選択
4. 設定はそのまま「Deploy」ボタンを押すだけ

→ 数分で `https://あなたのプロジェクト名.vercel.app` で公開完了！

---

## iPhoneのホーム画面に追加する方法

1. Safariでサイトを開く
2. 下の共有ボタン（□↑）をタップ
3. 「ホーム画面に追加」を選択
4. アプリとして起動できるようになります

---

## 機能

- HUE Miraiベースカラー（NaB / BeB / ShB）対応
- インテンシブピグメント（IV / MB / SG / SY / FR / CP / RV / LB）
- SHIFT（Texture / Scalp）自動計算
- OX（6% / 4.5% / 2.8%）等倍・2倍対応
- 比率と％の混在計算
- 1剤量・総量どちらからでも計算可能
- PWA対応（オフラインでも動作）
