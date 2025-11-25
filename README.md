# Customer Personality Analysis  


## 1. Project Overview

This project analyzes the **Customer Personality / Marketing Campaign** dataset to understand demographics, spending behavior, campaign response, and customer value. This project is divided into three phases as follows:  

1. **Phase 1:** EDA pipeline which involved Loading Dataset → Cleaning → EDA → Feature Engineering → Insights → Business Recommendations.
2. **Phase 2:** GenAI extension ("Ask Your Data" chatbot + Automated Insight Generator)  
3. **Phase 3:** Multi-Agent architecture (Data Agent → Insight Agent → Strategy Agent → Report Agent)

This helps businesses:
- Understand **who their best customers are**
- Identify **high-value** and **low-value** customer groups
- Discover drivers of **spending**, **engagement**, and **loyalty**
- Build a foundation for **customer segmentation** (RFM, clustering)

---

## 2. Dataset Description

- **Source**: Kaggle  
- **Dataset Name**: Customer Personality Analysis  
- **Access Method**: Downloading data using `kagglehub` (no manual downloads needed)
- **Rows:** 2,240+  
- **Columns:** 28+

**Key attributes include:**
- Customer demographics → `Age`, `Income`, `Marital_Status`, `Education`
- Spending patterns → purchases on `Wines`, `Fruits`, `Meat`, `Gold`, etc.
- Engagement → `NumWebVisits`, `NumDeals`, `Recency`
- Campaign history → responses to marketing campaigns



> *Dataset is NOT stored in the repository. It downloads automatically when the notebook runs.*

---

## 3. Business Objectives

The analysis focuses on answering high-impact marketing questions:

### Customer Value
- Who are the high-value vs low-value customers?
- What drives spending across categories?

### Marketing Effectiveness
- Which customer segments respond best to campaigns?
- How should the company adjust promotions?

### Customer Behavior Insights
- How does family size or number of children affect spending?
- What demographic groups have the highest loyalty and recency?

### Retention Strategy
- Which customers are at churn risk?
- How to retain the low-engagement, low-spending groups?

These insights support:

- Targeted marketing  
- Personalized recommendations  
- Efficient budget allocation  
- Customer retention strategies  

---

## 4. Folder Structure

Need to update in the end

```
customer_personality_project/
│

├── data/
│   ├── raw/
│   ├── interim/
│   └── processed/
│
├── notebooks/
│   ├── 01_data_overview.ipynb
│   ├── 02_missing_value_analysis.ipynb
│   ├── 03_data_cleaning_pipeline.ipynb
│   ├── 04_eda_visuals.ipynb
│   └── 05_business_insights.ipynb
│
├── src/
│   ├── config.py
│   ├── data_loader.py
│   ├── missing_value_handler.py
│   ├── outlier_detection.py
│   ├── encoding_handler.py
│   ├── feature_engineering.py
│   ├── eda_helper.py
│   └── utils.py
│
├── reports/
│   ├── eda_summary.pdf
│   └── business_insights.md
│
├── app/   # used later for GenAI dashboard
│   ├── app.py
│   └── prompts/
│
├── agents/   # used later for multi-agent system
│   ├── data_agent.py
│   ├── insight_agent.py
│   ├── strategy_agent.py
│   └── orchestrator.py
│
├── README.md
└── requirements.txt
```

## 5. Tech Stack

**Languages & Core**  
- Python 3.10
- Jupyter / VS Code  

**Libraries:**  
- `pandas` – data manipulation  
- `numpy` – numerical ops  
- `matplotlib` & `seaborn` – visualization  
- `scikit-learn` – future clustering / modeling  
- `kagglehub` – automatic dataset download  
- `jupyter` / VS Code Notebook – analysis  

**GenAI & Agents**
- LLM models
- Agentic Framework - Agno, Langchain, Langgraph, etc

**Tools:**  
- Git + GitHub  
- Virtual environment (`venv`)  

---

## 6. Roadmap (Need to update it whenever we change something while executing)


### **PHASE 1 — EDA PIPELINE**  
#### **1. Data Understanding**
- Column profiling  
- High cardinality detection  
- Mixed type detection  
- Duplicate & inconsistency checks  

#### **2. Missing Values**
- MCAR / MAR / MNAR decision flow  
- Little’s MCAR test  
- Missingness correlation matrix  
- Missingness vs spending impact  
- Imputation techniques:
  - Simple imputation (mean/median)
  - KNN imputation
  - MICE (optional)
  - Missing flag creation (MNAR)
- Imputation summary report  

#### **3. Outliers**
- IQR method  
- Winsorization  
- Category-based outliers (Income, spending)  
- Effect of outliers on key KPIs  

#### **4. Encoding**
- One-hot encoding  
- Ordinal encoding  
- Frequency encoding  
- (Optional) Binary encoding  

#### **5. Feature Engineering**
- Customer tenure  
- Total spend  
- Promotion efficiency  
- Family size  
- Child count bucket  
- Customer value score  
- Behavior-based features  

#### **6. EDA Story**
- Spending by demographics  
- Correlation heatmaps  
- Campaign response patterns  
- High-value vs low-value behavior  
- Retention risk indicators  

#### **7. Business Insights PDF (Final Deliverable)**
Examples:
- “Parenting families spend less on wine but more on sweets.”  
- “High-income customers respond weakly to promotions.”  
- “Old-tenure customers show higher loyalty but low campaign responsiveness.”  
- “Complainers have lower spend → require retention campaigns.”  

---

### **PHASE 2 — GENAI EXTENSION**

#### **GENAI Feature 1 — "Ask Your Data" Chatbot**
Users can ask:
- “Which customers spend the most on wine?”  
- “Top 3 correlations?”  
- “What drives campaign success?”  

Pipeline:

User query → Prompt template → LLM → Call your statistics functions → Natural language answer

#### **GENAI Feature 2 — Automated Insight Generator**
Input:  
- Cleaned dataframe  
- Correlations  
- Clusters  

Output (LLM-generated):  
- “Income strongly influences total spending.”  
- “Customers married with kids spend less on wine.”  
- “Promotions work best for Recency < 200.”  

#### **GENAI Feature 3 — Chart Explanation Agent**
You generate charts → LLM explains what the chart means.

---

### **PHASE 3 — FULL MULTI-AGENT SYSTEM (ENTERPRISE-GRADE)**

A system with 4 specialized agents:

#### **Agent 1 — Data Agent**
- Runs statistical queries  
- Returns numeric answers  
- Acts as your dataset’s SQL brain
- Example output:
```json
{
  "avg_wine": 53.2,
  "n_customers": 1283
}
```

#### **Agent 2 — Insight Agent**
- Interprets the numbers: “Customers with 2 children spend 12% less on wine.”

#### **Agent 3 — Strategy Agent**

- Converts insights → business recommendations.

#### **Agent 4 — Report Agent**

- Generates:
    - PDF report
    - Markdown summaries
    - Insight dashboards

#### **Orchestrator Agent Architecture**

```
User Query
   │
   ▼
Orchestrator Agent
   │
   ├──► Data Agent → returns statistics
   ├──► Insight Agent → interprets numbers
   └──► Strategy Agent → business recommendations

```
---

## Author
**Anirudh Jayant**  
Machine Learning & GenAI Engineer