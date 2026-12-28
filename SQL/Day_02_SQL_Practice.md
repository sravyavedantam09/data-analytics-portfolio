# Day 2 - SQL Practice

Practised beginner SQL problems on HackerRank using IBM Db2.

## Problem 1: Weather Observation Station 4

**Task:** Find the difference between the total number of CITY entries and the number of distinct CITY entries.

**My solution:**

```sql
SELECT COUNT(CITY) - COUNT(DISTINCT(CITY))
FROM STATION;
```

**Concepts learned:** COUNT(), DISTINCT, subtraction.

---

## Problem 2: Weather Observation Station 5

**Task:** Find the shortest and longest city names along with their lengths. When lengths are equal, choose the alphabetically first city.

**My solution: Shortest city**

```sql
SELECT CITY, LENGTH(CITY)
FROM STATION
ORDER BY LENGTH(CITY) ASC, CITY ASC
FETCH FIRST 1 ROW ONLY;
```

**My solution: Longest city**

```sql
SELECT CITY, LENGTH(CITY)
FROM STATION
ORDER BY LENGTH(CITY) DESC, CITY ASC
FETCH FIRST 1 ROW ONLY;
```

**Concepts learned:** LENGTH(), ORDER BY, ASC, DESC, FETCH FIRST.

---

## Problem 3: Weather Observation Station 6

**Task:** Find distinct city names starting with vowels.

**My solution:**

```sql
SELECT DISTINCT(CITY)
FROM STATION
WHERE UPPER(SUBSTR(CITY, 1, 1))
IN ('A', 'E', 'I', 'O', 'U');
```

**Concepts learned:** DISTINCT, SUBSTR(), UPPER(), IN.

---

## Problem 4: Weather Observation Station 7

**Task:** Find distinct city names ending with vowels.

**My solution:**

```sql
SELECT DISTINCT(CITY)
FROM STATION
WHERE UPPER(SUBSTR(CITY, LENGTH(CITY), 1))
IN ('A', 'E', 'I', 'O', 'U');
```

**Concepts learned:** DISTINCT, LENGTH(), SUBSTR(), UPPER(), IN.

---

## Important SQL Concepts Learned

| Function / Keyword | Purpose |
|---|---|
| COUNT() | Counts non-NULL values |
| DISTINCT | Removes duplicate results |
| LENGTH() | Counts characters in a string |
| SUBSTR() | Extracts part of a string |
| UPPER() | Converts text to uppercase |
| ORDER BY | Sorts query results |
| ASC | Ascending order |
| DESC | Descending order |
| IN | Checks against multiple possible values |
| FETCH FIRST | Limits the number of returned rows |

## Mistakes and Lessons

1. Learned that MIN(CITY) returns the alphabetically smallest city, not the city with the shortest name.
2. Used LENGTH() instead of LEN() because the practice environment uses IBM Db2.
3. Learned to use SUBSTR(CITY, 1, 1) to extract the first character.
4. Learned to use SUBSTR(CITY, LENGTH(CITY), 1) to extract the last character.
5. Used UPPER() to handle uppercase and lowercase vowels.
6. Learned that alphabetical tie-breaking should use CITY ASC.

## Next Learning Goals

- Continue HackerRank SQL challenges.
- Practise aggregate functions.
- Strengthen string manipulation.
- Revise ORDER BY and filtering conditions.
