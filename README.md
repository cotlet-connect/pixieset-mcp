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

## What you can ask your AI to do in Pixieset

These are real jobs Pixieset users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in Pixieset account.

### Favorites and galleries

#### Can ChatGPT or Claude read my clients' favorite lists in Pixieset and give me a filename list ready to paste into Lightroom?

Yes. Pixieset shows favorites under Activities > Favorite Activity and can copy the list for Lightroom Classic. With Cotlet, ChatGPT or Claude reads each gallery's favorites in your signed-in account and returns one filename list, also for Lightroom CC or Capture One.

Ask your agent: "Open the Smith wedding gallery in Pixieset, read Anna's favorites and give me the filenames as one list I can paste into Lightroom search."

As an API endpoint: Yes. Save the favorites read as an endpoint in Cotlet that takes a gallery name and returns filenames, then call it from n8n, Make, Zapier or a script when a gallery closes.

#### Can an AI agent find Pixieset galleries about to expire and email those clients before they vanish?

Yes. Pixieset has Auto Expiry and can send expiry reminder emails on its own. With Cotlet, your agent lists the galleries that expire soon in your Pixieset account, checks which ones have no reminder set and drafts a note for each client. Nothing is sent until you say yes.

Ask your agent: "List my Pixieset galleries that expire in the next 30 days with the client and date, and draft a short reminder for each client."

As an API endpoint: Yes. Save the expiring galleries list as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier.

#### Can an AI agent tell me which Pixieset clients opened or downloaded their gallery and who did not?

Yes. Pixieset records views and downloads per collection under Download Activities. With Cotlet, your agent reads that activity across your galleries and lists the clients who never opened or downloaded, with a draft nudge for each. Nothing is sent until you say yes.

Ask your agent: "Which Pixieset galleries I delivered in the last 60 days were never downloaded? List the client for each and draft a short nudge."

As an API endpoint: Yes. Save the activity check as an endpoint in Cotlet and call it weekly from n8n, Make or Zapier to get a list of galleries nobody downloaded.

#### How do I create and share hundreds of galleries in Pixieset in bulk, for mini sessions or school shoots?

Yes. Pixieset can bulk create collections from folders and bulk share them from a folder. With Cotlet, your agent runs those screens for you in your signed-in account, sets the same options on each gallery and shares them with the clients. Nothing is shared until you say yes. After that it does the whole batch itself.

Ask your agent: "Create one Pixieset gallery per folder in my Spring minis folder, apply the same settings to each and show me the list before sharing."

#### How do I automate uploading finished photos to a password-protected Pixieset gallery and emailing the client the link?

Yes. Pixieset's Lightroom Classic plugin uploads photos from Lightroom. With Cotlet, your agent creates the gallery in your Pixieset account, sets the password, uploads the files from a folder you give it and emails the client the link. Nothing is sent until you say yes to the rule once. After that it runs on its own.

Ask your agent: "Create a Pixieset gallery for the Lee family, set a password, upload the photos from this folder and draft the email with the link."

#### How do I let a client download the included Pixieset photos for free and pay for the extras?

Yes. Pixieset's Download settings per collection control who can download, with PINs and limits. With Cotlet, an automation applies those settings to each new gallery in the cloud, so each client gets the included photos and the rest stay behind your store. Nothing is changed until you say yes to the rule once. After that it runs on its own.

Ask your agent: "Check the download settings on my last 20 Pixieset galleries and list the ones that allow downloads without a limit or a PIN."

#### How do I delete or archive old Pixieset galleries in bulk when I run out of storage?

Yes. With Cotlet, your agent lists your Pixieset galleries by age and size, shows which ones are old and already delivered, and removes or archives the ones you pick. Nothing is deleted until you say yes to the list.

Ask your agent: "List my Pixieset galleries older than two years with the client and photo count so I can pick which to delete."

#### Does Pixieset's own AI culling work, and can an outside AI do culling or face search for a delivered gallery?

Not on its own. Pixieset has a Photo Editor with AI culling and editing inside the product. With Cotlet, ChatGPT or Claude can work in that editor in your signed-in account and report what it shows, but judging photos stays with Pixieset's tool and you.

Ask your agent: "Open my Pixieset Photo Editor, tell me which tools it offers for culling and list the galleries I could try them on."

### Invoices and accounting

#### Can an AI agent list my unpaid and partly paid Pixieset invoices and chase the clients?

Yes. With Cotlet, ChatGPT or Claude reads Studio Manager > Documents > Invoices in your signed-in account, lists the unpaid and partly paid ones with the balance left and drafts a reminder for each client. Nothing is sent until you say yes.

Ask your agent: "List my unpaid and partly paid Pixieset invoices with the amount left and due date, and draft a polite reminder for each client."

As an API endpoint: Yes. Save the unpaid invoice list as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier to get it by email or Slack.

#### How do I connect Pixieset to QuickBooks or Xero so paid invoices and Pixieset Payments payouts land in my books without retyping?

Yes. No official Pixieset QuickBooks integration was found. With Cotlet, your agent reads paid invoices and payments in Pixieset and enters them in QuickBooks or Xero, both signed in in your Cloud Browser. Nothing is entered until you say yes.

Ask your agent: "Take this month's paid Pixieset invoices and enter each one in QuickBooks Online as a payment. Show me the list before you enter anything."

As an API endpoint: Yes. Save the paid invoices read as an endpoint in Cotlet and call it at month end from n8n, Make or Zapier to feed your accounting.

#### How do I export contacts and payments from Pixieset to a CSV for my accountant?

Yes. Pixieset exports contacts to CSV and has an export under Payments > Transactions for invoice payments. With Cotlet, your agent runs both exports for the period you name and gives you one tidy file or a Google Sheet.

Ask your agent: "Export my Pixieset invoice payments for last quarter and my contact list, and give me one CSV for my accountant."

As an API endpoint: Yes. Save the payments read as an endpoint in Cotlet and call it monthly from n8n, Make or Zapier to add the rows to Google Sheets.

#### How do I set print store markup, labs and the sales-tax report once and stop checking each Pixieset order by hand?

Yes. Pixieset's Store has automatic fulfillment, sales tax and a tax report on its own. With Cotlet, your agent sets the markup, lab and tax options, then checks new orders every day and flags the ones that look off. Nothing is changed until you say yes to the rule once. After that it runs on its own.

Ask your agent: "Open my Pixieset Store, read the markup and lab settings and last month's tax report, and list any order that looks wrong."

### Inquiries and emails

#### How do I send new Pixieset Studio Manager inquiries into Gmail, Google Sheets or my own tracker automatically?

Yes. Pixieset has no Zapier app and no public API. With Cotlet, your agent reads new inquiries in Studio Manager > Contacts and adds a row to Google Sheets or your tracker, both signed in in your Cloud Browser. Nothing is added until you say yes.

Ask your agent: "Read this week's new Pixieset inquiries and add each one to my Google Sheet with name, email, date wanted and message."

As an API endpoint: Yes. Save the new inquiries read as an endpoint in Cotlet and call it every hour from n8n, Make or Zapier to trigger your next steps.

#### Can an AI agent read my Pixieset Studio Manager inquiries and draft replies with my packages and open dates?

Yes. With Cotlet, ChatGPT or Claude reads each new inquiry in your Pixieset account, checks your bookings for open dates and drafts a reply with your packages. Nothing is sent until you say yes.

Ask your agent: "Read this week's new Pixieset inquiries and draft a reply to each with my packages and open dates. Send nothing yet."

As an API endpoint: Yes. Save the inquiry and open dates read as an endpoint in Cotlet and call it each morning from n8n, Make or Zapier.

#### Can an AI agent send my prep, reminder and follow-up emails at the right stage of each Pixieset project?

Yes. Pixieset has custom email templates and quote automations on its own, and no general workflow engine was found. With Cotlet, an automation checks each project's stage every day in the cloud and sends the right email from your templates. Nothing is sent until you say yes to the rule once. After that it runs on its own.

Ask your agent: "Check each active Pixieset project, say which stage it is in and draft the matching prep or follow-up email from my templates."

As an API endpoint: Yes. Save the project stage check as an endpoint in Cotlet and call it daily from n8n, Make or Zapier.

#### How do I connect Pixieset to Mailchimp or Flodesk so inquiry and gallery contacts get marketing emails?

Yes. Pixieset's own integrations do not include Mailchimp or Flodesk. With Cotlet, your agent exports your Pixieset contacts and adds the new ones to Mailchimp or Flodesk, signed in in the same Cloud Browser. Nothing is added until you say yes.

Ask your agent: "Take my Pixieset contacts from the last 30 days and add them to my Flodesk audience. Show me the list before you add anyone."

As an API endpoint: Yes. Save the new contacts read as an endpoint in Cotlet and call it weekly from n8n, Make or Zapier to update your audience.

### Bookings and calendar

#### How do I make my Google or Outlook calendar block Pixieset booking slots, not only the other way round?

Yes. Pixieset's Calendar Sync sends confirmed sessions to Google Calendar, one way. With Cotlet, an automation reads the busy times in your Google or Outlook calendar every hour, signed in in the same Cloud Browser, and closes the matching Pixieset slots. Nothing is closed until you say yes to the rule once. After that it runs on its own.

Ask your agent: "Read next week's busy times in my Google Calendar and list the Pixieset booking slots that clash with them."

As an API endpoint: Yes. Save the clash check as an endpoint in Cotlet and call it every morning from n8n, Make or Zapier.

### Moving your data

#### How do I export all my galleries and photos out of Pixieset when I leave for another platform?

Partly. Pixieset has per-gallery downloads and a contacts export, and no export-all screen was found. With Cotlet, your agent goes through your signed-in account gallery by gallery, downloads each one and saves your contacts and invoices as files. Nothing is deleted.

Ask your agent: "Download every gallery in my Pixieset account one by one into separate folders and save my contacts and invoices as CSV files."

#### How do I import clients and projects from HoneyBook or 17hats into Pixieset Studio Manager, including contracts?

Partly. Pixieset imports contacts from a CSV file in Studio Manager. With Cotlet, your agent reads clients and projects in HoneyBook or 17hats and adds them to Pixieset, so you do not retype them. Signed contracts are not moved as signed documents. Nothing is created until you say yes. After that it adds all of them itself.

Ask your agent: "Read my active clients and projects in HoneyBook and add each one to Pixieset Studio Manager as a contact. Show me the first five first."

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
