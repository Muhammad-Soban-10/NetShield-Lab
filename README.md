# NetShield Lab

**Network Security · Semester project**  
COMSATS University Islamabad · Department of Computer Science · 17 May 2026

We studied how a web application and its Linux host handle user input, uploaded files and access permissions in a controlled university lab. We documented six findings and ranked them by potential impact.

**Project team** · [Muhammad Soban](https://github.com/Muhammad-Soban-10) and Maaz Amin Ansari

[Read the one-page brief](NetShield-Lab.pdf) · [Review the remediation checklist](CHECKLIST.md)

## Findings

We rated **3 findings critical**, **2 high** and **1 medium**. The three critical findings show why application controls and host permissions belong in the same review. Even when an application accepts unsafe input, limiting its operating system privileges can reduce the impact.

| Team rating | Finding | Impact and recommended control |
| --- | --- | --- |
| Critical | Command injection | User input could affect commands run by the application. Replace shell calls with purpose-built library functions. |
| Critical | Unrestricted uploads | The server could process an unsafe file. Allow only required formats and store uploads outside the web root. |
| Critical | Excess privileges | Misconfigured SUID permissions could grant elevated access. Remove unnecessary privileges and document exceptions. |
| High | File permissions | Broad write permissions put shared files at risk. Limit changes to the service accounts that need them. |
| High | Exposed data | Sensitive records could be read by unintended users. Restrict access to approved roles and protect backups. |
| Medium | Unneeded services | Extra services exposed more of the host. Disable unused services and restrict network access to approved clients. |

## Scope and evidence

This case study covers only the controlled lab. The qualitative ratings come from slide 13 of our semester presentation. Slide 14 outlines the proposed mitigations. The checklist describes what a reviewer would need to verify each fix. Implementation and retesting remain unconfirmed.

## Defensive references

- [OWASP OS command injection prevention](https://cheatsheetseries.owasp.org/cheatsheets/OS_Command_Injection_Defense_Cheat_Sheet.html)
- [OWASP File upload](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html)
- [OWASP Authorization](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
