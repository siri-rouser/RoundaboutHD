# RoundaboutHD:High-Resolution Real-World Urban Environment Benchmark for Multi-Camera Vehicle Tracking

[![Paper](http://img.shields.io/badge/paper-arXiv%3A2507.08729-B31B1B.svg)](https://arxiv.org/abs/2507.08729)

**News(30/09/2025):**

This paper is currently under reviewing by Journal of Intelligent Transportation Systems.
 
 ---

**RoundaboutHD** is a comprehensive, high-resolution multi-camera vehicle tracking (MCVT) dataset captured in a real-world roundabout scenario. It is designed to support the development and benchmarking of object detection, single-camera tracking (SCT), and multi-camera vehicle tracking (MCVT) algorithms in urban environments with nonlinear motion and frequent occlusions.

<p align="center">
    <img src="https://huggingface.co/datasets/yl4300/RoundaboutHD/resolve/main/layout.jpg" alt="RoundaboutHD Example" width="400"/>
</p>


## Dataset Access

(24/07/2025) The dataset is now available on Hugging Face[![dataset](https://img.shields.io/badge/dataset-HuggingFace-ffcc00.svg)](https://huggingface.co/datasets/yl4300/RoundaboutHD).

(07/08/2025) The dataset is now available on [University of Bath Research Data Archive](https://researchdata.bath.ac.uk/1574/).

This repository hosts the documentation. Download and extract `RoundaboutHD.zip` from [Hugging Face](https://huggingface.co/datasets/yl4300/RoundaboutHD/tree/main) for the dataset files.

---

## Dataset Description

RoundaboutHD provides **40 minutes of fully annotated video footage** recorded from **4 non-overlapping 4K cameras at 15 FPS**. Each camera covers 10 minutes of traffic under various conditions: normal, light, and heavy traffic. The roundabout layout introduces significant challenges such as:

- **Nonlinear vehicle trajectories**
- **Frequent occlusions** due to infrastructure (e.g., a central statue)
- **Multiple exits and intersections** between cameras

This makes RoundaboutHD a challenging yet realistic benchmark for evaluating vehicle tracking performance in smart city applications.

---

## Dataset Contents

The tree shows the local layout with the full dataset present.

```
RoundaboutHD/
├── imagesc001/  # Same structure for cameras 2–4, with camera-specific filenames
│   ├── detection/
│   │   ├── labels_GT.zip
│   │   ├── labels_test.zip
│   │   └── labels_xy.zip
│   ├── SCT/
│   │   └── SCT_GT.txt
│   ├── geo-mapping/
│   │   ├── cam01.yaml
│   │   ├── cam01_fitted_cam.json
│   │   ├── cam01_info.png
│   │   ├── cam01_topview.jpg
│   │   └── cam01_trace.png
│   └── video.mp4
├── imagesc002/
├── imagesc003/
├── imagesc004/
├── RoundaboutHD_Reid_subset/
│   ├── query_images/
│   ├── test_images/
│   └── train_images/
├── Multi_CAM_Ground_Turth.txt
├── Vehicle_statistic.xlsx
├── final_redict.json  # Generated SCT-to-MCVT ID mapping
└── layout.jpg
```

ReID filenames use `{track_id:04d}_cam{camera_id:02d}_{frame_index:06d}.jpg`, where `frame_index` is zero-based. See [README.txt](README.txt) for descriptions of the detection archives and vehicle workbook.

### SCT-to-MCVT ID mapping

`final_redict.json` is generated alongside `Multi_CAM_Ground_Turth.txt`. Look up the camera ID and then the local track ID, both as string keys. Each entry gives `ori_id`, the track ID in that camera's `SCT_GT.txt`, and `new_id`, the global vehicle ID used as `obj_id` in the MCVT ground truth. Tracks that belong to the same linked vehicle share a `new_id`. The mapping covers tracks with cross-camera links.

For example, `mapping["1"]["14"]` is `{"ori_id": 14, "new_id": 1}`. Camera 1's SCT track 14 maps to MCVT vehicle 1.

### Camera calibration

Each camera's `geo-mapping/` directory contains the fitting configuration (`cam0X.yaml`), fitted parameters (`cam0X_fitted_cam.json`), and diagnostic, top-view, and trace images. The YAML stores the pixel and GPS coordinates under `landmarks`.

To refit camera 1, extract a full-resolution still and run the fitting tool from the dataset root. This example assumes the labelling tool is checked out next to `RoundaboutHD` and its dependencies are installed.

```bash
ffmpeg -i imagesc001/video.mp4 -frames:v 1 -update 1 imagesc001/geo-mapping/cam01_frame.jpg
python ../multi_camera_tracking_labelling_tool/geo-mapping/autocameratransform.py \
  imagesc001/geo-mapping/cam01.yaml --camera-name cam01
```

If you use a different still, set `image_path` in the YAML to its path. Relative paths resolve from the directory where you run the command.

---

## Evaluation

The evaluation scripts are available in the [Multi-Camera Tracking Labelling Tool](https://github.com/siri-rouser/multi_camera_tracking_labelling_tool.git).

### Multi-Camera Tracking Evaluation

Use the following command:

```bash
python eval_label.py <ground_truth_file> <prediction_file>
```

Each line in the prediction/ground-truth file should follow this format:

```
<camera_id> <obj_id> <frame_id> <xmin> <ymin> <width> <height> <xworld> <yworld>
```

- `camera_id` is an integer from 1 to 4.
- `obj_id` is a positive vehicle ID shared across cameras.
- `frame_id` is one-based within each camera. Frame `1` is the first video frame.
- `xmin`, `ymin`, `width`, and `height` give the top-left corner and dimensions in pixels.
- `xworld` and `yworld` are world-coordinate fields ignored by the evaluator. Use `-1 -1` as placeholders, as in the shipped ground truth.

### Single-Camera Tracking Evaluation

Use the following command:

```bash
python eval_sct.py <prediction_file> <ground_truth_file>
```

Use this format for predictions and `SCT_GT.txt` labels.

```
<frame_id> <track_id> <xmin> <ymin> <xmax> <ymax> <class_id>
```

Frame numbers are one-based. Track IDs are local to each camera. Bounding boxes use the top-left and bottom-right corners in pixels. The SCT evaluator ignores `class_id`.

### Object Detection Evaluation
Use the following command:

```bash
python eval_det.py <prediction_directory> <ground_truth_directory>
```

Pass the directories that directly contain the per-frame `.txt` files. The filenames use a zero-based index, from `img000000.txt` for the first frame to `img008999.txt` for the last. For example, `img000000.txt` corresponds to tracking frame `1`.

Each row uses pixel coordinates for the top-left and bottom-right corners.

```
<class_id> <xmin> <ymin> <xmax> <ymax> [confidence]
```

The evaluator ignores the COCO class ID and any ground-truth confidence values. It ranks predictions by confidence, using `1.0` when the field is omitted.

---
## Baseline

We evaluate our dataset using **ELECTRICITY** [1], a general and reproducible MCVT method. We set the **distance threshold** to **12** and apply a **hard removal distance** of **80**. Static vehicle trajectories are removed. We also report two additional baselines: **AIC21-MCVT** [2] and **AIC22-MCVT** [3] by using their default parameters. The results are shown below:

| Method        | IDF1  | IDP   | IDR   |
|---------------|-------|-------|-------|
| ELECTRICITY   | 28.98 | 29.00 | 28.95 |
| AIC21-MCVT    | 36.64 | 36.28 | 37.00 |
| AIC22-MCVT    | 45.24 | 37.05 | 58.07 |

Scores are percentages computed with `eval_label.py` against `Multi_CAM_Ground_Turth.txt`. ELECTRICITY frame IDs were shifted by one to match the ground-truth frame numbering.

---

## Citation

If you use **RoundaboutHD** in your research, please cite:

```
@misc{lin2025roundabouthdhighresolutionrealworldurban,
      title={RoundaboutHD: High-Resolution Real-World Urban Environment Benchmark for Multi-Camera Vehicle Tracking}, 
      author={Yuqiang Lin and Sam Lockyer and Mingxuan Sui and Li Gan and Florian Stanek and Markus Zarbock and Wenbin Li and Adrian Evans and Nic Zhang},
      year={2025},
      eprint={2507.08729},
      archivePrefix={arXiv},
      primaryClass={cs.CV},
      url={https://arxiv.org/abs/2507.08729}, 
}
```

---

[1] Y. Qian et al., "ELECTRICITY: An Efficient Multi-Camera Vehicle Tracking System for Intelligent City", CVPRW, 2020.

[2] C. Liu et al., "City-scale Multi-Camera Vehicle Tracking Guided by Crossroad Zones", CVPR, 2021.

[3] F. Li et al., "Multi-Camera Vehicle Tracking System for AI City Challenge 2022", CVPR, 2022.
