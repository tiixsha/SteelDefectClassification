# Steel Surface Defect Classification (NEU-DET)

PyTorch NN/CNN assignment: classifying steel surface defects into 6 classes
(crazing, inclusion, patches, pitted_surface, rolled-in_scale, scratches).

## Setup
\`\`\`bash
pip install -r requirements.txt
\`\`\`

## Dataset
Download from Kaggle and place it so the notebook's paths resolve correctly:
https://www.kaggle.com/datasets/kaustubhdikshit/neu-surface-defect-database

Expected layout:
data/NEU-DET/NEU-DET/train/images/<class>/*.jpg
data/NEU-DET/NEU-DET/validation/images/<class>/*.jpg

## Notebook
- `NeuralNetwork.ipynb` — Parts 0–C (full assignment: CNN classifier,
  hardening, hyperparameter tuning)