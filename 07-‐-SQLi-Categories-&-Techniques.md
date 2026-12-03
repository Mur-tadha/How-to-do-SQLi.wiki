In this step, you need to know which type of attack you will perform. **There are three main categories of SQL Injection:**

1. In-Band SQL Injection
2. Inferential (Blind) SQL Injection
3. Out-of-Band SQL Injection

These attacks generally go from easier to harder in top-to-bottom order, so you should try these types of attacks in the same order.

---

## Category 1: In-Band SQLi

You use In-Band attacks when the database data is displayed directly on your screen.

**Common Types of Attacks:**

- **UNION-Based SQLi:** Uses the `UNION` operator to combine database query results and display extra data on the web page.
- **Error-Based SQLi:** Uses database error messages to expose information from the database.

**Condition A: The data is reflected in the HTML.**

- **What you see:** You inject a payload, for example, `' UNION SELECT username, password FROM users--`, and the data physically appears on the website where product names or descriptions usually appear.

- **Your Attack:** **UNION-Based SQLi.**

**Condition B: The data leaks through an error message.**

- **What you see:** The web page crashes, but the developer left "Debug Mode" on. The server displays an error, for example: `Syntax error near 'admin_password123'`.

- **Your Attack:** **Error-Based SQLi.** You intentionally trigger database errors (such as XML-related errors) that may cause the database to reveal sensitive data inside its own error message.

---

## Category 2: Inferential (Blind) SQLi

If the database refuses to print data or errors on the screen, you are officially "Blind." You cannot retrieve the data all at once; instead, you ask the database a series of yes/no questions to extract it character by character.

**Common Types of Attacks:**

- **Boolean-Based Blind SQLi:** Uses true or false conditions and checks changes in the web page's response to infer data.
- **Time-Based Blind SQLi:** Uses database response delays to identify whether a condition is true or false.

**Condition A: The page logic changes.**

- **What you see:** The byte length of the response changes. If you ask `AND 1=1` (True), the page loads normally. If you ask `AND 1=2` (False), the products disappear or the page says "0 results."

- **Your Attack:** **Boolean-Based Blind SQLi.** You ask the database: `AND (SELECT SUBSTRING(password,1,1) FROM users) = 'a'`. If the page loads normally, you know the first character is 'a'.

**Condition B: The page is completely static.**

- **What you see:** The server processes your payloads. True payloads, false payloads, and syntax errors all return the exact same `200 OK` HTML page with the exact same byte length.

- **Your Attack:** **Time-Based Blind SQLi.** You force the database to answer your yes/no questions by pausing. You ask: "If the first character is 'a', `SLEEP(10)`." If Burp Suite shows a 10-second response delay, this may indicate that your condition is true.

---

## Category 3: Out-of-Band SQLi (The Flare Gun)

This is generally the last resort. You use this when the database cannot reliably return data through normal responses or when Boolean-Based and Time-Based attacks are ineffective.

**Common Types of Attacks:**

- **DNS-Based SQLi:** Uses DNS requests from the database to transfer information through an external server.
- **HTTP-Based SQLi:** Uses HTTP requests from the database to transfer information through an external web server.

How it works?

Instead of trying to pull the data back through the website, you cause the database to initiate a separate connection to an external server.
The database performs an external interaction, such as a DNS lookup, which can be observed through your Burp Suite Collaborator logs.

---


