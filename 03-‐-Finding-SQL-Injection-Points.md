
After you have a better understanding of how the website was built, you need to know where to inject. These steps will help you do that.

## 1. The Visible Surface

These are the obvious places to inject. You should check them, but they are also the most likely to be heavily defended.

- **URL Query Parameters (GET):** The classic `?category=shoes` or `?id=15`.

- **Form Data (POST):** Login pages, "Contact Us" boxes, and profile update fields. If you can type it in, then it's a potential injection point.

- **REST API Paths:** Data baked right into the URL path: `/api/v1/user/55`. That `55` is an input.

---

## 2. The Invisible Surface (The API Layer)

Modern applications such as Next.js don't always send data in standard forms. They communicate in the background using APIs and JSON.

- **JSON Bodies:** In Burp Suite Repeater, look at the POST request. If you see `{"username": "mike", "role": "user"}`, both the username and role are inputs that need to be handled securely.

- **XML Bodies:** Older APIs may use XML. For example, `<id>15</id>` contains an input that may be used in a database query.

---

## 3. The Shadow Surface (HTTP Headers)

Your browser sends a large amount of metadata (headers) to the server on every request. Developers sometimes take these headers and save them straight into a database without properly checking them.

### User-Agent

This tells the server what browser you are using.

- **Example:** `User-Agent: Mozilla/5.0`

### Cookie

Cookies sometimes store information such as tracking IDs that the website uses to search in the database.

- **Example:** `Cookie: TrackingID=987234`

### X-Forwarded-For

This header tells the server what your original IP address may be. Security logs sometimes write this to the database.

- **Example:** `X-Forwarded-For: 127.0.0.1`

### Referer

Tells the server which website or page you came from. Often logged for marketing.

- **Example:** `Referer: https://www.example.com`

