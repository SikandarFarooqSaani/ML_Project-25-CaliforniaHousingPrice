# 🏡 California Housing Price Prediction with Voting Regressor  

![Housing Logo](https://img.icons8.com/emoji/96/house.png)  

---

## 📌 Project Overview  
This project is all about predicting **house prices in California** 🏠 using regression models.  
The idea was not just to predict prices, but also to gain **intuition about ensemble learning** — specifically how **Voting Regressors** can combine different models and sometimes perform better than single ones.  

---

## 📂 Dataset  
📊 **Source:** `fetch_california_housing` from `sklearn.datasets`  

- Shape: **20,640 rows × 8 features**  
- Target: **House Value**  

---

## ⚙️ Tech Stack & Libraries  
- **Python** 🐍  
- **NumPy, Pandas** → Data handling  
- **Scikit-learn** → Models, Voting, Cross-validation  
- **StandardScaler & Pipelines** → Data preprocessing  

---

## 🚀 Project Workflow  

1. **Dataset Preparation**  
   - Loaded dataset using `fetch_california_housing`  
   - Created `X` (features) and `y` (target)  

2. **Models Used**  
   - Linear Regression  
   - Decision Tree Regressor  
   - K-Nearest Neighbors (KNN)  

3. **Base Model Performance (R² Score with Cross-Validation)**  
   - Linear Regression → **0.51**  
   - Decision Tree Regressor → **0.24**  
   - KNN → **-0.14** (performed poorly)  

4. **Voting Regressor (LR + DT + KNN)**  
   - Default Voting Regressor → **0.48**  

5. **Weighted Voting (Nested Loop Search)**  
   - Tried multiple weights for models to maximize score  
   - Best result: **0.54** with weights →  
     - Linear Regression = 3  
     - Decision Tree = 2  
     - KNN = 1  

6. **Experiment with Decision Trees**  
   - Built 5 Decision Trees with different `max_depth`:  
     - Depth = 1 → 0.13  
     - Depth = 3 → 0.36  
     - Depth = 5 → 0.43  
     - Depth = 7 → 0.47  
     - Depth = None → 0.23  

   - Combined them using **Voting Regressor** → **0.50**  

---

## 📊 Results  

| Model                        | R² Score |
|-------------------------------|----------|
| Linear Regression             | 0.51     |
| Decision Tree Regressor       | 0.24     |
| KNN Regressor                 | -0.14    |
| Voting Regressor (default)    | 0.48     |
| Weighted Voting (3-2-1)       | **0.54** ✅ |
| Best Decision Tree (depth=7)  | 0.47     |
| Voting (5 Decision Trees)     | 0.50     |

---

## 💡 Key Takeaways  
- Linear Regression worked best as a standalone model 🥇  
- KNN was not a good fit for this dataset ❌  
- Weighted Voting gave a small boost over simple voting ✅  
- Decision Trees with moderate depth (5–7) performed better than shallow or fully expanded ones 🌲  
- **Ensembles are powerful**, but effectiveness depends on the models combined.  

---

## 🎯 Conclusion  
This project was mainly an **exploration of ensemble learning** with regression models.  
While results didn’t skyrocket 🚀, it helped build intuition for how **Voting Regressors** work and set the stage for trying more advanced algorithms like **Gradient Boosting, Random Forests, and XGBoost** in the future.  

---

✨ *Learning one step at a time — Ensembles make us stronger!* 💪🌟  
