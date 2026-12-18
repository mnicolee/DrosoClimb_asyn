# Thresholding - PD / asyn

Video-checked recordings used to set the `falsechambers` threshold.

**Rule in `NLCLIMB_asyn.py`:** for each of the three phases, count the fraction of tracked frames where X is a whole number, ignoring X = 0. Drop the chamber if any one phase is over **35%**.

Chambers dropped earlier by `removenans` are not counted below - they never reach `falsechambers`.

| recording | flies in (video) | empty chambers | chambers kept by code | real flies lost | empty chambers retained |
|---|---|---|---|---|---|
| `2026-09-08_15-41-24` | 10 | 7 | 10 | - | - |
| `2026-09-10_13-13-43` | 1 | 16 | 1 | - | - |
| `2026-09-10_14-03-28` | 2 | 15 | 2 | - | - |
| `2026-09-10_15-15-39` | 4 | 13 | 4 | - | - |
| `2026-09-11_11-07-09` | 10 | 7 | 10 | - | - |
| `2026-09-11_11-31-37` | 12 | 5 | 12 | - | - |
| **total** | **39** | **63** | **39** | **none** | **none** |

Each recording has 17 chambers. Chamber numbers are listed where flies were lost or empty chambers kept; `-` means none.
