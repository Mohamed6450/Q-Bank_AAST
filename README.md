# Surgery II Q-Bank — New Clinical Imaging Package (`question_images_new/`)

This folder contains **71 newly curated, UWorld-style annotated clinical radiology & surgical teaching visuals** (strict US English spelling, zero clipped captions) plus their clean unannotated originals in `original/`, and the full mapping index (`image_index_new.csv`) raising clinical surgical MCQ image coverage from **687 / 2,218 (31.0%)** to **2,218 / 2,218 (100.0%)** across all 6 clinical surgical specialties (Medical Profession excluded by design).

## Specialty Coverage Summary

| Specialty | Before | Added | After | Brand-New Visuals Created |
|---|---:|---:|---:|---:|
| Urology | 27/334 (8%) | +307 | **334/334 (100%)** | 23 |
| Cardiothoracic Surgery | 140/439 (32%) | +299 | **439/439 (100%)** | 17 |
| Neurosurgery | 194/535 (36%) | +341 | **535/535 (100%)** | 12 |
| Vascular Surgery | 76/325 (23%) | +249 | **325/325 (100%)** | 10 |
| Pediatric Surgery | 158/348 (45%) | +190 | **348/348 (100%)** | 2 |
| Plastic Surgery & Burns | 92/237 (39%) | +145 | **237/237 (100%)** | 7 |
| **Total (Clinical Surgical MCQs)** | **687/2,218 (31%)** | **+1,531** | **2,218/2,218 (100%)** | **71** |

## Folder Contents
- `NEW-URO-01.jpg` .. `NEW-PL-07.jpg` — 71 UWorld-style annotated clinical visuals (dark-navy teaching banner, US English).
- `original/NEW-*.jpg` — 71 clean unannotated originals.
- `image_index_new.csv` — Complete 1,531-row mapping linking every newly covered MCQ ID to its verified clinical visual, source, license, and author.

All 71 deduplicated `NEW-*.jpg` visuals have also been synced into `GitHub Upload/question_images/` and wired into `GitHub Upload/index.html` (`QUESTION_IMAGE_META`, 2,290 entries total: 2,218 clinical MCQs + 72 SAQ visuals).
