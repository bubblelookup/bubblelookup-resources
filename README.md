# Bubble Lookup resources

Bubble Lookup supports synchronous and file-based iMessage and Apple ID association checks. Use file uploads for RCS availability.

- **Website:** https://bubblelookup.com
- **Blog:** https://bubblelookup.com/blog
- **API documentation:** https://bubblelookup.com/api-docs
- **Pricing:** https://bubblelookup.com/pricing

## What is in this repository

This repository is the public home for Bubble Lookup technical writing that is published outside the website:

- **[Issues](../../issues)** — short technical notes on integration, result interpretation and operational practice.
- **[Discussions](../../discussions)** — longer announcements and product guidance under the *Announcements* category.

The canonical version of every product fact lives on the website. Where an article and the site disagree, the site wins.

## Official API example repositories

Each repository has an OpenAPI contract, a machine-readable `product.json`, an `llms.txt` summary and runnable examples in seven languages.

| Product | Input | Synchronous code (1–100) | File code (1–500,000) |
| --- | --- | --- | --- |
| [iMessage](https://github.com/bubblelookup/imessage-number-checker-api) | E.164 phone number | `imessage` | `imessage_batch` |
| [iCloud number](https://github.com/bubblelookup/icloud-number-checker-api) | E.164 phone number | `apple` | `apple_batch` |
| [iCloud email](https://github.com/bubblelookup/icloud-email-checker-api) | Email address | `apple_email` | `apple_email_batch` |
| [RCS](https://github.com/bubblelookup/rcs-number-checker-api) | E.164 phone number | — | `rcs_batch` |

## Which call to use

Use `https://api.bubblelookup.com` with the `X-API-Key` header. Choose a code from the synchronous column for both synchronous endpoints.

- For one identifier, use `POST /api/v1/check`.
- For an ordered list, use `POST /api/v1/batch-check`. An item with `exists: false` has no determined result.
- For a file, use `POST /api/v1/bulk-tasks`. Group phone numbers by country and send `country` before `file`. Omit the country for email files. The minimum charge is 500 entries when the task has billable results.
- Use `data.id` to poll `GET /api/v1/bulk-tasks/{id}` at intervals of at least 30 seconds. Download `data.result_url` when `data.status` is `success`.

Interpret `registered` according to the product. It describes iMessage registration, Apple ID association or RCS availability. A blank CSV result is unknown.

## Responsible use

Bubble Lookup results are **point-in-time signals**. A result describes what a provider reported at the moment of the check — it is not identity verification, not proof of ownership, and not permission to contact anyone. Use the API only for identifiers you are authorized to process, and comply with applicable privacy laws and platform terms.

Third-party trademarks belong to their respective owners; no affiliation or endorsement is implied.

---

*Maintained by Bubble Lookup. Questions and integration problems: https://bubblelookup.com/contact*
