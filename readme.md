markdown
# 選択的夫婦別姓・同性婚対応申請システム

既存の行政システムに低コストで実装可能なオープンソースフレームワーク

## 🎯 目的

本システムは、選択的夫婦別姓や同性婚の法制化に伴う行政システムの改修コストを最小化するために開発されました。

### 背景

- 消費減税や制度変更が「レジシステム改修の困難さ」を理由に阻まれる現状を改善
- 既存システムへの大規模改修不要で実装可能
- チームみらいなど関係者による改善・展開を想定したOSS化

## ✨ 主な機能

### アクセシビリティ機能（WCAG 2.1 AA準拠）

- **配色モード**: ライト / ダーク / セピア
- **文字サイズ**: 4段階調整（小/中/大/特大）
- **表示方向**: 横書き / 縦書き切替
- **音声読み上げ**: Web Speech API対応
- **音声入力**: ハンズフリー入力対応

### 申請機能

- 夫婦別姓（旧姓使用）申請
- 同性婚（氏の新設・統一）申請
- 申請履歴の保存・表示
- オフライン動作対応

## 🚀 使い方

### 1. ダウンロード

```bash
# GitHubからクローン
git clone https://github.com/YOUR_USERNAME/family-name-system.git

# またはZIPダウンロード
```

### 2. 起動

`index.html` をブラウザで開くだけで動作します。
サーバー不要・インストール不要です。

### 3. 既存システムへの組み込み

```html
<!-- iframeで埋め込み -->
<iframe src="./family-name-system/index.html" width="100%" height="800px"></iframe>
```

## 💻 技術仕様

- **フロントエンド**: React 18 + Tailwind CSS
- **データ保存**: localStorage（ブラウザ内完結）
- **音声機能**: Web Speech API
- **対応ブラウザ**: Chrome, Edge, Safari（最新版推奨）
- **サーバー要件**: なし（静的ファイルのみ）

## 📦 ファイル構成

```
family-name-system/
├── index.html          # メインアプリケーション（単一ファイル）
├── README.md           # このファイル
├── LICENSE             # MITライセンス
└── docs/
    └── USAGE.md        # 詳細な使用方法
```

## 🔧 カスタマイズ

### 選択肢の追加

`index.html` の以下の部分を編集：

```javascript
<option value="新しい選択肢">新しい選択肢の表示名</option>
```

### スタイルの変更

Tailwind CSSクラスを直接編集可能。
例: `bg-blue-600` → `bg-green-600`（ボタン色変更）

## 🤝 コントリビューション

Issue・Pull Requestを歓迎します！

### 開発に参加する

1. このリポジトリをフォーク
2. 機能ブランチを作成 (`git checkout -b feature/amazing-feature`)
3. 変更をコミット (`git commit -m 'Add amazing feature'`)
4. ブランチをプッシュ (`git push origin feature/amazing-feature`)
5. Pull Requestを作成

## 📜 ライセンス

MIT License - 詳細は [LICENSE](LICENSE) を参照

## 🎓 参考資料

- [WCAG 2.1ガイドライン](https://www.w3.org/WAI/WCAG21/quickref/)
- [Web Speech API](https://developer.mozilla.org/ja/docs/Web/API/Web_Speech_API)
- [選択的夫婦別姓制度について](https://www.gender.go.jp/)

## 📞 お問い合わせ

本プロジェクトに関する質問・提案は、GitHubのIssueでお願いします。

---

**重要**: 本システムは実装例であり、実際の運用には各自治体の要件に応じたカスタマイズが必要です。
```

