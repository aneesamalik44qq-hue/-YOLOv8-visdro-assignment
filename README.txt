README - AI 375 Computer Vision, Assignment 2: Small Object Detection with YOLOv8 (Baseline vs Fine-tuned)

DATASET
VisDrone2019-DET (https://github.com/VisDrone/VisDrone-Dataset ; Kaggle mirror: banuprasadb/visdrone-dataset).
Splits used (full official splits, no subsampling for training/evaluation): train=6471, val=548, test-dev=1610 images.
10 classes: pedestrian, people, bicycle, car, van, truck, tricycle, awning-tricycle, bus, motor.
Test-dev is used ONLY for final evaluation; val is used for monitoring and best.pt selection. No training on test data.
Custom analysis (size/crowd/FP/timing) uses a random sample of 300 test-dev images (seed 42).

PREPROCESSING
- VisDrone annotations converted to YOLO txt format (class x_center y_center w h, normalised).
- Ignored regions (score 0) and class 'others' removed.
- Baseline (COCO-pretrained) is scored on a COCO-equivalent label space of the same test images:
  pedestrian,people->person; bicycle->bicycle; car,van->car; truck->truck; bus->bus; motor->motorcycle; tricycle/awning-tricycle dropped.
- Fine-tuned model is reported on the same 8 shared classes (tricycle labels removed) and on all 10 classes.
- No extra augmentation beyond Ultralytics defaults.

MODEL / TRAINING
Architecture: yolov8n.pt (same for baseline and fine-tuned). Image size 640. Epochs 40 (early-stopping patience 15). Batch 16.
Optimizer AdamW, lr0=0.001, lrf=0.01, momentum=0.937, weight decay=0.0005. Random seed 42, deterministic=True.

ENVIRONMENT
Google Colab, GPU: Tesla T4; Python 3.13.18; torch 2.14.1+cu130; ultralytics 8.4.248; numpy, pandas, matplotlib, opencv-python, pyyaml, python-docx.

HOW TO REPRODUCE
1. Open the notebook in Google Colab, set Runtime to a GPU (T4).
2. Runtime > Run all. The dataset is downloaded automatically from the Ultralytics/VisDrone GitHub release.
3. For the demo video, record from webcam (Option A) or upload a video (Option B) in section 6.
Results can differ slightly between GPUs/library versions even with fixed seeds.

FILES
best.pt, training_config.json, training_args.yaml, training_results.csv, comparison_table.csv, analysis_size_crowd_fp.csv, finetuned_per_class_AP.csv, figures/, demo_video.mp4, report.docx, notebook (.ipynb with outputs).
