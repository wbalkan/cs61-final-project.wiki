The database was implemented with the following script creating the tables and inserting the data:  
[SQL Script Implementing schema](https://github.com/wbalkan/cs61-final-project/blob/main/database_implementation.sql)

Implemented schema:
![image](https://github.com/wbalkan/cs61-final-project/assets/96204851/f36f113f-ed11-441a-a28c-e71c4278cf42)  

# Data import
The data was imported using the import wizard. This allowed the data to be taken from a csv file into one large table all at once. From here, any errors in the imported data were corrected for, such as typos in restaurant names and duplicate rows (seen in above .sql script).  
# Data Preparation
Before importing, the data was updated while in csv form by 1.) eliminating a column named 'salad' which provided no relevant information and 2.) replacing all cells containing 'NA' with '0' for consistency, as both 0 and NA were used in different places, but both ultimately represent the same thing in terms of nutrition information.  
# Decomposition
After import, I briefly considered decomposing the column containing item names into a column describing the type of food (taco, burger, etc.) and a column with the rest of the name, similar to how we split up car into make and model. However, this did not make sense given the data, as there is not a normalized naming convention as with cars, so this information was not present for many entries. Ultimately, it made the most sense not to decompose any of the data as all entries were atomic.  
# Post-Import Edits
The specific errors fixed with the data after import were 1.) 'Mcdo0lds' was changed to 'Mcdonalds' and 2.) a second table was created with only unique rows to eliminate duplicate entries. Other than this, the data fit the implemented schema very well.  
# Query
The question answered: Which fast food restaurant has the highest average fat per item?
![image](https://github.com/wbalkan/cs61-final-project/assets/96204851/62cf12bb-6c6c-411c-a1b1-561cd60f6b81)

