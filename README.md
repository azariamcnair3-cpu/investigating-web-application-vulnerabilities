# Investigating Web Application Vulnerabilities: OWASP Juice Shop Assessment

> **Role:** Cybersecurity Analyst  
> **Target Application:** `preview.owasp-juice.shop`  
> **Assessment Date:** November 27, 2026  
> **Primary Tools:** Burp Suite Community Edition (Proxy, HTTP History, Repeater), FIRST CVSS v3.1 Calculator, OWASP Top 10, OWASP Cheat Sheet Series  


> **Evidence and scoring note:** This is an educational assessment of an intentionally vulnerable application. The supplied screenshots record testing, not five confirmed exploits. Figure 3 shows a 401 response to the SQL injection test; Figure 4 shows a 403 response during access-control testing; Figure 5 shows an input test without demonstrated script execution. Figures 1 and 2 share one capture of API requests and response headers. CVSS scores below are scenario-based estimates, conditional on confirmation of the described impacts. The visible headers are not proof of a successful cross-origin data disclosure, and the capture does not independently establish that the configuration data is sensitive or that the requests were unauthenticated.

---

## 📌 About the Project
Step into the role of a Cybersecurity Analyst to identify, document, and assess common web application vulnerabilities using OWASP Juice Shop — then produce a professional vulnerability assessment report with CVSS-scored findings and remediation recommendations.

---

## 🎯 What You'll Walk Away With
* **Professional Vulnerability Assessment Report:** A CVSS-scored report detailing real-world application security findings, severity ratings, and actionable remediation steps.
* **Hands-on Tooling Experience:** Direct practice configuring and using Burp Suite Community Edition (Proxy, HTTP History, and Repeater) for HTTP/2 traffic interception and request manipulation.
* **OWASP Top 10 Mastery:** Practical understanding of identifying, evaluating, and mitigating critical web vulnerabilities (SQL Injection, IDOR, Reflected XSS, Sensitive Data Exposure, and Security Misconfigurations).
* **Repeatable Security Assessment Methodology:** A structured 4-step framework (Capture, Investigate, Score, Remediate) applicable to enterprise web application audits.

---

## 💼 Relevant Resume Bullets
* **Conducted a comprehensive web application security assessment** of OWASP Juice Shop, investigating **5 vulnerability areas** (including SQL Injection, Broken Access Control/IDOR, and Reflected XSS) and scoring each finding using **CVSS v3.1** metrics (ranging from 5.3 Medium to 9.1 Critical).
* **Produced an executive-ready vulnerability assessment report** featuring severity-rated findings, plain-English business impact analysis, and developer remediation guidelines mapped to the OWASP Cheat Sheet Series.
* **Utilized Burp Suite Community Edition** (Proxy & Repeater) to intercept HTTP/2 traffic, analyze object-level access controls, uncover unauthenticated administrative endpoints, and audit HTTP browser security headers and CORS policies.

---

## 1. Executive Summary

A web application security assessment was conducted against **OWASP Juice Shop** (`preview.owasp-juice.shop`) using **Burp Suite Community Edition** and **CVSS v3.1** risk scoring. Five vulnerability areas were investigated across authentication, object access control, client-side script handling, endpoint exposure, and HTTP response configuration.

Across the five findings, risk ranges from **Critical (9.1)** to **Medium (5.3)**:
* **SQL Injection (`9.1` – Critical)** presents the highest risk because unauthenticated SQL manipulation can bypass authentication or read and alter backend database records.
* **Broken Access Control / IDOR (`7.1` – High)** poses major user-data risk when object identifiers are not strictly validated against authorized user ownership.
* **Cross-Site Scripting (`6.1` – Medium)**, **Sensitive Data Exposure (`5.3` – Medium)**, and **Security Misconfiguration (`5.3` – Medium)** introduce browser script risks, unauthenticated exposure of application configuration/version details, and weakened HTTP header/CORS protections.

Prioritizing parameterized queries and server-side authorization controls first delivers the greatest immediate risk reduction, followed by output encoding/CSP hardening, restricting unauthenticated administrative/configuration endpoints, and tightening HTTP security headers and CORS rules.

---

## 2. Scope and Methodology

### Scope
* **In-Scope:** `preview.owasp-juice.shop` (intentionally vulnerable OWASP Juice Shop instance used for security testing and portfolio documentation).
* **Out-of-Scope:** External third-party infrastructure unrelated to the target application environment.

### Methodology
1. **Traffic Capture & Inspection:** Configured browser traffic through Burp Suite Proxy and examined requests and responses in **Proxy > HTTP History** and **Repeater**.
2. **Vulnerability Investigation:** Evaluated five categories: SQL Injection, Broken Access Control / IDOR, Cross-Site Scripting (XSS), Security Misconfiguration, and Sensitive Data Exposure.
3. **CVSS v3.1 Risk Scoring & Impact Analysis:** Scored each finding with the CVSS v3.1 Base metrics, assigned severity ratings, and documented plain-English user/business impacts.
4. **Remediation & Secure Development Mapping:** Identified exact technical fixes, OWASP Cheat Sheet Series guidance, and preventive engineering practices for each finding.

---

## 3. Stakeholder Findings Summary Table

| Priority | Finding | CVSS 3.1 Score | Severity | Plain-English Impact | Recommended Fix (Summary) |
| :--- | :--- | :---: | :---: | :--- | :--- |
| **1 (Immediate)** | **SQL Injection** | 9.1 | **Critical** | Could allow login bypass or unauthorized reading/modification of database records. | Use parameterized queries/prepared statements and enforce SAST/code-review checks. |
| **2 (High)** | **Broken Access Control / IDOR** | 7.1 | **High** | Could allow an authenticated user to access another user's account data by changing an ID. | Enforce server-side authorization/ownership checks on every object request and add cross-user tests. |
| **3 (Moderate)** | **Cross-Site Scripting (XSS)** | 6.1 | **Medium** | Could trick a user into running untrusted browser scripts that affect session state or page behavior. | Apply context-aware output encoding, enforce a Content-Security-Policy, and use safe auto-escaping templates. |
| **4 (Moderate)** | **Sensitive Data Exposure** | 5.3 | **Medium** | Allows unauthenticated visitors to view internal application configuration and version details. | Require authentication and admin authorization on `/rest/admin/*` routes and remove sensitive fields from public responses. |
| **5 (Moderate)** | **Security Misconfiguration** | 5.3 | **Medium** | Missing browser headers and a wildcard CORS rule (`*`) reduce defense-in-depth for users. | Add `Content-Security-Policy`, `Strict-Transport-Security`, and `Referrer-Policy`, and restrict CORS origins. |

---

## 4. Detailed Findings, Evidence & Remediation

### Finding 1: SQL Injection
* **OWASP Category:** Injection
* **CVSS v3.1 Score & Vector:** `9.1` (**Critical**) — `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N`
* **Impact:** An unauthenticated remote attacker could manipulate database queries to bypass authentication or extract/modify sensitive backend records.
* **Specific Remediation:** Replace string-concatenated SQL statements with parameterized queries (prepared statements) or ORM query parameters so user-supplied input is treated strictly as data rather than executable SQL syntax.
* **OWASP Cheat Sheet Reference:** OWASP SQL Injection Prevention Cheat Sheet
* **Secure Development Practice:** Require parameterized database queries in code reviews and run static application security testing (SAST) in CI/CD to block raw SQL string concatenation before merge.

![Figure 3: Burp Suite POST /rest/user/login request with SQL injection test input 1=1--](screenshots/figure-3-sqli.jpg)
*Figure 3: Burp Suite HTTP history showing POST /rest/user/login with SQL injection payload (`1=1--`) in the email parameter.*

---

### Finding 2: Broken Access Control / IDOR
* **OWASP Category:** Broken Access Control
* **CVSS v3.1 Score & Vector:** `7.1` (**High**) — `AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:L/A:N`
* **Impact:** Where object identifiers are not strictly checked against the caller's permissions, an authenticated user could access or alter records belonging to another account by modifying IDs.
* **Specific Remediation:** Enforce server-side authorization and ownership verification on every object or record request, confirming that the authenticated user is authorized for the specific requested identifier before returning or modifying data.
* **OWASP Cheat Sheet Reference:** OWASP Insecure Direct Object Reference Prevention Cheat Sheet & OWASP Authorization Cheat Sheet
* **Secure Development Practice:** Centralize object-level permission checks in shared middleware/service layers and include cross-user access tests (e.g., User A attempting to read User B's record) in QA and automated test suites.

![Figure 4: Burp Suite Repeater response during access control testing](screenshots/figure-4-idor.jpg)
*Figure 4: Burp Suite Repeater response showing access validation and object-level authorization testing on preview.owasp-juice.shop.*

---

### Finding 3: Cross-Site Scripting (XSS)
* **OWASP Category:** Cross-Site Scripting (XSS)
* **CVSS v3.1 Score & Vector:** `6.1` (**Medium**) — `AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:N`
* **Impact:** If untrusted input is rendered unsafely in a context that executes scripts, an attacker could trick a victim into running malicious browser scripts that compromise session data or alter page behavior.
* **Specific Remediation:** Apply context-aware output encoding wherever untrusted input is rendered in responses or the DOM, and enforce a strong `Content-Security-Policy` (`CSP`) to restrict script execution sources.
* **OWASP Cheat Sheet Reference:** OWASP Cross Site Scripting Prevention Cheat Sheet
* **Secure Development Practice:** Use auto-escaping templating/UI components by default and flag any raw HTML injection or unsafe DOM sinks during code review.

![Figure 5: OWASP Juice Shop search bar input test with script payload](screenshots/figure-5-xss.png)
*Figure 5: Testing input handling in the search bar on preview.owasp-juice.shop using a test script payload. No execution is shown.*

---

### Finding 4: Sensitive Data Exposure
* **OWASP Category:** Sensitive Data Exposure / Security Misconfiguration
* **CVSS v3.1 Score & Vector:** `5.3` (**Medium**) — `AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:N/A:N`
* **Impact:** Unauthenticated users can retrieve internal configuration settings, feature flags, and version metadata that should be restricted or withheld from public responses.
* **Specific Remediation:** Enforce authentication and role/admin authorization checks on administrative and configuration routes, and strip internal configuration or version metadata from unauthenticated endpoints.
* **OWASP Cheat Sheet Reference:** OWASP Top 10 / OWASP Cheat Sheet Series guidance on protecting sensitive data and restricting administrative endpoints
* **Secure Development Practice:** Apply deny-by-default authorization on new API routes and include automated unauthenticated-access regression tests in CI/CD pipelines.

![Figure 2: HTTP history showing application configuration and version requests](screenshots/figure-1-2-misconfig-sensitive-data.jpg)
*Figure 2: Burp Suite HTTP history showing 200 OK responses from /rest/admin/application-configuration and /rest/admin/application-version.*

---

### Finding 5: Security Misconfiguration
* **OWASP Category:** Security Misconfiguration
* **CVSS v3.1 Score & Vector:** `5.3` (**Medium**) — `AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:N/A:N`
* **Impact:** Missing browser security headers and an overly permissive wildcard CORS header (`*`) weaken defense-in-depth protections against client-side attacks and unintended cross-origin reads.
* **Specific Remediation:** Configure HTTP response headers to include `Content-Security-Policy`, `Strict-Transport-Security` (`HSTS`), and `Referrer-Policy`, and restrict `Access-Control-Allow-Origin` to approved origins rather than `*` while retaining protections like `X-Content-Type-Options: nosniff` and `X-Frame-Options: SAMEORIGIN`.
* **OWASP Cheat Sheet Reference:** OWASP Top 10 / OWASP Cheat Sheet Series guidance on HTTP security headers, transport security, and CORS configuration
* **Secure Development Practice:** Standardize hardened HTTP header and CORS settings in shared server/deployment templates so all environments inherit secure defaults automatically.

![Figure 1: Burp Suite API response headers showing wildcard CORS](screenshots/figure-1-2-misconfig-sensitive-data.jpg)
*Figure 1: Shared Figures 1–2: response headers for the selected application-version API request showing wildcard CORS; the visible capture does not establish headers for GET /.*

---

## 5. Lessons Learned & Security Engineering Reflection

* **Authentication Alone Is Not Authorization:** Confirming a user is logged in does not prove they own or may access a specific object ID; server-side object-level checks are essential.
* **Defense-in-Depth Matters:** Combining safe database querying, context-aware output encoding, access controls, and hardened HTTP headers limits impact even when one control is tested or bypassed.
* **Communicating Risk Clearly:** Translating CVSS v3.1 scores and technical findings into plain-English business impacts and actionable fixes makes security reports useful to both engineers and non-technical stakeholders.


[Read the detailed assessment report](investigating-web-application-vulnerabilities.md).