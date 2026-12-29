# Day 3 - SQL Practice

**Practice Type:** Guided SQL Practice  
**Difficulty:** Beginner to Intermediate  
**Table Used:** STATION  
**Total Problems Completed:** 11

---

## Problem 1: Cities Starting with Vowels

### Problem Statement
Retrieve unique city names that start with a vowel (A, E, I, O, U).

### SQL Query

```sql
SELECT DISTINCT CITY
FROM STATION
WHERE UPPER(SUBSTR(CITY, 1, 1))
IN ('A', 'E', 'I', 'O', 'U');
```

### Concepts Practised
- DISTINCT
- SUBSTR()
- UPPER()
- IN

---

## Problem 2: Cities with Even IDs

### Problem Statement
Retrieve unique city names where the ID is an even number.

### SQL Query

```sql
SELECT DISTINCT CITY
FROM STATION
WHERE MOD(ID, 2) = 0;
```

### Concepts Practised
- DISTINCT
- MOD()
- WHERE

### Learning Note
MOD(ID, 2) returns the remainder after dividing ID by 2. An even number produces a remainder of 0.

---

## Problem 3: Shortest City Name

### Problem Statement
Retrieve the city with the shortest name. If multiple cities have the same length, return the alphabetically first city.

Display CITY and its length. Return only one row.

### SQL Query

```sql
SELECT CITY, LENGTH(CITY)
FROM STATION
ORDER BY LENGTH(CITY) ASC, CITY ASC
FETCH FIRST 1 ROW ONLY;
```

### Concepts Practised
- LENGTH()
- ORDER BY
- ASC
- FETCH FIRST

### Learning Note
When sorting by multiple columns, SQL first sorts by the city length and then alphabetically when lengths are equal.

---

## Problem 4: Cities Ending with Vowels

### Problem Statement
Retrieve unique city names that end with a vowel (A, E, I, O, U).

### SQL Query

```sql
SELECT DISTINCT CITY
FROM STATION
WHERE UPPER(SUBSTR(CITY, LENGTH(CITY), 1))
IN ('A', 'E', 'I', 'O', 'U');
```

### Concepts Practised
- DISTINCT
- LENGTH()
- SUBSTR()
- UPPER()
- IN

### Learning Note
SUBSTR(CITY, LENGTH(CITY), 1) extracts the last character of the city name.

---

## Problem 5: Cities Starting and Ending with Vowels

### Problem Statement
Retrieve unique city names that start and end with a vowel.

### SQL Query

```sql
SELECT DISTINCT CITY
FROM STATION
WHERE UPPER(SUBSTR(CITY, 1, 1))
IN ('A', 'E', 'I', 'O', 'U')
AND UPPER(SUBSTR(CITY, LENGTH(CITY), 1))
IN ('A', 'E', 'I', 'O', 'U');
```

### Concepts Practised
- DISTINCT
- SUBSTR()
- LENGTH()
- UPPER()
- IN
- AND

### Learning Note
AND ensures that both conditions must be satisfied.

---

## Problem 6: City Name Length and Starting Letter

### Problem Statement
Retrieve unique city names that either:
- Have more than 5 characters, OR
- Start with the letter A.

Sort the results alphabetically.

### SQL Query

```sql
SELECT DISTINCT CITY
FROM STATION
WHERE CITY LIKE 'A%'
OR LENGTH(CITY) > 5
ORDER BY CITY ASC;
```

### Concepts Practised
- DISTINCT
- LIKE
- LENGTH()
- OR
- ORDER BY

### Learning Note
The LIKE operator uses wildcards to match text patterns.

- 'A%' - Starts with A.
- '%A' - Ends with A.
- '%A%' - Contains A.

---

## Problem 7: Multiple City Conditions

### Problem Statement
Retrieve unique city names that:
- Start with A or E.
- Have more than 5 characters.
- Do not end with A.

Sort alphabetically.

### SQL Query

```sql
SELECT DISTINCT CITY
FROM STATION
WHERE LENGTH(CITY) > 5
AND CITY NOT LIKE '%A'
AND (CITY LIKE 'A%' OR CITY LIKE 'E%')
ORDER BY CITY ASC;
```

### Concepts Practised
- DISTINCT
- LENGTH()
- LIKE
- NOT LIKE
- AND
- OR
- Parentheses
- ORDER BY

### Learning Note
Parentheses group alternative conditions together.

SQL evaluates AND before OR, so parentheses are important when combining logical conditions.

---

## Problem 8: City Name Challenge

### Problem Statement
Retrieve unique city names that:
- Have between 4 and 8 characters, inclusive.
- Start with a consonant.
- End with either A or E.

Sort alphabetically.

### SQL Query

```sql
SELECT DISTINCT CITY
FROM STATION
WHERE LENGTH(CITY) BETWEEN 4 AND 8
AND UPPER(SUBSTR(CITY, 1, 1))
NOT IN ('A', 'E', 'I', 'O', 'U')
AND (CITY LIKE '%A' OR CITY LIKE '%E')
ORDER BY CITY ASC;
```

### Concepts Practised
- DISTINCT
- BETWEEN
- LENGTH()
- SUBSTR()
- UPPER()
- NOT IN
- LIKE
- AND
- OR

### Learning Note
NOT IN is useful when excluding multiple exact values.

Since SUBSTR(CITY, 1, 1) returns one character, NOT IN can compare that character against a list of vowels.

---

## Problem 9: Vowel and Length Challenge

### Problem Statement
Retrieve unique city names that:
- Start with a vowel.
- Have between 5 and 10 characters, inclusive.
- End with either A or E.

Sort alphabetically.

### SQL Query

```sql
SELECT DISTINCT CITY
FROM STATION
WHERE UPPER(SUBSTR(CITY, 1, 1))
IN ('A', 'E', 'I', 'O', 'U')
AND LENGTH(CITY) BETWEEN 5 AND 10
AND (CITY LIKE '%A' OR CITY LIKE '%E')
ORDER BY CITY ASC;
```

### Concepts Practised
- DISTINCT
- SUBSTR()
- UPPER()
- IN
- BETWEEN
- LENGTH()
- LIKE
- AND
- OR

---

## Problem 10: Multiple Conditions with IN and NOT LIKE

### Problem Statement
Retrieve unique city names that:
- Start with A, E, or I.
- Have fewer than 8 characters.
- End with A or E.
- Do not start with A.

Sort alphabetically.

### SQL Query

```sql
SELECT DISTINCT CITY
FROM STATION
WHERE UPPER(SUBSTR(CITY, 1, 1))
IN ('A', 'E', 'I')
AND LENGTH(CITY) < 8
AND (CITY LIKE '%A' OR CITY LIKE '%E')
AND CITY NOT LIKE 'A%'
ORDER BY CITY ASC;
```

### Concepts Practised
- DISTINCT
- SUBSTR()
- UPPER()
- IN
- LENGTH()
- LIKE
- NOT LIKE
- AND
- OR

### Learning Note
Multiple conditions can be combined to narrow down results.

The first condition allows A, E, and I, while the NOT LIKE condition excludes cities starting with A. Therefore, the final results must start with E or I.

---

## Problem 11: Nested Conditions Challenge

### Problem Statement
Retrieve unique city names that:
- Start with A, E, or O.
- Have between 4 and 9 characters, inclusive.
- End with A or E.
- Have more than 5 characters OR end with E.

Sort alphabetically.

### SQL Query

```sql
SELECT DISTINCT CITY
FROM STATION
WHERE UPPER(SUBSTR(CITY, 1, 1))
IN ('A', 'E', 'O')
AND LENGTH(CITY) BETWEEN 4 AND 9
AND (CITY LIKE '%A' OR CITY LIKE '%E')
AND (LENGTH(CITY) > 5 OR CITY LIKE '%E')
ORDER BY CITY ASC;
```

### Concepts Practised
- DISTINCT
- SUBSTR()
- UPPER()
- IN
- LENGTH()
- BETWEEN
- LIKE
- AND
- OR
- Parentheses
- ORDER BY

### Learning Note
Nested logical conditions require careful grouping.

The final condition allows a city if its length is greater than 5 OR it ends with E. Since the previous condition already requires the city to end with A or E, cities ending in E satisfy this condition automatically.

---

# Important SQL Concepts Learned

| Concept | Purpose |
|---|---|
| SELECT | Retrieves columns |
| DISTINCT | Removes duplicate values |
| WHERE | Filters records |
| MOD() | Calculates remainder |
| LENGTH() | Returns string length |
| SUBSTR() | Extracts part of a string |
| UPPER() | Converts text to uppercase |
| IN | Checks against multiple exact values |
| NOT IN | Excludes multiple exact values |
| LIKE | Matches text patterns |
| NOT LIKE | Excludes matching text patterns |
| BETWEEN | Checks an inclusive range |
| AND | Requires all conditions to be true |
| OR | Requires at least one condition to be true |
| ORDER BY | Sorts query results |
| ASC | Sorts in ascending order |
| DESC | Sorts in descending order |

# Areas to Revise

1. AND vs OR.
2. Parentheses and operator precedence.
3. IN vs LIKE.
4. NOT IN vs NOT LIKE.
5. Combining multiple conditions.
6. String manipulation using SUBSTR() and LENGTH().

# Day 3 Summary

- Total guided practice problems: 11.
- Practised combining multiple SQL functions.
- Improved understanding of logical operators.
- Practised nested conditions and parentheses.
- Learned to identify and correct syntax errors.
- Completed practice documentation for GitHub.

## Next Session: Day 4

1. Revise Day 1, Day 2 and Day 3 concepts.
2. Practise without hints.
3. Identify weak areas.
4. Continue with new HackerRank SQL challenges.
