# gg-in (Genuine Gate): enter through `/login`

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25676723.svg)](https://doi.org/10.5281/zenodo.25676723)

A proposal for websites and a small tool for users.

**Open it:** https://gg-in.github.io/

## The tool

`index.html` is a personal launcher for your sign-in addresses. Save them once, then open them from your own list instead of from search results, emails or ads.

It blocks everything that your rules do not allow. By default:

- HTTPS only.
- The site name uses letters `a-z`. Digits, `-` and `_` are off.
- Domain endings: `.com .org .net .edu .gov`. Country suffixes are off.
- No subdomains, except `www` and the exact addresses you allow.
- The address has no path, or the path is `/login`.

You can change these rules in **Settings > Advanced**. If a rule hides a saved site, the page tells you, and **Delete** shows it.

It is one file with no dependencies, analytics or network requests of its own. Your list stays in your browser. Clearing browser data erases it, so keep a backup with **Export**.

## Check the address before you type a password

Look at the part between `https://` and the next `/`.

- The end of that part shows who owns the site: in `accounts.example.com`, the owner is `example.com`.
- `accounts-example.com` is a different domain. A hyphen is not a dot.
- Watch for look-alikes such as `1ogin`, `goog1e` or `rnicrosoft`.
- Some platforms give subdomains to anyone (for example `*.github.io`).

Turn on **passkeys** where you can. A passkey only works on the site it was created for.

## The proposal for websites

**gg-in (Genuine Gate)** proposes this as a voluntary suggestion, not a standard. Many sites already answer at `/login`. It suggests making that the one address a user needs to remember: `https://example.com/login` (or `www`).

There are two equally valid ways to do it:

- **1A, sign in there.** `/login` shows the sign-in form and stays on the same domain. GitHub’s `github.com/login` is a familiar example.
- **1B, redirect.** `/login` sends the user to your sign-in subdomain, such as `accounts.example.com`. Your current architecture stays as it is.

Good practice for both:

1. Use HTTPS at every step, with HSTS.
2. Never let a parameter such as `?next=` or `?return_to=` send the user to an untrusted site.
3. Reserve `/login`, so that no user profile or page can take it.

For 1B, also use a temporary redirect (302 or 307) to a fixed sign-in address, preferably on your own domain.

### Limits

- A fake site can have `/login` too. The path does not prove that a site is genuine: the domain still has to be checked.
- It does not protect links that someone else sends you.
- It does not cover “Sign in with…”, native apps or corporate single sign-on.
- After a 1B redirect, check the address again, especially if the domain changes.

## For developers and security auditors

### Integrity check

```bash
curl -sL https://gg-in.github.io/ | sha256sum
```

Expected SHA-256 (`v1.0.0`):

```
95aac2554c676357880c178f17a1a783816326d6822f610622a267b0cd36bd61
```

This hash is printed in the same repository as the file, so it only protects you from accidental changes and partial compromises. To make the check meaningful, compare it with the hash published **outside the repository**: the GitHub release notes and the archived release on Zenodo, if you use it.

### After editing `index.html`

The CSP contains the hashes of the script and the style block. Any change inside them requires new hashes, otherwise the page stops working. To recompute them:

```bash
python3 - <<'EOF'
import re, hashlib, base64
html = open("index.html", encoding="utf-8").read()
for tag in ("script", "style"):
    body = re.search(rf"<{tag}>(.*?)</{tag}>", html, re.S).group(1)
    print(tag, "'sha256-" + base64.b64encode(hashlib.sha256(body.encode()).digest()).decode() + "'")
EOF
```

Paste the results into the `Content-Security-Policy` meta tag, then update the SHA-256 above.

## Credits & License

* **Author:** `GG-IN`
* **EDA Team:** Gemini · Claude · Alex
* **License:** Distributed under the [MIT License](LICENSE).
