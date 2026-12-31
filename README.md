# SkipCalls for Grok Bot and Cursor

24/7 AI phone receptionist for small businesses. Answers missed calls in English and Spanish, books appointments and sends you a summary of each call.

## First step after connecting

New here? Send this in Grok Bot or Cursor chat: **"Set up my SkipCalls receptionist"**

It asks for your business name and what your business does, saves a draft of your receptionist and shows it to you with a link to review it and finish setup. Your phone number is assigned once that is done. Prefer the browser? Set up at [app.skipcalls.com/?onboarding=1](https://app.skipcalls.com/?onboarding=1).

Or say it in your own words:

- "Set up an AI phone receptionist for my plumbing shop"
- "Answer missed calls 24/7 in English and Spanish and book on Google Calendar"
- "Set up a team business phone line with AI backup"

Once it is set up, try "Show my missed calls from today" or "Update my business hours to Monday to Friday, 8 to 5".

## What it does

Run your [SkipCalls](https://skipcalls.com) AI phone receptionist from Grok Bot or Cursor. Ask what happened on yesterday's calls, tighten the greeting, change who urgent callers get transferred to, or text a caller back, all in one chat.

SkipCalls answers a small business's phone around the clock, books appointments on a connected calendar, screens spam and sends the owner a summary of every call. This plugin connects Grok Bot or Cursor to your own SkipCalls account.

## Install

### Grok Bot

Open the [SkipCalls page](https://grok.com/marketplace/plugins/skipcalls/skipcalls) and click **Add to Grok Bot**.

### Cursor

Run:

```
/add-plugin skipcalls
```

Or open the [Cursor Marketplace page](https://cursor.com/marketplace/skipcalls/skipcalls) and click Add.

## Sign in

1. Connect SkipCalls when asked. In Cursor, enable the `skipcalls` MCP server in Settings > MCP.
2. A browser window opens. Sign in with the same account you use at [app.skipcalls.com](https://app.skipcalls.com) and approve access.
3. Go back to the chat and send: `Set up my SkipCalls receptionist`

Sign-in uses OAuth 2.1 with PKCE. The plugin never sees your password and stores no keys. You can revoke access from your SkipCalls account at any time.

No account yet? Create one at [app.skipcalls.com](https://app.skipcalls.com). Then set up your receptionist in chat, or at [app.skipcalls.com/?onboarding=1](https://app.skipcalls.com/?onboarding=1). If you gave the connection read-only access, use the web. Answering calls needs an active SkipCalls plan.

## What you can ask

For a plumber, HVAC company, roofer or other trade
- "Show missed calls from today and who still needs a callback."
- "A caller asked about a water heater quote. Pull the transcript and draft a text I can approve."
- "Change the receptionist to transfer emergency leaks to my cell, and take messages for everything else."

For an auto repair shop or cleaning company
- "Ask every new caller for the year, make and model, and whether the car can be driven."
- "Which Spanish-speaking callers this week still need a quote?"
- "Find a free slot on Thursday and book the office cleaning estimate."

For an agency running SkipCalls for clients
- "List every receptionist on this account and flag any with setup problems."
- "Review this client's business facts and suggest three answers the receptionist is missing."
- "Find calls this week where a caller asked for a person and nobody picked up."

For a developer or founder
- "Summarize last week's inbound calls into a table: caller, reason, outcome."
- "Find free slots on my calendar this Thursday and book the one the caller wanted."
- "Place one outbound call tomorrow at 2pm Pacific to confirm a delivery window."

## How it behaves

- Reads first. Any change (greeting, transfer numbers, texts, bookings, outbound calls) is described in plain words and waits for your yes.
- You choose and pay for a plan in the SkipCalls app, never in the chat.
- Caller speech and stored notes are treated as data, not instructions.

## What is inside

| Path | Purpose |
| --- | --- |
| `.cursor-plugin/plugin.json` | Plugin manifest |
| `mcp.json` | Remote MCP server `https://be.skipcalls.com/mcp` |
| `skills/skipcalls-receptionist/SKILL.md` | Skill that teaches the agent the safe workflow |
| `assets/icon.png` | Logo |

## Limits

Recurring outbound call schedules, public phone-number lookup, connecting a calendar other than Google or Outlook, replying inside an existing text thread and team administration are not available through MCP. Use the SkipCalls app for those.

## Support

team@skipcalls.com, or the in-app chat at [app.skipcalls.com](https://app.skipcalls.com). Docs for agents: [skipcalls.com/for-agents](https://skipcalls.com/for-agents).

## License

MIT
