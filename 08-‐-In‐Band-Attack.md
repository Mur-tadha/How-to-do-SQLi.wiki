
# In-Band Attack

In-band SQL injection is a type of SQL injection where the attacker uses the same communication channel to carry out the attack and receive the results directly from the database.

This type of SQL injection is generally easier to identify and test because the results or database errors can appear directly on the webpage.

There are two main types of in-band SQL injection attacks, which we will cover in the following sections.

## 08.1 - Union Attack

A UNION-based SQL injection attack uses the `UNION` SQL operator to combine the results of the original query with a second query.

This method allows the attacker to retrieve additional data from the database and display it on the webpage.

[Continue to 08.1 - Union Attack](08.1---Union-Attack)

## 08.2 - Error-Based Attack

An error-based SQL injection attack depends on database error messages returned by the application.

These error messages can reveal information about the database, such as its type, version, table names, and column names.

[Continue to 08.2 - Error-Based Attack](08.2---Error-Based-Attack)
