# Brain Tumor Detection (YOLO11 and RT-DETR)

Detects brain tumors in MRI images with bounding boxes. Educational project, not for clinical use.

## Dataset
Ultralytics brain-tumor dataset: 994 train and 121 val images, 1 class (`tumor`). No separate test split.

## Method
- Transfer learning from COCO-pretrained YOLO11s and RT-DETR-L (Ultralytics)
- 30 epochs, image size 640, trained on a Colab T4 GPU

## Results (val set)
| Model | mAP50 | mAP50-95 | Precision | Recall |
|---|---|---|---|---|
| YOLO11s | ... | ... | ... | ... |
| RT-DETR-L | ... | ... | ... | ... |

Effect of confidence threshold (YOLO11s):
| conf | Precision | Recall |
|---|---|---|
| 0.1 | ... | ... |
| 0.25 | ... | ... |
| 0.5 | ... | ... |

![Training curves](results/results.png)
![Confusion matrix](results/confusion_matrix.png)

## Error analysis
(Write what you saw in the error images: small tumors, low contrast, etc.)

## Limitations
- Small dataset, no test split, so val numbers are slightly optimistic
- MRI images only; not validated on other scanners or patients

## Run the demo
pip install -r requirements.txt
streamlit run app.py

## Disclaimer
Research and education only. Not a medical device.

## Credits
Dataset and library by Ultralytics (AGPL-3.0).
