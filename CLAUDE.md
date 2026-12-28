# CLAUDE.md

## What this is
Code of "Learning Orientation Distributions for Object Pose Estimation" (Okorn, Xu, Hebert, Held, IROS 2020).
Given features of a pose estimator (DenseFusion or PoseCNN), networks predict a distribution over SO(3):
an isotropic or full Bingham around the estimate, or a histogram over 3885 grid rotations obtained by
comparing the image features with features of rendered views (learned comparison).

## Layout
- `src/se3_distributions/models/`: `bingham_networks.py` (IsoBingham, DuelBingham), `compare_networks.py` (SigmoidCompareNet)
- `src/se3_distributions/losses/`: `bingham_loss.py` (likelihood classes), `loglik_loss.py` (`evaluateFeature`)
- `src/se3_distributions/utils/evaluation_utils.py`: DenseFusion forward pass with features
- `src/se3_distributions/training/`, `training_scripts/`: training (not used here)
- `notebooks/`: the authors' usage examples, followed by `docker/evaluate.py`
- Other forks needed: r-pad/{quat_math, object_pose_utils, DenseFusion, bingham} (pinned in the Dockerfile)

## Docker (replication files)
- `Dockerfile`: Python 3.7, PyTorch 1.7.1 (CUDA 11.0 build)
- `docker/fetch_data.py <data>`: public downloads by HTTP ranges (about 3 GB), standard library only
- `docker/prepare.py`: BOP copy of the YCB-Video key frames -> the authors' data set layout and object frames
- `docker/evaluate.py`: steps `features`, `pose_check`, `likelihood`, `report` (Tables I and II, DenseFusion rows)
- `DATA=<data> bash docker/run_demo.sh`: everything; needs an NVIDIA GPU (`.cuda()` is hard-coded upstream), about 1 h

PoseCNN rows are not covered: the PoseCNN checkpoint that makes the features is no longer online.
