# What AI shopping agents can see of 1,000 online shops

Open dataset by [Fidem](https://fidemcheck.com). For each of 1,000 online shops in 14 countries, measured on 24 November 2026: what a program acting for a buyer can learn about the shop from public sources before it pays.

The question behind it: when an AI agent is about to buy from a shop it has never seen, can it tell which company is behind the website?

## Headline numbers

| | Shops |
|---|---|
| Measured | 1,000 (ES, UK, DE, FR, IT, NL, PT, IE, BE, US, MX, AR, CO, CL) |
| Website could not be read by a program (blocked) | 88 |
| Company found in an official register (EU VIES) or a company TLS certificate | 423 |
| Return window published and found by a program | 290 |
| robots.txt lets in the ChatGPT, Claude and Perplexity agents | 931 |
| Signed merchant file for agents ([MVF](https://github.com/fidemcheck/mvf-spec)) | 0 |

Most shops let agents in. Fewer than half let an agent find out who runs them.

## Update, 4 December 2026: 3,388 shops

We have since checked 3,388 shops with the same method. Only 38% name a company that an official register or an OV/EV certificate confirms; 26% publish no company a program can find and 29% could not be checked. Full table and what it means for agent builders and shops: [Can an AI agent tell who runs an online shop?](https://fidemcheck.com/can-ai-agents-tell-who-runs-a-shop.html). Every shop with company backing has a public page, listed at [fidemcheck.com/tiendas/](https://fidemcheck.com/tiendas/).

## Files

- `shops.csv`: one row per shop.
- `summary.json`: the numbers above.

## Columns

| Column | Meaning |
|---|---|
| `domain`, `country`, `platform`, `size` | The shop. Size from its global rank in Store Leads: `grande` top 50,000, `mediana` up to 500,000, `pequena` below |
| `checked_at` | Date of the lookup |
| `readable_by_programs` | `no` if the website blocked our program |
| `company_backed_by` | `official_register` (VAT number on the website found in EU VIES), `company_certificate` (OV/EV certificate naming the organisation), `website_only`, `not_found_on_website`, `website_not_readable_by_programs`, `vat_number_not_in_vies` |
| `company_name` | Only for companies, as written in the register or the certificate. Empty for anything that could be a person |
| `domain_registered` | Registration date from RDAP, when available |
| `certificate` | `DV` (domain only) or `OV/EV` (company) |
| `return_window_days` | Days, when the shop publishes it in a page a program can read |
| `on_phishing_list` | Listed in open phishing lists that day |
| `robots_txt_ai_agents` | What robots.txt says about agents that act for a user: `open`, `partial`, `closed`, `unknown` |
| `blocked_shopping_agents` | Agents blocked by name in robots.txt |
| `signed_merchant_file` | Whether the shop publishes a signed Merchant Verification File |
| `fidem_page` | The shop's public page on Fidem, refreshed over time |

## Method and limits

- Sample: top stores by region and platform from the public pages of Store Leads, with country quotas. Not a random sample of all shops.
- Only public sources: the shop's own pages, robots.txt, its TLS certificate, RDAP, EU VIES, open phishing lists.
- A blocked website or a missing company is not a sign of fraud. It only means a program could not confirm it.
- This dataset says nothing about product quality, delivery or service.
- No personal data: VAT numbers are never included, and names are included only when they carry a company legal form or come from a company certificate.

## Check any shop yourself

```
curl "https://fidemcheck.com/api/v1/shop?domain=example-shop.com"
```

Free, no key for up to 50 lookups a day. Also available as a remote MCP server at `https://fidemcheck.com/mcp` ([fidem-mcp](https://github.com/fidemcheck/fidem-mcp)).

## Corrections

If you run one of these shops and something is wrong, open an issue or verify your shop for free at [fidemcheck.com](https://fidemcheck.com/for-shops.html). Corrections are free.

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Cite as: Fidem, "What AI shopping agents can see of 1,000 online shops", 24 November 2026.
