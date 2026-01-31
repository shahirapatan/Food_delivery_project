Food Delivery Data Analysis Overview
This project involves analyzing food delivery data by merging multiple data sources:
- Orders (CSV)
- Users (JSON)
- Restaurants (SQL)

The final dataset contains all order details, user information, and restaurant information.

Dataset
- `Final_food_delivery_dataset.csv`: Final merged dataset (all orders retained)
- `orders.csv`: Original orders CSV
- `users.json`: Original users data
- `restaurants.sql`: Restaurant SQL script
  
Steps Performed
1. Loaded the orders data from CSV
2. Loaded the users data from JSON
3. Loaded the restaurants data from SQL
4. Performed **LEFT JOINs** to merge:
   - `orders.user_id → users.user_id`
   - `orders.restaurant_id → restaurants.restaurant.id
5. Created the final dataset `Final_food_delivery_dataset.csv`
6. Saved the final dataset for further analysis
