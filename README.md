# FUSION_CamLiDAR_DeepInteraction

<!-- registry:begin (Physical AI Model Taxonomy & Registry v2.1, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `perception.detection` |
| Learning paradigm (method) | supervised |
| weights_origin | workshop (trained here) |
| evidence_level | smoke |
| S verdict | **pass**, seed repeats 2/2 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 4).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | trained here (short fixed budget) |
| Data | KITTI object images + LiDAR scans |
| Verdict | **pass** - converged, above the wrong-frame reference |
| Metric | val mAP (3 classes, centre distance < 1 m) = **0.8741** (reference: chance / trivial baseline = 0.0002) |
| Training loss, first 10 % → last 10 % | 2.23382 → 0.71482 |
| Compute | 0.165 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 2/2 pass |

![training loss](results/curve.png)

## Notes

DeepInteraction (Yang et al. 2022): both sensors keep their own representation and exchange features in both directions, the decoder alternates between them; class AP [0.953, 0.829, 0.84]; with the image of another frame 0.1751; 10000 steps, batch 8; LiDAR only, same steps 0.8365 [0.935, 0.807, 0.768] (information, not part of the verdict); peak VRAM 2.6 GiB; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/fusq4.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/fusq4.py --model deepinteraction
python - <<'EOF'
import json; print(json.load(open("runs/fus4_deepinteraction/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
