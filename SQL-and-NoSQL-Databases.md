# What is a Database?

A database is a 

## What is SQL?

SQL stands for **S**tructured **Q**uery **L**anguage. An SQL database is a **relational** database meaning that data is stored in tables, records, in which relationships between tables are well defined. This means that tables can retrieve data from other tables. 

Think of a table as a collection of people, each person being an entry or "record" in the table. There may be one table named "Engineering Students" and another table named "UWaterloo Clubs". These are collections of people and clubs, respectively. A student part of "Engineering Students" can also relate to multiple clubs under the "UWaterloo Clubs" table. This is called a **one to many relation**. In general, there are multiple different dependencies:
1. One to One: one record relates to another record in another table
2. One to Many: one record relates to many records in another table
3. Many to One: many records relate to another table record
4. Many to Many: many table records relate to many other table records in another table

## SQL & Relational Database Terminology 
| Word | Plain English|
| table | a set of data elements, containing columns of data fields and rows of entries |
| record | an entry to the table; something that is an instance of what the table is collecting and contains necessary fields |

### SQL Examples:

![MS Access DB Diagram]()

![MySQL DB Screenshot]()

insert queries here?

## What is NoSQL?

A NoSQL database is a **non-relational** database meaning that

### NoSQL Examples:

## Database Terminology & Concepts [[1]](https://github.com/UWCoffeeNCode/resources/wiki/SQL-and-NoSQL-Databases/_edit#references)
| SQL/Relational Database Term | NoSQL/MongoDB Term |
| --- | --- |
database | database
table | collection
row | document/BSON document
column | field

#### References
- [1] Wikipedia (https://en.wikipedia.org/wiki/Relational_database)