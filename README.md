# Weekly WAF Stopgap

Each week: one web vulnerability that's being exploited, the real fix, and WAF rules for F5, Cloudflare and Akamai to buy time until the fix is in.

The rules are temporary. The fix is almost always a patch, an upgrade or a configuration change in the application.

## Write-ups

| Date | CVE | Product | Summary | Link |
|---|---|---|---|---|
<!-- index: newest first -->
| December 29th, 2026 | CVE-2026-136716 | Core | An unauthenticated remote attacker can take over a Drupal site through its exposed installer when the site is in an unusual or incomplete installation state. That state is not visible in the admin interface, so owners may not know they are affected. | [write-up](weeks/2026-12-29-CVE-2026-136716/) |

## About the rules

Treat them as starting points. Test and adapt them in your own environment, log before you block, and remove them once the fix is live. Each write-up says how its rules were checked.

## License

Rules: MIT. Write-ups: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
