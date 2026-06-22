# AI Product Intelligence System using CLIP

<p align="center">
  <img src="screenshots/readme_overview.png" width="100%" alt="Project Overview"/>
</p>

<p align="center">

![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python)
![PyTorch](https://img.shields.io/badge/PyTorch-2.x-red?logo=pytorch)
![OpenAI CLIP](https://img.shields.io/badge/OpenAI-CLIP-success)
![License](https://img.shields.io/badge/License-MIT-yellow)

</p>

An AI-powered fashion product intelligence system that combines **metadata-driven recommendation techniques** with **OpenAI CLIP** to build an intelligent fashion assistant capable of recommending complementary products, detecting duplicate products, and performing semantic product search using natural language.

---

# Table of Contents

- Overview
- Features
- System Architecture
- Project Workflow
- Technologies Used
- Dataset
- Repository Structure
- Installation
- How to Run
- Results
- Future Improvements
- Acknowledgements
- Author
- License

---

# Features

## Task 1 – Smart Product Recommendation

- Metadata-driven complementary recommendations
- Two-stage recommendation pipeline
- Compatibility filtering
- Metadata-based ranking
- Weighted scoring using:
  - Usage (+5)
  - Gender (+3)
  - Season (+2)
  - Base Colour (+1)

## Task 2 – Unique Product Catalog

- Generate CLIP image embeddings
- Compute cosine similarity
- Detect duplicate products
- Build a unique product catalog

## Task 3 – Reverse Product Search

- Natural language product search
- CLIP text embeddings
- Semantic image retrieval
- Top-K visually relevant products

---

# System Architecture

<p align="center">
  <img src="screenshots/architecture.png" width="100%" alt="Architecture"/>
</p>

The system combines metadata-based recommendation with multimodal AI (OpenAI CLIP). Image embeddings generated during Task 2 are reused in Task 3, avoiding redundant computation.

---

# Project Workflow

<p align="center">
  <img src="screenshots/workflow.png" width="100%" alt="Workflow"/>
</p>

---

# Technologies Used

- Python
- Pandas
- NumPy
- PyTorch
- OpenAI CLIP (ViT-B/32)
- Scikit-learn
- Pillow
- Matplotlib

---

# Dataset

Dataset: **Fashion Product Images (Small)**

Contents:

- Product Images
- styles.csv metadata
- Gender
- Category
- Sub-category
- Article Type
- Base Colour
- Season
- Usage

---

# Repository Structure

```text
AI-Product-Intelligence-System/
│
├── notebook/
│   └── AI_Product_Intelligence_System.ipynb
├── report/
│   └── AI_Product_Intelligence_Report.pdf
├── screenshots/
│   ├── readme_overview.png
│   ├── architecture.png
│   ├── workflow.png
│   ├── task1_input.png
│   ├── task1_output.png
│   ├── task1_gallery.png
│   ├── task2_output.png
│   ├── task3_query.png
│   └── task3_output.png
├── requirements.txt
├── README.md
├── LICENSE
└── .gitignore
```

---

# Installation

```bash
git clone https://github.com/YOUR_USERNAME/AI-Product-Intelligence-System.git
cd AI-Product-Intelligence-System
pip install -r requirements.txt
```

Launch:

```bash
jupyter notebook
```

---

# How to Run

## 1. Download the Dataset

Download the **Fashion Product Images (Small)** dataset from Kaggle.

Expected structure:

```text
fashion-product-images-small/
├── images/
└── styles.csv
```

## 2. Configure Dataset Paths

```python
DATASET_PATH = "path/to/fashion-product-images-small"

IMAGE_PATH = os.path.join(DATASET_PATH, "images")
CSV_PATH = os.path.join(DATASET_PATH, "styles.csv")
```

## 3. Configure Dataset Size

Default (fast execution):

```python
sample_df = df.head(500).reset_index(drop=True)
```

Full dataset:

```python
sample_df = df.reset_index(drop=True)
```

> **Note:** Running the full dataset significantly increases embedding generation time. GPU execution is recommended.

## 4. Kaggle (Recommended)

- Attach the dataset.
- Enable **GPU** (Notebook Settings → Accelerator → GPU).
- Run all notebook cells sequentially.

---

# Results

## Task 1 – Smart Product Recommendation

### Input Product

![](screenshots/task1_input.png)

### Recommendation Output

![](screenshots/task1_output.png)

### Recommendation Gallery

![](screenshots/task1_gallery.png)

---

## Task 2 – Duplicate Product Detection

![](screenshots/task2_output.png)

---

## Task 3 – Reverse Product Search

### Query

![](screenshots/task3_query.png)

### Results

![](screenshots/task3_output.png)

---

# Future Improvements

- Replace brute-force cosine similarity with FAISS.
- Fine-tune CLIP for fashion-specific retrieval.
- Automatic compatibility learning.
- Image-to-image search.
- Streamlit / React deployment.
- REST API integration.

---

# Acknowledgements

- OpenAI CLIP
- Fashion Product Images (Small) Dataset
- Kaggle
- PyTorch
- Scikit-learn

---

# Author

**Renet Reji**

- GitHub: https://github.com/YOUR_USERNAME
- LinkedIn: https://linkedin.com/in/YOUR_PROFILE

---

# License

This project is licensed under the MIT License.

---

<p align="center">

⭐ If you found this project useful, consider giving it a star!

</p>
