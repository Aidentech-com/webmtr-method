# WebMTR method — testing what crawlers and attackers actually get from your edge

**Tool (free, no signup):** https://aidentech.com/ai-crawler-test.html ·
**WAF checker:** https://aidentech.com/waf-detector.html ·
**Real report:** https://aidentech.com/sample-report.html

This repository documents the *method* behind WebMTR. It contains no scanner code.

## The problem

A single `curl` proves what your server sends to curl, and nothing more. CDNs and WAFs decide
per request: user-agent, TLS fingerprint, source IP class (residential vs datacenter), region and
timing all feed the verdict. The same URL can return, at the same moment:

| Client | Response |
|---|---|
| Your browser | `200` |
| ClaudeBot | JavaScript challenge |
| GPTBot | `403` |

Uptime monitors don't catch this, and AI search quietly stops citing you.

## The method

1. **Identity matrix.** Fetch one URL as declared crawlers (Googlebot, Bingbot, GPTBot,
   OAI-SearchBot, ClaudeBot, CCBot, PerplexityBot, social crawlers), a real Chrome, and a plain
   control client.
2. **Network matrix.** Repeat from three scan origins plus six Tor exits, to tell whether a block
   follows the client or the network path.
3. **Three verdicts per cell.**
   - **Open:** the real page was served.
   - **Challenge:** JS/CAPTCHA interstitial. For a crawler this is a block, because it can't solve it.
   - **Block:** a 403-class response, *or* a block page served with status 200.
4. **Attribution.** Every non-Open cell is attributed to the layer that decided (WAF signature,
   CDN bot policy or origin rule), using response headers and body fingerprints as evidence.
5. **Policy diff.** Compare what `robots.txt` *asks* with what the edge *does*. "Allowed on
   paper, blocked in practice" is the most common finding.
6. **Honest limits.** Interactive challenges are not solvable from datacenter IPs by design. Those
   cells are reported as *inconclusive*, not guessed.

## Common accidental blocks

- A CDN "block AI bots" switch (on by default on some newer zones). It overrides `Allow`.
- Bot-score rules written for scrapers. Declared crawlers are automated by definition.
- Datacenter-ASN or country rules. AI crawlers run from cloud ranges.
- A leftover `Disallow: /` under `User-agent: *` from staging.

## Train vs. cite: a robots.txt starting point

```
User-agent: GPTBot
Disallow: /

User-agent: Google-Extended
Disallow: /

User-agent: OAI-SearchBot
Allow: /

User-agent: PerplexityBot
Allow: /
```

`Google-Extended` is a token, not a crawler, and does not affect Google Search. `robots.txt` is a
request; your CDN/WAF has to enforce the same policy.

## Verify crawlers by DNS, not by user-agent

```bash
dig -x 66.249.66.1 +short                  # → crawl-66-249-66-1.googlebot.com.
dig crawl-66-249-66-1.googlebot.com +short # → 66.249.66.1  (must match)
```

Operators without reverse DNS (e.g. OpenAI) publish IP range lists; match against those.

## Further reading

- [Your robots.txt says "Allow". Your WAF says "No."](https://dev.to/aidentech/your-robotstxt-says-allow-your-waf-says-no-testing-what-ai-crawlers-really-get-3anf)
- [Edge security & WAF audits](https://aidentech.com/edge-security-audit.html)

---
Text licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). © AidenTech Systems.
