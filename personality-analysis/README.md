# Personality Type Prediction - Introvert vs Extrovert Classification
# 个性类型预测 - 内向与外向分类

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)](https://jupyter.org/)
[![Polars](https://img.shields.io/badge/Polars-DataFrame-orange.svg)](https://pola.rs/)
[![Lets-Plot](https://img.shields.io/badge/Lets--Plot-Visualization-green.svg)](https://lets-plot.org/)
[![CatBoost](https://img.shields.io/badge/CatBoost-ML-orange.svg)](https://catboost.ai/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

---

## 📖 Project Overview / 项目概述

This individual assignment project predicts whether a person is an introvert or extrovert based on their social life information using CatBoost machine learning algorithm. The project follows strict requirements including Polars for data manipulation and Lets-Plot for visualization.

这个个人作业项目使用 CatBoost 机器学习算法，根据个人的社交生活信息预测其是内向型还是外向型。项目遵循严格的要求，包括使用 Polars 进行数据操作，使用 Lets-Plot 进行可视化。

---

## 🎯 Objectives / 项目目标

| Objective / 目标 | Description / 描述 |
|----------------|-------------------|
| **Data Processing** | Use Polars for all DataFrame operations |
| **Visualization** | Create plots using Lets-Plot library |
| **Machine Learning** | Build classification model using CatBoost |
| **Prediction** | Predict introvert vs extrovert personality type |

---

## 📊 Dataset / 数据集

| Attribute / 属性 | Value / 值 |
|----------------|-------------|
| **File Name** | personality-data.csv |
| **Records** | Multiple personality records |
| **Features** | Social life indicators |
| **Target** | Introvert/Extrovert classification |
| **Data Type** | CSV |
| **File Size** | ~105 KB |

### Feature Categories / 特征类别

| Category / 类别 | Variables / 变量 |
|---------------|-----------------|
| **Social Life** | Social activities, interactions |
| **Behavioral** | Behavioral patterns and preferences |
| **Demographic** | Age, occupation, etc. |
| **Personality** | Target variable (Introvert/Extrovert) |

---

## 🛠️ Technologies Used / 使用的技术

| Technology / 技术 | Purpose / 用途 | Version / 版本 |
|-----------------|---------------|--------------|
| **Python** | Programming language | 3.8+ |
| **Polars** | DataFrame operations | Latest |
| **Lets-Plot** | Data visualization | Latest |
| **CatBoost** | Machine learning classification | Latest |
| **Jupyter** | Interactive notebook | Latest |

---

## 📁 Project Structure / 项目结构

```
personality-analysis/
├── 📓 assignment.ipynb              # Main Jupyter notebook
├── 📊 data/
│   └── personality-data.csv         # Dataset
├── 📄 README.md                     # This file
└── 📄 requirements.txt              # Python dependencies
```

---

## 🚀 Quick Start / 快速开始

### 1. Clone Repository / 克隆仓库

```bash
git clone https://github.com/Moshenluo/personality-analysis.git
cd personality-analysis
```

### 2. Create Virtual Environment / 创建虚拟环境

**Windows:**
```bash
python -m venv venv
venv\Scripts\activate
```

**Mac/Linux:**
```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies / 安装依赖

```bash
pip install -r requirements.txt
```

### 4. Run Analysis / 运行分析

```bash
jupyter notebook assignment.ipynb
```

---

## 📝 Assignment Requirements / 作业要求

### Required Libraries / 必需库

Only the following libraries can be used:

只能使用以下库：

- **Polars** - For all DataFrame operations
- **Lets-Plot** - For all visualizations
- **CatBoost** - For machine learning model

### File Structure / 文件结构

The notebook must follow this structure:

Notebook 必须遵循此结构：

```
assignment.ipynb          # Main notebook
data/
  └── personality-data.csv  # Dataset in subdirectory
```

### Execution Requirements / 执行要求

**Important:** Before submission, run:
**重要：** 提交前，请运行：

```
Kernel → Restart Kernel and Run All Cells
```

**Note:** Students who submit notebooks that do not run top-to-bottom without errors will not get full points.

**注意：** 提交无法从头到尾无错误运行的 Notebook 的学生将无法获得满分。

---

## 💻 Code Structure / 代码结构

### Expected Sections / 预期部分

| Section / 部分 | Description / 描述 |
|--------------|------------------|
| **Data Loading** | Load CSV using Polars |
| **Data Exploration** | Initial data inspection |
| **Data Visualization** | Create plots with Lets-Plot |
| **Data Preprocessing** | Clean and prepare data |
| **Model Training** | Train CatBoost classifier |
| **Model Evaluation** | Evaluate model performance |
| **Predictions** | Make predictions on test data |
| **Conclusion** | Summarize findings |

---

## 📊 Expected Visualizations / 预期可视化

| Plot Type / 图表类型 | Purpose / 目的 |
|-------------------|--------------|
| **Distribution Plots** | Show feature distributions |
| **Correlation Heatmap** | Feature relationships |
| **Class Balance** | Introvert vs Extrovert counts |
| **Feature Importance** | Most predictive features |
| **Model Performance** | Accuracy, precision, recall |

---

## 📈 Model Evaluation / 模型评估

### Metrics / 评估指标

| Metric / 指标 | Description / 描述 |
|-------------|------------------|
| **Accuracy** | Overall prediction accuracy |
| **Precision** | Precision for each class |
| **Recall** | Recall for each class |
| **F1-Score** | Harmonic mean of precision and recall |
| **Confusion Matrix** | True/false positives and negatives |

---

## ⚠️ Important Notes / 重要注意事项

### Library Restrictions / 库限制

❌ **Cannot use:**
- Pandas
- Matplotlib
- Seaborn
- Any other DataFrame/plotting libraries

✅ **Must use:**
- Polars (DataFrame operations)
- Lets-Plot (visualizations)
- CatBoost (machine learning)

### File Organization / 文件组织

- Dataset must be in `data/` subdirectory
- Notebook must be in root directory
- No additional files allowed

### Grading Criteria / 评分标准

| Criteria / 标准 | Points / 分数 |
|---------------|-------------|
| Polars usage | 30 points |
| Lets-Plot visualizations | 30 points |
| CatBoost implementation | 30 points |
| Code quality and structure | 10 points |
| **Total** | **100 points** |

---

## 📄 License / 许可证

This project is licensed under the MIT License.

本项目采用 MIT 许可证。

---

## 👤 Author / 作者

**Course:** SDSC 8009
**Assignment Type:** Individual Assignment
**Institution:** City University of Hong Kong (Dongguan)
**Total Points:** 30 points

---

## 📧 Contact / 联系方式

**GitHub:** https://github.com/Moshenluo
**Repository:** https://github.com/Moshenluo/personality-analysis

---

**⭐ If you find this project helpful, please give it a star!**

**⭐ 如果觉得这个项目有帮助，请给一个 Star！**

---

*Last updated: 2026-03-13*
*最后更新：2026-03-13*
