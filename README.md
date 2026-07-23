# Metabase MCP (Titus fork)

Titus's fork of [jerichosequitin/metabase-mcp](https://github.com/jerichosequitin/metabase-mcp), an MCP server that lets Claude query Metabase. We pin to commits we've reviewed rather than tracking upstream, and the extension manifest is preconfigured for our Metabase instance (URL default, API-key auth only, display name "Metabase (Titus)").

## Installing / using it

Don't install from this repo. We distribute a one-click Claude Desktop extension (`.mcpb` file) internally — see the **[Metabase in Claude Desktop](https://app.notion.com/p/3a6cc6e4c89781bd8303c334ffd30432)** page in Notion for the file and setup instructions.

## Rebuilding the bundle

To rebuild the `.mcpb` we distribute — e.g. after pulling in upstream changes:

```bash
npm ci
npm run build                        # typecheck + lint + tests + compile
npm ci --omit=dev --ignore-scripts   # prune node_modules to production deps so they don't bloat the bundle
npx -y @anthropic-ai/mcpb pack . metabase-mcp-titus-$(node -p "require('./manifest.json').version").mcpb
```

Then replace the file attached to the Notion page above and update the version number there.

## Pulling in upstream changes

```bash
git remote add upstream https://github.com/jerichosequitin/metabase-mcp.git   # once
git fetch upstream
git merge upstream/master   # review the diff before merging
```

Review what you're taking — the point of the fork is that we only run code we've looked at. Upstream's docs (tool reference, configuration options, development guide) live in [their README](https://github.com/jerichosequitin/metabase-mcp#readme).

## License

MIT, same as upstream.
