
# 🔤 Reformatting String and Character Data

Great job! Understanding how to manipulate and transform date and time data types is an important skill in data science.

In this chapter, we will learn how to manipulate and transform **string and character data** using PostgreSQL functions and operators.

## 📚 Topics Covered

We will explore the following techniques:

1. **Reformatting strings:** Combining and changing the format of string data.
2. **Parsing strings:** Extracting specific portions of text.
3. **Measuring string length:** Determining the number of characters in a string.
4. **Finding character positions:** Identifying the position of a character or substring within a string.
5. **Truncating and padding strings:** Shortening strings or adding characters to achieve a desired length.

---

## 1. 🔗 String Concatenation Operator (`||`)

String concatenation allows you to combine two or more strings into a single string.

For example, you can combine the `first_name` and `last_name` columns from the `customer` table to create a new column called `full_name`.

**Example:**

```sql
SELECT
    first_name || ' ' || last_name AS full_name
FROM customer;
```

**Explanation:**

- `first_name` retrieves the customer's first name.
- `||` is PostgreSQL's string concatenation operator.
- `' '` inserts a space between the first and last names.
- `last_name` retrieves the customer's last name.
- `AS full_name` assigns the resulting column the name `full_name`.

**Sample Output:**

| full_name |
|---|
| Mary Smith |
| John Doe |
| Patricia Johnson |

**Key takeaway:** The `||` operator combines multiple strings into one. You can concatenate columns, literal strings, or a combination of both.

---

## 2. 🧩 String Concatenation with Functions (`CONCAT()`)

PostgreSQL also provides the built-in `CONCAT()` function for combining strings.

The `CONCAT()` function accepts one or more parameters and returns a single concatenated string.

**Syntax:**

```sql
CONCAT(value1, value2, value3, ...)
```

**Example:**

```sql
SELECT
    CONCAT(first_name, ' ', last_name) AS full_name
FROM customer;
```

**Explanation:**

- `CONCAT()` combines the supplied values into one string.
- Each parameter is separated by a comma.
- `' '` adds a space between the first and last names.
- `AS full_name` assigns the resulting column name.

This produces the same intended result as the previous example using the `||` operator.

### 🆚 `||` vs. `CONCAT()`

| Feature | `||` Operator | `CONCAT()` Function |
|---|---|---|
| Purpose | Combines strings | Combines strings |
| Syntax | `value1 || value2` | `CONCAT(value1, value2)` |
| Multiple values | Yes | Yes |
| Non-string values | Requires compatible conversion | Automatically converts non-string values to text |
| NULL handling | A NULL operand makes the result NULL | NULL arguments are treated as empty strings |

**Example involving NULL:**

```sql
SELECT
    'Hello ' || NULL AS operator_result,
    CONCAT('Hello ', NULL) AS function_result;
```

Result:

| operator_result | function_result |
|---|---|
| NULL | Hello |

**Key takeaway:** Both approaches combine strings, but `CONCAT()` handles NULL arguments differently from the `||` operator.

---

## 3. 🔢 String Concatenation with a Non-String Input

PostgreSQL also allows you to concatenate string and non-string data.

For example, you can include the numeric `customer_id` column together with the customer's first and last names.

**Using the `||` operator:**

```sql
SELECT
    customer_id || ': ' || first_name || ' ' || last_name AS customer_info
FROM customer;
```

**Using the `CONCAT()` function:**

```sql
SELECT
    CONCAT(customer_id, ': ', first_name, ' ', last_name) AS customer_info
FROM customer;
```

**Sample Output:**

| customer_info |
|---|
| 1: Mary Smith |
| 2: John Doe |
| 3: Patricia Johnson |

**Explanation:**

- `customer_id` is a numeric column.
- PostgreSQL converts compatible non-string values to text during concatenation.
- `': '` adds a colon and a space after the customer ID.
- `CONCAT()` can combine numeric and string values without requiring an explicit cast.

**Key takeaway:** You can combine different data types when creating readable text fields.

---

## 4. 🔠 Changing the Case of Strings

When working with datasets, you may encounter text stored in different letter cases. PostgreSQL provides functions to standardize string formatting.

### A. `UPPER()`

The `UPPER()` function converts all characters in a string to uppercase.

**Syntax:**

```sql
UPPER(string)
```

**Example:**

```sql
SELECT
    UPPER(first_name) AS upper_name
FROM customer;
```

**Sample Output:**

| upper_name |
|---|
| MARY |
| JOHN |
| PATRICIA |

**Application:** Useful for standardizing text fields when comparing or organizing data.

### B. `LOWER()`

The `LOWER()` function converts all characters in a string to lowercase.

**Syntax:**

```sql
LOWER(string)
```

**Example:**

```sql
SELECT
    LOWER(title) AS lower_title
FROM film;
```

**Sample Output:**

| lower_title |
|---|
| academy dinosaur |
| ace goldfinger |
| adaptation holes |

**Application:** Useful for normalizing text and making case-insensitive comparisons easier.

### C. `INITCAP()`

The `INITCAP()` function converts the first letter of each word to uppercase and the remaining letters to lowercase.

**Syntax:**

```sql
INITCAP(string)
```

**Example:**

```sql
SELECT
    INITCAP(title) AS title_case
FROM film;
```

**Sample Output:**

| title_case |
|---|
| Academy Dinosaur |
| Ace Goldfinger |
| Adaptation Holes |

**Application:** Useful for formatting names, titles, and descriptive text consistently.

### 🆚 Comparing Case Conversion Functions

| Function | Description | Example |
|---|---|---|
| `UPPER()` | Converts all characters to uppercase | `HELLO WORLD` |
| `LOWER()` | Converts all characters to lowercase | `hello world` |
| `INITCAP()` | Capitalizes the first letter of each word | `Hello World` |

---

## 5. 🔄 Replacing Characters in a String (`REPLACE()`)

The `REPLACE()` function searches for a particular substring within a string and replaces every occurrence with another substring.

For example, suppose some film titles contain the grammatically incorrect phrase `A Astounding`. We want to replace it with `An Astounding`.

**Syntax:**

```sql
REPLACE(source_string, old_substring, new_substring)
```

The function accepts three parameters:

1. `source_string` – The original string or column to manipulate.
2. `old_substring` – The text you want to find and replace.
3. `new_substring` – The replacement text.

**Example:**

```sql
SELECT
    REPLACE(title, 'A Astounding', 'An Astounding') AS updated_title
FROM film;
```

**Explanation:**

- `title` is the original film title.
- `'A Astounding'` is the substring to search for.
- `'An Astounding'` is the replacement text.
- `AS updated_title` assigns the resulting column name.

**Example transformation:**

| Original title | Updated title |
|---|---|
| A Astounding Adventure | An Astounding Adventure |

**Key takeaway:** `REPLACE()` modifies the returned string. It does not permanently update the original table unless used as part of an `UPDATE` statement.

---

## 6. 🔃 Manipulating String Data with `REVERSE()`

The `REVERSE()` function reverses the characters in a string.

It accepts a string as its parameter and returns the same string in reverse order.

**Syntax:**

```sql
REVERSE(string)
```

**Example:**

```sql
SELECT
    REVERSE(title) AS reversed_title
FROM film;
```

**Sample Output:**

| Original title | Reversed title |
|---|---|
| Academy Dinosaur | ruosaniD ymedacA |
| Ace Goldfinger | regnifdloG ecA |

**Explanation:**

- `title` is the source column.
- `REVERSE()` reverses the order of its characters.
- `AS reversed_title` assigns the result column name.

**Application:** Reversing strings can be useful in specialized text-processing tasks, such as analyzing character patterns or manipulating text.

---

## 🎯 Chapter Summary

| Function / Operator | Purpose | Example |
|---|---|---|
| `||` | Concatenates strings | `first_name || ' ' || last_name` |
| `CONCAT()` | Concatenates multiple values | `CONCAT(first_name, ' ', last_name)` |
| `UPPER()` | Converts text to uppercase | `UPPER(title)` |
| `LOWER()` | Converts text to lowercase | `LOWER(title)` |
| `INITCAP()` | Converts text to title case | `INITCAP(title)` |
| `REPLACE()` | Replaces a substring | `REPLACE(title, 'Old', 'New')` |
| `REVERSE()` | Reverses a string | `REVERSE(title)` |

### 💡 Practical Applications in Data Science

String manipulation is an important part of data cleaning and preparation.

These functions can help you:

- **Standardize text:** Convert inconsistent uppercase and lowercase entries into a consistent format.
- **Combine fields:** Create complete names, labels, and descriptive fields from separate columns.
- **Correct text:** Replace incorrect or inconsistent words and phrases.
- **Prepare datasets:** Transform text fields into a more consistent format before analysis or model training.
- **Generate new features:** Create additional columns from existing text data.

**Remember:** These functions transform the values returned by a query. They do not modify the original database records unless you explicitly use a data modification statement.
