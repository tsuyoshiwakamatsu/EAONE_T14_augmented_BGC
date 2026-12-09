## EAONE Task 1.4 augmented BGC profiles inter-comparisons

### Schedule
- D1.4 report internal deadline: 2027-03-31
- D1.4 report submission deadline: 2027-04-30

### Settings

- Depth range: 0-300m
- Time range:
    - Norwegian Sea: 01/01/2024-12/31/2025
    - Mediterranean Sea: 10/01/2023-09/30/2025
- Parameters:
    - CPHL
    - BBP700
- Target Argo floats:  
    - Norwegian Sea:
        - O2 Argo: 3902114, 6903582
        - BGC Argo: 1902698, 1902602
    - Mediterranean Sea:
        - O2 Argo: 5906993, 3902500
        - BGC Argo: 1902605, 2903797
- Metrics: RMSD, Bias, Correlation
- Augmented BGC data file format: netCDF

### Task summary

- CNRS: Reprocess SOCA along Argo floats in
     - Norwegian Sea: 1902698, 1902602, 3902114, 6903582
     - Mediterranean Sea: 1902605, 2903797, 5906993, 3902500
     - Provide SOCA algorithm reference
     - Provide augmented BGC profiles
- NERSC: Reprocess SubMAPP along Argo floats in
     - Norwegian Sea: 1902698, 1902602, 3902114, 6903582
     - Conduct inter-comparison analysis
     - Provide SubMAPP algorithm reference
     - Provide augmented BGC profiles
     - Convert augmented BGC profiles to netcdf files (published on Zenodo as supplements to T1.4d-e report)
- OGS: Provide ML-based data along Argo floats in  
     - Norwegian Sea: 3902114, 6903582
     - Mediterranean Sea: 5906993, 3902500
     - (If possible) Reprocessing along 1902698, 1902602, 1902605, 2903797
     - Provide CNN algorithm reference
     - Provide augmented BGC profiles
 
### Argo float selection

**Note:** See [notebook](https://github.com/tsuyoshiwakamatsu/EAONE_T14_augmented_BGC/blob/main/note/WP1_Argo_selection.ipynb) for further detail.

#### Norwegian Sea

| WMO | Type | TEMP | PSAL | DOX2 | CPHL | BBP700 | Operation Period | SOCA | OGS | SubMAPP |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|---|
| [1902698](https://fleetmonitoring.euro-argo.eu/float/1902698) | BGC | ✓ | ✓ | ✓ | ✓ | ✓ | 2024-06-09 – 2026-08-23 | ● |(✓)| ○ |
| [1902602](https://fleetmonitoring.euro-argo.eu/float/1902602) | BGC | ✓ | ✓ | ✓ | ✓ | ✓ | 2023-05-25 – current | ● |(✓)| ○ |
| [3902114](https://fleetmonitoring.euro-argo.eu/float/3902114) | O2  | ✓ | ✓ | ✓ |   |   | 2021-07-07 – current | ● | ✓ | ○ |
| [6903582](https://fleetmonitoring.euro-argo.eu/float/6903582) | O2  | ✓ | ✓ | ✓ |   |   | 2021-05-01 – current | ● | ✓ | ○ |

**Note:** ✓ Available parameters; ● SOCA reprocessing ; ○ SubMAPP reprocessing ; (✓) OGS potential reprocessing

<img src="figs/float_selection_nor.png" alt="Argo Floats in Norwegian Sea" width="90%">

#### Mediterranean Sea

| WMO | Type | TEMP | PSAL | DOX2 | CPHL | BBP700 | Operation Period | SOCA | OGS | SubMAPP |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|---|
| [1902605](https://fleetmonitoring.euro-argo.eu/float/1902605) | BGC | ✓ | ✓ | ✓ | ✓ | ✓ | 2023-11-20 – current | ● |(✓)|   |
| [2903797](https://fleetmonitoring.euro-argo.eu/float/2903797) | BGC | ✓ | ✓ | ✓ | ✓ | ✓ | 2021-07-08 – 2024-12-25 | ● |(✓)|   |
| [5906993](https://fleetmonitoring.euro-argo.eu/float/5906993) | O2  | ✓ | ✓ | ✓ |   |   | 2023-11-26 – current | ● | ✓ |   |
| [3902500](https://fleetmonitoring.euro-argo.eu/float/3902500) | O2  | ✓ | ✓ | ✓ |   |   | 2023-05-05 – 2026-10-22 | ● | ✓ |   |

**Note:** ✓ Available parameters; ● SOCA reprocessing ; ○ SubMAPP reprocessing ; (✓) OGS potential reprocessing

<img src="figs/float_selection_med.png" alt="Argo Floats in Mediterranean Sea" width="90%">

### Inter-comparison matrix

#### Norwegian Sea O2 Argo (3902114, 6903582)

| Package | vs SOCA | vs OGS | vs SubMAPP | vs BGC Argo |
|---|:---:|:---:|:---:|---|
| SOCA     |     |  ●  | ●  | |
| OGS      |  ✓ |     |  ✓  | |
| SubMAPP  |  ○  |  ○  |     | |
| BGC Argo |     |     |     | | 

**Note:** ● SOCA reprocessing ; ○ SubMAPP reprocessing ; ✓ Existing Product

#### Norwegian Sea BGC Argo (3902114, 6903582)

| Package | vs SOCA | vs OGS | vs SubMAPP | vs BGC Argo |
|---|:---:|:---:|:---:|---|
| SOCA     |     |  ●  |  ● | ● |
| OGS      |  ✓  |     | ✓  |(✓)|
| SubMAPP  |  ○ |  ○ |     | ○ |
| BGC Argo |  ✓  |  ✓  |  ✓ |   | 

**Note:** ● SOCA reprocessing ; ○ SubMAPP reprocessing ; ✓ Existing Product; (✓) OGS potential reprocessing

#### Mediterranean Sea O2 Argo (5906993, 3902500)

| Package | vs SOCA | vs OGS | vs SubMAPP | vs BGC Argo |
|---|:---:|:---:|:---:|---|
| SOCA     |     |  ●  |    |   |
| OGS      |  ✓  |     |    |   |
| SubMAPP  |    |    |     |   |
| BGC Argo |     |     |     | | 

**Note:** ● SOCA reprocessing ; ○ SubMAPP reprocessing ; ✓ Existing Product

#### Mediterranean Sea BGC Argo (1902605, 2903797)

| Package | vs SOCA | vs OGS | vs SubMAPP | vs BGC Argo |
|---|:---:|:---:|:---:|---|
| SOCA     |     |  ●  |    | ● |
| OGS      |  ✓  |     |    |(✓)|
| SubMAPP  |    |    |     |  |
| BGC Argo |  ✓  |    |    |   | 

**Note:** ● SOCA reprocessing ; ○ SubMAPP reprocessing ; ✓ Existing Product; (✓) OGS potential reprocessing

