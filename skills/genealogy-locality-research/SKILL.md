---
name: genealogy-locality-research
description: "Use when genealogy-mode or the user needs a historical place resolved to its jurisdictions, institutions and record practices. Not for finding the records held there."
license: MIT
metadata:
  author: Rodrigo Braz
disable-model-invocation: true
---

# Historical Locality Research

Read the [shared research contract](../genealogy-mode/references/shared-contract.md) and [data model](../genealogy-mode/references/data-model.md) before writing case state. Resolve sibling skills by their declared names if the host uses different folder names. This suite assumes the coordinator is installed alongside its workflow skills. Read only additional references relevant to this task. Those files point on to the coordinator's [GPS policy](../genealogy-mode/references/gps-policy.md), [easy-use rules](../genealogy-mode/references/easy-use.md), [revisions and projections](../genealogy-mode/references/revisions-and-projections.md) and [host adapter contract](../genealogy-mode/references/host-adapter.md); read them when the task touches them.

## Inputs

Literal place strings and source locators; event period; possible country or region; record type; evidence of denomination or institutional affiliation.

## Procedure

1. Preserve literal place spellings and languages. Enumerate candidate places when the name is ambiguous; retain the unresolved candidates instead of choosing the most famous locality.
2. Consult period maps, gazetteers, official histories and archival authority records. Distinguish parish, municipality, district, diocese, state and country. Record historical names and date-bounded jurisdiction changes.
3. Identify the institutions likely to create the desired records in that time and place. Establish when each record practice existed and whether coverage includes the relevant population.
4. Investigate naming, language, calendar and registration conventions needed to interpret the actual documents. Use sourced local rules; do not assume universal surname inheritance, marriage naming or date order.
5. Separate historical jurisdiction from modern repository location. Map successor institutions and plausible custody transfers as leads requiring verification.
6. Produce a locality profile containing alternatives, sources and last-checked dates. Normalize dates or coordinates only when justified; record precision and preserve the original strings.
7. Flag assumptions that change the next search. Ask for a sharper locality only if available evidence and useful broad discovery cannot resolve it.

## Output contract

Place candidates; historical jurisdiction timeline; record-creator map; naming/calendar notes; cited locality profile and remaining uncertainty.

Use the shared handoff envelope: case/question IDs, status, artifacts and evidence IDs, findings, uncertainties, actions actually performed, next actions and blockers. Store observations before conclusions; preserve field-level uncertainty.

## Quality gates and failure handling

Modern administrative borders do not automatically apply to old events. A birthplace or nationality inferred from a surname remains a hypothesis. Absence from a modern map is not evidence that a locality never existed.

If a required capability is unavailable, record what was and was not done, use a documented available fallback, and return a specific handoff. Never simulate a successful external action or fabricate a source, citation, tool result or reviewer report.

## Tools and dependencies

Web search/fetch; maps/gazetteers; official archive guides; date and place utilities if available.

## Handoffs

Send country and migration context to origin-source-discovery; creator/jurisdiction candidates to repository-discovery; language questions to historical-translation.

## Example

A marriage says “Santa Maria” without municipality. Keep candidate parishes and use residence, witnesses and nearby events to narrow them before choosing a repository.

## Master Jurisdiction Profile and Regional Mapping

When storing a `jurisdiction_profile` on a `place` entry, map historical boundaries in effect at the event date and keep civil jurisdictions separate from ecclesiastical or community units:

- **11 Master Jurisdiction fields:** `place_as_recorded`, `date_range`, `country_or_sovereign_nation`, `top_level_division`, `intermediate_division`, `local_civil_unit`, `ecclesiastical_or_community_unit`, `micro_land_description`, `modern`, `boundary_changes_noted`, and `primary_repositories` (plus `source_citation_id` when grounded in a case source).
- **Regional hierarchy guide:**
  - **United States:** State/Territory; County (or Parish in LA, Borough/Census Area in AK); Township/Town/City/Ward and Sec-Twp-Rng or Metes-and-Bounds; Church Parish or Cemetery District.
  - **Canada:** Province/Territory or former colony; County/District/Census Division; Township/Parish (NB, QC)/Municipality and Lot-Concession (ON) or Sec-Twp-Rng (West); Catholic `Paroisse`, Anglican/Presbyterian Parish, Registration District.
  - **Ireland:** Province (Ulster, Munster, Leinster, Connacht); County, Poor Law Union (PLU), Superintendent Registrar's District (SRD); Civil Parish, Barony, District Electoral Division (DED), Townland; Catholic Parish, Church of Ireland Parish, Presbyterian Congregation (note civil vs Catholic parish boundary mismatches and PLUs straddling counties).
  - **Scotland:** Historic County (Shire); Post-1855 Registration District, Sheriff Court District; Civil Parish, Burgh, Island/Estate; Church of Scotland (`Quoad Omnia` / `Quoad Sacra`), Free Church, Catholic Parish.
  - **India:** Modern State/UT or pre-1947 Presidency / Princely State; District (Zila), Collectorate, Cantonment; Tehsil/Taluk/Mandal, Municipality, Revenue Village (Mauza), Survey/Plot No.; Colonial Diocese/Parish, Temple/Pilgrimage Register, Mosque, Gurdwara, Gotra/Kula.
  - **Native American (U.S.):** Sovereign Tribal Nation or Confederacy and U.S. State/Territory; BIA Regional Office and BIA Agency; Reservation, Allotment District, Land Cession Area, Indian School/Hospital; Band, Clan, Township/Village, Tribal Enrollment Jurisdiction.
- **Worked Irish example (fictional case illustration):** Patrick & Mary Brennan, marriage/birth lead ~1865: `place_as_recorded` `"Ballymore, Co. Galway"`; civil hierarchy uses Ballinasloe PLU/SRD -> Ballymore Civil Parish -> Ballymore Townland, while Catholic registers sit in the overlapping Catholic parish on NLI `registers.nli.ie` even when civil and ecclesiastical boundaries do not match.

