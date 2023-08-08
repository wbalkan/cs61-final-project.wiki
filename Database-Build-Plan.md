The database will be built by creating the schema, cleaning the data, importing the data, and then inserting the data into the proper tables.

# Table Creation:
1. restaurant table
`CREATE TABLE restaurant (
    restaurant_id INT AUTO_INCREMENT PRIMARY KEY,
    restaurant VARCHAR(45)
);`

2. item table
`CREATE TABLE item (
    item_id INT AUTO_INCREMENT PRIMARY KEY,
    item VARCHAR(45),
    restaurant_id INT,
    FOREIGN KEY (restaurant_id) REFERENCES restaurant(restaurant_id)
);`

3. nutrition_info table
`CREATE TABLE nutrition_info (
    item_id INT PRIMARY KEY,
    calories INT,
    cal_fat INT,
    total_fat INT,
    sat_fat INT,
    trans_fat INT,
    cholesterol INT,
    sodium INT,
    total_carb INT,
    fiber INT,
    sugar INT,
    protein INT,
    vit_a INT,
    vit_c INT,
    calcium INT,
    FOREIGN KEY (item_id) REFERENCES item(item_id)
);`

# Pre-import manipulation
Two main changes will be made to the data before it is imported:
1. The `salad` column will be deleted as it offers no relevant information
2. All cells containing `NA` will be updated to instead contain `0` for consistency (if vitamin A, for example, is 'NA' it is the same as having 0 vitamin A)
Once these changes are made, the data can be imported into MySQL Workbench

# Inserting data into tables
Using MySQL Workbench, the data will be imported from the .csv file into a single table (later referred to as big_table). 
Then, the data can be split into the tables using `INSERT INTO` commands with `SELECT` subqueries. This would be executed as follows:

1. populate restaurant table
`INSERT INTO restaurant (restaurant_id, restaurant)
SELECT DISTINCT NULL, restaurant
FROM big_table;`

2. populate item table
`INSERT INTO item (item_id, item, restaurant_id)
SELECT DISTINCT NULL, item, r.restaurant_id
FROM big_table bt
JOIN restaurant r ON bt.restaurant = r.restaurant;`

3. populate nutrition_info table
`INSERT INTO nutrition_info (item_id, calories, cal_fat, total_fat, sat_fat, trans_fat, cholesterol, sodium, total_carb, fiber, sugar, protein, vit_a, vit_c, calcium)
SELECT i.item_id, calories, cal_fat, total_fat, sat_fat, trans_fat, cholesterol, sodium, total_carb, fiber, sugar, protein, vit_a, vit_c, calcium
FROM big_table bt
JOIN item i ON bt.item = i.item;`

This plan should properly create and fill the tables in the database.