# Experiment 2: DDL Commands

## AIM
To study and implement DDL commands and different types of constraints.

## THEORY

### 1. CREATE
Used to create a new relation (table).

**Syntax:**
```sql
CREATE TABLE (
  field_1 data_type(size),
  field_2 data_type(size),
  ...
);
```
### 2. ALTER
Used to add, modify, drop, or rename fields in an existing relation.
(a) ADD
```sql
ALTER TABLE std ADD (Address CHAR(10));
```
(b) MODIFY
```sql
ALTER TABLE relation_name MODIFY (field_1 new_data_type(size));
```
(c) DROP
```sql
ALTER TABLE relation_name DROP COLUMN field_name;
```
(d) RENAME
```sql
ALTER TABLE relation_name RENAME COLUMN old_field_name TO new_field_name;
```
### 3. DROP TABLE
Used to permanently delete the structure and data of a table.
```sql
DROP TABLE relation_name;
```
### 4. RENAME
Used to rename an existing database object.
```sql
RENAME TABLE old_relation_name TO new_relation_name;
```
### CONSTRAINTS
Constraints are used to specify rules for the data in a table. If there is any violation between the constraint and the data action, the action is aborted by the constraint. It can be specified when the table is created (using CREATE TABLE) or after it is created (using ALTER TABLE).
### 1. NOT NULL
When a column is defined as NOT NULL, it becomes mandatory to enter a value in that column.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) NOT NULL
);
```
### 2. UNIQUE
Ensures that values in a column are unique.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) UNIQUE
);
```
### 3. CHECK
Specifies a condition that each row must satisfy.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) CHECK (logical_expression)
);
```
### 4. PRIMARY KEY
Used to uniquely identify each record in a table.
Properties:
Must contain unique values.
Cannot be null.
Should contain minimal fields.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) PRIMARY KEY
);
```
### 5. FOREIGN KEY
Used to reference the primary key of another table.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size),
  FOREIGN KEY (column_name) REFERENCES other_table(column)
);
```
### 6. DEFAULT
Used to insert a default value into a column if no value is specified.

Syntax:
```sql
CREATE TABLE Table_Name (
  col_name1 data_type,
  col_name2 data_type,
  col_name3 data_type DEFAULT 'default_value'
);
```

**Question 1**
--
-- Paste Question 1 here
```
Insert a product with ProductID 104, Name Tablet, and Category Electronics into the Products table, where Price and Stock should use default values.

For example:

Test	Result
SELECT ProductID, Name, Category, Price, Stock 
FROM Products 
WHERE ProductID = 104;
ProductID   Name        Category     Price       Stock
----------  ----------  -----------  ----------  ----------
104         Tablet      Electronics  100         50
```

**Output:**
```
INSERT INTO PRODUCTS (PRODUCTID,NAME,CATEGORY) VALUES (104,'Tablet','Electronics');
```
<img width="1262" height="277" alt="image" src="https://github.com/user-attachments/assets/07c773b2-a488-4c87-9a5b-218e7785a4bc" />


**Question 2**
---
```
Write an SQL query to add two new columns, designation and net_salary, to the table Companies. The designation column should have a data type of varchar(50), and the net_salary column should have a data type of number.

 

 

For example:

Test	Result
pragma table_info('Companies');
cid         name        type        notnull     dflt_value  pk
----------  ----------  ----------  ----------  ----------  ----------
0           id          int         0                       0
1           name        varchar(50  0                       0
2           address     text        0                       0
3           email       varchar(50  0                       0
4           phone       varchar(10  0                       0
5           designatio  varchar(50  0                       0
6           net_salary  number      0                       0

```

**Output:**
```
ALTER TABLE companies ADD COLUMN designation varchar(50);
alter table companies add column net_salary number;
```
<img width="1187" height="342" alt="image" src="https://github.com/user-attachments/assets/d22fb1a4-5aec-4aba-abce-c0ef19654d85" />

**Question 3**
---
```
create a table named jobs including columns job_id, job_title, min_salary and max_salary, and make sure that, the default value for job_title is blank and min_salary is 8000 and max_salary is NULL will be entered automatically at the time of insertion if no value assigned for the specified columns.
For example:

Test	Result
INSERT INTO jobs (job_id, job_title, min_salary, max_salary) VALUES (1, 'Software Engineer', 9000, 15000);
SELECT * FROM jobs;
job_id      job_title          min_salary  max_salary
----------  -----------------  ----------  ----------
1           Software Engineer  9000        15000
```

**Output:**
```
create table jobs (job_id int,job_title varchar(50) default '',min_salary int default 8000,max_salary int defualt null);
```
<img width="1197" height="297" alt="image" src="https://github.com/user-attachments/assets/dec4fdda-573c-4c8e-aaa0-85412ab714c9" />


**Question 4**
---
```
Create a table named Locations with the following columns:

LocationID as INTEGER
LocationName as TEXT
Address as TEXT
For example:

Test	Result
pragma table_info('Locations');
cid       name             type        notnull     dflt_value  pk
--------  ---------------  ----------  ----------  ----------  ----------
0         LocationID       INTEGER     0                       0
1         LocationName     TEXT        0                       0
2         Address          TEXT        0                       0
```

**Output:**

```
create table Locations (LocationID INTEGER,LocationName TEXT,Address TEXT);
```
<img width="1181" height="342" alt="image" src="https://github.com/user-attachments/assets/48e43258-9829-44c1-a880-f0b458ba0ceb" />

**Question 5**
```
In the Books table, insert a record where some fields are NULL, another record where all fields are filled without any NULL values, and a third record where some fields are filled, and others are left as NULL.

ISBN             Title                      Author           Publisher   Year
---------------  -------------------------  ---------------  ----------  ----------
978-1234567890   Introduction to AI         John Doe
978-9876543210   Deep Learning              Jane Doe         TechPress   2022
978-1122334455   Cybersecurity Essentials   Alice Smith                  2021
For example:

Test	Result
SELECT * FROM Books;
ISBN             Title                      Author           Publisher   Year
---------------  -------------------------  ---------------  ----------  ----------
978-1234567890   Introduction to AI         John Doe
978-9876543210   Deep Learning              Jane Doe         TechPress   2022
978-1122334455   Cybersecurity Essentials   Alice Smith                  2021
```

**Output:**

```
insert into books (ISBN,Title,Author,Publisher,Year) Values ('978-1234567890','Introduction to AI','John Doe',null,null);
insert into books (ISBN,Title,Author,Publisher,Year) Values('978-9876543210','Deep Learning','Jane Doe','TechPress',2022);
insert into books (ISBN,Title,Author,Publisher,Year) Values('978-1122334455','Cybersecurity Essentials',   'Alice Smith',NULL,  2021);
```
<img width="1232" height="247" alt="image" src="https://github.com/user-attachments/assets/d7adab44-28a1-40cb-9e03-19420645f1f1" />


**Question 6**
---
```
Create a table named Employees with the following constraints:

EmployeeID should be the primary key.
FirstName and LastName should be NOT NULL.
Email should be unique.
Salary should be greater than 0.
DepartmentID should be a foreign key referencing the Departments table.
For example:

Test	Result
-- Attempt to insert a record with NULL FirstName
INSERT INTO Employees (EmployeeID, FirstName, LastName, Email, Salary, DepartmentID)
VALUES (1, NULL, 'Doe', 'john.doe@example.com', 50000, 1);
Error: NOT NULL constraint failed: Employees.FirstName

```

**Output:**

```
create table Employees (EmployeeID INT PRIMARY KEY,FirstName varchar(20) not null,LastName varchar(20) not null,Email varchar(50) unique,salary number check (salary>0),DepartmentID INT, FOREIGN KEY (DepartmentID) references Departments(DepartmentID));
```
<img width="1207" height="447" alt="image" src="https://github.com/user-attachments/assets/1105e5ea-6a3c-4ecf-aa75-af3d1fac11e8" />

**Question 7**
---
```
Insert all books from Out_of_print_books into Books

Table attributes are ISBN, Title, Author, Publisher, YearPublished

For example:

Test	Result
select * from Books;
ISBN            Title           Author              Publisher      YearPublished
--------------  --------------  ------------------  -------------  -------------
978-1234567890  The Lost World  Arthur Conan Doyle  Vintage Books  1912
978-0987654321  Gone with the   Margaret Mitchell   Macmillan      1936
978-1122334455  Moby Dick       Herman Melville     Harper & Brot  1851
```

**Output:**
```
INSERT into books (ISBN, Title, Author, Publisher, YearPublished) select ISBN, Title, Author, Publisher, YearPublished from Out_of_print_books;
```
<img width="1190" height="277" alt="image" src="https://github.com/user-attachments/assets/530abcee-4bf3-4ec7-9b56-1ade2a1de4c7" />

**Question 8**
```
Create a table named Products with the following constraints:

ProductID should be the primary key.
ProductName should be NOT NULL.
Price is of real datatype and should be greater than 0.
Stock is of integer datatype and should be greater than or equal to 0.
For example:

Test	Result
INSERT INTO Products
VALUES (1, NULL,0,5);
Error: NOT NULL constraint failed: Products.ProductName
```

**Output:**

```
create table Products (Productid int primary key,ProductName varchar(100) not null,Price real check (Price>0),Stock int check (stock >=0)); 
```
<img width="1190" height="277" alt="image" src="https://github.com/user-attachments/assets/4c9a814e-7178-41ba-adbc-ef7336f19989" />


**Question 9**
---
```
Create a table named Orders with the following constraints:
OrderID as INTEGER should be the primary key.
OrderDate as DATE should be not NULL.
CustomerID as INTEGER should be a foreign key referencing Customers(CustomerID).
For example:

Test	Result
INSERT INTO Customers (CustomerID, FirstName, LastName, Email) VALUES (1, 'Alice', 'Johnson', 'alice.johnson@example.com');
INSERT INTO Orders (OrderID, OrderDate, CustomerID) VALUES (1, '2024-08-01', 1);
select * from orders;
OrderID     OrderDate   CustomerID
----------  ----------  ----------
1           2024-08-01  1

```

**Output:**
```
create table Orders (OrderID int primary key,OrderDate date not null,CustomerID int,Foreign key(CustomerID) references Customers(CustomerID));
```
<img width="1186" height="246" alt="image" src="https://github.com/user-attachments/assets/69b700eb-8978-497e-b48b-2cc3849aa296" />



**Question 10**
---
```
Write a SQL query to Add a new column State as text in the Student_details table.

Sample table: Student_details

 cid              name             type   notnull     dflt_value  pk
---------------  ---------------  -----  ----------  ----------  ----------
0                RollNo           int    0                       1
1                Name             VARCH  1                       0
2                Gender           TEXT   1                       0
3                Subject          VARCH  0                       0
4                MARKS            INT (  0                       0
For example:

Test	Result
pragma table_info('Student_details');
cid         name        type        notnull     dflt_value  pk
----------  ----------  ----------  ----------  ----------  ----------
0           RollNo      int         0                       1
1           Name        VARCHAR(10  1                       0
2           Gender      TEXT        1                       0
3           Subject     VARCHAR(30  0                       0
4           MARKS       INT (3)     0                       0
5           State       TEXT        0                       0

```

**Output:**
<img width="1201" height="372" alt="image" src="https://github.com/user-attachments/assets/b2a2ee2e-bf33-4ac3-967d-ae25e0dba182" />



## RESULT
Thus, the SQL queries to implement different types of constraints and DDL commands have been executed successfully.
