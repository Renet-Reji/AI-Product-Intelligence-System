# AI Product Intelligence System using CLIP

An AI-powered fashion product intelligence system that combines **metadata-driven recommendations** with **OpenAI CLIP** to build an intelligent fashion assistant capable of recommending complementary products, detecting duplicate products, and performing semantic product search using natural language.

---

# Features

## Task 1 – Smart Product Recommendation

* Recommends **complementary** products instead of similar products.
* Uses a **two-stage recommendation pipeline**:

  * Compatibility-based filtering
  * Metadata-based ranking
* Metadata considered:

  * Usage
  * Gender
  * Season
  * Base Colour

---

## Task 2 – Unique Product Catalog

* Generates image embeddings using **OpenAI CLIP (ViT-B/32)**.
* Detects visually similar products using cosine similarity.
* Identifies duplicate products.
* Generates a unique product catalog by removing redundant entries.

---

## Task 3 – Reverse Product Search

* Allows users to search products using natural language.
* Converts text queries into CLIP embeddings.
* Matches text embeddings with image embeddings.
* Returns visually relevant fashion products ranked by similarity.

---

# Project Workflow

```text
                    Fashion Product Dataset
                              │
                              ▼
                     Data Preprocessing
                              │
             ┌────────────────┴────────────────┐
             ▼                                 ▼
      Task 1                              CLIP Model
 Recommendation Engine          (Image & Text Embeddings)
                                             │
                          ┌──────────────────┴──────────────────┐
                          ▼                                     ▼
                  Task 2                                Task 3
         Duplicate Product Detection        Reverse Product Search
```

---

# Technologies Used

* Python
* Pandas
* NumPy
* PyTorch
* OpenAI CLIP (ViT-B/32)
* Scikit-learn
* Pillow (PIL)
* Matplotlib

---

# Dataset

This project uses the **Fashion Product Images (Small)** dataset available on Kaggle.

Dataset Contents:

* Product Images
* Product Metadata
* Gender
* Master Category
* Sub Category
* Article Type
* Base Colour
* Season
* Usage

---

# Repository Structure

```text
AI-Product-Intelligence-System/
│
├── notebook/
│   └── AI_Product_Intelligence_System.ipynb
│
├── report/
│   └── AI_Product_Intelligence_Report.pdf
│
├── screenshots/
│   ├── task1_input.png
│   ├── task1_output.png
│   ├── task2_output.png
│   ├── task3_query.png
│   └── task3_output.png
│
├── requirements.txt
├── README.md
├── LICENSE
└── .gitignore
```

---

# How to Run

## 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/AI-Product-Intelligence-System.git
cd AI-Product-Intelligence-System
```

---

## 2. Download the Dataset

Download the **Fashion Product Images (Small)** dataset from Kaggle.

Extract it so the folder structure becomes:

```text
fashion-product-images-small/
│
├── images/
│   ├── 10000.jpg
│   ├── 10001.jpg
│   └── ...
│
└── styles.csv
```

---

## 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

or

```bash
jupyter lab
```

Open:

```text
notebook/AI_Product_Intelligence_System.ipynb
```

---

## 5. Configure Dataset Path

Update the dataset paths in the notebook.

```python
DATASET_PATH = "path/to/fashion-product-images-small"

IMAGE_PATH = os.path.join(DATASET_PATH, "images")
CSV_PATH = os.path.join(DATASET_PATH, "styles.csv")
```

---

## 6. Configure Dataset Size

For demonstration purposes, the notebook processes only the **first 500 products** by default.

```python
sample_df = df.head(500).reset_index(drop=True)
```

To process the **entire dataset**, replace it with:

```python
sample_df = df.reset_index(drop=True)
```

> **Note:** Running on the full dataset significantly increases embedding generation time. Using a GPU is highly recommended.

---

## 7. Run the Notebook

Run all notebook cells sequentially.

The notebook is organized into:

* **Task 1** – Smart Product Recommendation
* **Task 2** – Duplicate Product Detection
* **Task 3** – Reverse Product Search

---

## Running on Kaggle (Recommended)

1. Upload or attach the Fashion Product Images dataset.
2. Enable **GPU** from:

```
Notebook Settings
        ↓
Accelerator
        ↓
GPU
```

3. Run all notebook cells.

---

# Results

## Task 1 – Smart Product Recommendation

### Input Product

![Task 1 Input](screenshots/task1_input.png)

The selected product acts as the input for all recommendation approaches, ensuring a fair comparison between versions.

---

### Recommended Products (Detailed View)

![Task 1 Recommendations](screenshots/task1_output.png)

The recommendation engine filters compatible product categories and ranks them using metadata-based compatibility scoring.

---

### Recommended Products (Image Gallery)

![Task 1 Gallery](screenshots/task1_gallery.png)

A visual representation of the recommended complementary products.

---

## Task 2 – Duplicate Product Detection

![Task 2 Output](screenshots/task2_output.png)

Using CLIP image embeddings and cosine similarity, visually similar products are detected and grouped. This enables duplicate removal and creation of a unique product catalog.

---

## Task 3 – Reverse Product Search

### Search Query

![Task 3 Query](screenshots/task3_query.png)

The user provides a natural language description of the desired product.

---

### Search Results

![Task 3 Results](screenshots/task3_output.png)

The text query is converted into a CLIP text embedding and compared against all image embeddings to retrieve the most visually relevant products.

---

# Future Improvements

* Replace brute-force cosine similarity with **FAISS** for scalable vector search.
* Automatically generate compatibility mappings from dataset metadata.
* Fine-tune CLIP embeddings for fashion-specific retrieval.
* Build a web application using **React + FastAPI** or **Streamlit**.
* Support image-to-image product search.
* Deploy as an online fashion assistant.

---

# Author

**Renet Reji**

GitHub: https://github.com/YOUR_USERNAME

LinkedIn: https://linkedin.com/in/YOUR_LINKEDIN_PROFILE
