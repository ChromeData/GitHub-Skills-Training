# 7. Secure Repository Supply Chain

**Course:** [skills/secure-repository-supply-chain](https://github.com/skills/secure-repository-supply-chain)
**Status:** Complete · [Proof](PROOF.md)

Most of the code in a modern app isn't written by its team. It comes from free outside libraries. This course covers keeping those libraries safe with the dependency graph and Dependabot.

## In plain English

**Think of it like a car recall.** The manufacturer publishes a recall list. The dealer checks your car's model and year against that list, then calls you to come in for the fix. **Dependabot is the dealer:** it checks the versions of the libraries you use against the official list of known security holes, warns you when one matches, and hands you the fix.

### The whole course in three switches

| Switch | Plain English | What I did |
|--------|---------------|------------|
| **1. Dependabot alerts** | "Tell me when a library I use has a known hole." | Reviewed the alerts, including the critical minimist one |
| **2. Security updates** | "...and open the fix PR for me right away." | Merged the axios fix PR that Dependabot opened on its own |
| **3. Version updates** | "Also check on a schedule for newer versions, holes or not." | Wrote `dependabot.yml`: GitHub Actions monthly, .NET weekly |

**In my own words:**

> **Part 1:** Dependabot watches GitHub's Advisory Database. When any library I use has a known security hole, it alerts me and opens a pull request with the fix. Nothing changes until I review and merge it.
>
> **Part 2:** Separately, on a schedule I set, it opens pull requests to move my libraries to their latest versions, whether or not there's a hole. That keeps me current, so upgrades stay small and I never face a risky jump like axios 0.21 → 1.22. Security holes don't wait for this schedule; Part 1 handles those right away.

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

## What I did

| Step | Action | Result |
|------|--------|--------|
| 1 | Checked that **Dependency graph** is on (Settings → Advanced Security). Added `follow-redirects` 1.14.1 to `code/src/AttendeeSite/package-lock.json`, after the `}` that closes `minimist` and before the two `}` that close `dependencies` and the file. | The new library showed up under **Insights → Dependency graph** |
| 2 | Turned on **Dependabot alerts**. Found them under **More → Security → Dependabot**, opened "Prototype Pollution in minimist" (critical) and clicked **Create Dependabot security update**. | Dependabot opened PR #7 (minimist 1.2.5 → 1.2.8). I merged it, which also fixed the json5 alert. |
| 3 | Turned on **Dependabot security updates** | Dependabot opened PR #10 on its own: axios 0.21.1 → 1.22.0, plus the two Azure libraries that also use axios, since they have to move together. I merged it, fixing 7 more alerts. Dependabot then closed PRs #8 and #9 by itself because they no longer applied. |
| 4 | Turned on **version updates** by committing `.github/dependabot.yml`: GitHub Actions monthly, NuGet (.NET) weekly | Dependabot opened routine version PRs #2–#6 and #11–#14 |

**Totals:** 9 alerts fixed (1 critical, 3 high), 2 security PRs merged, 1 config file committed. Details are in [PROOF.md](PROOF.md).

### Where things live in the UI

- **Alerts:** **More ▾ → Security → Dependabot**. The **Security** menu, not **Settings**: Settings → Secrets → Dependabot is a different page, for credentials Dependabot uses.
- **Turning features on:** **More ▾ → Settings → Advanced Security**
- **Dependency list:** **Insights → Dependency graph**

### Editing JSON by hand

To add an item "after the third-to-last `}` and before the last two", count the closing brackets from the bottom of the file:

| From the bottom | Closes |
|-----------------|--------|
| last `}` | the whole file |
| second to last | the `dependencies` map |
| third to last | the previous library (`minimist`) |

The new library goes **between the third-to-last and second-to-last**, so it sits inside the `dependencies` map. JSON ignores indentation; only the brackets and commas matter.

## References

- [About the dependency graph](https://docs.github.com/en/code-security/supply-chain-security/understanding-your-software-supply-chain/about-the-dependency-graph)
- [About Dependabot alerts](https://docs.github.com/en/code-security/dependabot/dependabot-alerts/about-dependabot-alerts)
- [About Dependabot security updates](https://docs.github.com/en/code-security/dependabot/dependabot-security-updates/about-dependabot-security-updates)
- [GitHub Advisory Database](https://github.com/advisories)
- [Log4Shell, CVE-2021-44228](https://nvd.nist.gov/vuln/detail/CVE-2021-44228)
