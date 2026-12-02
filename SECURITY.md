# Security policy and credential handling

## Keep secrets out of Git

- Store local credentials in a private `.env` file.
- Commit only the placeholder values in `.env.example`.
- Do not paste passwords, API keys, app passwords, database credentials, or Flask secret keys into issues, pull requests, screenshots, or source files.
- Use Razorpay test credentials during development.
- Use a newly generated, high-entropy Flask `SECRET_KEY` for each environment.

## If a credential was committed

Replacing a value in the latest commit does **not** invalidate the old credential and does not remove it from Git history.

1. Revoke or rotate the affected credential with its provider immediately (SMTP/app password, Razorpay key/secret, database password, or any other exposed secret).
2. Generate a new Flask secret key and update the private environment configuration.
3. Check the repository's commit history for earlier copies of the credential.
4. If history cleanup is required, use a reviewed Git-history rewrite (for example, `git filter-repo`) and coordinate the force-push with anyone who has cloned the repository. History rewriting is not a substitute for rotating credentials.

## Reporting

If you discover a security issue, contact the repository owner privately rather than publishing sensitive details in a public issue.
