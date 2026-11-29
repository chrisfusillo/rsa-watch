# Contributing

Keep RSA Watch free, portable, passive, and instruction-only. Improvements should help locate RSA dependencies accurately, reduce false positives, or make the report easier to act on.

1. Describe the evidence or behavior being corrected. Use current official technical or vendor sources with URLs and access dates for factual changes.
2. Update the smallest relevant instruction or reference. Preserve the ban on Daybreak, security workflows, other agents, remote probing, secret collection, project execution, and automatic remediation.
3. Add a synthetic fixture and expected outcome in `tests/README.md`. Never submit real keys, credentials, internal endpoints, tenant data, or private reports. Even public keys can disclose identity; use metadata-only cases unless a public-key parser test is necessary.
4. Use the [synthetic test cases](tests/README.md) to check classification, evidence, exclusions, and report consistency. Describe how you checked your change.
5. Check all local links and install only the `rsa-watch/` folder into a disposable project. Confirm all reference files resolve from that copy.

Do not add executable scanners, dependency installers, hooks, remote services, or CI jobs without discussing the scope and privacy implications. Keep release commands manual. Contributions are licensed under the repository's MIT license. Security-sensitive reports should follow [SECURITY.md](SECURITY.md).
