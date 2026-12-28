# UNSUP_Density_NeuralSplineFlow

<!-- registry:begin (Physical AI Model Taxonomy & Registry v1.3, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `content_generation.image_generation` |
| Learning paradigm (method) | unsupervised |
| weights_origin | workshop (trained here) |
| evidence_level | smoke |
| S verdict | **pass**, seed repeats 4/4 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 3).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | trained here (short fixed budget) |
| Data | Crop36 (16 px) |
| Verdict | **pass** - converged, below the independent-Gaussian reference |
| Metric | test NLL (nats / dim, 16 x 16 dequantised) = **-2.7561** (reference: chance / trivial baseline = 0.0891) |
| Training loss, first 10 % → last 10 % | -1.86053 → -2.87289 |
| Compute | 0.012 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 4/4 pass |

![training loss](results/curve.png)

## Notes

Neural Spline Flow (Durkan et al. 2019) coupling: 6 rational-quadratic spline coupling layers (8 bins, tail bound 4, linear tails), alternating checkerboard masks, MLP 512; 4000 steps; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/b8.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/b8.py --model nsf
python - <<'EOF'
import json; print(json.load(open("runs/unsb_nsf/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
