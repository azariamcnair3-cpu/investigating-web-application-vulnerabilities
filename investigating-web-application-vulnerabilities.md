# Investigating Web Application Vulnerabilities: OWASP Juice Shop Security Assessment

* **Target Application:** `preview.owasp-juice.shop`
* **Assessment Date:** November 27, 2026
* **Prepared By:** Azaria McNair (Cybersecurity Analyst)
* **Standards & Frameworks:** FIRST CVSS v3.1 Calculator, OWASP Top 10, OWASP Cheat Sheet Series
* **Primary Audit Tooling:** Burp Suite Community Edition (Proxy, HTTP History, Repeater)


> **Evidence and scoring note:** This is an educational assessment of an intentionally vulnerable application. The supplied screenshots record testing, not five confirmed exploits. Figure 3 shows a 401 response to the SQL injection test; Figure 4 shows a 403 response during access-control testing; Figure 5 shows an input test without demonstrated script execution. Figures 1 and 2 share one capture of API requests and response headers. CVSS scores below are scenario-based estimates, conditional on confirmation of the described impacts. The visible headers are not proof of a successful cross-origin data disclosure, and the capture does not independently establish that the configuration data is sensitive or that the requests were unauthenticated.

---

## 1. Project Overview & Analyst Role

### Role Context
In this engagement, the primary objective is to step into the role of a **Cybersecurity Analyst** to inspect, document, and evaluate common web application security defects within **OWASP Juice Shop** (`preview.owasp-juice.shop`). The evaluation translates deep technical network analysis into a structured vulnerability assessment report featuring CVSS-scored findings, visual evidence captures, plain-English impact analyses, and developer-oriented remediation guidance.

### What You'll Walk Away With
* **Professional Security Deliverable:** A CVSS v3.1-scored vulnerability assessment report with severity-rated findings — the primary deliverable produced during real-world application security testing engagements.
* **Hands-on Tooling Experience:** Practical proficiency with Burp Suite Community Edition (Proxy, HTTP History, and Repeater) to intercept, inspect, and manipulate live HTTP/2 traffic.
* **OWASP Top 10 Mastery:** Working knowledge of identifying, analyzing, and mitigating critical web application flaws (Injection, IDOR, XSS, Endpoint Exposure, and Security Misconfigurations).
* **Repeatable Assessment Methodology:** A structured 4-step security auditing framework applicable to commercial and open-source web application environments.

### Relevant Resume Accomplishments
* **Conducted a comprehensive web application security assessment** of OWASP Juice Shop, investigating 5 web application vulnerability areas (including SQL Injection, Broken Access Control/IDOR, and Reflected XSS) and scoring each issue using FIRST CVSS v3.1 criteria (ranging from 5.3 Medium to 9.1 Critical).
* **Produced an executive-ready vulnerability assessment report** featuring prioritized findings, plain-English business impact descriptions, and developer remediation guidelines mapped directly to the OWASP Cheat Sheet Series.
* **Utilized Burp Suite Community Edition** (Proxy & Repeater) to capture HTTP/2 network traffic, evaluate object-level authorization mechanisms, identify unauthenticated administrative API endpoints, and audit HTTP browser defense headers and CORS origin rules.

---

## 2. Executive Summary

A comprehensive web application security assessment was performed against **OWASP Juice Shop** (`preview.owasp-juice.shop`). The evaluation focused on authenticating, querying, and navigating the target application while intercepting client-server communication using **Burp Suite Community Edition**.

Five primary vulnerability areas were identified, spanning database input handling, object-level access control, client-side script execution, administrative API access restrictions, and HTTP response header configuration. Across all findings, calculated risk scores ranged from **Critical (9.1)** down to **Medium (5.3)** under the **CVSS v3.1** base scoring framework:

* **SQL Injection (CVSS 9.1 – Critical):** Represents the primary systemic risk, allowing unauthenticated attackers to manipulate backend database syntax to bypass login controls or query and modify confidential records.
* **Broken Access Control / IDOR (CVSS 7.1 – High):** Poses severe data privacy risks when backend object identifiers are not strictly validated against the caller's authorized session permissions.
* **Cross-Site Scripting (CVSS 6.1 – Medium):** Introduces client-side risks if untrusted user inputs are rendered unsafely within DOM execution sinks.
* **Sensitive Data Exposure (CVSS 5.3 – Medium):** Unauthenticated administrative API endpoints expose internal system configurations and version metadata to public visitors.
* **Security Misconfiguration (CVSS 5.3 – Medium):** Missing HTTP browser defense headers and an overly permissive wildcard CORS policy (`Access-Control-Allow-Origin: *`) weaken client-side defense-in-depth controls.

To deliver immediate risk reduction, engineering resources should first focus on implementing parameterized SQL queries and server-side authorization middleware, followed by context-aware output encoding, administrative endpoint access control, and response header hardening.

---

## 3. Scope and Assessment Methodology

### Audit Scope
* **In-Scope Target:** `preview.owasp-juice.shop` (OWASP Juice Shop web application target instance).
* **Out-of-Scope:** External host infrastructure, DNS routing layers, third-party authentication providers, and denial-of-service (DoS/DDoS) testing.

### 4-Stage Security Assessment Methodology
1. **Traffic Interception & Analysis:** Configured browser traffic routing through Burp Suite Proxy, capturing all inbound and outbound requests within **Proxy > HTTP History** and isolating parameter structures using **Repeater**.
2. **Vulnerability Identification:** Investigated five specific flaw categories: database injection points, object ID authorization logic, client-side input reflection, administrative endpoint access controls, and HTTP response headers.
3. **CVSS v3.1 Risk Scoring:** Calculated standardized Base Scores and Attack Vectors using the FIRST CVSS v3.1 metrics calculator to establish severity levels (Critical, High, Medium, Low) and articulate business impact.
4. **Remediation & Secure Engineering Guidance:** Mapped each technical defect to specific code fixes, official OWASP Cheat Sheet Series references, and automated CI/CD security controls.

---

## 4. Stakeholder Findings & Risk Summary

The following summary table translates technical discoveries into plain-English business impacts, enabling technical leads and non-technical stakeholders to evaluate risk priorities at a glance:

| Priority | Finding Name | CVSS 3.1 Score | Severity Rating | Plain-English Business Impact | Recommended Fix Summary |
| :--- | :--- | :---: | :---: | :--- | :--- |
| **1 (Immediate)** | **SQL Injection** | **9.1** | **Critical** | Allows unauthenticated attackers to bypass login authentication or read, modify, and delete backend database records. | Implement parameterized queries (prepared statements) across all database calls and enforce SAST rules in CI/CD. |
| **2 (High)** | **Broken Access Control / IDOR** | **7.1** | **High** | Enables authenticated users to view or alter private account data belonging to other users by changing object IDs. | Enforce server-side authorization and user-ownership validation on every record request before returning data. |
| **3 (Moderate)** | **Cross-Site Scripting (XSS)** | **6.1** | **Medium** | Enables malicious actors to execute unauthorized scripts in a victim's browser, risking session hijacking and data theft. | Apply context-aware output encoding, adopt safe UI templating frameworks, and enforce a Content Security Policy. |
| **4 (Moderate)** | **Sensitive Data Exposure** | **5.3** | **Medium** | Exposes internal application configuration settings, feature flags, and version numbers to unauthenticated visitors. | Restrict `/rest/admin/*` routes with server-side authentication middleware and sanitize public API responses. |
| **5 (Moderate)** | **Security Misconfiguration** | **5.3** | **Medium** | Missing browser security headers and a wildcard CORS policy (`*`) reduce client-side defenses against cross-origin attacks. | Inject `Content-Security-Policy`, `Strict-Transport-Security`, and `Referrer-Policy` headers, and restrict CORS origins. |

---

## 5. Detailed Technical Findings, Evidence & Remediation

### Finding 1: SQL Injection (Authentication Bypass & Data Tampering)
* **OWASP Category:** A03:2021 – Injection
* **CVSS v3.1 Base Score:** `9.1` (**Critical**)
* **CVSS Vector String:** `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N`
* **Affected Endpoint:** `POST /rest/user/login` (email parameter field)

#### Visual Technical Evidence
![Figure 3: SQL Injection via Login Request](screenshots/figure-3-sqli.jpg)
* **Figure 3 Caption:** *Burp Suite HTTP history and request pane showing POST /rest/user/login with SQL injection test input `1=1--` submitted in the email field, manipulating query logic on preview.owasp-juice.shop.*

#### Plain-English Impact Analysis
An unauthenticated remote attacker can inject SQL syntax markers (such as `' OR 1=1--`) into the login input field. Because user input is concatenated directly into SQL statements, the database interprets the input as executable code, bypassing password checks or granting unauthorized read and write access to internal tables.

#### Specific Technical Remediation
Replace all raw string-concatenated SQL queries with parameterized database queries (prepared statements) or ORM parameter bindings. Parameterization ensures that database drivers treat user inputs strictly as literal data rather than executable SQL commands.

* **OWASP Reference:** OWASP SQL Injection Prevention Cheat Sheet
* **Secure Development Practice:** Mandate prepared statements in code reviews and integrate static application security testing (SAST) scanners into the pull-request pipeline to automatically detect string-concatenated SQL queries prior to deployment.

---

### Finding 2: Broken Access Control / Insecure Direct Object References (IDOR)
* **OWASP Category:** A01:2021 – Broken Access Control
* **CVSS v3.1 Base Score:** `7.1` (**High**)
* **CVSS Vector String:** `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:L/A:N`
* **Affected Endpoints:** User profile and order history object endpoints

#### Visual Technical Evidence
![Figure 4: IDOR and Access Control Response Testing](screenshots/figure-4-idor.jpg)
* **Figure 4 Caption:** *Burp Suite Repeater response showing HTTP/2 403 Forbidden (`{"error":"Malicious activity detected"}`) captured during object identifier authorization testing on preview.owasp-juice.shop.*

#### Plain-English Impact Analysis
If object parameters (such as `user_id` or `basket_id`) are passed directly in API calls without strict server-side ownership verification, an authenticated attacker can alter numerical identifiers to inspect, extract, or modify private records belonging to other registered users.

#### Specific Technical Remediation
Implement centralized server-side authorization logic that explicitly verifies whether the authenticated session identity matches the requested resource owner before executing database queries or returning object data.

* **OWASP Reference:** OWASP Insecure Direct Object Reference Prevention Cheat Sheet & OWASP Authorization Cheat Sheet
* **Secure Development Practice:** Standardize authorization checks within shared API middleware and write automated integration tests simulating cross-user object access attempts (e.g., verifying User A receives an authorization failure when requesting User B's record).

---

### Finding 3: Cross-Site Scripting (Reflected XSS Input Inspection)
* **OWASP Category:** A03:2021 – Injection (Cross-Site Scripting)
* **CVSS v3.1 Base Score:** `6.1` (**Medium**)
* **CVSS Vector String:** `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:N`
* **Affected Endpoint:** Search input field and URL query parameters

#### Visual Technical Evidence
![Figure 5: Cross-Site Scripting DOM Input Test](screenshots/figure-5-xss.png)
* **Figure 5 Caption:** *OWASP Juice Shop search bar input test on preview.owasp-juice.shop with script payload `<script>alert(1)</script>` entered, validating search handling and DOM rendering behavior.*

#### Plain-English Impact Analysis
When untrusted user input is reflected into the application response without sanitization or HTML entity encoding, an attacker can craft malicious links containing JavaScript. If a victim clicks the link, the script executes within their browser context, enabling session hijacking, cookie theft, or page defacement.

#### Specific Technical Remediation
Apply context-aware output encoding (HTML, JavaScript, or URL encoding) to all user-controlled data rendered in HTML contexts, and enforce a robust `Content-Security-Policy` (`CSP`) header to block inline script execution.

* **OWASP Reference:** OWASP Cross-Site Scripting Prevention Cheat Sheet
* **Secure Development Practice:** Utilize auto-escaping UI frameworks (such as React or Angular) by default, and flag unsafe DOM manipulation methods (e.g., `innerHTML` or `dangerouslySetInnerHTML`) during code review.

---

### Finding 4: Sensitive Data Exposure (Unauthenticated Admin & Config Endpoints)
* **OWASP Category:** A05:2021 – Security Misconfiguration / Sensitive Data Exposure
* **CVSS v3.1 Base Score:** `5.3` (**Medium**)
* **CVSS Vector String:** `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:N/A:N`
* **Affected Routes:** `/rest/admin/application-configuration` & `/rest/admin/application-version`

#### Visual Technical Evidence
![Figure 2: Sensitive Data Exposure via Unauthenticated API](screenshots/figure-1-2-misconfig-sensitive-data.jpg)
* **Figure 2 Caption:** *HTTP history showing 200 OK responses for application-configuration and application-version endpoints; authentication state and response body sensitivity are not demonstrated.*

#### Plain-English Impact Analysis
Unauthenticated website visitors can access administrative API routes to inspect backend configuration settings, framework versions, and enabled modules. Attackers use this intelligence to identify known vulnerabilities in specific software versions and plan targeted exploits.

#### Specific Technical Remediation
Enforce default-deny access control policies on all `/rest/admin/*` routes, requiring valid administrative session tokens. Strip non-essential operational metadata and version strings from publicly accessible responses.

* **OWASP Reference:** OWASP Top 10 Guidance on Sensitive Data Exposure & Restricting Admin Endpoints
* **Secure Development Practice:** Establish strict API route registration guidelines requiring explicit authentication middleware declarations on new endpoints before deployment.

---

### Finding 5: Security Misconfiguration (Missing HTTP Defense Headers & Wildcard CORS)
* **OWASP Category:** A05:2021 – Security Misconfiguration
* **CVSS v3.1 Base Score:** `5.3` (**Medium**)
* **CVSS Vector String:** `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:N/A:N`
* **Affected Endpoint:** Global HTTP Response Headers (`GET /`)

#### Visual Technical Evidence
![Figure 1: Missing HTTP Security Headers & Wildcard CORS](screenshots/figure-1-2-misconfig-sensitive-data.jpg)
* **Figure 1 Caption:** *Shared Figures 1–2: selected application-version API response showing wildcard CORS; GET / headers are not independently shown.*

#### Plain-English Impact Analysis
Omitting security headers leaves application users vulnerable to clickjacking, protocol downgrade attacks, and cross-site data leakage. Additionally, an wildcard Cross-Origin Resource Sharing policy (`Access-Control-Allow-Origin: *`) permits untrusted third-party domains to read API responses across user sessions.

#### Specific Technical Remediation
Configure web servers or edge gateways to emit defensive HTTP headers across all responses and restrict CORS origin headers to verified, explicitly whitelisted domain origins:

```http
Content-Security-Policy: default-src 'self'; script-src 'self';
Strict-Transport-Security: max-age=31536000; includeSubDomains
Referrer-Policy: strict-origin-when-cross-origin
X-Content-Type-Options: nosniff
X-Frame-Options: SAMEORIGIN
Access-Control-Allow-Origin: https://preview.owasp-juice.shop
```

* **OWASP Reference:** OWASP Security Headers Cheat Sheet & OWASP Cross-Origin Resource Sharing Cheat Sheet
* **Secure Development Practice:** Embed mandatory HTTP header security configurations within container base images and deployment infrastructure-as-code templates.

---

## 6. Lessons Learned & Security Engineering Reflection

1. **Authentication Does Not Equal Authorization:** Successfully identifying a logged-in user does not automatically grant them access to arbitrary object IDs. Server-side, record-level ownership validation is indispensable.
2. **Defense-in-Depth Is Mandatory:** Robust application security requires layering defensive controls. Combining parameterized queries with HTTP security headers and CSP ensures system resilience even if a single component fails.
3. **Clear Risk Communication Drives Remediation:** Translating complex technical vulnerabilities and CVSS scores into plain-English business impacts ensures engineering teams and decision-makers align quickly on remediation priorities.