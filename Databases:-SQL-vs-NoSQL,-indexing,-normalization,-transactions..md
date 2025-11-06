# Databases - Complete Wiki

## Table of Contents
1. [Introduction to Databases](#introduction-to-databases)
2. [SQL Databases](#sql-databases)
3. [NoSQL Databases](#nosql-databases)
4. [SQL vs NoSQL Comparison](#sql-vs-nosql-comparison)
5. [Indexing](#indexing)
6. [Normalization](#normalization)
7. [Transactions](#transactions)
8. [Database Design](#database-design)
9. [Performance Optimization](#performance-optimization)
10. [Advanced Concepts](#advanced-concepts)

## Introduction to Databases

### What is a Database?
A database is an organized collection of structured information, or data, typically stored electronically in a computer system.

### Database Management System (DBMS)
A DBMS is software that interacts with end users, applications, and the database itself to capture and analyze data.

### Types of Databases
- **Relational (SQL)**: MySQL, PostgreSQL, SQL Server, Oracle
- **Non-Relational (NoSQL)**: MongoDB, Cassandra, Redis, DynamoDB
- **NewSQL**: CockroachDB, Google Spanner
- **Time Series**: InfluxDB, TimescaleDB
- **Graph**: Neo4j, Amazon Neptune

---

## SQL Databases

### What is SQL?
SQL (Structured Query Language) is a standard language for managing and manipulating relational databases.

### Basic SQL Syntax

#### Database Operations
```sql
-- Create database
CREATE DATABASE company;

-- Use database
USE company;

-- Drop database
DROP DATABASE company;
```

#### Table Operations
```sql
-- Create table
CREATE TABLE employees (
    id INT PRIMARY KEY AUTO_INCREMENT,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    email VARCHAR(100) UNIQUE,
    salary DECIMAL(10,2),
    department_id INT,
    hire_date DATE DEFAULT CURRENT_DATE,
    FOREIGN KEY (department_id) REFERENCES departments(id)
);

CREATE TABLE departments (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL,
    manager_id INT
);
```

#### CRUD Operations
```sql
-- INSERT - Create data
INSERT INTO employees (first_name, last_name, email, salary, department_id)
VALUES 
    ('John', 'Doe', 'john.doe@company.com', 75000, 1),
    ('Jane', 'Smith', 'jane.smith@company.com', 80000, 2),
    ('Bob', 'Johnson', 'bob.johnson@company.com', 65000, 1);

-- SELECT - Read data
SELECT * FROM employees;
SELECT first_name, last_name, salary FROM employees;
SELECT first_name, last_name FROM employees WHERE salary > 70000;
SELECT first_name, last_name FROM employees WHERE department_id = 1 AND salary > 60000;

-- UPDATE - Update data
UPDATE employees SET salary = 80000 WHERE id = 1;
UPDATE employees SET salary = salary * 1.1 WHERE department_id = 2;

-- DELETE - Delete data
DELETE FROM employees WHERE id = 3;
DELETE FROM employees WHERE salary < 50000;
```

### Advanced SQL Queries

#### JOIN Operations
```sql
-- INNER JOIN
SELECT e.first_name, e.last_name, d.name as department_name
FROM employees e
INNER JOIN departments d ON e.department_id = d.id;

-- LEFT JOIN
SELECT e.first_name, e.last_name, d.name as department_name
FROM employees e
LEFT JOIN departments d ON e.department_id = d.id;

-- RIGHT JOIN
SELECT e.first_name, e.last_name, d.name as department_name
FROM employees e
RIGHT JOIN departments d ON e.department_id = d.id;

-- FULL OUTER JOIN (MySQL doesn't support directly, but can emulate)
SELECT e.first_name, e.last_name, d.name as department_name
FROM employees e
LEFT JOIN departments d ON e.department_id = d.id
UNION
SELECT e.first_name, e.last_name, d.name as department_name
FROM employees e
RIGHT JOIN departments d ON e.department_id = d.id;

-- SELF JOIN
SELECT e1.first_name as employee, e2.first_name as manager
FROM employees e1
LEFT JOIN employees e2 ON e1.manager_id = e2.id;
```

#### Aggregation and Grouping
```sql
-- Basic aggregation
SELECT 
    COUNT(*) as total_employees,
    AVG(salary) as average_salary,
    MAX(salary) as highest_salary,
    MIN(salary) as lowest_salary,
    SUM(salary) as total_salary_budget
FROM employees;

-- GROUP BY
SELECT 
    department_id,
    COUNT(*) as employee_count,
    AVG(salary) as avg_salary
FROM employees
GROUP BY department_id;

-- HAVING clause
SELECT 
    department_id,
    COUNT(*) as employee_count,
    AVG(salary) as avg_salary
FROM employees
GROUP BY department_id
HAVING AVG(salary) > 70000;

-- Multiple column grouping
SELECT 
    department_id,
    EXTRACT(YEAR FROM hire_date) as hire_year,
    COUNT(*) as hires_count
FROM employees
GROUP BY department_id, EXTRACT(YEAR FROM hire_date);
```

#### Subqueries and CTEs
```sql
-- Subquery in WHERE
SELECT first_name, last_name, salary
FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);

-- Subquery in SELECT
SELECT 
    first_name,
    last_name,
    salary,
    (SELECT AVG(salary) FROM employees) as company_avg_salary
FROM employees;

-- Correlated subquery
SELECT 
    first_name,
    last_name,
    salary,
    (SELECT AVG(salary) FROM employees e2 WHERE e2.department_id = e1.department_id) as dept_avg_salary
FROM employees e1;

-- Common Table Expressions (CTEs)
WITH department_stats AS (
    SELECT 
        department_id,
        AVG(salary) as avg_salary,
        COUNT(*) as employee_count
    FROM employees
    GROUP BY department_id
),
high_paying_depts AS (
    SELECT department_id
    FROM department_stats
    WHERE avg_salary > 75000
)
SELECT e.first_name, e.last_name, e.salary
FROM employees e
INNER JOIN high_paying_depts hpd ON e.department_id = hpd.department_id;
```

### SQL Functions

#### String Functions
```sql
SELECT 
    first_name,
    UPPER(first_name) as upper_name,
    LOWER(first_name) as lower_name,
    LENGTH(first_name) as name_length,
    CONCAT(first_name, ' ', last_name) as full_name,
    SUBSTRING(first_name, 1, 3) as name_prefix,
    REPLACE(first_name, 'o', '0') as replaced_name
FROM employees;
```

#### Date Functions
```sql
SELECT 
    hire_date,
    CURDATE() as today,
    DATEDIFF(CURDATE(), hire_date) as days_employed,
    DATE_ADD(hire_date, INTERVAL 1 YEAR) as anniversary,
    EXTRACT(YEAR FROM hire_date) as hire_year,
    MONTHNAME(hire_date) as hire_month
FROM employees;
```

#### Mathematical Functions
```sql
SELECT 
    salary,
    ROUND(salary, 0) as rounded_salary,
    CEILING(salary) as ceiling_salary,
    FLOOR(salary) as floor_salary,
    salary * 0.1 as bonus,
    MOD(salary, 1000) as remainder
FROM employees;
```

---

## NoSQL Databases

### What is NoSQL?
NoSQL databases provide a mechanism for storage and retrieval of data that is modeled in means other than the tabular relations used in relational databases.

### Types of NoSQL Databases

#### 1. Document Databases
**MongoDB Example**
```javascript
// Connect to MongoDB
const { MongoClient } = require('mongodb');
const client = new MongoClient('mongodb://localhost:27017');

// Database operations
async function run() {
    try {
        await client.connect();
        const database = client.db('company');
        const employees = database.collection('employees');

        // Insert documents
        await employees.insertMany([
            {
                _id: 1,
                first_name: "John",
                last_name: "Doe",
                email: "john.doe@company.com",
                salary: 75000,
                department: {
                    name: "Engineering",
                    location: "New York"
                },
                skills: ["JavaScript", "Node.js", "MongoDB"],
                hire_date: new Date("2020-01-15")
            },
            {
                _id: 2,
                first_name: "Jane",
                last_name: "Smith",
                email: "jane.smith@company.com",
                salary: 80000,
                department: {
                    name: "Marketing",
                    location: "San Francisco"
                },
                skills: ["SEO", "Content Marketing", "Analytics"],
                hire_date: new Date("2019-03-20")
            }
        ]);

        // Find documents
        const highSalaryEmployees = await employees.find({
            salary: { $gt: 70000 }
        }).toArray();

        // Update document
        await employees.updateOne(
            { _id: 1 },
            { $set: { salary: 80000 } }
        );

        // Aggregation pipeline
        const departmentStats = await employees.aggregate([
            {
                $group: {
                    _id: "$department.name",
                    avgSalary: { $avg: "$salary" },
                    totalEmployees: { $sum: 1 }
                }
            }
        ]).toArray();

    } finally {
        await client.close();
    }
}
```

#### 2. Key-Value Stores
**Redis Example**
```python
import redis

# Connect to Redis
r = redis.Redis(host='localhost', port=6379, db=0)

# Basic operations
r.set('user:1:name', 'John Doe')
r.set('user:1:email', 'john.doe@example.com')
r.set('user:1:last_login', '2023-01-15')

# Get values
name = r.get('user:1:name')
email = r.get('user:1:email')

# Hash operations
r.hset('user:2', 'name', 'Jane Smith')
r.hset('user:2', 'email', 'jane.smith@example.com')
r.hset('user:2', 'last_login', '2023-01-16')

user_data = r.hgetall('user:2')

# List operations
r.lpush('recent_users', 'user:1')
r.lpush('recent_users', 'user:2')
recent_users = r.lrange('recent_users', 0, 10)

# Set operations
r.sadd('online_users', 'user:1')
r.sadd('online_users', 'user:2')
online_users = r.smembers('online_users')
```

#### 3. Column-Family Stores
**Cassandra Example**
```sql
-- Create keyspace
CREATE KEYSPACE company
WITH replication = {
    'class': 'SimpleStrategy',
    'replication_factor': 3
};

-- Use keyspace
USE company;

-- Create table
CREATE TABLE employees (
    department_id int,
    employee_id int,
    first_name text,
    last_name text,
    email text,
    salary decimal,
    skills set<text>,
    hire_date timestamp,
    PRIMARY KEY (department_id, employee_id)
);

-- Insert data
INSERT INTO employees (department_id, employee_id, first_name, last_name, email, salary, skills, hire_date)
VALUES (1, 1, 'John', 'Doe', 'john.doe@company.com', 75000, {'JavaScript', 'Node.js'}, '2020-01-15');

INSERT INTO employees (department_id, employee_id, first_name, last_name, email, salary, skills, hire_date)
VALUES (1, 2, 'Jane', 'Smith', 'jane.smith@company.com', 80000, {'Python', 'Django'}, '2019-03-20');

-- Query data
SELECT * FROM employees WHERE department_id = 1;
SELECT * FROM employees WHERE department_id = 1 AND employee_id = 1;
```

#### 4. Graph Databases
**Neo4j Example**
```cypher
// Create nodes
CREATE 
    (eng:Department {name: 'Engineering', location: 'New York'}),
    (mkt:Department {name: 'Marketing', location: 'San Francisco'}),
    (john:Employee {id: 1, first_name: 'John', last_name: 'Doe', salary: 75000}),
    (jane:Employee {id: 2, first_name: 'Jane', last_name: 'Smith', salary: 80000}),
    (bob:Employee {id: 3, first_name: 'Bob', last_name: 'Johnson', salary: 65000})

// Create relationships
CREATE
    (john)-[:WORKS_IN {since: '2020-01-15'}]->(eng),
    (jane)-[:WORKS_IN {since: '2019-03-20'}]->(mkt),
    (bob)-[:WORKS_IN {since: '2021-06-10'}]->(eng),
    (john)-[:MANAGES]->(bob)

// Query: Find all employees in Engineering department
MATCH (e:Employee)-[r:WORKS_IN]->(d:Department {name: 'Engineering'})
RETURN e.first_name, e.last_name, r.since

// Query: Find managers and their direct reports
MATCH (manager:Employee)-[:MANAGES]->(report:Employee)
RETURN manager.first_name + ' ' + manager.last_name AS manager,
       report.first_name + ' ' + report.last_name AS report

// Query: Find employees earning more than average in their department
MATCH (e:Employee)-[:WORKS_IN]->(d:Department)
WITH d, avg(e.salary) as avg_salary
MATCH (e:Employee)-[:WORKS_IN]->(d)
WHERE e.salary > avg_salary
RETURN e.first_name, e.last_name, e.salary, avg_salary
```

---

## SQL vs NoSQL Comparison

### When to Use SQL

#### Ideal Use Cases
1. **Complex Queries and Joins**
```sql
-- Complex reporting query
SELECT 
    d.name as department_name,
    COUNT(e.id) as employee_count,
    AVG(e.salary) as avg_salary,
    MAX(e.salary) as max_salary,
    m.first_name as manager_name
FROM departments d
LEFT JOIN employees e ON d.id = e.department_id
LEFT JOIN employees m ON d.manager_id = m.id
WHERE e.hire_date >= '2020-01-01'
GROUP BY d.id, d.name, m.first_name
HAVING COUNT(e.id) > 5
ORDER BY avg_salary DESC;
```

2. **ACID Compliance Required**
```sql
-- Financial transaction requiring ACID
START TRANSACTION;

UPDATE accounts SET balance = balance - 1000 WHERE id = 1;
UPDATE accounts SET balance = balance + 1000 WHERE id = 2;

-- Both updates succeed or fail together
COMMIT;
```

3. **Structured Data with Clear Schema**
```sql
-- Well-defined schema
CREATE TABLE products (
    id INT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    category_id INT NOT NULL,
    price DECIMAL(10,2) CHECK (price > 0),
    stock_quantity INT DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (category_id) REFERENCES categories(id)
);
```

### When to Use NoSQL

#### Ideal Use Cases
1. **Rapid Development and Changing Requirements**
```javascript
// Flexible schema - add fields without migration
const user = {
    _id: 123,
    email: "user@example.com",
    profile: {
        name: "John Doe",
        age: 30,
        // New fields can be added anytime
        preferences: {
            theme: "dark",
            notifications: true
        }
    },
    // Array of varying data
    activities: [
        { type: "login", timestamp: new Date() },
        { type: "purchase", amount: 99.99, timestamp: new Date() }
    ]
};
```

2. **High Write Throughput**
```python
# Cassandra - optimized for high write throughput
from cassandra.cluster import Cluster

cluster = Cluster(['127.0.0.1'])
session = cluster.connect('company')

# Batch insert high volume data
prepared = session.prepare("""
    INSERT INTO user_events (user_id, event_time, event_type, data)
    VALUES (?, ?, ?, ?)
""")

# High write performance
for i in range(10000):
    session.execute(prepared, (i, datetime.now(), 'click', {'page': 'home'}))
```

3. **Horizontal Scaling and High Availability**
```yaml
# MongoDB sharded cluster configuration
sharding:
  configDB: configReplSet/config1:27019,config2:27019,config3:27019
  shards:
    - shardReplSet1/shard1a:27018,shard1b:27018,shard1c:27018
    - shardReplSet2/shard2a:27018,shard2b:27018,shard2c:27018
  mongos:
    - mongos1:27017
    - mongos2:27017
```

### Comparison Table

| Feature | SQL | NoSQL |
|---------|-----|-------|
| **Schema** | Fixed, predefined | Dynamic, flexible |
| **Data Structure** | Tables with rows and columns | Documents, key-value, graphs, etc. |
| **ACID Compliance** | Full ACID support | Eventually consistent (usually) |
| **Scalability** | Vertical scaling | Horizontal scaling |
| **Complex Queries** | Powerful JOINs and subqueries | Limited, often denormalized |
| **Development Speed** | Slower (migrations required) | Faster (flexible schema) |
| **Use Cases** | Complex transactions, reporting | Big data, real-time web apps |

---

## Indexing

### What is Indexing?
Indexing is a database optimization technique that improves the speed of data retrieval operations.

### How Indexes Work

#### Without Index (Full Table Scan)
```sql
-- Without index: scans entire table
SELECT * FROM employees WHERE last_name = 'Smith';
```

#### With Index (Index Seek)
```sql
-- With index: direct lookup
CREATE INDEX idx_employees_last_name ON employees(last_name);
SELECT * FROM employees WHERE last_name = 'Smith';
```

### Types of Indexes

#### 1. Single-Column Index
```sql
-- Basic index
CREATE INDEX idx_employees_email ON employees(email);

-- Unique index
CREATE UNIQUE INDEX idx_employees_unique_email ON employees(email);

-- Partial index (only index specific rows)
CREATE INDEX idx_employees_high_salary ON employees(salary) 
WHERE salary > 100000;
```

#### 2. Composite Index
```sql
-- Multiple columns
CREATE INDEX idx_employees_name_department ON employees(last_name, department_id);

-- Order matters in composite indexes
-- This index helps these queries:
SELECT * FROM employees WHERE last_name = 'Smith';
SELECT * FROM employees WHERE last_name = 'Smith' AND department_id = 1;

-- But NOT this query:
SELECT * FROM employees WHERE department_id = 1;
```

#### 3. Covering Index
```sql
-- Index that includes all columns needed for query
CREATE INDEX idx_employees_covering ON employees(last_name, first_name) 
INCLUDE (email, phone);

-- Query can be satisfied entirely from index
SELECT last_name, first_name, email, phone 
FROM employees 
WHERE last_name = 'Smith';
```

### Index Strategies

#### When to Create Indexes
```sql
-- High cardinality columns
CREATE INDEX idx_employees_ssn ON employees(ssn);

-- Foreign key columns
CREATE INDEX idx_employees_department_id ON employees(department_id);

-- Frequently searched columns
CREATE INDEX idx_products_name ON products(name);
CREATE INDEX idx_orders_date ON orders(order_date);

-- Columns used in WHERE, JOIN, ORDER BY
CREATE INDEX idx_employees_dept_salary ON employees(department_id, salary);
```

#### When to Avoid Indexes
```sql
-- Low cardinality columns (gender, status flags)
-- CREATE INDEX idx_employees_gender ON employees(gender); -- Usually not helpful

-- Small tables (few hundred rows)
-- Frequently updated tables (index maintenance overhead)
```

### Index Performance Analysis

#### Explain Plans
```sql
-- Analyze query performance
EXPLAIN ANALYZE 
SELECT * FROM employees 
WHERE last_name = 'Smith' AND department_id = 1;

-- Check index usage
EXPLAIN (FORMAT JSON)
SELECT e.first_name, e.last_name, d.name
FROM employees e
JOIN departments d ON e.department_id = d.id
WHERE e.salary > 50000
ORDER BY e.last_name;
```

#### Index Maintenance
```sql
-- Rebuild fragmented index
ALTER INDEX idx_employees_last_name REBUILD;

-- Update statistics
UPDATE STATISTICS employees;

-- Check index usage
SELECT 
    schemaname,
    tablename,
    indexname,
    idx_scan as index_scans,
    idx_tup_read as tuples_read,
    idx_tup_fetch as tuples_fetched
FROM pg_stat_user_indexes
WHERE tablename = 'employees';
```

### Advanced Indexing

#### Functional Indexes
```sql
-- Index on expression
CREATE INDEX idx_employees_lower_email ON employees(LOWER(email));

-- Now this query uses index:
SELECT * FROM employees WHERE LOWER(email) = 'john.doe@company.com';
```

#### Partial Indexes
```sql
-- Index only active employees
CREATE INDEX idx_employees_active ON employees(id) 
WHERE active = true;

-- Index only recent orders
CREATE INDEX idx_orders_recent ON orders(order_date) 
WHERE order_date > '2023-01-01';
```

#### Full-Text Search Index
```sql
-- For text search
CREATE INDEX idx_products_description_fts ON products 
USING gin(to_tsvector('english', description));

-- Search using index
SELECT * FROM products 
WHERE to_tsvector('english', description) @@ to_tsquery('computer & mouse');
```

---

## Normalization

### What is Normalization?
Normalization is the process of organizing data in a database to reduce redundancy and improve data integrity.

### Normal Forms

#### First Normal Form (1NF)
- Eliminate repeating groups
- Ensure atomicity of values

**Before 1NF:**
```sql
CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    customer_name VARCHAR(100),
    products VARCHAR(500) -- Comma-separated: 'Product A, Product B, Product C'
);
```

**After 1NF:**
```sql
CREATE TABLE orders (
    order_id INT,
    customer_name VARCHAR(100),
    product_name VARCHAR(100),
    quantity INT,
    PRIMARY KEY (order_id, product_name)
);
```

#### Second Normal Form (2NF)
- Meet 1NF requirements
- Remove partial dependencies (all non-key attributes depend on the whole primary key)

**Before 2NF:**
```sql
CREATE TABLE order_details (
    order_id INT,
    product_id INT,
    product_name VARCHAR(100), -- Depends only on product_id
    customer_name VARCHAR(100), -- Depends only on order_id
    quantity INT,
    PRIMARY KEY (order_id, product_id)
);
```

**After 2NF:**
```sql
CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    customer_name VARCHAR(100)
);

CREATE TABLE products (
    product_id INT PRIMARY KEY,
    product_name VARCHAR(100)
);

CREATE TABLE order_items (
    order_id INT,
    product_id INT,
    quantity INT,
    PRIMARY KEY (order_id, product_id),
    FOREIGN KEY (order_id) REFERENCES orders(order_id),
    FOREIGN KEY (product_id) REFERENCES products(product_id)
);
```

#### Third Normal Form (3NF)
- Meet 2NF requirements
- Remove transitive dependencies (no non-key attribute depends on another non-key attribute)

**Before 3NF:**
```sql
CREATE TABLE employees (
    employee_id INT PRIMARY KEY,
    first_name VARCHAR(50),
    last_name VARCHAR(50),
    department_id INT,
    department_name VARCHAR(100), -- Depends on department_id, not employee_id
    department_location VARCHAR(100) -- Depends on department_id
);
```

**After 3NF:**
```sql
CREATE TABLE employees (
    employee_id INT PRIMARY KEY,
    first_name VARCHAR(50),
    last_name VARCHAR(50),
    department_id INT,
    FOREIGN KEY (department_id) REFERENCES departments(department_id)
);

CREATE TABLE departments (
    department_id INT PRIMARY KEY,
    department_name VARCHAR(100),
    department_location VARCHAR(100)
);
```

### Practical Normalization Example

#### E-commerce Database Design

**Unnormalized:**
```sql
CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    customer_id INT,
    customer_name VARCHAR(100),
    customer_email VARCHAR(100),
    order_date DATE,
    product1_id INT,
    product1_name VARCHAR(100),
    product1_price DECIMAL(10,2),
    product1_quantity INT,
    product2_id INT,
    product2_name VARCHAR(100),
    product2_price DECIMAL(10,2),
    product2_quantity INT,
    -- ... more products
    total_amount DECIMAL(10,2)
);
```

**Normalized (3NF):**
```sql
-- Customers table
CREATE TABLE customers (
    customer_id INT PRIMARY KEY,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    phone VARCHAR(20),
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Products table
CREATE TABLE products (
    product_id INT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    description TEXT,
    price DECIMAL(10,2) NOT NULL CHECK (price > 0),
    category_id INT,
    stock_quantity INT DEFAULT 0,
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (category_id) REFERENCES categories(category_id)
);

-- Categories table
CREATE TABLE categories (
    category_id INT PRIMARY KEY,
    name VARCHAR(50) NOT NULL,
    parent_category_id INT,
    FOREIGN KEY (parent_category_id) REFERENCES categories(category_id)
);

-- Orders table
CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    customer_id INT NOT NULL,
    order_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    status VARCHAR(20) DEFAULT 'pending',
    total_amount DECIMAL(10,2) NOT NULL,
    shipping_address TEXT,
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
);

-- Order items table (junction table)
CREATE TABLE order_items (
    order_id INT,
    product_id INT,
    quantity INT NOT NULL CHECK (quantity > 0),
    unit_price DECIMAL(10,2) NOT NULL,
    PRIMARY KEY (order_id, product_id),
    FOREIGN KEY (order_id) REFERENCES orders(order_id),
    FOREIGN KEY (product_id) REFERENCES products(product_id)
);
```

### Denormalization

#### When to Denormalize
```sql
-- Example: Read-heavy reporting table
CREATE TABLE sales_summary (
    date DATE,
    product_id INT,
    product_name VARCHAR(100),
    category_name VARCHAR(50),
    total_quantity_sold INT,
    total_revenue DECIMAL(12,2),
    avg_unit_price DECIMAL(10,2),
    PRIMARY KEY (date, product_id)
);

-- Instead of joining every time:
SELECT 
    DATE(o.order_date) as date,
    p.product_id,
    p.name as product_name,
    c.name as category_name,
    SUM(oi.quantity) as total_quantity_sold,
    SUM(oi.quantity * oi.unit_price) as total_revenue,
    AVG(oi.unit_price) as avg_unit_price
FROM orders o
JOIN order_items oi ON o.order_id = oi.order_id
JOIN products p ON oi.product_id = p.product_id
JOIN categories c ON p.category_id = c.category_id
GROUP BY DATE(o.order_date), p.product_id, p.name, c.name;
```

---

## Transactions

### What are Transactions?
A transaction is a sequence of operations performed as a single logical unit of work.

### ACID Properties

#### 1. Atomicity
```sql
-- Bank transfer example
START TRANSACTION;

UPDATE accounts SET balance = balance - 1000 WHERE account_id = 1;
UPDATE accounts SET balance = balance + 1000 WHERE account_id = 2;

-- Both updates happen or neither happens
COMMIT;
-- or ROLLBACK; if error occurs
```

#### 2. Consistency
```sql
-- Ensure data remains consistent
START TRANSACTION;

INSERT INTO orders (customer_id, total_amount) VALUES (1, 100.00);
INSERT INTO order_items (order_id, product_id, quantity, unit_price) 
VALUES (LAST_INSERT_ID(), 1, 2, 50.00);

-- Database constraints ensure consistency
-- Foreign keys, check constraints, unique constraints
COMMIT;
```

#### 3. Isolation
```sql
-- Different isolation levels
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;
START TRANSACTION;

SELECT balance FROM accounts WHERE account_id = 1;
-- Other transactions can't see uncommitted changes
UPDATE accounts SET balance = balance - 100 WHERE account_id = 1;

COMMIT;
```

#### 4. Durability
```sql
-- Once committed, changes persist
START TRANSACTION;

UPDATE important_data SET value = 'critical' WHERE id = 1;
-- Changes are written to durable storage
COMMIT;

-- Even after crash, the change persists
```

### Transaction Control

#### Basic Transaction Syntax
```sql
-- Start transaction explicitly
START TRANSACTION;
-- or BEGIN;
-- or BEGIN TRANSACTION;

-- Perform operations
INSERT INTO table1 VALUES (...);
UPDATE table2 SET column = value WHERE condition;
DELETE FROM table3 WHERE condition;

-- Commit changes
COMMIT;

-- Or rollback on error
ROLLBACK;
```

#### Savepoints
```sql
START TRANSACTION;

INSERT INTO orders (customer_id, total_amount) VALUES (1, 100.00);
SAVEPOINT order_created;

INSERT INTO order_items (order_id, product_id, quantity, unit_price) 
VALUES (LAST_INSERT_ID(), 1, 2, 50.00);

-- Something went wrong with items
ROLLBACK TO SAVEPOINT order_created;

-- Try again with different items
INSERT INTO order_items (order_id, product_id, quantity, unit_price) 
VALUES (LAST_INSERT_ID(), 2, 1, 100.00);

COMMIT;
```

### Isolation Levels

#### Read Uncommitted
```sql
SET TRANSACTION ISOLATION LEVEL READ UNCOMMITTED;
START TRANSACTION;
-- Can see uncommitted changes from other transactions
SELECT * FROM accounts; -- Might see dirty reads
COMMIT;
```

#### Read Committed
```sql
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;
START TRANSACTION;
-- Can only see committed changes
SELECT * FROM accounts; -- No dirty reads
COMMIT;
```

#### Repeatable Read
```sql
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;
START TRANSACTION;
-- Consistent view throughout transaction
SELECT balance FROM accounts WHERE account_id = 1;
-- Same result even if other transactions update
SELECT balance FROM accounts WHERE account_id = 1;
COMMIT;
```

#### Serializable
```sql
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
START TRANSACTION;
-- Highest isolation, prevents phantom reads
SELECT COUNT(*) FROM accounts WHERE balance > 1000;
-- Same count even if other transactions insert
SELECT COUNT(*) FROM accounts WHERE balance > 1000;
COMMIT;
```

### Practical Transaction Examples

#### E-commerce Order Processing
```sql
DELIMITER //

CREATE PROCEDURE ProcessOrder(
    IN p_customer_id INT,
    IN p_product_id INT,
    IN p_quantity INT
)
BEGIN
    DECLARE EXIT HANDLER FOR SQLEXCEPTION
    BEGIN
        ROLLBACK;
        RESIGNAL;
    END;

    START TRANSACTION;

    -- Check product availability
    SELECT stock_quantity INTO @available_stock 
    FROM products 
    WHERE product_id = p_product_id 
    FOR UPDATE; -- Lock the row

    IF @available_stock < p_quantity THEN
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Insufficient stock';
    END IF;

    -- Get product price
    SELECT price INTO @product_price 
    FROM products 
    WHERE product_id = p_product_id;

    -- Create order
    INSERT INTO orders (customer_id, total_amount, status)
    VALUES (p_customer_id, @product_price * p_quantity, 'pending');

    SET @new_order_id = LAST_INSERT_ID();

    -- Add order item
    INSERT INTO order_items (order_id, product_id, quantity, unit_price)
    VALUES (@new_order_id, p_product_id, p_quantity, @product_price);

    -- Update stock
    UPDATE products 
    SET stock_quantity = stock_quantity - p_quantity 
    WHERE product_id = p_product_id;

    -- Update order status
    UPDATE orders SET status = 'completed' WHERE order_id = @new_order_id;

    COMMIT;
END //

DELIMITER ;
```

#### Banking Transaction
```sql
DELIMITER //

CREATE PROCEDURE TransferFunds(
    IN p_from_account INT,
    IN p_to_account INT,
    IN p_amount DECIMAL(10,2)
)
BEGIN
    DECLARE EXIT HANDLER FOR SQLEXCEPTION
    BEGIN
        ROLLBACK;
        RESIGNAL;
    END;

    START TRANSACTION;

    -- Check sufficient balance with lock
    SELECT balance INTO @current_balance 
    FROM accounts 
    WHERE account_id = p_from_account 
    FOR UPDATE;

    IF @current_balance < p_amount THEN
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Insufficient funds';
    END IF;

    -- Deduct from source account
    UPDATE accounts 
    SET balance = balance - p_amount 
    WHERE account_id = p_from_account;

    -- Add to destination account
    UPDATE accounts 
    SET balance = balance + p_amount 
    WHERE account_id = p_to_account;

    -- Record transaction
    INSERT INTO transactions (from_account, to_account, amount, transaction_date)
    VALUES (p_from_account, p_to_account, p_amount, NOW());

    COMMIT;
END //

DELIMITER ;
```

### Concurrent Access Patterns

#### Optimistic Locking
```sql
-- Add version column
ALTER TABLE products ADD COLUMN version INT DEFAULT 0;

-- Update with version check
UPDATE products 
SET 
    name = 'New Product Name',
    price = 29.99,
    version = version + 1
WHERE product_id = 1 AND version = 5;
-- If version changed, update affects 0 rows
```

#### Pessimistic Locking
```sql
-- Explicit lock
START TRANSACTION;

SELECT * FROM accounts 
WHERE account_id = 1 
FOR UPDATE; -- Exclusive lock

-- Other transactions wait for this lock
UPDATE accounts SET balance = balance - 100 WHERE account_id = 1;

COMMIT; -- Lock released
```

---

## Database Design

### Entity-Relationship Diagrams

#### Online Store ERD
```sql
-- Entities and Relationships
-- Customers (1) ---- (M) Orders
-- Orders (1) ---- (M) Order_Items  
-- Products (1) ---- (M) Order_Items
-- Categories (1) ---- (M) Products
-- Products (M) ---- (M) Tags (Many-to-Many)

-- Implementation
CREATE TABLE customers (
    customer_id INT PRIMARY KEY AUTO_INCREMENT,
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    first_name VARCHAR(100),
    last_name VARCHAR(100),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

CREATE TABLE addresses (
    address_id INT PRIMARY KEY AUTO_INCREMENT,
    customer_id INT NOT NULL,
    address_type ENUM('billing', 'shipping'),
    street_address VARCHAR(255),
    city VARCHAR(100),
    state VARCHAR(50),
    zip_code VARCHAR(20),
    country VARCHAR(50),
    is_default BOOLEAN DEFAULT FALSE,
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id) ON DELETE CASCADE
);

CREATE TABLE categories (
    category_id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL,
    description TEXT,
    parent_category_id INT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (parent_category_id) REFERENCES categories(category_id)
);

CREATE TABLE products (
    product_id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(255) NOT NULL,
    description TEXT,
    price DECIMAL(10,2) NOT NULL CHECK (price >= 0),
    compare_at_price DECIMAL(10,2) CHECK (compare_at_price >= 0),
    cost_price DECIMAL(10,2) CHECK (cost_price >= 0),
    sku VARCHAR(100) UNIQUE,
    barcode VARCHAR(100),
    track_quantity BOOLEAN DEFAULT TRUE,
    quantity INT DEFAULT 0 CHECK (quantity >= 0),
    category_id INT,
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (category_id) REFERENCES categories(category_id)
);

CREATE TABLE product_images (
    image_id INT PRIMARY KEY AUTO_INCREMENT,
    product_id INT NOT NULL,
    image_url VARCHAR(500) NOT NULL,
    alt_text VARCHAR(255),
    is_primary BOOLEAN DEFAULT FALSE,
    sort_order INT DEFAULT 0,
    FOREIGN KEY (product_id) REFERENCES products(product_id) ON DELETE CASCADE
);

CREATE TABLE tags (
    tag_id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50) UNIQUE NOT NULL,
    slug VARCHAR(50) UNIQUE NOT NULL
);

CREATE TABLE product_tags (
    product_id INT NOT NULL,
    tag_id INT NOT NULL,
    PRIMARY KEY (product_id, tag_id),
    FOREIGN KEY (product_id) REFERENCES products(product_id) ON DELETE CASCADE,
    FOREIGN KEY (tag_id) REFERENCES tags(tag_id) ON DELETE CASCADE
);

CREATE TABLE orders (
    order_id INT PRIMARY KEY AUTO_INCREMENT,
    order_number VARCHAR(50) UNIQUE NOT NULL,
    customer_id INT,
    status ENUM('pending', 'processing', 'shipped', 'delivered', 'cancelled') DEFAULT 'pending',
    total_amount DECIMAL(10,2) NOT NULL CHECK (total_amount >= 0),
    tax_amount DECIMAL(10,2) DEFAULT 0 CHECK (tax_amount >= 0),
    shipping_amount DECIMAL(10,2) DEFAULT 0 CHECK (shipping_amount >= 0),
    discount_amount DECIMAL(10,2) DEFAULT 0 CHECK (discount_amount >= 0),
    shipping_address_id INT,
    billing_address_id INT,
    payment_method VARCHAR(50),
    payment_status ENUM('pending', 'paid', 'failed', 'refunded') DEFAULT 'pending',
    notes TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id),
    FOREIGN KEY (shipping_address_id) REFERENCES addresses(address_id),
    FOREIGN KEY (billing_address_id) REFERENCES addresses(address_id)
);

CREATE TABLE order_items (
    order_item_id INT PRIMARY KEY AUTO_INCREMENT,
    order_id INT NOT NULL,
    product_id INT NOT NULL,
    quantity INT NOT NULL CHECK (quantity > 0),
    unit_price DECIMAL(10,2) NOT NULL CHECK (unit_price >= 0),
    total_price DECIMAL(10,2) GENERATED ALWAYS AS (quantity * unit_price) STORED,
    FOREIGN KEY (order_id) REFERENCES orders(order_id) ON DELETE CASCADE,
    FOREIGN KEY (product_id) REFERENCES products(product_id)
);

CREATE TABLE inventory_logs (
    log_id INT PRIMARY KEY AUTO_INCREMENT,
    product_id INT NOT NULL,
    change_type ENUM('purchase', 'sale', 'adjustment', 'return'),
    quantity_change INT NOT NULL,
    new_quantity INT NOT NULL,
    reason VARCHAR(255),
    reference_id INT, -- order_id, purchase_order_id, etc.
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (product_id) REFERENCES products(product_id) ON DELETE CASCADE
);
```

### Data Types and Constraints

#### Choosing Appropriate Data Types
```sql
-- String types
VARCHAR(255)        -- Variable length string
CHAR(10)            -- Fixed length string
TEXT                -- Large text
ENUM('active', 'inactive') -- Predefined values

-- Numeric types
TINYINT             -- -128 to 127
INT                 -- -2^31 to 2^31-1
BIGINT              -- Large integers
DECIMAL(10,2)       -- Exact decimal, 10 digits with 2 decimal places
FLOAT               -- Approximate floating point
DOUBLE              -- Double precision

-- Date and time
DATE                -- YYYY-MM-DD
TIME                -- HH:MM:SS
DATETIME            -- YYYY-MM-DD HH:MM:SS
TIMESTAMP           -- Unix timestamp
YEAR                -- Year

-- Binary types
BLOB                -- Binary large object
LONGBLOB            -- Very large binary

-- Boolean
BOOLEAN             -- TRUE/FALSE
TINYINT(1)          -- Alternative for boolean
```

#### Constraints
```sql
CREATE TABLE example (
    id INT PRIMARY KEY AUTO_INCREMENT,
    
    -- NOT NULL constraint
    name VARCHAR(100) NOT NULL,
    
    -- UNIQUE constraint
    email VARCHAR(255) UNIQUE,
    
    -- CHECK constraint
    age INT CHECK (age >= 0 AND age <= 150),
    salary DECIMAL(10,2) CHECK (salary > 0),
    
    -- DEFAULT values
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    status VARCHAR(20) DEFAULT 'active',
    
    -- FOREIGN KEY constraints
    department_id INT,
    FOREIGN KEY (department_id) REFERENCES departments(id) 
        ON DELETE SET NULL 
        ON UPDATE CASCADE
);
```

---

## Performance Optimization

### Query Optimization

#### Execution Plan Analysis
```sql
-- Analyze query performance
EXPLAIN FORMAT=JSON
SELECT 
    c.first_name,
    c.last_name,
    o.order_date,
    o.total_amount,
    p.name as product_name,
    oi.quantity
FROM customers c
JOIN orders o ON c.customer_id = o.customer_id
JOIN order_items oi ON o.order_id = oi.order_id
JOIN products p ON oi.product_id = p.product_id
WHERE o.order_date >= '2023-01-01'
ORDER BY o.total_amount DESC
LIMIT 100;
```

#### Query Optimization Techniques
```sql
-- 1. Use EXISTS instead of IN for large datasets
-- Slow with large subquery
SELECT * FROM products 
WHERE category_id IN (SELECT category_id FROM categories WHERE parent_id = 1);

-- Faster alternative
SELECT p.* FROM products p
WHERE EXISTS (
    SELECT 1 FROM categories c 
    WHERE c.category_id = p.category_id AND c.parent_id = 1
);

-- 2. Avoid SELECT *
SELECT customer_id, first_name, last_name, email 
FROM customers 
WHERE active = true;

-- 3. Use LIMIT for testing
SELECT * FROM orders ORDER BY order_date DESC LIMIT 10;

-- 4. Optimize JOIN conditions
-- Add indexes on join columns
CREATE INDEX idx_orders_customer_id ON orders(customer_id);
CREATE INDEX idx_order_items_order_id ON order_items(order_id);
CREATE INDEX idx_order_items_product_id ON order_items(product_id);

-- 5. Use covering indexes
CREATE INDEX idx_customers_covering ON customers(customer_id, first_name, last_name, email);
```

### Database Configuration

#### MySQL Configuration
```ini
# my.cnf - MySQL Configuration
[mysqld]
# Memory settings
innodb_buffer_pool_size = 2G
innodb_log_file_size = 256M
key_buffer_size = 256M

# Connection settings
max_connections = 200
thread_cache_size = 10

# Query cache (disable for high write systems)
query_cache_type = 0
query_cache_size = 0

# InnoDB settings
innodb_flush_log_at_trx_commit = 1
innodb_lock_wait_timeout = 50
innodb_io_capacity = 200

# Logging
slow_query_log = 1
slow_query_log_file = /var/log/mysql/slow.log
long_query_time = 2
```

#### PostgreSQL Configuration
```ini
# postgresql.conf - PostgreSQL Configuration
# Memory settings
shared_buffers = 2GB
work_mem = 64MB
maintenance_work_mem = 256MB

# Connection settings
max_connections = 200
shared_preload_libraries = 'pg_stat_statements'

# Write-ahead log
wal_level = replica
max_wal_size = 2GB
min_wal_size = 1GB

# Query planning
random_page_cost = 1.1
effective_cache_size = 4GB

# Monitoring
log_statement = 'none'
log_duration = off
log_lock_waits = on
deadlock_timeout = 1s
```

### Monitoring and Maintenance

#### Performance Monitoring Queries
```sql
-- Find slow queries
SELECT 
    query,
    calls,
    total_time,
    mean_time,
    rows
FROM pg_stat_statements 
ORDER BY mean_time DESC 
LIMIT 10;

-- Check table sizes
SELECT 
    table_name,
    pg_size_pretty(pg_total_relation_size(quote_ident(table_name))) as size
FROM information_schema.tables 
WHERE table_schema = 'public'
ORDER BY pg_total_relation_size(quote_ident(table_name)) DESC;

-- Index usage statistics
SELECT 
    schemaname,
    tablename,
    indexname,
    idx_scan as index_scans,
    idx_tup_read as tuples_read,
    idx_tup_fetch as tuples_fetched
FROM pg_stat_user_indexes 
WHERE idx_scan = 0; -- Unused indexes

-- Lock monitoring
SELECT 
    pid,
    usename,
    query,
    wait_event_type,
    wait_event,
    state
FROM pg_stat_activity 
WHERE state = 'active' AND wait_event IS NOT NULL;
```

#### Maintenance Operations
```sql
-- Regular maintenance tasks

-- Update statistics
ANALYZE table_name;

-- Rebuild table (reclaim space)
VACUUM FULL table_name;

-- Reindex table
REINDEX TABLE table_name;

-- Check for table bloat
SELECT 
    schemaname,
    tablename,
    n_dead_tup as dead_tuples,
    n_live_tup as live_tuples,
    round(n_dead_tup::numeric / (n_live_tup + n_dead_tup) * 100, 2) as dead_percent
FROM pg_stat_user_tables 
WHERE n_live_tup + n_dead_tup > 1000
ORDER BY dead_percent DESC;
```

---

## Advanced Concepts

### Partitioning

#### Range Partitioning
```sql
-- Partition orders by date
CREATE TABLE orders_partitioned (
    order_id INT,
    customer_id INT,
    order_date DATE,
    total_amount DECIMAL(10,2),
    status VARCHAR(20)
) PARTITION BY RANGE (YEAR(order_date)) (
    PARTITION p2020 VALUES LESS THAN (2021),
    PARTITION p2021 VALUES LESS THAN (2022),
    PARTITION p2022 VALUES LESS THAN (2023),
    PARTITION p2023 VALUES LESS THAN (2024),
    PARTITION p_future VALUES LESS THAN MAXVALUE
);

-- Query specific partition
SELECT * FROM orders_partitioned PARTITION (p2023);
```

#### List Partitioning
```sql
-- Partition by region
CREATE TABLE customers_partitioned (
    customer_id INT,
    first_name VARCHAR(50),
    last_name VARCHAR(50),
    email VARCHAR(100),
    region VARCHAR(20)
) PARTITION BY LIST (region) (
    PARTITION p_north VALUES IN ('north_east', 'north_west'),
    PARTITION p_south VALUES IN ('south_east', 'south_west'),
    PARTITION p_central VALUES IN ('midwest'),
    PARTITION p_other VALUES IN (DEFAULT)
);
```

### Full-Text Search

#### PostgreSQL Full-Text Search
```sql
-- Create full-text search index
ALTER TABLE products ADD COLUMN search_vector tsvector;
UPDATE products SET search_vector = 
    to_tsvector('english', name || ' ' || COALESCE(description, ''));

CREATE INDEX idx_products_search ON products USING gin(search_vector);

-- Search with ranking
SELECT 
    name,
    description,
    ts_rank(search_vector, query) as rank
FROM products, to_tsquery('computer & gaming') query
WHERE search_vector @@ query
ORDER BY rank DESC;

-- Advanced search with weights
UPDATE products SET search_vector =
    setweight(to_tsvector('english', name), 'A') ||
    setweight(to_tsvector('english', COALESCE(description, '')), 'B');
```

### JSON Support

#### PostgreSQL JSON Operations
```sql
-- JSON column
ALTER TABLE products ADD COLUMN metadata JSONB;

-- Insert JSON data
UPDATE products SET metadata = '{
    "specifications": {
        "weight": "2.5kg",
        "dimensions": "30x20x10cm"
    },
    "features": ["wireless", "bluetooth", "rechargeable"],
    "warranty": {
        "period": "2 years",
        "type": "manufacturer"
    }
}' WHERE product_id = 1;

-- Query JSON data
SELECT 
    name,
    metadata->'specifications'->>'weight' as weight,
    metadata->'warranty'->>'period' as warranty_period
FROM products 
WHERE metadata @> '{"features": ["wireless"]}';

-- JSON indexing
CREATE INDEX idx_products_metadata ON products USING gin(metadata);
```

### Advanced SQL Features

#### Window Functions
```sql
-- Rank employees by salary within department
SELECT 
    first_name,
    last_name,
    department_id,
    salary,
    RANK() OVER (PARTITION BY department_id ORDER BY salary DESC) as dept_rank,
    AVG(salary) OVER (PARTITION BY department_id) as dept_avg_salary,
    salary - LAG(salary) OVER (PARTITION BY department_id ORDER BY salary) as salary_diff
FROM employees;

-- Moving average
SELECT 
    order_date,
    total_amount,
    AVG(total_amount) OVER (
        ORDER BY order_date 
        ROWS BETWEEN 6 PRECEDING AND CURRENT ROW
    ) as weekly_moving_avg
FROM orders
ORDER BY order_date;
```

#### Recursive Queries
```sql
-- Organizational hierarchy
WITH RECURSIVE employee_hierarchy AS (
    -- Anchor: top-level managers
    SELECT 
        employee_id,
        first_name,
        last_name,
        manager_id,
        1 as level,
        first_name || ' ' || last_name as path
    FROM employees 
    WHERE manager_id IS NULL
    
    UNION ALL
    
    -- Recursive: subordinates
    SELECT 
        e.employee_id,
        e.first_name,
        e.last_name,
        e.manager_id,
        eh.level + 1,
        eh.path || ' -> ' || e.first_name || ' ' || e.last_name
    FROM employees e
    JOIN employee_hierarchy eh ON e.manager_id = eh.employee_id
)
SELECT 
    employee_id,
    first_name,
    last_name,
    level,
    path
FROM employee_hierarchy
ORDER BY path;
```

## Getting Started Checklist

### Phase 1: Beginner
- [ ] Understand basic database concepts
- [ ] Learn SQL fundamentals (SELECT, INSERT, UPDATE, DELETE)
- [ ] Practice with simple queries
- [ ] Understand primary keys and foreign keys
- [ ] Learn basic JOIN operations

### Phase 2: Intermediate
- [ ] Master complex SQL queries
- [ ] Understand normalization principles
- [ ] Learn about indexes and their impact
- [ ] Practice transaction management
- [ ] Explore different database types

### Phase 3: Advanced
- [ ] Design complex database schemas
- [ ] Optimize query performance
- [ ] Implement advanced indexing strategies
- [ ] Master transaction isolation levels
- [ ] Learn database administration tasks

### Phase 4: Expert
- [ ] Design for high availability and scalability
- [ ] Implement replication and sharding
- [ ] Master advanced SQL features
- [ ] Optimize for specific workloads
- [ ] Design multi-database architectures

## Additional Resources

### Learning Platforms
- [SQLZoo](https://sqlzoo.net/)
- [PostgreSQL Tutorial](https://www.postgresqltutorial.com/)
- [MongoDB University](https://university.mongodb.com/)
- [Redis University](https://university.redis.com/)

### Documentation
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [MySQL Documentation](https://dev.mysql.com/doc/)
- [MongoDB Documentation](https://docs.mongodb.com/)
- [Redis Documentation](https://redis.io/documentation)

### Tools
- **GUI Clients**: pgAdmin, MySQL Workbench, DBeaver, TablePlus
- **Monitoring**: Prometheus, Grafana, Percona Monitoring and Management
- **Backup**: pgBackRest, mysqldump, mongodump
- **Migration**: Flyway, Liquibase, Sqitch

This comprehensive database wiki provides a solid foundation from beginner to advanced concepts. Start with the basics, practice extensively, and gradually work through the more advanced topics as you build real-world applications.