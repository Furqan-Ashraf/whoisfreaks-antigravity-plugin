# WhoisFreaks for Antigravity

The official WhoisFreaks plugin gives Antigravity 28 read-only tools for domain, DNS, IP and SSL intelligence. They cover:

- live, historical and reverse WHOIS
- IP and ASN WHOIS
- DNS lookups and history
- subdomains and SSL certificates
- IP geolocation and reputation
- domain availability and reputation, and typosquatting
- website contact details and signup fraud checks
- newly registered and dropped domains

The plugin connects to the hosted [WhoisFreaks MCP server](https://github.com/WhoisFreaks/whoisfreaks-mcp-server) at `https://mcp.whoisfreaks.com/mcp`. There is nothing to run locally. It also bundles a `whoisfreaks` skill that tells the agent which tool fits which question and how to keep credit use low.

## Before you start

You need a WhoisFreaks API key. [Sign up for free](https://billing.whoisfreaks.com/signup): every new account gets 500 free API credits, with no credit card required.

## Install

In the Antigravity App, open **Customizations > Marketplace**, search for **WhoisFreaks** and install it.

In the Antigravity CLI:

```sh
agy plugin install whoisfreaks@antigravity-plugins-partners
```

## Add your API key

The plugin stays disabled until the key is set.

- **Antigravity App:** turn the plugin on under **Customizations > Installed**. A setup dialog asks for the **WhoisFreaks API key**.
- **Antigravity CLI:** start `agy`, type `/plugin`, open the **Installed** tab, select **whoisfreaks** and press Space to turn it on, then enter the key in the prompt.

The key is sent to the server in the `Authorization` header. The server stores no key and uses the one sent with each request, so API usage is billed to that key.

## Try it

- `Who owns whoisfreaks.com, and when does it expire?`
- `Show the WHOIS history of example.com and when the registrant changed.`
- `List the subdomains of example.com.`
- `Which domains point to the IP 8.8.8.8?`
- `Find registered lookalike domains of my brand acme.`
- `Is 185.220.101.45 a Tor exit node or a VPN?`
- `How many credits have I used on my WhoisFreaks key?`

## Tools

### WHOIS

| Tool | Description |
|------|-------------|
| `liveWhoisLookup` | Real-time WHOIS data for a domain: registrar, registrant, dates, nameservers |
| `bulkWhoisLookup` | Real-time WHOIS data for up to 100 domains in one request |
| `whoisHistory` | Ownership history timeline for a domain |
| `reverseWhoisLookup` | Domains registered by an email address, owner name or company, or whose name contains a keyword |

### IP and ASN WHOIS

| Tool | Description |
|------|-------------|
| `ipWhoisLookup` | WHOIS registration data for an IPv4 or IPv6 address |
| `asnWhoisLookup` | WHOIS data for an Autonomous System Number, such as AS15169 |

### DNS

| Tool | Description |
|------|-------------|
| `dnsLookup` | Live DNS records (A, AAAA, MX, NS, CNAME, SOA, TXT, SPF, or all), and PTR records for an IP |
| `bulkDnsLookup` | Live DNS records for up to 100 domains and 100 IPs in one request |
| `dnsHistory` | Historical DNS records, each with first and last seen dates |
| `reverseDnsLookup` | Domains pointing to a given IP or range, mail server or nameserver |

### IP intelligence

| Tool | Description |
|------|-------------|
| `ipGeolocation` | Country, city, region, ISP and coordinates for an IP address |
| `bulkIpGeolocation` | Geolocation for up to 100 IP addresses in one request |
| `ipSecurity` | IP reputation: VPN, proxy, Tor exit node, relay, bot, spam and known-attacker signals |
| `bulkIpSecurity` | IP reputation for up to 100 IP addresses in one request |

### Domains

| Tool | Description |
|------|-------------|
| `domainAvailability` | Check if a domain is available to register, with optional suggestions |
| `bulkDomainAvailability` | Check up to 100 domains, or one name across up to 100 extensions (TLDs) |
| `subdomainLookup` | Known subdomains of a domain, with status and date filters |
| `domainDiscovery` | Registered domains that are typo variants of a brand (typosquatting), by keyword or wildcard pattern |
| `subdomainTyposquatting` | Subdomains on any domain that contain a typo variant of a brand |
| `domainReputation` | Risk verdict, trust score, DGA analysis, threat-feed matches and email security for a domain |

### SSL

| Tool | Description |
|------|-------------|
| `sslLookup` | SSL/TLS certificate details: issuer, expiry, SANs, chain and raw output |

### Contacts and fraud

| Tool | Description |
|------|-------------|
| `contactDetails` | Emails, phone and fax numbers a website publishes for itself, with the page each was found on |
| `signupFraudCheck` | Allow, review or block verdict for a signup's email, IP and country, with a risk score and reasons |

### Domain lists and database status

| Tool | Description |
|------|-------------|
| `newlyRegisteredDomains` | Domains registered on a day, filterable by extension (needs a data subscription) |
| `droppedDomains` | Domains that dropped on a day, filterable by extension (needs a data subscription) |
| `databaseFileStatus` | Latest and earliest available date of every downloadable file and feed (costs nothing) |
| `snapshotStatus` | Date and file name of the current full database snapshot (costs nothing) |

### Account

| Tool | Description |
|------|-------------|
| `apiKeyUsage` | Credits and subscription requests used by your API key (costs nothing) |

## Credits

Tools cost the same credits as calling the [WhoisFreaks API](https://whoisfreaks.com/documentation) directly; the [credit usage page](https://whoisfreaks.com/documentation/credit-usage) lists them. Bulk tools cost credits for each item. `newlyRegisteredDomains` and `droppedDomains` count against the account's data subscription instead. `apiKeyUsage`, `databaseFileStatus` and `snapshotStatus` cost nothing.

## Troubleshooting

| Problem | Fix |
|---------|-----|
| `No WhoisFreaks API key was sent` | The key is not set. Turn the plugin on under **Customizations > Installed** (App) or `/plugin` (CLI) and enter your key |
| Key refused, or plan or credits used up | Check the key, plan and credits at https://billing.whoisfreaks.com, or ask the agent to run `apiKeyUsage` |
| `No data found` | The domain, IP or ASN is not in the database. Check the input |
| `Rate limit reached` | Wait for the number of seconds in the message, then retry |

If you already added `mcp.whoisfreaks.com` as a custom MCP server, keep only one connection to avoid duplicate tools.

## Data and privacy

Tool calls send their inputs to WhoisFreaks, and API usage is billed to the key you set. The plugin has no hooks, runs no local code and sends nothing else.

See the [privacy policy](https://whoisfreaks.com/privacy-policy), the [MCP server tool reference](https://github.com/WhoisFreaks/whoisfreaks-mcp-server#tools-reference) and the [setup guide](https://whoisfreaks.com/integrations/third-party/mcp-server).

## Support

Email [support@whoisfreaks.com](mailto:support@whoisfreaks.com). License: [MIT](LICENSE).
