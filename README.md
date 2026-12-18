# Stomata Keypoint Benchmark for Cross-Domain Evaluation

This repository contains the evaluation notebooks for the CVPR 2026 AgriVision Workshop paper:

**Towards Morphology Aware Stomata Keypoint Detection: Benchmarking Foundation Models Under Distribution Shift**

The benchmark evaluates stomata keypoint detection on nine held-out test splits, grouped by shift category relative to a single-source training set. The primary shift axes are object size, classification (monocot or dicot), and environment.

## Released Assets

| Asset | Link | DOI |
|---|---|---|
| Dataset | [Hugging Face](https://huggingface.co/datasets/Sainath001/stomata-keypoint-benchmark-cvpr-agrivision-2026-Dataset) | [10.57967/hf/8280](https://doi.org/10.57967/hf/8280) |
| Model weights | [Hugging Face](https://huggingface.co/Sainath001/stomata-keypoint-benchmark-cvpr-agrivision-2026-models) | [10.57967/hf/8279](https://doi.org/10.57967/hf/8279) |
| Paper | [CVF Open Access](https://openaccess.thecvf.com/content/CVPR2026W/V4A/html/Gummi_Towards_Morphology_Aware_Stomata_Keypoint_Detection_Benchmarking_Foundation_Models_Under_CVPRW_2026_paper.html) | — |

## What This Repository Contains

- evaluation notebooks for the four detector-based pipelines
- minimal code needed to run inference and evaluation
- notes for using the released dataset and model weights

## Benchmark Summary

The benchmark includes **1 training split** (`KP-Train`) and **9 held-out test splits**.

| Shift category | Test splits |
|---|---|
| In-distribution controls | `T-MZLP` (different plants, same Lake Preston site), `T-MZA` (second field site, Arlington) |
| Single-axis shifts | `T-MSAA` (classification), `T-HR5WH` (environment), `T-TCMZ` (environment), `T-NKBY` (environment) |
| Two-axis shifts | `T-HR5MZ` (object size + environment), `T-TCAB` (classification + environment) |
| Compounded shifts | `T-SBGH` (object size + classification + environment) |

A shift from medium to large object size is not counted as an additional axis. Microscope system, sample preparation, and image resolution also vary across several splits. The paper reports them as acquisition descriptors, not as grouping variables.

Each stomata instance is annotated in **COCO keypoint format** with four keypoints:
- `p0, p1`: polar tips along the stomatal length axis
- `p2, p3`: lateral endpoints along the stomatal width axis
- Some public benchmark splits provide annotations only. For those splits, original images must be obtained separately from the source links listed in the Hugging Face dataset card.

## Evaluated Pipelines

| Pipeline | Type | Detector | Keypoint head |
|---|---|---|---|
| `KP-RCNN-X101` | End-to-end | ResNeXt-101 + FPN | Built-in |
| `YOLO26X-Pose` | End-to-end | YOLO26X | Built-in |
| `GDINO-SB+ViTPose++-H` | Two-stage | Grounding DINO (Swin-B) | ViTPose++-H |
| `SAM 3+ViTPose++-H` | Two-stage | SAM 3 | ViTPose++-H |

## Citation

If you use this benchmark, please cite:

```bibtex
@InProceedings{Gummi_2026_CVPR,
    author    = {Gummi, Sainath Reddy and Pack, Chulwoo and Zhang, Hankui and Solanki, Shyam and Chang, Young},
    title     = {Towards Morphology Aware Stomata Keypoint Detection: Benchmarking Foundation Models Under Distribution Shift},
    booktitle = {Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR) Workshops},
    month     = {June},
    year      = {2026},
    pages     = {9730-9739}
}
```

## Contact

**Sainath Reddy Gummi**
South Dakota State University
Email: [gummisainath@gmail.com](mailto:gummisainath@gmail.com)
