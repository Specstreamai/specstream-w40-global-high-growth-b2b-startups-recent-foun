# Global High Growth B2B Startups Recent Founded Era Wave 40 Developer CLI Dataset 2026 CLI

Zero dependency Python CLI and verified 50 row zero PII CSV sample for the **Global B2B Web Presence and Founded Era Directory** (23,376,712 total rows across global B2B companies filtered by domain presence and founded era on SpecStream).

## Quick Start

```bash
python3 cli.py --limit 5 --json
python3 cli.py --search "active" --limit 10
python3 cli.py --catalog-search "verified" --limit 5
```

Search live slices without an API key via `https://api.specstream.ai/v1/data/lists/slices/search?family=global-b2b-web-founded-v2-lists&limit=10`, or query the live SpecStream API ($2 free credit on signup, no card required at https://specstream.ai/app):

```bash
export SPECSTREAM_API_KEY="ss_live_..."
python3 cli.py --live-query "Global High Growth B2B Startups Recent Founded Era Wave 40 Developer CLI Dataset 2026"
```

## Sample Schema

Columns: `company_name`, `category`, `website`, `domain`, `city`, `region`, `country`, `era_label`, `web_label`, `source`

## Full Dataset and Pricing Guide

* Buyable CSV slice: https://specstream.ai/data/global-b2b-web-founded-v2-lists
* Browse the complete family catalog: https://specstream.ai/data/global-b2b-web-founded-v2-lists
* Pricing comparison (Statista B2B Directory Alternative Data Pricing 2026): https://specstream.ai/statista-b2b-directory-alternative-data-pricing-2026.md
* All buyable datasets (52.49M+ CSV and Excel lists across 282+ families): https://specstream.ai/data

## License

MIT License. Copyright (c) 2026 SpecStream SAS.
