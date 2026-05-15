# Custom YOLOv11 (Ultralytics) - DoubleConv Backbone

## Overview
This project extends the Ultralytics YOLO framework by integrating a custom DoubleConv-based backbone and modifying the model parsing system to support YAML-defined custom architectures.

---

## Modified Files

### 1. Custom Blocks Added
File:
- `ultralytics/nn/modules/block.py`

Added:
- `CustomDoubleConv`
- `DoubleConvBackbone`

---

### 2. Module Export
File:
- `ultralytics/nn/modules/__init__.py`

Updated to export custom classes.

---

### 3. YAML Parser Modification
File:
- `ultralytics/nn/tasks.py`

Modified to allow:
- `DoubleConvBackbone` to be parsed from YAML models

---

### 4. Custom Model Configuration
File:
- `ultralytics/cfg/models/ext/custom.yaml`

Defines:
- Custom backbone
- Multi-scale feature outputs (P3, P4, P5)
- YOLO detection head integration

---

## Dataset
- SkyFusion Dataset
- 3 classes:
  - Aircraft
  - Ship
  - Vehicle

---
