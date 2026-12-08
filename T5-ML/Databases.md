# Project: Databases
----

## Resources

**Read or watch**:

* [Relational database](https://en.wikipedia.org/wiki/Relational_database)
* [NoSQL](https://en.wikipedia.org/wiki/NoSQL)
* [SELECT Statement (MySQL)](https://dev.mysql.com/doc/refman/8.0/en/select.html)
* [JOIN Clause (MySQL)](https://dev.mysql.com/doc/refman/8.0/en/join.html)
* [MySQL Handling of GROUP BY](https://dev.mysql.com/doc/refman/8.0/en/group-by-handling.html)
* [How MySQL Uses Indexes](https://dev.mysql.com/doc/refman/8.0/en/mysql-indexes.html)
* [Using Stored Routines (MySQL)](https://dev.mysql.com/doc/refman/8.0/en/stored-routines.html)
* [Using Triggers (MySQL)](https://dev.mysql.com/doc/refman/8.0/en/triggers.html)
* [Using Views (MySQL)](https://dev.mysql.com/doc/refman/8.0/en/views.html)
* [MongoDB CRUD Operations](https://www.mongodb.com/docs/manual/crud/)
* [Aggregation Operations (MongoDB)](https://www.mongodb.com/docs/manual/aggregation/)
* [Get Started with PyMongo](https://www.mongodb.com/docs/languages/python/pymongo-driver/current/get-started/)

**As references**:

* [MySQL 8.0 Reference Manual](https://dev.mysql.com/doc/refman/8.0/en/)
* [CREATE TABLE Statement](https://dev.mysql.com/doc/refman/8.0/en/create-table.html)
* [CREATE INDEX Statement](https://dev.mysql.com/doc/refman/8.0/en/create-index.html)
* [CREATE PROCEDURE and CREATE FUNCTION Statements](https://dev.mysql.com/doc/refman/8.0/en/create-procedure.html)
* [Trigger Syntax and Examples](https://dev.mysql.com/doc/refman/8.0/en/trigger-syntax.html)
* [CREATE VIEW Statement](https://dev.mysql.com/doc/refman/8.0/en/create-view.html)
* [Aggregate Function Descriptions](https://dev.mysql.com/doc/refman/8.0/en/aggregate-functions.html)
* [MongoDB Shell (mongosh)](https://www.mongodb.com/docs/mongodb-shell/)
* [Documents (MongoDB)](https://www.mongodb.com/docs/manual/core/document/)
* [db.collection.updateMany()](https://www.mongodb.com/docs/manual/reference/method/db.collection.updateMany/)
* [$regex](https://www.mongodb.com/docs/manual/reference/operator/query/regex/)
* [PyMongo documentation](https://pymongo.readthedocs.io/en/stable/)
* [pymongo collection API](https://pymongo.readthedocs.io/en/stable/api/pymongo/collection.html)
## Learning Objectives

At the end of this project, you are expected to be able to [explain to anyone](https://fs.blog/feynman-learning-technique/), **without the help of Google**:

### General

* What's a relational database
* What's a non-relational database
* What is the difference between SQL and NoSQL
* How to create tables with constraints
* How to optimize queries by adding indexes
* What are stored procedures and functions, and how to implement them in MySQL
* What are views, and how to implement them in MySQL
* What are triggers, and how to implement them in MySQL
* What is document storage
* How to query information from a NoSQL database
* How to insert/update/delete information from a NoSQL database
* How to use MongoDB
## Requirements

### MySQL Scripts

* All your files should end with a new line
* All your SQL queries should have a comment just before (i.e. syntax above)
* All your files should start by a comment describing the task
* All SQL keywords should be in uppercase (`SELECT`, `WHERE`...)

### MongoDB Scripts

* All your files should end with a new line
* The first line of all your files should be a comment: `// my comment`

### Python Scripts

* The first line of all your files should be exactly `#!/usr/bin/env python3`
* Your code should use the `pycodestyle` style
* All your modules and functions should have documentation
* Your code should not be executed when imported (by using `if __name__ == "__main__":`)

## Quiz questions

#### Question #0

Which SQL clause filters groups after an aggregate such as `COUNT()` or `SUM()` has been computed?

 * `WHERE`

 * `HAVING`

 * `ORDER BY`

 * `LIMIT`

#### Question #1

In `SELECT ... FROM tv_shows LEFT JOIN tv_show_genres ON ...`, what appears in the `tv_show_genres` columns for a show that has no genre linked?

 * The show is left out of the result

 * `0`

 * `NULL`

 * An empty string

#### Question #2

Inside a MySQL `BEFORE UPDATE` trigger, how do you refer to a column's value as it was before the update?

 * `NEW.column_name`

 * `OLD.column_name`

 * `PREVIOUS.column_name`

 * `@column_name`

#### Question #3

Why do the stored procedure and trigger scripts change the client's `DELIMITER` before `CREATE PROCEDURE`?

 * MySQL requires `$$` at the end of every statement

 * The routine body holds statements that end in `;`, so the client needs another marker for the end of the whole definition

 * It makes the procedure run faster

 * It switches the session to a different character set

#### Question #4

What is a view in MySQL?

 * A copy of a table stored on disk

 * A stored query that acts as a virtual table

 * An index on several columns

 * A backup of the database

#### Question #5

What does `CREATE INDEX idx_name_first ON names (name(1));` index?

 * The first row of the `names` table

 * Only the first character of each `name` value

 * The `name` column, sorted in descending order

 * The first column of the `names` table

#### Question #6

Which `mongosh` method updates every document in a collection that matches a filter?

 * `db.collection.updateOne()`

 * `db.collection.replaceOne()`

 * `db.collection.updateMany()`

 * `db.collection.insertMany()`

#### Question #7

In what format does MongoDB store documents?

 * CSV

 * BSON, a binary representation of JSON

 * XML

 * Fixed-width rows

## Tasks
---
### 0. Create a database

Write a script that creates the database `db_0` in your MySQL server. If the database `db_0` already exists, your script should not fail.

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/databases`
- File: `0-create_database_if_missing.sql`


---
### 1. First table

Write a script that creates a table called `first_table` in the current database in your MySQL server. `first_table` has `id INT` and `name VARCHAR(256)`. If the table already exists, your script should not fail.

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/databases`
- File: `1-first_table.sql`


---
### 2. List all in table

Write a script that lists all rows of the table `first_table` in your MySQL server, with all fields.

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/databases`
- File: `2-list_values.sql`


---
### 3. First add

Write a script that inserts a new row in the table `first_table`: `id = 89`, `name = Holberton School`.

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/databases`
- File: `3-insert_value.sql`


---
### 4. Select the best

Write a script that lists all records with a `score >= 10` in the table `second_table`. Results should display both the score and the name, ordered by score (top first).

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/databases`
- File: `4-best_score.sql`


---
### 5. Average

Write a script that computes the score average of all records in the table `second_table`. The result column name should be `average`.

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/databases`
- File: `5-average.sql`


---
### 6. Temperatures #0

Write a script that displays the average temperature (Fahrenheit) by city, from the `temperatures` table, ordered by temperature (descending).

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/databases`
- File: `6-avg_temperatures.sql`


---
### 7. Temperatures #1

Write a script that displays the max temperature of each state, from the `temperatures` table, ordered by state name.

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/databases`
- File: `7-max_state.sql`


---
### 8. Genre ID by show

Write a script that lists all shows that have at least one genre linked. Each record should display `tv_shows.title` - `tv_show_genres.genre_id`, sorted by `tv_shows.title` and `tv_show_genres.genre_id` in ascending order.

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/databases`
- File: `8-genre_id_by_show.sql`


---
### 9. No genre

Write a script that lists all shows without a genre linked. Each record should display `tv_shows.title` - `tv_show_genres.genre_id` (which is `NULL`), sorted by `tv_shows.title` and `tv_show_genres.genre_id` in ascending order.

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/databases`
- File: `9-no_genre.sql`


---
### 10. Number of shows by genre

Write a script that lists all genres and displays the number of shows linked to each. The first column is `genre` and the second is `number_of_shows`. Don't display a genre that doesn't have any shows linked. Results are sorted by the number of shows linked, in descending order.

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/databases`
- File: `10-count_shows_by_genre.sql`


---
### 11. Rotten tomatoes

Write a script that lists all shows by their rating. Each record should display `tv_shows.title` - `rating`, the sum of the show's ratings, sorted in descending order by the rating.

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/databases`
- File: `11-rating_shows.sql`


---
### 12. Best genre

Write a script that lists all genres by their rating. Each record should display `tv_genres.name` - `rating`, the sum of the ratings of the genre's shows, sorted in descending order by their rating.

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/databases`
- File: `12-rating_genres.sql`


---
### 13. We are all unique!

Write a SQL script that creates a table `users` with `id` (integer, never null, auto increment, primary key), `email` (string of 255 characters, never null, unique) and `name` (string of 255 characters). If the table already exists, your script should not fail.

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/databases`
- File: `13-uniq_users.sql`


---
### 14. In and not out

Write a SQL script that creates a table `users` like the one above, plus `country`, an enumeration of `US`, `CO` and `TN` that is never null and defaults to `US`. If the table already exists, your script should not fail.

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/databases`
- File: `14-country_users.sql`


---
### 15. Best band ever!

Write a SQL script that ranks the country origins of bands in `metal_bands`, ordered by the number of (non-unique) fans. Column names must be `origin` and `nb_fans`.

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/databases`
- File: `15-fans.sql`


---
### 16. Old school band

Write a SQL script that lists all bands with `Glam rock` in their style, ranked by their longevity. Column names must be `band_name` and `lifespan` (in years, until 2020, using the `formed` and `split` attributes).

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/databases`
- File: `16-glam_rock.sql`


---
### 17. Buy buy buy

Write a SQL script that creates a trigger that decreases the quantity of an item after adding a new order.

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/databases`
- File: `17-store.sql`


---
### 18. Email validation to sent

Write a SQL script that creates a trigger that resets the attribute `valid_email` only when the `email` has been changed.

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/databases`
- File: `18-valid_email.sql`


---
### 19. Add bonus

Write a SQL script that creates a stored procedure `AddBonus` that adds a new correction for a student. It takes `user_id`, `project_name` (a new project is created if no project with this name exists) and `score`.

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/databases`
- File: `19-bonus.sql`


---
### 20. Average score

Write a SQL script that creates a stored procedure `ComputeAverageScoreForUser` that computes and stores the average score for a student. It takes `user_id`, and stores the result in `users.average_score`.

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/databases`
- File: `20-average_score.sql`


---
### 21. Safe divide

Write a SQL script that creates a function `SafeDiv` that divides (and returns) the first by the second number, or returns 0 if the second number is equal to 0.

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/databases`
- File: `21-div.sql`


---
### 22. List all databases

Write a script that lists all databases in MongoDB.

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/databases`
- File: `22-list_databases`


---
### 23. Create a database

Write a script that creates or uses the database `my_db`.

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/databases`
- File: `23-use_or_create_database`


---
### 24. Insert document

Write a script that inserts a document in the collection `school`. The document must have one attribute `name` with value `Holberton school`.

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/databases`
- File: `24-insert`


---
### 25. All documents

Write a script that lists all documents in the collection `school`.

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/databases`
- File: `25-all`


---
### 26. All matches

Write a script that lists all documents with `name="Holberton school"` in the collection `school`.

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/databases`
- File: `26-match`


---
### 27. Count

Write a script that displays the number of documents in the collection `school`.

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/databases`
- File: `27-count`


---
### 28. Update

Write a script that adds a new attribute to a document in the collection `school`: the script should update only documents with `name="Holberton school"` (all of them), and the update should add the attribute `address` with the value `972 Mission street`.

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/databases`
- File: `28-update`


---
### 29. Delete by match

Write a script that deletes all documents with `name="Holberton school"` in the collection `school`.

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/databases`
- File: `29-delete`


---
### 30. List all documents in Python

Write a Python function that lists all documents in a collection. Prototype: `def list_all(mongo_collection):`. Return an empty list if no document is in the collection. `mongo_collection` will be the `pymongo` collection object.

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/databases`
- File: `30-all.py`


---
### 31. Insert a document in Python

Write a Python function that inserts a new document in a collection based on `kwargs`. Prototype: `def insert_school(mongo_collection, **kwargs):`. Returns the new `_id`.

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/databases`
- File: `31-insert_school.py`


---
### 32. Change school topics

Write a Python function that changes all topics of a school document based on the name. Prototype: `def update_topics(mongo_collection, name, topics):`. `name` (string) is the school name to update and `topics` (list of strings) is the list of topics approached in the school.

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/databases`
- File: `32-update_topics.py`


---
### 33. Where can I learn Python?

Write a Python function that returns the list of schools having a specific topic. Prototype: `def schools_by_topic(mongo_collection, topic):`.

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/databases`
- File: `33-schools_by_topic.py`


---
### 34. Log stats

Write a Python script that provides some stats about Nginx logs stored in MongoDB (database `logs`, collection `nginx`). Display the number of documents, then the number of documents with each method in this list: `["GET", "POST", "PUT", "PATCH", "DELETE"]`, then the number of documents with `method=GET` and `path=/status`.

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/databases`
- File: `34-log_stats.py`


---
### 100. Optimize simple search

Write a SQL script that creates an index `idx_name_first` on the table `names` and the first letter of `name`.

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/databases`
- File: `100-index_my_names.sql`


---
### 101. Optimize search and score

Write a SQL script that creates an index `idx_name_first_score` on the table `names` and the first letter of `name` and the `score`.

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/databases`
- File: `101-index_name_score.sql`


---
### 102. No table for a meeting

Write a SQL script that creates a view `need_meeting` that lists all students that have a score under 80 (strict) and no `last_meeting` or more than 1 month.

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/databases`
- File: `102-need_meeting.sql`


---
### 103. Average weighted score

Write a SQL script that creates a stored procedure `ComputeAverageWeightedScoreForUser` that computes and stores the average weighted score for a student. It takes `user_id`, and the weights come from `projects.weight`.

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/databases`
- File: `103-average_weighted_score.sql`


---
### 104. Regex filter

Write a script that lists all documents with `name` starting with `Holberton` in the collection `school`.

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/databases`
- File: `104-find`


---
### 105. Top students

Write a Python function that returns all students sorted by average score. Prototype: `def top_students(mongo_collection):`. The average score must be part of each item returned with the key `averageScore`.

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/databases`
- File: `105-students.py`


---
### 106. Log stats - new version

Improve `34-log_stats.py` by adding the top 10 of the most present IPs in the collection `nginx` of the database `logs`, sorted from most to least frequent.

**Repo:**

- GitHub repository: `atlas-machine_learning`
- Directory: `pipeline/databases`
- File: `106-log_stats.py`
