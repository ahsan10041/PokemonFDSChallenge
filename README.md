# 🧠 Pokémon Battle Outcome Prediction — Kaggle 2025  
**Machine Learning Pipeline · Feature Engineering · Model Stacking**

This repository contains a complete workflow for predicting the outcomes of Pokémon battles in the **Kaggle Pokémon Battles Prediction 2025** competition.  
The project focuses on **progressive model improvement**, resulting in three leaderboard submissions:

- **0.8073 accuracy**  
- **~0.81 accuracy**  
- **0.8106 accuracy** (best)

All three versions are implemented inside a single notebook, with each cell building on top of the previous one.

---

---

## 📄 Project Overview

The objective is to predict which Pokémon wins a head-to-head battle using structured logs, move sets, stats, and turn-based details.  
Our approach focuses on:

- Deep feature engineering  
- Gradient boosting models  
- Hyperparameter optimization  
- Stacking and blending with meta-learning  

The notebook progressively improves model performance across three experimental stages.

---

## 🚀 Methodology Summary

### **1. Stage 1 — Enhanced Features + GBDT Models (0.8073)**  
The first model extracts structured battle context features:

- Pokémon base stats (HP, Atk, Def, SpA, SpD, Spe)  
- Type encodings & type-advantage multipliers  
- Move power & accuracy  
- Stat differentials between players  
- Aggregated turn-level metrics  

Models trained:

- **LightGBM**
- **XGBoost**
- **CatBoost**

This produced the first strong submission: **0.8073**.

---

### **2. Stage 2 — Deeper Feature Engineering + Tuning (~0.81)**  
This stage introduced richer battle representation:

- Estimated damage potential  
- Priority move advantage  
- Stat ratio normalization  
- Ability/typing synergy metrics  
- More granular turn-based derived features  

Hyperparameters were tuned more aggressively.

This resulted in an improved submission: **~0.81 accuracy**.

---

### **3. Stage 3 — Stacked Model Ensemble (0.8106)**  
The final stage implemented:

#### **Base Models**
- Tuned XGBoost  
- Tuned LightGBM  
- Tuned CatBoost  

#### **Meta Learner**
- Logistic Regression trained on out-of-fold (OOF) predictions

#### **Techniques Applied**
- 5-fold stratified CV  
- Out-of-fold prediction pipelines  
- Weighted blending of models  
- Cross-validated stacking

This ensemble achieved the highest score: **0.8106**.

---

## 📊 Results Summary

| Submission File | Technique | Accuracy |
|-----------------|-----------|----------|
| `submission1.csv` | Initial feature engineering + GBDT models | **0.8073** |
| `submission2.csv` | Advanced features + tuned models | **~0.81** |
| `submission3.csv` | Stacking ensemble (LGBM + XGB + CatBoost + LR) | **0.8106** |

---

## 🧰 Tools & Libraries

- **Python 3**
- **LightGBM**
- **XGBoost**
- **CatBoost**
- **Scikit-learn**
- **Pandas**
- **NumPy**
- **tqdm**

---

## 🔁 Reproducibility

1. Open the notebook:  
   `pokemon_battle_prediction.ipynb`

2. Run all cells in order:
   - Cell 1 → generates **0.8073**  
   - Cell 2 → generates **~0.81**  
   - Cell 3 → generates **0.8106**  

3. Each block automatically exports a submission CSV 

4. Upload the desired CSV to Kaggle.

---

## 🏆 Conclusion

This repository demonstrates how **incremental refinement**, **feature engineering**, and **stacked boosting models** can substantially improve prediction accuracy on structured battle data.  
Through deliberate experimentation across three stages, we achieved a final accuracy of **0.8106**.

---

## 📬 Contact

For questions or collaboration:  
Feel free to open an issue, or reach out directly.



