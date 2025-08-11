# Claude Code SEO Audit Setup

## Prerequisites
- [Claude Code](https://claude.ai/code) installed
- Terminal access

## Setup Instructions

### 1. Clone Repository
```bash
git clone https://github.com/yourusername/claude-code-seo-audit.git
cd claude-code-seo-audit
```

### 2. Get API Keys

#### Firecrawl (Web Crawling)
1. Go to [Firecrawl.dev](https://firecrawl.dev)
2. Sign up for free account
3. Copy API key from dashboard

#### DataForSEO (Keyword Data)
1. Go to [DataForSEO.com](https://dataforseo.com)
2. Create free trial account (no credit card)
3. Get credentials from dashboard:
   - Username: Your email
   - Password: API password (NOT login password)
4. Follow the [official DataForSEO MCP setup guide](https://dataforseo.com/help-center/setting-up-the-official-dataforseo-mcp-server-simple-guide) for detailed instructions

### 3. Configure MCP Servers

Copy the `.mcp.json` file from this repository to your project root and update it with your credentials:
```json
{
  "mcpServers": {
    "dataforseo": {
      "command": "node",
      "args": [
        "/path/to/mcp-dataforseo/build/index.js"
      ],
      "env": {
        "DATAFORSEO_USERNAME": "YOUR_EMAIL",
        "DATAFORSEO_PASSWORD": "YOUR_API_PASSWORD",
        "ENABLED_MODULES": "DATAFORSEO_LABS,KEYWORDS_DATA,SERP"
      }
    },
    "firecrawl-mcp": {
      "command": "npx",
      "args": [
        "-y",
        "firecrawl-mcp"
      ],
      "env": {
        "FIRECRAWL_API_KEY": "YOUR_FIRECRAWL_KEY"
      }
    }
  }
}
```

Replace:
- `/path/to/mcp-dataforseo/build/index.js` → Your local path to DataForSEO MCP server
- `YOUR_EMAIL` → DataForSEO username (your email)
- `YOUR_API_PASSWORD` → DataForSEO API password
- `YOUR_FIRECRAWL_KEY` → Your Firecrawl API key

**Note:** 
- For DataForSEO MCP server, you need to clone and build it locally first. See the [DataForSEO MCP setup guide](https://dataforseo.com/help-center/setting-up-the-official-dataforseo-mcp-server-simple-guide) for instructions.
- The `.mcp.json` file must be in your project root directory where you run Claude Code.

### 4. Restart Claude Code

### 5. Run SEO Audit

In Claude Code, type:
```
READ @instructions/seo-audit-ai-instructions.md then start the audit for [Website URL]
```

## Example
```
READ @instructions/seo-audit-ai-instructions.md then start the audit for example.com
```

The audit will:
- Map all website pages
- Extract SEO metadata
- Check technical issues
- Research keywords with real search volume
- Generate comprehensive report with SEO score

## Troubleshooting

**MCP servers not connecting:**
- Check JSON syntax is valid
- Restart Claude Code
- Verify API keys are correct

**DataForSEO auth failed:**
- Use API password, not login password
- Check credentials at [DataForSEO Dashboard](https://app.dataforseo.com/)
- Follow the [official setup guide](https://dataforseo.com/help-center/setting-up-the-official-dataforseo-mcp-server-simple-guide)

## Support
- [DataForSEO Setup Guide](https://dataforseo.com/help-center/setting-up-the-official-dataforseo-mcp-server-simple-guide)
- [GitHub Issues](https://github.com/yourusername/claude-code-seo-audit/issues)