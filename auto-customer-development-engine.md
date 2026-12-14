# Local engine

From the project root, run `npm install`, then `npm run prospect -- ...`. Set `PROSPECT_DB` to a database path to isolate projects. Node.js 24+ is required. The SQLite schema has `leads` (UUID, normalized identity, name, country, website, JSON payload, first and last research dates) and `history` (lead UUID, timestamp, event type, note). Database and `.env` files are ignored by Git. Updates replace the lead payload; include all fields/evidence to preserve earlier data. History is appended separately. Back up before migration or changing a database.

```sh
npm run prospect -- search --query 'YOUR PRODUCT distributor TARGET COUNTRY'
npm run prospect -- scrape --url https://example.org/
npm run prospect -- save --file research.json
npm run prospect -- list --country 'TARGET COUNTRY'
npm run prospect -- list --query 'company name' --priority high
npm run prospect -- history --id LEAD_UUID --kind note --note 'Research note'
npm run prospect -- export --out prospects.csv --country 'TARGET COUNTRY'
npm run prospect -- export --out prospects.xlsx
```

Search/scrape call Firecrawl v2 and require `FIRECRAWL_API_KEY` in the environment or `.env`. These calls can consume credits; check current provider terms, quotas and prices. Errors stop the call; results are unreviewed search content. No OpenAI API key is required by the CLI: Codex itself conducts analysis. Real contact, sending, and paid API access are never tested implicitly.

Import one object or an array from a UTF-8 JSON file. This illustrative schema uses placeholders, not real lead data:

```json
{
  "name": "<company>", "country": "<country>", "city": "", "website": "https://example.org/",
  "industry": "", "buyer_type": "", "products": "", "email": "", "phone": "", "whatsapp": "", "contact_form": "", "contact_person": "",
  "verification_status": "partial", "status": "draft", "draft": "", "notes": "",
  "evidence": [{"url":"https://example.org/", "kind":"product", "statement":"<observed fact>", "observed_at":"2026-01-01", "method":"page"}],
  "scores": {
    "product":{"points":0,"reason":"<reason>"}, "buyer":{"points":0,"reason":"<reason>"},
    "purchasing":{"points":0,"reason":"<reason>"}, "credibility":{"points":0,"reason":"<reason>"},
    "contact":{"points":0,"reason":"<reason>"}
  }
}
```

Each nonzero score needs at least one non-snippet evidence item of its corresponding kind (`buyer` uses `role`). The CLI checks structural support only: it cannot verify that the reason or score is justified. Each email or WhatsApp value requires a contact evidence statement containing that exact value. Use separate evidence records for each fact. Database upserts match normalized company name and country, so spelling variants, shared brands and aliases require manual review. CSV export escapes spreadsheet formulas; Excel can drop leading zeroes from phone fields when importing CSV, so select text columns or use XLSX. Export contains potentially sensitive business records; store it appropriately.
