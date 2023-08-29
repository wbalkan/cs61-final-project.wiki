Include:
The questions and the results
NOTE: The format of your results can vary based on the enhancements you implemented in Task 1.  For example, if you did Data Analytics or Visualizations - the results should highlight analytical conclusions.  If your enhancements were more system focused (e.g. automation, authentication...) it is ok to have more raw data and  explain how you might interpret the results
Include your reflections on the process of building a database with a goal of learning from the data.  

The initial questions which the database set out to answer were:

* What fast food items are the highest in calories?
* Which fast food restaurant has the highest average fat per item?
* Which fast foot item has the lowest cholesterol?
* Which fast food restaurant has the lowest average percentage of calories from fat?

The results of these questions and other similar ones can all be explored on the frontend [website](https://fastfood-nutrition-site.vercel.app/) which connects to a backend to query the database, which is itself hosted on Amazon AWS RDS.

Using this frontend, we can answer the above questions and other similar ones:
![image](https://github.com/wbalkan/cs61-final-project/assets/96204851/a47fa91f-5359-40ae-8664-d00b75d0c0f7)
This page on the website shows that the Buttermilk Crispy Chicken Tenders have the highest calories of any food item, and also shows that McDonalds has the highest average calories per item. The same page, with another nutrient selected, also answers most of our other similar questions along the lines of:
Which item/restaurant has the highest/lowest (insert nutrient)?

We can also answer questions specific to each restaurant chain.
![image](https://github.com/wbalkan/cs61-final-project/assets/96204851/12ca4554-db19-4743-97e0-c08d62f377ac)
With this page, we can see the average nutrition information per item at a given chain, and also answer questions of the type:
Which item from (insert restaurant) has the highest/lowest (insert nutrient)?

