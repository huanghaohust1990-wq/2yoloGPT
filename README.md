# 2yoloGPT

This repository contains GPT-generated comparison results for EL false-detection images.

## Results

The generated images are stored in `GPT-results/`.

Each image is stacked vertically:

- Top: rendered EL image with the original defect category text kept in the image.
- Bottom: YOLO-style extracted boxes drawn on the clean original image.

The extraction includes both dark annotation boxes and red annotation boxes from the rendered images.

See `GPT-results/report.txt` for the processed image count and per-image box counts.
