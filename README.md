# 🔐 Secure To-Do App — XSS Vulnerability Demonstration

A full-stack web application built to demonstrate **Cross-Site Scripting (XSS)** attacks and their prevention. This project contains two versions of the same app — one deliberately vulnerable and one fully secured — to show exactly how XSS works and how to stop it.

> Built by **Murari Amara** — B.Tech Cyber Security, VIT-AP  
> Internship: Unlox Academy (Cybersecurity)

---

## 🎯 What This Project Demonstrates

| | Vulnerable Version | Secure Version |
|---|---|---|
| Stored XSS | ✅ Attack works | ❌ Blocked |
| Reflected XSS | ✅ Attack works | ❌ Blocked |
| Input Sanitization | ❌ None | ✅ DOM-based sanitization |
| Content Security Policy | ❌ None | ✅ Implemented |
| OWASP Top 10 | ❌ Violates A03 | ✅ Compliant |

---

## 📁 Project Structure

```
secure-todo-app/
├── secure/
│   └── index.html          # Protected app — XSS blocked
├── vulnerable/
│   └── index.html          # Intentionally vulnerable — for demo only
└── README.md
```

---

## ⚡ Features (Secure Version)

- ✅ Add, complete, and delete tasks
- ✅ Priority levels — High / Medium / Low with colour-coded indicators
- ✅ Due date and time per task
- ✅ Live countdown timer (updates every 30 seconds)
- ✅ Browser notifications — alerts at 1 hour and 10 minutes before deadline
- ✅ Filter by All / Active / Completed / High Priority
- ✅ Stats dashboard — total, high priority, medium, completed counts
- ✅ Data persisted in localStorage
- ✅ XSS prevention via DOM sanitization
- ✅ Content Security Policy headers

---

## 🔴 XSS Attack Demonstration

### What is XSS?

Cross-Site Scripting (XSS) is a security vulnerability where an attacker injects malicious scripts into a web application. When other users view the affected page, the malicious script executes in their browser — potentially stealing cookies, session tokens, or redirecting them to phishing pages.

XSS is listed as **OWASP Top 10 — A03: Injection**.

---

### Type 1 — Stored XSS

The attacker's payload is **saved to storage** (database or localStorage) and executes every time any user loads the page.

**Attack payload:**
```html
<script>alert('XSS — stored attack!')</script>
```

**What happens in the vulnerable version:**
```javascript
// ❌ VULNERABLE — innerHTML renders and EXECUTES the script tag
taskElement.innerHTML = userInput;
```
The script tag gets saved to localStorage and fires every time the page loads — affecting every visitor.

**Real-world impact:**
- Steal session cookies: `document.cookie`
- Redirect to phishing page: `window.location = 'http://evil.com'`
- Log every keystroke silently

---

### Type 2 — Reflected XSS

The attack comes from a **crafted URL**. The attacker sends the victim a link and the page reflects the payload back without sanitization.

**Malicious URL:**
```
yoursite.com/search?q=<script>alert(document.cookie)</script>
```

**What happens:**
```javascript
// ❌ VULNERABLE — URL parameter rendered directly into the page
searchResult.innerHTML = "Results for: " + urlParams.get('q');
```

The payload never touches the server — it lives entirely in the URL and executes the moment the victim clicks the link.

---

## ✅ How the Secure Version Prevents XSS

### 1. DOM-Based Sanitization

```javascript
function sanitize(str) {
    const div = document.createElement('div');
    div.textContent = str;   // treats input as PLAIN TEXT — never executes HTML
    return div.innerHTML;    // returns safely escaped string
}
```

When a user types `<script>alert('xss')</script>`, the sanitizer converts it to:
```
&lt;script&gt;alert('xss')&lt;/script&gt;
```
Which displays as harmless text on screen — never executed.

### 2. Content Security Policy (CSP)

```html
<meta http-equiv="Content-Security-Policy"
      content="default-src 'self'; style-src 'self'; script-src 'self'">
```

This tells the browser:
- Only run scripts from **this domain** (`'self'`)
- Block any inline scripts injected by an attacker
- Even if sanitization fails, CSP is a second line of defence

---

## 🧪 How to Test

### Run Stored XSS Attack (Vulnerable Version)
1. Open `vulnerable/index.html` in your browser
2. Click any red payload button — it auto-fills the input
3. Click **Add Task**
4. Watch the alert fire — the script executed from stored input
5. Refresh the page — it fires **again** because it's stored in localStorage

### See XSS Blocked (Secure Version)
1. Open `secure/index.html`
2. Type `<script>alert('hacked')</script>` in the task input
3. Click Add — it appears as **plain text**, never executes
4. Try `<img src=x onerror="alert('xss')">` — also blocked

### Test Reflected XSS (Vulnerable Version)
1. Open `vulnerable/index.html`
2. Click **"Simulate Reflected XSS"** button
3. Watch the alert fire — simulating a URL parameter attack

---

## 🛠️ Technologies Used

- HTML5, CSS3, Vanilla JavaScript
- Web Storage API (localStorage)
- Web Notifications API
- Content Security Policy (CSP)
- OWASP Top 10 security guidelines

---

## 📚 Key Security Concepts Covered

| Concept | Description |
|---|---|
| Stored XSS | Payload saved to storage, persists across sessions |
| Reflected XSS | Payload comes from URL, affects one user |
| DOM Sanitization | Escaping user input before rendering |
| Content Security Policy | Browser-level script execution control |
| OWASP A03: Injection | Industry standard vulnerability classification |
| Principle of least trust | Never trust user input |

---

## ⚠️ Disclaimer

The vulnerable version is intentionally insecure and created **strictly for educational purposes** to demonstrate how XSS attacks work. Never deploy the vulnerable version on a public server.

---

## 👤 Author

**Murari Amara**  
B.Tech Cyber Security — VIT-AP, Amaravati  
📧 amaramurari7@gmail.com  
🔗 [GitHub](https://github.com/Murari911) · [LeetCode](https://leetcode.com/u/Murari0313)
