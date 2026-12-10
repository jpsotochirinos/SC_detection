# StarCraft I Resource & Base Detection (R-CNN)

Object detection pipeline using **R-CNN** (OpenCV Selective Search + Keras/TensorFlow) to identify key map entities in **StarCraft I** screenshots, trained on a custom annotated dataset.

## Detected Classes

- `gas` (Vespene Geyser)
- `mineral` (Mineral Field)
- `protosbase` (Protoss Nexus)
- `terranbase` (Terran Command Center)
- `zergbase` (Zerg Hatchery)

## Repository Structure

| File / Directory | Purpose |
| :--- | :--- |
| `rcnn.py` | Core R-CNN pipeline: Selective Search region proposals, IoU computation, and classifier training. |
| `pre_proc.py` | Image and bounding-box preprocessing utilities. |
| `predict.py` / `predict.ipynb` | Inference script and Jupyter notebook for running detections on test frames. |
| `plot_test.py` | Visualization helpers for predicted bounding boxes. |
| `annotation*.txt` | Annotation index files generated from Pascal VOC XML labels. |
| `utils/` | Dataset helper scripts (`change_names.py`, `change_xml.py`, `minify.py`). |

## Setup

```bash
pip install -r req.txt
```

## Author

- [Jean Soto](https://jeansoto.me) (M.Sc. in Computer Science project)
