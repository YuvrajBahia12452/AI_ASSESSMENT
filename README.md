# AI_ASSESSMENT

1. Download AI_assignment.ipynb and winequality-white.csv from this repository.
2. Open Google Colab.
3. Select File > Upload notebook and open AI_assignment.ipynb.
4. In Google Drive, create a folder called CMP6202 in My Drive, then create a subfolder called Datasets within it. Upload winequality-white.csv to that subfolder.
5. 5. Run the notebook's Google Drive mounting cell and authorise access when prompted:
   from google.colab import drive
   drive.mount('/content/drive')
6. Confirm that the dataset-loading cell uses the correct path:
   df = pd.read_csv("/content/drive/MyDrive/CMP6202/Datasets/winequality-white.csv", sep=";")
7. Select Runtime > Run all to execute the notebook from top to bottom. The hyperparameter searches may take longer than other cells.
   
