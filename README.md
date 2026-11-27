# 🪽 Hermes

**An early machine-learning experiment in student academic performance.**

Hermes was my first attempt at building an end-to-end machine-learning application using Python, Scikit-learn, and Flask.

I started with a vision that was larger than my experience could support. I relied heavily on AI-assisted development and expected too much from my first project. Although the final result did not meet the standard I had originally imagined, the experience taught me valuable lessons about software development, machine learning, and the responsibility of understanding the code I build.

Hermes represents an early stage of my journey: a project shaped by curiosity, ambition, experimentation, and the realization that using AI to build something is not the same as understanding how it works.

**Status: Development concluded.**

This repository is preserved as an early experiment and learning record. It is no longer under active development.

---

## ✨ Features

- 📊 Exploratory Data Analysis (EDA)
- 🤖 Multiple machine-learning models
  - Logistic Regression
  - Decision Tree
  - Random Forest
  - K-Nearest Neighbors
- 📈 Cross-validation
- 🌲 Feature importance analysis
- ⚙️ Hyperparameter tuning
- 💾 Model persistence using Joblib
- 🌐 Flask web application
- 🖥️ Interactive prediction interface
- 📁 Modular Python package architecture
- 📜 Logging and error handling

## 🏛️ Why Hermes?

In Greek mythology, Hermes is the messenger of the gods.

The name reflected the original idea behind this project: transforming educational data into predictions and communicating those predictions through a web application.

What began as an attempt to build a complete machine-learning system eventually became something more personal — an early lesson in the difference between building with assistance and developing genuine technical understanding.

## 📊 Evaluation Strategy

The project explored several complementary evaluation metrics:

- Accuracy
- Mean Absolute Error (MAE)
- Predictions Within ±1 Grade
- Cross-validation

Using multiple metrics was intended to provide a broader view of model performance, particularly when working with ordered grade categories.

## 🛠️ Tech Stack

- **Language:** Python
- **Web Framework:** Flask
- **Data Processing:** Pandas, NumPy
- **Machine Learning:** Scikit-learn
- **Visualization:** Matplotlib
- **Model Persistence:** Joblib
- **Experimentation:** Jupyter Notebook

## 📂 Project Structure

```text
Hermes/
│
├── app.py
├── config.py
├── requirements.txt
├── README.md
├── CHANGELOG.md
├── ROADMAP.md
│
├── data/
├── docs/
├── experiments/
├── hermes/
│   ├── evaluation.py
│   ├── forms.py
│   ├── models.py
│   ├── prediction.py
│   ├── schema.py
│   ├── utils.py
│   └── visualization.py
│
├── model/
├── notebooks/
├── static/
└── templates/
```

## 🏗️ Architecture

The original architecture documentation is available at:

`docs/architecture.md`

## 🚀 Running Hermes

The source code and application structure are retained in this repository for reference and experimentation.

Refer to `requirements.txt` for the project's Python dependencies.

## 🧭 What I Learned

Hermes taught me lessons that extended beyond machine learning:

- **Understand what you build.** AI-generated code is not a substitute for understanding the underlying implementation.
- **Use AI deliberately.** AI assistance can accelerate development, but its output still needs to be questioned, tested, and understood.
- **Control the scope.** A project's ambition should match the experience and technical understanding available to execute it.
- **Learn through experimentation.** Failed approaches and incomplete implementations can still provide meaningful technical lessons.
- **Know when to stop.** Concluding a project and reflecting on what went wrong can be more valuable than endlessly extending it.

Hermes did not become what I originally envisioned. That is part of its story, and I am choosing to preserve it that way.

## 📜 License

This project is released under the MIT License.
