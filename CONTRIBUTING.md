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

# Change Proposals and Reviews

1. Document the purpose of the change, the affected files, and the scope of impact.
2. Perform edits on a working branch and create a pull request (PR) targeting the `main` branch.
3. Include the rationale for the change, the verification steps taken, and any remaining open issues in the PR.
4. For changes involving policies, access rights, or the scope of public availability, ensure that approval from the person in charge is documented.

For changes to security or governance policies, you may use the issue form designated for change proposals.


