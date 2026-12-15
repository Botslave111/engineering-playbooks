# Pre-Flight WAF, Proxy & Browser Fingerprint Diagnostics Playbook

Published by **[Botslave Engineering](https://botslave.com)** — companion interactive lab at **[https://botslave.com/tools](https://botslave.com/tools)**.

## 1. Recon Target WAF & Rendering Mode Before Writing Code

Before choosing between an HTTP/2 TLS-impersonated client and headless Chromium, inspect edge headers, challenge cookies, SSR vs CSR payload density, `robots.txt` AI crawler directives, and `llms.txt`:

- Interactive Inspector: [Target WAF & Crawl Inspector](https://botslave.com/waf-check)
- CLI JSON API: `curl -s "https://botslave.com/api/waf-inspect?url=https://botslave.com" | jq .assessment`
- Reference Architectures: [24 WAF & Marketplace Scraping Blueprints](https://botslave.com/targets) ([Cloudflare](https://botslave.com/targets/cloudflare), [DataDome](https://botslave.com/targets/datadome), [Akamai](https://botslave.com/targets/akamai), [PerimeterX](https://botslave.com/targets/perimeterx), [AWS WAF](https://botslave.com/targets/aws-waf), [Shopify](https://botslave.com/targets/shopify), [Amazon](https://botslave.com/targets/amazon), [Shopee](https://botslave.com/targets/shopee), [Zillow](https://botslave.com/targets/zillow), [G2](https://botslave.com/targets/g2))

## 2. Audit Proxy Egress Hygiene (ASN, PTR & DNSBL)

Verify residential/ISP ASN classification, hosting Reverse DNS (`ptr`), and real-time DNSBL listings (TorDNSEL, DroneBL, Spamhaus SBL) before launching crawls:

- Batch Web Lab (auto-strips `user:pass`): [Bulk IP & Proxy Reputation Lab](https://botslave.com/ip-check)
- CLI Batch Endpoint: `POST https://botslave.com/api/ip-check`

## 3. Generate TLS-Impersonated Scrapers Locally

Convert Chrome DevTools cURL or HAR captures into clean **Python `curl_cffi`**, **Node `got-scraping`**, **Playwright**, or **`httpx` (HTTP/2)** scripts 100% client-side at [https://botslave.com/curl-to-scraper](https://botslave.com/curl-to-scraper).

## 4. Verify Zero CDP & Prototype Leaks in Headless Browsers

Point automated browser profiles at [https://botslave.com/bot-test](https://botslave.com/bot-test) (and edge header echo `https://botslave.com/api/bot-inspect`) to catch `Runtime.enable` CDP leaks, SwiftShader WebGL renderers, and `User-Agent` vs `Sec-CH-UA` mismatches.
