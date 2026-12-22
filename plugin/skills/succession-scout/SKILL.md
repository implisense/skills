---
name: succession-scout
description: Finds established German mid-sized companies where a succession may be coming up, by pre-selecting on revenue, size, company age, balance sheet figures and the age band of the management, then reading the age band of the management and hints of family ownership from the Implisense profile and shareholder tools. Use when M&A advisers, investors, family offices or buyers look for acquisition targets or succession candidates.
---

# Succession Scout

Build a shortlist of established mid-sized companies in which at least one member of the management is 60 or older and which may be family-owned. Every entry shows what the classification rests on. Typical users are M&A advisers, private equity and search funds, family offices, strategic buyers and banks. Answer in the user's language.

## Workflow

1. **Clarify the target** if it is not given: industry (WZ code or prefix), region, revenue range, size class, minimum company age. Suggest an example if the user is unsure: manufacturing (`C`), revenue EUR 10 to 100 million, size `MEDIUM,LARGE`, at least 30 years old.
2. **Pre-select with `search_companies`** (1 Implicent per call, up to 100 results):
   - `industry`, `location` (e.g. `state:DE-BW`), `size`, `min_revenue`, `max_revenue`, `min_age`.
   - Optional: `min_employees`, `max_employees`, `min_equity_ratio` (a fraction, `0.3` for 30 %), `growth` (`GROWING`, `STABLE`, `SHRINKING`), `sort=REVENUE`.
   - Revenue, employees and equity ratio come from the newest individual company statement, at most four years old, never from a group statement. Companies without the figure drop out; `include_estimates=true` lets revenue and employee bounds use flagged model estimates.
   - `management_age="60_69,70_PLUS"` keeps companies in which at least one natural person in the management is 60 or older. Use it only together with the criteria above, never as the only filter. Companies without a known date of birth never match, so say that the list is not complete. In a GmbH & Co. KG the management usually sits in the general partner GmbH; search without this filter if the user wants those too.
   - Optional: `owner_managed=true` keeps sole proprietors (e.K.) and OHG/KG with a natural person as general partner. A GmbH, AG or GmbH & Co. KG never matches, so do not use it for a GmbH search.
   - Optional: `financial_standing` (`SOLID`, `UNREMARKABLE`, `STRAINED`, `NOT_RATED`), a comparison with peers, not a credit rating.
   - `offset` + `limit` reach 1,000 at most. If there are more matches, split by state or a finer WZ code instead of paging further.
3. **Read the management** with `company_profile` for each candidate, called with `company_id` from the search card and `include="people"` (2 Implicents; the default include adds financials and costs more). Each profile costs Implicents, so tell the user how many candidates there are and confirm before profiling many of them. Free plans may spend only a limited amount per few minutes over MCP; work in small batches.
4. **Classify each profiled company**:
   - Management: people whose `roles` include `MANAGING_DIRECTOR`, `DIRECTOR`, `BOARD_MEMBER`, `BOARD_CHAIR`, `GENERAL_PARTNER` or `MANAGEMENT_BODY_MEMBER`.
   - **Succession signal**: at least one of them has `age` `60-69`, `70-79`, `80-89` or `90+`. `age` is a decade derived from the registered date of birth; it is null when unknown or when the person objected. Report unknown as unknown.
   - **Family hint**: a manager's surname appears as a separate word in the company name, or several managers share a surname. This is an approximation, not proof.
   - In a GmbH & Co. KG the general partner is usually a GmbH without an age band; say that the managing directors sit in that GmbH and offer to profile it.
5. **Go deeper on the shortlist** only when the user asks:
   - `company_profile` with `include="financials"` for several years of statements and the financial standing with its reason.
   - `recent_changes` for register announcements since a date. A new Prokura or managing director with the family surname can mean the succession is already settled.
   - `shareholder_list` (25 Implicents, GmbH and UG only, runs as a job; fetch with `get_document_results`, free): shareholders with their share. Only this shows who holds the shares. If the question is only whether individuals hold them, use `summary=true` (10 Implicents: holders above 25 % without names, natural person yes/no); `shareholder_full_list` adds the names within one hour for another 15. Ask before starting either, because of the price.
   - Group membership is not available through these tools. Point to `GET /v2/companies/{id}/group` in the API (companies with an LEI only).

## Output

A table of the shortlist: company, place, industry, revenue with year, company age, age bands of management, family hint (yes/no/unknown). Below it, per company, one or two sentences on what the data shows and what is still open (e.g. "owners unknown until the shareholder list is checked"). Collect companies dropped for lack of an age signal briefly at the end with the reason.

## Rules

- Use only what the tools return. Never invent owners, ages, revenue or an intention to sell. A register entry says nothing about whether a company is for sale or whether anyone wants to retire.
- Personal data: show only the age decade the tool returns, never guess a birth year. Do not prepare outreach texts addressed to named persons.
- Mention once that contacting companies or managers is subject to the German unfair competition act (UWG) and the GDPR, and that the user is responsible for their approach. This is a pointer, not legal advice.
- State the Implicents a step will cost before running it in bulk.
- For one company in depth use `company-researcher`; for checking an existing list against criteria use `lead-qualifier`; for contacts beyond the registered management use `contact-finder` only if the user asks.
