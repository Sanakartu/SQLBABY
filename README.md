# SQL Commands Cheat Sheet 🗄️

*Because nobody wants to Google "how to SELECT" for the 1000th time*

## The Basics - Getting Your Data

### SELECT (The Bread and Butter)

```sql
-- Grab everything (the lazy way)
SELECT * FROM users;

-- Be specific (the smart way)
SELECT name, email FROM users;

-- Limit results (save your terminal)
SELECT * FROM users LIMIT 10;

-- Get unique values only (no duplicates, please)
SELECT DISTINCT department FROM employees;

-- Count stuff (because numbers matter)
SELECT COUNT(*) FROM orders;
SELECT COUNT(DISTINCT user_id) FROM orders;
```

### WHERE (The Filter Master)

```sql
-- Basic filtering (elementary, my dear Watson)
SELECT * FROM users WHERE age > 25;

-- Multiple conditions (because life is complex)
SELECT * FROM users WHERE age > 18 AND country = 'USA';
SELECT * FROM users WHERE status = 'active' OR status = 'premium';

-- Pattern matching (for the detectives)
SELECT * FROM users WHERE name LIKE 'John%';
SELECT * FROM users WHERE email LIKE '%@gmail.com';

-- Range checks (stay within bounds)
SELECT * FROM products WHERE price BETWEEN 10 AND 100;

-- Check if exists (is it there or not?)
SELECT * FROM users WHERE email IS NOT NULL;
SELECT * FROM orders WHERE discount IS NULL;

-- Multiple values (the lazy person's OR)
SELECT * FROM users WHERE country IN ('USA', 'UK', 'Canada');
```

### ORDER BY (Make It Pretty)

```sql
-- Sort ascending (A to Z, small to big)
SELECT * FROM users ORDER BY name;
SELECT * FROM products ORDER BY price;

-- Sort descending (Z to A, big to small)
SELECT * FROM users ORDER BY created_at DESC;

-- Multiple sorts (when one isn't enough)
SELECT * FROM users ORDER BY country, name;
SELECT * FROM orders ORDER BY total DESC, created_at ASC;
```

### GROUP BY (The Aggregator)

```sql
-- Count by category (group therapy for data)
SELECT country, COUNT(*) FROM users GROUP BY country;

-- Sum things up
SELECT category, SUM(price) FROM products GROUP BY category;

-- Average it out
SELECT department, AVG(salary) FROM employees GROUP BY department;

-- Multiple groupings (inception level)
SELECT country, city, COUNT(*) FROM users GROUP BY country, city;

-- Filter groups (HAVING is WHERE's cousin)
SELECT country, COUNT(*) 
FROM users 
GROUP BY country 
HAVING COUNT(*) > 100;
```

## JOINs (Making Tables Talk to Each Other)

### INNER JOIN (Only the Popular Kids)

```sql
-- Basic join (bring friends together)
SELECT users.name, orders.total
FROM users
INNER JOIN orders ON users.id = orders.user_id;

-- Multiple joins (the more the merrier)
SELECT u.name, o.total, p.name as product_name
FROM users u
INNER JOIN orders o ON u.id = o.user_id
INNER JOIN products p ON o.product_id = p.id;
```

### LEFT JOIN (Include the Lonely Ones)

```sql
-- Get all users, even those without orders
SELECT u.name, o.total
FROM users u
LEFT JOIN orders o ON u.id = o.user_id;

-- Count orders per user (including zeros)
SELECT u.name, COUNT(o.id) as order_count
FROM users u
LEFT JOIN orders o ON u.id = o.user_id
GROUP BY u.id, u.name;
```

### RIGHT JOIN & FULL JOIN (The Completionists)

```sql
-- Right join (less common but still useful)
SELECT u.name, o.total
FROM users u
RIGHT JOIN orders o ON u.id = o.user_id;

-- Full outer join (everything, everywhere, all at once)
SELECT u.name, o.total
FROM users u
FULL OUTER JOIN orders o ON u.id = o.user_id;
```

## Data Manipulation (The CRUD Life)

### INSERT (Adding New Stuff)

```sql
-- Insert single row (one at a time)
INSERT INTO users (name, email, age) 
VALUES ('John Doe', 'john@example.com', 30);

-- Insert multiple rows (bulk operation, baby!)
INSERT INTO users (name, email, age) VALUES 
('Alice', 'alice@example.com', 25),
('Bob', 'bob@example.com', 35),
('Carol', 'carol@example.com', 28);

-- Insert from another table (copy-paste on steroids)
INSERT INTO archived_users (name, email)
SELECT name, email FROM users WHERE last_login < '2023-01-01';
```

### UPDATE (Changing Your Mind)

```sql
-- Update single record (surgical precision)
UPDATE users SET age = 31 WHERE id = 1;

-- Update multiple fields (spring cleaning)
UPDATE users SET 
    email = 'newemail@example.com', 
    last_login = NOW() 
WHERE id = 1;

-- Bulk update (nuclear option)
UPDATE products SET price = price * 1.1 WHERE category = 'electronics';

-- Update with conditions (be smart about it)
UPDATE users SET status = 'inactive' 
WHERE last_login < DATE_SUB(NOW(), INTERVAL 1 YEAR);
```

### DELETE (The Destroyer)

```sql
-- Delete specific records (sniper mode)
DELETE FROM users WHERE id = 1;

-- Delete with conditions (calculated destruction)
DELETE FROM orders WHERE status = 'cancelled' AND created_at < '2023-01-01';

-- Delete everything (DANGER ZONE!)
DELETE FROM temp_table;

-- Safer delete (with backup plan)
-- First: SELECT * FROM users WHERE condition; (preview)
-- Then: DELETE FROM users WHERE condition; (execute)
```

## Advanced Stuff (Show Off Time)

### Subqueries (Queries Inside Queries)

```sql
-- Find users with above-average orders
SELECT name FROM users 
WHERE id IN (
    SELECT user_id FROM orders 
    WHERE total > (SELECT AVG(total) FROM orders)
);

-- Correlated subquery (the mind-bender)
SELECT u.name, 
    (SELECT COUNT(*) FROM orders o WHERE o.user_id = u.id) as order_count
FROM users u;

-- EXISTS (does this thing exist?)
SELECT * FROM users u
WHERE EXISTS (
    SELECT 1 FROM orders o WHERE o.user_id = u.id
);
```

### Window Functions (The Cool Kids' Table)

```sql
-- Row numbers (ranking time)
SELECT name, salary,
    ROW_NUMBER() OVER (ORDER BY salary DESC) as rank
FROM employees;

-- Running totals (accumulation station)
SELECT date, amount,
    SUM(amount) OVER (ORDER BY date) as running_total
FROM daily_sales;

-- Partitioned ranking (group competition)
SELECT name, department, salary,
    RANK() OVER (PARTITION BY department ORDER BY salary DESC) as dept_rank
FROM employees;
```

### Common Table Expressions (CTEs - The Organizer)

```sql
-- Basic CTE (temporary result set)
WITH high_spenders AS (
    SELECT user_id, SUM(total) as total_spent
    FROM orders
    GROUP BY user_id
    HAVING SUM(total) > 1000
)
SELECT u.name, hs.total_spent
FROM users u
JOIN high_spenders hs ON u.id = hs.user_id;

-- Recursive CTE (for hierarchical data)
WITH RECURSIVE employee_hierarchy AS (
    SELECT id, name, manager_id, 0 as level
    FROM employees
    WHERE manager_id IS NULL
    
    UNION ALL
    
    SELECT e.id, e.name, e.manager_id, eh.level + 1
    FROM employees e
    JOIN employee_hierarchy eh ON e.manager_id = eh.id
)
SELECT * FROM employee_hierarchy;
```

## Database Structure (Building Your Empire)

### CREATE TABLE (The Foundation)

```sql
-- Basic table creation
CREATE TABLE users (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(255) UNIQUE,
    age INT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Table with foreign keys (relationships matter)
CREATE TABLE orders (
    id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT,
    total DECIMAL(10,2),
    status ENUM('pending', 'completed', 'cancelled'),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id)
);

-- Index for performance (speed matters)
CREATE INDEX idx_user_email ON users(email);
CREATE INDEX idx_order_user_id ON orders(user_id);
```

### ALTER TABLE (Renovation Time)

```sql
-- Add column (expanding the house)
ALTER TABLE users ADD COLUMN phone VARCHAR(20);

-- Modify column (remodeling)
ALTER TABLE users MODIFY COLUMN name VARCHAR(150);

-- Drop column (Marie Kondo mode)
ALTER TABLE users DROP COLUMN age;

-- Add constraint (set some rules)
ALTER TABLE users ADD CONSTRAINT chk_age CHECK (age >= 0);
```

## Performance Tips (Speed Demon Mode)

### Indexes (The Speed Boosters)

```sql
-- Create index on frequently searched columns
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_orders_status_date ON orders(status, created_at);

-- Composite index (multiple columns)
CREATE INDEX idx_user_status_date ON users(status, created_at);

-- Check index usage (detective work)
EXPLAIN SELECT * FROM users WHERE email = 'john@example.com';
```

### Query Optimization (Make It Fast)

```sql
-- Use LIMIT to avoid large result sets
SELECT * FROM big_table LIMIT 100;

-- Use specific columns instead of *
SELECT id, name FROM users; -- Good
SELECT * FROM users; -- Bad for large tables

-- Use EXISTS instead of IN for subqueries
SELECT * FROM users u WHERE EXISTS (
    SELECT 1 FROM orders o WHERE o.user_id = u.id
); -- Better than IN for large datasets
```

## Practical Examples (Real World Stuff)

```sql
-- Find top 10 customers by total spending
SELECT u.name, SUM(o.total) as total_spent
FROM users u
JOIN orders o ON u.id = o.user_id
GROUP BY u.id, u.name
ORDER BY total_spent DESC
LIMIT 10;

-- Monthly sales report
SELECT 
    DATE_FORMAT(created_at, '%Y-%m') as month,
    COUNT(*) as order_count,
    SUM(total) as monthly_revenue
FROM orders
WHERE created_at >= DATE_SUB(NOW(), INTERVAL 12 MONTH)
GROUP BY month
ORDER BY month;

-- Find users who haven't ordered in the last 6 months
SELECT u.name, u.email, MAX(o.created_at) as last_order
FROM users u
LEFT JOIN orders o ON u.id = o.user_id
GROUP BY u.id, u.name, u.email
HAVING last_order < DATE_SUB(NOW(), INTERVAL 6 MONTH)
   OR last_order IS NULL;

-- Product inventory alert (low stock items)
SELECT p.name, p.stock_quantity, c.name as category
FROM products p
JOIN categories c ON p.category_id = c.id
WHERE p.stock_quantity < 10
ORDER BY p.stock_quantity ASC;
```

## Database Administration (The Maintenance Crew)

```sql
-- Create user and grant permissions
CREATE USER 'appuser'@'localhost' IDENTIFIED BY 'strongpassword';
GRANT SELECT, INSERT, UPDATE ON myapp.* TO 'appuser'@'localhost';

-- Backup and restore (save your ass)
-- mysqldump -u username -p database_name > backup.sql
-- mysql -u username -p database_name < backup.sql

-- Check table sizes (storage detective)
SELECT 
    table_name,
    ROUND(((data_length + index_length) / 1024 / 1024), 2) AS 'Size (MB)'
FROM information_schema.TABLES 
WHERE table_schema = 'your_database_name'
ORDER BY (data_length + index_length) DESC;
```

## Emergency Commands (When Everything Goes Wrong)

```sql
-- Kill long-running queries (mercy killing)
SHOW PROCESSLIST;
KILL [process_id];

-- Check locks and blocked queries
SHOW ENGINE INNODB STATUS;

-- Repair corrupted table (Hail Mary)
REPAIR TABLE table_name;

-- Reset auto-increment (start fresh)
ALTER TABLE table_name AUTO_INCREMENT = 1;
```

## Pro Tips (From Someone Who's Seen Things)

1. **Always backup before big changes** - Trust me on this one
2. **Use transactions for multiple operations** - Atomic or nothing
3. **Index your WHERE clauses** - Speed is life
4. **Don't use SELECT *** - Be specific, save resources  
5. **Use LIMIT in development** - Don't crash your terminal
6. **Explain your queries** - Know what's happening under the hood
7. **Normalize your data** - Don't repeat yourself
8. **Use prepared statements** - SQL injection is real
9. **Monitor query performance** - Slow queries kill apps
10. **Keep your schema documented** - Future you will thank present you

### Quick Reference (Copy-Paste Paradise)

```sql
-- The "I just need it to work" starter pack
SELECT * FROM table_name LIMIT 10;
SELECT COUNT(*) FROM table_name;
DESC table_name;
SHOW TABLES;

-- The "oh shit" emergency kit
SHOW PROCESSLIST;
SELECT * FROM information_schema.PROCESSLIST WHERE COMMAND != 'Sleep';
ROLLBACK;

-- The "impress your boss" combo
WITH monthly_stats AS (
    SELECT DATE_FORMAT(created_at, '%Y-%m') as month, COUNT(*) as count
    FROM orders 
    GROUP BY month
)
SELECT month, count, 
    LAG(count) OVER (ORDER BY month) as prev_month,
    ROUND((count - LAG(count) OVER (ORDER BY month)) * 100.0 / LAG(count) OVER (ORDER BY month), 2) as growth_rate
FROM monthly_stats;
```

---

*Made with ☕, tears, and way too many Stack Overflow visits. Your data is probably safe... probably.*

**P.S.** If this saved you from another "how to join tables" Google search, star the repo! ⭐