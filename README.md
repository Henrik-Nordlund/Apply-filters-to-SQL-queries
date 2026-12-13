# Apply Filters to SQL Queries

## Project Overview

This project demonstrates the use of SQL to retrieve and filter data in a security-related scenario. Using MariaDB, I queried employee and login attempt records to investigate suspicious login activity and identify employees based on department and office location.

The exercises focus on filtering data with `WHERE`, combining conditions with `AND` and `OR`, excluding records with `NOT`, and searching for patterns with `LIKE` and the wildcard symbol `%`.

## Environment and Tools

- **Database:** MariaDB
- **Language:** SQL
- **Tables:** `employees`, `log_in_attempts`
- **Key SQL concepts:** `SELECT`, `WHERE`, `AND`, `OR`, `NOT`, `LIKE`

---

## 1. Retrieve After-Hours Failed Login Attempts

**Scenario:** Investigate failed login attempts that occurred after business hours.

```sql
SELECT *
FROM log_in_attempts
WHERE login_time > '18:00' AND success = 0;
```

**Explanation:**

The query retrieves records from the `log_in_attempts` table where the login time is later than 18:00 and the login attempt was unsuccessful.

The `AND` operator ensures that both conditions must be met. The `success` column uses `0` to represent a failed login attempt. The reason for the last zero (0) is that login success is stored as a Boolean value that is either TRUE (stored as 1) or FALSE (stored as 0).

**Result:** 19 records were returned.

<img src = "https://github.com/Henrik-Nordlund/Apply-filters-to-SQL-queries/blob/947cd6b2799336adbcbc48b28e0ab7e8ad44f7b6/Failed%20attempts%20to%20log%20in%20after%20hours.PNG"/>

---

## 2. Retrieve Login Attempts on Specific Dates

**Scenario:** There was a suspicious event on 2022-05-09. To investigate this, All login attempts on this day, and the day before was reviewed. Note that all login attempts are of interest in this case. 

```sql
SELECT *
FROM log_in_attempts
WHERE login_date = '2022-05-08'
   OR login_date = '2022-05-09';
```

**Explanation:**

The query retrieves login attempts made on either of the two specified dates.

The `OR` operator allows records matching either condition to be included in the result.

**Result:** The query returned login attempts from both dates.

<img src = "https://github.com/Henrik-Nordlund/Apply-filters-to-SQL-queries/blob/947cd6b2799336adbcbc48b28e0ab7e8ad44f7b6/Retrieve%20login%20attempts%20on%20specific%20dates.PNG"/>

---

## 3. Retrieve Login Attempts Outside Mexico

**Scenario:** There has been much suspicious activity with login attempts, but my organization has determined that those did originate from outside of Mexico. Investigate login attempts originating outside Mexico.

```sql
SELECT *
FROM log_in_attempts
WHERE country NOT LIKE 'MEX%';
```

**Explanation:**

The `LIKE` operator is used with the wildcard `%` to match country values beginning with `MEX`. This covers both `MEX` and `MEXICO`.

The `NOT LIKE` condition excludes those records, returning login attempts from all other countries.

**Result:** 144 records were returned.

<img src = "https://github.com/Henrik-Nordlund/Apply-filters-to-SQL-queries/blob/947cd6b2799336adbcbc48b28e0ab7e8ad44f7b6/Retrieve%20login%20attempts%20outside%20of%20Mexico.PNG"/>

The snapshot above covers a part of that list.

---

## 4. Retrieve Marketing Employees in East

**Scenario:** Identify employees in the Marketing department whose offices are located in the East building, in preparation for security updates. All The unpacthed machines are located in the same physical location.

```sql
SELECT *
FROM employees
WHERE department = 'Marketing'
  AND office LIKE 'East%';
```

**Explanation:**

The query filters the `employees` table using two conditions.

The first condition selects employees in the Marketing department. The second uses `LIKE 'East%'` to match office locations beginning with `East`, such as `East-170` and `East-320`.

The `AND` operator ensures that both conditions must be satisfied.

**Result:** 7 records were returned.

<img src = "https://github.com/Henrik-Nordlund/Apply-filters-to-SQL-queries/blob/947cd6b2799336adbcbc48b28e0ab7e8ad44f7b6/Retrieve%20employees%20in%20Marketing.PNG"/>

---

## 5. Retrieve Employees in Finance or Sales

**Scenario:** Identify employees in the Finance or Sales departments whose machines require a security update.

```sql
SELECT *
FROM employees
WHERE department = 'Finance'
   OR department = 'Sales';
```

**Explanation:**

The query retrieves employees belonging to either the Finance or Sales department.

The `OR` operator allows records matching either department condition to be included.

**Result:** 71 records were returned.

<img src = "https://github.com/Henrik-Nordlund/Apply-filters-to-SQL-queries/blob/947cd6b2799336adbcbc48b28e0ab7e8ad44f7b6/Retrieve%20employees%20in%20Finance%20or%20Sales.PNG"/>   
The snapshot above covers only a part of the list. 

---

## 6. Retrieve All Employees Not in IT

**Scenario:** Identify employees outside the Information Technology department who do require a security update. Every employee in Information Technology department had already received that update.

```sql
SELECT *
FROM employees
WHERE NOT department = 'Information Technology';
```

**Explanation:**

The query retrieves all employees whose department is not Information Technology.

The `NOT` operator negates the department condition, excluding employees belonging to that department.

**Result:** 161 records were returned.

<img src = "https://github.com/Henrik-Nordlund/Apply-filters-to-SQL-queries/blob/947cd6b2799336adbcbc48b28e0ab7e8ad44f7b6/Retrieve%20all%20employee%20not%20in%20IT.PNG"/>

This snapshot covers only a part of the list. 

---

## Summary

In this project, I used SQL filters to investigate login activity and retrieve employee records relevant to different security-related tasks.

By combining conditions with `AND` and `OR`, excluding records with `NOT`, and using `LIKE` to search for patterns, I was able to narrow down datasets and retrieve the information needed for each scenario.

These exercises demonstrate practical use of SQL for data retrieval and filtering in a cybersecurity context.
