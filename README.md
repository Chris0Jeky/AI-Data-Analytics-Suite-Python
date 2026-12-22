# 🧠 AI-Powered Analytics: Student Performance & Fake News Detection

<div align="center">

![Python](https://img.shields.io/badge/Python-3.8--3.11-blue.svg)
![PyTorch](https://img.shields.io/badge/PyTorch-2.0-orange.svg)
![scikit-learn](https://img.shields.io/badge/scikit--learn-latest-green.svg)
![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)
![Status](https://img.shields.io/badge/Status-Complete-success.svg)

<h3>Coursework exploration of machine learning and deep learning for education and media analysis</h3>

[🚀 Local demo](#quick-start) | [📊 Recorded results](#results) | [📖 Coursework material](#coursework-material) | [🔧 Installation](#installation)

</div>

---

## 🌟 Project Highlights

<table>
<tr>
<td width="50%">

### 📚 Student Performance Prediction
- **Recorded R² of 0.68** with a random forest
- Handles corrupted & missing data
- Coursework feature-importance analysis

</td>
<td width="50%">

### 📰 Fake News Detection
- **Recorded 99.99% and 97.37% accuracy** in two saved LSTM runs
- GloVe embeddings for semantic understanding
- Exploratory text-classification workflow

</td>
</tr>
</table>

## 🎯 Key Achievements

- ✅ **Dual-Algorithm Approach**: Coursework spanning traditional ML and deep learning
- ✅ **Interactive walkthrough**: A Streamlit interface for exploring the project narrative
- ✅ **Data preparation**: Notebooks and course material covering cleaning and exploratory analysis
- ✅ **Recorded results**: Metrics and visualisations preserved from the coursework and demo

## 🏗️ Architecture Overview

<div align="center">

```mermaid
graph LR
    A[Raw Data] --> B[Data Preprocessing]
    B --> C{Task Type}
    C -->|Student Performance| D[Feature Engineering]
    C -->|Fake News| E[Text Processing]
    D --> F[Random Forest]
    E --> G[LSTM + GloVe]
    F --> H[R² 0.68]
    G --> I[99.99% and 97.37% accuracy]
```

</div>

## 📊 Results

The figures below are recorded coursework/demo results. They are not presented as a current,
independently reproducible benchmark or as evidence of a production model.

They were read from the output saved in the notebooks. Earlier versions of this README gave an R² of 0.98,
an RMSE of 3.28 and 99.73% accuracy for the student model. No saved run shows those figures.

### Student Performance Prediction

Random forests from scikit-learn, trained on 80% of 11,123 rows and tested on the other 2,225.
Source: [`notebooks/student_performance_analysis.ipynb`](notebooks/student_performance_analysis.ipynb).

| Task | Result on the test rows |
|------|-------------------------|
| Exact exam score | R² 0.68, RMSE 2.15 |
| Nine grade bands | 78.34% accuracy, macro F1 0.61 |
| Five bands of ten marks | 90.56% accuracy, macro F1 0.60 |

The five-band accuracy flatters the model: 1,833 of the 2,225 test scores (82%) are in the 60s, so always
answering "60-69" would already score 82%.

### Fake News Detection

An LSTM in PyTorch with GloVe embeddings, five epochs on 44,898 articles, scored on the 20% held out.

| Saved run | Accuracy | Precision | Recall | Training time |
|-----------|----------|-----------|--------|---------------|
| [`student_performance_analysis.ipynb`](notebooks/student_performance_analysis.ipynb), which also holds part two | 99.99% | 100.00% | 99.98% | 17.88 s |
| [`fake_news_detection.ipynb`](notebooks/fake_news_detection.ipynb) | 97.37% | 95.34% | 99.29% | 130.92 s |

Neither figure says much about news from elsewhere. In this dataset 21,234 of the 21,417 real articles
name Reuters in their first lines, against 3 of the 23,481 fake ones, and the cleaning step keeps the word.
A model can score well by looking for it.

## 🔧 Installation

The pinned [requirements](requirements.txt) include `tensorflow==2.13.0`, whose
[tested build configurations](https://www.tensorflow.org/install/source#tested_build_configurations)
list Python **3.8–3.11**. Use **CPython 3.11** for the commands below. Python 3.12 and
newer are outside that tested range and need separate dependency validation.

The Python badge reflects TensorFlow 2.13's published range, not a verified full-project or
platform support matrix.

```bash
git clone https://github.com/Chris0Jeky/AI-Data-Analytics-Suite-Python.git
cd AI-Data-Analytics-Suite-Python
```

Create and activate the environment on macOS or Linux:

```bash
python3.11 -m venv venv
source venv/bin/activate
```

Or on Windows with PowerShell and the Python launcher:

```powershell
py -3.11 -m venv venv
.\venv\Scripts\Activate.ps1
```

With that environment active, install the dependencies:

```bash
python -m pip install -r requirements.txt

# Optional: download GloVe embeddings for experiments that need them
wget http://nlp.stanford.edu/data/glove.6B.zip
unzip glove.6B.zip -d data/
```

`setup.sh` is optional and uses the shell's unqualified `python`; it does not select or
enforce this version range. Check `python --version` before using it. On Windows, use
the PowerShell environment commands above and the dependency-install command instead.

## 🚀 Quick Start

### Option 1: Run Interactive Demo
```bash
python -m streamlit run demo.py
```

Streamlit opens the local demo in a browser. The interface uses embedded example data and
simulated heuristic outputs to illustrate the coursework; it does not load a shipped trained model
or perform a validated real-world fake-news assessment. The scores it displays are examples too, and some
of them (98% R², 99.73%) do not match the recorded results above.

### Coursework Notebooks

The source notebooks and the copies under `notebooks/` are preserved coursework artifacts for
inspection. They contain historical relative-path assumptions across the two coursework parts and
are not documented as runnable entry points until those paths are reconciled.

## 📁 Project Structure

```
├── 📁 Part one - Machine Learning/  # Source coursework notebooks and student-performance data
├── 📁 Part Two - Deep Learning/    # Source coursework notebooks and fake/true article data
├── 📁 notebooks/
│   ├── student_performance_analysis.ipynb  # Preserved copy; see note above
│   └── fake_news_detection.ipynb            # Preserved copy; see note above
├── 📁 data/                # Empty raw/processed placeholders for local experiments
├── 📁 results/
│   ├── figures/             # Placeholder for generated figures
│   └── models/              # Placeholder for local model output
├── 📄 demo.py              # Streamlit interactive walkthrough
├── 📄 requirements.txt      # Pinned Python dependencies
├── 📄 RELICENSING.md        # Licence/provenance decision record
└── 📄 README.md
```

There is no `src/` Python package or importable model API in this repository. The Streamlit demo is
the only documented runnable entry point.

## 📖 Coursework Material

The submitted report, original notebooks, datasets, and `Submission Files/` directory are
preserved as coursework evidence. Their names and content are intentionally not normalised by this
repository-maintenance pass.

## 🛠️ Technologies Used

<div align="center">

| Category | Technologies |
|----------|-------------|
| **Languages** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white) |
| **ML/DL** | ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikit-learn&logoColor=white) |
| **Data** | ![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white) |
| **Visualization** | ![Matplotlib](https://img.shields.io/badge/Matplotlib-11557c?style=flat) ![Seaborn](https://img.shields.io/badge/Seaborn-3776AB?style=flat) |
| **NLP** | ![NLTK](https://img.shields.io/badge/NLTK-154f3c?style=flat) GloVe Embeddings |

</div>

## 📈 Performance Metrics

### Part 1: Features the exam score model relies on most

| Feature | Importance |
|---------|------------|
| Attendance | 32.8% |
| Hours_Studied | 22.1% |
| Previous_Scores | 9.1% |
| Tutoring_Sessions | 3.8% |
| Physical_Activity | 3.2% |

### Part 2: The 99.99% run, epoch by epoch

| Epoch | Training loss | Validation loss | Validation accuracy |
|-------|---------------|-----------------|---------------------|
| 1 | 0.5252 | 0.0860 | 98.11% |
| 2 | 0.0319 | 0.0036 | 99.91% |
| 3 | 0.0149 | 0.0024 | 99.96% |
| 4 | 0.0049 | 0.0018 | 99.94% |
| 5 | 0.0028 | 0.0006 | 99.99% |

## 🎨 Visualizations

The project includes comprehensive visualizations:
- 📊 Feature correlation heatmaps
- 📈 Learning curves and model performance
- 🎯 Confusion matrices
- 📉 Feature importance rankings
- 🔍 Data distribution analyses

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request. For major changes, please open an issue first to discuss what you would like to change.

## 📄 License

This project is licensed under GPL-3.0-only; see [LICENSE](LICENSE) and [RELICENSING.md](RELICENSING.md).

## 🙏 Acknowledgments

- **Datasets**: 
  - Student Performance Data from [Kaggle](https://www.kaggle.com/datasets/nikhil7280/student-performance-multiple-linear-regression)
  - Fake News Dataset from [Kaggle](https://www.kaggle.com/datasets/clmentbisaillon/fake-and-real-news-dataset)
- **Pre-trained Models**: GloVe embeddings from Stanford NLP
- **Course**: CST3133 - Advanced Topics in Data Science and Artificial Intelligence

## 📧 Contact

**Chris Tcaci** - [LinkedIn](https://linkedin.com/in/chris-tcaci) | [GitHub](https://github.com/Chris0Jeky)

---

<div align="center">
<b>⭐ If you found this project helpful, please consider giving it a star!</b>
</div>
