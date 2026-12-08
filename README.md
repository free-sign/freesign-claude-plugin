# FreeSign for Claude

![FreeSign icon](./.claude-plugin/icon.png)

FreeSign is a free electronic signature for PDFs that never uploads the
document. Claude computes the PDF's hash on your machine and creates a signing
link; you open it, choose the same PDF, confirm your email with a one-time code
and sign in your browser. The signed PDF is a standard PAdES-B-T file with an
advanced electronic signature (eIDAS Article 26, US ESIGN/UETA evidence model),
an EU-qualified timestamp, two OpenTimestamps Bitcoin anchors and a
post-quantum ML-DSA co-signature. Adobe Reader, openssl and the EU DSS
validator can check it. No account and no payment are needed.

This plugin bundles two things:

- **The FreeSign connector.** It points Claude at the hosted MCP server
  `https://free-sign.com/mcp`. The server needs no sign-in.
- **The `freesign-signing` skill.** It teaches Claude to hash the PDF locally,
  create the signing link, hand it to the right person, check receipts,
  timestamps and audit trails, and describe the result accurately.

## Get started

Install the plugin and ask Claude something like:

- "Prepare ~/Documents/nda.pdf for me to sign with FreeSign."
- "Is envelope env_… finalized, and does its audit chain check out?"
- "Download the Bitcoin timestamp proof for this FreeSign envelope and check
  whether it is confirmed."

## Tools

| Tool | What it does |
| --- | --- |
| `create_signing_envelope` | Creates an unsigned draft for a PDF's SHA-256 hash and returns a private signing link (expires after 24 hours if unused) |
| `verify_document_hash` | Checks that a PDF hash matches a known envelope |
| `get_receipt` | Returns an envelope's status, signer receipts, signed final payload and timestamp anchors |
| `get_ots_proof` | Returns an OpenTimestamps proof for independent offline checking |
| `verify_audit_chain` | Recomputes the envelope's hash-linked audit trail and reports whether it is intact |

## What this plugin runs and sends

- The plugin contains no executable code, hooks or scripts. It ships a
  manifest, an MCP server entry, one skill file, an icon and a license.
- It connects to one service, `https://free-sign.com/mcp`. Tool calls carry a
  document's SHA-256 hash, envelope IDs and timestamp-anchor IDs. PDF content
  is never sent: the tools accept hashes, not files.
- The signing itself happens in your browser on free-sign.com, where you enter
  your email, the one-time code, your name and your consent.
- The plugin stores no credentials.

See the [privacy policy](https://free-sign.com/privacy) and the
[terms of use](https://free-sign.com/imprint#terms). For help, use the
[support page](https://free-sign.com/support) or write to
`support@coderai.dev`.

## Install in Claude Code

```sh
claude plugin marketplace add free-sign/freesign-claude-plugin
claude plugin install freesign@freesign
```

Inside a session the same steps are `/plugin marketplace add
free-sign/freesign-claude-plugin` and `/plugin install freesign@freesign`.
Start a new session afterwards.

## License

MIT. See [LICENSE](./LICENSE).
