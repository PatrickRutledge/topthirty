<p align="center"><img src="CMID_logo.jpeg" alt="CMID — Clinical Monitoring Intelligence Database" width="240"></p>

# CMID — Clinical Monitoring Intelligence Database

A reference of evidence-based **monitoring recommendations for the 30 chronic conditions** tracked by the CMS Chronic Conditions Data Warehouse (CCW), with one monograph per condition. Every recommendation is footnoted to the association and document it came from, so it can be checked and updated as guidelines change.

**[Open CMID →](https://patrickrutledge.github.io/topthirty/)**

Each monograph answers a practical question: *for a patient with this condition, what should we be monitoring, how often, and on whose authority?*

---

## What's in each monograph

| Section | What it gives you |
|---|---|
| **At-a-glance schedule** | Every monitoring item and its interval in one table |
| **Summary recommendation** | The synthesized plan in a few lines |
| **Laboratory** | Labs, intervals and triggers for more frequent testing |
| **Imaging** | Imaging studies and when they're indicated |
| **Physical examination** | Exam elements to check at each visit |
| **Functional / surveys** | Validated instruments and assessments |
| **Notes** | Where sources disagree, special populations and open questions |
| **Footnotes** | The source for every recommendation, linked to the bibliography |

An index lists all conditions at a glance and by category. A master bibliography lists the federal agencies, professional societies, disease foundations and guideline documents cited to produce topthirty.

## The 30 conditions

Ordered by CCW prevalence rank (2022 data):

1. Hypertension
2. Hyperlipidemia
3. Rheumatoid arthritis / osteoarthritis
4. Benign prostatic hyperplasia
5. Diabetes mellitus (type 2)
6. Cataract
7. Ischemic heart disease
8. Anemia
9. Hypothyroidism
10. Depression / bipolar / mood disorders
11. Chronic kidney disease
12. Glaucoma
13. Atrial fibrillation and flutter
14. COPD
15. Heart failure
16. Osteoporosis
17. Prostate cancer
18. Non-Alzheimer's dementia
19. Breast cancer (female)
20. Asthma
21. Stroke / TIA
22. Alzheimer's disease
23. Parkinson's disease
24. Colorectal cancer
25. Acute myocardial infarction
26. Pneumonia (all-cause)
27. Lung cancer
28. Hip / pelvic fracture
29. Endometrial cancer
30. Urologic cancer (bladder and renal cell)

## How recommendations are synthesized

When several bodies issue overlapping recommendations, CMID follows this order of authority:

1. **CMS and federal agencies** (CMS, USPSTF, CDC, NIH/NHLBI/NIDDK/NCI), with **USPSTF specifically for screening intervals**
2. **Specialty professional societies** (AHA/ACC, ADA, ASN and others)
3. **Disease foundations** (NKF, ALA, Arthritis Foundation and others)

Two further rules apply:

- **Conflicts are flagged, never silently resolved.** The disagreement itself is often what a clinician needs to know. It's described in that condition's Notes.
- **When sources agree on an item but not on its interval, the more frequent interval wins.**

## Who it's for

- **Physicians, NPs and PAs** building or checking a chronic-care monitoring plan
- **Care managers and nurses** running chronic care management and recall programs
- **Practice administrators and quality leads** designing visit templates, standing orders and quality programs
- **Health-IT and EHR teams** configuring health maintenance rules and clinical decision support
- **Educators and trainees** learning how guidelines turn into a practical monitoring schedule

## Revision history

**Last revised: November 23, 2026** (previous build May 11, 2026).

All 30 monographs were re-checked against association guidelines, USPSTF statements, CMS coverage rules, CDC vaccine guidance and FDA labels published since the previous build. Superseded sources were replaced and footnoted. Changes were made only when the primary source confirmed them, and items confirmed only by secondary coverage were left unchanged and listed as open items.

The full audit trail is in [`revisions/2026-11/`](revisions/2026-11/):

- [`REVISION.md`](revisions/2026-11/REVISION.md): summary of what changed, sources replaced, errors fixed and open items
- `research/`: the source-by-source audit for each group of five conditions, with old text, new text and the source for every change
- `edits/`: the exact text edits applied, in machine-readable form

**Vaccine recommendations:** federal vaccine guidance is currently subject to change.  Check against CDC guidance.


## Important notes

- **Reference, not advice.** CMID is a practice planning and education resource. It does not replace clinical judgment, define the full scope of care for any patient, or generate patient-specific recommendations. Clinical decisions are the responsibility of the clinician.
- **Guidelines change.** Check the revision date above and the cited source before relying on a specific recommendation.

## Related references

Part of a set of open primary care references:

- **[CMID — Clinical Monitoring Intelligence Database](https://github.com/PatrickRutledge/topthirty)**: monitoring recommendations for the 30 CMS chronic conditions
- **[Chronic condition visit templates](https://github.com/PatrickRutledge/designed_visits)**: complete visit guides for the same 30 conditions
- **[Primary care screener reference](https://github.com/PatrickRutledge/screeners)**: validated screening instruments with billing and deployment protocols
- **[Care-plan workflow](https://github.com/PatrickRutledge/care_plan)**: care-plan processes anchored to CDA data
- **[Chronos Archive](https://github.com/PatrickRutledge/chronic_histories)**: synthetic patient records for training and testing


## Feedback and corrections

Found a superseded guideline, a broken source link or an error? [Open an issue](https://github.com/PatrickRutledge/topthirty/issues) with the condition, the item and the source for the correction.

## License

Content is licensed under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/): free for non-commercial use with attribution. For commercial use, contact [Aether Forge](https://aetherforge.us). Cited guidelines and source documents remain under their publishers' terms.

## Support

If CMID is useful to you, you can [support it on Buy Me a Coffee](https://buymeacoffee.com/patrickrutledge).

---

Built by [Patrick Rutledge](https://github.com/PatrickRutledge) · [Aether Forge](https://aetherforge.us)
