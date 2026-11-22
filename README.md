# Pixieset API integration and MCP server: connect Pixieset to ChatGPT, Claude and any AI agent

Pixieset API integration and MCP server, unofficial, by Cotlet. Your AI works in your own signed-in Pixieset account: client galleries, favorites, Studio Manager inquiries, sessions, invoices and contracts, on the same screens your login opens. No developer and no Pixieset API key needed. Cotlet is independent and is not affiliated with Pixieset.

**Does Pixieset have an API or an MCP server?** Pixieset has no public API, no webhooks and no Zapier app (Zapier says "Pixieset has not yet built an integration", checked 22 Nov 2026). It has no MCP server and no ChatGPT or Claude app; its own AI culls and edits in its Photo Editor and writes alt text for its websites. Studio Manager exports contacts to CSV. Its built-in integrations include the Lightroom Classic plugin, Google Calendar, Stripe and PayPal.

## What photographers ask their AI to do in Pixieset

| Job | Ask your AI | Make it repeat |
|---|---|---|
| Favorites for Lightroom | "List the photos Anna marked as favorites, as file names ready to paste into Lightroom." | When a client finishes picking |
| Gallery and link to the client | "Create a password-protected gallery for the Smith wedding, upload this folder and email Anna the link. Show me the email first." | After each shoot |
| Galleries nobody opened | "Which galleries I delivered last month were never opened or downloaded?" | Monthly |
| Galleries about to expire | "List galleries that expire in the next 14 days and draft an email to each client. Send nothing yet." | Weekly |
| Unpaid invoices | "List unpaid and partly paid invoices and draft a reminder for each." | Weekly |
| Bank transfers | "Anna and Ben paid their balances by bank transfer. Mark those invoices paid." | When money comes in |
| Inquiry replies | "Draft replies to this week's new inquiries with my packages and open dates. Send nothing yet." | When inquiries come in |
| Inquiries in a spreadsheet | "Add new Studio Manager inquiries to my Google Sheet." | Your own endpoint, called from Google Sheets or Zapier |
| Mini sessions in bulk | "Create 40 galleries for Saturday's mini sessions, one per family, named from this list." | Per event |
| Payments for your accountant | "Export this month's invoices and payments to a spreadsheet for my accountant." | Monthly |
| Free up storage | "List galleries older than 2 years with their size so I can archive the ones I pick." | When storage runs out |
| Leaving Pixieset | "Download all my galleries and photos before I move to another platform." | Once |

Your AI asks you before it sends, books or changes anything. Payments stay in your hands: Cotlet refuses payments.

## Your own Pixieset API, built with Cotlet

Pixieset gives you no API and no Zapier app. With Cotlet you build your own: your AI does the job once in your Cloud Browser, you save it as an endpoint, and you call it from Google Sheets, Gmail, Zapier, Make, n8n, your own code.

Examples you can build in a few minutes (none of them exists until you build it):

| Endpoint you build | What it returns or does |
|---|---|
| `client-favorites` | file names of the photos a client marked as favorites |
| `gallery-activity` | views, downloads and favorites for a gallery |
| `new-inquiries` | inquiries since a date, with name, email, date wanted and message |
| `expiring-galleries` | galleries that expire soon, with client and date |
| `unpaid-invoices` | invoice, client, amount and due date for each open invoice |
| `payments-for-month` | invoices and payments in a period, for your accountant |
| `record-payment` | records a payment on the invoice you name, with the method (writes only after you allow it) |

Call it with your Cotlet API key, JSON in and JSON out:

```bash
curl -X POST https://cotlet.dev/api/v1/custom/client-favorites \
  -H "Authorization: Bearer $COTLET_API_KEY" -H "Content-Type: application/json" -d '{}'
```

Limits: one call runs up to 90 seconds, writes wait for your consent, payments are blocked. Start here: https://cotlet.dev/app/custom-api/new?app=pixieset

## Connect in 2 minutes

Sign up at https://cotlet.dev, sign in to Pixieset once in your Cloud Browser, then add Cotlet to your AI.

### Claude

Settings → Connectors → Add custom connector, paste `https://cotlet.dev/mcp/v1` and sign in with Cotlet.dev.

### ChatGPT

Open Plugins in ChatGPT, choose Create as a plugin, paste `https://cotlet.dev/mcp/v1` and sign in with Cotlet.dev. No API key needed.

### Claude Code

```bash
claude mcp add --transport http cotlet https://cotlet.dev/mcp/v1 --header "Authorization: Bearer $COTLET_API_KEY"
```

### Cursor

Copy `.cursor/mcp.json` from this repo into your project:

```json
{
  "mcpServers": {
    "cotlet": {
      "url": "https://cotlet.dev/mcp/v1",
      "headers": {
        "Authorization": "Bearer ${COTLET_API_KEY}"
      }
    }
  }
}
```

## Run it locally (stdio)

This repo is a real MCP server. It speaks MCP over stdio, lists its Pixieset tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"pixieset":{"command":"uvx","args":["pixieset-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t pixieset-mcp .
docker run -i --rm -e COTLET_API_KEY pixieset-mcp
```

Tools: `pixieset_guide`, `pixieset_status`, `pixieset_open`, `pixieset_read`, `pixieset_click`, `pixieset_type`, `pixieset_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install pixieset-mcp        # or run it once: uvx pixieset-mcp connect
pixieset-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 pixieset_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 pixieset_agent.py status    # is Pixieset ready in your Cotlet.dev account
python3 pixieset_agent.py guide     # Pixieset screens and sign-in link
python3 pixieset_agent.py read      # open Pixieset, read the page, close the browser
python3 pixieset_agent.py tools     # list Cotlet.dev tools
python3 pixieset_agent.py serve     # start the stdio MCP server (same as no argument)
```

## Questions from Pixieset photographers
**Does Pixieset have an API or an API key?**

No. Pixieset has no public API, no API key and no webhooks (checked 22 Nov 2026). With Cotlet you build your own endpoints in your signed-in Pixieset account.

**Does Pixieset have a Zapier app?**

No. Zapier says Pixieset has not built an integration. Build your own endpoints with Cotlet, for example `new-inquiries`, and call them from Zapier, Make or n8n.

**Is there an official Pixieset MCP server or ChatGPT app?**

No. Pixieset's own AI culls and edits in its Photo Editor. Cotlet is an unofficial MCP server for the ChatGPT and Claude apps and any MCP client.

**Can AI give me my client's Pixieset favorites as a filename list for Lightroom?**

Yes. It reads the favorites in the gallery and gives you the file names, ready to paste into the search of Lightroom Classic, Lightroom or Capture One.

**Can AI upload photos to a password-protected gallery and email the client the link?**

Yes. It creates the gallery, uploads the folder, sets the password and drafts the email. It sends after your OK.

**Can AI chase unpaid Pixieset invoices?**

It lists unpaid and partly paid invoices and drafts a reminder for each. Nothing goes out until you say yes.

**Can AI email clients before their galleries expire?**

Yes. It lists galleries that expire soon and drafts an email to each client, sent after your OK.

**How do I get new Studio Manager inquiries into Google Sheets or Gmail?**

Build a `new-inquiries` endpoint with Cotlet and call it from Google Sheets, Zapier or Make on a schedule.

**How do I export payments from Pixieset for my accountant?**

Ask your AI for a month's invoices and payments, or build a `payments-for-month` endpoint and call it from Google Sheets each month.

**How do I create galleries in bulk for mini sessions or school shoots?**

Give your AI the list of families and folders, and it creates one gallery per family and uploads the photos.

**How do I export all my galleries when I leave Pixieset?**

Your AI downloads each gallery your login can open into its own folder, so you keep everything when you move.

## Find it on

- [Pixieset MCP server on Cotlet.dev](https://cotlet.dev/integrations/pixieset-api-mcp-server?utm_source=github&utm_medium=readme&utm_campaign=pixieset&utm_content=find)
- [Pixieset API with Cotlet](https://cotlet.dev/integrations/api/pixieset?utm_source=github&utm_medium=readme&utm_campaign=pixieset&utm_content=find)
- [Does Pixieset have an API or MCP server?](https://cotlet.dev/api-mcp-status/pixieset?utm_source=github&utm_medium=readme&utm_campaign=pixieset&utm_content=find)
- [PyPI package pixieset-mcp](https://pypi.org/project/pixieset-mcp/)

## More photography apps on Cotlet

- [PhotoShelter MCP](https://github.com/cotlet-connect/photoshelter-mcp)
- [ShootProof MCP](https://github.com/cotlet-connect/shootproof-mcp)
- [Pic-Time MCP](https://github.com/cotlet-connect/pic-time-mcp)
- [Cloudspot MCP](https://github.com/cotlet-connect/cloudspot-mcp)
- [SmugMug MCP](https://github.com/cotlet-connect/smugmug-mcp)
