# Leopoldo López Reverón
### Embedded & Edge AI Systems Engineer GPU Inference · Real-Time Video · Distributed Edge Systems


> I build AI systems that operate on real-world hardware, combining accelerated inference, real-time perception and software systems engineering.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/leopoldo-lopez-62a4341b8/)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:leopoldolopez.dev@gmail.com)
[![GoogleSchoolar](https://img.shields.io/badge/Google%20scholar-8A2BE2)](https://scholar.google.es/citations?user=gbB0ZbcAAAAJ&hl)

# About

I am an Embedded & Edge AI Systems Engineer focused on building and deploying AI systems on resource-constrained hardware.

My experience lies at the intersection of GPU-accelerated inference, real-time video processing, computer vision and software systems engineering.

During my work at QAISC, I developed production-oriented components for multi-site Edge AI deployments, including:

- **GPU inference management:** Built a FastAPI-based service managing model loading, inference and unloading on NVIDIA Jetson, with per-model CUDA subprocesses, memory budgets and lifecycle control.
- **Real-time video systems:** Designed an Edge streaming service integrating VidGear, custom-compiled FFmpeg, NVDEC/NVENC acceleration, RTSP and WebRTC workflows, with real-time AI metadata and geospatial overlays.
- **Geospatial perception:** Developed an automated PTZ camera calibration system using DPT-based horizon segmentation, virtual camera transformations and pixel-to-GPS projection.
- **Maritime OCR:** Built a multi-stage OCR pipeline combining MixNet and CLIP4STR, deployed with TensorRT FP16 on Jetson NX and used on multiple operational cameras.
- **Industrial computer vision:** Trained YOLOv7-based PPE detection models and contributed to a modular worker–PPE perception system published in *Automation in Construction*.

I am also the first author of a Q1 publication on automated PPE compliance monitoring in industrial environments.

I am particularly interested in systems where AI inference runs close to the data, with predictable resource consumption, low latency and the ability to operate under constrained connectivity.

My current professional direction is Embedded AI, Edge Systems Engineering and distributed intelligence infrastructure, with a growing focus on device lifecycle management, system reliability and secure distributed deployments.

**Areas of interest:** Embedded AI · Edge Computing · GPU Inference · Real-Time Systems · Distributed Edge Infrastructure · Computer Vision.

Open to engineering opportunities in Spain and Europe, including relocation.

ecture** — End-to-end system design, observability stacks, and production-grade engineering

---
## Research

**Automated PPE Compliance Monitoring in Industrial Environments**  
*Leopoldo López et al. — **Automation in Construction**, 2025, Elsevier*

> Real-time multi-modal perception system for PPE detection deployed across 6 production environments running 24/7. First-author publication in a Q1 journal.

**Key results:**
- +5 F1 points over state of the art on a custom industrial dataset
- 10× inference speedup via ONNX graph surgery → post-training quantization → TensorRT (120 ms → 12 ms @ batch=1, Jetson TX2, FP16)
- Validated over 6 months of real-world data across industrial and maritime environments

**Stack:** InternImage · YOLOv7 · OpenPose · TensorRT · ONNX · Jetson TX2 · PyTorch DDP

[link](https://doi.org/10.1016/j.autcon.2025.106231) 

---

