# 5. Introduction to Secret Scanning

**Course:** [skills/introduction-to-secret-scanning](https://github.com/skills/introduction-to-secret-scanning)
**Status:** Complete

GitHub's secret protection finds passwords, keys and tokens committed to a repository. Push protection goes further and blocks them before they land. In this course I turned both on, committed fake credentials, triaged and closed the alerts, and tested the push protection block and bypass.

## In plain English

**Think of it like building security for house keys.** Committing a password to a repo is like taping a spare key to the front door: anyone walking by can use it.
- **Secret scanning** is the guard who walks the building and reports every taped-up key, including ones left there months ago (old commits).
- **Push protection** is the metal detector at the entrance. It stops the key from getting taped up in the first place.
- **Revoking** is changing the locks. Peeling the key off the door isn't enough, because someone may have already copied it.
- **Closing the alert with a note** is the incident report: "Locks changed on Tuesday, owner confirmed."

## Key terms

| Term | Meaning |
|------|---------|
| **Secret** | A plain-text string, or pair of strings, that grants access to a service: AWS keys, API keys, GitHub tokens, database URIs with passwords |
| **Secret protection** (secret scanning) | Scans the whole repository, including all history, for known secret patterns and opens an alert for each one it finds |
| **Push protection** | Checks each push and **blocks** it if it contains a high-confidence secret. Prevents the leak instead of reporting it afterward. |
| **Alert** | A finding in the **Security → Secret scanning** tab, with the secret type, where it was found and remediation steps |
| **Bypass** | Letting a blocked secret through, with a stated reason that's recorded for audit |
| **Validity check** | GitHub asking the provider whether a leaked secret still works (active, inactive or unknown) |

## Cost and availability

- **Public repos:** free on every plan, and push protection is on by default.
- **Private repos:** need [GitHub Secret Protection](https://docs.github.com/en/get-started/learning-about-github/about-github-advanced-security), a paid add-on for organizations. That's why the **Secret Protection** section didn't appear in my settings until I made the repo public.

## What I did

### Step 1: Turn on secret protection and leak a file

1. **Settings → Advanced Security → Secret Protection:** set Secret Protection to `enabled` and Push Protection to `disabled`. Push protection was off on purpose so the leak could get through.
2. Committed a `credentials.yml` containing inactive sample credentials: an AWS access key ID, an AWS secret access key, and a MongoDB connection string with a password.
3. GitHub opened three alerts within moments:

| Alert | Secret type | Outcome |
|-------|-------------|---------|
| #1 | MongoDB Atlas Database URI with credentials | Left open |
| #2 | Amazon AWS Access Key ID | **Closed as Revoked**, with a remediation note |
| #3 | Amazon AWS Secret Access Key | Left open |

### Step 2: Triage and close an alert

1. **Security → Secret scanning** lists every open alert.
2. Filtered by **Provider → Amazon AWS**, which cut the list from 3 alerts to 2.
3. Opened the **AWS Access Key ID** alert. Its page shows the status, when it was found, the exposed value, remediation steps, and **Detected in X locations**: every file and commit where the secret appears, including old history.
4. Closed it with **Close as → Revoked** and this note:

   > The secret owner was contacted. They provided proof that the exposed secret was replaced.

**Rule I took from this:** revoke the secret with the provider *first*, then close the alert. Closing an alert without fixing anything hides the problem and leaves a false audit trail. The note is what an investigator reads later.

### Step 3: Push protection

1. Went back to **Settings → Advanced Security** and set Push Protection to `enabled`.
2. Edited `credentials.yml` to add a GitHub personal access token.
3. The course expects push protection to block the commit with a popup like this:

   > Secret scanning found a **GitHub Personal Access Token** secret on line 7.

   It offers three ways to bypass the block:

   | Option | When to use it | What happens |
   |--------|----------------|--------------|
   | **It's used in tests** | Fake or test values that can't grant access | Allowed. No open alert. |
   | **It's a false positive** | The string only looks like a secret | Allowed. No open alert. |
   | **I'll fix it later** | It's real and you accept the risk | Allowed, but an **open alert** is created and repo admins are notified. You must revoke it. |

4. The correct choice for the course is **It's used in tests** → **Allow secret** → commit again.

**What happened in my run:** I left the `<REMOVE_ME>` placeholder inside the token the first time. That broke the token's pattern, so push protection didn't recognize it and let the commit straight through. Mona's check still passed. The lesson: push protection matches exact token formats, so a slightly altered secret can slip past it. It's a safety net, not a guarantee.

## How it works in practice

- **Scanning covers all history.** Deleting a file in a new commit doesn't remove the secret. It's still in old commits, and anyone who cloned the repo has a copy. Revoke the secret, then [remove it from history](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository) if you need to.
- **Push protection only runs on push.** It can't see commits still on your own machine. If a secret is several commits deep in a branch, the push gets blocked and you have to [rewrite those commits](https://docs.github.com/en/code-security/how-tos/secure-your-secrets/work-with-leak-prevention/working-with-push-protection-from-the-command-line) first.
- **Partner programs.** For some secret types, GitHub tells the provider directly when one leaks in a public repo (AWS, for example), and the provider may revoke it automatically.
- **Paid extras** (GitHub Advanced Security): custom patterns, generic patterns (passwords, RSA and SSH keys), delegated bypass approval, and a Security Overview across many repos.

## IAM and security takeaways

- A leaked credential counts as **compromised from the moment it's pushed**, even if it's deleted a minute later.
- The response order: **revoke → rotate → check logs for misuse → close the alert with a note.**
- Push protection with bypass reasons gives you **prevention plus an audit trail**, which matters for compliance (who bypassed what, and why).
- Better than any scanner: don't store secrets in code. Use **Actions secrets**, a vault (Azure Key Vault, AWS Secrets Manager, HashiCorp Vault) or OIDC federation, so there's no long-lived key to leak.

## References

- [Supported secret patterns](https://docs.github.com/en/code-security/secret-scanning/introduction/supported-secret-scanning-patterns)
- [About secret scanning](https://docs.github.com/en/code-security/secret-scanning/introduction/about-secret-scanning)
- [About push protection](https://docs.github.com/en/code-security/secret-scanning/introduction/about-push-protection)
- [Resolving a blocked push on the command line](https://docs.github.com/en/code-security/how-tos/secure-your-secrets/work-with-leak-prevention/working-with-push-protection-from-the-command-line)
- [Removing sensitive data from a repository](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository)
- [About GitHub Advanced Security](https://docs.github.com/en/get-started/learning-about-github/about-github-advanced-security)
- Related courses: [Introduction to CodeQL](https://github.com/skills/introduction-to-codeql), [Secure Repository Supply Chain](https://github.com/skills/secure-repository-supply-chain)
