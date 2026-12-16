CSA SSCF — AegisAI 評価メモ

CSAのSaaS Security Capability Framework（SSCF）は、SaaS提供者が顧客向けに提供するセキュリティ機能の評価に利用できる。AegisAIをSaaSとして提供する場合の機能計画と、外部SaaSの採用審査に用いる。評価責任者は Takuya Miyazaki（LuCIA Trustworks, LLC. CEO）。

•	参照版は SSCF v1.0.1。添付の SSCFv1.0.1 Spreadsheet.xlsx のシート見出しとCSA公式ページで確認した。
•	添付から SSCF-CAIQv1.0.0 (Security Questionnaire).xlsx、実装ガイド、スライドも復元した。Introduction PDFは不完全で、JSON／OSCALは添付から確認できなかった。
•	以下はLuCIAの評価案。顧客に提供する機能の実環境評価と期限は未確定。

CSA参照ID	AegisAIで確認すること	証跡例	現状
IAM-SaaS-01 / IAM-SaaS-02	顧客管理者がユーザー一覧と割当権限を確認できるか	テスト用顧客環境の権限一覧と確認結果	未評価
IAM-SaaS-06 / IAM-SaaS-07	顧客のサービスIDを管理・失効でき、失効後の利用が拒否されるか	模擬IDの失効記録と拒否の検証結果	未評価
LOG-SaaS-01 / LOG-SaaS-02	顧客が確認できる監査イベントの範囲と記録項目は何か	合成ログとイベント項目の一覧	未評価
LOG-SaaS-03 / LOG-SaaS-04	顧客が監査ログを取得できるか、保持期間を確認できるか	テスト環境の出力結果と保持設定	未評価

添付ガイドには再配布を制限する記載があるため、この文書は公式リンク、参照ID、LuCIA独自の評価項目で構成する。

CSA公式 SSCF配布ページ
