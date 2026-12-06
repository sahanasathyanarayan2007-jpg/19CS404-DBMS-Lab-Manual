# Experiment 5: Subqueries and Views

## AIM
To study and implement subqueries and views.

## THEORY

### Subqueries
A subquery is a query inside another SQL query and is embedded in:
- WHERE clause
- HAVING clause
- FROM clause

**Types:**
- **Single-row subquery**:
  Sub queries can also return more than one value. Such results should be made use along with the operators in and any.
- **Multiple-row subquery**:
  Here more than one subquery is used. These multiple sub queries are combined by means of ‘and’ & ‘or’ keywords.
- **Correlated subquery**:
  A subquery is evaluated once for the entire parent statement whereas a correlated Sub query is evaluated once per row processed by the parent statement.

**Example:**
```sql
SELECT * FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);
```
### Views
A view is a virtual table based on the result of an SQL SELECT query.
**Create View:**
```sql
CREATE VIEW view_name AS
SELECT column1, column2 FROM table_name WHERE condition;
```
**Drop View:**
```sql
DROP VIEW view_name;
```

**Question 1**
--
```
Write a SQL query to List departments with names longer than the average length

Departments Table (attributes: department_id, department_name)



For example:

Result
depar  department_name
-----  ---------------
5      Anesthesiologis

```

**Output:**

```
SELECT department_id, department_name
FROM Departments
WHERE LENGTH(department_name) > (
    SELECT AVG(LENGTH(department_name))
    FROM Departments
);
```
<img width="547" height="345" alt="image" src="https://github.com/user-attachments/assets/ef0d1aeb-e671-4a13-9513-c7f5d777c970" />

**Question 2**
---
```
From the following tables write a SQL query to count the number of customers with grades above the average in New York City. Return grade and count.

customer table

name         type
-----------  ----------
customer_id  int
cust_name    text
city         text
grade        int
salesman_id  int
For example:

Result
grade       COUNT(*)
----------  ----------
300         2

```

**Output:**

```
SELECT grade, COUNT(*)
FROM customer
WHERE grade > (
  SELECT AVG(grade)
  FROM customer
  WHERE city = 'New York'
)
GROUP BY grade;
```
<img width="540" height="287" alt="image" src="https://github.com/user-attachments/assets/40f63a71-3760-4b42-a8a4-d5cb480f8fc2" />

**Question 3**
---
```
Write a SQL query to Identify customers whose city is different from the city of the customer with the highest ID

SAMPLE TABLE: customer

name             type
---------------  ---------------
id               INTEGER
name             TEXT
city             TEXT
email            TEXT
phone            INTEGER
For example:

Result
id     name             city             email            phone
-----  ---------------  ---------------  ---------------  ----------
6      Aarti Desai      Pune             aarti@gmail.com  890123456
7      Vivek Sharma     Chandigarh       vivek@gmail.com  980154021
8      Nisha Patel      Noida            nisha@gmail.com  901234567
9      Rajesh Singh     Hyderabad        rajesh@gmail.co  917654301

```

**Output:**

```
SELECT *
FROM customer
WHERE city <> (
    SELECT city
    FROM customer
    WHERE id = (SELECT MAX(id) FROM customer)
);
```
<img width="1265" height="437" alt="image" src="https://github.com/user-attachments/assets/e7db7760-7d5c-46cd-b345-d911b3577744" />

**Question 4**
---
```
Write a SQL query to retrieve all columns from the CUSTOMERS table for customers whose salary is greater than $1500.

Sample table: CUSTOMERS

ID          NAME        AGE         ADDRESS     SALARY
----------  ----------  ----------  ----------  ----------

1          Ramesh     32              Ahmedabad     2000
2          Khilan        25              Delhi                 1500
3          Kaushik      23              Kota                  2000
4          Chaitali       25             Mumbai            6500
5          Hardik        27              Bhopal              8500
6          Komal         22              Hyderabad       4500

7           Muffy          24              Indore            10000

 
 

For example:

Result
ID          NAME        AGE         ADDRESS     SALARY
----------  ----------  ----------  ----------  ----------
1           Ramesh      32          Ahmedabad   2000
3           Kaushik     23          Kota        2000
4           Chaitali    25          Mumbai      6500
5           Hardik      27          Bhopal      8500
6           Komal       22          Hyderabad   4500
7           Muffy       24          Indore      10000
```

**Output:**

```
select * from customers where salary>1500;
```
<img width="1222" height="550" alt="image" src="https://github.com/user-attachments/assets/c92f05f4-7cc9-4b1e-9154-68e82b8b2e32" />

**Question 5**
---
```
Write a SQL query that retrieves the names of students and their corresponding grades, where the grade is equal to the maximum grade achieved in each subject.

Sample table: GRADES (attributes: student_id, student_name, subject, grade)



For example:

Result
student_name     grade
---------------  ---------------
Charlie          95
Emma             92
John             85
```

**Output:**

```
SELECT student_name, grade
FROM GRADES
WHERE (subject, grade) IN
(SELECT subject, MAX(grade)
 FROM GRADES
 GROUP BY subject);
 ```
<img width="727" height="392" alt="image" src="https://github.com/user-attachments/assets/77c312d8-52f9-443b-925d-1faffad46d6a" />

**Question 6**
---
```
From the following tables, write a SQL query to find those salespeople who earned the maximum commission. Return ord_no, purch_amt, ord_date, and salesman_id.

salesman table

name             type
---------------  ---------------
salesman_id      numeric(5)
name                 varchar(30)
city                    varchar(15)
commission       decimal(5,2)

orders table

name             type
---------------  --------
order_no         int
purch_amt        real
order_date       text
customer_id      int
salesman_id      int
 

For example:

Result
ord_no      purch_amt   ord_date    salesman_id
----------  ----------  ----------  -----------
70002       65.26       2012-10-05  5001
70005       2400.6      2012-07-27  5001
70008       5760.0      2012-09-10  5001
70013       3045.6      2012-04-25  5001
```

**Output:**

```
SELECT ord_no, purch_amt, ord_date, o.salesman_id
FROM orders o
JOIN salesman s
ON o.salesman_id = s.salesman_id
WHERE s.commission = (
    SELECT MAX(commission)
    FROM salesman
);
```
<img width="1016" height="412" alt="image" src="https://github.com/user-attachments/assets/9e3e2d81-26da-4348-bae2-04491c8b8c87" />

**Question 7**
---
```
Write a SQL query that retrieves the all the columns from the Table Grades, where the grade is equal to the minimum grade achieved in each subject.

Sample table: GRADES (attributes: student_id, student_name, subject, grade)



For example:

Result
student_id       student_name     subject          grade
---------------  ---------------  ---------------  ---------------
2                Bob              Math             85
6                Frank            Science          85
7                John             Social           85

```

**Output:**

```
SELECT *
FROM GRADES g1
WHERE grade = (
    SELECT MIN(grade)
    FROM GRADES g2
    WHERE g1.subject = g2.subject
);
```
<img width="1237" height="382" alt="image" src="https://github.com/user-attachments/assets/a8e4c884-f891-4975-9160-2b8243bb4a45" />

**Question 8**
---
```
Write a SQL query that retrieves the names of students and their corresponding grades, where the grade is equal to the minimum grade achieved in each subject.

Sample table: GRADES (attributes: student_id, student_name, subject, grade)



For example:

Result
student_name     grade
---------------  ---------------
Bob              85
Frank            85
John             85

```

**Output:**

```
SELECT student_name, grade
FROM GRADES g1
WHERE grade = (
    SELECT MIN(grade)
    FROM GRADES g2
    WHERE g1.subject = g2.subject
);
```
<img width="727" height="372" alt="image" src="https://github.com/user-attachments/assets/960c1846-9b93-4f20-8e04-751e47192524" />

**Question 9**
---
```
From the following tables write a SQL query to find the order values greater than the average order value of 10th October 2012. Return ord_no, purch_amt, ord_date, customer_id, salesman_id.

Note: date should be yyyy-mm-dd format

ORDERS TABLE

name            type
----------     ----------
ord_no          int
purch_amt    real
ord_date       text
customer_id  int
salesman_id  int

For example:

Result
ord_no      purch_amt   ord_date    customer_id  salesman_id
----------  ----------  ----------  -----------  -----------
70005       2400.6      2012-07-27  3007         5001
70008       5760.0      2012-09-10  3002         5001
70003       2480.4      2012-10-10  3009         5003
70013       3045.6      2012-04-25  3002         5001

```

**Output:**

```
SELECT *
FROM ORDERS
WHERE purch_amt > (
    SELECT AVG(purch_amt)
    FROM ORDERS
    WHERE ord_date = '2012-10-10'
);
```
<img width="1257" height="417" alt="image" src="https://github.com/user-attachments/assets/83e136f6-b338-456d-bfdd-cf385b37e796" />

**Question 10**
---
```
From the following tables write a SQL query to find all orders generated by London-based salespeople. Return ord_no, purch_amt, ord_date, customer_id, salesman_id.

salesman table

name             type
---------------  ---------------
salesman_id      numeric(5)
name                 varchar(30)
city                    varchar(15)
commission       decimal(5,2)

orders table

name             type
---------------  --------
order_no         int
purch_amt        real
order_date       text
customer_id      int
salesman_id      int
 

For example:

Result
ord_no      purch_amt   ord_date    customer_id  salesman_id
----------  ----------  ----------  -----------  -----------
70009       270.65      2012-09-10  3001         5005
```

**Output:**

```
SELECT o.*
FROM orders o
JOIN salesman s
ON o.salesman_id = s.salesman_id
WHERE s.city = 'London';
```
<img width="1236" height="357" alt="image" src="https://github.com/user-attachments/assets/9b2f3f00-9cc5-4a0b-a4c5-c5d60f9cd7a1" />


## RESULT
Thus, the SQL queries to implement subqueries and views have been executed successfully.
