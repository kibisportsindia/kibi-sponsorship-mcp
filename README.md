# KIBI Sports Sponsorship Discovery (MCP server)

India's first sports sponsorship MCP for brands. Describe a campaign to your AI assistant and get a ranked shortlist of Indian athletes, leagues, events, venues and sports organisations to sponsor.

- **Endpoint:** `https://mcp.kibisports.com/mcp` (Streamable HTTP)
- **Sign-in:** OAuth 2.1 (authorization code with PKCE, dynamic client registration) or an API key
- **Free to start:** brands sign in with a work email and a six-digit code. No key and no card.
- **Product page and pricing:** https://www.kibisports.com/sponsorship-mcp
- **Official MCP registry name:** `com.kibisports/sponsorship-discovery`

KIBI Sports is a platform for sport that brings athletes, academies, institutions and brands onto one network.

This is a hosted server. There is nothing to install or run: you connect your AI client to the endpoint.

## Connect

### Claude (web and desktop apps)

1. Open **Customize**, then **Connectors** (claude.ai/customize/connectors).
2. Select **+ Add**, then **Add custom connector**.
3. Paste `https://mcp.kibisports.com/mcp` and select **Continue**.
4. Leave the sign-in method on OAuth and select **Add**.
5. Select **Connect** and sign in with your work email and the six-digit code.

On Team and Enterprise plans an Owner adds the connector under Organization settings, Connectors.

### ChatGPT (Business, Enterprise and Edu workspaces, on the web)

1. Open **Plugins**.
2. Select the plus button, then **Add custom MCP server**.
3. Enter a name, for example KIBI Sponsorship, and paste `https://mcp.kibisports.com/mcp` as the connection address.
4. Set up authentication (choose OAuth if asked), tick **I understand and want to continue**, then select **Create as a plugin**.
5. Sign in with your work email and the six-digit code.

### First thing to ask

"Cricket campaign in Mumbai, awareness, budget Rs 1 to 3 lakh. Who should we sponsor?"

### Signing in

When your client opens the KIBI sign-in page, enter your work email, then the six-digit code we email you. That puts you on the free brand plan. Personal addresses such as Gmail are not accepted. If KIBI issued you an access key, paste it on the same page instead.

### Claude Code

```bash
claude mcp add --transport http kibi-sponsorship https://mcp.kibisports.com/mcp
```

### Cursor, VS Code and other clients that read an MCP config file

```json
{
  "mcpServers": {
    "kibi-sponsorship": {
      "url": "https://mcp.kibisports.com/mcp"
    }
  }
}
```

### With an API key

If your client cannot do OAuth, send a key in the header:

```
Authorization: Bearer <your key>
```

Keys are issued to agencies and enterprise customers: write to sponsorship@kibisports.org.

## Tools

| Tool | What it does |
|---|---|
| `kibi_match_brief` | Match a brand brief to properties. Start here. |
| `kibi_search_properties` | Search sponsorable properties by sport, place, level and type |
| `kibi_get_property` | Get a property profile |
| `kibi_compare_properties` | Compare properties side by side |
| `kibi_list_facets` | List coverage by sport, state, city, level and type |
| `kibi_get_brief_options` | Get the vocabulary a sponsorship brief uses |
| `kibi_submit_brief` | Submit a sponsorship brief to KIBI's matchmaker |
| `kibi_get_recommendations` | Get matchmaker recommendations for a brief |
| `kibi_request_introduction` | Request an introduction through KIBI |
| `kibi_request_recommended_introduction` | Request an introduction to an asset the matchmaker recommended |

Prompt: `kibi_sponsorship_shortlist` builds a sponsorship shortlist step by step.

## Example prompts

- "I run a sports nutrition brand. Find football properties in Bengaluru for a budget of Rs 2 lakh."
- "Compare the top three leagues you found by audience and price."
- "Which sports and cities does KIBI cover in Maharashtra?"

## Data and privacy

Free access shows first names only for individual athletes. Full names and introductions go through KIBI's sponsorship desk. The server does not hand out personal contact details.

## Support

sponsorship@kibisports.org · https://www.kibisports.com/sponsorship-mcp

KHELEGA INDIA TO BADHEGA INDIA
