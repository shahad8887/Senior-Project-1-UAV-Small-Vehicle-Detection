# Small-Vehicle Detection in UAV Traffic Imagery

**Using Ignore-Aware YOLO Training and ASAHI-Enhanced Inference**

Senior Project I | Artificial Intelligence Department | University of Jeddah

## Overview

This project studies small-vehicle detection in UAV traffic images using YOLOv8s and YOLO11s with standard and ignore-aware training. ASAHI-enhanced inference is applied to the selected model to improve small-vehicle detection without retraining.

## Dataset

The project uses UAVDT-Benchmark-M.

| Split | Sequences | Images | Vehicles |
|---|---:|---:|---:|
| Train | 21 | 1,690 | 30,333 |
| Validation | 8 | 647 | 12,003 |
| Test | 19 | 1,566 | 37,250 |
| Total | 48 | 3,903 | 79,586 |

## Getting Started

1. Download the project data and saved results from [Google Drive](https://drive.google.com/drive/folders/1dRzpIQ0GnyFb8Pq02zYXWnLLEn5lhqoO?usp=sharing).
2. Upload the downloaded files to My Drive, keeping the original folder structure.
3. Open the notebooks in Google Colab.
4. Select a T4 GPU from Runtime → Change runtime type.
5. Check the Google Drive paths and run the cells in order.

## Notebooks

| Notebook | Description |
|---|---|
| [UAVDT_EDA](Notebooks/UAVDT_EDA.ipynb) | Dataset analysis and quality checks. |
| [UAVDT_Preprocessing](Notebooks/UAVDT_Preprocessing.ipynb) | Data cleaning, splitting and YOLO conversion. |
| [UAVDT_YOLOv8_Standard](Notebooks/UAVDT_YOLOv8_Standard.ipynb) | Standard YOLOv8s training and evaluation. |
| [UAVDT_YOLOv8_IgnoreAware](Notebooks/UAVDT_YOLOv8_IgnoreAware.ipynb) | YOLOv8s with ignore-aware loss. |
| [UAVDT_YOLOv11_Standard](Notebooks/UAVDT_YOLOv11_Standard.ipynb) | Standard YOLO11s training and evaluation. |
| [UAVDT_YOLOv11_IgnoreAware](Notebooks/UAVDT_YOLOv11_IgnoreAware.ipynb) | YOLO11s with ignore-aware loss. |
| [UAVDT_ASAHI_Validation](Notebooks/UAVDT_ASAHI_Validation.ipynb) | ASAHI parameter selection on validation data. |
| [UAVDT_YOLOv11_IgnoreAware_ASAHI](Notebooks/UAVDT_YOLOv11_IgnoreAware_ASAHI.ipynb) | Standard and ASAHI inference comparison. |
| [UAVDT_Final_Results_and_Visualization](Notebooks/UAVDT_Final_Results_and_Visualization.ipynb) | Final comparisons, plots and error analysis. |

Run the notebooks in the order shown above. Saved model weights and results can be used without repeating training.

## Evaluation

All models use the same ignore-aware evaluation protocol.

- Confidence threshold for AP: 0.001
- Confidence threshold for precision, recall and F1: 0.25
- Matching IoU: 0.50
- NMS IoU: 0.70
- Small-vehicle area: < 702.010368 px²
- Maximum detections: 300

Model selection and ASAHI tuning are based on validation results only.

## Results

YOLO11s ignore-aware was selected based on the highest validation small-vehicle mAP50-95 (0.3310).

### Test Results — Small Vehicles

| Model | Precision | Recall | F1 | mAP50-95 |
|---|---:|---:|---:|---:|
| YOLOv8s Standard | 0.7704 | 0.5003 | 0.6066 | 0.2858 |
| YOLOv8s Ignore-aware | 0.7488 | 0.5452 | 0.6310 | 0.2849 |
| YOLO11s Standard | 0.7129 | 0.6298 | 0.6688 | 0.2994 |
| YOLO11s Ignore-aware | 0.7590 | 0.5509 | 0.6385 | 0.2912 |
| YOLO11s + ASAHI | 0.7355 | 0.6574 | 0.6942 | 0.3004 |

ASAHI improved small-vehicle recall but increased processing time from 16.10 to 143.08 ms/image on a Tesla T4 GPU.

## Demo

The Gradio interface compares standard and ASAHI inference using the same trained YOLO11s ignore-aware weights.

- Image and video upload
- Side-by-side detection results
- Vehicle counts
- Processing time

[Run Demo Notebook](Demo/Run_Demo_Gradio.ipynb) | [Live Execution Demo](Demo/Live%20Execution%20Demo.mp4)

## Report Results and Figures

| Report item | Source notebook |
|---|---|
| Table 3.2, Figures 3.2–3.5 | EDA |
| Table 3.4 | Preprocessing |
| Figure 3.6 | Ignore-aware training notebooks |
| Tables 3.7–3.8, Table 4.3, Table A.1 | ASAHI Validation |
| Figure 3.11 | Run Demo Gradio |
| Table 4.1, Figure 4.1 | Model training notebooks |
| Tables 4.2 and 4.4 | Model training and final results notebooks |
| Table 4.5, Figure 4.4 | ASAHI inference and final results notebooks |
| Tables 4.6–4.8, Figures 4.2–4.3 and 4.5–4.16 | Final Results and Visualization |

## Supervisor

Dr. Reham Alhejaili

## Team

- Shahad Bawajeeh
- Shahad Bawaked
- Dana Almaramhi
- Hadeel Abdullah
- Lama Owais

University of Jeddah — December 2026
