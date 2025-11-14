## 🌍 AI-Powered CO₂ Emission Prediction System

### 🔬 Overview

This project is an **end-to-end Machine Learning system** that predicts **CO₂ emission levels (ppm)** using regression models.

It was developed after completing AI/ML sessions with  **Kodi Prakash Senapati Sir** , where I learned how to build, evaluate, and deploy models using real-world data.

The system includes both **backend training (ML pipeline)** and a **Streamlit-based frontend dashboard** for interactive predictions.

---

### ⚙️ Key Features

✅ Data preprocessing (cleaning, encoding, and scaling)

✅ Feature engineering for better model learning

✅ Random Forest Regressor with GridSearchCV tuning

✅ Automatic saving and loading of trained models

✅ Real-time single prediction and batch prediction from CSV

✅ Data visualization for CO₂ trends and correlations

---

### 🧰 Tech Stack

**Languages:** Python

**Libraries:** Scikit-learn, Pandas, NumPy, Matplotlib

**Framework:** Streamlit

**Model Saving:** Joblib

**IDE:** VS Code

---

### 📂 Folder Structure

<pre class="overflow-visible!" data-start="1579" data-end="1933"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>CO2_Emission_Predictor/
│
├── app.py                  </span><span># Streamlit web app</span><span>
├── train_model.py          </span><span># Model training script</span><span>
├── models/
│   └── rf_model.pkl        </span><span># Saved model</span><span>
├── data/
│   └── co2_emissions.csv   </span><span># Dataset (optional)</span><span>
├── README.md               </span><span># Project documentation</span><span>
└── .gitignore              </span><span># Ignored files and folders</span><span>
</span></span></code></div></div></pre>

---

### 🚀 How to Run the Project

**1️⃣ Create Virtual Environment**

<pre class="overflow-visible!" data-start="2006" data-end="2038"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>python -m venv .venv
</span></span></code></div></div></pre>

**2️⃣ Activate**

<pre class="overflow-visible!" data-start="2057" data-end="2091"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>.venv\Scripts\activate
</span></span></code></div></div></pre>

**3️⃣ Install Required Packages**

<pre class="overflow-visible!" data-start="2127" data-end="2170"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>pip install -r requirements.txt
</span></span></code></div></div></pre>

**4️⃣ Train the Model**

<pre class="overflow-visible!" data-start="2196" data-end="2229"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>python train_model.py
</span></span></code></div></div></pre>

**5️⃣ Launch the Streamlit App**

<pre class="overflow-visible!" data-start="2264" data-end="2296"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>streamlit run app.py
</span></span></code></div></div></pre>

---

### 🎯 Project Goal

To leverage **AI and data science** for environmental sustainability — enabling researchers and policymakers to analyze, predict, and reduce carbon emissions.
