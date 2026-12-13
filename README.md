# 💻 Identity & Access Management Portfolio

Okta engineering · Authentication and federation · Application security

---

<table>
<tr>
<td width="62%" valign="top">
<h2>Hi, I'm Tre 👋</h2>
<p><strong>Senior Security Engineer | Identity and Access Management</strong></p>
<p>I focus on Okta engineering, authentication, application access, platform operations, and troubleshooting.</p>
<a href="#featured-projects">View projects ↓</a> · <a href="https://www.linkedin.com/in/trevisdean/">Contact me ↗</a>
</td>
<td valign="top">
<h3>At a glance</h3>
<p><strong>Focus</strong><br>Secure access and dependable federation</p>
<p><strong>Projects</strong><br>Solution designs and lab plans for phishing resistance and application session security</p>
</td>
</tr>
</table>

## Technical stack

`Okta`　`SAML`　`OIDC`　`OAuth 2.0`　`PKCE`　`FIDO2 / WebAuthn`

## Featured projects

<table>
<tr>
<td width="50%" valign="top">
<h3><a href="https://github.com/TechwithTre/Okta-MFA-SSO">Okta SSO &amp; MFA</a></h3>
<p>Consistent application access with practical sign-in controls. Centralize SSO, scope assignments, validate MFA policies, and test provisioning/deprovisioning separately.</p>
<p><code>onboarding</code> <code>policy evaluation</code> <code>lifecycle controls</code> <code>rollback planning</code></p>
<a href="https://github.com/TechwithTre/Okta-MFA-SSO#validation-matrix">View test plan →</a>
</td>
<td width="50%" valign="top">
<h3><a href="https://github.com/TechwithTre/ID-Federation-SSO">Identity Federation &amp; SSO</a></h3>
<p>Diagnose access outages through explicit trust configuration: issuer, audience, endpoints, certificates, attributes, and request correlation. Separate SAML federation, OIDC sign-in, and service authorization.</p>
<p><code>SAML trust</code> <code>OIDC flows</code> <code>certificate dependencies</code> <code>troubleshooting</code></p>
<a href="https://github.com/TechwithTre/ID-Federation-SSO#validation-matrix">View test plan →</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3><a href="https://github.com/TechwithTre/Passwordless-Auth">Passwordless Authentication</a></h3>
<p>Reduce credential-phishing exposure while preserving usable enrollment and recovery. Evaluate FIDO2/WebAuthn, user verification, lost-device recovery, and enrollment controls against application assurance needs.</p>
<p><code>WebAuthn</code> <code>recovery paths</code> <code>authentication assurance</code> <code>passwordless vs. phishing resistance</code></p>
<a href="https://github.com/TechwithTre/Passwordless-Auth#validation-matrix">View test plan →</a>
</td>
<td width="50%" valign="top">
<h3><a href="https://github.com/TechwithTre/OAuth2-OpenID-Connect">OAuth 2.0 &amp; OpenID Connect</a></h3>
<p>Protect sign-in and token handling across client, identity provider, and API boundaries. Use Authorization Code with PKCE through maintained libraries; test invalid redirects, expired tokens, and incorrect audiences.</p>
<p><code>OAuth 2.0</code> <code>OIDC</code> <code>PKCE</code> <code>token validation</code> <code>negative testing</code></p>
<a href="https://github.com/TechwithTre/OAuth2-OpenID-Connect#validation-matrix">View test plan →</a>
</td>
</tr>
</table>

## Project documentation

<details>
<summary><strong>Project evidence and validation</strong></summary>

These repositories currently contain solution designs and lab plans. Production deployments and measured business outcomes are not claimed.

| Project | Available | Evidence to add |
|---|---|---|
| Okta SSO & MFA | Engineering approach and validation criteria | Implementation scripts and observed results |
| Federation & SSO | Protocol notes and failure scenarios | Reproducible configuration and captured results |
| Passwordless | Design approach and acceptance criteria | Tenant configuration and enrollment/recovery tests |
| OAuth 2.0 & OIDC | Security design and test cases | Runnable application and execution results |

Each implemented lab should include reproducible configuration, positive and negative test results, troubleshooting notes, and rollback or cleanup steps. Business benefits remain objectives until results support them.

</details>

<details>
<summary><strong>How the projects connect</strong></summary>

```mermaid
flowchart LR
    U[Workforce user] --> A[Authentication and MFA]
    A --> F[Federation and application sign-in]
    F --> B[Business application]
    B --> T[API authorization and token validation]
    R[Enrollment and recovery controls] --> A
```

*Conceptual relationship between project topics, not a deployed architecture.*

</details>

## 📲 Connect

[LinkedIn](https://www.linkedin.com/in/trevisdean/) · Open to relevant IAM engineering roles and project conversations
