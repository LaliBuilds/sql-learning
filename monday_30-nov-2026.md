## monday_30-nov-2026

`SELECT`  retrieves data from a database

`;` determines the end of a SQL statement 

`*` selects all columns

`FROM` keyword followed by the table name

`DISTINCT` is used to return just the unique values in a column, so no duplicates.

`WHERE` used to filter for information based on a condition

`%`  wildcard character that can be used with LIKE

```
SELECT * 
FROM shows 
WHERE name LIKE 'T%';
//This statement filters the result to only include shows with names that begin with the letter 'T'
```
```
SELECT * 
FROM shows 
WHERE name LIKE '%the%';
//This statement shows any show that contains the word "the" in its name will be returned
```
The `%` can be used in different ways: `A%` matches values that begin with letter 'A'. `%z` matches values that end with 'z'. We can also use `%` both before and after a pattern:
```
SELECT * 
FROM shows 
WHERE name LIKE '%the%'; 
//Here, any show that contains the word "the" in its name will be returned.
```
`BETWEEN` operator is used in a `WHERE` clause to filter the result set within a certain range. The range must be separated by an **AND** keyword.
