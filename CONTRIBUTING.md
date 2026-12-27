# Contributing

## 変更を提案する方へ

1. [行動規範](Code%20of%20Conduct.txt)を確認し、Issue に目的、担当者、変更区分、完了条件を記載します。既存の Issue があれば参照してください。脆弱性の報告は [SECURITY.md](SECURITY.md) の手順に従ってください。
2. 作業ブランチを作成し、1 件のプルリクエスト（PR）に 1 つの目的をまとめます。対象は `main` です。
3. [PR テンプレート](.github/pull_request_template.md)に変更理由、対象ファイル、影響範囲、検証結果、未確認事項、元に戻す方法を記載します。秘密情報や個人情報は含めないでください。
4. AI を利用した場合は、ツール名、依頼者、参照資料、人による確認が必要な箇所を記録します。AI によるレビューは人の承認に数えません。
5. 下の[変更区分表](#change-classes)に従い、[担当者](.github/CODEOWNERS)のレビューと必要なチェックを完了してから、承認された方法でマージします。

### 第三者ライセンスを追加する場合

[ライセンス方針](legal/LICENSE-POLICY.md)を確認し、[第三者文書一覧](legal/third-party/README.md)に原文へのリンクと対象を追記します。入手元、対象バージョン、著作権表示、原文との照合結果を記録してください。対象バージョンが不明な場合は未確認と明記し、配布前に確認します。

たとえば、[vLLM の Apache 2.0 原文](legal/third-party/LICENSE-vLLM)は第三者文書として保管します。追加時にルートの [LICENSE](LICENSE) を上書きしないでください。ライセンス変更は Critical に該当し、承認と根拠の記録が必要です。

## Contribution workflow

1. Open or reference an issue describing purpose, owner, risk class, and acceptance criteria.
2. Create a short-lived branch; do not work directly on the protected default branch.
3. Keep one logical change per pull request.
4. Update affected policy, license, threat, and evidence records.
5. Run relevant tests and record results without secrets or personal data.
6. Obtain CODEOWNERS review and required status checks.
7. Merge only through the approved GitHub method; retain review and provenance history.

## Change classes

| Class | Examples | Minimum gate |
| --- | --- | --- |
| Routine | Typo, non-normative link | One human review |
| Controlled | Code, workflow, dependency, data schema | Owner review plus checks |
| Critical | Authorization, identity, audit, secrets, licenses, security policy | Executive/security owner approval plus evidence |

AI agents cannot satisfy a human approval requirement.

## Change Proposals and Reviews

1. Document the purpose of the change, the affected files, and the scope of impact.
2. Perform edits on a working branch and create a pull request (PR) targeting the `main` branch.
3. Include the rationale for the change, the verification steps taken, and any remaining open issues in the PR.
4. For changes involving policies, access rights, or the scope of public availability, ensure that approval from the person in charge is documented.

For changes to security or governance policies, you may use the issue form designated for change proposals.

