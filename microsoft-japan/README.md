# 日本マイクロソフト Agent Skills Suite

## 概要

日本マイクロソフトの公開組織構造を模倣した Agent Skills スイートです。
経営層（社長・CFO・CTO）による戦略的意思決定と、16の事業部門・管理部門の専門知識を統合し、
組織的意思決定シミュレーション、戦略立案、部門横断プロジェクト評価を支援します。

## 組織構造（公開情報ベース）

本スイートは、日本マイクロソフト株式会社の公開されている組織情報に基づいて設計されています。

### 経営層 Agent（意思決定者）

| Agent | 役職 | 役割 |
|-------|------|------|
| `ceo` | 代表取締役社長 | 全社戦略・事業方針・最終意思決定 |
| `cfo` | CFO / 管理本部長 | 財務分析・予算承認・投資判断 |
| `cto` | CTO / 最高技術責任者 | 技術戦略・アーキテクチャ判断・イノベーション |

| `cso` | CSO / 最高セキュリティ責任者 | セキュリティ戦略・ゼロトラスト・インシデント対応 |

### 事業部門 Skills

| Skill | 部門名 |
|-------|--------|
| `cloud-ai-solutions` | クラウド&AIソリューション事業本部 |
| `enterprise-partner` | エンタープライズサービス & パートナー事業本部 |
| `financial-services` | 金融サービス事業本部 |
| `public-sector` | パブリックセクター事業本部 |
| `corporate-solutions` | コーポレートソリューション事業本部 |
| `industrial-manufacturing` | インダストリアル&製造事業本部 |
| `telecom-it-services` | グローバル通信ITサービス事業本部 |
| `mobility-services` | モビリティサービス事業本部 |
| `customer-success` | カスタマーサクセス事業本部 |
| `professional-services` | サービス事業本部 |
| `customer-service-support` | カスタマーサービス&サポート本部 |
| `education` | 文教営業統括本部（教育） |
| `marketing` | マーケティング&コミュニケーションズ / Modern Work GTM本部 |

### ロールベース Skills

| Skill | 職種 |
|-------|------|
| `sales` | アカウントエグゼクティブ / ソリューションスペシャリスト |
| `technical` | テクニカルスペシャリスト / ソリューションアーキテクト / CSA |

### 管理・支援部門 Skills

| Skill | 部門名 |
|-------|--------|
| `legal-policy` | 政策渉外・法務本部 |
| `hr-people` | 人事本部 |
| `sales-enablement` | セールスイネーブルメント&オペレーションズ |
| `strategic-partnership` | ストラテジックパートナーシップ本部 |
| `learning-development` | プロフェッショナルスキル開発本部 |

## 使い方

案件や相談内容に応じて、最適な部門スキルに自動ルーティングされます。
経営レベルの判断が必要な場合は、CEO / CFO / CTO Agent にエスカレーションされます。

### 意思決定フロー

```
部門分析 → 技術評価(CTO) → セキュリティ評価(CSO) → 財務評価(CFO) → 最終承認(CEO)
```

## 情報源

- [日本マイクロソフト 役員一覧](https://news.microsoft.com/ja-jp/leadership/)
- [日本マイクロソフト フロンティア組織構想](https://cloud.watch.impress.co.jp/docs/special/2048033.html)
