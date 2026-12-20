
# ✂️ Truncating and Padding String Data

In PostgreSQL, string manipulation functions allow you to clean, format, shorten, and standardize text values.

In this lesson, we will explore two important operations:

1. **Trimming strings** – Removing unwanted characters, especially whitespace, from the beginning or end of a string.
2. **Padding strings** – Adding characters to the beginning or end of a string to achieve a specified length.

These functions are useful when cleaning datasets, standardizing text fields, preparing reports, and formatting information for applications.

## 1. 🧹 Removing Whitespace from Strings

The `TRIM()` function removes specified characters from the beginning, end, or both sides of a string.

### Syntax

```sql
TRIM([LEADING | TRAILING | BOTH] [characters] FROM string)
```

Parameters:

| Parameter | Description |
|---|---|
| `LEADING` | Removes characters from the beginning of the string. |
| `TRAILING` | Removes characters from the end of the string. |
| `BOTH` | Removes characters from both ends. This is the default. |
| `characters` | Specifies the characters to remove. Defaults to a space. |
| `string` | The original text value to be trimmed. |

### Example 1: Remove whitespace from both sides

```sql
SELECT TRIM('   padded   ') AS cleaned_text;
```

Expected result:

| cleaned_text |
|---|
| padded |

When no trimming direction or characters are specified, `TRIM()` removes spaces from both ends of the string.

### Example 2: Remove characters from the beginning

```sql
SELECT TRIM(LEADING 'x' FROM 'xxxPostgreSQLxxx') AS cleaned_text;
```

Expected result:

| cleaned_text |
|---|
| PostgreSQLxxx |

### Example 3: Remove characters from the end

```sql
SELECT TRIM(TRAILING 'x' FROM 'xxxPostgreSQLxxx') AS cleaned_text;
```

Expected result:

| cleaned_text |
|---|
| xxxPostgreSQL |

### Example 4: Remove characters from both ends

```sql
SELECT TRIM(BOTH 'x' FROM 'xxxPostgreSQLxxx') AS cleaned_text;
```

Expected result:

| cleaned_text |
|---|
| PostgreSQL |

**Important:** `TRIM()` removes matching characters only from the specified ends. It does not remove matching characters from the middle of a string.

## 2. ⬅️ LTRIM() and RTRIM()

PostgreSQL also provides `LTRIM()` and `RTRIM()` for removing characters from only one side of a string.

### LTRIM()

`LTRIM()` removes specified characters from the left side (beginning) of a string.

Syntax:

```sql
LTRIM(string [, characters])
```

Example:

```sql
SELECT LTRIM('   padded   ') AS cleaned_text;
```

Expected result:

| cleaned_text |
|---|
| padded   |

Notice that the spaces at the beginning are removed, but the spaces at the end remain.

### RTRIM()

`RTRIM()` removes specified characters from the right side (end) of a string.

Syntax:

```sql
RTRIM(string [, characters])
```

Example:

```sql
SELECT RTRIM('   padded   ') AS cleaned_text;
```

Expected result:

| cleaned_text |
|---|
|    padded |

The spaces at the end are removed, while the spaces at the beginning remain.

### Comparison of TRIM(), LTRIM(), and RTRIM()

| Function | Purpose | Example |
|---|---|---|
| `TRIM()` | Removes characters from both ends by default. | `'   text   '` → `'text'` |
| `LTRIM()` | Removes characters from the left side. | `'   text   '` → `'text   '` |
| `RTRIM()` | Removes characters from the right side. | `'   text   '` → `'   text'` |

You can also specify which characters to remove.

For example:

```sql
SELECT
    TRIM('x' FROM 'xxxHello Worldxxx') AS trim_result,
    LTRIM('xxxHello Worldxxx', 'x') AS ltrim_result,
    RTRIM('xxxHello Worldxxx', 'x') AS rtrim_result;
```

## 3. ➡️ Padding Strings with Character Data

Padding means adding characters to a string until it reaches a specified length.

PostgreSQL provides two functions for this:

- `LPAD()` – Adds characters to the left side.
- `RPAD()` – Adds characters to the right side.

### LPAD()

The `LPAD()` function adds characters to the beginning of a string until it reaches the specified total length.

Syntax:

```sql
LPAD(string, length, fill)
```

Parameters:

| Parameter | Description |
|---|---|
| `string` | The original string. |
| `length` | The desired total length of the resulting string. |
| `fill` | The character or string used for padding. Defaults to a space. |

### Example 1: Pad with hash characters

```sql
SELECT LPAD('padded', 10, '#') AS padded_text;
```

Expected result:

| padded_text |
|---|
| ####padded |

Explanation:

- Original string: `padded` (6 characters).
- Desired length: `10` characters.
- Padding required: 4 characters.
- Result: `####padded`.

### Example 2: Pad with whitespace

If the third parameter is omitted, PostgreSQL uses spaces by default.

```sql
SELECT LPAD('padded', 10) AS padded_text;
```

Expected result:

| padded_text |
|---|
|     padded |

The result contains four leading spaces followed by `padded`.

### Example 3: Truncate using LPAD()

An interesting behavior of `LPAD()` is that it truncates the original string when the requested length is shorter than the original string.

```sql
SELECT LPAD('PostgreSQL', 5, '#') AS result;
```

Expected result:

| result |
|---|
| PostG |

The original string contains 10 characters, but the requested length is only 5. PostgreSQL therefore returns the first five characters.

## 4. ➡️ Padding Strings with Whitespace

### RPAD()

The `RPAD()` function works similarly to `LPAD()`, but adds characters to the right side of a string.

Syntax:

```sql
RPAD(string, length, fill)
```

Parameters:

| Parameter | Description |
|---|---|
| `string` | The original string. |
| `length` | The desired total length of the resulting string. |
| `fill` | The character or string used for padding. Defaults to a space. |

### Example 1: Pad with hash characters

```sql
SELECT RPAD('padded', 10, '#') AS padded_text;
```

Expected result:

| padded_text |
|---|
| padded#### |

### Example 2: Pad with whitespace

```sql
SELECT RPAD('padded', 10) AS padded_text;
```

Expected result:

| padded_text |
|---|
| padded     |

### Example 3: Truncate using RPAD()

Like `LPAD()`, `RPAD()` also truncates the original string if the requested length is shorter.

```sql
SELECT RPAD('PostgreSQL', 5, '#') AS result;
```

Expected result:

| result |
|---|
| PostG |

## 5. 📊 Comparison of LPAD() and RPAD()

| Function | Padding direction | Example |
|---|---|---|
| `LPAD()` | Left side | `LPAD('SQL', 6, '#')` → `###SQL` |
| `RPAD()` | Right side | `RPAD('SQL', 6, '#')` → `SQL###` |

Both functions:
- Add characters until the specified total length is reached.
- Use spaces as the default padding character.
- Can use a custom character or string for padding.
- Truncate the original string if the requested length is shorter than its original length.

## 6. 💡 Practical Applications

### Example 1: Clean customer names

Remove unwanted leading and trailing spaces from customer names.

```sql
SELECT
    customer_id,
    TRIM(first_name) AS cleaned_first_name,
    TRIM(last_name) AS cleaned_last_name
FROM customer;
```

This is useful when imported data contains unnecessary spaces.

### Example 2: Standardize customer codes

Add leading zeros to customer IDs to produce a fixed-width text representation.

```sql
SELECT
    customer_id,
    LPAD(CAST(customer_id AS TEXT), 5, '0') AS formatted_id
FROM customer;
```

For example, customer ID `25` becomes `00025`.

### Example 3: Create formatted labels

Use `RPAD()` to make text fields a consistent width.

```sql
SELECT
    RPAD(first_name, 15, '.') AS formatted_name
FROM customer;
```

This appends periods to names until the resulting string reaches 15 characters.

### Example 4: Remove unwanted characters

Remove leading and trailing hyphens from a text field.

```sql
SELECT
    TRIM(BOTH '-' FROM '---Customer Name---') AS cleaned_name;
```

Expected result:

| cleaned_name |
|---|
| Customer Name |

## 7. 🎯 Key Takeaways

| Function | Main purpose |
|---|---|
| `TRIM()` | Removes characters from both ends by default. |
| `LTRIM()` | Removes characters from the beginning. |
| `RTRIM()` | Removes characters from the end. |
| `LPAD()` | Adds characters to the left side. |
| `RPAD()` | Adds characters to the right side. |

**Remember:**

- Trimming removes unwanted characters.
- Padding adds characters to reach a desired length.
- `LPAD()` and `RPAD()` can also shorten strings when the requested length is smaller than the original.
- These functions change the query output, not the original database values.
- String manipulation is especially useful for data cleaning, standardization, and formatting.
