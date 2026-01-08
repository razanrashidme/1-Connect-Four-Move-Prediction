# Connect Four Move Prediction Using Machine Learning

## Project Description
- The goal is to build a model that predicts the **next best move** in a game of Connect Four based on the current board state.

## What the Model Does
- **Input:**
  - A 7×6 game board (represented as 42 values)
  - The current player’s turn
- **Output:**
  - The column (0–6) where the disc should be placed
 
## Model Architecture
The final solution is a **Weighted Ensemble** tuned with **Optuna**, combining:
1.  5 CNNs (with residual blocks).
2.  XGBoost Classifier.
3.  LightGBM Classifier

## Key Techniques Used
To improve the model's performance and generalization, we implemented the following:
- **Feature Engineering:** Detect board patterns and winning/threat opportunities
- **Data Augmentation:** Flip boards horizontally to increase training data
- **Handling Imbalance:** Create extra samples for rare moves so the model sees all scenarios

## Results
- The final solution achieved around **70% accuracy**, significantly outperforming the individual models.
## Contributors
This project was a collaborative team effort by:
- Aisha Ibrahim
- Najd Aljarba
- Razan Rashid


