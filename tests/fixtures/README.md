# tests/fixtures/

Tiny synthetic files with the same names and columns as the real datasets.
A few dozen rows each, generated with a fixed seed. None of it is real data,
and none of it is big enough to train on; it exists so the tests can run in
under a minute without downloading anything.

| Folder | Mimics | Used by tracks |
|---|---|---|
| `phiusiil/` | `PhiUSIIL_Phishing_URL_Dataset.csv` (raw labels: 1 = legitimate) | 6 |

The other tracks' fixtures were removed, since this project is Track 6 only.

Don't edit these. If a test needs a different fixture, tell your TPM.
