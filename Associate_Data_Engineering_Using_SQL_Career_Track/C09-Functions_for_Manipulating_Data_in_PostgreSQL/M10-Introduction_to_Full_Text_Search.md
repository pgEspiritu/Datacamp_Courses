
# 🔎 Introduction to Full-Text Search

In the previous chapters, we explored PostgreSQL built-in functions for manipulating and transforming data, including:

- String manipulation
- Date and time functions
- Mathematical and aggregate functions
- Truncating and padding strings
- Extracting substrings

In this chapter, we will explore more advanced PostgreSQL capabilities, particularly **Full-Text Search**, which improves how we search and retrieve information stored in text columns.

We will also learn about PostgreSQL extensions and how they can provide additional functionality.

## 1. 📚 Topics Covered

This chapter introduces three major topics:

### 1.1 Full-Text Search

Full-Text Search provides more advanced text-searching capabilities than traditional pattern matching.

It allows PostgreSQL to:
- Search for words and their variations.
- Normalize words using stemming.
- Handle certain differences in word forms.
- Rank search results according to relevance.
- Perform natural-language-oriented searches on text data.

### 1.2 PostgreSQL Extensions

PostgreSQL extensions allow users to add functionality beyond the database's built-in features.

They can provide:
- Additional functions and operators.
- New data types.
- Specialized indexing methods.
- Advanced search capabilities.

### 1.3 Improving Full-Text Search with Extensions

PostgreSQL extensions can be combined with built-in full-text search features to provide more advanced searching capabilities.

We will explore how these tools can improve text-search performance and functionality.

## 2. 🔍 The LIKE Operator

Before understanding Full-Text Search, let's review the `LIKE` operator.

The `LIKE` operator is used in a `WHERE` clause to search for a specific pattern within a column.

It uses wildcard characters to represent unknown or variable characters.

### Syntax

```sql
SELECT column_name
FROM table_name
WHERE column_name LIKE 'pattern';
```

PostgreSQL supports two primary wildcards when using `LIKE`:

| Wildcard | Description | Example |
|---|---|---|
| `%` | Matches zero or more characters of any length. | `'ELF%'` |
| `_` | Matches exactly one character. | `'ELF_'` |

### 2.1 Using the Percent (%) Wildcard

The `%` wildcard matches zero or more characters.

Example:

```sql
SELECT title
FROM film
WHERE title LIKE 'ELF%';
```

This retrieves film titles that:
- Start with `ELF`.
- May contain additional characters after `ELF`.
- Can also consist of exactly `ELF`, because `%` can match zero characters.

Possible matching patterns:

```text
ELF
ELF STORY
ELF ADVENTURE
ELFISH
```

### 2.2 Moving the Percent (%) Wildcard

Changing the position of `%` changes the search results.

Example:

```sql
SELECT title
FROM film
WHERE title LIKE '%ELF';
```

This retrieves film titles that:
- End with `ELF`.
- May contain any number of characters before `ELF`.
- Can consist of exactly `ELF`.

Possible matching patterns:

```text
ELF
MY ELF
THE LITTLE ELF
```

You can also place `%` on both sides.

```sql
SELECT title
FROM film
WHERE title LIKE '%ELF%';
```

This retrieves film titles containing `ELF` anywhere in the text.

Possible matching patterns:

```text
ELF
ELF STORY
MY ELF
THE LITTLE ELF ADVENTURE
```

### 2.3 Using the Underscore (_) Wildcard

The underscore wildcard matches exactly one character.

Example:

```sql
SELECT title
FROM film
WHERE title LIKE 'ELF_';
```

This matches titles containing:
- `ELF` followed by exactly one additional character.

Examples of matching patterns:

```text
ELFA
ELFB
ELF1
```

It does not match:

```text
ELF
ELFAB
```

### 2.4 Important: LIKE Is Case-Sensitive

PostgreSQL's `LIKE` operator is case-sensitive.

For example:

```sql
SELECT title
FROM film
WHERE title LIKE '%elf%';
```

This searches for lowercase `elf`.

If the stored title contains uppercase `ELF`, it will not match.

To perform a case-insensitive pattern search, PostgreSQL provides `ILIKE`.

Example:

```sql
SELECT title
FROM film
WHERE title ILIKE '%elf%';
```

`ILIKE` matches the pattern regardless of letter case.

## 3. ⚖️ LIKE versus Full-Text Search

The `LIKE` operator is useful for simple pattern matching, but it has limitations when searching natural-language text.

For example, suppose you want to search the `title` column of the `film` table for the word `elf`.

Using `LIKE`:

```sql
SELECT title
FROM film
WHERE title LIKE '%elf%';
```

This searches for the exact lowercase character sequence `elf`.

It does not automatically account for uppercase or lowercase variations.

However, PostgreSQL Full-Text Search provides a different approach.

### Using Full-Text Search

```sql
SELECT title
FROM film
WHERE TO_TSVECTOR(title) @@ TO_TSQUERY('elf');
```

This query uses PostgreSQL's full-text search functions.

- `TO_TSVECTOR()` converts text into a searchable document representation.
- `TO_TSQUERY()` converts the search term into a text-search query.
- `@@` checks whether the document matches the search query.

Unlike `LIKE`, PostgreSQL's full-text search normalizes words and is not case-sensitive by default.

For example, searching for `elf` can match a title containing `ELF`.

## 4. 🧠 What Is Full-Text Search?

Full-Text Search is a PostgreSQL feature that allows users to search text data using language-aware search techniques.

Instead of simply looking for an exact sequence of characters, it processes text into searchable components called **lexemes**.

Some important capabilities include:

### 4.1 Stemming

Stemming reduces related word forms to a common normalized representation.

For example, depending on the language configuration:

| Word | Possible normalized lexeme |
|---|---|
| Running | run |
| Runs | run |
| Ran | ran |
| Cats | cat |
| Cat | cat |

This allows searches to match certain variations of a word.

### 4.2 Case Insensitivity

Full-text search normally treats uppercase and lowercase versions of a word as equivalent.

For example:

```text
ELF
Elf
elf
```

These can be normalized to the same lexeme.

### 4.3 Ranking Search Results

Full-text search can rank documents according to how relevant they are to a search query.

This is useful when searching large collections of documents, articles, descriptions, or product information.

### 4.4 Fuzzy Matching

Fuzzy matching refers to finding text that is similar rather than requiring an exact match.

**Important distinction:** PostgreSQL's basic full-text search does not automatically perform general spelling-error correction or fuzzy character matching. More advanced fuzzy matching can be implemented using extensions such as `pg_trgm`.

## 5. ⚙️ Full-Text Search Syntax Explained

PostgreSQL provides two important functions for basic full-text search:

- `TO_TSVECTOR()`
- `TO_TSQUERY()`

These functions work together with the `@@` match operator.

### 5.1 TO_TSVECTOR()

The `TO_TSVECTOR()` function converts text into a `tsvector` data type.

A `tsvector` is a sorted list of normalized words, called lexemes, extracted from a text document.

Syntax:

```sql
TO_TSVECTOR([config,] document)
```

Example:

```sql
SELECT TO_TSVECTOR('The quick brown fox jumps');
```

Conceptual result:

```text
'brown':3 'fox':4 'jump':5 'quick':2
```

Notice that:
- Common words such as `the` may be removed as stop words.
- Words are normalized.
- Each lexeme can include its position in the original text.
- The lexemes are stored in sorted order.

### 5.2 TO_TSQUERY()

The `TO_TSQUERY()` function converts a search expression into a `tsquery` data type.

Syntax:

```sql
TO_TSQUERY([config,] querytext)
```

Example:

```sql
SELECT TO_TSQUERY('quick & fox');
```

Conceptual result:

```text
'quick' & 'fox'
```

The `&` operator means that both search terms must match.

Other useful `tsquery` operators:

| Operator | Meaning |
|---|---|
| `&` | AND – Both terms must match. |
| `|` | OR – Either term can match. |
| `!` | NOT – Excludes a term. |
| `<->` | Phrase adjacency – Terms must occur next to each other in the specified order. |

Examples:

```sql
-- Both terms must match
SELECT TO_TSQUERY('quick & fox');

-- Either term can match
SELECT TO_TSQUERY('quick | fox');

-- Match quick but exclude fox
SELECT TO_TSQUERY('quick & !fox');
```

### 5.3 The @@ Match Operator

The `@@` operator checks whether a `tsvector` document matches a `tsquery`.

Syntax:

```sql
document @@ query
```

Example:

```sql
SELECT
    TO_TSVECTOR('The quick brown fox') @@
    TO_TSQUERY('quick & fox') AS matches;
```

Expected result:

| matches |
|---|
| TRUE |

Both `quick` and `fox` are present in the searchable document.

### 5.4 Complete Full-Text Search Example

```sql
SELECT title
FROM film
WHERE TO_TSVECTOR(title) @@ TO_TSQUERY('elf');
```

Explanation:

1. `TO_TSVECTOR(title)` converts each film title into a searchable document.
2. `TO_TSQUERY('elf')` converts `elf` into a search query.
3. `@@` checks whether the title matches the search term.
4. `WHERE` returns only matching film titles.

## 6. 📊 Comparison: LIKE versus Full-Text Search

| Feature | LIKE | Full-Text Search |
|---|---|---|
| Main purpose | Pattern matching | Language-aware text searching |
| Case sensitivity | Case-sensitive | Case-insensitive by default |
| Wildcards | `%` and `_` | Uses `tsquery` operators |
| Word normalization | No automatic stemming | Supports stemming and normalization |
| Search by exact character sequence | Yes | Not its primary purpose |
| Search by word | Can search character patterns | Designed for word-based searching |
| Relevance ranking | Not built in | Supported through ranking functions |
| Spelling similarity | No | Not provided by basic FTS alone |

### When should you use each?

**Use LIKE when:**
- Searching for a specific character sequence.
- Finding names that begin or end with certain characters.
- Performing simple pattern matching.

**Use Full-Text Search when:**
- Searching descriptions, articles, and longer text.
- Searching for normalized word variations.
- Combining multiple search terms.
- Ranking search results according to relevance.

## 7. 🎯 Key Takeaways

1. `LIKE` searches for patterns using `%` and `_` wildcards.
2. `%` matches zero or more characters.
3. `_` matches exactly one character.
4. `LIKE` is case-sensitive, while `ILIKE` is case-insensitive.
5. Full-Text Search provides language-aware searching capabilities.
6. `TO_TSVECTOR()` converts text into a searchable document.
7. `TO_TSQUERY()` converts search terms into a query.
8. `@@` checks whether a document matches a search query.
9. Full-Text Search uses normalized words called lexemes.
10. PostgreSQL extensions can provide additional search capabilities.

**Remember this basic Full-Text Search pattern:**

```sql
SELECT column_name
FROM table_name
WHERE TO_TSVECTOR(column_name) @@ TO_TSQUERY('search_term');
```

This is the basic structure we will practice in the upcoming exercises.
