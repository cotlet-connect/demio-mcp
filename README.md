# Demio API integration and MCP server: connect Demio to ChatGPT, Claude and any AI agent

**Demio API integration and MCP server by Cotlet.dev: yes, Claude, ChatGPT and other AI agents can work in your Demio account.** Demio has no official MCP server and no ChatGPT or Claude app; it has a documented REST API with a key and a secret, limited to 100 calls a day on a trial and 5,000 on paid accounts (checked 27 Nov 2026). Cotlet.dev connects your own signed-in Demio account to any AI agent, so you ask in plain words and the AI helps you follow up with attendees and no-shows, send replays, put registrants in a sheet, report webinar numbers and flag events with low registrations.

## What you can ask

> From my last webinar, list who attended and who registered but did not show, and draft one follow-up email for each group with the replay link. Send nothing yet.

> Export the registrants of the last event, copy its replay link and prepare the replay email for everyone who registered.

> Put everyone who registered for this month's webinars in a sheet with name, email, date registered and whether they attended.

> Give me registrations, show-up rate, average time in the room and replay views for my webinars this month, compared with last month.

> Which polls, handouts and featured actions got the most clicks in my last three webinars? Summarize the poll answers.

## What hosts who run live and automated webinars on Demio: coaches, marketers and course creators ask their AI to do in Demio

From hosts who run live and automated webinars on Demio: coaches, marketers and course creators' posts on Reddit, forums, review sites and the Demio help center (checked 27 Nov 2026).

| Job | Ask your AI | Make it repeat |
|---|---|---|
| Follow up with attendees and no-shows | "From my last webinar, list who attended and who registered but did not show, and draft one follow-up email for each group with the replay link. Send nothing yet." | Weekly |
| Send the replay when automatic follow-up was off | "Export the registrants of the last event, copy its replay link and prepare the replay email for everyone who registered." | When you ask |
| Registrants into a CRM or sheet | "Put everyone who registered for this month's webinars in a sheet with name, email, date registered and whether they attended." | Your own endpoint, called from a sheet or n8n |
| Weekly webinar numbers | "Give me registrations, show-up rate, average time in the room and replay views for my webinars this month, compared with last month." | Monthly |
| Poll and offer results | "Which polls, handouts and featured actions got the most clicks in my last three webinars? Summarize the poll answers." | When you ask |
| Register people from a list | "Register the people from this sheet for my next webinar and show me the list of who is already registered before you add anyone." | Your own endpoint, called from a sheet or n8n |
| Track sales that came from webinars | "Match this month's webinar registrants and attendees with the buyers in my sheet and tell me how many bought after attending." | Your own endpoint, called from a sheet or n8n |
| Low registrations before the event | "For each upcoming webinar, show how many people registered and how many days are left, and flag the ones under my usual number." | Daily |

Your AI asks you before it sends, books, replies or changes anything. Payments stay in your hands.

## Demio API

Demio documents a REST API with an API key and secret; trial accounts get 100 calls a day and paying customers 5,000, with 180 requests a minute (checked 27 Nov 2026). With Cotlet.dev you build your own Demio API: show your AI agent a job once in your signed-in Demio account, save it as an endpoint and call it from n8n, Make, Zapier or your own code. How it works: https://cotlet.dev/integrations/api/demio

Endpoints you can build in a few minutes (none of them exists until you build it):

- `demio-attendance`: Attended and no-show registrants of an event
- `demio-registrants`: Registrants of this month's webinars with attendance
- `demio-upcoming-registrations`: Upcoming webinars with registration counts
- `replay-emails`: Send a follow-up email with the replay link after your OK

Call one with your Cotlet API key: `POST https://cotlet.dev/api/v1/custom/demio-attendance`. One call runs up to 90 seconds, writes wait for your OK, payments are blocked.

## Connect in 2 minutes

Get your API key at https://cotlet.dev/app and export it as `COTLET_API_KEY`.

### Claude Code

```bash
claude mcp add --transport http cotlet https://cotlet.dev/mcp/v1 --header "Authorization: Bearer $COTLET_API_KEY"
```

### ChatGPT

Settings → Apps → add connector URL `https://cotlet.dev/mcp/v1`, then sign in with Cotlet.dev. No API key needed.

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

This repo is a real MCP server. It speaks MCP over stdio, lists its Demio tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"demio":{"command":"uvx","args":["demio-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t demio-mcp .
docker run -i --rm -e COTLET_API_KEY demio-mcp
```

Tools: `demio_guide`, `demio_status`, `demio_open`, `demio_read`, `demio_click`, `demio_type`, `demio_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install demio-mcp        # or run it once: uvx demio-mcp connect
demio-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 demio_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 demio_agent.py status    # is Demio ready in your Cotlet.dev account
python3 demio_agent.py guide     # Demio screens and sign-in link
python3 demio_agent.py read      # open Demio, read the page, close the browser
python3 demio_agent.py tools     # list Cotlet.dev tools
python3 demio_agent.py serve     # start the stdio MCP server (same as no argument)
```

## What you can ask your AI to do in Demio

These are real jobs Demio users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in Demio account.

### Follow-ups and replays

#### Can ChatGPT or Claude follow up with my Demio webinar attendees and no-shows?

Yes. With Cotlet, ChatGPT or Claude reads the Activity section of your last event in your signed-in Demio account, lists who attended and who missed it, and drafts one follow-up for each group with the replay link. Nothing is sent until you say yes.

Ask your agent: "From my last Demio webinar, list who attended and who registered but did not show, and draft one follow-up email for each group with the replay link. Send nothing yet."

As an API endpoint: Yes. Do the check once with your agent in Cotlet and save it as an endpoint that returns attended and missed registrants, then call it after each webinar from n8n, Make or Zapier.

#### How can ChatGPT or Claude send the replay in Demio when automatic follow-up was off?

Yes. With Cotlet, your agent opens the last event in your signed-in Demio account, reads the registrants and the replay link on the Recordings screen, and prepares the replay email for everyone who registered. Nothing is sent until you say yes.

Ask your agent: "Export the registrants of my last Demio event, copy its replay link and prepare the replay email for everyone who registered. Send nothing yet."

### Registrants and sales

#### How can I get everyone who registered for my Demio webinars into a CRM or a sheet?

Yes. Demio exports registrants and attendees event by event from each Activity section. With Cotlet, your agent reads this month's events and fills one Google Sheet with name, email, date registered and whether they attended. Nothing changes in Demio.

Ask your agent: "Put everyone who registered for this month's Demio webinars in a sheet with name, email, date registered and whether they attended."

As an API endpoint: Yes. Do the read once with your agent in Cotlet and save it as an endpoint that returns this month's registrants with attendance, then call it weekly from n8n, Make or Zapier to fill your sheet or CRM.

#### How can ChatGPT or Claude register people from a list for my next Demio webinar?

Yes. With Cotlet, your agent opens the Registrants tab of your next event in Demio, shows you who is already registered, then adds the people from your sheet one by one. Nothing is added until you say yes.

Ask your agent: "Register the people from this sheet for my next Demio webinar and show me the list of who is already registered before you add anyone."

As an API endpoint: Yes. Save the registration step as an endpoint in Cotlet that takes a name and an email, then call it from n8n, Make or Zapier for each new row in your sheet.

#### How can ChatGPT or Claude track which sales came from my Demio webinars?

Yes. Demio shows who registered and who attended, but it does not know who bought. With Cotlet, your agent matches this month's registrants and attendees with the buyers in your sheet or payment tool, signed in in the same browser, and counts who bought after attending. An automation can redo it every month.

Ask your agent: "Match this month's Demio webinar registrants and attendees with the buyers in my sheet and tell me how many bought after attending."

As an API endpoint: Yes. Save the registrant and attendance read as an endpoint in Cotlet, then call it from n8n, Make or Zapier and match the emails against your buyers list.

### Numbers and results

#### How can ChatGPT or Claude give me my Demio webinar numbers every week or month?

Yes. With Cotlet, your agent reads the Insights and Activity screens of each event in your signed-in Demio account and gives you registrations, show-up rate, time in the room and replay views, this month next to last month. Nothing changes in Demio.

Ask your agent: "Give me registrations, show-up rate, average time in the room and replay views for my Demio webinars this month, compared with last month."

As an API endpoint: Yes. Save the numbers as an endpoint in Cotlet and call it on the first of each month from n8n, Make or Zapier to send the table to your inbox or sheet.

#### How can ChatGPT or Claude summarize the poll and offer results from my Demio webinars?

Yes. Demio's Zapier app cannot send CTA or resource click data, but the Insights screen of each event shows it. With Cotlet, your agent reads your last three events, ranks the polls, handouts and featured actions by clicks and summarizes the poll answers.

Ask your agent: "Which polls, handouts and featured actions got the most clicks in my last three Demio webinars? Summarize the poll answers."

As an API endpoint: Yes. Save the Insights read as an endpoint in Cotlet and call it after each webinar from n8n, Make or a script to get the ranked list.

#### How can ChatGPT or Claude warn me about low registrations before a Demio event?

Yes. With Cotlet, your agent reads the events list and the Registrants tab in your signed-in Demio account, shows each upcoming webinar with its registrations and days left, and flags the ones under your usual number. Nothing changes in Demio.

Ask your agent: "For each upcoming Demio webinar, show how many people registered and how many days are left, and flag the ones under my usual number."

As an API endpoint: Yes. Save the upcoming webinar counts as an endpoint in Cotlet and call it every morning from n8n, Make or Zapier to post flagged events to Slack or email.

## Questions from Demio users

**Does Demio have an API?**

Demio documents a REST API with an API key and secret; trial accounts get 100 calls a day and paying customers 5,000, with 180 requests a minute (checked 27 Nov 2026). With Cotlet.dev you build your own Demio API on your signed-in account and call it from n8n, Make or your own code: https://cotlet.dev/integrations/api/demio

**How do I connect Demio to ChatGPT?**

Add Cotlet.dev as an app in ChatGPT (Settings → Apps, connector URL `https://cotlet.dev/mcp/v1`), sign in to Demio once in your Cotlet.dev Cloud Browser, and ask ChatGPT in plain words. No code and no Demio API key.

**Is there a way to use Claude with Demio?**

Yes. In Claude Code run the one-line `claude mcp add` command above; in the Claude app add `https://cotlet.dev/mcp/v1` as a custom connector. Claude then works in your own Demio account.

**Is there a Demio MCP server?**

Demio has no official MCP server for your account. Cotlet.dev is a hosted MCP server that works in your own Demio account for you, with Claude, ChatGPT, Cursor, Codex, n8n, Make and Zapier.

**Does Demio have an API or MCP server I can use for my webinars?**

Demio has a REST API with a key and a secret, 100 calls a day on a trial and 5,000 on paid accounts. It has no official MCP server (checked 27 Nov 2026). Cotlet.dev works in your Demio account in a browser, with no key.

**Can ChatGPT or Claude follow up with my webinar attendees?**

It can read registrants and attendance, draft the follow-up and prepare the replay email. Sending waits for your approval.

## Find it on

- [Demio on Cotlet.dev](https://cotlet.dev/integrations/mcp/demio?utm_source=github&utm_medium=readme&utm_campaign=demio&utm_content=find)
- [PyPI package demio-mcp](https://pypi.org/project/demio-mcp/)
- [Odel](https://odel.app/modules/cotlet/demio)
- [mcpbeat](https://mcpbeat.com/mcp-servers/cotlet/demio/)

## Also works with

- [Mangomint MCP](https://github.com/cotlet-connect/mangomint-mcp)
- [Wanderlog MCP](https://github.com/cotlet-connect/wanderlog-mcp)
- [SmugMug MCP](https://github.com/cotlet-connect/smugmug-mcp)
- [Garmin Connect MCP](https://github.com/cotlet-connect/garmin-mcp)
- [Housecall Pro MCP](https://github.com/cotlet-connect/housecall-pro-mcp)
- [Medium MCP](https://github.com/cotlet-connect/medium-mcp)
- [Crexi MCP](https://github.com/cotlet-connect/crexi-mcp)
- [DistroKid MCP](https://github.com/cotlet-connect/distrokid-mcp)
- [LinkedIn MCP](https://github.com/cotlet-connect/linkedin-mcp)
- [EstimateOne MCP](https://github.com/cotlet-connect/estimateone-mcp)
- [Google Search Console MCP](https://github.com/cotlet-connect/google-search-console-mcp)
- [Lichess MCP](https://github.com/cotlet-connect/lichess-mcp)
- [Strava MCP](https://github.com/cotlet-connect/strava-mcp)
- [StreamElements MCP](https://github.com/cotlet-connect/streamelements-mcp)
- [Meetup MCP](https://github.com/cotlet-connect/meetup-mcp)
- [AccuRanker MCP](https://github.com/cotlet-connect/accuranker-mcp)
- [GetYourGuide MCP](https://github.com/cotlet-connect/getyourguide-mcp)
- [Idealista MCP](https://github.com/cotlet-connect/idealista-mcp)
- [Riverside MCP](https://github.com/cotlet-connect/riverside-mcp)
- [Udemy MCP](https://github.com/cotlet-connect/udemy-mcp)
- [Faire MCP](https://github.com/cotlet-connect/faire-mcp)
- [Teachable MCP](https://github.com/cotlet-connect/teachable-mcp)
- [Vagaro MCP](https://github.com/cotlet-connect/vagaro-mcp)
- [Buildertrend MCP](https://github.com/cotlet-connect/buildertrend-mcp)
- [Zoopla MCP](https://github.com/cotlet-connect/zoopla-mcp)
- [Dribbble MCP](https://github.com/cotlet-connect/dribbble-mcp)
- [Hostelworld MCP](https://github.com/cotlet-connect/hostelworld-mcp)
- [Mashvisor MCP](https://github.com/cotlet-connect/mashvisor-mcp)
- [Rent Manager MCP](https://github.com/cotlet-connect/rent-manager-mcp)
- [ThriveCart MCP](https://github.com/cotlet-connect/thrivecart-mcp)
- [Fresha MCP](https://github.com/cotlet-connect/fresha-mcp)
- [Booksy MCP](https://github.com/cotlet-connect/booksy-mcp)
- [BookingKoala MCP](https://github.com/cotlet-connect/bookingkoala-mcp)
- [Milanote MCP](https://github.com/cotlet-connect/milanote-mcp)
- [Partiful MCP](https://github.com/cotlet-connect/partiful-mcp)
- [Contractor Foreman MCP](https://github.com/cotlet-connect/contractor-foreman-mcp)
- [Pixieset MCP](https://github.com/cotlet-connect/pixieset-mcp)
- [GlossGenius MCP](https://github.com/cotlet-connect/glossgenius-mcp)
- [ZenMaid MCP](https://github.com/cotlet-connect/zenmaid-mcp)
- [AroFlo MCP](https://github.com/cotlet-connect/aroflo-mcp)
- [Simpro MCP](https://github.com/cotlet-connect/simpro-mcp)
- [Workiz MCP](https://github.com/cotlet-connect/workiz-mcp)
- [Kickserv MCP](https://github.com/cotlet-connect/kickserv-mcp)
- [Service Autopilot MCP](https://github.com/cotlet-connect/service-autopilot-mcp)
- [Mindbody MCP](https://github.com/cotlet-connect/mindbody-mcp)
- [DaySmart MCP](https://github.com/cotlet-connect/daysmart-mcp)
- [Acuity Scheduling MCP](https://github.com/cotlet-connect/acuity-scheduling-mcp)
- [Jane App MCP](https://github.com/cotlet-connect/jane-app-mcp)
- [FieldEdge MCP](https://github.com/cotlet-connect/fieldedge-mcp)
- [Phorest MCP](https://github.com/cotlet-connect/phorest-mcp)
- [DINGG MCP](https://github.com/cotlet-connect/dingg-mcp)
- [Invoice Simple MCP](https://github.com/cotlet-connect/invoice-simple-mcp)
- [PhotoShelter MCP](https://github.com/cotlet-connect/photoshelter-mcp)
- [RazorSync MCP](https://github.com/cotlet-connect/razorsync-mcp)
- [ShootProof MCP](https://github.com/cotlet-connect/shootproof-mcp)
- [Invoice2go MCP](https://github.com/cotlet-connect/invoice2go-mcp)
- [Appointy MCP](https://github.com/cotlet-connect/appointy-mcp)
- [Contractor+ MCP](https://github.com/cotlet-connect/contractor-plus-mcp)
- [Petpooja MCP](https://github.com/cotlet-connect/petpooja-mcp)
- [Teachers Pay Teachers MCP](https://github.com/cotlet-connect/teachers-pay-teachers-mcp)
- [Bloom MCP](https://github.com/cotlet-connect/bloom-mcp)
- [hipages MCP](https://github.com/cotlet-connect/hipages-mcp)
- [ServiceSeeking MCP](https://github.com/cotlet-connect/serviceseeking-mcp)
- [MyJobQuote MCP](https://github.com/cotlet-connect/myjobquote-mcp)
- [MyBuilder MCP](https://github.com/cotlet-connect/mybuilder-mcp)
- [Yelp for Business MCP](https://github.com/cotlet-connect/yelp-for-business-mcp)
- [Rosie MCP](https://github.com/cotlet-connect/rosie-mcp)
- [Roofr MCP](https://github.com/cotlet-connect/roofr-mcp)
- [FieldPulse MCP](https://github.com/cotlet-connect/fieldpulse-mcp)
- [YourTradebase MCP](https://github.com/cotlet-connect/yourtradebase-mcp)
- [JobNimbus MCP](https://github.com/cotlet-connect/jobnimbus-mcp)
- [Ascora MCP](https://github.com/cotlet-connect/ascora-mcp)
- [eLocal MCP](https://github.com/cotlet-connect/elocal-mcp)
- [Alto MCP](https://github.com/cotlet-connect/alto-mcp)
- [Rightmove Plus MCP](https://github.com/cotlet-connect/rightmove-plus-mcp)
- [TurboTenant MCP](https://github.com/cotlet-connect/turbotenant-mcp)
- [Innago MCP](https://github.com/cotlet-connect/innago-mcp)
- [Property Finder MCP](https://github.com/cotlet-connect/property-finder-mcp)
- [LoopNet MCP](https://github.com/cotlet-connect/loopnet-mcp)
- [Dotloop MCP](https://github.com/cotlet-connect/dotloop-mcp)
- [SkySlope MCP](https://github.com/cotlet-connect/skyslope-mcp)
- [ShowingTime MCP](https://github.com/cotlet-connect/showingtime-mcp)
- [connectMLS MCP](https://github.com/cotlet-connect/connectmls-mcp)
- [WebPT MCP](https://github.com/cotlet-connect/webpt-mcp)
- [Tebra MCP](https://github.com/cotlet-connect/tebra-mcp)
- [ChiroTouch MCP](https://github.com/cotlet-connect/chirotouch-mcp)
- [ChiroFusion MCP](https://github.com/cotlet-connect/chirofusion-mcp)
- [Semble MCP](https://github.com/cotlet-connect/semble-mcp)
- [Nookal MCP](https://github.com/cotlet-connect/nookal-mcp)
- [Cliniko MCP](https://github.com/cotlet-connect/cliniko-mcp)
- [Gentu MCP](https://github.com/cotlet-connect/gentu-mcp)
- [splose MCP](https://github.com/cotlet-connect/splose-mcp)
- [Physitrack MCP](https://github.com/cotlet-connect/physitrack-mcp)
- [ALLDATA MCP](https://github.com/cotlet-connect/alldata-mcp)
- [Mitchell 1 ProDemand MCP](https://github.com/cotlet-connect/mitchell1-mcp)
- [Identifix MCP](https://github.com/cotlet-connect/identifix-mcp)
- [Worldpac speedDIAL MCP](https://github.com/cotlet-connect/worldpac-mcp)
- [RepairLink MCP](https://github.com/cotlet-connect/repairlink-mcp)
- [PartsTech MCP](https://github.com/cotlet-connect/partstech-mcp)
- [Fullbay MCP](https://github.com/cotlet-connect/fullbay-mcp)
- [Shopmonkey MCP](https://github.com/cotlet-connect/shopmonkey-mcp)
- [HotSchedules MCP](https://github.com/cotlet-connect/hotschedules-mcp)
- [Homebase MCP](https://github.com/cotlet-connect/homebase-mcp)
- [Sling MCP](https://github.com/cotlet-connect/sling-mcp)
- [Tanda MCP](https://github.com/cotlet-connect/tanda-mcp)
- [Rotaready MCP](https://github.com/cotlet-connect/rotaready-mcp)
- [Clover MCP](https://github.com/cotlet-connect/clover-mcp)
- [Epos Now MCP](https://github.com/cotlet-connect/eposnow-mcp)
- [SpotOn MCP](https://github.com/cotlet-connect/spoton-mcp)
- [Olo MCP](https://github.com/cotlet-connect/olo-mcp)
- [SevenRooms MCP](https://github.com/cotlet-connect/sevenrooms-mcp)
- [MaidCentral MCP](https://github.com/cotlet-connect/maidcentral-mcp)
- [Launch27 MCP](https://github.com/cotlet-connect/launch27-mcp)
- [WinTeam MCP](https://github.com/cotlet-connect/winteam-mcp)
- [CleanTelligent MCP](https://github.com/cotlet-connect/cleantelligent-mcp)
- [Clean Smarts MCP](https://github.com/cotlet-connect/cleansmarts-mcp)
- [CleanerPlanner MCP](https://github.com/cotlet-connect/cleanerplanner-mcp)
- [Squeegee MCP](https://github.com/cotlet-connect/squeegee-mcp)
- [MoeGo MCP](https://github.com/cotlet-connect/moego-mcp)
- [Gingr MCP](https://github.com/cotlet-connect/gingr-mcp)
- [PawFinity MCP](https://github.com/cotlet-connect/pawfinity-mcp)
- [Groomer.io MCP](https://github.com/cotlet-connect/groomerio-mcp)
- [PetExec MCP](https://github.com/cotlet-connect/petexec-mcp)
- [Revelation Pets MCP](https://github.com/cotlet-connect/revelationpets-mcp)
- [Kennel Connection MCP](https://github.com/cotlet-connect/kennelconnection-mcp)
- [ProPet MCP](https://github.com/cotlet-connect/propet-mcp)
- [PetLinx MCP](https://github.com/cotlet-connect/petlinx-mcp)
- [Taplink MCP](https://github.com/cotlet-connect/taplink-mcp)
- [Ko-fi MCP](https://github.com/cotlet-connect/kofi-mcp)
- [Paperbell MCP](https://github.com/cotlet-connect/paperbell-mcp)
- [CoachAccountable MCP](https://github.com/cotlet-connect/coachaccountable-mcp)
- [Kartra MCP](https://github.com/cotlet-connect/kartra-mcp)
- [WebinarJam MCP](https://github.com/cotlet-connect/webinarjam-mcp)
- [Crowdcast MCP](https://github.com/cotlet-connect/crowdcast-mcp)
- [Maven MCP](https://github.com/cotlet-connect/maven-mcp)
- [Heartbeat MCP](https://github.com/cotlet-connect/heartbeat-mcp)
- [All apps connected through Cotlet.dev](https://github.com/cotlet-connect)

---

More: https://cotlet.dev/integrations/mcp/demio?utm_source=github&utm_medium=readme&utm_campaign=demio

Start free: https://cotlet.dev/signup?app=demio&utm_source=github&utm_medium=readme&utm_campaign=demio
