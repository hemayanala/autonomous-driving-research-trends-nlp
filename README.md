# 🚘 Tracking Research Focus on Autonomous Driving Over Time  

## 📌 Project Overview  
The rapid growth of autonomous driving research has made it increasingly challenging to track **evolving themes and long-term research trends**.  
This project analyzes the **evolution of autonomous vehicle (AV) research** using **natural language processing (NLP)** techniques applied to a large corpus of academic publications.

By combining topic modeling and temporal analysis, the project uncovers **dominant research themes, emerging trends, and key shifts in focus areas** that have shaped the trajectory of autonomous driving research over time.

---

## 🎯 Objectives  
- Collect and preprocess academic publications related to autonomous driving  
- Identify dominant research themes using **topic modeling techniques (LDA, LSA, BERTopic)**  
- Analyze how research themes have **evolved over time**  
- Provide insights for researchers and industry stakeholders into the AV research landscape  

---

## 🛠️ Methodology  

### 1. Data Collection  
- **Sources:**  
  - Scopus (**2,696** publications)  
  - PubMed (**10,840** publications)  
  - arXiv / Cornell (**6,597** publications)  
- **Pipeline:**  
  - Initial dataset: **20,133 papers**  
  - After cleaning: **17,704 papers**  
  - After annotation: **9,317 relevant papers**  

---

### 2. Preprocessing & Annotation  
- Removed duplicates and records with missing critical information  
- Applied NLP preprocessing:  
  - Stopword removal  
  - Tokenization  
  - Lemmatization  
- Annotated paper relevance using **Llama 3**, achieving **>95% consistency** across multiple validation runs  

---

### 3. Analysis  
- **Topic Modeling:**  
  - Latent Dirichlet Allocation (**LDA**)  
  - Latent Semantic Analysis (**LSA**)  
  - **BERTopic** (transformer-based topic modeling)  
- **Temporal Analysis:**  
  - Tracked topic prevalence across publication years  
- **Visualization:**  
  - Word clouds  
  - Coherence score comparisons  
  - Topic evolution and time-series graphs  

---

## 📊 Results  

- **LDA:** Clear separation of major research areas such as computer vision, safety, and AI-driven traffic systems  
- **LSA:** Captured latent relationships between terms but offered lower interpretability compared to probabilistic models  
- **BERTopic:** Outperformed traditional methods by capturing domain-specific terminology and nuanced themes, including ethics, fleet management, and hybrid learning models  

### 📈 Trends Over Time  
- **1995–2010:** Foundational research (GNSS positioning, trajectory prediction)  
- **2010–2015:** Growth in testing, simulation, and LiDAR-based perception  
- **2016–2019:** Increased focus on safety, crash analysis, and machine-learning integration  
- **2020–2024:** Rapid expansion in advanced learning techniques, ethics, trust, and fleet autonomy  

---

## ⚠️ Challenges & Limitations  
- Annotation quality is constrained by reliance on Llama 3 and could be improved with more advanced LLMs (e.g., GPT-4)  
- Topic modeling results are sensitive to hyperparameter selection  
- Overlapping publications across venues introduce redundancy and complexity in trend interpretation  

---

## 🚀 Future Work  
- Incorporate **multimodal data sources** such as patents, industry reports, and news articles  
- Apply **advanced LLM-based semantic modeling** for improved topic extraction  
- Explore hybrid **human-in-the-loop + AI** annotation strategies to enhance relevance filtering  
