# Library Borrowing Report

## Problem Statement

**Category:** Analytics  
**Difficulty:** Easy (10 Points)

You're working for a library and need to generate a report on the borrowing habits of patrons. The task is to display the name of each borrower along with a comma-separated list of the books they have borrowed in alphabetical order.

**Output Requirements:**
- Display borrower names with their borrowed books (comma-separated, alphabetically sorted)
- Sort results in ascending order by Borrower Name

---

## Database Schema

### Books Table
| COLUMN_NAME | DATA_TYPE   |
|-------------|-------------|
| BookID      | int         |
| BookName    | varchar(30) |
| Genre       | varchar(20) |

### Borrowers Table
| COLUMN_NAME  | DATA_TYPE   |
|--------------|-------------|
| BorrowerID   | int         |
| BorrowerName | varchar(10) |
| BookID       | int         |

---

## Solution

### SQL Query

```sql
SELECT 
    br.BorrowerName, 
    GROUP_CONCAT(b.BookName ORDER BY b.BookName, ',') AS BorrowedBooks
FROM Books b
JOIN Borrowers br ON b.BookID = br.BookID
GROUP BY br.BorrowerName
ORDER BY br.BorrowerName ASC;
```

### Query Explanation

| Component | Purpose |
|-----------|---------|
| `SELECT br.BorrowerName` | Retrieves the borrower's name |
| `GROUP_CONCAT(b.BookName ORDER BY b.BookName, ',')` | Concatenates all book names for each borrower, separated by commas, in alphabetical order |
| `FROM Books b JOIN Borrowers br ON b.BookID = br.BookID` | Joins Books and Borrowers tables on BookID to match books with borrowers |
| `GROUP BY br.BorrowerName` | Groups results by borrower to aggregate their books |
| `ORDER BY br.BorrowerName ASC` | Sorts the final output by borrower name in ascending order |

---

## Sample Output

| BorrowerName | BorrowedBooks |
|--------------|---------------------------------------------------------------|
| Alice        | Pride and Prejudice, The Great Gatsby                        |
| Bob          | Romeo and Juliet, To Kill a Mockingbird                      |
| Charlie      | 1984, The Notebook                                           |
| David        | The Catcher in the Rye, The Hunger Games                     |
| Eve          | Pride and Prejudice                                          |
| Frank        | Foundation, Romeo and Juliet                                 |
| Grace        | The Notebook                                                 |
| Harry        | To Kill a Mockingbird                                        |
| Ivy          | 1984                                                         |

---

## Key Concepts Used

### 1. **GROUP_CONCAT()**
- MySQL function that concatenates values from multiple rows into a single string
- `ORDER BY` clause within GROUP_CONCAT ensures alphabetical ordering
- Separator (`,`) specifies the delimiter between items

### 2. **INNER JOIN**
- Combines rows from Books and Borrowers tables
- Only includes borrowers who have borrowed books

### 3. **GROUP BY**
- Aggregates all books for each borrower
- Essential when using aggregate functions like GROUP_CONCAT

### 4. **ORDER BY ASC**
- Sorts final results by borrower name in ascending order

---

## Alternative Solutions

### Using GROUP_CONCAT with DISTINCT (if borrower borrowed same book multiple times)
```sql
SELECT 
    br.BorrowerName, 
    GROUP_CONCAT(DISTINCT b.BookName ORDER BY b.BookName, ',') AS BorrowedBooks
FROM Books b
JOIN Borrowers br ON b.BookID = br.BookID
GROUP BY br.BorrowerName
ORDER BY br.BorrowerName ASC;
```

### Using STRING_AGG (PostgreSQL/SQL Server)
```sql
SELECT 
    br.BorrowerName, 
    STRING_AGG(b.BookName, ', ' ORDER BY b.BookName) AS BorrowedBooks
FROM Books b
INNER JOIN Borrowers br ON b.BookID = br.BookID
GROUP BY br.BorrowerName
ORDER BY br.BorrowerName ASC;
```

---

## Common Issues & Tips

⚠️ **Note:** GROUP_CONCAT is MySQL-specific. Other databases use different functions:
- **PostgreSQL:** `STRING_AGG()`
- **SQL Server:** `STRING_AGG()` or `FOR XML PATH()`
- **SQLite:** `GROUP_CONCAT()`

💡 **Tip:** Always verify that the separator in GROUP_CONCAT matches your desired output format.
