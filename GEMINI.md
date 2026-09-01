# Scholar Sidekick

Scholar Sidekick resolves scholarly identifiers (DOI, PMID, PMCID, ISBN, arXiv, ISSN, NASA ADS
bibcode, WHO IRIS URL) into formatted citations (10,000+ CSL styles) and bibliography exports
(BibTeX, RIS, CSL-JSON, EndNote, RefWorks, MEDLINE, Zotero RDF, CSV, text), and checks **retraction
status**, **open-access status**, and **citation fabrication** (the "real DOI + invented title"
pattern). A shortDOI alias (`10/aabbe`, from shortdoi.org) is accepted anywhere a DOI is, and
expanded to the full DOI before resolving. It uses a free anonymous tier — **no API key required**.

## Capabilities exposed by this extension

**MCP tools (the agent can call these autonomously):**
- `resolveIdentifier` — resolve an identifier to structured bibliographic metadata (CSL JSON).
- `formatCitation` — render a citation in a named style (Vancouver default; APA, AMA, IEEE, CSE, or
  any of 10,000+ CSL styles).
- `exportCitation` — produce a bibliography file (BibTeX, RIS, CSL-JSON, EndNote, RefWorks, MEDLINE,
  Zotero RDF, CSV, text).
- `checkRetraction` — check Crossref / Retraction Watch for retractions, corrections, or concerns.
- `checkOpenAccess` — check Unpaywall for OA status and the best legal copy.
- `verifyCitation` — cross-check a *claimed* citation (title + identifier) against the real record to
  catch fabrication. Use this — not `resolveIdentifier` — when the question is "is this citation real?"
- `auditBibliography` — verify a WHOLE bibliography in one call (BibTeX / RIS / CSL-JSON text or a
  pre-parsed claims array, max 25 entries): per-entry fabrication verdict + retraction status, plus a
  corpus summary. The batch counterpart to `verifyCitation`.

**Slash commands (user-invoked; they shell out to the `scholar` CLI):**
- `/scholar:format <id> [--style apa]` — format a citation.
- `/scholar:resolve <id…>` — raw metadata (batch ok).
- `/scholar:export <id…> --format bib` — export a bibliography file.
- `/scholar:verify --title "…" --doi 10.…` — verify a claimed citation (fabrication detection).
- `/scholar:audit <file>` — audit a whole bibliography file (BibTeX/RIS/CSL-JSON): per-entry
  fabrication + retraction verdicts plus a corpus summary.
- `/scholar:retraction <id>` — retraction / correction / concern check.
- `/scholar:oa <id>` — open-access check.

## When to use what

- Use `resolveIdentifier` (or `/scholar:resolve`) for **raw structured metadata**.
- Use `formatCitation` (or `/scholar:format`) for a **styled, human-readable citation**.
- Use `exportCitation` (or `/scholar:export`) to produce a **reference-manager file**.
- Use `verifyCitation` (or `/scholar:verify`) to **catch fabricated citations** — pass the claimed
  title plus its DOI/PMID/etc.; the verifier compares the claimed title against the resolved record.
- Use `auditBibliography` (or `/scholar:audit`) when the input is a **whole bibliography** — a
  pasted reference list or a .bib/.ris/CSL-JSON file — rather than a single citation. It audits
  citation identity (fabrication + retraction) per entry; it does not check claim support.
- Use `checkRetraction` / `checkOpenAccess` (or `/scholar:retraction` / `/scholar:oa`) for
  **integrity checks** on a single work.

## API key

No key is needed — everything works on the anonymous, rate-limited free tier. An optional free
`ssk_` key from <https://scholar-sidekick.com/account> raises rate limits and enables the verifier's
Stage-3 LLM screen. Set it with `gemini extensions config scholar-sidekick` (stored securely as
`SCHOLAR_API_KEY`). `SCHOLAR_SIDEKICK_URL` overrides the API base URL; `RAPIDAPI_KEY` routes via the
RapidAPI gateway for paid tiers.
