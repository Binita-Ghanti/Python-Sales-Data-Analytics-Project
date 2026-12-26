# 📊 Customer Sales Data Analysis

A Python-based data analysis project focused on inspecting, cleaning, understanding, and visualising customer sales data. This project maintains separate folders for raw and cleaned datasets and organises analysis notebooks according to their tasks.

## 📁 Project Structure

```text
binita_project/
│
├── 📂 DATA/
│   ├── 📂 Clean DATA/
│   │   └── 📄 cleaned_customer_sales_data.csv
│   │
│   └── 📂 Raw DATA/
│       └── 📄 messy_customer_sales_data.csv
│
├── 📂 Data visualisation/
│   └── 📓 Data_Exploratory_Visualisation.ipynb
│
├── 📂 Notebooks/
│   ├── 📂 __pycache__/
│   ├── 📓 data_cleaning.ipynb
│   ├── 📓 data_inspection.ipynb
│   ├── 🐍 Data_loader.py
│   └── 📓 Data_understanding.ipynb
│
├── 📄 README.md
└── 📄 Requirement.txt
```

## 🎯 Project Overview

This project demonstrates a complete customer sales data analysis workflow:

1. 📥 **Data Loading** – Loading the original sales dataset for analysis.
2. 🔍 **Data Inspection** – Inspecting the dataset structure, columns, data types, and data quality.
3. 🧹 **Data Cleaning** – Cleaning the raw data and saving the processed dataset separately.
4. 📊 **Data Understanding** – Exploring the cleaned dataset and identifying useful patterns.
5. 📈 **Data Visualisation** – Creating visual representations to understand customer sales data.

The exact cleaning operations, analysis questions, and visualisations depend on the code and contents of the notebooks.

## 📂 Dataset

The project contains two CSV files:

- 📁 `DATA/Raw DATA/messy_customer_sales_data.csv` – The original dataset used as input for the analysis.
- 📁 `DATA/Clean DATA/cleaned_customer_sales_data.csv` – The cleaned dataset produced during data preparation.

💡 **Note:** The original raw dataset should remain unchanged so that the cleaning process can be repeated whenever required.

## 🛠️ Tools and Technologies

The project uses Python and Jupyter Notebook for data analysis.

Technologies commonly used in this workflow include:

- 🐍 **Python** – Main programming language.
- 📓 **Jupyter Notebook** – Interactive environment for data analysis.
- 🐼 **Pandas** – Data manipulation and analysis.
- 🔢 **NumPy** – Numerical operations.
- 📊 **Matplotlib** – Data visualisation.
- 🎨 **Seaborn** – Statistical data visualisation.

Check `Requirement.txt` and the notebooks for the exact packages used in this project.

## 🚀 Getting Started

### 1️⃣ Clone or Download the Project

Download the project and open a terminal inside the project root directory (`binita_project`).

### 2️⃣ Create a Virtual Environment

```bash
python -m venv .venv
```

**For Windows:**

```bash
.venv\Scripts\activate
```

**For macOS/Linux:**

```bash
source .venv/bin/activate
```

### 3️⃣ Install Dependencies

Install the required Python libraries:

```bash
pip install -r Requirement.txt
```

### 4️⃣ Launch Jupyter Notebook

```bash
jupyter notebook
```

Open the notebooks and follow the suggested workflow below.

## 📚 Workflow / Notebook Guide

| File Name | Description |
|---|---|
| 🐍 `Notebooks/Data_loader.py` | Python module for loading data. |
| 🔍 `Notebooks/data_inspection.ipynb` | Initial inspection of the source dataset. |
| 🧹 `Notebooks/data_cleaning.ipynb` | Data-cleaning operations and preparation. |
| 📊 `Notebooks/Data_understanding.ipynb` | Further exploration and understanding of the dataset. |
| 📈 `Data visualisation/Data_Exploratory_Visualisation.ipynb` | Exploratory data visualisation and analysis. |

▶️ Run the notebooks in the appropriate order whenever one notebook depends on the output of another. Run Jupyter from the project root to ensure relative file paths work correctly.

## 📦 Project Output

The cleaned dataset is stored at:

```text
DATA/Clean DATA/cleaned_customer_sales_data.csv
```

The visual analysis is available at:

```text
Data visualisation/Data_Exploratory_Visualisation.ipynb
```


## 👨‍💻 Author

**Project Name:** Customer Sales Data Analysis

**Author:** Binita Ghanti

**Language:** Python

**Project Type:** Data Analysis & Data Visualisation

---

⭐ **Thank you for visiting this project!**

Happy Learning and Happy Coding! 🚀
