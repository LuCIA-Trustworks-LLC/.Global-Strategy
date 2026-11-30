# Contributing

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

# 変更提案とレビュー

1. 変更の目的、対象ファイル、影響範囲を記録します。
2. 作業ブランチで編集し、`main` 宛てにPull Requestを作成します。
3. PRには変更理由、確認した内容、残る課題を記載します。
4. 方針、アクセス権、公開範囲に関わる変更は責任者の承認を記録します。

セキュリティやガバナンスの方針変更には、変更提案用Issueフォームを使えます。
脆弱性や秘密情報を含む報告は [SECURITY.md](SECURITY.md) に従ってください。


