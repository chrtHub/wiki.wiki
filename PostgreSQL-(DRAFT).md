# Data Migrations
1. Schema migration: Add new column(s)
1. API Update: Write to both the old column(s) and to new column(s)
1. Data migration: Run a script to migrate data from the old column(s) to the new column(s)
1. API Update: Write only to the new column(s)
1. Schema migration: Drop old column(s)

# SSH Tunneling to an RDS instance
* Run a EC2 bastion server in a public subnet in the same VPC as the RDS instance
* Option 1 of 2: Use pgAdmin SSH tunnel options when creating a Server in pgAdmin
* Option 2 of 2: Establish tunnel via CLI, then use pgAdmin to connect to RDS instance
```sh
##-- protect pem file --##
chmod 400 chrt-1-bastion-postgres-02.pem
##-- check that permission is now read-only --##
ls -l

##-- Variables --##
# Chosen local port - 2222
# RDS instance - db-instance-chrt-user-trading-data.cmlzf31dlxgq.us-east-1.rds.amazonaws.com
# PostgreSQL port - 5432
# User - ec2-user
# EC2 Bastion instance public IPv4 (as of 2022-12-25) - 18.207.101.199

##-- SSH tunnel from localhost --> EC2 --> RDS --##
ssh -i "chrt-1-bastion-postgres-02.pem" -NL 2222:db-instance-chrt-user-trading-data.cmlzf31dlxgq.us-east-1.rds.amazonaws.com:5432 ec2-user@18.207.101.199

##-- Check if tunnel is established on port 2222 --##
netstat -ntaP tcp | grep -i LISTEN | grep 2222
```


# Resources
* [W3 SQL Reference](https://www.w3schools.com/sql/sql_join_full.asp)

***
# Defining the schema
* Key questions
  * What kind of thing is being stored? e.g. cities
  * What properties does this thing have? e.g. name, country, population, area
  * What type of data does each property require? string, string, number, number
* Primary Key - uniquely identifies a record in a table
* Foreign Key - a value which associates a record in one table with with a record in another table
  * the 'many' side of a one-to-many relationship gets a foreign key
```sql
ON DELETE NO ACTION
ON DELETE RESTRICT
ON DELETE CASCADE
ON DELETE SET NULL
ON DELETE SET DEFAULT
```
```sql
CREATE TABLE photos (
	id SERIAL PRIMARY KEY,
	url VARCHAR(200),
	user_id INTEGER REFERENCES users(id)
);
```
```sql
CREATE TABLE tablename (
    column1name VARCHAR(100)
    column2name INTEGER
);
```
```sql
INSERT INTO cities (name, country, population, area)
VALUES 
	('Delhi', 'India', 28125000, 2240),
	('Shanghai', 'China', 22125000, 4015);
```
* Alter schema
```sql
ALTER TABLE products
ALTER COLUMN price
SET NOT NULL;
```
## Types
* `id` column - `SERIAL`
* number with out decimal - `integer`
* number with high accuracy - `numeric`
* number with decimal - `double precision`
## Indexes
* Primary Keys and values with UNIQUE constraints get indexes automatically
```sql
CREATE INDEX transactions_trade_id_idx ON Transactions (trade_id);
```

***
# Retrieving information
## Basics
* Keywords - actions, e.g. `CREATE TABLE`
* Identifiers - things to act on, e.g. `cities` (as a name for a table)
```sql
SELECT name, area FROM cities WHERE area > 4000;
-- execution order --
FROM cities -- data source
WHERE area > 4000 -- condition for filtering rows
SELECT name, area -- columns of data to return
```
## Operators
* Integer Operators
  * add - `+`, subtract - `-`, multiply - `*`, divide - `/`, 
  * exponent - `^`, square root - `|/`, absolute value - `@`, remainder - `%`
* String Operators and Functions
  * `||` - join two strings
  * `CONCAT()` - join two strings
  * `LOWER()`, `UPPER()` - make string lowercase or uppercase
  * `LENGTH()` - number of chars in string
## Joins
```sql
JOIN -- inner join
LEFT JOIN -- left outer join
RIGHT JOIN - right outer join
FULL OUTER JOIN - left and right outer joins
```
## Aggregations
```sql
COUNT()
MAX()
MIN()
SUM()
AVG()
```
```sql
FROM 
JOIN
WHERE
GROUP BY
HAVING
```
## Unions and Intersections
```sql
UNION
UNION ALL
INTERSECT
INTERSECT ALL
EXCEPT
EXCEPT ALL
```
## Subqueries
* Understand the shape of the result of a query to know where a subquery can be inserted
* For FROM a subquery result, use an alias for the subquery
```sql
ALL
SOME -- same as ANY
```

***
# Adding data
```sql
INSERT INTO products (name, department, price, weight)
VALUES ('Shirt', 'Tools', 24, 1);
```
* Database-side validation
```sql
value INTEGER NOT NULL
value INTEGER DEFAULT 999
value VARCHAR(50) NOT NULL
value VARCHAR(50) UNIQUE
```
* Updating data
```sql
UPDATE products
SET price = 999
WHERE price IS null;
```
***

# Testing and query tuning
```sql
EXPLAIN
EXPLAIN ANALYZE
```

***
# Common Table Expressions and Views
* Common Table Expressions
* Recursive CTEs
* Views
* Materialized Views

## Transactions
* BEGIN, UPDATE, COMMIT, ROLLBACK

## Migrations
* Schema Migrations
* Data Migrations

***

# Managing the database in production


***

# Tools
* [pgAdmin](https://www.pgadmin.org/)