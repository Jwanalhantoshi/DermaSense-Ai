# DermaSense-Ai
# DermaSense AI

**AI-Powered Skin Analysis and Personalized Skincare Planning**

Course project for **Machine Learning (CSC 418)**
Shaqra University, College of Computing & Information Technology
Kingdom of Saudi Arabia, Ministry of Education

**Live Demo:** https://dermasense-ai-thfgt2rzpgtntu4oapp9pjk.streamlit.app/

---

## Team

- Danah Abdullah
- Htwn Alangry ([@htoon99933-star](https://github.com/htoon99933-star))
- Jwan Bjad Alhantoshi ([@Jwanalhantoshi](https://github.com/Jwanalhantoshi))
- Doha Ahmed

**Supervised by:** Dr. Samia Dardouri ([@samiadardouri](https://github.com/samiadardouri))

---

## Abstract

DermaSense AI classifies close-up skin images into five categories and provides personalized skincare recommendations.

## Problem Definition

People often struggle to identify visible skin concerns and choose a suitable skincare routine.

## Machine Learning Solution

We compared an **RBF Support Vector Machine (SVM)** and a **Decision Tree** to classify five skin conditions:

- Acne
- Blackheads
- Dark spots
- Pores
- Wrinkles

## Dataset

- **Source:** Kaggle Skin v2 dataset
- **Size:** 3,000 images, with 600 images per class
- **Target variable:** Skin condition (Acne, Blackheads, Dark Spots, Pores, Wrinkles)

## Methodology

### Data preprocessing

1. Images were loaded with **OpenCV** and converted to RGB.
2. Images were resized to **224 × 224** and normalized.
3. **MobileNetV2** was used as a feature extractor, producing **1,280 features per image**.
4. A **stratified split** was used: **2,400 training images** and **600 test images**.

### Models

| Model | Configuration |
|-------|---------------|
| SVM | Feature scaling, RBF kernel, C = 5 |
| Decision Tree | Maximum depth = 12 |

## Results

| Metric / Class | SVM (RBF, C=5.0) | Decision Tree (depth=12) |
|----------------|:----------------:|:------------------------:|
| **Test Accuracy** | **93.17%** | 74.33% |
| Acne (P / R / F1) | 0.89 / 0.92 / 0.91 | 0.61 / 0.63 / 0.62 |
| Blackheads (P / R / F1) | 0.88 / 0.88 / 0.88 | 0.67 / 0.70 / 0.68 |
| Dark spots (P / R / F1) | 0.93 / 0.91 / 0.92 | 0.69 / 0.69 / 0.69 |
| Pores (P / R / F1) | 0.99 / 1.00 / 1.00 | 0.91 / 0.90 / 0.90 |
| Wrinkles (P / R / F1) | 0.97 / 0.96 / 0.96 | 0.86 / 0.80 / 0.83 |
| Macro-average F1 | 0.93 | 0.74 |

*P = Precision, R = Recall, F1 = F1-score.*

The SVM clearly outperformed the Decision Tree and achieved **100% recall for pores**. It was selected as the model used in the application.

## Web Application

The application was built with **Streamlit** and is available here: [DermaSense AI Live Demo](https://dermasense-ai-thfgt2rzpgtntu4oapp9pjk.streamlit.app/)

It analyzes a skin image and provides:

- Predicted skin condition with a confidence score
- Personalized treatment regimen
- Weekly skincare schedule
- Nutrition plan
- Confidence chart

Other features of the app:

- Sign in and create account (English and Arabic interface)
- Main dashboard with hydration, scan, cart, and model accuracy overview
- Hydration tracker
- Smart Derm Clinic
- Skincare store
- Scan history
- About project page

## Limitations and Insights

- Evaluation used a single train/test split, without cross-validation or a separate validation set.
- Acne and blackheads were frequently confused.
- Performance may vary across lighting conditions, cameras, and skin tones.

## Future Improvements

- Apply cross-validation.
- Collect more diverse images.
- Improve acne and blackhead classification.
- Support multiple skin conditions per image.

## Disclaimer

DermaSense AI is an educational project. It is **not a medical device** and does not replace professional dermatological advice.

## Acknowledgments

We thank our instructor, **Dr. Samia Dardouri**, for her supervision and guidance throughout this project.
