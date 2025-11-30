# 🧬 BioChatbot-Transformer
**Fine-tuning Transformer Models for Biomedical Conversational AI**

This repository contains the code, data preparation, and experiments for my course project on **transformer fine-tuning**. The goal is to build a **biomedical question-answering chatbot** by fine-tuning a pretrained language model on domain-specific datasets (e.g., PubMedQA, MedDialog).  

---

## 🎯 Project Objective
To fine-tune a transformer-based model (such as `Flan-T5` or `BioBERT`) for **biomedical dialogue generation and question answering**, and to evaluate how domain fine-tuning improves accuracy, fluency, and contextual relevance compared to a general-purpose model (e.g., GPT-4).

---

## 🧩 Background
The biomedical field generates massive amounts of unstructured text (papers, clinical notes, drug information).  
Retrieving and interpreting this information efficiently can benefit from **domain-adapted LLMs**.

This project demonstrates:
- Data collection and cleaning of biomedical Q&A datasets  
- Fine-tuning of transformer models using the Hugging Face framework  
- Quantitative and qualitative evaluation  
- (Not decided yet) Integration into a prototype chatbot interface via Gradio or LangChain  

---

## 🧠 Methodology
1. **Dataset preparation:** Load and preprocess PubMedQA or MedDialog datasets.
2. **Baseline model:** Run zero-shot predictions using a pretrained `Flan-T5-small`.
3. **Fine-tuning:** Train the model on the biomedical dataset using `transformers` and `Seq2SeqTrainer`.
4. **Evaluation:**  
   - Quantitative metrics: ROUGE, BLEU, F1  
   - Qualitative comparison with GPT-4 responses  
5. **Demo:** Optional Gradio interface for user Q&A. (further project plans)

---

## 🧰 Tech Stack
- **Language:** Python  
- **Environment:** Vs Code + Jupyter Notebook  
- **Frameworks:** PyTorch, Hugging Face Transformers, Datasets, Evaluate, Gradio  
- **Evaluation:** ROUGE, BLEU, scikit-learn  

---
