# Python Automation & API QA — Independent Work Samples

Small, practical Python projects with reproducible tests and direct source links. **Independent demos only:** not prior paid customer work, reviews or client testimonials.

**Services (proposed starting prices):**
- Python / REST API bug fixes + regression tests: **$49–149**
- CSV/JSON/API workflow automation: **$79–189**
- Python unit testing + QA notes: **$39–129**

Most work can be scoped and delivered through **written/asynchronous communication**. AI coding tools may be used where the client and platform permit them; deliverables are still reviewed and tested.

**Need a small Webhook JSON → CSV job without a call?** [Use the fixed-scope buyer checklist](guides/webhook-to-csv-fixed-scope-quote-checklist.md) and [request a written quote](https://github.com/tanhaien/aki-python-automation-portfolio/issues/new?template=service_quote.yml). No credentials or customer data in public issues.

### Agent guardrail pilot — $49 fixed

For a single Python/API/MCP agent workflow: map allowed tools, prevent duplicate dispatch and unapproved writes, test simulated budget boundaries, and document decisions and integration gaps. Existing standalone synthetic reference demo: eight local acceptance tests passed; it is an in-memory, single-process mock, not a production security guarantee. No paid API or hosting included. Written scope review and funded milestone before customer-specific work; production deployment quoted separately.

**[Request a $49 pilot](https://github.com/tanhaien/aki-python-automation-portfolio/issues/new?template=service_quote.yml)** — describe one workflow and one failure using synthetic examples only; no credentials, private files, or personal data. Asynchronous communication.

## Demos

| Example | Features | Proof |
|---|---|---|
| [Python token bucket](demo/token_bucket/rate_limiter.py) | Configurable requests/sec and burst, thread safety, no dependencies | [15 deterministic tests](demo/token_bucket/test_rate_limiter.py) |
| [CSV normalizer](demo/csv_cleanup/csv_cleanup.py) | Safe local CSV data cleanup, deterministic dedupe, input validation, CLI | [7 tests](demo/csv_cleanup/test_csv_cleanup.py) |
| [Webhook-to-CSV Ingestion](demo/webhook_csv/README.md) | Validated JSON webhook receipt ingestion, idempotency hashing, atomic CSV append | [12 tests](demo/webhook_csv/tests/test_receipts.py) |

```bash
cd demo/token_bucket && python3 -m unittest -v test_rate_limiter.py
cd ../csv_cleanup && python3 -m unittest -v test_csv_cleanup.py
cd ../webhook_csv && python3 -m unittest discover -s tests -v
```

[View the portfolio website](https://tanhaien.github.io/aki-python-automation-portfolio/) · [GitHub profile](https://github.com/tanhaien)

## Practical use cases and limitations

[Read the step-by-step Python webhook-to-CSV idempotency tutorial](guides/python-webhook-csv-deduplication.md): a real executable, offline demo of validated saved JSON input, same-event deduplication, changed-payload conflict rejection, and locked whole-file CSV replacement. It has **12 deterministic tests** within the total 34 tests across this portfolio's three independent demos.

**Example workflow (illustrative, not a client engagement):** a small internal tool receives verified, saved receipt JSON files and imports them into a local CSV without duplicating exact replays. An authenticated network webhook endpoint, signature verification, background scheduler, vendor API integration, and database-backed processing would require separately scoped work.

**No guaranteed outcomes:** The portfolio has no verified client ROI, hours saved, zero-failure production deployment, or prior paid customer testimonials. Measure the real time saved, data accuracy, operating costs, and reliability for each specific buyer before claiming benefits.

## Fixed-scope packages

### Python bug fix — $49 starter
One reproducible bug, one regression test, a short patch and README. Delivery estimate: 2 business days after requirements. Standard and larger packages quoted by scope.

### Python workflow automation — $79 starter
One data-to-output Python workflow with sample inputs and three tests. API access must be authorized by the buyer, and no passwords or tokens are stored in this repo.

### Python QA / unit tests — $39 starter
One small Python module, up to five deterministic unit tests, test command and a short QA note.

**Not included:** paid API subscriptions, unauthorized web scraping, live cloud deployment, guaranteed uptime, transaction signing, security penetration tests, broad application rewrites, or 24/7 support.

Client source materials stay private. Samples are MIT licensed; no customer material is published.

## Contact and scope

[Open a GitHub issue](https://github.com/tanhaien/aki-python-automation-portfolio/issues/new?template=service_quote.yml) with non-sensitive requirements, or contact via an authorized freelancer platform. Please describe the expected input/output, runtime, scope and deadline. **Do not post credentials or proprietary files in a public issue.**

**Status:** This is a public technical portfolio and price menu; it is not a registered Upwork/Contra/Fiverr catalog or evidence of any contracted work.
