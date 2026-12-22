# Implisense

Implisense gives Claude structured data on every company in the German commercial register. Ask in plain language and Claude looks up the facts instead of guessing: company profiles with management and financials, company search and lookalikes, register changes, risk flags across a list of companies, register documents, and business contacts for a given role, each with its source.

## What is included

- **Connector:** the Implisense MCP server at `https://mcp.implisense.com/`. Claude sends it only the input of the tool it calls, such as a company name or search filters.
- **Skills:** `company-researcher`, `portfolio-analyst`, `lead-qualifier`, `contact-finder`, `new-company-scout` and `succession-scout`.

You need an Implisense account and an API key from [app.implisense.com](https://app.implisense.com). Tool calls are charged to the balance of that account.

## Personal data: sources, legal basis, opt-out

Some tools return named people in their business role: directors, officers and shareholders, and, through the contact search, people responsible for a function with their business phone, e-mail or professional profile.

- **Sources:** The German commercial, cooperative and partnership registers, the Bundesanzeiger and company websites. The contact search also uses publicly accessible web pages and professional networks such as LinkedIn. It returns the source of every person, looks for business contact details only, and deletes its results one hour after the search.
- **Legal basis:** Legitimate interest, Art. 6(1)(f) GDPR: economic information about companies and who represents them, and getting in touch with a business.
- **Opt-out for listed people:** Object or request erasure with the form at [privacy.implisense.pro](https://privacy.implisense.pro) (in German, no account needed) or by e-mail to [info@implisense.com](mailto:info@implisense.com), in particular if you were found by the contact search. After an objection we suppress your name in future results.

Details: [Privacy policy](https://app.implisense.com/en/privacy), sections 7, 8 and 16.

## Support

[implisense.com/en/contact](https://implisense.com/en/contact) or info@implisense.com. [Terms of service](https://app.implisense.com/en/terms).
