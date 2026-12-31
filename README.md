# weft-knit-sim

A yarn-level simulator of weft-knitted cotton fabric, with a web page. From a knit / purl stitch matrix, the yarn count, twist and
stitch density it builds the yarn mesh, relaxes it into its 3-D shape and pulls it until the first yarn breaks. It reports Poisson's
ratio (how much the fabric narrows or widens when pulled; negative means it widens, called auxetic).

Final-year textile technology project. Software only: no fabric was made to check the examples below.
Logic and structure handled by me, code handled by Claude Opus 5.5 & 5.6

## Run it

Tested on Windows with Python 3.14.

```powershell
python -m venv venv
venv\Scripts\pip install -r requirements.txt
cd webui
..\venv\Scripts\python -m uvicorn main:app --port 8080
```

Open http://127.0.0.1:8080/sim.

- **+ New** builds a model from a stitch matrix (`1` = knit, `2` = purl, rows separated by `/`, first row = bottom course). This takes a few minutes.
- **Simulate** folds and relaxes it. **Uniaxial Test** and **Biaxial Test** pull it.
- **Strain graphs** shows force, strain and Poisson's ratio. **Loop length**, **Strain** and **Yarn strain** colour the mesh.

Simulations are heavy. The page sends them to [Kaggle](https://www.kaggle.com) by default. Put your own token in a `.env` file in
this folder (never commit it):

```
KAGGLE_USERNAME=your-name
KAGGLE_KEY=your-token
```

"This PC (CPU)" in **Run on** runs them locally instead, which can take hours.

## Examples included

| Fabric | What is there |
|---|---|
| Single jersey, 12 x 12 | relaxed mesh, course and wale pulls, biaxial pull |
| 1 x 1 rib, 12 x 12 | relaxed mesh, course and wale pulls, biaxial pull |
| Pattern 1 (shifted knit / purl blocks), 40 wales x 36 courses | relaxed (folded) mesh only, no pull |

All use a Ne 10 cotton yarn at 22 courses and 16 wales per inch.

Fitted Poisson's ratio at the first yarn break, beside the cotton measurements of Singal et al. (2024):

| Fabric | along the courses | along the wales |
|---|---|---|
| Single jersey | 0.54 (measured 0.42) | 0.41 (measured 0.41) |
| 1 x 1 rib | 0.48 (measured 0.21) | 0.35 (measured 0.29) |

## Limits

- The model is **not validated** for strength, and the wale forces are lower bounds or not fully settled.
- Over eight such comparisons (with garter and seed stitch too) the model is no closer to the measurements than one constant value.
- A 12 x 12 piece is small and curls strongly, so its width under load cannot be compared with a real strip.
- Poisson's ratio is negative while a curled or folded piece is still opening, jersey included. Do not read that part alone as
  an auxetic fabric. Compare with jersey of the same size, yarn and test.

## How it works

1. `scripts/yarn_model/build_knit.py`: yarn centrelines from the unit cells of Wadekar et al. (2020); yarn radius and contact after Neckar.
2. `scripts/shell_model/shell_sim.py`: a thin shell with each stitch's curvature (Niu, Dion and Kamien) gives the folding path.
3. `scripts/shell_derived_target/shell_fold.py`: the yarn mesh follows that path, then relaxes freely (stretch, bending, contact, friction 0.5).
4. `scripts/yarn_model/stretch_test.py`: rigid bars on the end rows pull the piece in steps to the first yarn break.

## Sources

- Comparison curves in `data/benchmarks/`: Singal K. et al. (2024), *Nature Communications* 15, 2622, raw data from
  [sabetta/stitch-by-stitch](https://github.com/sabetta/stitch-by-stitch) (MIT). The other files name their own source in their first lines.
- [three.js](https://threejs.org) is included in `webui/vendor/` under its own licence (`webui/vendor/three-LICENSE`).

## Licence

MIT, see [LICENSE](LICENSE).
