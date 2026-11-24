# WatchFor

**Uptime, API & synthetic monitoring** — for humans *and* AI agents.

<a href="https://watchfor.io"><img src="assets/watchfor-dashboard-dark.webp" alt="WatchFor on laptop, tablet and phone: a monitor's uptime, incidents and response time, the monitors list, and a public status page" width="100%" /></a>

[watchfor.io](https://watchfor.io) monitors websites, APIs, SSL certificates, DNS, email delivery and mailboxes, cron jobs, MCP servers, scripted browser journeys and Linux servers from 20 locations across 7 world regions. A failure is only declared **Down** once confirmed from several locations — alerts reflect real outages, not one bad network path.

## What WatchFor does

- **31 monitor types** — [HTTP/HTTPS](https://watchfor.io/http-monitoring) · [API with JSON assertions](https://watchfor.io/api-monitoring) · [Playwright browser checks](https://watchfor.io/playwright-monitoring) · [SSL certificates](https://watchfor.io/ssl-monitoring) · [DNS](https://watchfor.io/dns-monitoring) · [CDN caching](https://watchfor.io/cdn-monitoring) · [TCP](https://watchfor.io/tcp-monitoring) / [UDP](https://watchfor.io/udp-monitoring) (send text with `\r` `\n` `\xHH` escapes, or raw bytes as base64) · [ping/ICMP](https://watchfor.io/ping-monitoring) · [MTR network path](https://watchfor.io/mtr-monitoring) · [email deliverability](https://watchfor.io/email-monitoring) · [IMAP](https://watchfor.io/imap-monitoring) / [POP3](https://watchfor.io/pop3-monitoring) mailboxes and quota · [email round-trip](https://watchfor.io/email-round-trip-monitoring) · [cron jobs / heartbeats](https://watchfor.io/cron-job-monitoring) · [Core Web Vitals](https://watchfor.io/core-web-vitals-monitoring) · [MCP servers](https://watchfor.io/mcp-monitoring) · [page integrity / defacement](https://watchfor.io/page-integrity-monitoring) · [domain expiry](https://watchfor.io/domain-expiry-monitoring) · [blacklists](https://watchfor.io/blacklist-monitoring) · [game servers](https://watchfor.io/game-server-monitoring) (CS2, Minecraft, Rust, FiveM, SA-MP/MTA and 20+ more) and more
- **[Bring your monitors over](https://watchfor.io/docs/monitors#creating-a-monitor)** — Monitors → Import: a CSV, or straight from UptimeRobot (its current v3 API), StatusCake, Pingdom, Checkly, Site24x7 or Instatus, with a preview of what comes over (logins, headers, keywords, accepted status codes) and what can't, with the reason; heartbeat and cron monitors come over too, each with its new ping URL to point the job at
- **[Synthetic monitoring](https://watchfor.io/synthetic-monitoring)** — scripted checks that act like a user, on a schedule, from many locations: API checks, Core Web Vitals audits and browser checks, with an incident only once a failure is confirmed
- **[Browser checks](https://watchfor.io/playwright-monitoring)** — plain Playwright Test scripts (login, search, checkout) run on a schedule in a sandboxed Chromium: every step timed with a screenshot, secrets masked in results and traces, a test run before you save
- **[Test before you save](https://watchfor.io/docs/monitors#test-before-you-save)** — one check with the form's unsaved settings, the answer under the button (*HTTP 401 — the server refused the login*, *Keyword "Welcome" not found*) for HTTP, DNS, TCP, UDP, WebSocket, MCP, SMTP, IMAP, POP3, email round-trip, FTP and SFTP monitors, and on the Alerting cards for keyword and response matches, WebSocket patterns and expected DNS answers; nothing is saved
- **Credentials stay secret** — the passwords, tokens and API-key headers you give a check are stored encrypted, never shown again (not even to owners) and only sent where they were entered; share one across checks as an org secret with `{{NAME}}` ([docs](https://watchfor.io/docs/monitors/web#credentials-and-variables))
- **[Server monitoring](https://watchfor.io/server-monitoring)** — the inside view next to the outside one: the open-source [watchfor-agent](https://github.com/watchfor-io/agent) pushes CPU, load, memory, disk, network and process metrics from Linux servers, with the same alerting as monitors
- **[CDN monitoring](https://watchfor.io/cdn-monitoring)** — is your edge really caching, or quietly hitting your origin? Cache hit ratio, which edge answers in each region, per-region performance, and an alert when caching breaks
- **[Game server monitoring](https://watchfor.io/game-server-monitoring)** — asks the server what its own server browser asks (Steam, Minecraft, FiveM, SA-MP/MTA), with a page for each of 21 games (ports, query protocol, setup — [CS2](https://watchfor.io/game-server-monitoring/cs2), [Rust](https://watchfor.io/game-server-monitoring/rust), [DayZ](https://watchfor.io/game-server-monitoring/dayz), [Valheim](https://watchfor.io/game-server-monitoring/valheim)…): players, map and version, with server updates and map changes marked on the Population chart, and a Ping & packet loss card with latency, [packet loss and jitter](https://watchfor.io/docs/monitors/game#packet-loss-and-jitter) from every location — averages, with the peak and the number of spikes next to them so one bad check isn't hidden (UDP games, on for new monitors; [UDP monitors](https://watchfor.io/udp-monitoring) measure them too). Latency is the median round trip of a check's queries and jitter leaves out the first answer, so a server that wakes slowly on the first packet doesn't look laggy ([why](https://watchfor.io/docs/monitors/game#latency-and-the-first-query)); latency and packet loss take [thresholds by region](https://watchfor.io/docs/monitors/game#alerts-by-region)
- **Confirmed multi-location alerting** to 16 channels — email, Slack, Discord, Telegram, Microsoft Teams, Google Chat, PagerDuty, Opsgenie, ntfy, Zapier, webhooks… ([all integrations](https://watchfor.io/alerting-integrations)), plus push to your phone or desktop from the installable app ([how](https://watchfor.io/docs/organization#push-notifications)); a monitor whose alerts would reach no one — an empty contact group, no channel, or channels that take warnings only — is flagged as silent. **[Thresholds by region](https://watchfor.io/docs/alerting#alert-rules-by-region)** for every network-distance metric — latency, packet loss and jitter on HTTP, API, TCP, UDP, DNS, ping, MTR, CDN, mail, FTP/SFTP, WebSocket, NTP, MCP and game monitors: one threshold judges every check together, or each region is judged on its own and confirmed from that region's locations (Europe > 100 ms next to North America > 200 ms); Offline and every other rule are judged from every region. **[Suggest from data](https://watchfor.io/docs/alerting#suggest-from-data)** fills those thresholds in from your own checks, per region, as an unsaved edit with Undo — the same numbers come from the [API](https://watchfor.io/docs/api/alert-rules#suggested-thresholds) and MCP
- **Built for your phone too** — every dashboard screen works one-handed on a phone, in light and dark, and WatchFor installs as an app on Android, iPhone, iPad and desktop (Windows, macOS, Linux): incidents and push alerts one tap away, with an offline notice instead of an error when you lose signal ([mobile web](https://watchfor.io/mobile) · [install](https://watchfor.io/docs/organization#install-the-app)). A native Android app works in our lab and is in testing now ([join the beta](https://watchfor.io/mobile-app))
- **[A verified bot](https://watchfor.io/bot)** — every probe request is signed (Web Bot Auth) and WatchForBot is listed as a verified bot in the [Cloudflare Radar bots directory](https://radar.cloudflare.com/bots/directory?q=watchfor), so sites behind Cloudflare see a known monitor instead of anonymous traffic
- **[Public status pages](https://watchfor.io/status-pages)** on your own subdomain, with third-party components, badges and RSS
- **[Incident management](https://watchfor.io/incident-management)** — confirmed incidents, internal notes, post-mortems, maintenance windows that keep planned work out of your uptime, and [release markers](https://watchfor.io/docs/monitors/mcp#releases) for MCP servers: during the window a tool change opens no incident and is recorded as *Expected — release marker*
- **[On-call scheduling](https://watchfor.io/on-call)** — rotations and escalations, included in plans (no per-seat fees)
- **[Reports](https://watchfor.io/reporting)** — weekly/monthly email reports with MTTR/MTBF and trends, the same data over the API; custom periods and per-client (tag) reports on Pro and up
- **[Data history](https://watchfor.io/docs/organization/data-retention)** — uptime and incident history kept forever on every plan; charts up to 5 years, individual check results 30–180 days, screenshots, traces and Lighthouse reports 7–90 days

## For developers & agents

<a href="https://ora.ai/scan/watchfor.io"><img src="https://ora.ai/api/badge/watchfor.io" alt="ora agent-readiness score" height="76" /></a> <a href="https://is-agentic.com/scan/watchfor.io"><img src="https://watchfor.io/api/badge/is-agentic" alt="is-agentic agent readiness score" height="76" /></a> <a href="https://webmcp.ora.ai/watchfor.io"><img src="https://watchfor.io/api/badge/webmcp" alt="WebMCP audit score" height="76" /></a>

Monitors, alert rules, incidents, status pages, maintenance windows, reports and more are open to code — the same permissions and data as the dashboard, down to the root cause, mute state and next check. A few settings are still [dashboard-only](https://watchfor.io/docs/api#dashboard-only).

- 🔌 **REST API** — [watchfor.io/api/v1](https://watchfor.io/docs/api) · [OpenAPI 3.1](https://watchfor.io/openapi.json) (90 operations) · every monitor reports its latest result in its own terms — days until a domain or certificate expires (with registrar and registry status), blacklist listings, SPF / DMARC / DKIM, Core Web Vitals, the failing Playwright step — and incidents carry post-mortems you can read and write; `has_notification_route` tells you whether a monitor's incident would reach anyone
- 🤖 **MCP server** (64 tools) — `https://watchfor.io/api/mcp`
- 📚 **Docs MCP server** (no auth) — `https://watchfor.io/api/docs-mcp`
- 🤝 **A2A agent** (19 skills) — `https://watchfor.io/api/a2a`
- 🧩 **Plugin for Claude Code, Cursor and Codex** — eleven agent skills plus the MCP server, OAuth sign-in · Claude Code: `/plugin marketplace add watchfor-io/agent-toolkit` then `/plugin install watchfor@watchfor` · [install steps](https://github.com/watchfor-io/agent-toolkit#install)
- 🧪 **No-auth sandbox** — `https://watchfor.io/api/v1/sandbox`
- 🩺 **Live diagnostics** (27 on-demand checks) — `https://watchfor.io/api/v1/diagnostics` · DNS, propagation, DNS health, TLS grade, mail server grade, PHP version, software exposure, game server status, HTTP headers, CDN, ping, traceroute, ports, e-mail policy and more, run from the probe fleet; graded checks return the same A+ to F grade as the dashboard, with what capped it and the fix. A model can reason about a site; it has no machine in 20 locations.
- 📈 **Prometheus metrics** (Pro plan and above) — `https://watchfor.io/api/v1/metrics` · status, incident-based uptime, response times, SSL and domain expiry, heartbeats and hosts for your own Prometheus, with a [Grafana dashboard](https://watchfor.io/docs/api/prometheus#grafana-dashboard)
- 🧭 **WebMCP (in-page tools)** — nine browser-side tools on `document.modelContext`, so an agent-capable browser can use watchfor.io with no account · [audit](https://webmcp.ora.ai/watchfor.io)

## SDKs & CLI

Official clients for the REST API — so a deploy script, a CI job or your own app can create monitors, read what is down, pull incidents and reports, or pause checks during a release without hand-writing HTTP calls. Zero dependencies, typed, resource for resource with the API, with idempotency keys for safe retries. Each package ships a `watchfor` CLI.

| Language | Install | Version |
| --- | --- | --- |
| TypeScript / JavaScript | [`npm install watchfor`](https://www.npmjs.com/package/watchfor) | [![npm](https://img.shields.io/npm/v/watchfor)](https://www.npmjs.com/package/watchfor) |
| Python | [`pip install watchfor`](https://pypi.org/project/watchfor/) | [![PyPI](https://img.shields.io/pypi/v/watchfor)](https://pypi.org/project/watchfor/) |
| Ruby | [`gem install watchfor`](https://rubygems.org/gems/watchfor) | [![Gem](https://img.shields.io/gem/v/watchfor)](https://rubygems.org/gems/watchfor) |

```ts
import { WatchFor } from "watchfor";

const wf = new WatchFor({ apiKey: process.env.WATCHFOR_API_KEY! });
const summary = await wf.summary();                        // what's up/down right now
const firing = await wf.incidents.list({ status: "firing" });
```

```bash
export WATCHFOR_API_KEY=wf_live_...
npx watchfor summary                 # or: watchfor summary (pip / gem)
npx watchfor incidents --status firing
npx watchfor report --period 30d
```

Docs: [watchfor.io/docs/api#sdks--cli](https://watchfor.io/docs/api#sdks--cli) · API key: dashboard → Settings → API keys

## Free tools — no signup

[65 free network, web and email tools](https://watchfor.io/free-tools), each with a [how-to guide](https://watchfor.io/blog/category/guides) built on a real run. The ones that need the internet's view run from our probe fleet in 20 locations — the same checks agents call as live diagnostics — so you see your site the way the world does, not the way your laptop does. The graded ones share **[WatchFor Grade](https://watchfor.io/grades)**: one A+ to F scale with published, versioned rules — start at A+, the worst finding sets the ceiling, every reason and fix is shown, and no grade when we couldn't measure:

- **[In your terminal](https://watchfor.io/terminal)** — the same tools over curl, nothing to install: `curl https://watchfor.io/tls/github.com`, `curl https://watchfor.io/audit/example.com` for the whole site in one grade, `?json` for scripts and CI, `curl https://watchfor.io` for every command
- **[Smart Website Checker](https://watchfor.io/smart-website-audit)** — one scan, one letter grade with the reasons: domain expiry, HTTPS, DNS, email spoofing protection, mail blacklists; also `curl https://watchfor.io/audit/<site>`
- **[Global CDN Checker](https://watchfor.io/cdn-checker)** — which CDN serves a URL, which edge answers in each region, whether it is really cached, and which regions behave differently; three requests from every location, one graded report
- **[SSL/TLS Grade](https://watchfor.io/ssl-grade-checker)** — A+ to F for protocols, ciphers, forward secrecy, post-quantum key exchange, HSTS and the certificate, with the exact reasons
- **[DNS Propagation](https://watchfor.io/dns-propagation-checker)** — a record as every region sees it, on a live world map: stale anycast nodes and propagation gaps
- **[DNS Health Checker](https://watchfor.io/dns-health-checker)** — nameservers, delegation, SOA, DNSSEC and CAA checked from several networks and graded A+ to F, each finding with its fix
- **[Core Web Vitals Checker](https://watchfor.io/core-web-vitals-checker)** — a full Lighthouse run: LCP, CLS, the loading filmstrip frame by frame, the top fixes and a performance grade
- **[MCP Server Checker](https://watchfor.io/mcp-server-checker)** — initialize handshake, protocol version, capabilities and the full tool inventory of any MCP server, graded for protocol, transport security, auth discovery and tool hygiene
- **[PHP Version Checker](https://watchfor.io/php-version-checker)** — the PHP version a site reveals, checked against php2shell (CVE-2026-109618, CVE-2026-109619), branch end of life with days left and known CVEs, graded A+ to F with the exact version to install; distribution builds that backport fixes say "verify", not F; also `curl https://watchfor.io/php/<site>`
- **[Software Exposure Checker](https://watchfor.io/software-exposure-checker)** — every software version a site reveals in its headers and HTML (web server, PHP, CMS, JavaScript libraries), which are outdated or past end of life and which carry known or actively exploited CVEs, graded A+ to F with the fix; one plain GET; also `curl https://watchfor.io/exposure/<site>`
- **[Game Server Status Checker](https://watchfor.io/game-server-status-checker)** — players, map, version and ping of any CS2, Rust, Minecraft, FiveM, SA-MP/MTA or Steam game server, queried from three regions at once; finds the right query port if the one you typed doesn't answer
- **[Mail Server Checker](https://watchfor.io/mail-server-checker)** — enter a domain and every mail server it uses (inbound MX, SMTP submission, IMAP, POP3) gets an A+ to F grade for TLS, certificates, STARTTLS, plain-text logins, open relay, MTA-STS, TLS-RPT and DANE, from three regions, with the exact fix; no login, no test message
- **[Email Health](https://watchfor.io/email-policy-checker)** — one SPF + DKIM + DMARC grade with per-record diagnostics, plus an [email header analyzer](https://watchfor.io/email-header-analyzer)

Also: [Ping](https://watchfor.io/ping-test) · [Traceroute](https://watchfor.io/traceroute-online) · [Port checker](https://watchfor.io/port-checker) · [Blacklist check](https://watchfor.io/blacklist-checker) · [Whois](https://watchfor.io/whois-lookup) · [DNS lookups](https://watchfor.io/dns-checker) (A, AAAA, CNAME, MX, NS, TXT, SOA, SRV, CAA, reverse) · [HTTP headers](https://watchfor.io/http-header-checker) · [Security headers](https://watchfor.io/security-headers-checker) (graded, with nginx / Apache / Caddy / Cloudflare fixes) · [Redirect checker](https://watchfor.io/redirect-checker) · [API tester](https://watchfor.io/api-tester) · [WebSocket tester](https://watchfor.io/websocket-tester) · [SMTP test](https://watchfor.io/smtp-test) · [What's my IP](https://watchfor.io/whats-my-ip) · calculators for [uptime](https://watchfor.io/uptime-calculator), [SLA](https://watchfor.io/sla-calculator), [error budget](https://watchfor.io/error-budget-calculator), [subnets](https://watchfor.io/subnet-calculator), [cron](https://watchfor.io/cron-expression-tester) and [JSON / JSONPath](https://watchfor.io/json-formatter)

## Open source

- **[`agent`](https://github.com/watchfor-io/agent)** — watchfor-agent, the Linux host agent [![release](https://img.shields.io/github/v/release/watchfor-io/agent?display_name=tag)](https://github.com/watchfor-io/agent/releases/latest) [![license](https://img.shields.io/github/license/watchfor-io/agent?cacheSeconds=86400)](https://github.com/watchfor-io/agent/blob/main/LICENSE) — one static Go binary (amd64, arm64), a one-line install, outbound HTTPS only, nothing executed from configuration, signed and reproducible releases, opt-in auto-update · [about the agent](https://watchfor.io/agent)
- **[`prometheus-exporter`](https://github.com/watchfor-io/prometheus-exporter)** — polls the metrics endpoint for one or more organizations and serves it on `/metrics`: one target for several organizations, keys kept in a Kubernetes Secret, its own health metrics · Go, distroless image
- **[`agent-toolkit`](https://github.com/watchfor-io/agent-toolkit)** — the WatchFor plugin for Claude Code, Cursor and Codex: eleven agent skills, AGENTS.md, plugin manifests and MCP config

Agent quickstart: [watchfor.io/agents.md](https://watchfor.io/agents.md) · Docs: [watchfor.io/docs](https://watchfor.io/docs) · Comparisons: [watchfor.io/comparisons](https://watchfor.io/comparisons) · Engineering blog: [watchfor.io/blog](https://watchfor.io/blog) · Changelog: [watchfor.io/changelog](https://watchfor.io/changelog) · Press kit: [watchfor.io/press](https://watchfor.io/press)
