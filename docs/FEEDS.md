# Public feeds

Free, read-only feeds you can use in a feed reader, Slack, Microsoft Teams or your own tools. No key needed. Please cache responses and poll no more than once an hour.

## Threat Desk (exploited vulnerabilities)

Built daily from the CISA Known Exploited Vulnerabilities catalogue, with FIRST EPSS scores.

| Feed | URL | Format |
|---|---|---|
| Latest additions | `https://www.teradef.com/threats/feed.xml` | RSS |
| Latest additions | `https://www.teradef.com/threats/latest.json` | JSON |
| Recent items and full catalogue index | `https://www.teradef.com/threats/index.json` | JSON |

Each vulnerability also has a plain-language page at `https://www.teradef.com/threats/<CVE-ID>`, for example `https://www.teradef.com/threats/CVE-2026-136716`.

`latest.json` fields:

| Field | Meaning |
|---|---|
| `updated` | Date of the CISA catalogue version used (YYYY-MM-DD) |
| `week`, `month` | How many vulnerabilities were added in the last 7 and 30 days |
| `items[]` | Recent additions: `id` (CVE), `product`, `added` (date), `ransomware` (known use in ransomware campaigns), `epss` (probability of exploitation activity in the next 30 days, or null), `summary` |

## Blog

- `https://www.teradef.com/blog/feed.xml` (RSS)

## CyberTalk community

- All discussions: `https://community.teradef.com/talk/feed.xml` (RSS)
- One room: `https://community.teradef.com/talk/r/<room>/feed.xml`, where `<room>` is one of `general`, `news`, `incidents`, `scams`, `ransomware`, `threats`, `ideas`, `help`

## Notes

- Data comes from public sources; always confirm with the vendor's own advisory before acting.
- Feeds may change format with notice in this repository's releases or issues.
