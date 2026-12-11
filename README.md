<div align="center">

# 🎓 Student Result Prediction using Decision Tree

[![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)
[![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=plotly&logoColor=white)](https://matplotlib.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)

*A clean, beginner-friendly Machine Learning implementation demonstrating **Decision Tree Classification**, rule extraction, real-time student outcome prediction, and tree visualization.*

</div>

---

## 📌 Table of Contents
- [Overview](#-overview)
- [Workflow Architecture](#-workflow-architecture)
- [Dataset Structure](#-dataset-structure)
- [Getting Started](#-getting-started)
- [Sample Output](#-sample-output)
- [Project Structure](#-project-structure)
- [Future Improvements](#-future-improvements)
- [License](#-license)

---

## 📖 Overview

This repository demonstrates how a **Decision Tree Classifier** learns decision boundaries from student academic metrics (`StudyHours` and `Attendance`) to classify whether a student will **Pass** or **Fail**.

### ✨ Key Features
- **Entropy-Based Splitting:** Uses Information Gain (`criterion='entropy'`) to find optimal feature splits.
- **Interpretable Rules:** Exports human-readable `if-else` decision logic via `export_text`.
- **Instant Inference:** Evaluates unseen student records with a structured `pandas` DataFrame.
- **Visual Tree Plot:** Generates a color-coded decision tree diagram using `plot_tree` and `matplotlib`.

---

## 🔄 Workflow Architecture

```mermaid
flowchart LR
    A[📊 Raw Student Data] --> B[🐼 Pandas DataFrame]
    B --> C[⚙️ Feature & Label Split<br/>X: StudyHours, Attendance<br/>y: Result]
    C --> D[🌳 DecisionTreeClassifier<br/>criterion='entropy']
    D --> E[📜 Text Rules<br/>export_text]
    D --> F[🎯 New Prediction<br/>StudyHours=4, Attendance=80]
    D --> G[🖼️ Visual Tree Plot<br/>plot_tree]
```

---

## 📊 Dataset Structure

The model is trained on a sample dataset of **10 students**:

| Student ID | StudyHours (`X₁`) | Attendance % (`X₂`) | Result (`y`) |
| :---: | :---: | :---: | :---: |
| 1 | 1 | 50 | ❌ Fail |
| 2 | 2 | 60 | ❌ Fail |
| 3 | 2 | 80 | ❌ Fail |
| 4 | 4 | 78 | ✅ Pass |
| 5 | 3 | 85 | ✅ Pass |
| 6 | 5 | 90 | ✅ Pass |
| 7 | 6 | 82 | ✅ Pass |
| 8 | 7 | 95 | ✅ Pass |
| 9 | 6 | 70 | ✅ Pass |
| 10 | 3 | 65 | ❌ Fail |

---

## 🚀 Getting Started

### 1. Prerequisites
Ensure you have **Python 3.8+** installed on your system.

### 2. Clone the Repository
```bash
git clone https://github.com/your-username/student-decision-tree.git
cd student-decision-tree
```

### 3. Install Dependencies
```bash
pip install pandas scikit-learn matplotlib
```

### 4. Run the Script
```bash
python decision_tree_students.py
```

---

## 💻 Sample Output

### Console Output
```text
|--- StudyHours <= 2.50
|   |--- class: Fail
|--- StudyHours >  2.50
|   |--- Attendance <= 67.50
|   |   |--- class: Fail
|   |--- Attendance >  67.50
|   |   |--- class: Pass

Predicted Result: Pass
```

### Tree Visualization
Running the script opens a `matplotlib` window displaying the decision nodes, entropy values, sample counts, and class distributions (`Fail` vs. `Pass`).

> 💡 **Tip:** To save the plot directly to your repository for embedding here, add `plt.savefig("decision_tree.png", dpi=300)` before `plt.show()` and reference `![Decision Tree](decision_tree.png)`.

---

## 📁 Project Structure

```text
student-decision-tree/
├── decision_tree_students.py   # Main training, inference, and plotting script
└── README.md                   # Project documentation
```

---

## 🔮 Future Improvements
- [ ] Expand dataset size and load records dynamically from a `.csv` file.
- [ ] Add `train_test_split` with `accuracy_score` and a `confusion_matrix`.
- [ ] Compare `entropy` vs. `gini` impurity criteria and tune `max_depth`.

---

## 📄 License

This project is open-source and available under the [MIT License](https://opensource.org/licenses/MIT).
