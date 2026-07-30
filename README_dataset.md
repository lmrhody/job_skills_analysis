# MLIS Skills at Work — Technology Skills Dataset

Built from SJSU iSchool, *MLIS Skills at Work: A Snapshot of Job Postings, Spring 2026*,
"Sample Technologies" columns. Slides 21–31 = 11 work-activity/role groups;
slides 33–40 = 8 employer organization types; slide 32 (section TOC) excluded.
Lists were transcribed verbatim in printed order; slides state lists are sorted
by frequency, so position is stored as `rank` (1 = most frequent).

## Files

| file | contents |
|------|----------|
| `tech_skills_raw.csv` | Source of truth. One row per (group, technology as printed): `dimension`, `group`, `slide`, `technology_raw`, `rank`. 480 rows, 102 distinct raw strings. |
| `crosswalk.csv` | Every normalization decision: `technology_raw` → `skill_canonical` (+ `note`). Compound entries split (Python/R → Python, R; HTML/CSS → HTML, CSS; MS Office bundles → three products). Spelling/product variants unified (Alma family, LibGuides, Sierra, Canvas, OCLC/Connexion, MarcEdit, Power BI, SharePoint). Named Adobe apps also emit an `Adobe Creative Cloud` family row (two-grain analysis; see caveat below). |
| `tech_skills_normalized.csv` | Raw table after applying the crosswalk and de-duplicating within each group (best rank kept). |
| `membership_matrix.csv` | 85 canonical skills × 19 groups, 1/0 presence. The analysis workhorse. |
| `coverage.csv` | Per skill: `n_roles` (0–11), `n_org_types` (0–8), `n_total`, percentages, and `tier` (universal core / dimension core / near-core). |
| `jaccard_similarity.csv` | 19×19 pairwise Jaccard similarity between groups' skill sets. |
| `build_dataset.py` | The full pipeline — rerun end to end after editing the transcription or crosswalk. |

## Headline results

- **Strict universal core (all 11 roles AND all 8 org types): Microsoft Excel.** That's it.
- **Core across all 8 org types:** Microsoft Excel, Microsoft Office, ArchivesSpace.
- **Near-core (≥80% of both dimensions):** Microsoft Excel, Microsoft Office.
- **The substantive common tier (by total coverage):** Python (16/19), HTML (15),
  Power BI (15), R (15), Alma/ExLibris/Primo (15), Google Workspace (14), SQL (14),
  Zoom (13), XML (13), CSS (13), LibGuides (13), Adobe Creative Cloud (13).
- **Most similar tech profiles:** Government ↔ Corporate (J=0.68);
  Collection/Acquisitions ↔ Leadership (0.63); Cataloging ↔ Archives (0.59).
- **Least similar:** K-12 School Libraries vs. the technical roles
  (Data Mgmt, Digital Initiatives, Info Systems — J≈0.08).

## Caveats

- Slide lists are curated samples, not the full posting corpus; absence from a
  slide is weak evidence of absence from that market. Prefer coverage counts /
  near-core over the strict intersection when interpreting.
- The role and org-type groupings are two views of the same underlying postings,
  not independent samples.
- `Adobe Creative Cloud` coverage is partly inherited from named-app mentions
  (Photoshop, Illustrator, InDesign, Acrobat) via the family-row rule; drop those
  crosswalk rows if you want strictly literal counts.
- `rank` is ordinal only — the underlying frequencies are not published.
