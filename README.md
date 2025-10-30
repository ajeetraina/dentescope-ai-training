# DenteScope AI - YOLOv8 Tooth Detection Training

Complete training pipeline for detecting and measuring tooth widths using YOLOv8.

## 🎯 Project Overview

DenteScope AI uses YOLOv8 to detect teeth in dental images and measure tooth widths for orthodontic analysis. This repository contains the training pipeline and utilities needed to train a custom model on the 79 patient dental dataset.

## 📋 Prerequisites

- Python 3.8+
- CUDA-capable GPU (recommended)
- Docker & Docker Compose (optional)
- 79 patient dental X-ray dataset

## 🚀 Quick Start

### 1. Clone Repository

```bash
git clone https://github.com/ajeetraina/dentescope-ai-training.git
cd dentescope-ai-training
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Download Sample Data

Download the 79 patient dental X-rays from the main repository:

```bash
python download_samples.py
```

### 4. Annotate Images ⚠️ CRITICAL STEP

Before training, you MUST annotate the teeth in each image. See [ANNOTATION_GUIDE.md](ANNOTATION_GUIDE.md) for detailed instructions.

**Recommended:** Use [Roboflow](https://roboflow.com) for fastest annotation.

### 5. Prepare Dataset

```bash
python prepare_dataset.py \
  --source ./data/raw \
  --output ./data/prepared \
  --train-split 0.7 \
  --val-split 0.2 \
  --test-split 0.1 \
  --patient-split
```

### 6. Train Model

```bash
# Basic training
python train_tooth_model.py \
  --dataset ./data/prepared \
  --epochs 100

# Recommended training  
python train_tooth_model.py \
  --dataset ./data/prepared \
  --model-size m \
  --epochs 200 \
  --batch-size 16 \
  --validate
```

## 📚 Documentation

- **[WORKFLOW.md](WORKFLOW.md)** - Complete step-by-step workflow
- **[ANNOTATION_GUIDE.md](ANNOTATION_GUIDE.md)** - How to annotate your images
- **[train_tooth_model.py](train_tooth_model.py)** - Training script documentation

## 🐳 Docker Setup

```bash
# Build and run
docker-compose up

# Or manually
docker build -t dentescope-training .
docker run --gpus all dentescope-training
```

## 📊 Dataset Information

- **Total Patients**: 79
- **Age Range**: 6-13 years  
- **Image Types**: Intraoral dental X-rays and photographs
- **Formats**: JPG, TIF
- **Source**: [dentescope-ai/data/samples](https://github.com/ajeetraina/dentescope-ai/tree/main/data/samples)

## 🎯 Expected Results

With proper annotations and training:
- **mAP@0.5**: 0.85-0.95
- **mAP@0.5:0.95**: 0.70-0.85
- **Precision**: 0.88-0.95
- **Recall**: 0.82-0.92

## 🔧 Training Parameters

- **Model sizes**: nano (n), small (s), medium (m), large (l), xlarge (x)
- **Recommended**: medium (m) for best balance
- **Epochs**: 100-300 depending on dataset size
- **Batch size**: 8-32 depending on GPU memory

## 📁 Project Structure

```
dentescope-ai-training/
├── train_tooth_model.py      # Main training script
├── prepare_dataset.py         # Dataset preparation
├── download_samples.py        # Download 79 patient data
├── requirements.txt           # Python dependencies
├── Dockerfile                 # Container setup
├── docker-compose.yml         # Docker orchestration
├── WORKFLOW.md               # Step-by-step guide
├── ANNOTATION_GUIDE.md       # Annotation instructions
└── data/
    ├── raw/                  # Downloaded images
    ├── prepared/             # Prepared dataset
    └── models/               # Trained models
```

## 🛠️ Troubleshooting

### Out of Memory
```bash
python train_tooth_model.py --dataset ./data/prepared --batch-size 8 --model-size n
```

### Slow Training
```bash
# Enable caching (already default)
# Use smaller image size
python train_tooth_model.py --dataset ./data/prepared --imgsz 416
```

### Poor Accuracy
1. Check annotation quality
2. Train longer (200-300 epochs)
3. Use larger model (medium or large)
4. Add more data augmentation

## 🤝 Contributing

Contributions are welcome! Please:
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## 📄 License

MIT License - See LICENSE file for details

## 📧 Contact

**Ajeet Singh Raina**
- GitHub: [@ajeetraina](https://github.com/ajeetraina)
- Docker Captain & Community Leader
- Collabnix Community Founder

## 🙏 Acknowledgments

- Built with [Ultralytics YOLOv8](https://github.com/ultralytics/ultralytics)
- Dataset from DenteScope AI project
- Docker containerization for easy deployment

## 🔗 Related Projects

- [dentescope-ai](https://github.com/ajeetraina/dentescope-ai) - Main DenteScope application
- [dentescope-ai-complete](https://github.com/ajeetraina/dentescope-ai-complete) - Complete application with frontend/backend

---

⭐ Star this repo if you find it helpful!
