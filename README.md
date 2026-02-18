# Dynamic Weighting for Ensemble Learning

This project explores an effective approach to **ensemble learning using dynamic weighting**, applied to **plant leaf disease detection**.
Instead of assigning fixed weights to individual models, the ensemble dynamically adjusts weights based on model performance to improve overall prediction accuracy.

## 📄 Research Paper
If you are interested in a **detailed research paper** explaining the methodology, experiments, and results, and want **trained model** feel free to contact me:

📧 **Mail:** `arun.op.prajapati@gmail.com`

🔗 **Dataset URL:**
https://www.kaggle.com/datasets/mohitsingh1804/plantvillage

## 🏗️ Project Structure

This repository contains Jupyter notebooks implementing different deep learning models and the ensemble approach:

- `Inception.ipynb` - Implementation using Inception architecture
- `Resnet101.ipynb` - Implementation using ResNet-101 architecture
- `VGG_16.ipynb` - Implementation using VGG-16 architecture
- `VGG_19.ipynb` - Implementation using VGG-19 architecture
- `MoE.ipynb` - Mixture of Experts ensemble with dynamic weighting approach

## 🚀 Getting Started

### Prerequisites

- Python 3.7+
- TensorFlow 2.x
- Jupyter Notebook
- Required Python packages (see installation below)

### Installation

1. Clone this repository:
```bash
git clone <repository-url>
cd Dynamic-weighting-for-ensemble-learning
```

2. Install required packages:
```bash
pip install tensorflow keras matplotlib numpy pandas
```

### Dataset Setup

1. Download the PlantVillage dataset from [Kaggle](https://www.kaggle.com/datasets/mohitsingh1804/plantvillage)
2. Extract the dataset to maintain the directory structure expected by the notebooks:
```
plantvillage/
├── PlantVillage/
│   ├── train/
│   └── val/
```

3. Update the `DATA_DIR` variable in the notebooks to point to your dataset location.

### Running the Notebooks

1. Start Jupyter Notebook:
```bash
jupyter notebook
```

2. Open any of the model notebooks (Inception.ipynb, Resnet101.ipynb, VGG_16.ipynb, VGG_19.ipynb)
3. Run the cells sequentially to train individual models

4. For the ensemble approach, open `MoE.ipynb` and follow the instructions to combine the trained models with dynamic weighting

## 📈 Methodology

The project implements:
- Individual CNN architectures (Inception, ResNet-101, VGG-16, VGG-19) for plant disease classification
- Dynamic weighting mechanism that adjusts model contributions based on performance
- Data augmentation techniques for improved generalization
- Comprehensive evaluation metrics

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📧 Contact

For questions or collaborations:
- Email: arun.op.prajapati@gmail.com
