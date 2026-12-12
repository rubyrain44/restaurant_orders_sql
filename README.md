# RESTAURANT ORDER ANALYSIS
Goal: Analyze order data to identify the most and least popular menu items and types of cuisine  
Source: I downloaded my database from Maven Analytics within their guided projects section. I followed along with the prompts to simulate a real world project and what type of questions it would be asking me.

-------------------------------------
## STEP ONE: DATA CLEANING/VERIFYING:

### Menu Items:
-------------------------------------
```sql
DESCRIBE menu_items;
field           type            null key
menu_item_id	smallint	    NO	 PRI		
item_name	    varchar(45)	    YES			
category	    varchar(45)	    YES			
price	        decimal(5,2)	YES	
```
--Data looks correct

```sql
SELECT COUNT(*) 
FROM menu_items; 
```
--32

```sql
SELECT COUNT(DISTINCT menu_item_id)
FROM menu_items; 
```
--32, no duplicate rows

```sql
SELECT
    MIN(price) AS minimum,
    MAX(price) AS maximum
FROM menu_items; 
```
--5.00 & 19.95. Doesn't suggest any outliers

### Order Details:
-------------------------------------
```sql
DESCRIBE order_details;
field               type        null key
order_details_id	smallint	NO	 PRI		
order_id	        smallint	NO			
order_date	        date	    YES			
order_time	        time	    YES			
item_id	small       int	        YES	
```	
--Data looks correct		

```sql
SELECT COUNT(*)
FROM order_details; 
```
--12234

```sql
SELECT COUNT(DISTINCT order_id)
FROM order_details;
```
--12234, no duplicate rows

```sql
SELECT COUNT(*)
FROM order_details
WHERE item_id IS NULL; 
```
--137, Opened the sql file again and verified that the data rows being inserted already had NULL values and it was not an error when importing. Unable to identify those values. Kept the rows, but making a note that data results may not be accurate because of the missing data.

## STEP TWO: SQL QUERIES/ANALYZING THE DATA:

### MENU ITEMS
- View the menu_items table and write a query to find the number of items on the menu:
```sql
SELECT COUNT(*) 
FROM menu_items;
``` 
--32

- What are the least and most expensive items on the menu?:
```sql
SELECT
    item_name,
    MIN(price) AS min_price
FROM menu_items
GROUP BY item_name
ORDER BY min_price
LIMIT 1;
```
--Edamame, 5.00 is the cheapest item

```sql
SELECT
    item_name,
    MAX(price) AS max_price
FROM menu_items
GROUP BY item_name
ORDER BY max_price DESC
LIMIT 1;
```
--Shrimp Scampi, 19.95 is the most expensive item

- How many Italian dishes are on the menu? 
```sql
SELECT COUNT(*)
FROM menu_items
WHERE category = "Italian";
```
--9

- What are the least and most expensive Italian dishes on the menu?
```sql
SELECT
    MIN(price) AS minimum,
    MAX(price) AS maximum
FROM menu_items
WHERE category = "Italian";
```
--14.50 & 19.95

- How many dishes are in each category? What are the price ranges for each category?:
```sql
SELECT COUNT(*)
FROM menu_items
WHERE category = "American";
```
--6

```sql
SELECT
    MIN(price) AS minimum,
    MAX(price) AS maximum
FROM menu_items
WHERE category = "American";
```
--7.00 & 13.95

```sql
SELECT COUNT(*)
FROM menu_items
WHERE category = "Asian";
```
--8

```sql
SELECT
    MIN(price) AS minimum,
    MAX(price) AS maximum
FROM menu_items
WHERE category = "Asian";
```
--5.00 & 17.95

```sql
SELECT COUNT(*)
FROM menu_items
WHERE category = "Mexican";
```
--9

```sql
SELECT
    MIN(price) AS minimum,
    MAX(price) AS maximum
FROM menu_items
WHERE category = "Mexican";
```
--7.00 & 14.95

```sql
SELECT COUNT(*)
FROM menu_items
WHERE category = "Italian";
```
--9

```sql
SELECT
    MIN(price) AS minimum,
    MAX(price) AS maximum
FROM menu_items
WHERE category = "Italian";
```
--14.50 & 19.95

--Asian starts with the most affordable option, and Italian is the most expensive category with it's cheapest item being the most expensive starting point, as well as having the most expensive item on the menu.

- What is the average dish price within each category?
```sql
SELECT ROUND(AVG(price), 2)
FROM menu_items
WHERE category = "American";
```
--10.07
```sql
SELECT ROUND(AVG(price), 2)
FROM menu_items
WHERE category = "Asian";
```
--13.48
```sql
SELECT ROUND(AVG(price), 2)
FROM menu_items
WHERE category = "Mexican";
```
--11.80
```sql
SELECT ROUND(AVG(price), 2)
FROM menu_items
WHERE category = "Italian";
```
--16.75

### ORDER DETAILS
- What is the date range of the table?
```sql
SELECT 
	MIN(order_date) AS min_date,
    MAX(order_date) AS max_date
FROM order_details;
```
--2023-01-01 to 2023-03-31

- How many orders were made within this date range? How many items were ordered within this date range?
```sql
SELECT 
	COUNT(DISTINCT order_id) as count,
	MIN(order_date) AS min_date,
    MAX(order_date) AS max_date
FROM order_details;
```
--12234

- Which orders had the most number of items?
```sql
SELECT order_id, COUNT(*) AS item_count
FROM order_details
GROUP BY order_id
ORDER BY item_count DESC;
```
--8 orders had 14 items

- How many orders had more than 12 items?
```sql
SELECT COUNT(*) 
FROM (SELECT order_id, COUNT(*) AS item_count
FROM order_details
GROUP BY order_id
HAVING COUNT(*) > 12
ORDER BY item_count DESC) AS order_count;
```
--23

### CUSTOMER BEHAVIOR

- Combine the menu_items and order_details tables into a single table
```sql
SELECT *
FROM menu_items m
INNER JOIN order_details o
ON m.menu_item_id = o.item_id;
```
--This I am aware will remove the item id's that were null. We could use left join to preserve those, but this join will contain actual matches and the question didn't clairfy what type of join or data needed to be kept

- What were the least and most ordered items? What categories were they in?
```sql
SELECT name, category, order_count
FROM (SELECT o.item_id AS id, m.item_name AS name, m.category, COUNT(*) AS order_count
FROM menu_items m
INNER JOIN order_details o
ON m.menu_item_id = o.item_id
GROUP BY o.item_id, item_name, m.category) order_counts
ORDER BY order_count ASC
LIMIT 1;
```
--Chicken Tacos, Mexican, 123 was the least ordered item

```sql
SELECT name, category, order_count
FROM (SELECT o.item_id AS id, m.item_name AS name, m.category, COUNT(*) AS order_count
FROM menu_items m
INNER JOIN order_details o
ON m.menu_item_id = o.item_id
GROUP BY o.item_id, item_name, m.category) order_counts
ORDER BY order_count DESC
LIMIT 1;
```
--Hamburger, American, 622 was the most ordered item

- What were the top 5 orders that spent the most money?
```sql
SELECT order_id, SUM(price) AS total_spent
FROM menu_items m
INNER JOIN order_details o
ON m.menu_item_id = o.item_id
GROUP BY order_id
ORDER BY total_spent DESC
LIMIT 5;
```
--440, 2075, 1957, 330, 2675

- View the details of the highest spend order. Which specific items were purchased?
```sql
SELECT *
FROM menu_items m
INNER JOIN order_details o
ON m.menu_item_id = o.item_id
WHERE order_id = "440";
```

```sql
SELECT item_name
FROM menu_items m
INNER JOIN order_details o
ON m.menu_item_id = o.item_id
WHERE order_id = "440"
GROUP BY item_name
ORDER BY item_name ASC;
```
--Chicken Parmesan, Chips & Salsa, Edamame, Eggplant Parmesan, Fettucine Alfredo, French Fries, Hot Dog, Korean Beef Bowl, Meat Lasagna, Spaghetti, Spaghetti & Meatballs & Steak Tacos

- BONUS: View the details of the top 5 highest spend orders
```sql
WITH highest_orders AS (
SELECT order_id, SUM(price) AS total_spent
FROM menu_items m
INNER JOIN order_details o
ON m.menu_item_id = o.item_id
GROUP BY order_id
ORDER BY total_spent DESC
LIMIT 5)

SELECT *
FROM menu_items m
INNER JOIN order_details o
ON m.menu_item_id = o.item_id
WHERE o.order_id IN (
SELECT order_id FROM highest_orders)
```

### FINAL QUESTION
- How much was the most expensive order?
```sql
SELECT order_id, SUM(price) AS total_spent
FROM menu_items m
INNER JOIN order_details o
ON m.menu_item_id = o.item_id
GROUP BY order_id
ORDER BY total_spent DESC
LIMIT 1;
```
--192.15

### MY FURTHER FINDINGS
```sql
SELECT category, COUNT(DISTINCT order_id) AS order_count, COUNT(*) AS items_ordered
FROM menu_items m
INNER JOIN order_details o
ON m.menu_item_id = o.item_id
GROUP BY category
ORDER BY order_count DESC;
```
--This query lets us see the top categories by total orders and amount of items ordered. The ranking remains the same regardless of ordering by order count or items ordered:  
Asian	2635	3470  
Italian	2292	2948  
Mexican	2266	2945  
American	2152	2734  

```sql
SELECT category, COUNT(DISTINCT order_id) AS order_count, COUNT(*) AS items_ordered, SUM(m.price) AS money_generated
FROM menu_items m
INNER JOIN order_details o
ON m.menu_item_id = o.item_id
GROUP BY category
ORDER BY money_generated DESC;
```
--I chose to add the total amount spent in each category to see which category generates the most money. Unsuprisngly Italian is first place. It had the most expensive items on the menu. Asian still comes in strong at number two based on the sheer volume of items it sells despite being the more affordable category, holding the cheapest item on the menu.   
Italian	49462.70  
Asian	46720.65  
Mexican	34796.80  
American	28237.75  

```sql
SELECT item_name, category, COUNT(*) AS times_ordered
FROM menu_items m
INNER JOIN order_details o
ON m.menu_item_id = o.item_id
GROUP BY item_name, category
ORDER BY times_ordered DESC
LIMIT 10;
```
--Top 10 items sold: American had 4 items, Asian had 3, Mexican had 2, and Italian had 1. Surprising to see the last place category in counts and money generated showed up in the top 10 items.
```sql
SELECT EXTRACT(month from o.order_date) AS month, COUNT(DISTINCT o.order_id) AS order_count, SUM(m.price) AS total_spent
FROM order_details o
INNER JOIN menu_items m
ON m.menu_item_id = o.item_id
GROUP BY EXTRACT(month from o.order_date)
ORDER BY total_spent DESC;
```
--This showed that March & January had the most orders and most money spent, showing February was a slower month in sales coming in last for both order count and total spent.  
3	1833	54610.60  
1	1835	53816.95  
2	1675	50790.35  