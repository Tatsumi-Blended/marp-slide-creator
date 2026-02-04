# Marp Slide Creator Skill

Claude Code用のスキル - Marpを使用してMarkdownからプロフェッショナルなPDFスライド資料を作成します。

## 機能

- Marpスライドの基本テンプレート
- ASCII図表パターン集（10種類）
- 用途別テンプレート（提案資料、研修資料、報告資料）
- PDF生成のベストプラクティス

## インストール

```bash
# Claude Codeのスキルディレクトリにクローン
git clone https://github.com/tatsumitakeru/marp-slide-creator.git ~/.claude/skills/marp-slide-creator
```

## 前提条件

```bash
# Marp CLIが必要
npm install -g @marp-team/marp-cli
```

## 使用方法

Claude Codeで以下のトリガーで呼び出せます：

- `/marp`
- 「スライド作成」
- 「PDF資料」
- 「提案資料作成」
- 「プレゼン資料」

## ファイル構成

```
marp-slide-creator/
├── skill.md              # メインスキルファイル
├── README.md
└── templates/
    ├── proposal.md       # 提案資料テンプレート
    ├── training.md       # 研修資料テンプレート
    └── report.md         # 報告資料テンプレート
```

## ASCII図表パターン

スキルには以下の図表パターンが含まれています：

1. フローチャート（横型・縦型）
2. 階層構造（ツリー図）
3. 比較表
4. タイムライン・ロードマップ
5. アーキテクチャ図（レイヤー構造）
6. プログレスバー・ゲージ
7. マトリクス図
8. 組織図・関係図
9. サイクル・循環図

## PDF生成コマンド

```bash
# 単一ファイル
marp input.md -o output.pdf --allow-local-files

# 複数ファイル
for file in slides/*.md; do
  name=$(basename "$file" .md)
  marp "$file" -o "output/pdf/${name}.pdf" --allow-local-files
done
```

## ライセンス

MIT
