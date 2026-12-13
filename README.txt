# RoundaboutHD:High-Resolution Real-World Urban Environment Benchmark for Multi-Camera Vehicle Tracking

## Dataset Contents

This repository hosts the documentation. Download and extract RoundaboutHD.zip
from https://huggingface.co/datasets/yl4300/RoundaboutHD for the dataset files.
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
├── final_redict.json
└── layout.jpg
```

## File/Directory Descriptions
---------------------------
- layout.jpg
    Layout image showing the geographic arrangement of the scene and camera placements.

- Vehicle_statistic.xlsx
    Vehicle attributes (type, color, make, and model), with one sheet per camera.

- Multi_CAM_Ground_Turth.txt
    Multi-camera tracking ground truth. Each whitespace-separated row has these fields.
    <camera_id> <obj_id> <frame_id> <xmin> <ymin> <width> <height> <xworld> <yworld>
    Vehicle IDs are shared across cameras. Frame numbers are one-based within
    each camera. Bounding boxes use pixel coordinates and dimensions. The two
    world-coordinate fields are set to -1 in the shipped file.

- final_redict.json
    Maps local track IDs (ori_id) to global vehicle IDs (new_id). Entries are
    grouped by camera ID and keyed by local track ID.

    For example, track 14 from camera 1 maps to global vehicle 1.

    {
      "1": {
        "14": {"ori_id": 14, "new_id": 1}
      }
    }

- RoundaboutHD_Reid_subset/
    Contains query, test, and train image sets for image-based vehicle ReID.
    Filenames use {track_id:04d}_cam{camera_id:02d}_{frame_index:06d}.jpg.
    For example, 0003_cam01_000311.jpg encodes identity 3, camera 1, and
    zero-based frame index 311.

- imagesc00X/detection/
    labels_GT.zip contains manually inspected and corrected detection labels.
    labels_test.zip contains SCT-based labels used for baseline experiments in
    the paper, with visible parking lot vehicles excluded.
    labels_xy.zip contains raw YOLOv12x detections.
    Extract the ZIP and use the directory containing the per-frame .txt files.
    Filenames use zero-based indices such as img000000.txt for the first frame.
    Each whitespace-separated row has these fields. Box coordinates are in pixels.
    <class_id> <xmin> <ymin> <xmax> <ymax> [confidence]

- imagesc00X/SCT/SCT_GT.txt
    Single-camera tracking ground truth. Each whitespace-separated row has
    these fields.
    <frame_id> <track_id> <xmin> <ymin> <xmax> <ymax> <class_id>
    Frame numbers are one-based, track IDs are camera-local, and bounding boxes
    use the top-left and bottom-right corners in pixels.

- imagesc00X/geo-mapping/
    Camera fitting inputs (cam0X.yaml), fitted parameters (cam0X_fitted_cam.json),
    and diagnostic, top-view, and trace images. The YAML pairs pixel and GPS
    coordinates under landmarks. The fitting tool uses CameraTransform [1].

    To refit camera 1, run these commands from the dataset root with the
    Multi-Camera Tracking Labelling Tool checked out next to RoundaboutHD and
    its dependencies installed.

    ffmpeg -i imagesc001/video.mp4 -frames:v 1 -update 1 imagesc001/geo-mapping/cam01_frame.jpg
    python ../multi_camera_tracking_labelling_tool/geo-mapping/autocameratransform.py \
      imagesc001/geo-mapping/cam01.yaml --camera-name cam01

    To use a different still, update image_path in the YAML. Relative paths
    resolve from the working directory.

- imagesc00X/video.mp4
    Original synchronized video files for each camera.

## Reference
---------
[1] Gerum, R. C., Richter, S., Winterl, A., Mark, C., Fabry, B., Le Bohec, C., & Zitterbart, D. P. (2019).
    CameraTransform: A Python package for perspective corrections and image mapping.
    SoftwareX, 10, 100333.
    https://doi.org/10.1016/j.softx.2019.100333
