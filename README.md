# CMP6202-Olist-Product-Sales

Dataset: [https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce/data?](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce/data?)

## Files

- Olist_Notebook.ipynb is the code with its outputs
- data/raw/ has the four raw files from the dataset the notebook uses
- data/processed/ has the final table the notebook trains the model on
- requirements.txt lists the libraries (pandas, NumPy, matplotlib, seaborn, scikit-learn).

## How to run

1. Open "Olist_Notebook.ipynb" in Google Colab (upload it at colab.research.google.com or open it from GitHub)
2. In your Google Drive make a folder called "olist"
3. Upload these four files from "data/raw/" in this repository into that folder:
   - olist_orders_dataset.csv
   - olist_order_items_dataset.csv
   - olist_products_dataset.csv
   - product_category_name_translation.csv
4. Run the cells from top to bottom, once each. The first cell connects to your Google Drive, so allow access when asked
5. If your folder has a different name, change the "path" line in the first code cell to match it
