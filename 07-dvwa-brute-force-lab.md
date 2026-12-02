# Web Security Lab - Brute Force Login on DVWA (30 Nov 2026)

Lab: Kali (192.168.56.101) -> DVWA v1.0.7 on Metasploitable 2 (http://192.168.56.102/dvwa).
Isolated Host-only network; DVWA is a deliberately vulnerable practice app.
Screenshots of each step saved for documentation.

## 1. Manual tests (security level: low)

| Input | Result |
|---|---|
| `admin` / `1234` | "Username and/or password incorrect." |
| `admin` / `password` | "Welcome to the password protected area admin" |
| Several wrong logins in a row | No lockout, no delay, no CAPTCHA |

**Finding:** the URL changed to `.../brute/?username=admin&password=...&Login=Login`.
The page source confirms `<form action="#" method="GET">` - the **password is sent in the URL**,
over plain HTTP, so it ends up in browser history, server logs and proxy logs.

## 2. Source code review - low

```php
$user = $_GET['username'];
$pass = $_GET['password'];
$pass = md5($pass);
$qry = "SELECT * FROM `users` WHERE user='$user' AND password='$pass';";
$result = mysql_query( $qry ) or die( '<pre>' . mysql_error() . '</pre>' );
```

| Problem | Risk |
|---|---|
| No attempt limit, delay or lockout | Unlimited automated password guessing |
| Credentials in a GET request | Password visible in URLs and logs |
| Unsalted MD5 password hashes | Fast to crack if the database leaks |
| Username pasted directly into SQL | SQL injection on the login page (same flaw as lab 04) |
| `mysql_error()` shown to the user | Leaks database details |
| Generic error message (good) | Does not reveal whether the username exists |

## 3. Source code review - high

```php
$user = stripslashes( $user );
$user = mysql_real_escape_string( $user );
$pass = stripslashes( $pass );
$pass = mysql_real_escape_string( $pass );
$pass = md5( $pass );
...
} else {
    // Login failed
    sleep(3);
    echo "<pre><br>Username and/or password incorrect.</pre>";
}
```

What changed:
- **`sleep(3)` after every failed login** - slows guessing from thousands of tries per minute to about 20.
- **Input escaping** (`mysql_real_escape_string`) - blocks the SQL injection.

What is still weak:
- No account lockout, CAPTCHA or anti-automation token - an attacker can still run many guesses in parallel.
- Still GET, still HTTP, still unsalted MD5, still `mysql_error()`.

## 4. Proper fix

- Account lockout or increasing delay after a few failed attempts; CAPTCHA; rate limiting per IP.
- **MFA** - a guessed password alone is not enough.
- `method="POST"` over **HTTPS**.
- Store passwords with a slow, salted hash: `password_hash()` (bcrypt/Argon2), not MD5.
- Prepared statements instead of string building; generic error pages; log and alert on repeated failures.

## 5. Lessons learned

- Brute force works when nothing limits the number of attempts - **rate limiting and MFA** are the key controls.
- A delay helps but is not enough on its own (**defence in depth**).
- Login pages combine several risks: authentication, injection, transport (HTTP) and storage (hashing).
- These map to **OWASP Top 10 A07: Identification and Authentication Failures** and A02: Cryptographic Failures.
- Only test applications you own or have written permission to test.

## 6. Screenshots

![Wrong login](images/07-wrong-login.png)
![Correct login](images/07-correct-login.png)
![Login form uses GET](images/07-form-method-get.png)
![Source code - low](images/07-source-low.png)
![Source code - high](images/07-source-high.png)
