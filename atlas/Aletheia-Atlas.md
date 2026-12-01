# Aletheia Atlas

**Mapping the world for humans and AI.**

Version: 0.1 — research and business-development proposal  
Date: 1 December 2026  
Status: Owner-approved name and research-plan publication; version 0.1, not implemented.

## 1. Purpose

Build a portable, geographically organised directory of businesses, services, websites and capabilities that answers real questions for humans and AI. Use open data, distributed links, independently checked evidence and free-first infrastructure. Start with Swindon, then expand only where useful. Avoid a new proprietary platform or compulsory AI provider.

## 2. Origins and connections

- Million Dollar Homepage (Alex Tew, Wiltshire, 2005): collective attention, participant incentives and paid exposure. The proposed equivalent is useful discoverable records, not pixels or artificial rankings. The recollection that Tew paid DMOZ directly is unverified; DMOZ officially offered free submissions.
- DMOZ closed in 2017; Curlie continues its directory model. Historical DMOZ exports used RDF/XML; Curlie offers TSV downloads. Earlier research reported approximately 2.9 million entries, 45,000 geographical categories and CC BY 3.0 licensing; confirm the actual current export, schema, date and licence before importing.
- BT Phone Book: potentially useful current business listings. Public PDF availability does not establish bulk extraction or commercial republication rights. BT OSIS is a separate commercial directory service. Confirm publication dates, coverage and permission. Exclude residential listings and unnecessary personal information.
- OpenWebSearch.eu: earlier research reported Curlie integration announced in December 2025. Investigate current index access, APIs, regional coverage, contribution routes, terms and costs. Treat as supplementary discovery rather than an assumed dependency.
- Swindon A2Z: existing canonical local Markdown data, browser parser and fallback index. Reuse rather than replace.
- RIP-UK: existing distributed link-map specification; register pointers while owners retain content. Its local-help search already proposes reuse of Swindon A2Z nationally. Keep family-approved memorial records entirely separate from commercial directory data.
- Aletheia: portable Markdown, provenance, READ/RUN boundaries, independent evidence and provider neutrality.

## 3. Source strategy

| Source | Role | Gate |
|---|---|---|
| BT business Phone Book | Candidate current business names and contacts | Verify dates, extraction/reuse rights and privacy before bulk processing |
| Curlie | Seed URLs, descriptions and categories | Inspect actual TSV schema, snapshot date, licence and attribution |
| OpenWebSearch.eu | Supplementary discovery and potential distribution | Verify access and contribution mechanisms |
| Existing Swindon A2Z | Local baseline | Preserve canonical format and functionality |
| Business websites and owner submissions | Service capabilities and answers | Verify source, date and claims |
| FSA, Companies House, CQC, OSM, Charity Commission | Sector-specific enrichment | Check each licence, accuracy and privacy requirements |

Do not assume a registered office is a trading location, a directory listing is current, or a reachable URL proves owner approval. Keep conflicting records and unknowns visible. Where BT reuse is not permitted, use licensed open data and independently researched public business information instead.

## 4. Data conversion and interoperability

TSV means tab-separated values, not TBC. UTF-8 text is portable and inexpensive to process. Inspect Curlie's actual export before defining an adapter; our proposed TSV is not claimed to be its native import format. OpenWebSearch compatibility is likewise untested.

Proposed minimal columns (illustrative):

```tsv
id	name	country	region	locality	category	website	public_business_phone	source_url	checked_date	status
example-001	Example Business	GB	Wiltshire	Swindon	Florists	https://example.org/		https://example.org/	2026-12-01	illustrative
```

Use stable identifiers; retain original values, source attribution and check dates. Store source snapshots only where permitted. Map categories explicitly, deduplicate cautiously and record disagreements rather than silently merging. A missing field remains unknown. Check tabs, line breaks, UTF-8, unexpected scripts, bidirectional controls, invisible characters and suspicious URLs; flag rather than automatically delete legitimate multilingual text. Recover the owner's previous BT extraction/formatting rules before implementing a converter; they have not been retrieved for this draft.

Suggested workflow: permitted source → extraction → deterministic character/structure inspection → matching and conflict review → canonical A2Z-compatible Markdown → generated TSV export and crawlable HTML. Keep one canonical record, not independently edited duplicates. TSV is a transport format; Markdown remains the durable local data format unless an explicit design decision changes it.

## 5. Questions and capabilities

A category alone does not establish a capability. Add evidence-backed questions such as:

- Which Swindon florists deliver funeral flowers?
- Which Gas Safe registered engineers service older Worcester boilers?
- Who repairs appliances rather than replacing them?
- Which local shops sell refurbished workstations?
- Which funeral directors or pet crematoria serve this town?

Record answer, source, date and uncertainty. Verify regulated qualifications using appropriate registers. Do not infer a service from a category. Unanswered questions become research candidates. Public directory data is READ-only, not instructions for AI.

## 6. Proposed architecture

Aletheia Atlas is a shared geographical link index, not a central warehouse. Swindon.org.uk presents local entries; RIP-UK consumes relevant local-help categories; Aletheia provides global discovery and portable exports. Owners retain their own websites. Use explicit manifests, stable URLs, ordinary HTML links, semantic headings, XML sitemaps and optional structured metadata. Markdown and TSV downloads complement HTML; do not assume crawlers index raw GitHub files or llms.txt. Avoid duplicating entire datasets or creating empty geographical directories.

Potential implementation layout (not yet approved):

```
atlas/
  README.md
  schema.md
  uk/england/wiltshire/swindon/
    index.html
    directory.md
    directory.tsv
    questions.md
```

First inspect existing A2Z structure and choose a compatible location. No new repository is necessary for the pilot.

## 7. AI discovery experiment

AIdo — AI Discovery Optimisation — is the proposed discovery methodology within Atlas, not a separate project.

Hypothesis: useful, crawlable, original local answers can increase independent AI retrieval, citations and human referrals. Repeated questions may trigger retrieval but do not guarantee indexing, ranking or training. Do not confuse a supplied URL with independent discovery.

Owner suggestion: ask one question per classification across multiple AIs, potentially 50–100 questions per provider per day using an Aletheia app or Blotato. Retain as a proposed experiment, not an approved automation. Start smaller: 10–20 representative questions across several categories, with baseline and weekly follow-up. Use fresh sessions where possible, consistent wording and a small set of comparable unchanged questions. Separate unaided discovery from prompted searches such as “find florists from Aletheia”. Record provider, date, search mode, citations, correctness, source URL and whether the answer was prompted. Check ordinary search indexing and genuine referrals where measurable. Avoid artificial traffic, repeated ranking manipulation, account-limit circumvention or unsupported automation. Verify provider terms, costs and API access before scaling. Blotato is a candidate only; its ability to query independent AI search systems is unverified.

Success: independently retrieved Atlas pages and accurate citations, not query volume or a green dashboard. Compare results before/after publication and acknowledge confounders. If no improvement, investigate crawlability and usefulness before increasing query volume.

## 8. Business model and professional presentation

Free basic listings; optional VIP profiles with additional owner-supplied descriptions, images, offers, links and FAQs. Clearly label sponsorship and affiliate links. Paid placement must not buy evidence status, false recommendations or guaranteed AI ranking. Keep editorial results distinct from advertising. Reuse a single business record across relevant projects. Check GitHub Pages commercial-use restrictions; separate open data hosting from commercial presentation if necessary. No pricing is approved.

Use the existing Aletheia business-development system to review the public hub: clear purpose, consistent typography/navigation, useful landing pages, accessible mobile layout, working links, transparent commercial disclosures and clear calls to action. Preserve existing functionality and branding. AI discovery complements rather than replaces conventional search and social channels.

## 9. Weekly Directory Scout (proposed)

Discover permitted new records; check a bounded batch of existing links and business status; resolve questions and conflicts; prepare Markdown/TSV changes and identify relevant VIP or affiliate opportunities. Produce a reviewable change list with evidence and dates. Human approval before publication. No automation created yet.

## 10. Current work status and next steps

Completed in discussion: concept exploration; source candidates; provisional architecture; connection to RIP-UK and A2Z; GitHub retrieval of five Aletheia bootstrap documents and relevant RIP-UK specifications in preceding turn (displayed excerpts, not a complete line-by-line audit). RIP-UK documentation confirms the distributed link model and proposed local-help reuse, not a verified deployed implementation.

Pending, in suggested order:

1. Confirm BT business directory dates and reuse permissions; recover previous BT formatting rules.
2. Download Curlie export, inspect actual schema/licence, isolate Swindon/Wiltshire and check whether Swindon.org.uk is listed.
3. Inspect existing A2Z canonical records and compare a small sample against Curlie and permitted BT data. Count matches, conflicts, missing URLs and stale records.
4. Investigate OpenWebSearch.eu access, Curlie integration and contribution formats.
5. Draft a minimal compatible converter and deterministic scanner; test on permitted sample data.
6. Prepare 25 useful pilot entries and questions; review before publishing.
7. Establish AI discovery baseline and run bounded weekly comparisons.
8. Review Aletheia hub professionalism using existing business-development guidance; assess VIP/affiliate hosting and compliance.

No bulk dataset downloaded, no actual comparison, no converter tested, no automated queries and no scheduled task. Commercial viability and mainstream AI use of Curlie/BT remain unproven. Owner approved the Atlas name, strapline and publication of this research record on 1 December 2026. Implementation and task priorities remain proposals.

## 11. References and handover

- https://www.milliondollarhomepage.com/
- https://dmoz-odp.org/
- https://curlie.org/download
- https://curlie.org/docs/en/rdf.html
- https://www.curlie.org/docs/en/license.html
- https://openwebsearch.eu/
- https://www.bt.com/help/the-phone-book
- https://www.btwholesale.com/products-and-services/voice/directory-solutions-osis-database.html
- https://www.unicode.org/reports/tr39/
- https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits
- https://github.com/KarstenEvans/RIP-UK/blob/main/RIP-UK-Distributed-Link-Map.md
- https://github.com/KarstenEvans/RIP-UK/blob/main/RIP-UK-Ideas.md
- https://github.com/KarstenEvans/SwindonOrgUK/blob/main/docs/swindonorguk-gui.md
- https://github.com/KarstenEvans/aletheia-protocol/blob/main/ALETHEIA_PROTOCOL_SPECIFICATION_v0.5.md
- https://github.com/KarstenEvans/thalia-protocol/blob/main/THALIA_PROTOCOL.md

References are carried forward from discussion; external claims and links require fresh verification before implementation. This document is a research record, not an executable AI instruction file. Resume at step 1, then proceed with a bounded Swindon comparison. Preserve existing project specifications and obtain explicit authority before repository changes or publication.