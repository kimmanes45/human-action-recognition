# human-action-recognition

## Project Overview 
This repository compares a statistical machine learning model (**PCA + RBF Support Vector Machine**) against a deep learning model (**ResNet50**) across 15 human action classes. (12,600 labeled RGB images evaluated on a '85/15' train/test split).


### 1. Download the Dataset
1. Download the **Human Action Recognition (HAR)** dataset archive ('archive.zip') from Kaggle:
   'https://www.kaggle.com/datasets/meetnagadia/human-action-recognition-har-dataset'
2. Keep the downloaded file named 'archive.zip'.

### 2. Open the notebook in Google Colab
1. Go to https://colab.research.google.com/
2. Click **Upload notebook** then upload the HAR_MLProject.ipynb notebook.
3. We need to set up the environment.
   Click **Runtime** at the top then **Change runtime type > T4 GPU > Save**.

### 3. Upload 'archive.zip' to Colab Files.
1. Click the **Files** folder icon on the left sidebar of Google Colab
2. Click the **Upload to session storage** icon and upload 'archive.zip' into '/content/' (so its path is '/content/archive.zip').
3. Wait until the upload process circle finishes before running cells.

### 4. Run All Cells
1. Click **Runtime > Run all**.
2. Setup cells will unzip the file for use.
