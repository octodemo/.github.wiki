# Secret Policy
( a sample secret handling policy)

Secrets shall not be introduced unless thoroughly evaluated for proper policies around generation, storage, least privilege,  protection, leak detection, rotation, and revocation.

A [Secret Scanning Custom Pattern](https://docs.github.com/en/enterprise-cloud@latest/code-security/secret-scanning/defining-custom-patterns-for-secret-scanning) shall be established at the organization level for any newly introduced secret types.  See the "[Custom-Patterns](https://github.com/advanced-security/secret-scanning-custom-patterns)" repo for community patterns.  

# Push Protection

Your git push has been blocked.  Review the following guidance

## Remove the secret
Review the guidance to [remove the secret from your local commit](https://docs.github.com/en/enterprise-cloud@latest/code-security/secret-scanning/pushing-a-branch-blocked-by-push-protection#resolving-a-blocked-push-on-the-command-line) and attempt your push again.  This will describe these steps in detail:

* If the secret was introduced in your most recent commit, 
    * use `git commit --amend` to  replacing the previous commit.
* Otherwise, you will need to rewrite your local history.  
    * use an interactive rebase on the commit prior to the secret being introduced `git rebase -i <commit-id>~1`

## Bypass the alert
Review the Secret Policy to ensure you are in compliance and follow the [bypass guidance](https://docs.github.com/en/enterprise-cloud@latest/code-security/secret-scanning/protecting-pushes-with-secret-scanning#allowing-a-blocked-secret-to-be-pushed)



# Remediate a leaked secret

Your secret has reached a git repository and is accompanied by a Secret Scanning alert.

## Assess impact to revoke
The "[Securing Code](https://docs.github.com/en/code-security/supply-chain-security/end-to-end-supply-chain/securing-code#whats-the-risk)" article will help to understand the supply chain risk. Further, review the "[Securing compromised secrets](https://docs.github.com/en/enterprise-cloud@latest/code-security/secret-scanning/managing-alerts-from-secret-scanning#securing-compromised-secrets)" article.

## Rotate the secret

This process will vary by secret type, review documentation for each.
- example: [Refreshing user-to-server GitHub App Access tokens](https://docs.github.com/en/developers/apps/building-github-apps/refreshing-user-to-server-access-tokens)

## Revoke the secret

If you confirm a secret is real and that you intend to fix it later, you should aim to remediate the secret as soon as possible. For example, you might revoke the secret and remove the secret from the repository's commit history. Real secrets that have been exposed must be revoked to avoid unauthorized access. You might consider first rotating the secret before revoking it. 

## Rewrite your git history
For more information, see "[Removing sensitive data from a repository](https://docs.github.com/en/enterprise-cloud@latest/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository)."

You can purge a file from your repository's history using either the git filter-repo tool or the BFG Repo-Cleaner open source tool.  For more information see "[Purging a file from your repository's history](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository#purging-a-file-from-your-repositorys-history)"

You must take a few more steps to fully remove the data from GitHub. See "[Fully removing the data from GitHub](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository#fully-removing-the-data-from-github)".