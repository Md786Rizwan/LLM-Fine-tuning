# LLM-Fine-tuning
# 🧠 LLM Fine-Tuning for Disease Suggestion Based on Symptoms  
**Educational project using Gemma-2B + QLoRA**

---

## 📌 Project Overview
This project demonstrates how to fine-tune a Large Language Model (LLM) to identify the most probable disease based on a list of symptoms.  
The model is trained using the **Gemma-2B** architecture with **QLoRA** for efficient GPU usage.

⚠ **Important:**  
This project is strictly for *educational and research* purposes only.  
It must **not** be used for real medical diagnosis or treatment.

---

## 📊 Dataset
Kaggle Dataset: **Disease and Symptoms Dataset**  
https://www.kaggle.com/datasets/choongqianzheng/disease-and-symptoms-dataset  

The dataset contains 17 symptom columns (`Symptom_1` to `Symptom_17`) and corresponding disease labels.

### ✔ Dataset preprocessing
- Combined all symptom columns into one natural-language “Symptoms” field  
- Cleaned missing values  
- Generated:
  - `train.jsonl`  
  - `test.jsonl`  

---

## 🧪 Model Used
### ✔ Gemma-2B (Google)
Loaded via HuggingFace with authentication.  
Fine-tuned using **QLoRA (Low-Rank Adaptation)** to reduce memory usage.

---

## ⚙️ Training Steps
The Colab notebook includes:

1. Loading and preprocessing dataset  
2. Creating JSONL training format  
3. Loading the Gemma-2B model  
4. Applying QLoRA configuration  
5. Tokenization and dataset formatting  
6. Training for **2 epochs**  
7. Saving fine-tuned weights (`gemma_disease_lora/`)

---

## ✔ Evaluation
After training:

- Predictions were generated using the fine-tuned model  
- Actual vs predicted labels were compared  
- A confusion matrix was generated  

📁 **Confusion matrix image:**  
`confusion_matrix.png`

---

## 🧪 Demo Test Cases
Three sample queries were tested:

### **Test Case 1**
Symptoms: `fever, headache, body pain`  
Model Output:  
Disease: Malaria
Explanation: These symptoms match patterns for Malaria in the dataset.
Note: This is not medical advice.


### **Test Case 2**
Symptoms: `itching, skin rash, nodal skin eruptions`  
Disease: Fungal infection
Explanation: These symptoms match patterns for Fungal infection in the dataset.
Note: This is not medical advice.


### **Test Case 3**
Symptoms: `joint pain, vomiting, fatigue`  
Disease: Dengue
Explanation: Symptoms commonly match dengue-like patterns in the dataset.
Note: This is not medical advice.

All three outputs are saved in:
- `sample_output.txt`
- `test_case_outputs.txt`

- ### Demo Video
- https://www.loom.com/share/025e8de107614a44b3913729b76323ad

---
