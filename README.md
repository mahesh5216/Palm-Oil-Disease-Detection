# 🌿 Deep Learning for Palm Oil Disease Detection

An end-to-end Computer Vision system capable of diagnosing 5 specific nutrient deficiencies in Palm Oil leaves with **83% Accuracy**.

![App Interface](app_screenshot.png)

## 🚀 Key Features
*   **Architecture:** ResNet50 (Transfer Learning) fine-tuned on agricultural datasets.
*   **Optimization:** Engineered **Inverse Class Weights** to solve severe data imbalance (Nitrogen deficiency).
*   **Explainability:** Integrated **Grad-CAM** to visualize leaf validation regions.
*   **Deployment:** Custom **Gradio Web App** with a "Glassmorphism" UI, HTML injection, and dual-pipeline support (Webcam + Upload).

## 🛠 Tech Stack
*   **Core:** Python, TensorFlow, Keras
*   **Data Processing:** OpenCV, NumPy, Pandas
*   **Visualization:** Matplotlib, Seaborn (Confusion Matrix)
*   **Interface:** Gradio

## 📊 Performance
*   **Accuracy:** 83% (Validation) vs 20% (Random Baseline).
*   **Precision:** High distinction capability between Magnesium and Potassium deficiencies.

## 💻 How to Run
1. Clone the repository.
2. Install dependencies: `pip install -r requirements.txt`
3. Open `Palm_Oil_Project.ipynb` in Google Colab or Jupyter.
4. Run all cells to launch the Gradio Interface.
