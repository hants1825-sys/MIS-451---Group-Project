# MIS-451---Group-Project
House Sales in King County, USA Dataset
# 🏠 King County Residential Property Valuation (MIS 451)

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Regression-orange?logo=scikitlearn&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)
![Course](https://img.shields.io/badge/Course-MIS%20451%20Machine%20Learning-blueviolet)

An end-to-end, leak-free machine learning pipeline to estimate residential home sale prices in **King County, Washington**, designed to help homebuyers, sellers, and real estate investors avoid costly overpricing or underpricing.

---

## ⚡ Project Workflow at a Glance

```mermaid
flowchart LR
    A["1️⃣ Leak-Free Split<br/>80% Train / 20% Test"] --> B["2️⃣ EDA & Features<br/>Skewness & Age/Renov"]
    B --> C["3️⃣ 5-Fold CV Arena<br/>LR · DT · RF · MLP"]
    C --> D["4️⃣ Best Model: RF<br/>Test R² = 0.8508"]
    D --> E["5️⃣ Business Insights<br/>Pricing & Guardrails"]

## 👥 Team Members & Contributions — Group: DataMinds

| No.   | Full Name                  | Student ID     | 
| :---: | :---                       | :---:          | 
| 1     | **[Nguyễn Thị Ánh Tuyết]** | `[2332300334]` | 
| 2     | **[Lữ Anh Thư]**           | `[2332300138]` | 
| 3     | **[Tăng Sở Hân]**          | `[2332300046]` | 
