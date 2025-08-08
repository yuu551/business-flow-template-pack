# Business Flow Template Pack

このプロジェクトは、AIを活用してプロフェッショナルな業務フロー文書を効率的に作成するためのテンプレートパックです。

## プロジェクト目的

業務プロセスの文書化を標準化し、一貫性のある高品質な業務フロー文書の作成を支援します。

## 重要な指示

### テンプレート使用時の基本原則
- 常に`templates/business-flow-guide.md`の指示に従ってください
- 採番ルール（P-XXX, F-XXX, S-XXX）を厳守してください
- 時系列順序を重視し、プロセスを論理的な順序で配置してください
- 業務詳細書と業務フロー図の整合性を必ず確保してください

### カスタムスラッシュコマンド

このプロジェクトでは以下のスラッシュコマンドが利用可能です：

#### `/flow` - 完全な業務フロー作成
業務情報から業務詳細書、フロー図、品質チェックまで一括作成。テンプレートパック内の全てのファイルを参照し、包括的な業務フロー文書を生成してください。

#### `/flow-quick` - 業務詳細書のみ作成  
`templates/business-detail-template.md`を使用して素早く業務詳細書のみを作成してください。

#### `/flow-diagram` - フロー図のみ生成
既存の業務詳細書から`templates/business-flow-diagram-template.drawio`を使用してDraw.io形式のフロー図を生成してください。

#### `/flow-check` - 品質チェック実行
`templates/checklist-template.md`を使用して業務フロー文書の品質確認を実行してください。

## テンプレートファイル

- `templates/business-flow-guide.md`: 業務フロー作成の包括的なガイド
- `templates/business-detail-template.md`: 業務詳細書の構造化テンプレート
- `templates/business-flow-diagram-template.drawio`: Draw.io図のベーステンプレート
- `templates/checklist-template.md`: 品質確認用チェックリスト

## 採番ルール

必ず以下の採番ルールに従ってください：

- **P-XXX**: プロセスステップ（時系列順）
- **F-XXX**: ファイル・データ（登場順）
- **S-XXX**: システム連携（実行順）

## サンプル利用

`samples/expense-reimbursement-process.md`を使用してテンプレートパックの機能をテストできます。

## 必要な拡張機能

Draw.io Integration拡張機能が必須です。フロー図の表示・編集に使用します。

---

このプロジェクトを使用する際は、必ず上記の指示に従い、一貫性のある高品質な業務フロー文書を作成してください。