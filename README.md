# ML-Based DDoS Attack Detection

Binary classification of network traffic as **Normal** or **Attack** 
using the CICDDoS2019 dataset and three machine learning models.

## Overview
Traditional firewalls struggle against novel DDoS attacks. This project 
applies machine learning to classify network traffic flows, enabling 
faster and more accurate intrusion detection.

## Dataset
- **Source:** CICDDoS2019
- **Training samples:** 441,134
- **Test samples:** 110,284
- **Features:** 30 network flow features
- **Classes:** Normal (0) vs Attack (1)

## Models Compared
| Model | Accuracy | F1-Score | Train Time | Inference Time | Model Size |
|-------|----------|----------|------------|----------------|------------|
| Dummy Classifier | 83.25% | 90.77% | 0.02s | 0.0012s | 1.14 KB |
| Decision Tree | 99.97% | 99.98% | 12.79s | 0.0027s | 35.78 KB |
| Random Forest | 99.97% | 99.98% | 121.85s | 0.0212s | 6213 KB |
| XGBoost | 99.97% | 99.98% | 13.41s | 0.0067s | 217.64 KB |

## Technologies
- Python, Google Colab
- scikit-learn, XGBoost
- Pandas, NumPy, Seaborn, Matplotlib

## How to Run
1. Clone the repo
2. Upload datasets to Google Drive
3. Open the notebook in Google Colab
4. Update file paths in cell A.2
5. Run all cells
