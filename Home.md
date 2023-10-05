
# Import the modules
* import os
* import pandas as pd

# Read CSV file
* OldDataFrame = pd.read_csv(r"Filepath\new_list.csv")

# Counting the number of rows in a DataFrame (OldDataFrame) and printing the result.

* num_rows = len(OldDataFrame)
* print("Number of rows:", num_rows)

# Creating a list of words to include from a DataFrame.

* words_to_include = ["Example 1", "Example 2", "Example 3", "Example 4"]

# Applying a filter to a DataFrame (Tablename) to include rows where the "Column" contains any of the words from the words_to_exclude list.

* mask = Tablename["Column"].str.contains("|".join(words_to_include), case=False, na=False)

* tableout = Tablename[mask]  ## change to Tablename[~mask] -- to exclude rows ratherthan inlcude 

# Counting the number of rows in a DataFrame (tableout) and printing the result.

* num_rows = len(tableout)
* print("Number of rows:", num_rows)

# Exporting the filtered DataFrame (tableout) to an Excel file.

* output_excel_file = r"newtbalepath\newtablename.xlsx"
* tableout.to_excel(output_excel_file, index=False)
