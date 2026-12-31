---
title: "PHP2Shell and the Patch-Operations Playbook: Rolling an Emergency Fix Across a Real Fleet"
description: "CVE-2026-109618 and CVE-2026-109619 dropped on 21 October 2026. Beyond the bug itself: how to inventory every PHP runtime, stage the patch, roll it across a fleet and verify the fix."
canonical_url: "https://botslave.com/blog/php2shell-patch-operations-playbook"
---

# PHP2Shell and the Patch-Operations Playbook: Rolling an Emergency Fix Across a Real Fleet

> **Category:** DevOps automation · **Area:** `business-automation` · **Published:** 2026-10-22  
> **Full Technical Research:** [PHP2Shell and the Patch-Operations Playbook: Rolling an Emergency Fix Across a Real Fleet](https://botslave.com/blog/php2shell-patch-operations-playbook)

## Summary

CVE-2026-109618 and CVE-2026-109619 dropped on 21 October 2026. Beyond the bug itself: how to inventory every PHP runtime, stage the patch, roll it across a fleet and verify the fix.

## Operational Checklist & Key Takeaways

- **Container images:** `Dockerfile` and compose files that pin a PHP image tag. This is the fastest place to scan first, because it is text.
- **Hosts:** packages installed via apt/dpkg or rpm/yum, plus anything compiled from source.
- **Running processes:** what the package manager says and what actually serves traffic can disagree.
- **Serverless and PaaS:** runtimes managed by someone else — some vendors auto-patched (Google Cloud patched supported serverless runtimes; Laravel Cloud auto-patches), but custom container images and App Engine flexible deployments need a manual redeploy.
- **Vendor package exists:** take it, then restart (section 3 still applies).
- **No package, and you can upgrade the branch:** schedule it — this event is the forcing function.

## Architecture & Playbook Outline

- 1. Released is not deployed: the uncomfortable math
- 2. Inventory: find every PHP runtime you own
- 3. The restart problem: upgrading the package is not the fix
- 4. Rollout mechanics: canary, stages, re-runnable automation
- 5. The EOL fleet: what to do with 7.4, 8.0 and 8.1
- 6. Defense in depth while the rollout runs
- 7. Verify the patch actually landed
- 8. Frequently asked questions
- References

## Reference Snippets & Decision Tables

```bash
# 1. Every container image pinning a PHP base image
grep -rn "FROM php:" --include='Dockerfile*' --include='docker-compose*' .

# 2. Every host with PHP installed (Debian/Ubuntu fleet via your config management)
dpkg -l | grep -E '^ii\s+php[0-9]' | awk '{print $2, $3}'

# 3. What is actually running right now (catches source builds and stray SAPIs)
ps aux | grep -E 'php-fpm|apache2|httpd|litespeed' | grep -v grep

# 4. What version answers the web (spot-check the externally visible truth)
for host in web1 web2 web3; do
  ssh "$host" 'php -v | head -1'
done
```

| Platform / SAPI | What actually applies the fix |
|---|---|
| Ubuntu/Debian PHP-FPM | `apt upgrade` + restart `php*-fpm` and the web server; unattended-upgrades will not restart running apps |
| mod_php (Apache) | Restart Apache; highest risk SAPI, since the exploit fires before application code runs |
| Laravel Cloud | Auto-patches |
| Laravel Vapor (PHP 8) | Apps redeployed automatically |
| Laravel Vapor (PHP 7) | No patch at all — the app must be upgraded off the branch |
| Laravel Forge | Manual update under Runtime → Versions |
| Google Cloud serverless | Supported runtimes auto-patched; custom images need a manual redeploy |
| Cloudways | WordPress instances auto-patched |
| DigitalOcean Droplets / DOKS / App Platform | Manual action required |

```bash
#!/bin/bash
# bump-and-restart.sh — the boring half that actually matters
set -euo pipefail
sudo apt update && sudo apt upgrade -y php8.4-fpm
# Restart the runtime AND the web server; the old workers stay in memory otherwise
sudo systemctl restart php8.4-fpm
sudo systemctl restart apache2 || sudo systemctl restart nginx
# Verify the fix is the thing actually running, not just installed
php -v | head -1
```

## Full Analysis

Read the complete write-up with benchmarks, failure modes, and references: [PHP2Shell and the Patch-Operations Playbook: Rolling an Emergency Fix Across a Real Fleet](https://botslave.com/blog/php2shell-patch-operations-playbook).

---
*Maintained by [Botslave Engineering](https://botslave.com).*
