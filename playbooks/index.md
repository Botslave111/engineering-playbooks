# Botslave Engineering Playbooks

Production architecture playbooks, anti-bot checklists, AI agent guardrails, and data pipeline reliability notes published by [Botslave Engineering](https://botslave.com).

- Main Website: [https://botslave.com](https://botslave.com)
- Engineering Blog: [https://botslave.com/blog](https://botslave.com/blog)
- Free Diagnostic Tools: [Tools Lab](https://botslave.com/tools) · [Target WAF Inspector](https://botslave.com/waf-check) · [Anti-Bot Fingerprint Tester](https://botslave.com/bot-test) · [IP Reputation Check](https://botslave.com/ip-check) · [cURL to Scraper](https://botslave.com/curl-to-scraper)
- Target Blueprints: [All 24 WAF & Marketplace Blueprints](https://botslave.com/targets) · [Cloudflare](https://botslave.com/targets/cloudflare) · [DataDome](https://botslave.com/targets/datadome) · [Akamai](https://botslave.com/targets/akamai) · [Shopee](https://botslave.com/targets/shopee) · [Amazon](https://botslave.com/targets/amazon)
- Services: [Web Scraping & Data Extraction](https://botslave.com/services/web-scraping) · [Custom APIs & Data Pipelines](https://botslave.com/services/data-pipelines)

## ai-agents

- [When Agents Outgrow Git: What Anthropic's Scion Migration Teaches Small Automation Teams](ai-agents/agents-outgrow-git-anthropic-scion-lessons.md) — [Source](https://botslave.com/blog/agents-outgrow-git-anthropic-scion-lessons)
- [AI Agent Approval Capacity: Size the Human Gate Before You Sign](ai-agents/ai-agent-approval-capacity-reviewer-load.md) — [Source](https://botslave.com/blog/ai-agent-approval-capacity-reviewer-load)
- [AI Agent Audit Trail: Prove What the Agent Did and Who Approved It](ai-agents/ai-agent-audit-trail.md) — [Source](https://botslave.com/blog/ai-agent-audit-trail)
- [AI Agent Cost per Run: A Step Limit Is Not a Spend Limit](ai-agents/ai-agent-cost-per-run-step-limit.md) — [Source](https://botslave.com/blog/ai-agent-cost-per-run-step-limit)
- [Removing a Human Gate: What Evidence an Agent Action Class Needs](ai-agents/ai-agent-human-gate-removal-evidence.md) — [Source](https://botslave.com/blog/ai-agent-human-gate-removal-evidence)
- [AI Agent Least Privilege: Scoped Credentials for Portal Access](ai-agents/ai-agent-least-privilege-scoped-credentials.md) — [Source](https://botslave.com/blog/ai-agent-least-privilege-scoped-credentials)
- [AI Agent Model Deprecation: Regression-Test Data Extraction](ai-agents/ai-agent-model-deprecation-regression-pack.md) — [Source](https://botslave.com/blog/ai-agent-model-deprecation-regression-pack)
- [How to Test AI Agents for Prompt Injection Before Tool Access](ai-agents/ai-agent-prompt-injection-acceptance-test.md) — [Source](https://botslave.com/blog/ai-agent-prompt-injection-acceptance-test)
- [Vendor API Breaking Change: Re-Accept Your AI Agent's Tool Contract](ai-agents/ai-agent-tool-contract-change-reacceptance.md) — [Source](https://botslave.com/blog/ai-agent-tool-contract-change-reacceptance)
- [AI Document Extraction Accuracy: A Buyer's Acceptance Test](ai-agents/ai-document-extraction-accuracy-test.md) — [Source](https://botslave.com/blog/ai-document-extraction-accuracy-test)
- [AI Workflow Prototype to Production: Designing the Data-to-UI Handoff for B2B Apps](ai-agents/ai-workflow-prototype-to-production-ui-data-handoff.md) — [Source](https://botslave.com/blog/ai-workflow-prototype-to-production-ui-data-handoff)
- [Why Arc Browser Is Shutting Down (Deprecated): Sunset Dates & Migration Guide](ai-agents/arc-shutdown-browser-automation-lessons.md) — [Source](https://botslave.com/blog/arc-shutdown-browser-automation-lessons)
- [Custom AI Agent Development Services: Cost and Process Guide](ai-agents/custom-ai-agent-development-services.md) — [Source](https://botslave.com/blog/custom-ai-agent-development-services)
- [Automated CVE Remediation at Scale: The Context Pack for Batch Patching](ai-agents/cve-remediation-agent-context-pack.md) — [Source](https://botslave.com/blog/cve-remediation-agent-context-pack)
- [AI Security Patch Verification: Proving Vulnerability Fixes Before Merge](ai-agents/cve-remediation-agent-patch-verification.md) — [Source](https://botslave.com/blog/cve-remediation-agent-patch-verification)
- [Designing AI Dashboards That Show Where an Answer Came From](ai-agents/designing-ai-dashboards-answer-provenance.md) — [Source](https://botslave.com/blog/designing-ai-dashboards-answer-provenance)
- [Git for AI Agent Teams: Branching, Review and Provenance When Most Commits Aren't Human](ai-agents/git-for-ai-agent-teams.md) — [Source](https://botslave.com/blog/git-for-ai-agent-teams)
- [Your Browser History Is a Dataset: Build a Local, Private Bookmark Brain with a Local LLM](ai-agents/local-llm-browser-history-bookmark-system.md) — [Source](https://botslave.com/blog/local-llm-browser-history-bookmark-system)
- [Rule, Parser or LLM: Choosing the Route for a Repeated Data Task](ai-agents/rule-parser-or-llm-data-task-route.md) — [Source](https://botslave.com/blog/rule-parser-or-llm-data-task-route)

## business-automation

- [Approval Routing: Who May Approve, and What to Do When Nobody Can](business-automation/approval-routing-eligibility-delegation.md) — [Source](https://botslave.com/blog/approval-routing-eligibility-delegation)
- [When the System Has No API: Integration, File Exchange or UI Automation](business-automation/automating-system-with-no-api.md) — [Source](https://botslave.com/blog/automating-system-with-no-api)
- [Automation Handover: Who Owns and Maintains It After Launch](business-automation/automation-handover-ownership-acceptance.md) — [Source](https://botslave.com/blog/automation-handover-ownership-acceptance)
- [Business Automation Go-Live: Shadow Run, Failure Drills, First-Batch Reconciliation](business-automation/business-automation-go-live-shadow-run.md) — [Source](https://botslave.com/blog/business-automation-go-live-shadow-run)
- [Business Automation at Peak Volume: Backlog, Priority and What It Drops First](business-automation/business-automation-peak-volume-backlog-control.md) — [Source](https://botslave.com/blog/business-automation-peak-volume-backlog-control)
- [Business Automation Rollback Plan: Change Control First](business-automation/business-automation-rollback-change-control.md) — [Source](https://botslave.com/blog/business-automation-rollback-change-control)
- [Security Scanner Triage to Verified Closure: Vulnerability Workflow Automation](business-automation/cve-remediation-workflow-automation.md) — [Source](https://botslave.com/blog/cve-remediation-workflow-automation)
- [Dark Software Factories: What Runs Lights-Out and What Breaks Without a Human in the Loop](business-automation/dark-software-factories-lights-out.md) — [Source](https://botslave.com/blog/dark-software-factories-lights-out)
- [Diagnosing and Handling DataDome Interstitial and Block Responses in Web Scraping](business-automation/diagnosing-handling-datadome-interstitial-block-responses-web-scraping.md) — [Source](https://botslave.com/blog/diagnosing-handling-datadome-interstitial-block-responses-web-scraping)
- [How to Validate Email Addresses Without Sending Mail: MX Records, Catch-Alls, SMTP Probing](business-automation/email-validation-mx-catch-all-smtp-probing.md) — [Source](https://botslave.com/blog/email-validation-mx-catch-all-smtp-probing)
- [Botslave LeadOps: Scoring US Clinic Leads from Public Data](business-automation/leadops-autopilot-clinic-lead-scoring.md) — [Source](https://botslave.com/blog/leadops-autopilot-clinic-lead-scoring)
- [Package Remediation Workflow: Automate Safe Upgrades](business-automation/package-remediation-workflow-automation.md) — [Source](https://botslave.com/blog/package-remediation-workflow-automation)
- [Process Drift After Go-Live: Which Steps Still Reach the Automation](business-automation/process-drift-step-coverage-register.md) — [Source](https://botslave.com/blog/process-drift-step-coverage-register)
- [Re-Running a Workflow After an Outage: Which Steps Are Safe to Replay](business-automation/rerun-workflow-after-outage-safe-steps.md) — [Source](https://botslave.com/blog/rerun-workflow-after-outage-safe-steps)
- [Supplier Bank-Detail Change Automation: Verify Before the Vendor Master Changes](business-automation/supplier-bank-detail-change-verification-automation.md) — [Source](https://botslave.com/blog/supplier-bank-detail-change-verification-automation)
- [Supplier Price List Automation: Validate Before the Catalog Update](business-automation/supplier-price-list-automation-ingestion-controls.md) — [Source](https://botslave.com/blog/supplier-price-list-automation-ingestion-controls)
- [Which Task to Automate First: An Intake Triage Scorecard](business-automation/which-task-to-automate-first.md) — [Source](https://botslave.com/blog/which-task-to-automate-first)

## data-pipelines

- [Backfill a Corrected Data Feed Without Double Counting](data-pipelines/corrected-feed-backfill-restatement.md) — [Source](https://botslave.com/blog/corrected-feed-backfill-restatement)
- [Crawl Job Overlap: Concurrency Control and Idempotent Writes](data-pipelines/crawl-job-overlap-concurrency-idempotent-writes.md) — [Source](https://botslave.com/blog/crawl-job-overlap-concurrency-idempotent-writes)
- [CVE Remediation Data Pipeline: From Feeds to Asset-Matched Queue](data-pipelines/cve-remediation-data-pipeline-feed-asset-matching.md) — [Source](https://botslave.com/blog/cve-remediation-data-pipeline-feed-asset-matching)
- [The Watermark Gap: Records That Fall Between Two Runs](data-pipelines/daily-sync-watermark-gap.md) — [Source](https://botslave.com/blog/daily-sync-watermark-gap)
- [Data Pipeline Platforms: API Connectivity Decision Test](data-pipelines/data-pipeline-platforms-api-connectivity.md) — [Source](https://botslave.com/blog/data-pipeline-platforms-api-connectivity)
- [Data Quality Assessment: Null Values Detection Methods in Production Data Pipelines](data-pipelines/data-quality-assessment-null-values-detection-methods.md) — [Source](https://botslave.com/blog/data-quality-assessment-null-values-detection-methods)
- [Deleted Upstream, Still Live Downstream: Proving a Product Was Retired](data-pipelines/deleted-upstream-still-live-downstream.md) — [Source](https://botslave.com/blog/deleted-upstream-still-live-downstream)
- [5 Event-Driven Data Pipeline Failure Modes (and How to Fix Them)](data-pipelines/event-driven-pipeline-failure-modes.md) — [Source](https://botslave.com/blog/event-driven-pipeline-failure-modes)
- [Field-Level Freshness Contracts for Crawled Data](data-pipelines/field-level-freshness-contracts-crawled-data.md) — [Source](https://botslave.com/blog/field-level-freshness-contracts-crawled-data)
- [Product Data Delivery Reconciliation: Check Files Before Import](data-pipelines/product-data-delivery-reconciliation.md) — [Source](https://botslave.com/blog/product-data-delivery-reconciliation)
- [Product Data Quality Monitoring: Detect Missing, Stale and Incorrect Records](data-pipelines/product-data-quality-monitoring.md) — [Source](https://botslave.com/blog/product-data-quality-monitoring)
- [Which Store Data Is Worth Piping Into Your Email Platform, and What to Do With It Once It's There](data-pipelines/store-data-email-platform.md) — [Source](https://botslave.com/blog/store-data-email-platform)
- [Two-Way Sync Conflicts: Decide Which System Owns Each Field](data-pipelines/two-way-sync-field-authority-conflicts.md) — [Source](https://botslave.com/blog/two-way-sync-field-authority-conflicts)
- [Webhook vs Polling: Prove a Feed Is Neither Lost nor Duplicated](data-pipelines/webhook-vs-polling-data-feed-acceptance.md) — [Source](https://botslave.com/blog/webhook-vs-polling-data-feed-acceptance)

## web-scraping

- [Same URL, Different Price: What Your Catalog Crawl Must Prove](web-scraping/catalog-crawl-price-consistency-test.md) — [Source](https://botslave.com/blog/catalog-crawl-price-consistency-test)
- [Catalog Crawl Redirects: Identity, Coverage and Acceptance](web-scraping/catalog-crawl-redirects-identity-coverage.md) — [Source](https://botslave.com/blog/catalog-crawl-redirects-identity-coverage)
- [Why Your Crawler Returns 200 and Still Loses Data: A Buyer's Acceptance Checklist](web-scraping/crawler-silent-data-loss-acceptance-checklist.md) — [Source](https://botslave.com/blog/crawler-silent-data-loss-acceptance-checklist)
- [Daily Product Data Refresh: What the Request Budget Actually Covers](web-scraping/daily-product-data-refresh-request-budget.md) — [Source](https://botslave.com/blog/daily-product-data-refresh-request-budget)
- [Evaluating Ecommerce Price Scraper Services: Geo-Localized Pricing, Variant Offers, and Freshness Acceptance](web-scraping/ecommerce-price-scraper-services-geo-variants-freshness.md) — [Source](https://botslave.com/blog/ecommerce-price-scraper-services-geo-variants-freshness)
- [Fetch vs Rendered Product Data: How to Audit Parity Gaps](web-scraping/fetch-vs-rendered-product-data-parity.md) — [Source](https://botslave.com/blog/fetch-vs-rendered-product-data-parity)
- [Incremental Product Data Collection: Detect Changes Without Losing Freshness](web-scraping/incremental-product-data-change-detection.md) — [Source](https://botslave.com/blog/incremental-product-data-change-detection)
- [JA4 TLS Fingerprinting in Web Scraping: Diagnosing ClientHello Mismatches, JA4 Signals, and Pre-HTTP WAF Blocks](web-scraping/ja4-tls-fingerprinting-web-scraping-clienthello-diagnostics.md) — [Source](https://botslave.com/blog/ja4-tls-fingerprinting-web-scraping-clienthello-diagnostics)
- [Marketplace Product Data APIs: Auth Gates vs. Catalog Feeds](web-scraping/marketplace-product-data-apis-authorization-scoped.md) — [Source](https://botslave.com/blog/marketplace-product-data-apis-authorization-scoped)
- [Pre-Pilot Crawl Audit: robots.txt, Content-Signal & HTTP](web-scraping/pre-pilot-crawl-permission-audit.md) — [Source](https://botslave.com/blog/pre-pilot-crawl-permission-audit)
- [Product Data Cost per Usable Record: Build vs Buy Worksheet](web-scraping/product-data-cost-per-usable-record.md) — [Source](https://botslave.com/blog/product-data-cost-per-usable-record)
- [Product Data Extraction Accuracy: Field-Level Test Plan](web-scraping/product-data-extraction-accuracy-test.md) — [Source](https://botslave.com/blog/product-data-extraction-accuracy-test)
- [Product JSON-LD: Audit the Offer Before You Trust It](web-scraping/product-json-ld-offer-audit.md) — [Source](https://botslave.com/blog/product-json-ld-offer-audit)
- [Missing Product Variants: What Your Catalog Crawl Must Prove](web-scraping/product-variant-coverage-acceptance.md) — [Source](https://botslave.com/blog/product-variant-coverage-acceptance)
- [Shared Egress IPs: Why Your Crawler Gets 429s and How to Prove It](web-scraping/shared-egress-ip-crawler-429-attribution.md) — [Source](https://botslave.com/blog/shared-egress-ip-crawler-429-attribution)
- [Shopee Security Headers: TLS, Tokens & Bot Detection](web-scraping/shopee-security-headers-tls-tokens-bot-detection.md) — [Source](https://botslave.com/blog/shopee-security-headers-tls-tokens-bot-detection)
- [Ecommerce Web Scraping & Price Scraper Services: Costs, SLAs & Providers](web-scraping/web-scraping-services-for-ecommerce.md) — [Source](https://botslave.com/blog/web-scraping-services-for-ecommerce)

