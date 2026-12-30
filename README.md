# Managing Tables and Constraints in Oracle SQL

## Objective
This project practices the core commands for creating and changing tables in Oracle SQL. I created a practice table, then altered it, renamed it, and dropped it. I also built a set of related vendor, product, and bridge tables with primary keys, foreign keys, unique constraints, and check constraints. Being able to change a table safely matters because a schema often has to evolve, and constraints keep the data correct while it does.

## Skills Learned
- Creating tables with NUMBER, CHAR, VARCHAR2, and DATE columns and default values
- Adding, resizing, and dropping columns with ALTER TABLE
- Marking a column as unused and checking that it no longer appears
- Renaming and permanently dropping tables with PURGE
- Naming and adding primary key, unique, and check constraints
- Building a bridge table for a many-to-many relationship with a composite primary key

## Tools Used
- Oracle FreeSQL (freesql.com), where all statements were run
- Claude (AI tool used for syntax help and error checking)

## Steps

### Part 1: Creating and Checking a Practice Table
I created a practice table with four columns of different data types, then checked that it was in my schema. The first screenshot shows the CREATE TABLE statement. The second screenshot shows the table in my schema's Navigator panel and a SELECT on the table, which returned no rows. The third screenshot shows the table's structure, including column names, data types, and nullable settings.

![Ref 1: CREATE TABLE statement for the practice table, with columns of CHAR, VARCHAR2, NUMBER, and DATE types, followed by the sysdate query.](images/ref1.png)
*Ref 1: CREATE TABLE statement for the practice table, with columns of CHAR, VARCHAR2, NUMBER, and DATE types, followed by the sysdate query.*

![Ref 2: The practice table in the schema Navigator panel, with a SELECT on the table that returned no rows.](images/ref2.png)
*Ref 2: The practice table in the schema Navigator panel, with a SELECT on the table that returned no rows.*

![Ref 3: Table details panel listing the column names, data types, nullable settings, and the SYSDATE default.](images/ref3.png)
*Ref 3: Table details panel listing the column names, data types, nullable settings, and the SYSDATE default.*

### Part 2: Altering the Table
I added a city column, then changed the size of the first name column from 12 to 20 characters. I also added a UNIQUE constraint on the last name column.

![Ref 4: ALTER TABLE statement that adds a city column with VARCHAR2(20), followed by the sysdate query.](images/ref4.png)
*Ref 4: ALTER TABLE statement that adds a city column with VARCHAR2(20), followed by the sysdate query.*

![Ref 5: ALTER TABLE statement that modifies the first name column to VARCHAR2(20), followed by the sysdate query.](images/ref5.png)
*Ref 5: ALTER TABLE statement that modifies the first name column to VARCHAR2(20), followed by the sysdate query.*

![Ref 6: ALTER TABLE statement that adds a named UNIQUE constraint on the last name column, followed by the sysdate query.](images/ref6.png)
*Ref 6: ALTER TABLE statement that adds a named UNIQUE constraint on the last name column, followed by the sysdate query.*

![Ref 7: ALTER TABLE statement that drops the city column, followed by the sysdate query.](images/ref7.png)
*Ref 7: ALTER TABLE statement that drops the city column, followed by the sysdate query.*

### Part 3: Marking a Column Unused and Renaming the Table
I marked the date column as unused, then checked the table details. The date column no longer appeared in the list. I then renamed the table and checked the renamed table's structure.

![Ref 8: ALTER TABLE statement that sets the date column as unused, followed by the sysdate query.](images/ref8.png)
*Ref 8: ALTER TABLE statement that sets the date column as unused, followed by the sysdate query.*

![Ref 9: Table details panel after marking the date column unused, with only the four remaining columns listed.](images/ref9.png)
*Ref 9: Table details panel after marking the date column unused, with only the four remaining columns listed.*

![Ref 10: ALTER TABLE statement that renames the practice table, followed by the sysdate query.](images/ref10.png)
*Ref 10: ALTER TABLE statement that renames the practice table, followed by the sysdate query.*

![Ref 11: Table details panel for the renamed table, showing the same four columns.](images/ref11.png)
*Ref 11: Table details panel for the renamed table, showing the same four columns.*

### Part 4: Dropping the Table
The final statement in this part uses DROP TABLE with PURGE, which removes the table permanently instead of moving it to the recycle bin.

![Ref 12: DROP TABLE statements that use PURGE, followed by the sysdate query.](images/ref12.png)
*Ref 12: DROP TABLE statements that use PURGE, followed by the sysdate query.*

### Part 5: Creating the Vendor, Product, and Bridge Tables
I created the vendor table with a primary key on the vendor number and a required vendor name. I created the product table with a primary key on the product code, then built a bridge table called vend_prod. The bridge table uses a composite primary key on vendor number and product code, with a foreign key to each parent table.

![Ref 13: CREATE TABLE statement for the vendor table, with a primary key and a NOT NULL vendor name, followed by the sysdate query.](images/ref13.png)
*Ref 13: CREATE TABLE statement for the vendor table, with a primary key and a NOT NULL vendor name, followed by the sysdate query.*

![Ref 14: CREATE TABLE statement for the product table, with a primary key on the product code, followed by the sysdate query.](images/ref14.png)
*Ref 14: CREATE TABLE statement for the product table, with a primary key on the product code, followed by the sysdate query.*

![Ref 15: CREATE TABLE statement for the vend_prod bridge table, with a composite primary key and foreign keys to vendor and product, followed by the sysdate query.](images/ref15.png)
*Ref 15: CREATE TABLE statement for the vend_prod bridge table, with a composite primary key and foreign keys to vendor and product, followed by the sysdate query.*

### Part 6: Adding Constraints with ALTER TABLE
I used ALTER TABLE to add a UNIQUE constraint on the product description, and a CHECK constraint that requires the product date to be after January 1, 2017.

![Ref 16: ALTER TABLE statement that adds a named UNIQUE constraint on the product description, followed by the sysdate query.](images/ref16.png)
*Ref 16: ALTER TABLE statement that adds a named UNIQUE constraint on the product description, followed by the sysdate query.*

![Ref 17: ALTER TABLE statement that adds a named CHECK constraint requiring the product date to be after 2017-01-01, followed by the sysdate query.](images/ref17.png)
*Ref 17: ALTER TABLE statement that adds a named CHECK constraint requiring the product date to be after 2017-01-01, followed by the sysdate query.*

### Part 7: Reflection on Using AI
I used Claude for syntax help and for finding errors. It was most useful for pointing to the part of a statement that caused a problem. It was less helpful when I asked it to fill in details I had not decided on myself.
