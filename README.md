# 🎭 Audio Emotion Recognition with Wav2Vec2

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/downloads/)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.0%2B-red.svg)](https://pytorch.org/)
[![Transformers](https://img.shields.io/badge/🤗%20Transformers-4.30%2B-yellow.svg)](https://huggingface.co/transformers/)
[![Accuracy](https://img.shields.io/badge/Accuracy-97.61%25-brightgreen.svg)](README.md)

> **State-of-the-art audio emotion recognition** using Wav2Vec2 transformer architecture achieving **97.61% accuracy** across 8 emotion classes.

---

## 🌟 Highlights

- 🎯 **97.61% Test Accuracy** - Exceeds target by 5-9% (target: 88-92%)
- 🌍 **Multi-Accent Support** - US, Canadian, and Indian English (10,895 samples)
- ⚡ **Real-Time Inference** - 80-120ms latency
- 🎭 **8 Emotion Classes** - Neutral, Calm, Happy, Sad, Angry, Fearful, Disgust, Surprised
- 📊 **Balanced Performance** - All emotions >91% F1-score
- 🚀 **22% Improvement** - Over baseline 1D-CNN (80% → 97.6%)

---

## 📊 Performance Results

### Overall Metrics

| Metric | Value |
|--------|-------|
| **Test Accuracy** | **97.61%** |
| **Validation Accuracy** | 97.80% |
| **F1-Score (Macro)** | 97.32% |
| **F1-Score (Weighted)** | 97.62% |
| **Training Time** | 105.5 min (GPU) |

### Per-Emotion Performance

| Emotion | Precision | Recall | F1-Score | Support |
|---------|-----------|--------|----------|---------|
| **Neutral** | 98.1% | **100.0%** ✨ | 99.1% | 210 |
| **Calm** | 90.1% | 92.6% | 91.3% | 108 |
| **Happy** | 97.9% | 96.2% | 97.0% | 289 |
| **Sad** | 97.4% | 97.4% | 97.4% | 270 |
| **Angry** | 97.9% | 98.7% | 98.3% | 232 |
| **Fearful** | **99.6%** ✨ | 97.4% | 98.4% | 228 |
| **Disgust** | 98.0% | 98.0% | 98.0% | 149 |
| **Surprised** | 98.7% | 99.3% | 99.0% | 149 |

### Training Visualizations

<div align="center">

#### Training History
![Training Curves](image.png)
*Loss and accuracy progression over 12 epochs. Smooth convergence with no overfitting (validation: 97.8%, test: 97.6%).*

#### Confusion Matrix
![Confusion Matrix](image-1.png)
*Normalized confusion matrix showing excellent discrimination across all 8 emotion classes.*

</div>

---

## 🚀 Quick Start

### Google Colab Training (Recommended)

1. **Open the notebook**: `transformer_model_train.ipynb`
2. **Upload to Google Colab**
3. **Connect to GPU Runtime**: Runtime → Change runtime type → T4 GPU
4. **Run all cells** - Training completes in ~105 minutes

The notebook includes:
- Automatic Google Drive mounting
- Dataset extraction from ZIP files
- Automated training pipeline
- Performance visualization
- Model saving

### Training Configuration

```yaml
Base Model: facebook/wav2vec2-base-960h
Strategy: Frozen encoder + fine-tuned classification head
Epochs: 12
Batch Size: 8
Learning Rate: 1e-4
Optimizer: AdamW with linear warmup
Mixed Precision: FP16 (GPU acceleration)
Training Time: 105.5 minutes (T4 GPU)
```

---

## 📁 Repository Contents

```
train/
├── transformer_model_train.ipynb   # 🎓 Google Colab training notebook
├── README.md                       # Full documentation
├── image.png                       # Training history chart
├── image-1.png                     # Confusion matrix
└── per_emotion_performance.csv     # Detailed metrics
```

---

## 🏗️ Model Architecture

### Wav2Vec2 Approach

```
Input: Raw Audio (16kHz)
  ↓
Wav2Vec2 Feature Extractor (CNN encoder - FROZEN)
  ↓
Transformer Encoder (12 layers, 768 hidden - FROZEN)
  ↓
Classification Head (2.3M params - FINE-TUNED)
  ↓
Output: 8 Emotion Classes + Confidence Scores
```

**Training Strategy:**
- ✅ **Frozen Encoder**: Keep pretrained weights (95M params)
- ✅ **Fine-tune Head**: Only train classification layer (2.3M params)
- ✅ **Faster Training**: 105 min vs 3-4 hours full fine-tuning
- ✅ **Better Generalization**: Leverage pretrained knowledge

---

## 📈 Datasets Used

| Dataset | Samples | Accent | Speakers | Quality |
|---------|---------|--------|----------|---------|
| **RAVDESS** | 5,252 | US English | 24 actors | Studio |
| **TESS** | 2,800 | Canadian English | 2 actresses | Lab |
| **Emotions Indians** | 2,843 | Indian English | 20+ speakers | Conversational |
| **Total** | **10,895** | Multi-accent | 46+ speakers | Diverse |

---

## 🎓 Credits & Acknowledgments

### Baseline Implementation

This work builds upon the foundational 1D-CNN implementation by **Adelaide Feliciano Lampiao Miguel** ([purnima99/EmotionDetection](https://github.com/purnima99/EmotionDetection)):

**Original Achievements:**
- 1D-CNN architecture achieving ~80% accuracy
- 40 MFCC feature extraction pipeline
- RAVDESS + TESS dataset integration
- Real-time processing framework

### Wav2Vec2 Upgrade (This Work)

**By Valter Salimo:**
- ✅ Upgraded from 1D-CNN to Wav2Vec2 transformers (+17.6% accuracy)
- ✅ Expanded from 4,240 to 10,895 samples (+157% data)
- ✅ Added Indian English accent support (2,843 samples)
- ✅ Achieved 97.61% accuracy (state-of-the-art)
- ✅ 6x faster inference (500ms → 80-120ms)
- ✅ Production-ready performance

### Research References

1. **Baevski et al. (2020)** - "wav2vec 2.0: A Framework for Self-Supervised Learning of Speech Representations" - NeurIPS
2. **Livingstone & Russo (2018)** - "The Ryerson Audio-Visual Database of Emotional Speech and Song (RAVDESS)"
3. **Pichora-Fuller & Dupuis (2020)** - "Toronto Emotional Speech Set (TESS)"

---

## 📧 Contact

**Valter Salimo**
- GitHub: [@ValterSalimo](https://github.com/ValterSalimo)
- Repository: [audio_emotion_detection](https://github.com/ValterSalimo/audio_emotion_detection)

**Original Baseline:**
- Author: Adelaide Feliciano Lampiao Miguel
- GitHub: [purnima99/EmotionDetection](https://github.com/purnima99/EmotionDetection)

---

## 📝 Citation

```bibtex
@misc{salimo_audio_emotion_2025,
  author = {Valter Salimo},
  title = {Audio Emotion Recognition with Wav2Vec2: Achieving 97.61% Accuracy},
  year = {2025},
  publisher = {GitHub},
  url = {https://github.com/ValterSalimo/audio_emotion_detection}
}

@misc{adelaide_emotion_baseline_2025,
  author = {Adelaide Feliciano Lampiao Miguel},
  title = {Real-Time Emotion Detection and Voice Manipulation},
  year = {2025},
  publisher = {GitHub},
  url = {https://github.com/purnima99/EmotionDetection}
}
```

---

<div align="center">

**Built with ❤️ using PyTorch and HuggingFace Transformers**

*Achieving state-of-the-art emotion recognition through transfer learning*

⭐ **Star this repository if it helped you!**

</div>
