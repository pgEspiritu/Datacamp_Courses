
# 🔎 Parsing String and Character Data

In this chapter, we will explore PostgreSQL string functions that allow us to examine, extract, and manipulate text data.

We will also learn how to combine and nest functions to perform more advanced string operations.

These techniques are useful when cleaning datasets, extracting information from text fields, and preparing data for analysis.

## 📚 Topics Covered

1. **Determining string length:** Count the number of characters in a string.
2. **Finding character positions:** Locate a specific character or substring within a string.
3. **Parsing string data:** Extract characters from the beginning or end of a string.
4. **Extracting substrings:** Retrieve a specific portion of a string using starting positions and lengths.
5. **Combining string functions:** Nest functions to perform more complex text extraction.

---

## 1. 📏 Determining the Length of a String (`CHAR_LENGTH()`)

The `CHAR_LENGTH()` function determines the number of characters in a string.

It accepts a string as its input and returns an integer representing the number of characters.

**Syntax:**

```sql
CHAR_LENGTH(string)
```

**Example:**

```sql
SELECT
    title,
    CHAR_LENGTH(title) AS title_length
FROM film;
```

**Explanation:**

- `title` retrieves the film title.
- `CHAR_LENGTH(title)` counts the number of characters in the title.
- `AS title_length` assigns a name to the resulting column.

**Sample Output:**

| title | title_length |
|---|---:|
| Academy Dinosaur | 16 |
| Ace Goldfinger | 14 |
| Adaptation Holes | 16 |

**Key takeaway:** `CHAR_LENGTH()` counts all characters, including spaces and punctuation.

---

## 2. 📏 Determining the Length of a String (`LENGTH()`)

The `LENGTH()` function is analogous to `CHAR_LENGTH()` and can be used to determine the length of a string.

For PostgreSQL character strings (`text`, `varchar`, and `char`), `LENGTH()` returns the number of characters.

**Syntax:**

```sql
LENGTH(string)
```

**Example:**

```sql
SELECT
    title,
    LENGTH(title) AS title_length
FROM film;
```

This produces the same character counts as the previous `CHAR_LENGTH()` example.

### 🆚 CHAR_LENGTH() vs. LENGTH()

| Function | Purpose | Result for `'Hello'` |
|---|---|---:|
| `CHAR_LENGTH()` | Counts characters | 5 |
| `LENGTH()` | Counts characters in PostgreSQL character strings | 5 |

**Key takeaway:** For ordinary PostgreSQL text data, both functions can be used interchangeably. However, `LENGTH()` can behave differently with other data types, such as binary data (`bytea`), where it measures bytes.

---

## 3. 📍 Finding the Position of a Character in a String (`POSITION()`)

The `POSITION()` function determines the location of a character or substring within a string.

It returns an integer representing the starting position of the search string, counting from left to right.

**Syntax:**

```sql
POSITION(search_string IN source_string)
```

**Example:**

```sql
SELECT
    email,
    POSITION('@' IN email) AS at_position
FROM customer;
```

**Explanation:**

- `'@'` is the character we want to locate.
- `IN email` specifies the source column.
- `POSITION()` returns the position where the `@` character first appears.

**Sample Output:**

| email | at_position |
|---|---:|
| bpiccolo@datacamp.com | 9 |
| msmith@datacamp.com | 7 |
| jdoe@example.com | 5 |

**Key takeaway:** `POSITION()` returns the starting position of the first occurrence of the search string. If the search string is not found, it returns `0`.

---

## 4. 📍 Finding the Position of a Character in a String (`STRPOS()`)

The `STRPOS()` function performs the same basic operation as `POSITION()` but uses a different syntax.

**Syntax:**

```sql
STRPOS(source_string, search_string)
```

**Example:**

```sql
SELECT
    email,
    STRPOS(email, '@') AS at_position
FROM customer;
```

**Explanation:**

- `email` is the source string.
- `'@'` is the character being searched for.
- `STRPOS()` returns the position of the first occurrence.

### 🆚 POSITION() vs. STRPOS()

| Function | Syntax |
|---|---|
| `POSITION()` | `POSITION('@' IN email)` |
| `STRPOS()` | `STRPOS(email, '@')` |

Both return the same result when given the same source string and search character.

---

## 5. ✂️ Parsing String Data (`LEFT()`)

The `LEFT()` function extracts a specified number of characters from the beginning (left side) of a string.

**Syntax:**

```sql
LEFT(string, number_of_characters)
```

**Example:**

```sql
SELECT
    LEFT(description, 50) AS short_description
FROM film;
```

**Explanation:**

- `description` is the source column.
- `50` specifies the number of characters to extract.
- `LEFT()` returns the first 50 characters.
- `AS short_description` assigns a name to the resulting column.

**Example:**

| Original string | LEFT(string, 5) |
|---|---|
| Academy Dinosaur | Acade |
| Ace Goldfinger | Ace G |

**Key takeaway:** `LEFT()` is useful when you only need the first few characters of a text field.

---

## 6. ✂️ Parsing String Data (`RIGHT()`)

The `RIGHT()` function is similar to `LEFT()`, but it extracts characters from the end (right side) of a string.

**Syntax:**

```sql
RIGHT(string, number_of_characters)
```

**Example:**

```sql
SELECT
    RIGHT(description, 50) AS short_description
FROM film;
```

**Explanation:**

- `description` is the source column.
- `50` specifies the number of characters to extract.
- `RIGHT()` returns the last 50 characters of the string.

**Example:**

| Original string | RIGHT(string, 5) |
|---|---|
| Academy Dinosaur | sa ur |
| Ace Goldfinger | inger |

**Key takeaway:** `RIGHT()` is useful when extracting information from the end of a string, such as file extensions or the final characters of an identifier.

---

## 7. 🔍 Extracting Substrings (`SUBSTRING()`)

The `SUBSTRING()` function extracts a specific portion of a string.

It allows you to specify:
1. The original string or source column.
2. The starting position.
3. The number of characters to extract.

**Syntax:**

```sql
SUBSTRING(string, start_position, length)
```

**Example:**

```sql
SELECT
    SUBSTRING(description, 10, 50) AS short_description
FROM film;
```

**Explanation:**

- `description` is the source string.
- `10` specifies the starting position.
- `50` specifies how many characters to extract.
- `AS short_description` assigns the resulting column name.

**Example:**

```sql
SELECT SUBSTRING('PostgreSQL Functions', 1, 10);
```

**Result:**

```text
PostgreSQL
```

### Alternative Syntax Using FROM and FOR

PostgreSQL also supports another syntax:

```sql
SUBSTRING(string FROM start_position FOR length)
```

**Example:**

```sql
SELECT
    SUBSTRING(description FROM 10 FOR 50) AS short_description
FROM film;
```

This produces the same intended extraction as the comma-separated syntax.

**Key takeaway:** `SUBSTRING()` is useful when you need to extract characters from a specific position within a string.

---

## 8. 📧 Extracting Substrings from Email Addresses

You can combine `SUBSTRING()` with other string functions to extract specific information from an email address.

For example, suppose we want to extract the characters to the left of the `@` symbol.

Consider this email address:

```text
bpiccolo@datacamp.com
```

We want to extract:

```text
bpiccolo
```

### Extracting the Text Before `@`

**Example:**

```sql
SELECT
    email,
    SUBSTRING(email FROM 1 FOR POSITION('@' IN email) - 1) AS username
FROM customer;
```

**Explanation:**

- `email` is the original email address.
- `POSITION('@' IN email)` finds the position of the `@` symbol.
- `- 1` excludes the `@` symbol from the extracted result.
- `SUBSTRING()` extracts the characters starting at position `1`.

**Example:**

| email | username |
|---|---|
| bpiccolo@datacamp.com | bpiccolo |
| msmith@datacamp.com | msmith |

### Understanding the Calculation

For the email address:

```text
bpiccolo@datacamp.com
```

The `@` symbol is at position `9`.

Therefore:

```sql
SUBSTRING(email FROM 1 FOR 9 - 1)
```

Becomes:

```sql
SUBSTRING(email FROM 1 FOR 8)
```

The result is:

```text
bpiccolo
```

---

## 9. 🌐 Extracting the Domain from an Email Address

We can also extract the characters to the right of the `@` symbol.

For example:

```text
bpiccolo@datacamp.com
```

We want to extract:

```text
datacamp.com
```

**Example:**

```sql
SELECT
    email,
    SUBSTRING(
        email
        FROM POSITION('@' IN email) + 1
        FOR CHAR_LENGTH(email)
    ) AS domain
FROM customer;
```

**Explanation:**

- `POSITION('@' IN email)` finds the position of the `@` symbol.
- `+ 1` moves the starting position one character to the right, excluding the `@` symbol.
- `CHAR_LENGTH(email)` determines the total number of characters in the email address.
- `SUBSTRING()` extracts the text beginning immediately after the `@` symbol.

**Example:**

| email | domain |
|---|---|
| bpiccolo@datacamp.com | datacamp.com |
| msmith@datacamp.com | datacamp.com |

**Important:** The `FOR` parameter specifies the maximum number of characters to extract, not an ending position. Using the total email length is sufficient here because it is longer than the remaining substring.

---

## 10. 🔎 Extracting Substrings with `SUBSTR()`

The `SUBSTR()` function is another way to extract a portion of a string.

It is analogous to `SUBSTRING()` and uses comma-separated parameters.

**Syntax:**

```sql
SUBSTR(string, start_position, length)
```

**Example:**

```sql
SELECT
    SUBSTR(description, 10, 50) AS short_description
FROM film;
```

This produces the same result as:

```sql
SUBSTRING(description, 10, 50)
```

**Key distinction:**

- `SUBSTRING()` supports both comma-separated syntax and the alternative `FROM ... FOR ...` syntax.
- `SUBSTR()` uses comma-separated parameters.

---

## 💡 Chapter Summary

| Function | Purpose | Example |
|---|---|---|
| `CHAR_LENGTH()` | Counts characters in a string | `CHAR_LENGTH(title)` |
| `LENGTH()` | Counts characters in PostgreSQL text strings | `LENGTH(title)` |
| `POSITION()` | Finds the position of a substring | `POSITION('@' IN email)` |
| `STRPOS()` | Finds the position of a substring | `STRPOS(email, '@')` |
| `LEFT()` | Extracts characters from the beginning | `LEFT(title, 5)` |
| `RIGHT()` | Extracts characters from the end | `RIGHT(title, 5)` |
| `SUBSTRING()` | Extracts a portion of a string | `SUBSTRING(title, 1, 5)` |
| `SUBSTR()` | Extracts a portion of a string | `SUBSTR(title, 1, 5)` |

### 🎯 Practical Applications in Data Science

These functions are useful when preparing and cleaning text-based datasets.

- **Data validation:** Check whether text fields have the expected length.
- **Email processing:** Extract usernames and domains from email addresses.
- **Text extraction:** Retrieve specific portions of descriptions, titles, and identifiers.
- **Data standardization:** Identify and manipulate specific character patterns.
- **Feature engineering:** Create new columns from existing text fields for analysis and machine learning.

**Remember:** String parsing allows you to transform existing text fields into smaller, more meaningful pieces of information without changing the original database records.
