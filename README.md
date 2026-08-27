# Surgical Guard Computer Vision

Surgical Guard is a research and hackathon prototype for annotating surgical-field images. It uses OWLv2 zero-shot prompts to propose bleeding and equipment regions, then can use SAM2 masks to refine and filter the resulting boxes.

> This project is a research/hackathon prototype. It is not a clinically validated diagnostic system or medical device.

## Pipeline

```text
Input image -> OWLv2 candidate boxes -> optional SAM2 masks -> filtering and NMS -> annotated image and JSON report
```

The detector uses prompt variants for bleeding and common surgical equipment. The script can tile larger images, merge detections with non-maximum suppression and write an annotated image plus a machine-readable report. SAM2 support is optional because the detector can run without segmentation.

## My contribution

I implemented the prompt groups, tiled detection path, group-aware filtering, optional mask refinement, output rendering and batch-report generation. OWLv2 and SAM2 are third-party pretrained models obtained through the Transformers ecosystem.

## Installation

```powershell
pip install -r requirements.txt
```

The first run downloads the selected public model through Hugging Face. Model files are not included in this repository.

## Usage

Process explicit images and write results to a local output folder.

```powershell
python surgical_guard.py --images path\\to\\image.jpg --out_dir outputs --device auto
```

To process a folder, use:

```powershell
python surgical_guard.py --input_dir path\\to\\images --out_dir outputs --device auto --use_masks
```

## Limits

The prompt scores are prototype thresholds, not clinical performance measurements. Image quality, lighting, occlusion and prompt wording can change detections. Do not use the output for diagnosis, treatment decisions or operating-room safety decisions.
