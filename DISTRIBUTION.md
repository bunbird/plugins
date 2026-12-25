# Distribution

One source (`canonical/`), several client packages, built by `scripts/build.mjs`.

| Client | Package | Catalog | Notes |
|---|---|---|---|
| Claude Code | `plugins/claude-code/bunbird` | `.claude-plugin/marketplace.json` | no `version` in manifest or catalog |
| Codex | `plugins/codex/bunbird` | `.agents/plugins/marketplace.json` | `.codex-plugin/plugin.json`, versioned |
| Cursor | `plugins/cursor/bunbird` | `.cursor-plugin/marketplace.json` | rule `.mdc` plus skill |
| Gemini CLI | repo root | `gemini-extension.json` | context file `GEMINI.md`, `httpUrl` transport |
| OpenAI directory (ChatGPT/Codex) | `plugins/openai/bunbird` | none (uploaded as a ZIP) | Agent Plugins format: `plugin.json` + `mcp.json`, see below |
| Antigravity | `plugins/antigravity/bunbird` | none (Marketplace form) | `plugin.json`, `mcp_config.json` with `serverUrl`, skill, logo, versioned |
| Others | repo root | none | `SKILL.md`, `AGENTS.md` |

Shipping a change: edit `canonical/`, run `node scripts/build.mjs` and `node scripts/build.mjs --check`, commit. Claude Code installs pick up the commit on refresh. Bump `version` in `canonical/facts.json` for Codex, Gemini and Antigravity.

The platform publishes connection instructions at `https://app.bunbird.com/llms.txt` and a skill index at `https://app.bunbird.com/.well-known/agent-skills/index.json`. After sign-in, agents use the MCP tool `read_guide` to read the guide for the active builder.

## OpenAI directory package

`plugins/openai/bunbird` is the upload for the OpenAI plugin dashboard (Plugins, "Upload new or existing plugin", "With MCP"; Linear BUN-420). It uses the Agent Plugins format: root `plugin.json` (listing fields under `extensions.com.openai.interface`, plus `review` and `publication`) and `mcp.json` with exactly one remote server (`streamable-http`, OAuth with `dcr`, no `headers`, no secrets). The onboarding skill is `skills/get-started/SKILL.md`. Docs: https://developers.openai.com/plugins/deploy/submission and https://developers.openai.com/plugins/build/plugins.

Make the ZIP (the generator has no dependencies, so it writes the folder and you zip it; the manifest must sit at the ZIP root):

```
node scripts/build.mjs
cd plugins/openai/bunbird && zip -r ../bunbird-openai.zip . -x '.DS_Store'
```

Limits are asserted by the generator: `displayName` and `shortDescription` 30 characters, `longDescription` 4000, `developerName` 80, `defaultPrompt` 3 prompts of 128. Because of the 30-character limit, `product.shortDescription` is "Apps and websites from your AI" for every client.

Review content lives in `canonical/openai-review.json`: exactly 5 positive and 3 negative `test_cases` plus `demo_recording_url`. While `test_cases` is empty the manifest omits it (OpenAI then keeps any saved cases); the generator fails if the counts are not 5 and 3. Reviewer credentials never go in the package (the ZIP rejects `test_credentials` and `reviewer_instructions`): enter them in the dashboard Review details. The reviewer account must work without MFA, email or SMS codes or magic links.

What the dashboard asked for at the first upload (December 2026), and the generator now writes:

- `tools_triggered` in each positive test case is one string, the tool names separated by commas. A list is refused. `canonical/openai-review.json` keeps the list and the generator joins it.
- `mcp.json` spells out `authorizationUrl`, `tokenUrl` and, for `dcr`, `registrationUrl` (in `canonical/facts.json`, `servers.bunbird.oauth`), although the server publishes them. It also carries `resource`, the MCP's URL.
- The dashboard's "Connect" asks Bunbird's sign-in with no `resource` all the same. The platform takes that to be the deployment's MCP (bunbird/platform#1156).
- The review reads the tools as the last finished MCP scan saw them, not the server as it is. After a change to the server, press "Rescan" in the MCP tab and wait for "No findings in the latest MCP scan" before "Submit for review": 1.0.1 went to review on a scan from before the annotations changed, and came back asking for them again.
- The note that explains a tool finding goes in "Additional Submission Context", in the "Submit for review" dialog.

Before submitting: verify the domain by serving the challenge token at `https://mcp.bunbird.com/.well-known/openai-apps-challenge`, register OpenAI's OAuth callback with the platform (DCR is used), and confirm `category` against the dashboard's category list.

## Cursor Marketplace

`plugins/cursor/bunbird` is the package, listed in `.cursor-plugin/marketplace.json`. Submit the repository at https://cursor.com/marketplace/publish. Every plugin and every update is reviewed by hand, plugins must be open source and free to users (Marketplace Publisher Terms 3.1), and the submission stays with the Cursor account that sends it, so send it from a company account. Community MCP servers are also listed separately on https://cursor.directory.

## Antigravity

`plugins/antigravity/bunbird` is the package. It cannot be the repository root: `agy plugin validate --strict`, which the Marketplace requires, warns that the root's `AGENTS.md` and `GEMINI.md` are never loaded. Subfolder installs from a GitHub URL are not documented, so install from a clone: `agy plugin install plugins/antigravity/bunbird`.

Validate before submitting to the Marketplace: `agy plugin validate --strict plugins/antigravity/bunbird`. Submit through https://forms.gle/2EX5RFYPoJe1UgxR9.

## MCP Registry

`server.json` at the root is the entry for the official MCP Registry (https://registry.modelcontextprotocol.io), which other registries and clients copy from. It is generated from `canonical/facts.json` (`registry.name`, `registry.description`, at most 100 characters, `registry.icons`, https URLs served by the landing, and `version`). VS Code's server gallery reads GitHub's MCP Registry, which is curated: inclusion is requested at partnerships@github.com. The name `com.bunbird/bunbird` is proved by the public key served at https://bunbird.com/.well-known/mcp-registry-auth (landing repository); the private key is not in any repository.

A published version cannot change: bump `version` in `canonical/facts.json` and rebuild. Publishing is automatic: when a change to `server.json` lands on `main`, the "MCP Registry: Publish" workflow checks the registry, skips a version that is already listed, and otherwise validates the file and publishes it. The private key is the `MCP_REGISTRY_PRIVATE_KEY` secret of the `mcp-registry` environment, which only `main` can deploy to. The workflow installs `mcp-publisher` at a pinned release and checks its sha256; to move to a newer release, change the version and checksum together in the workflow. It can also be run by hand from the Actions tab.

The manual route stays as the fallback, for when the workflow is unavailable. From this directory:

```
mcp-publisher login http --domain bunbird.com --private-key-file <path to private-key.hex>
mcp-publisher publish
```

`--private-key` also works but puts the key in the process arguments, visible to `ps` while the command runs, so prefer the file.

OAuth needs no field: clients find the sign-in from the server itself.

## Icons

Source art is `canonical/assets/` (`icon-512.png` and `icon.svg`, copied unaltered from `bunbird/media` `favicon/icon-512.png` and `favicon/favicon.svg`). `icon-512-padded.png` is derived from `icon-512.png` for Antigravity, which asks for about 10% transparent padding (the source has 5% at the wings): `magick canonical/assets/icon-512.png -trim +repage -filter Lanczos -resize 410x410 -background none -gravity center -extent 512x512 -strip -define png:color-type=6 canonical/assets/icon-512-padded.png`. Where a client documents a field, the generator copies it into the package and references it:

| Client | Field | File |
|---|---|---|
| Claude Code | `icon` in `.claude-plugin/plugin.json` (read by Anthropic's directory only) | `.claude-plugin/icon.png` |
| Codex | `interface.logo`, `interface.composerIcon` | `assets/icon.png` |
| Cursor | `logo` in `.cursor-plugin/plugin.json`, path relative to the plugin | `assets/icon.svg` |
| OpenAI package | `interface.logo`, `interface.composerIcon` (square, 48px minimum, PNG/JPEG/WebP/SVG, 5 MiB) | `assets/icon.png` |
| Antigravity | `logo` in `plugin.json` (1:1, 128px minimum, about 10% padding) | `assets/icon.png`, from `icon-512-padded.png` |
| Gemini CLI | none: `gemini-extension.json` documents no icon field | |

Docs: https://code.claude.com/docs/en/plugins-reference, https://developers.openai.com/codex/plugins/build, https://cursor.com/docs/plugins/building, https://geminicli.com/docs/extensions/reference/.
