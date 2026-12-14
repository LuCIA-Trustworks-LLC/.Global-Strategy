# AegisAI Knowledge Architecture

LuCIA Trustworks, LLC. · LuCIA Trustworks AI Labo · AegisAI Project © 2026  
提案 v0.1.0 · 初期スコープは AegisAI の開発・運用

## README 掲載案

AegisAI is an agentic security knowledge platform in development. It is designed to connect threats, vulnerabilities, affected assets, security controls, and response playbooks across NIST, CSA, Zero Trust, and Microsoft security ecosystems. Each recommendation is designed to carry its sources and supporting evidence for human review.

> **Providers propose. The Kernel authorizes. The Runtime executes.**

公開デモでは模擬アラートから対策候補までの根拠を表示する。製品連携、マッピングの妥当性、本番運用は個別に検証する。

## リポジトリの構成案

| パス | 用途 |
| --- | --- |
| `README.md` | プロジェクトの目的、実装状況、模擬デモへの入口 |
| `docs/architecture/` | Knowledge Graph、エージェント、認可と実行境界の設計 |
| `docs/threat-models/` | 防御を目的とした脅威モデル、保護対象、対策と検証条件 |
| `docs/compliance-maps/` | CSF、CSA CCM、SSDFなどと社内統制の対応、出典、適用範囲 |
| `knowledge/frameworks/` | CSA（CCM・CAIQ・STAR）、NIST（CSF 2.0・SP 800-53・SP 800-171・AI RMF）、Zero Trust（Identity・Device・Network・Data）、Microsoft（Defender・Entra・Purview・Sentinelの製品資料） |
| `knowledge/security/` | 脆弱性（CVE/GHSA）、弱点分類（CWE）、深刻度（CVSS）、脅威、攻撃パターンへの参照、検知・予防・復旧の対策 |
| `knowledge/compliance/` | 統制、社内方針、標準、公開可能な証跡の参照情報 |
| `knowledge/operations/` | プレイブック、匿名化した教訓、模擬ログ・模擬インシデント |
| `schemas/` | 知識ノード、関係、出典、証跡参照の契約 |
| `notebooks/` | 合成データを使う検索評価とデモ |

上表はAegisAI製品リポジトリの論理構成。組織ガバナンスを置く .Global-Strategy では、この設計書をレビュー対象とする。SeaAI Frameworks、Security、Compliance、Operations は表示上の名称とし、パスは小文字に統一する。SeaAI Consumer Intelligence は消費者保護を扱う派生サービス案。ダークパターン、アプリ分析、トラッカー、サブスクリプション、日本市場を対象とし、データのアクセスと公開審査を別に管理する。

## 知識の関係と証跡

```mermaid
flowchart TD
    A["Dependabot アラート"] --> B["脆弱性記録"]
    B --> C["影響資産"]
    B --> D["脅威・攻撃パターン参照"]
    C --> E["適用する統制"]
    D --> F["対策候補"]
    E --> F
    F --> G["対応プレイブック"]
    E --> H["検証証跡"]
    G --> H
```

| 関係 | 判定に使う情報 |
| --- | --- |
| アラート → 脆弱性 | GHSA/CVE、パッケージ名、エコシステム、該当バージョン。CVEが未付与でもGHSAで追跡する |
| 脆弱性 → 影響資産 | コンポーネント台帳、実際のバージョン、稼働環境。資産台帳がなければ影響は未確認 |
| 脆弱性 → 脅威・攻撃パターン | 信頼できる出典に基づく防御上の関連。裏付け不足はマッピング候補として表示 |
| 資産・リスク → 統制 | CSF成果、NIST統制、CSA CCM、該当するMicrosoft製品上の対策参照。対応の粒度・版・適用条件を記録する |
| 統制・対策 → 証跡 | コミット、レビュー、テスト、演習などの対象・結果・実施時点。統制の参照だけでは検証済みにならない |

関係レコードには source_id、relation、target_id、reference、reference_version、review_status、reviewed_at、visibility を持たせる。IDで正確に引ける資料を優先し、文章検索で補う。精度は根拠付き回答率と誤った資産関連付け件数で測る。現状評価と目標はCSF 2.0組織プロファイルに記録し、既存のERM・NICEプロファイルと共通のリスクIDでつなぐ。

## GitHub と Microsoft の連携案

| 入力・利用先 | 初期設計 |
| --- | --- |
| Dependabot | 依存関係アラートをGHSA/CVEと資産に結ぶ。初回デモは合成データと承認済みの公開参照で実施 |
| CodeQL | コードスキャン結果をルールIDとCWEで取り込む。関連が確認された場合にGHSA/CVEを追加 |
| Secret Scanning | アラートIDと種類から失効・ローテーション手順を案内する。キーの値は取り込み対象外 |
| GitHub Copilot | GitHub上の設計・スキーマを参照する開発支援。回答とマッピングは人がレビュー |
| Microsoft Security Copilot | 将来、アクセス制御付きの読み取りAPIをカスタムプラグイン経由で参照する。テナント設定、API認証、許可範囲の検証が前提 |

GitHub Copilot は開発リポジトリを、Security Copilot は公開範囲を制御したAPIを参照する構成案。Defender・Entra・Purview・Sentinelは個別に接続要件とデータ利用範囲を定義する。企業向けデモでは根拠付きの調査結果を示し、接続の実績は確認後に記載する。

## エージェントと運用サイクル

1. 質問から対象資産、脆弱性ID、参照フレームワークを特定する。
2. 承認済み知識から関連するリスク、統制、対策と証跡を取得する。証跡がなければ回答で未確認と明示する。
3. 改善案とプレイブック候補を根拠付きで起案し、報告書を生成する。エージェントによる運用変更はKernelの認可を経てRuntimeが実行する。
4. インシデント対応の結果から改善案を起票し、人がレビューして知識を更新する。改訂理由、承認者、バージョンを記録し、次の検索評価に反映する。

IntelligenceとAgentsは検索・分析・起案を担当する。Memoryは作業文脈、Modelsはモデル接続の設定を担う。Policies・Audit・Evidenceは既存のKernel設計と照合し、Reportsは承認された証跡を参照する。生ログ、顧客・資産情報、未公開アラートや証跡原本はアクセス制御された保管先で扱う。GitHub Pagesとブランドサイトは、公開承認済みの資料と合成デモを掲載する候補。既存のKernel・Runtime・Policy・Authorization・Testsの正本調査をコード変更に先行させる。

## 最初に検証するデモ

模擬Dependabotアラート1件から、影響資産候補、対策候補、統制の参照、検証方法を根拠付きで返す。CVEがない場合にGHSAから追跡できること、証跡がない場合に未確認と表示すること、レポート内の全参照を辿れることを受入条件とする。

## 参考

- GitHub Codespaces のソース管理
- GitHub のセキュリティアラート
- Microsoft Security Copilot の API プラグイン
- NIST CSF 2.0
