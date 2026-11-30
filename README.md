# Bubble Lookup resources

Official technical resources, guides and developer articles for **Bubble Lookup** — bulk iMessage, RCS and iCloud checks for phone numbers and email addresses.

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

| Product | Shape | Repository |
|---|---|---|
| [IMessage Number Checker](https://github.com/bubblelookup/imessage-number-checker-api) | Bulk (async) | `imessage-number-checker-api` |
| [RCS Number Checker](https://github.com/bubblelookup/rcs-number-checker-api) | Bulk (async) | `rcs-number-checker-api` |
| [ICloud Number Checker](https://github.com/bubblelookup/icloud-number-checker-api) | Bulk (async) | `icloud-number-checker-api` |
| [ICloud Email Checker](https://github.com/bubblelookup/icloud-email-checker-api) | Bulk (async) | `icloud-email-checker-api` |

A **bulk task** takes a file and answers later (`POST /api/v1/bulk-tasks`). Base URL `https://api.bubblelookup.com`.

## Responsible use

Bubble Lookup results are **point-in-time signals**. A result describes what a provider reported at the moment of the check — it is not identity verification, not proof of ownership, and not permission to contact anyone. Use the API only for identifiers you are authorized to process, and comply with applicable privacy laws and platform terms.

Third-party trademarks belong to their respective owners; no affiliation or endorsement is implied.

---

*Maintained by Bubble Lookup. Questions and integration problems: https://bubblelookup.com/contact*
