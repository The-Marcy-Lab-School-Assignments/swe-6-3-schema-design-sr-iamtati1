# Short Response: Schema Design and Normalization

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1

The table below stores data for a library's checkout system. Identify every normalization rule it violates and describe how you would fix the schema. You do not need to write SQL — describe the tables you would create and why.

| checkout_id | patron_id | patron_name | patron_email     | book_id | book_title                | author_name       | genres                   |
| ----------- | --------- | ----------- | ---------------- | ------- | ------------------------- | ----------------- | ------------------------ |
| 1           | 10        | Maya Patel  | maya@email.com   | 201     | The Left Hand of Darkness | Ursula K. Le Guin | Science Fiction, Fantasy |
| 2           | 11        | Jordan Kim  | jordan@email.com | 202     | Beloved                   | Toni Morrison     | Fiction, Historical      |
| 3           | 10        | Maya Patel  | maya@email.com   | 202     | Beloved                   | Toni Morrison     | Fiction, Historical      |
| 4           | 12        | Sam Torres  | sam@email.com    | 201     | The Left Hand of Darkness | Ursula K. Le Guin | Science Fiction, Fantasy |

**Your answer:**

All of the data is displayed in one table. Whereas it's easier to break up data into smaller tables (most likely 4) and give them primary keys.  

Make the `book_genres` the association/bridge table. 

In the `genres` column `First Normal Form` is violated because there are multiple values instead of `atomic` values which violates normalization.

This also violates `Second Normal Form (2NF)`. To fix this, the data should be broken into smaller tables such as `patrons`, `books`, `checkouts`, and `genres`, each with their own primary key. 

A book_genres association/bridge table should be created to handle the many-to-many relationship between books and genres. This removes redundancy and ensures that each piece of data is stored only once while maintaining proper relationships between tables.

---

## Question 2

Explain the difference between one-to-many relationships and many-to-many relationships by providing a real world example of each. Then describe how each is represented in a relational database. Use the term "association/bridge" table in your response.

**Your answer:**

1. The difference between a `one-to-many` relationship and `many-to-many` relationship is:

 - A `one-to-many` is where each record in a table A can be associated with multiple records in table B. But each record in table B, but can only be associated with one record in table A.

**Example 1:**

 In a relational database, this is represented by placing a foreign key in the posts table (for example, user_id) that references the users table.



 2. Each record in Table A can be associated with multiple records in Table B, but each record in table B can also be associated with multiple records in Table A. For `many-to-many` relationships, a junction table is required. 

**Example 2:**
The relationship between students and classes is many-to-many. What makes this a many-to-many relationship is that a student can enroll in many classes, and a class can have many students.

 In a relational database, this is represented using an `association/bridge` table (for ex. `enrollments`). This table contains foreign keys (`student_id` and `class_id`) that reference both tables, allowing the two to be connected.

The `association/bridge` table acts as a link between the two tables, where each row represents a unique relationship between records. 

In order to access data across these tables, we use `JOIN`s based on the foreign keys that connect them.

---

## Question 3

What is referential integrity? How does PostgreSQL enforce it, and why does this enforcement determine the order in which you must create — and drop — tables?

**Your answer:**

`Referential integrity` means that in order to have a foreign key, there has to be a primary key. The foreign key will reference the primary key and depends on this primary key.

The integrity of a row that contains a foreign key depends on the integrity of the row that it references, the row that contains the matching primary key.

`PostgreSQL` enforces foreign key `constraints` or rules because you cannot reference a table that was not created or doesn't exist yet.

You must CREATE the parent table then child tables(dependent)
Then DROP the child then parent in the reverse order.

---

## Question 4

Why does an association table need a `UNIQUE (col1, col2)` constraint on its two foreign key columns? What specific problem does this prevent, and why wouldn't making each column individually `UNIQUE` solve it?

**Your answer:**

`UNIQUE (col1, col2)` has a purpose of helping us avoid duplicates. This protects our (COUNT, data integrity, and logic). It helps us prevent duplicate relationships between the same two records.

The reason we don't make each column individually `UNIQUE` is because it would change the relationships all to `one-to-one` instead of `one-to-many` saying that the data we input can only appear once which is not the case for all of our data.

---
