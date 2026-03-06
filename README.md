# Deep Learning CAPTCHA Recognition (CNN + BiLSTM + Slot Attention)

A high-performance **end-to-end CAPTCHA recognition system** that automatically decodes 6-character CAPTCHA images without explicit character segmentation.

The model combines **CNN feature extraction**, **Bidirectional LSTM sequence modeling**, and **Slot Attention** to learn structured character representations directly from images.

---

## 1. Highlights

- End-to-end **segmentation-free CAPTCHA recognition**
- **Hybrid architecture**: CNN + BiLSTM + Slot Attention
- Handles **36 character classes** (A-Z, 0-9)
- Robust to noise and distortions using **data augmentation**
- **Reproducible training pipeline**
- Visualization tools for **model interpretability**

---

## 2. Model Architecture

The pipeline is designed to mimic how humans read CAPTCHA sequences.

### 2.1 CNN Feature Extractor

Extracts spatial visual features from the CAPTCHA image.

### 2.2 Sequence Modeling (BiLSTM)

Transforms spatial features into a sequence and captures **context between characters**.

### 2.3 Slot Attention

Separates latent representations into **character-specific slots**, enabling the network to focus on individual characters without explicit segmentation.

### 2.4 Multi-Character Classification

Predicts the sequence of **6 characters** simultaneously.

---

## 3. Dataset

CAPTCHA labels are encoded directly in filenames.

Example:

```
AB12CD.png → AB12CD
```

Image properties:

| Property   | Value         |
| ---------- | ------------- |
| Height     | 50 px         |
| Width      | 160 px        |
| Channels   | Grayscale     |
| Characters | 6             |
| Classes    | 36 (A–Z, 0–9) |

---

## 4. Training Strategy

Key techniques used to improve performance:

- Data augmentation
- Learning rate scheduling
- Fixed random seeds for reproducibility
- TensorBoard monitoring

---

## 5. Results

| Metric                | Score      |
| --------------------- | ---------- |
| Average character accuracy    | **~97.2%** |
| Full CAPTCHA Accuracy | **~83.3%** |
| Test Loss             | **~0.84**   |

Despite **no explicit character segmentation**, the model successfully learns to isolate and recognize characters within distorted CAPTCHA images.

---

## 6. Pipeline

```
CAPTCHA Image
      ↓
CNN Feature Extraction
      ↓
Sequence Representation
      ↓
BiLSTM Context Modeling
      ↓
Slot Attention (Character Slots)
      ↓
6-Character Prediction
```

---

## 7. Technologies

- **TensorFlow / Keras**
- **NumPy**
- **OpenCV**
- **Matplotlib**

---

## 8. Project Structure

```
Captcha_Recognition.ipynb   # Training + experiments
dataset/                    # CAPTCHA dataset
models/                     # Saved models
```

---

## 9. Potential Improvements

Future extensions could include:

- Transformer-based sequence modeling
- CTC loss for variable-length CAPTCHAs
- Synthetic CAPTCHA generation
- Real-time API deployment

---

# Author

Duy Anh