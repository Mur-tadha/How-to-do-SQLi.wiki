
# Understanding Input Handling and Payload Structure

In this section, you are not going to try anything yet. All you are going to do is understand how SQL queries are structured, how they handle user input, and what you need to consider when constructing a payload.

You simply need to do is answer two questions:

1. How is my input being handled in the backend?
2. What do I need to put before and at the end of the payload, if anything?

## 1. Understanding How to Start a Payload

Before you inject a payload, you need to understand how the input is handled and how you can break out of the query.

Two common ways to start are by using a single quote or by not using any additional symbol at all, depending on how the query is written.

However, there are also other ways to break out of a query.

Here are a few examples of different input structures and payload beginnings.

| Symbol | Input Structure | Example Payload |
|---|---|---|
| `'` | `'input'` | `' OR 1=1 --` |
| None | `15` | `15 OR 1=1` |
| `%'` | `'input%'` | `%' OR 1=1 --` |
| `')` | `('input')` | `') OR 1=1 --` |
| `,` | `ORDER BY input` | `1,2` |

## 2. Understanding How to End a Payload

Just like the beginning of the payload, you may need to put a comment or another symbol at the end.

It depends on how the query is written and what syntax needs to be closed or handled.

| Symbol | Name | Purpose |
|---|---|---|
| `--` | Single-line comment | Ignores everything after it on the same line. |
| `#` | Single-line comment | Works as a comment in MySQL. |
| `/* ... */` | Block comment | Ignores everything between the two symbols. |
| `'` | Single quote | Closes a string. |
| `"` | Double quote | Closes a quoted value or identifier, depending on the database. |
| `)` | Closing parenthesis | Closes an open parenthesis. |
| `;` | Semicolon | Marks the end of an SQL statement. |
| `')` | Quote and parenthesis | Closes a string and a parenthesis. |
| None | No ending symbol | Used when no additional syntax is required. |

> **Important:** SQL syntax and comment behavior may vary depending on the database management system.

The truth is, you probably don't know how the backend SQL query is written or how your input is being handled. Different query structures may require different combinations of beginning and ending symbols.

---

## 3. How to Know if an SQL Injection Payload Worked

Compare what the website normally returns with what it returns after your test input.

### SQL Error

The input may have caused a database syntax error.

**Example:** You may see an SQL error message, a blank page, or a `500 Internal Server Error`.

### More Results

The SQL query may have returned more results than it normally does.

**Example:** Instead of seeing one product, you suddenly see all the products, including hidden ones.

### Different Responses

The website may return different results for true and false conditions.

**Example:** One response displays products, while the other says "No results found."

This may indicate that your input is affecting the SQL query's logic.

### Extra Data

When extra data is displayed directly on the screen, it may indicate UNION-based SQL injection.

**Example:** You may see text or numbers appear where the description or product name should be.

### Slow Response

A delay may indicate time-based blind SQL injection.

**Example:** The website normally loads in 0.1 seconds, but now it takes 5 or 10 seconds.

> **Note:** These are possible signs of SQL injection. They do not always mean that the website is vulnerable.
>
> Sometimes, the input may be protected, filtered, or ignored.

---

## 4. False Positives

Not every change means that SQL injection worked.

| Response | Possible Explanation |
|---|---|
| `400 Bad Request` | The website may not accept your input. |
| `403 Forbidden` | Your request may have been blocked by a Web Application Firewall (WAF) or an access control mechanism. |
| `429 Too Many Requests` | You are sending too many requests. |
| `500 Internal Server Error` | There may be a backend error unrelated to SQL injection. |
| Slow response | This could be caused by network issues or a slow server. |
| Broken page | This could be a normal website error. |

A change in the website's response alone is not enough to confirm an SQL injection vulnerability.


