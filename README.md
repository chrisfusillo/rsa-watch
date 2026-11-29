# RSA Watch

**If an AI lab can break RSA-2048, where is my project exposed and what should I do?**

RSA Watch helps developers answer that question by finding RSA-2048 dependencies in their project's code, configuration, infrastructure, and third-party integrations. It produces a local report explaining where the project could be exposed, what could happen, and the practical next steps.

**This is a hypothetical readiness exercise.** RSA Watch does not claim that any AI lab—or anyone else—has broken RSA-2048. It considers what a practical compromise of the relevant RSA-2048 keys could mean for your project: forged login tokens, certificates or software signatures; exposed RSA-wrapped data keys; or decryption of recorded traffic that used static RSA key transport. It distinguishes these from properly implemented forward-secret connections, where breaking RSA authentication alone would not decrypt past sessions.

The report answers five questions:

1. Where does my project depend on RSA-2048?
2. What could happen if those dependencies became breakable?
3. What can I change today?
4. What requires action from a vendor or another team?
5. What have we been unable to verify?

RSA Watch is free, MIT-licensed, and instruction-only. It uses a passive scan of authorized files, with optional authorized research in official vendor documentation. Findings separate confirmed RSA-2048 configuration from other key sizes, potential usage, and unknowns. Configuration is not proof of live deployment, and missing evidence is not proof of safety. Preparedness without panic.

## Agents and compatibility

One skill folder is used across all hosts; there are no host-specific implementations, scripts, hooks, plugins, or executable dependencies in the installed skill.

| Agent | Project installation | Invocation |
| --- | --- | --- |
| [Katara Axon](https://katara.com/#axon) | Included in Axon 0.0.88 and later | Type `$` and select `rsa-watch` |
| [OpenAI Codex](https://developers.openai.com/codex/skills/) | `.agents/skills/rsa-watch/` | `$rsa-watch` in CLI/IDE; use the skill picker where available |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/rsa-watch/` | `/rsa-watch` |
| Other [Agent Skills](https://agentskills.io/specification) hosts | Host's documented skill directory | Host-specific |

In [Katara Axon](https://katara.com/#axon) 0.0.88 and later, RSA Watch is included. Type `$` and select `rsa-watch`; nothing to install. To let Axon use it without being asked, switch it on in Settings → Skills. See the [Axon skills documentation](https://docs.katara.com/customers/axon-skills/) for setup details. Organization policy may prevent loading a skill.

New Katara accounts get $5 in free credits, enough to try RSA Watch in Axon. The credits expire 30 days after sign-up.

## Install

Katara Axon 0.0.88 and later include RSA Watch; skip this section. For older Axon versions, the manual path is `.agents/skills/rsa-watch/`.

Clone [chrisfusillo/rsa-watch](https://github.com/chrisfusillo/rsa-watch), then copy the skill into your project. Review the files before installing; cloning is an installation step, never part of a scan.

With GitHub CLI already installed and authenticated:

```sh
gh repo clone chrisfusillo/rsa-watch
cd rsa-watch
```

Or use the existing local checkout. From its root, set your target project path and choose **one** destination:

```sh
RSA_WATCH_PROJECT="/absolute/path/to/your-project"

# Katara Axon or Codex:
RSA_WATCH_SKILLS="$RSA_WATCH_PROJECT/.agents/skills"

# For Claude Code, use this destination instead:
# RSA_WATCH_SKILLS="$RSA_WATCH_PROJECT/.claude/skills"

mkdir -p "$RSA_WATCH_SKILLS"
if [ -e "$RSA_WATCH_SKILLS/rsa-watch" ] || [ -L "$RSA_WATCH_SKILLS/rsa-watch" ]; then
  echo "rsa-watch already exists; review it before replacing it."
else
  cp -R rsa-watch "$RSA_WATCH_SKILLS/rsa-watch"
fi
```

Copy the whole folder so its reference files travel with it. Open the target project in your agent and select the skill; restart the agent if discovery has not refreshed. To install for all projects, use `"$HOME/.agents/skills"` for Axon/Codex or `"$HOME/.claude/skills"` for Claude Code instead of the project destination. Review existing skills with the same name to avoid host-specific precedence surprises.

Copying the folder is all that is required; there is no registry, package installation, or separate plugin wrapper. Codex users can also use the [skill-installer](https://github.com/openai/skills/blob/main/skills/.system/skill-installer/SKILL.md) with the [rsa-watch skill folder](https://github.com/chrisfusillo/rsa-watch/tree/main/rsa-watch).

## Run a scan

Select `$rsa-watch` (Axon/Codex) or `/rsa-watch` (Claude Code), then send:

> Scan this authorized project for RSA-2048 and other RSA dependencies. Use local files only. Do not invoke Daybreak, security tools, other skills, or other agents. Create a new local RSA-READINESS.md report. Do not execute project code or change project files.

For optional vendor research, add:

> You may browse official public vendor documentation using public product names and generic algorithm questions only. Do not send project contents, private identifiers, or endpoint URLs. Do not contact our services or cloud accounts.

Public documentation research is separate from probing infrastructure. Offline scans are supported; vendor claims then remain unverified. If the default report exists, the skill chooses a new numbered filename. A host that denies report writing gets a chat report instead.

## Example output

> **Synthetic example:** 2 confirmed RSA-2048 configurations, 1 other-size RSA configuration, 1 confirmed RSA with unknown size, 1 potential dependency, and 1 unverified component. Two findings are vendor-controlled/shared; these overlap the counts. Deployment has not been verified.
>
> **First actions:** confirm which backup wrapping key is used, inventory the token issuer's key metadata, and map who can change the certificate chain. RSA-authenticated ephemeral TLS still needs authentication migration planning, but RSA-only key recovery does not by itself decrypt properly protected past sessions.

See the [complete synthetic report](examples/RSA-READINESS.example.md). Real reports answer: where are we exposed, what could happen, what can we do today, who else must act, and what could not be verified?

## Privacy and operating boundaries

RSA Watch is a dependency inventory, not a vulnerability scanner, pentest, remediation tool, or proof of security. It does not invoke Daybreak, Codex Security, specialist security workflows, other agents, or external analysis services. It does not change models or request security-program access. No credentials, private keys, telemetry, exploitation, endpoint probing, project execution, dependency installation, cloud changes, commits, pushes, or report publication are part of its workflow.

The skill tells the host to read only authorized, non-secret files, skip symlinks and secret-bearing artifacts before content searches, and write only a new local report. It treats project and web content as untrusted evidence. No project content may be deliberately uploaded or included in public searches by the skill.

**A Markdown skill cannot enforce these boundaries.** Your agent may send files it reads to its model provider, retain conversations, run host hooks, use managed tools, or collect its own telemetry. Its permissions and routing policies take precedence. This skill cannot disable those features, guarantee local inference, or defeat prompt injection. Use a sanitized checkout, review host settings and tool requests, and limit write access to the report where the host supports it. In a strictly read-only environment, save the chat report yourself. Installation changes a skill directory; that is separate from the assessment's one-report write rule.

## Known limitations and contributing

Findings depend on host reasoning and available evidence. Source and IaC show intent, not proof of deployment. Tenant settings, external trust chains, opaque dependencies, and hardware can remain unknown. Zero findings never establishes zero exposure. Algorithm names do not prove active use or modulus size. RSA-only planning and broader post-quantum planning are different scenarios.

See [CONTRIBUTING.md](CONTRIBUTING.md), [SECURITY.md](SECURITY.md), and the [synthetic test cases](tests/README.md). Use synthetic examples only; do not submit private readiness reports.

## Technical references

The [interpretation guide](rsa-watch/references/interpretation.md#official-references) links to the official IETF RSA, JOSE, TLS, SSH, certificate and JWT documents, plus NIST's ML-KEM, ML-DSA and SLH-DSA standards. Supported installation locations are linked in the compatibility table above.
