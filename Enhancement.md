The enhancement to the database is a full-stack web application, hosted with Vercel and Render. Its backend uses mysql2 package to query the database, now hosted with Amazon AWS RDS. The data is fetched by the frontend website and used to populate different dashboards and graphics which illustrate which restaurants and items have higher and lower values of different nutrients.

# Home Page
![image](https://github.com/wbalkan/cs61-final-project/assets/96204851/96345f3b-c9bf-484b-9d82-361c58405e1f)
The home page offers two options: looking at fast food information segmented by restaurant, and segmented by nutrient.

# Select Pages
After deciding which way to initially segment the information, the user is prompted to choose either a specific restaurant or a specific nutrient:
![image](https://github.com/wbalkan/cs61-final-project/assets/96204851/40dfba3a-e954-4215-ae27-95e62e5dcca7)
![image](https://github.com/wbalkan/cs61-final-project/assets/96204851/c213eb3e-610a-4a33-ad9f-dbca74c0a9ab)

# Dashboards
The user is then presented with the corresponding dashboard, displaying data from queries to the database instance.
![image](https://github.com/wbalkan/cs61-final-project/assets/96204851/cab19148-a41f-4929-aad1-2f1b2cbb6c75)
If looking at nutrition information by nutrient, the user will see a ranking of the chains with the highest average amount of this nutrient, the restaurant with the lowest amount, and the 3 items with the highest and lowest amounts.
![image](https://github.com/wbalkan/cs61-final-project/assets/96204851/9b8be0fd-0b4b-451e-864d-72fc96d1cc4f)
If looking by restaurant, the user will be presented with a dropdown to select a nutrient, which will then populate tables with the items from that restaurant with the highest and lowest amounts of the selected nutrient. There is also a display showing the average amount of each nutrient in an item from the selected restaurant, and a green, orange, or red bar showing if this number is high (red and full) or low (green and empty) compared to other restaurants.
