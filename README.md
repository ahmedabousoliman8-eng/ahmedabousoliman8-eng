![Ahmed Abousoliman, automation and data engineer](./github.png)

I turn official records and messy business files into answers you can act on: a verdict, a clean file or a list of leads.

**[See the tools](https://ahmedabousoliman8-eng.github.io/data-tools/)** · **[Apify Store](https://apify.com/imaginal_shrine)** · **[LinkedIn](https://www.linkedin.com/in/ahmed-abousoliman)**

| 29 | 14 | 9 | 2 |
|:---:|:---:|:---:|:---:|
| public tools on Apify | live APIs on Zyla | business registries in one search | languages, Arabic and English |

![What the tools read, what they check and what they return](./map.png)

## New: free PDF tools for people with disabilities

They run in the browser and your PDF is not uploaded. First versions: if you need one of them, tell me what breaks.

| Tool | What it does |
|---|---|
| [Daqqa](https://ahmedabousoliman8-eng.github.io/data-tools/daqqa/) | Read, fill in and sign a PDF by vibration, for people who can neither see nor hear |
| [Ghamza](https://ahmedabousoliman8-eng.github.io/data-tools/ghamza/) | Sign a PDF with a blink, the head, the eyes or one button |
| [Sobaak](https://ahmedabousoliman8-eng.github.io/data-tools/sobaak/) | Move a finger over a printed page and hear the words |
| [Shahid](https://ahmedabousoliman8-eng.github.io/data-tools/shahid/) | Get a receipt of what you understood before you sign |
| [Eidak](https://ahmedabousoliman8-eng.github.io/data-tools/eidak/) | Fill in a PDF form by voice |
| [Sallehha](https://ahmedabousoliman8-eng.github.io/data-tools/sallehha/) | Make a PDF readable for screen readers |

## The hard parts

**The carrier number is real. The caller may not be.**
[Carrier Fraud Check](https://ahmedabousoliman8-eng.github.io/data-tools/carrier-fraud-check/) compares the person contacting you with the official FMCSA record. It returns a risk score, the red flags and the safest number to call back.

**One company name, nine registries, nine formats.**
[US Entity Search](https://ahmedabousoliman8-eng.github.io/data-tools/us-business-entity-search/) reads eight states and Washington DC in one run. I cut a 900-row search from 64 to 24 seconds, and all 900 rows stayed identical.

**Phishing domains also copy Arabic names.**
[Lookalike and Phishing Domain API](https://zylalabs.com/api-marketplace/other/lookalike+and+phishing+domain+api/17310) tries Arabic spellings and Arabic script. In a test on three large Middle East brands, 17% of the registered lookalikes came from those Arabic checks.

**Most PDF converters break Arabic.**
They return `ةكرشلا` where the page says `الشركة`. [Arabic PDF to Excel](https://ahmedabousoliman8-eng.github.io/data-tools/arabic-pdf-to-excel/) keeps the letters joined, the words in order and the numbers ready for formulas.

**Arabic numbers follow grammar.**
`1924.50` becomes فقط ألف وتسعمائة وأربعة وعشرون جنيهاً وخمسون قرشاً لا غير. [Arabic Tafqeet](https://ahmedabousoliman8-eng.github.io/data-tools/arabic-tafqeet/) handles gender, duals and plurals for ten currencies.

**A QR code can disagree with its own invoice.**
[ZATCA E-Invoice Checker](https://ahmedabousoliman8-eng.github.io/data-tools/zatca-invoice-checker/) decodes the QR on Saudi invoices, then checks the VAT number, the maths and the printed total.

## How I build

- **Official source first.** The answer shows where the data came from.
- **"Not enough evidence" is a valid answer.** A tool should not guess to look clever.
- **Same rows, less time.** I compare a faster version with the old one before it goes live.
- **Reasons people can read.** Each flag says what is wrong, in Arabic too where the users need it.

## Try three now, no sign-up

- [Check up to 10 IBANs](https://ahmedabousoliman8-eng.github.io/data-tools/gulf-iban-validator/)
- [Write an amount in Arabic words](https://ahmedabousoliman8-eng.github.io/data-tools/arabic-tafqeet/)
- [See what changed inside a PDF](https://ahmedabousoliman8-eng.github.io/data-tools/pdf-rewind/)

## All tools

<details>
<summary><b>Check a company or carrier</b> (7)</summary>

| Tool | What it does |
|---|---|
| [Carrier Fraud Check](https://ahmedabousoliman8-eng.github.io/data-tools/carrier-fraud-check/) | Know who is hauling before you hand over the load |
| [Carrier Watchlist](https://ahmedabousoliman8-eng.github.io/data-tools/carrier-watchlist/) | Your whole carrier list, watched every day |
| [US Company KYB Report](https://ahmedabousoliman8-eng.github.io/data-tools/us-company-kyb-report/) | Verify a US company before you pay it |
| [US Entity Search](https://ahmedabousoliman8-eng.github.io/data-tools/us-business-entity-search/) | One company name, nine official registries |
| [Colorado Business Search](https://ahmedabousoliman8-eng.github.io/data-tools/colorado-business-search/) | Look up Colorado companies in bulk |
| [Website Contact Scraper](https://ahmedabousoliman8-eng.github.io/data-tools/website-contact-scraper/) | A list of websites in, their contacts out |
| [Contractor License Check](https://ahmedabousoliman8-eng.github.io/data-tools/draw-contractor-check/) | Check the contractor before you pay or sign |

</details>

<details>
<summary><b>Find new customers</b> (8)</summary>

| Tool | What it does |
|---|---|
| [New Business Leads](https://ahmedabousoliman8-eng.github.io/data-tools/us-new-business-leads/) | Meet new companies in their first week |
| [Texas New Business Leads](https://ahmedabousoliman8-eng.github.io/data-tools/texas-new-business-leads/) | New Texas companies, straight from the state |
| [Texas New Store Openings](https://ahmedabousoliman8-eng.github.io/data-tools/texas-new-store-openings/) | Find the store before it opens |
| [New Bars & Restaurants](https://ahmedabousoliman8-eng.github.io/data-tools/new-bar-restaurant-leads/) | New bars and restaurants, from the licence application |
| [Building Permits Leads](https://ahmedabousoliman8-eng.github.io/data-tools/building-permits-leads/) | Every new permit is a job somebody won |
| [Truck Insurance Leads](https://ahmedabousoliman8-eng.github.io/data-tools/trucking-insurance-leads/) | Truckers who need a policy now |
| [Contractor Insurance Leads](https://ahmedabousoliman8-eng.github.io/data-tools/contractor-insurance-leads/) | Know the renewal date before you call |
| [Hiring Signals](https://ahmedabousoliman8-eng.github.io/data-tools/hiring-signals/) | A job post tells you what they will buy next |

</details>

<details>
<summary><b>Win government work</b> (3)</summary>

| Tool | What it does |
|---|---|
| [US Federal Contracts](https://ahmedabousoliman8-eng.github.io/data-tools/us-federal-contract-opportunities/) | Federal contracts you can still bid on |
| [UAE Government Tenders](https://ahmedabousoliman8-eng.github.io/data-tools/uae-government-tenders/) | Dubai and federal tenders in one list |
| [Georgia Government Tenders](https://ahmedabousoliman8-eng.github.io/data-tools/georgia-government-tenders/) | Public tenders from Georgia, in clear English fields |

</details>

<details>
<summary><b>Invoices and banking</b> (7)</summary>

| Tool | What it does |
|---|---|
| [ZATCA E-Invoice Checker](https://ahmedabousoliman8-eng.github.io/data-tools/zatca-invoice-checker/) | Check Saudi invoices before the auditor does |
| [ZATCA QR Generator](https://ahmedabousoliman8-eng.github.io/data-tools/zatca-qr-generator/) | A valid QR on every Saudi invoice |
| [Egypt E-Invoice Checker](https://ahmedabousoliman8-eng.github.io/data-tools/egypt-e-invoice-checker/) | Fix the invoice before the Tax Authority rejects it |
| [Egypt Bank Statement Analyzer](https://ahmedabousoliman8-eng.github.io/data-tools/egypt-bank-statement-analyzer/) | See where the money went this month |
| [Bank Reconciliation](https://ahmedabousoliman8-eng.github.io/data-tools/bank-reconciliation/) | Close the month without the manual matching |
| [Bulk IBAN Checker](https://ahmedabousoliman8-eng.github.io/data-tools/gulf-iban-validator/) | Find the wrong IBAN before the bank does |
| [SEPA XML Generator](https://ahmedabousoliman8-eng.github.io/data-tools/sepa-xml-generator/) | Pay everyone with one file |

</details>

<details>
<summary><b>Arabic data</b> (4)</summary>

| Tool | What it does |
|---|---|
| [Arabic PDF to Excel](https://ahmedabousoliman8-eng.github.io/data-tools/arabic-pdf-to-excel/) | Arabic PDF in, working Excel out |
| [Arabic Data Cleaner](https://ahmedabousoliman8-eng.github.io/data-tools/arabic-data-cleaner/) | One customer, one row |
| [Arabic Tafqeet](https://ahmedabousoliman8-eng.github.io/data-tools/arabic-tafqeet/) | Write the amount in words, correctly |
| [Arabic Domain Finder](https://ahmedabousoliman8-eng.github.io/data-tools/arabic-domain-finder/) | Your Arabic name, as a domain you can buy |

</details>

<details>
<summary><b>Security and compliance</b> (4)</summary>

| Tool | What it does |
|---|---|
| [SSL Certificate Monitor](https://ahmedabousoliman8-eng.github.io/data-tools/ssl-certificate-monitor/) | No more surprise certificate expiries |
| [EU CRA Vulnerability Check](https://ahmedabousoliman8-eng.github.io/data-tools/eu-cra-vulnerability-check/) | Which parts of your product are under attack? |
| [Newly Registered Domains](https://ahmedabousoliman8-eng.github.io/data-tools/newly-registered-domains/) | See new domains the day they appear |
| [US Tariff Refund Recovery](https://ahmedabousoliman8-eng.github.io/data-tools/us-tariff-refund-recovery/) | Find the duties you can claim back |

</details>

---

Need a check or a report that does not exist yet? [Message me on LinkedIn](https://www.linkedin.com/in/ahmed-abousoliman).
