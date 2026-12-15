<h1 align="center">
  <br>
  <a href="https://github.com/robotshell/cubeSpraying"><img src="cubeSpraying.png" alt="cubeSpraying" style="width:100%"></a>
</h1>

# cubeSpraying

**cubeSpraying** is a password spraying tool for Roundcube Webmail, built for Bug Bounty hunters and penetration testers.

It tries one password against a list of users before moving to the next, the way spraying is meant to work, so you cover many accounts without tripping per-account lockouts.

cubeSpraying focuses on **staying under lockout thresholds**, not on hammering a single account

---

## 🚀 Features

- Password spraying: one password across all users per round, then the next
- Stops trying a user as soon as valid credentials are found
- Configurable delay between passwords to stay under lockout policies
- Concurrent attempts per round with a thread pool
- Fresh session and CSRF token per attempt
- Robust success detection based on the post-login redirect and session cookie
- HTTP and SOCKS5 proxy support for routing through Burp
- TLS verification bypass for self-signed or internal servers
- Single value or file for both usernames and passwords
- Valid credentials saved to a file as they are found

---

## 🧠 Why spraying and not brute force?

Brute forcing one account with many passwords locks it almost immediately: mail servers count failed logins per user and disable the account after a handful.

Password spraying flips it around. One password is tried against every user in a round, so each account sees a single failed attempt before the tool moves on. With a delay between rounds, the failures stay spread out in time and below the lockout threshold.

cubeSpraying is built around that model:

- One attempt per user per round

- A user drops out of the next rounds as soon as it is cracked

- An optional delay between passwords keeps you under time-based lockout windows
---

## 📦 Installation

```bash
git clone https://github.com/robotshell/cubeSpraying.git
cd cubeSpraying
pip install -r requirements.txt
```

Python 3.9 or newer is required.

## ⚙️ Usage
```
python3 cubespraying.py -u URL -U USERNAMES -P PASSWORDS [options]

-u, --url URL              roundcube base url
-U, --usernames USERNAMES  single username or file with one per line
-P, --passwords PASSWORDS  single password or file with one per line
-t, --timeout SECONDS      seconds between attempts in a round (default 0.5)
-d, --delay SECONDS        seconds to wait between passwords (default 0)
-T, --threads N            concurrent attempts per round (default 5)
--timezone TZ              timezone sent in the login form
--request-timeout SECONDS  per request timeout (default 15)
-p, --proxy PROXY          http or socks5 proxy
-k, --insecure             skip tls verification
-o, --output FILE          file for valid credentials (default valid_credentials.txt)
-v, --verbose              show every attempt
--version                  show version
```

## 🔍 Examples
One password against a list of users
```bash
python3 cubespraying.py -u https://mail.target.com -U users.txt -P 'Spring2026!'
```

Full spray with a lockout-safe delay between passwords
```bash
python3 cubespraying.py -u https://mail.target.com -U users.txt -P passwords.txt -d 1800
```

Route through Burp and ignore the certificate
```bash
python3 cubespraying.py -u https://mail.target.com -U users.txt -P passwords.txt -p http://127.0.0.1:8080 -k -v
```

Single pair for a quick check
```bash
python3 cubespraying.py -u https://mail.target.com -U alice -P 'Winter2025!' -v
```

## 🔍 Example Output
```bash
  cubeSpraying v2.0.0
  roundcube password spraying · github.com/robotshell

[*] 120 users · 3 passwords · target https://mail.target.com
[*] round 1/3 · 120 users
[*] round 2/3 · 120 users
[+] valid credentials: alice@target.com:Spring2026!
[*] round 3/3 · 119 users
[*] 1 valid credential(s) found in 214s, saved to valid_credentials.txt
```

## 📐 Detection Logic
An attempt counts as valid when:

- The login POST returns a 302 redirect

- The redirect does not point back to the login or logout task

- The response sets the Roundcube session cookie, or redirects somewhere other than the login page

A failed login returns the login page again, so it is not mistaken for success.

## 📜 License
MIT License

## 🛡️ Responsible Usage

This tool is intended for:
- Authorized security testing.
- Bug bounty programs within scope.
- Research environments.

Important: Password spraying can lock out real user accounts if misconfigured. Only run it against systems you are explicitly authorized to test, set a sensible delay for the target's lockout policy, and always follow responsible disclosure.
