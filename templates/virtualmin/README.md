<p align="center">
  <img src="https://avatars.githubusercontent.com/u/104378?s=200&v=4" alt="Virtualmin logo" width="96" height="96" />
</p>

<h1 align="center">Virtualmin</h1>

<p align="center">A Virtualmin security hardend Template.</p>

<p align="center">
  <img src="https://img.shields.io/badge/BunkerWeb-1.6.19-0b5577?labelColor=1d6f93&style=flat" alt="BunkerWeb 1.6.19" />
  <img src="https://img.shields.io/badge/OWASP_CRS-4-0b5577?labelColor=1d6f93&style=flat" alt="OWASP CRS 4" />
</p>

<p align="center">
  <a href="../../README.md#templates">All templates</a> ·
  <a href="#prerequisites">Prerequisites</a> ·
  <a href="#install">Install</a> ·
  <a href="#settings">Settings</a> ·
  <a href="#validation">Validation</a>
</p>

## At a glance

| Fact | Value |
| --- | --- |
| Template id | `virtualmin` |
| Configs | 0 |
| Upstream | `https://virtualmin:10000` |

## Prerequisites

- A running Virtualmin server that BunkerWeb can reach.
- A public hostname pointing to BunkerWeb.
- Access to the BunkerWeb web UI or service environment variables.

## Install

1. Import `template.json` (Templates → **Create new template** → **Raw**, then upload or paste it).
2. Assign `USE_TEMPLATE=virtualmin` to the service, or select **Virtualmin** in the web UI.
3. Replace `SERVER_NAME`, `EMAIL_LETS_ENCRYPT` and `REVERSE_PROXY_HOST` with values for your
   deployment.
4. Reload BunkerWeb, open the public URL, and test sign-in and the main workflow of the application
   (for example an upload, download or API call).

## Placeholders

The values below are examples. Replace them with your own before using the template:

- `example.com` → your own domain name
- `admin@example.com` → your own email address
- `https://virtualmin:10000` → the name of the service's container on the shared Docker network, or
  its IP address and port, for example `http://10.0.0.5:8080`
- `replace-with-your-crowdsec-api-key` → the API key generated in CrowdSec (for example with
  `cscli bouncers add <name>`)

## Notes

- **Certificates:** the HTTP challenge needs port 80 on BunkerWeb to be reachable from the internet
  for every domain in `SERVER_NAME`.
- **Upstream:** `https://virtualmin:10000` is a container name and port. It only resolves when
  BunkerWeb and the application share a Docker network; otherwise replace it with the IP address and
  port of the service, for example `http://10.0.0.5:8080`.
- **WebSockets:** enabled on the proxied route.
- **Uploads:** `MAX_CLIENT_SIZE=4000m` limits each request, not the total size of a file sent by a
  chunked client. Raise it only if clients need larger single requests.
- **Methods:** only the listed HTTP methods are accepted; anything else is rejected before reaching
  the application.
- **CrowdSec:** `127.0.0.1` points to the BunkerWeb container itself. If CrowdSec runs in another
  container or on another host, use its container name or IP address in `CROWDSEC_API` and
  `CROWDSEC_APPSEC_URL`.
- **Anti-bot:** `ANTIBOT_IGNORE_URI`
  (`^/xhr\.cgi ^/xterm/ ^/authentic-theme/ ^/service-worker\.js ^/sysinfo\.cgi ^/stats\.cgi ^/ping\.cgi ^/extensions/ ^/unauthenticated/ ^/images/ ^/css/ ^/js/ ^/virtual-server/ ^/file/ ^/package-updates/ ^/webmin/ ^/config-scripts/ ^/terminal/ ^/acl/ ^/backup-config/ ^/cron/ ^/firewall/ ^/fail2ban/ ^/bind8/ ^/apache/ ^/nginx/ ^/postfix/ ^/dovecot/ ^/mysql/ ^/postgresql/ ^/phpini/ ^/status/ ^/[a-zA-Z0-9_\-]+\.cgi`)
  skips the challenge for those paths because API clients cannot solve it. Those paths are protected
  only by the application and the other security features.
- **Allowlist:** `WHITELIST_IP` is empty by default. Add only the IP addresses or ranges that may
  bypass the security checks, and review the list regularly.

## Settings

### Server / Core

Configure server / core settings.

| Setting | Value | Description |
| --- | --- | --- |
| `SERVER_NAME` | `virtualmin.example.com` | Domain name(s) this service answers for. |
| `ALLOWED_METHODS` | `GET\|POST\|PUT\|DELETE\|HEAD\|OPTIONS\|PATCH` | HTTP methods that are accepted; all others are rejected. |

### SSL / Let's Encrypt

Configure ssl / let's encrypt settings.

| Setting | Value | Description |
| --- | --- | --- |
| `AUTO_LETS_ENCRYPT` | `yes` | Whether Let's Encrypt certificates are obtained and renewed automatically. |
| `EMAIL_LETS_ENCRYPT` | `admin@example.com` | Contact email registered with Let's Encrypt. |
| `REVERSE_PROXY_SSL_SNI` | `yes` | — |
| `REVERSE_PROXY_SSL_SNI_NAME` | `virtualmin.example.com` | — |

### Reverse Proxy

Configure reverse proxy settings.

| Setting | Value | Description |
| --- | --- | --- |
| `USE_REVERSE_PROXY` | `yes` | Whether requests are forwarded to an upstream application. |
| `REVERSE_PROXY_INTERCEPT_ERRORS` | `no` | Whether BunkerWeb replaces upstream error pages with its own error pages. |
| `REVERSE_PROXY_HOST` | `https://virtualmin:10000` | Upstream application: container name, or IP address and port. |
| `REVERSE_PROXY_WS` | `yes` | Whether WebSocket connections are allowed on the proxied route. |
| `REVERSE_PROXY_BUFFERING` | `no` | Whether BunkerWeb buffers upstream responses before sending them to the client. |
| `REVERSE_PROXY_HEADERS` | `X-Forwarded-For $remote_addr;X-Forwarded-Proto $scheme;X-Real-IP $remote_addr;Host $host` | — |
| `REVERSE_PROXY_HIDE_HEADERS` |  | — |

### Rate Limiting

Configure rate limiting settings.

| Setting | Value | Description |
| --- | --- | --- |
| `LIMIT_CONN_MAX_HTTP1` | `30` | Maximum concurrent HTTP/1 connections per client IP. |
| `LIMIT_CONN_MAX_HTTP2` | `200` | Maximum concurrent HTTP/2 streams per client IP. |
| `LIMIT_REQ_RATE` | `25r/s` | Allowed request rate for the matching URL (for example 15r/s). |
| `LIMIT_REQ_URL_1` | `^/session_login\.cgi` | URL path the rate limit applies to. |
| `LIMIT_REQ_RATE_1` | `5r/m` | Allowed request rate for the matching URL (for example 15r/s). |

### Security

Configure security settings.

| Setting | Value | Description |
| --- | --- | --- |
| `USE_ANTIBOT` | `javascript` | Challenge visitors to block bots. |
| `ANTIBOT_IGNORE_URI` | `^/xhr\.cgi ^/xterm/ ^/authentic-theme/ ^/service-worker\.js ^/sysinfo\.cgi ^/stats\.cgi ^/ping\.cgi ^/extensions/ ^/unauthenticated/ ^/images/ ^/css/ ^/js/ ^/virtual-server/ ^/file/ ^/package-updates/ ^/webmin/ ^/config-scripts/ ^/terminal/ ^/acl/ ^/backup-config/ ^/cron/ ^/firewall/ ^/fail2ban/ ^/bind8/ ^/apache/ ^/nginx/ ^/postfix/ ^/dovecot/ ^/mysql/ ^/postgresql/ ^/phpini/ ^/status/ ^/[a-zA-Z0-9_\-]+\.cgi` | URL patterns (regex) that skip the anti-bot challenge, for example API routes. |
| `BAD_BEHAVIOR_THRESHOLD` | `100` | Number of bad responses before the client IP is banned. |
| `BAD_BEHAVIOR_COUNT_TIME` | `10` | — |
| `USE_CROWDSEC` | `yes` | Whether the CrowdSec integration is enabled. |
| `CROWDSEC_API` | `http://127.0.0.1:8080` | URL of the CrowdSec local API. |
| `CROWDSEC_API_KEY` | `replace-with-your-crowdsec-api-key` | API key generated in CrowdSec for the BunkerWeb bouncer. |
| `CROWDSEC_APPSEC_URL` | `http://127.0.0.1:7422` | URL of the CrowdSec AppSec component. |
| `USE_MODSECURITY` | `no` | Whether the ModSecurity web application firewall is enabled. |
| `USE_REAL_IP` | `yes` | — |

### Performance

Configure performance settings.

| Setting | Value | Description |
| --- | --- | --- |
| `USE_GZIP` | `yes` | Whether responses are compressed with gzip. |
| `GZIP_PROXIED` | `expired no-cache no-store private auth` | Which proxied responses are compressed, based on their caching headers. |
| `MAX_CLIENT_SIZE` | `4000m` | Maximum size of a single request body. |

### Whitelist / Allowlist

Configure whitelist / allowlist settings.

| Setting | Value | Description |
| --- | --- | --- |
| `WHITELIST_IP` |  | IP addresses or ranges that bypass the security checks. |

### Other

Configure other settings.

| Setting | Value | Description |
| --- | --- | --- |
| `BLACKLIST_COMMUNITY_LISTS` | `ip:danmeuk-tor-exit ua:mitchellkrogza-bad-user-agents ip:laurent-minne-data-shield-aggressive` | Optional But Recommended |
| `BLACKLIST_IP` |  | Optional |
| `BLACKLIST_ASN` | `AS132203 AS45090` | Optional |
| `BLACKLIST_IGNORE_IP` |  | Optional |
| `USE_BROTLI` | `yes` | Optional |
| `BROTLI_COMP_LEVEL` | `4` | —Optional |
| `BLACKLIST_COUNTRY` | `AF AX AL DZ AS AD AO AI AQ AG AR AM AW AU AT AZ BS BH BD BB BY BE BZ BJ BM BT BO BQ BA BW BV BR IO BN BG BF BI CV KH CM CA KY CF TD CL CN CX CC CO KM CG CD CK CR CI HR CU CW CY CZ DK DJ DM DO EC EG SV GQ ER EE SZ ET FK FO FJ FI FR GF PF TF GA GM GE DE GH GI GR GL GD GP GU GT GG GN GW GY HT HM VA HN HK HU IS IN ID IR IQ IE IM IL IT JM JP JE JO KZ KE KI KP KR KW KG LA LV LB LS LR LY LI LT LU MO MG MW MY MV ML MT MH MQ MR MU YT MX FM MD MC MN ME MS MA MZ MM NA NR NP NL NC NZ NI NE NG NU NF MK MP NO OM PK PW PS PA PG PY PE PH PN PL PT PR QA RE RO RU RW BL SH KN LC MF PM VC WS SM ST SA SN RS SC SL SG SX SK SI SB SO ZA GS SS ES LK SD SR SJ SE CH SY TW TJ TZ TH TL TG TK TO TT TN TR TM TC TV UG UA AE GB UM UY UZ VU VE VN VG VI WF EH YE ZM ZW` | Optional |
| `REVERSE_SCAN_PORTS` | `22 80 443 3128 8000` | Optional |

## Validation

Before importing the template:

```bash
jq . template.json
jq -e --arg expected "$(basename "$PWD")" '.id == $expected' template.json
jq -e '(.settings | keys | sort) == ([.steps[] | .settings[]] | sort)' template.json
```

After applying it:

- Confirm the BunkerWeb scheduler reload completes without a template or unknown-setting error.
- Sign in and test the main workflow of the application (for example an upload, download or API
  call).
- Check BunkerWeb logs for rate-limit, bad-behaviour, and ModSecurity events before changing
  security controls.

---

<p align="center">
  <a href="../../README.md#templates">All templates</a>
</p>
