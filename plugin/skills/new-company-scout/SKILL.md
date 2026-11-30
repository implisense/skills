---
name: new-company-scout
description: Finds new entries in the German commercial register for a region and industry, separates operating businesses from holdings, shelf and project companies, and suggests a factual reason and first question for a conversation, using the Implisense new registrations and profile tools. Use when insurance brokers, banks, tax advisers or others want recently founded companies as leads.
---

# New Company Scout

Turn fresh commercial register entries into a short list of newly founded operating businesses, each with a reason why it is relevant now and a first question for a conversation. Typical users are insurance brokers, start-up insurers, banks offering business accounts and tax advisers. Answer in the user's language.

## Workflow

1. **Clarify the target** if it is not given: region (state, city or postcode prefix), industries, the period to look at, and who is asking (broker, insurer, bank, tax adviser), since that decides which features count as a reason to talk. Suggest an example if the user is unsure, e.g. operating businesses in North Rhine-Westphalia registered in the last four weeks.
2. **Fetch new registrations** with `new_registrations` (1 Implicent per call):
   - `since` (required): ISO date, e.g. `2026-11-01`.
   - `location`: same syntax as `search_companies`, e.g. `state:DE-NW`, `zip:41` (postcode prefix) or `city:<geonameId>`.
   - A town name is not accepted as `location`. Use its postcode prefix, or `city:<geonameId>` only if you already have the id.
   - `industry`: WZ codes or prefixes, comma-separated.
   - `size`, `lang` as needed; `limit` up to 100, `offset` up to 1000 for paging.
   - Results are sorted by registration date ascending (oldest first). `meta.total` counts all matches, so compare it with what you have fetched before saying you saw everything; read `meta.message` for hints from the server.
   - Each card only has `id`, `name`, `zip`, `city`, `changedAt` (the registration date) and `changeType`. There is no legal form filter: read the legal form from the name (e.K., UG, GmbH, GmbH & Co. KG, AG).
3. **Pre-select on the cards** before spending more: set aside obvious shelf companies (names with "Vorrats"), holdings (names with "Holding", "Beteiligungs", "Verwaltungs") and project companies (e.g. "Windpark ... GmbH & Co. KG", "Komplementär"). Tell the user how many remain and confirm before profiling many of them.
4. **Profile the candidates** with `company_profile`. Industry, business purpose and management only come from the profile, and each profile costs Implicents, so call it only for the pre-selected candidates.
5. **Classify each profiled company**:
   - **Operating business with a visible need**: the business purpose describes real activity, e.g. construction, security technology, temporary staffing, passenger transport, cleaning, trade, IT services.
   - **Low reason to talk**: pure holding, shelf company, general partner or project company without its own operations. Collect these briefly at the end.

## Output

A table of the relevant companies (name, place, industry, registration date, classification), then per operating business:

- **Why now**: two or three sentences derived only from the data, e.g. what the business purpose implies (staff, vehicles, work at customer sites, stock, software), industry, share capital, number of managing directors, whether a website is known.
- **First question**: one open, factual question that picks up the founding, without naming a product.

## Data timing

Register data arrives with a delay of about one to two weeks, and the most recent week keeps filling up afterwards. Say so when the user asks for the last few days. For recurring checks, use overlapping time windows (e.g. `since` two weeks back on a weekly run) and deduplicate by `id`.

## Rules

- No concrete insurance, tax, financing or legal advice: no policies, coverage amounts, tax arrangements or account models. Only describe where a conversation could start.
- Use only what the tools return; never invent revenue, headcount, founders or contact details.
- Sole traders (e.K.) are natural persons. Do not put their names into tables or lists prepared for outreach; refer to them by place and industry or leave them out.
- Mention once that unsolicited calls or emails are subject to the German unfair competition act (UWG) and the GDPR, and that the user should check their own approach. This is a pointer, not legal advice.
- For contacts beyond the registered management use `contact-finder` only if the user asks; for one company in depth use `company-researcher`; for qualifying an existing list use `lead-qualifier`.
