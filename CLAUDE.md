# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

`pyuwbcalib` — Python library accompanying "Calibration and Uncertainty Characterization for Ultra-Wideband Two-Way-Ranging Measurements" (Shalaby, Cossette, Forbes, Le Ny, ICRA 2023). It calibrates DW1000 UWB tags ranging with double-sided TWR (DS-TWR) against motion-capture ground truth:

1. **Antenna delays** per tag via robust least squares (`scipy.optimize.least_squares`, Cauchy loss by default, `f_scale=0.1`), with the DS-TWR clock-skew gain `K = del_t3/del_t4` in the A matrix.
2. **Power-correlated bias**: spline of range bias vs lifted average first-path power `Psi(x)=10^((x+82)/10)` (outlier rejection by a first spline fit, threshold 0.3 m).
3. **Power-correlated variance**: spline (k=4) of the rolling (window 25) std of the bias vs lifted power.

Pure Python; no tests, no CI. `deprecated/` holds older scripts with an outdated API (do not use). `docs/` is a Sphinx skeleton.

## Architecture

```
pyuwbcalib/machine.py      Machine (config parsing), RosMachine (reads pose/UWB/passive topics from a rosbag with bagpy -> pandas), CsvMachine (TODO, broken)
pyuwbcalib/postprocess.py  PostProcess(machines, anchors={}): merge all machines' TWR rows, interpolate mocap poses to UWB times,
                           gt_range/bias, clock unwrapping, intervals del_t1..4; matches passive-listening rows (slow O(n^2) apply)
pyuwbcalib/uwbcalibrate.py UwbCalibrate(data, rm_static): calibrate_antennas(loss, inplace), fit_power_model(inplace), save_calib_results;
                           ApplyCalibration.{antenna_delays, power, *_passive} static methods to apply saved results to new data
pyuwbcalib/utils.py        save/load (pickle), merge_calib_results, read_anchor_positions, compute_range_meas, get_bias
config/*.config            ConfigParser (ExtendedInterpolation) files: PARAMS, POSE/UWB_PATH, MACHINES, TAGS, MOMENT_ARMS, topics, message field maps
scripts/                   extract_data.py (bags -> data.pickle), calibration.py, apply_calibration.py, calibration_w_anchors.py (hard-coded author paths)
```

- Calibration results are a dict `{'delays': {tag_id: ns}, 'bias_spl': UnivariateSpline, 'std_spl': UnivariateSpline}` pickled.
- `UWB_MESSAGE` / `LISTENING_MESSAGE` map internal names (keys) to bag field names (values); a key already present as a column is left alone.
- `PostProcess._process_data` always calls `_match_uwb_data`, so `passive_listening = True` and a passive topic are effectively required.
- `fit_power_model` uses `DataFrame.fillna(method=...)` (removed in pandas 3; deprecated in 2.1) -> pin pandas < 2.2.
- Dependencies: `bagpy`, `pymlg` (git, builds a pybind11 C++ extension: needs a compiler), numpy, pandas, scipy, matplotlib, seaborn.

## Data

The paper's 2022 training/testing bags are not public. The authors' later public MILUV dataset (figshare+, DOI 10.25452/figshare.plus.28386041, CC BY 4.0, no account) contains `uwb_calib.zip` (13 GB) with sessions `bias_calibration_tags0/1` (3 IFO-S quadcopters x 2 tags, same moment arms as the paper, tag IDs 10/11, 20/21, 30/31) and `bias_calibration_anchors0/1`, plus the authors' `uwb_calib_results.pickle` per session.

## Docker (replication)

```bash
docker build --progress=plain -t osrr/decargroup__uwb_calibration:demo .
# fetch only the needed sessions (HTTP range requests into the zip, CRC-checked), ~7.4 GB of bags
docker run --rm -u $(id -u):$(id -g) -v /path/data:/data osrr/decargroup__uwb_calibration:demo \
    python3 /opt/demo/fetch_miluv_uwb_calib.py /data bias_calibration_tags0 bias_calibration_tags1
# demo: calibrate on tags0 (L2 baseline + Cauchy), compare with authors' pickle, test on tags1, EKF downstream
docker run --rm --name osrr_uwbcalib -u $(id -u):$(id -g) -v /path/data:/data osrr/decargroup__uwb_calibration:demo
```

- `docker/run_demo.py` generates the MILUV config, caches the `PostProcess` object as `<session>/pyuwbcalib_data.pickle`, writes figures to `/data/demo_output/`, and ends with `[demo] RESULT: PASS|FAIL`.
- The EKF in `run_demo.py` is a re-implementation of the paper's Sec. V-B estimator (the repo only has an outdated version in `deprecated/position_estimator.py`).
- bagpy writes per-topic CSVs into a folder next to each bag, so the data mount must be writable.
- CPU only; no ROS installation needed.

<!-- osrr-prebuilt-image -->
- Prebuilt image (instead of building): the fork's GitHub Actions workflow (`.github/workflows/osrr-docker.yml`)
  builds this Dockerfile on every push to `osrr-replication` and publishes it as a public package (linux/amd64):
  `docker pull ghcr.io/opensourceroboticsrepos/decargroup__uwb_calibration:demo`
  `docker tag ghcr.io/opensourceroboticsrepos/decargroup__uwb_calibration:demo osrr/decargroup__uwb_calibration:demo`
  then use the same `docker run` command as above. The demo itself still runs locally (data/GPU as noted above).
