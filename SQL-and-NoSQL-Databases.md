# What is a Database?

A database is an organized collection of data [[1]](https://en.wikipedia.org/wiki/Database). Databases are especially important when there are large amounts of data being collected, stored, and analyzed.

### Database Examples in Real-Life:

* University of Waterloo stores all student information (student ID, first name, last name, grades, etc.) in the form of a database
* 
* 

### Relational Databases vs. Non-Relational Databases

Information stored within databases may or may not have strong relationships between each other. As programmers, it is in our best interest to understand whether or not there are strong relationships between our data, because this determines what type of database is best suited for our task.

When the data has **many relationships**, we ideally **relational (SQL)** databases.

When the data has **few or no relationships**, we ideally use **non-relational (NoSQL)** databases.

## What is a Relational (SQL) Database?

SQL stands for **S**tructured **Q**uery **L**anguage. An SQL database is a **relational** database meaning that data is stored in tables, records, in which relationships between tables are well defined. This means allows us to tables can retrieve data from other tables. 

Think of a table as a collection of people, each person being an entry or "record" in the table. There may be one table named "Engineering Students" and another table named "UWaterloo Clubs". These are collections of people and clubs, respectively. A student part of "Engineering Students" can also relate to multiple clubs under the "UWaterloo Clubs" table. This is called a **one to many relation**. In general, there are multiple different dependencies:

1. **One to One**: one record relates to another record in another table
2. **One to Many**: one record relates to many records in another table
3. **Many to Many**: many table records relate to many other table records in another table

## SQL & Relational Database Terminology 
| Word | Plain English |
| --- | --- |
table | a set of data elements, containing columns of data fields and rows of entries
record (or row) | an entry to the table; an instance of what the table is collecting, with necessary fields
column | vertical grouping on table; indicates the fields in a given table 
field | a single data structure for a single piece of data

### MySQL Examples:

![MS Access DB Diagram]()

![MySQL DB Screenshot]()

## What is a Non-Relational (NoSQL) Database?

A NoSQL database is a **non-relational** database meaning that

### NoSQL Examples:

## Database Terminology & Concepts [[1]](https://github.com/UWCoffeeNCode/resources/wiki/SQL-and-NoSQL-Databases/_edit#references)
| SQL/Relational Database Term | NoSQL/MongoDB Term |
| --- | --- |
database | database
table | collection
row | document/BSON document
column | field

# Querying from a Database

In order to retrieve information from a database (SQL or NoSQL), we as programmers need to write a **query**. A query is code that pulls desired information from a database. Although a query is often one-line of code, it is good practice to stylize a given query into multiples lines for ease of readability. To learn more about querying, please see the list below: 

# Additional Database Resources

- [Quackit](https://www.quackit.com/microsoft_access/tutorial/), MS Access Tutorial 
- [w3schools](https://www.w3schools.com/sql/default.asp), SQL Tutorial
- [tutorialspoint](https://www.tutorialspoint.com/mongodb/index.htm), MongoDB Tutorial

#### References
- [1] Wikipedia (https://en.wikipedia.org/wiki/Database)
- [1] Wikipedia (https://en.wikipedia.org/wiki/Relational_database)