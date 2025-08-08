---
description: 業務情報から業務詳細書、フロー図、品質チェックまで一括作成
---

# 業務フロー一括作成

入力ファイル: $ARGUMENTS

必ず以下の手順でテンプレートパックを活用し、包括的な業務フロー文書を作成してください。

## 処理手順

1. `templates/business-flow-guide.md`の指示に厳密に従う
2. 入力ファイルから業務情報を分析し、時系列順序を重視して整理
3. `templates/business-detail-template.md`を使用して業務詳細書を作成
   - P-XXX（プロセス）、F-XXX（ファイル・データ）、S-XXX（システム連携）の採番ルールを厳守
   - 時系列順序でプロセスを配置
4. `templates/business-flow-diagram-template.drawio`を参考にしてDraw.io形式のフロー図を生成
   - 業務詳細書との完全な整合性を確保
   - スイムレーンで部門・担当者を明確に分離
5. `templates/checklist-template.md`を使用して品質チェックを実行

## 出力ファイル

- `{業務名}_業務詳細書.md`
- `{業務名}_業務フロー図.drawio`  
- `{業務名}_品質チェック結果.md`

業務名は入力ファイルから自動推定し、日本語ファイル名で出力してください。