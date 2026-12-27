# Shared brief for every researcher

Context: a high-school presentation (in Romanian) on "Can memory and/or intelligence be influenced by certain substances?".
Educational only. Report what trials found; do NOT write usage advice, sourcing info, stacks or dosing recommendations
(the dose used inside a cited trial is fine as a study detail).

Hard rules
1. Every claim needs a real study: authors, year, journal, PMID and/or DOI. Open the PubMed/Europe PMC record and read the abstract
   before citing it. Never cite a PMID from memory. If you could not open it, write "UNVERIFIED".
2. Prefer: meta-analyses / Cochrane > large RCTs > small RCTs > animal/in vitro. Label the type. Label population: HEALTHY vs PATIENTS.
   Never present a patient or animal result as if it applied to healthy people.
3. Actively look for null and negative results, retractions and industry funding.
4. Give numbers: n, duration, effect size (SMD/g/d, points, CI) exactly as the abstract states. Do not calculate or guess them.
5. Copy numbers exactly. Do not smooth over disagreements between studies.

Handy endpoints (curl works, no key): 
- https://www.ebi.ac.uk/europepmc/webservices/rest/search?query=...&format=json&resultType=core&pageSize=5   (prefer this one)
- https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=pubmed&id=PMID&rettype=abstract&retmode=text   (max 1 request/second, shared)
WebSearch may need to be loaded with ToolSearch "select:WebSearch".

Work alone: do not spawn other agents. Write only your own notes file. Aim for 8-15 good sources, then stop.

Notes file format (English, under 1500 words)
## <Substance>
- What it is / mechanism (which receptor, enzyme or synapse step), with source
- Effect on memory in healthy people: finding + numbers + source
- Effect on intelligence / reasoning in healthy people: finding + numbers + source
- Adverse effects and risks: with source
- Legal/medical status in the EU or Romania if found (one line)
- SCORES: benefit 0-10 (healthy adults), risk 0-10, evidence strength 0-10, one line of justification each
- One surprising, true, sourced fact useful for a slide
## Sources
numbered: authors, year, title, journal, PMID, DOI, type, opened yes/no

Score anchors. Benefit: 0 none, 2 trivial/inconsistent, 4 small but replicated, 6 moderate, 8 large. 
Risk (adult, trial-like use): 1 negligible, 3 mild side effects, 5 real side effects / prescription only, 7 dependence or serious harm, 9 severe.

Your final reply to the coordinator: max 200 words, the 3-5 key findings with PMIDs and the scores.
