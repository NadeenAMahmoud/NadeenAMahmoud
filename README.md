<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/header-light.png">
  <img alt="Nadeen Ayman Mahmoud — Data Science and Artificial Intelligence, Zewail City" src="assets/header-light.png" width="100%">
</picture>

<p align="center"><a href="#01--research-interests">Research</a> · <a href="#02--selected-work">Projects</a> · <a href="#03--technical-expertise">Toolkit</a> · <a href="#04--contact">Contact</a></p>

## About me

I study Data Science and Artificial Intelligence at Zewail City of Science and Technology. My work centres on models whose behaviour can be inspected and whose evaluation holds up: cross-subject EEG emotion classification under leave-one-subject-out validation, leakage-aware image classification with Grad-CAM analysis, and retrieval-augmented and speech-enabled assistants built on locally hosted models. I also work on data engineering, using Spark, Kafka and Hadoop on datasets of up to 25 million records.

## 01 / Research interests

| Research methods | Research applications |
| :--- | :--- |
| ![Interpretable machine learning](assets/research-interpretability.png)<br>**Interpretable machine learning**<br>Grad-CAM on a ResNet-18 plant-disease classifier; gradient saliency, Integrated Gradients and feature ablation on EEG models | ![EEG and physiological signals](assets/research-eeg.png)<br>**EEG and physiological signals**<br>Subject-independent valence classification on DEAP; Pearson functional-connectivity sequences; LOSO evaluation design |
| ![Evaluation methodology](assets/research-evaluation.png)<br>**Evaluation methodology**<br>Group-aware splitting against near-duplicate leakage; grouped cross-validation for model selection; macro and per-class reporting on held-out data | ![Language and speech systems](assets/research-language.png)<br>**Language and speech systems**<br>Retrieval-augmented QA over policy documents; Arabic character- and word-level language models; Whisper-based speech input |

Alongside this, I am interested in distributed data processing: how far a result depends on the pipeline that produced it, and when adding machines actually helps.

## 02 / Selected work

| Project & evidence | Project & evidence |
| :--- | :--- |
| [![Plant Disease Classification — 01 / COMPUTER VISION](assets/plant.png)](https://github.com/NadeenAMahmoud/Plant-Disease-Classification)<br>[**Plant Disease Classification**](https://github.com/NadeenAMahmoud/Plant-Disease-Classification)<br><sub>Coursework, complete</sub><br><br>38-class leaf disease recognition on PlantVillage. Handcrafted colour/LBP features with a linear SVM against a fine-tuned ResNet-18, using duplicate-aware group splits and Grad-CAM error analysis.<br>**Evidence:** Test accuracy 83.11% (SVM) and 98.46% (ResNet-18) on 8,124 held-out images | [![DEAP Emotion XAI — 02 / BIOMEDICAL SIGNALS](assets/deap.png)](https://github.com/NadeenAMahmoud/DEAP-Emotion-XAI)<br>[**DEAP Emotion XAI**](https://github.com/NadeenAMahmoud/DEAP-Emotion-XAI)<br><sub>Team project, under revision</sub><br><br>Subject-independent EEG valence classification on DEAP. Raw-signal CNNs, a connectivity-sequence LSTM and a CNN-BiLSTM with self-attention compared under leave-one-subject-out evaluation, with attribution maps for each.<br>**Evidence:** ZhaoCNN LOSO mean 70.1–74.3% across recorded runs; other figures under re-evaluation |
| [![eTax Kiosk Agent — 03 / INTELLIGENT SYSTEMS](assets/etax.png)](https://github.com/NadeenAMahmoud/eTax-Kiosk-Agent)<br>[**eTax Kiosk Agent**](https://github.com/NadeenAMahmoud/eTax-Kiosk-Agent)<br><sub>Team project, in development</sub><br><br>A voice-driven service kiosk. LangGraph routes between a retrieval agent and an audit agent; faster-whisper for speech input; Llama 3 via Ollama; SQLite tools for taxpayer records.<br>**Evidence:** Working prototype; no quantitative evaluation yet | [![Clinic Patient Assistant — 04 / RETRIEVAL SYSTEMS](assets/clinic.png)](https://github.com/NadeenAMahmoud/Clinic-Patient-Assistant-RAG)<br>[**Clinic Patient Assistant**](https://github.com/NadeenAMahmoud/Clinic-Patient-Assistant-RAG)<br><sub>Complete</sub><br><br>Grounded answers to patient questions from clinic policy PDFs. Sentence-level chunking with overlap, MiniLM embeddings, FAISS retrieval and a refusal instruction for out-of-context questions.<br>**Evidence:** Command-line prototype |
| [![Arabic Text Generation — 05 / LANGUAGE MODELS](assets/arabic.png)](https://github.com/NadeenAMahmoud/Arabic-Text-Generation-LSTM)<br>[**Arabic Text Generation**](https://github.com/NadeenAMahmoud/Arabic-Text-Generation-LSTM)<br><sub>Complete</sub><br><br>Arabic language modelling on a corpus built from 20 Arabic Wikipedia astronomy articles. Character-level SimpleRNN and LSTM, and a word-level LSTM, with checkpoints at 10, 20 and 50 epochs.<br>**Evidence:** Trained checkpoints included; no held-out evaluation | [![DPCM Image Compression — 06 / SIGNAL PROCESSING](assets/dpcm.png)](https://github.com/NadeenAMahmoud/DPCM-Image-Compression)<br>[**DPCM Image Compression**](https://github.com/NadeenAMahmoud/DPCM-Image-Compression)<br><sub>Complete</sub><br><br>Lossy predictive coding of grayscale images in Java. Order-1, planar order-2 and edge-adaptive predictors with uniform residual quantisation, evaluated on MSE and compression ratio.<br>**Evidence:** MSE 17.4–18.0 at 32 levels and 303–331 at 8 levels on a 512 × 512 test image |
| [![Movie Recommender — 07 / DATA ENGINEERING](assets/movie.png)](https://github.com/NadeenAMahmoud/spark-kafka-movie-recommender)<br>[**Movie Recommender**](https://github.com/NadeenAMahmoud/spark-kafka-movie-recommender)<br><sub>Coursework, complete</sub><br><br>Movie recommendations with Spark ALS on MovieLens 25M, and a Structured Streaming job that reads rating events, computes windowed metrics, raises alerts and returns top-5 recommendations. Events are sent through Kafka.<br>**Evidence:** Test RMSE 0.806 on 5.0 million held-out ratings; streaming checked on 1,000 replayed events, not yet against a live broker | [![Telco Customer Churn — 08 / CUSTOMER ANALYTICS](assets/churn.png)](https://github.com/NadeenAMahmoud/telco-churn-spark)<br>[**Telco Customer Churn**](https://github.com/NadeenAMahmoud/telco-churn-spark)<br><sub>Coursework, complete</sub><br><br>Churn prediction with a Spark ML pipeline. Three classifiers compared against a majority-class baseline, a small random forest search, and feature importance summed back to the original columns.<br>**Evidence:** Logistic regression AUC 0.856 and accuracy 0.804 on 1,342 test customers, against a baseline accuracy of 0.736 |
| [![NYC Taxi Analysis — 09 / BIG DATA](assets/taxi.png)](https://github.com/NadeenAMahmoud/spark-nyc-taxi-analysis)<br>[**NYC Taxi Analysis**](https://github.com/NadeenAMahmoud/spark-nyc-taxi-analysis)<br><sub>Coursework, complete</sub><br><br>Twelve analytical queries written in Spark RDDs, DataFrames and SQL, covering joins, window functions and outlier detection, with saved execution plans.<br>**Evidence:** All queries run in the three APIs on 3,066,766 trips from January 2023; a small test checks that the APIs agree on three of them | [![Hadoop Inverted Index — 10 / DISTRIBUTED COMPUTING](assets/hadoop.png)](https://github.com/NadeenAMahmoud/hadoop-inverted-index)<br>[**Hadoop Inverted Index**](https://github.com/NadeenAMahmoud/hadoop-inverted-index)<br><sub>Coursework, complete</sub><br><br>A word index over 17 Project Gutenberg books with Hadoop Streaming and Python, timed on one, two and three virtual nodes.<br>**Evidence:** 122,592 words indexed; run time rose from 16.2 s to 18.4 s with more nodes, and the README explains why |

<details>
<summary><b>Further projects</b></summary>
<br>

| Project | Summary |
|:--|:--|
| [EasePharma](https://github.com/NadeenAMahmoud/EasePharma) | Flask MVC application for medicine search, ordering and pharmacy administration, with customer and admin roles |
| [Binary Arithmetic Encoder](https://github.com/NadeenAMahmoud/binary-arithmetic-encoder) | Java arithmetic coder with E1/E2 interval rescaling and bit packing |
| [Othello AI](https://github.com/NadeenAMahmoud/Othello-AI-Python) | Minimax and alpha-beta search with corner, mobility and disc-difference heuristics |
| [Sudoku CSP](https://github.com/NadeenAMahmoud/Sudoku) | Backtracking with MRV, LCV and forward checking, visualised step by step |
| [Salary Prediction](https://github.com/NadeenAMahmoud/Machine-Learning-Salary-Prediction) | Weighted ensemble of Ridge, random forest, gradient boosting and MLP regressors on log salary |
| [Razor Pharmacy Manager](https://github.com/NadeenAMahmoud/Razor-Pharmacy-Manager) | ASP.NET Core Razor Pages and EF Core application for medicines, batches, suppliers and customers |
| [UK Trains Dashboard](https://github.com/NadeenAMahmoud/UK-Trains-Power-BI-Dashboard) | Power BI analysis of UK rail punctuality and delays |

</details>

## 03 / Technical expertise

**Deep learning** — PyTorch, TensorFlow/Keras, torchvision  
<sub>ResNet-18 transfer learning; CNN and LSTM EEG models; RNN/LSTM language models</sub>

**Classical machine learning** — scikit-learn  
<sub>Linear SVM with grouped CV; ensembles for regression and classification; churn models in Spark ML</sub>

**Interpretability** — Captum, Grad-CAM  
<sub>Saliency, Integrated Gradients and feature ablation on EEG; Grad-CAM on leaf images</sub>

**Signal and image processing** — NumPy, SciPy, Java  
<sub>EEG normalisation and connectivity features; DPCM and arithmetic coding</sub>

**Retrieval and LLM systems** — sentence-transformers, FAISS, LangChain, LangGraph, Ollama  
<sub>Clinic RAG assistant; eTax multi-agent kiosk</sub>

**Speech** — faster-whisper, WebRTC VAD, pyttsx3  
<sub>Kiosk voice loop</sub>

**Big data and streaming** — Apache Spark (SQL, MLlib, Structured Streaming), Kafka, Hadoop MapReduce, HDFS  
<sub>ALS recommender on 25 million ratings; taxi queries in three Spark APIs; inverted index on a small cluster</sub>

**Data engineering and analytics** — pandas, SQL, SQL Server (ODBC), Power BI, amCharts  
<sub>ODBC extraction service; rail and retail dashboards</sub>

**Software engineering** — Flask, ASP.NET Core, Entity Framework Core, Docker, Git  
<sub>EasePharma; Razor Pharmacy Manager</sub>

## 04 / Contact

[LinkedIn](https://linkedin.com/in/nadeen-mahmoud) · [nadeen.ndmahmoud@gmail.com](mailto:nadeen.ndmahmoud@gmail.com) · Cairo, Egypt
