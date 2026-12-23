---
pretty_name: Action–Anomaly Mapping Dataset (AAMD)
language:
- en
license: cc-by-4.0
tags:
- robotics
- self-driving-laboratories
- anomaly-detection
- active-observation
- causal-diagnosis
- multimodal
size_categories:
- 1K<n<10K
viewer: false
---

# Action–Anomaly Mapping Dataset (AAMD)

**What could have caused an observed anomaly, and what should a robot check next?** AAMD extends the [visual inspection dataset of Lin et al.](https://doi.org/10.1038/s41597-025-06060-y) with candidate upstream actions, expected observations and handling guidance for multi-robot silicone preparation.

Companion to **How a Self-Driving Laboratory Gets Experiments Back on Track by Tracing Anomalies Upstream**. [Paper project and code release plan](https://github.com/conquererYang/SDL-Causal-Recovery) · [Download this dataset](https://github.com/conquererYang/AAMD/archive/refs/heads/main.zip)

## Overview

| Component | Contents |
|---|---|
| Visual data | 1,671 numbered images and 2,788 image–text records: 1,005 normal, 1,783 anomalous |
| Workflow | 27 meta-steps; visual coverage described in the study as 11 checkpoints, 14 viewpoints and five anomaly classes |
| Diagnostic extension | 478 extended records covering 308 distinct image paths |
| Manuscript benchmark | 33 anomaly cases, 59 candidate propagation paths; zero to four paths per case |
| Evidence and handling | Candidate action–state chains, active observation targets, recoverability and handling recommendations |

**Candidate chains are testable diagnostic hypotheses, not verified causal ground truth.** Expected observation states are not robot measurements or trial logs. A separate injected path and independently collected evidence are needed for trial-level diagnostic evaluation.

| Expected state | Missing containers | Tipped container |
|:---:|:---:|:---:|
| ![Two containers](data/image/0032.jpg) | ![Missing containers](data/image/0009.jpg) | ![Tipped container](data/image/0024.jpg) |

Separate examples from step 4, not successive frames of one trial. Images: Lin (2025), CC BY 4.0.

## Files

```text
AAMD/
├── README.md
├── LICENSE
└── data/
    ├── image/                         # 0001.jpg–1671.jpg; original extra copies retained
    ├── metasteps_caption.json         # step1–step27 workflow context
    ├── glossary.json                  # object and viewpoint vocabulary
    └── annotation/
        ├── annotation_aamd_ext.json   # MAIN FILE: 2,788 visual records + optional diagnostic extension
        ├── paper_case_index.json      # derived mapping: manuscript Case01–Case33 → source records
        ├── landmark_aamd_ext.json     # 21 example landmarks and 10 location aliases; not exhaustive
        ├── records_fix_arm_final.json # earlier fixed-arm visual records, 746 rows
        ├── records_mobile_arm_final.json # earlier mobile-arm visual records, 2,042 rows
        └── release_validation.json    # verified counts and syntax-repair provenance
```

Use the main annotation array; **do not append** the two arm-specific files to it. `Image_Id` already begins with `data/image/` and must be resolved from the directory containing this README.

## Quick start

Download and extract the complete repository, then run this code from its root. Only the Python 3 standard library is required.

```python
import json
from pathlib import Path

root = Path('.')
ann = root / 'data' / 'annotation'
rows = json.loads((ann / 'annotation_aamd_ext.json').read_text(encoding='utf-8'))
index = json.loads((ann / 'paper_case_index.json').read_text(encoding='utf-8'))
case = next(c for c in index['cases'] if c['paper_case'] == 'Case01')
row = next(rows[i] for i in case['record_indices']
           if rows[i]['Image_Id'] == 'data/image/0009.jpg')
assert (root / row['Image_Id']).is_file()
print(row['Image_Id'], row['step'], row['phase'], row['Caption'])
for chain in row['annotation_aamd_ext']['candidate_root_chains']:
    print(chain['chain_id'])
    for target in chain['active_observation_targets']:
        print(target['evidence_type'], target['target_landmark'],
              target['expected_state_if_chain_holds'])
assert len(index['cases']) == 33
assert sum(c['candidate_count'] for c in index['cases']) == 59
assert all((root / r['Image_Id']).is_file() for r in rows)
```

For general iteration, use `row.get('annotation_aamd_ext')`: missing extensions do not imply a normal image or absence of an upstream cause.

## Annotation guide

| Layer | Main fields | Meaning |
|---|---|---|
| Workflow and inspection | `Image_Id`, `Stage_Description`, `step`, `phase`, `Operator`, `Obj`, `Start_Position`, `Dest_Position`, `Checktype`, `CheckDev`, `Detection_Location`, `Detection_Content`, `Views`, `Distance` | Action context and inspection configuration; `pre`/`post` refer to the named step |
| Visual annotation | `Anomaly_Label`, `Anomaly_Type`, `Anomaly_Label_Description`, `Caption`, `Grounding[]` | Observed label and regions; boxes use pixel coordinates `[xmin, ymin, xmax, ymax]` |
| Candidate causes | `annotation_aamd_ext.case_id`, `xm_predicate`, `candidate_root_chains[]` | Source case identifier, manifest state and competing explanations |
| Action–state chain | `candidate_root_chains[].chain_id`, `root_skill_chain[]` | Each chain element provides `L_step`, `root_skill_template` and `expected_intermediate` |
| Active evidence | `candidate_root_chains[].active_observation_targets[]` | `target_landmark`, `expected_state_if_chain_holds`, `evidence_type` such as `vision` or an action log |
| Handling | `recoverability`, `human_recovery_action`, `suggested_recovery_steps` | Optional fields inside the extension; recommendations, not executable robot controls |

The five anomalous `Anomaly_Type` values are `Missing`, `Inoperable Object`, `Transformer Failure`, `Unfulfilled Object` and `Environmental Disturbance`; original spelling is preserved. Normal records use `null`. Expected states are often strings: do not interpret `"false"` with Python `bool()`.

## Study cases and source identifiers

| Candidate paths per case | Cases | Paths |
|---:|---:|---:|
| 0 | 5 | 0 |
| 1 | 14 | 14 |
| 2 | 2 | 4 |
| 3 | 7 | 21 |
| 4 | 5 | 20 |
| **Total** | **33** | **59** |

- `paper_case_index.json` maps the manuscript cases to zero-based indices in the supplied main array. It was derived from the manuscript and the author's annotation notes; source identifiers are unchanged.
- The source uses `CASE_02_...TIPPED...` for the tipped-container samples `0024.jpg`–`0031.jpg`; the manuscript and annotation notes identify these as **Case03**. The index records this explicitly.
- Cases 07–10 and 16 have no upstream propagation path in the study. Source `C0` handling entries are not counted as propagation paths. A missing extension, an empty chain array and a zero-path study case are distinct conditions.
- The full file has **38 distinct source case identifiers** and includes later inspection contexts. The study index covers 328 records; the other 150 extended records remain available and are listed separately. Cases 21, 25 and 33 correspond to steps 13, 14 and 19.
- Literal `target_landmark` strings total 99 in the full file and 94 across the indexed propagation paths. These are not a curated ontology count and must not be substituted for the manuscript's landmark-type definition. Neither `len(root_skill_chain)` nor the number of observation targets defines maximum causal path length (MCPL).

## Release integrity and limitations

All supplied visual and diagnostic records are retained. The 1,671 numbered images are accompanied by two original extra copies of `1650.jpg`; they are not additional samples. All image bytes are unchanged. The supplied main annotation required **42 local syntax repairs** (punctuation and redundant braces), recorded in `release_validation.json`; diagnostic values and record order were not rewritten. Glossary comments were removed to make valid JSON, and the landmark text notes were structured as JSON.

No official train/test split is supplied. Keep identical images in the same split, and consider grouping related views/cases to prevent leakage. The main array includes a repeated record at zero-based indices 8 and 222. This dataset release **does not include simulator code, hidden injection traces, physical-trial logs or figure/table source data**; see the [release plan](https://github.com/conquererYang/SDL-Causal-Recovery#release-plan).

## Attribution and reuse

Data licence: [CC BY 4.0](LICENSE). Original visual data: Shiwei Lin, [*sdls anomaly detect*, version 2](https://doi.org/10.6084/m9.figshare.29234663.v2) (2025). Related publication: Lin, S. et al. [*A Visual Dataset for Anomaly Detection in Self-Driving Laboratories*](https://doi.org/10.1038/s41597-025-06060-y). Scientific Data **12**, 1787 (2025).

AAMD adds candidate diagnostic chains, expected observations and handling annotations. Please credit both the original visual dataset and the AAMD work. The companion manuscript is by Yang Yang, Jiankun Yang, Haibo Lu, Huaping Liu and Wen Gao; no publication DOI is assigned here.
