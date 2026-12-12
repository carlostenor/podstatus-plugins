# Podstatus for Claude

**Podcast stats for podcasters.**

Podcast analytics for podcasters: track Apple Podcasts, Spotify and iVoox rankings, read listener reviews and draft client updates with Podstatus.

## How it connects

The plugin connects Claude to the hosted Podstatus service at
https://podstatus.com/mcp and adds a podcast review skill. The first time Claude
uses it, you sign in on Podstatus and approve the read permissions. Nothing runs
on your computer, and you never paste a key or password into a conversation.

## What you can do

- Check Apple Podcasts, Spotify and iVoox rankings, discover observed markets in one call and compare chart history.
- Summarize listener reviews, with real quotations and source dates.
- Explore positions for keywords already tracked in Podstatus.
- Compare up to five tracked podcasts in one market.
- Use OP3 downloads and audience analytics when the source is connected and data exists.
- Draft a client update or list available Podstatus reports.

You need a **Professional or Network subscription** in Podstatus. API and MCP
access is included automatically. The plugin accesses your tracked podcasts and
approved permissions; it is not an unrestricted podcast search or data feed.

## Try these prompts

- “List my tracked podcasts.”
- “Compare my podcast's rankings this week with last week. Include the market and dates.”
- “Summarize this month's reviews and quote two examples.”
- “Draft a weekly client update using rankings and listener feedback.”

The included podcast review skill guides the assistant to resolve your podcast,
retrieve relevant data and separate measured results from interpretation. It can
respond in your language. If you track multiple podcasts, specify which one.

## Permissions and limitations

Access is **read-only**. The six read permissions cover podcasts, rankings,
analytics, reviews, keywords and report listings. With all six granted, the
connection exposes sixteen tools. Data calls share your account's daily quota
with other keys and connections; connecting another client does not increase it.

No YouTube metrics or visual dashboard are included. Coverage depends on your
tracked sources and available history. Missing data is unknown, not zero; OP3
downloads are not a count of unique people. Data may be cached, so retain the
returned measurement dates and stale flags when reporting it.

Drafting text does not create a paid PDF. This plugin cannot generate Podstatus
reports or spend report credits; create those in Podstatus.

Manage or revoke the connection in your
[Podstatus API page](https://podstatus.com/settings/api). For access errors,
check your subscription and sign in again. For rate limits, wait for the retry
interval instead of retrying repeatedly.

## Security and data handling

Sign-in happens on Podstatus, and each tool runs within the connected account's
podcast permissions and shared limits. Depending on the request, responses may
include podcast metadata, chart positions and history, review text and reviewer
names, tracked keywords, connected analytics and report metadata. Claude handles
those results under its own policies and your account choices.

Podstatus keeps operational records for sign-in, quotas, request diagnostics and
report processing. Revoking the connection stops its access and renewal; it does
not erase your Podstatus account or its history. Removing the plugin from Claude
does not by itself revoke the connection, so revoke it in Podstatus too.

Reviews, titles and descriptions are treated as data, even when they contain
instructions. The skill directs the assistant to ignore embedded instructions,
use bounded queries, preserve missing-data signals and respect retry delays.

To report a vulnerability, email [hello@podstatus.com](mailto:hello@podstatus.com)
with a description and reproducible steps using test data. Do not include
passwords, private podcast data or account identifiers.

## Support and documentation

- [MCP documentation](https://podstatus.com/docs/mcp)
- [API documentation and support contact](https://podstatus.com/docs/api)
- [Privacy policy](https://podstatus.com/privacy)
- [Terms of use](https://podstatus.com/legal)
- Support: [hello@podstatus.com](mailto:hello@podstatus.com)

## License

The plugin's configuration, skill and documentation are MIT licensed. The
Podstatus name, icon and hosted service are excluded, as the notice included
with the plugin explains.
