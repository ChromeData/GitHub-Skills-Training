# 7. Secure Repository Supply Chain

**Course:** [skills/secure-repository-supply-chain](https://github.com/skills/secure-repository-supply-chain)
**Status:** In progress

Most of the code in a modern app isn't written by its team. It comes from free outside libraries. This course covers keeping those libraries safe with the dependency graph and Dependabot.

## In plain English

**Think of it like a car recall.** The manufacturer publishes a recall list. The dealer checks your car's model and year against that list, then calls you to come in for the fix. **Dependabot is the dealer:** it checks the versions of the libraries you use against the official list of known security holes, warns you when one matches, and hands you the fix.

### What a library is

A **library** is ready-made code someone else wrote that you plug into your project instead of building it yourself. It's like buying an engine instead of building one. Need your site to talk to other websites? Use **axios** instead of writing that code yourself.

A **dependency** is a library your project **depends on**. Take it away and the project breaks.

### Why it's a "graph"

Libraries use **other** libraries, so your dependencies form a family tree. This is the one from this course:

```
Your site (AttendeeSite)
├── axios                 ← I chose this   (direct)
│   ├── follow-redirects  ← axios chose it (transitive)
│   └── minimist          ← axios chose it (transitive)
└── json5                 ← I chose this   (direct)
    └── minimist          ← json5 chose it too
```

- **Direct dependencies** are the libraries you picked.
- **Transitive (indirect) dependencies** are the libraries your libraries picked. You never chose them, but you're still running them.

Most security holes hide in the transitive ones. The **dependency graph** shows the whole tree so nothing stays hidden.

### Real-world example: Log4Shell (December 2021)

1. Thousands of Java websites used a free logging library called **log4j**, often without knowing, because other libraries pulled it in.
2. Attackers found that typing one specific line into a login box or search bar got it logged by log4j, and the server then **ran the attacker's code**. That's a full takeover.
3. The hole was published as **CVE-2021-44228**.
4. Every GitHub repository with Dependabot turned on got an **alert** ("log4j 2.14.1 has a critical vulnerability") and a **pull request** ("Bump log4j from 2.14.1 to 2.17.1").
5. Teams that merged the PR were patched in minutes. Teams without it spent weeks finding out whether they even used log4j.

## How Dependabot works, start to finish

1. **Read the shopping list.** The dependency graph reads files like `package-lock.json` (JavaScript) or `requirements.txt` (Python) to see which libraries and versions you use.
2. **Check the recall list.** It compares that list against the [GitHub Advisory Database](https://github.com/advisories), a curated list of confirmed vulnerabilities, each with a CVE ID, the affected versions and the fixed version. It doesn't read forums or chats.
3. **Re-check automatically** whenever your dependencies change *or* a new advisory is published.
4. **Match found → alert**, for example: "minimist 1.2.5 has Prototype Pollution, fixed in a later version."
5. **Security update:** Dependabot opens a pull request that bumps the library to the safe version.
6. **A person reviews and merges it.** Dependabot writes the fix, but it doesn't ship it by itself.

### Common misunderstandings

| Myth | Reality |
|------|---------|
| It's an AI bot | It's rule-based: version numbers matched against a database |
| It scans my website or my own code | It checks only third-party libraries. **CodeQL** checks your own code ([course 6](../06-introduction-to-codeql/)). |
| It fixes everything automatically | It opens the fix PR. Someone still reviews and merges it. |
| A popular library must be safe | `follow-redirects` is downloaded about 400 million times a month, and one unpaid volunteer maintains it. Maintenance is currently paused for lack of funding. |

## What I did so far

| Activity | Action |
|----------|--------|
| 1.1 | Checked that **Dependency graph** is on (Settings → Advanced Security) |
| 1.2 | Added `follow-redirects` 1.14.1 to the `dependencies` map in `code/src/AttendeeSite/package-lock.json`, after the `}` that closes `minimist` and before the two `}` that close `dependencies` and the file |
| 2.x | Found the **Dependabot alerts** under **More → Security → Dependabot**. The repo has about 30 open alerts across axios, follow-redirects, minimist and json5. |
| 2.3 | Opening the "Prototype Pollution in minimist" alert and creating a Dependabot security update PR |

*More steps to be added as the course continues.*

## References

- [About the dependency graph](https://docs.github.com/en/code-security/supply-chain-security/understanding-your-software-supply-chain/about-the-dependency-graph)
- [About Dependabot alerts](https://docs.github.com/en/code-security/dependabot/dependabot-alerts/about-dependabot-alerts)
- [About Dependabot security updates](https://docs.github.com/en/code-security/dependabot/dependabot-security-updates/about-dependabot-security-updates)
- [GitHub Advisory Database](https://github.com/advisories)
- [Log4Shell, CVE-2021-44228](https://nvd.nist.gov/vuln/detail/CVE-2021-44228)
