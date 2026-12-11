# Contributing

Thanks for your interest! This repository is a documentation-and-template showcase of safety patterns for local-first agent platforms.

## Ground rules

1. **No secrets, no PII.** Never commit API keys, tokens, passwords, private keys, real IP addresses or hostnames, e-mail addresses,
   phone numbers, broker/account identifiers, personal file paths, logs, memory dumps or databases.
   Use placeholders: `<YOUR_API_KEY>`, `<USER>`, `<MODEL_DIR>`, …
2. **Paths:** use `$HOME`, `%h` (systemd) or `/home/<user>` — never a real home directory.
3. **Safety first:** examples must stay fail-closed, loopback-bound (`127.0.0.1`) and `paper_only`. Pull requests that weaken a guardrail
   or enable live trading in an example will be declined.
4. **Accuracy:** describe patterns you can explain; mark illustrative schemas as illustrative.

## Workflow

* Open an issue describing the change, then a pull request with a focused diff.
* Keep Markdown tidy (one topic per section, Mermaid for diagrams) and JSON valid (`python3 -m json.tool file.json`).
* Before pushing, scan your diff for secrets (e.g. `git diff --cached | grep -inE 'key|token|secret|passw|@'`).

## License

By contributing you agree that your contributions are licensed under the MIT License.
