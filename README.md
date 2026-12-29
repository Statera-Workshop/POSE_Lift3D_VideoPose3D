# POSE_Lift3D_VideoPose3D

**PAI-SG Phase 11 `VideoPose3D` - first-pass (S) check passed: it runs and does better than a simple reference on simple data**

Part of the Physical AI Spider Grid (PAI-SG) of the Statera Working Group. **S level**: one fixed setting, no tuning, judged on seed 777, small controlled data. It is not a benchmark and not evidence for a robot, a Jetson or a driving stack.

## Status

| item | function (Taxonomy) | learning paradigm | evidence_level | S verdict (seed 777) | value (seed 777) | seeds passed |
|---|---|---|---|---|---|---|
| VideoPose3D | `perception.pose_keypoint` | supervised | from_scratch, S budget | pass | 0.536 | 5 / 5 |

## Method

Dilated temporal convolutions (supervised part only). Reference: the mean 3D pose; minimum 0.30.

This is a **light re-implementation of the core idea** written for this check (small network, short schedule), not the authors' code and not a reproduction of the paper's numbers.

Paper: Pavllo et al., 3D human pose estimation in video with temporal convolutions and semi-supervised training, CVPR 2019

## Results

Data: SYNTHETIC 3D joint-angle sequences seen by a pinhole camera: 9 noisy 2D frames to the root-relative 3D pose of the centre frame; 8,192 fixed test sequences. No motion-capture data.

Value: skill = 1 - MPJPE / MPJPE of the mean pose.

| seed | run | value | reference | minimum | loss first 10 % -> last 10 % | S verdict |
|---|---|---|---|---|---|---|
| 777 | `po_videopose3d` | 0.536 | 0.000 | 0.300 | 0.185 -> 0.107 | pass |
| 778 | `po_videopose3d_s778` | 0.536 | 0.000 | 0.300 | 0.186 -> 0.107 | pass |
| 779 | `po_videopose3d_s779` | 0.537 | 0.000 | 0.300 | 0.186 -> 0.107 | pass |
| 780 | `po_videopose3d_s780` | 0.536 | 0.000 | 0.300 | 0.185 -> 0.107 | pass |
| 781 | `po_videopose3d_s781` | 0.535 | 0.000 | 0.300 | 0.186 -> 0.107 | pass |

All 5 finished seeds: mean 0.536, range 0.535 - 0.537 (failed runs included).

![training loss](curve.png)

<details><summary>Details of the seed-777 run</summary>

| key | value |
|---|---|
| params | 1151527 |
| bs | 256 |
| train_min | 0.4 |
| mpjpe_m | 0.1012 |
| mpjpe_mean_pose_m | 0.218 |
| peak_vram_gb | 0.07 |

</details>

Synthetic figures only: this says nothing about accuracy on real people (COCO, MPII, Human3.6M).

S rule: completed; mean training loss of the last 10 % of the steps <= 0.8 x the first 10 %; value >= minimum. All limits were fixed before the runs.

## Weights

Release v1.0: `po_videopose3d_model.pth` (4.6 MB), SHA-256 `5f6bcac86d6b760916e8920166f4fff8cae9b65298af97f578f4268875ddddd3`.

## Reproduce

```bash
export P2_ROOT=$PWD/work && mkdir -p $P2_ROOT/datasets   # put the data named above in $P2_ROOT/datasets
cd code
P2_SEED=777 python p11_pose.py --model videopose3d --name po_videopose3d
python s_table.py
```

Environment: RTX 4070 Laptop 8 GB, Ubuntu, PyTorch 2.5.1 + CUDA 12.4. Code license: MIT.
