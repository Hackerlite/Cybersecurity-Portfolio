# Web Security Lab - SQL Injection and XSS on DVWA (23 Nov 2026)

Lab: Kali (192.168.56.101) -> DVWA v1.0.7 on Metasploitable 2 (http://192.168.56.102/dvwa).
Isolated Host-only network; DVWA is a deliberately vulnerable practice app.
Screenshots of each step saved for documentation.

## 1. SQL Injection (security level: low)

| Input | Result |
|---|---|
| `1` | One user returned (admin) - normal behaviour |
| `1' OR '1'='1` | **All 5 users returned** (admin, Gordon Brown, Hack Me, Pablo Picasso, Bob Smith) |

**Root cause (from View Source):**
```php
$id = $_GET['id'];
$getid = "SELECT first_name, last_name FROM users WHERE user_id = '$id'";
```
User input is pasted directly into the SQL string. The `'` closes the quote early, and
`OR '1'='1'` is always true, so the query returns every row.

Other issues in the same code:
- `mysql_error()` is shown to the user - leaks database details.
- `$id` is echoed back without encoding - the page is also open to XSS.

**Fix:** parameterised queries (prepared statements), input validation, generic error messages.
```php
$stmt = $pdo->prepare("SELECT first_name, last_name FROM users WHERE user_id = ?");
$stmt->execute([$id]);
```

## 2. Reflected XSS (security level: low)

| Input | Result |
|---|---|
| `<script>alert('Hacked')</script>` | Browser **ran the script** - a pop-up saying "Hacked" appeared |

The input was placed into the page without encoding, so the browser treated it as code.
The payload sits in the URL (`?name=...`), so it could be sent to a victim as a link; a real
attacker would steal the session cookie instead of showing a pop-up.

**Fix:** output encoding (`htmlspecialchars()`), input validation, Content Security Policy (CSP), WAF.

## 3. Same attacks at security level: high

Both attacks were repeated with DVWA Security set to **high**:
- SQL injection with `1' OR '1'='1` no longer returned all users.
- The XSS payload no longer produced a pop-up - the page showed it as plain text:
  `Hello <script>alert('Hacked')</script>`.

High-level XSS source (View Source) - the only real change is output encoding:
```php
echo 'Hello ' . htmlspecialchars($_GET['name']);
```
`htmlspecialchars()` turns `<` and `>` into `&lt;` and `&gt;`, so the browser displays the text instead of running it.

Secure coding stops both attacks - same app, same input, different result.

## 4. Lessons learned

- **Never trust user input**: anything from a form or URL can contain code.
- **SQL injection** = input treated as part of a database command -> prepared statements.
- **XSS** = input treated as part of the web page -> encode output.
- HTTP pages show "Not Secure" - everything typed is sent in plain text (see the Wireshark lab).
- These flaws are in the **OWASP Top 10** (A03: Injection).
- Only test applications you own or have written permission to test.
