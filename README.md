# citizen_registry
argao citizen registry
1. System Overview & Architecture

Recommend a tech stack (backend, frontend, database engine, hosting) suitable for a government/civic-scale system, with justification.

Provide a high-level architecture diagram (described in text/ASCII or component list) showing client browsers (PC & mobile), API layer, application server, database, authentication services, and any storage for biometrics/documents.

Explain how the system remains accessible online via responsive web design for both PC and mobile browsers.

2. Database Design (most detailed section)

Provide a full relational schema (or justified hybrid) for citizen registration, including tables for: citizens/persons, addresses, contact info, identity documents, civil status/marital status, guardians/next of kin, registration requests, status update requests, audit logs, and user accounts.

For each table, list every column with data type, constraints (PK/FK/NOT NULL/UNIQUE), and purpose.

Include an ER diagram description showing relationships and cardinality.

Explain indexing strategy, normalization decisions, and how to handle versioning/history of citizen records.

Address data privacy: how to store sensitive fields (PII, biometric templates) with encryption at rest and field-level encryption.

Recommend backup, replication, and archival strategy.

3. Profile Registration Module

Detail the citizen self-registration workflow step by step (data capture, validation, document upload, consent, submission).

Provide the form field list and validation rules (formats, required fields, duplicate detection).

Specify how uploaded documents and biometrics (photo, fingerprint template) are captured, stored, and linked.

Explain how new registrations enter a "Pending" state awaiting admin approval.

4. Online Status Update Requests Module

Describe how a registered citizen can log in and request changes (e.g., address change, marital status, name correction, death notification).

Provide the workflow: request submission, supporting documents, review queue, admin approval/rejection, and notification.

Include the schema/fields for tracking requests and their approval history.

5. Administrator Functions

Describe the admin dashboard and its capabilities: reviewing/approving/rejecting pending registrations, managing status update requests, searching citizen records, managing user accounts and roles.

Define a role-based access control (RBAC) model with roles (e.g., Super Admin, Registrar, Verifier, Auditor) and permissions matrix.

Explain approval workflows, maker-checker (dual control), and how audit trails are recorded for every admin action.

6. Authentication & Login (multiple methods)

Design a login page supporting: (a) username/email + password, (b) biometric login (WebAuthn/FIDO2 fingerprint/face on device), (c) optional OTP/2FA via SMS or authenticator app, and (d) government digital ID/SSO integration.

Explain the authentication architecture (e.g., OAuth2/OIDC, JWT sessions), password hashing (Argon2/bcrypt), account lockout, rate limiting, and secure session management.

Describe biometric enrollment vs. biometric login (device-based WebAuthn vs. server-stored templates) and the privacy/security implications of each.

Include password reset and account recovery flows.

7. Security, Privacy & Compliance

List required security controls: TLS, encryption at rest, input validation, CSRF/XSS/SQLi protections, audit logging, least privilege, secrets management.

Address compliance considerations (e.g., GDPR-style data protection, consent management, data retention, right to access/correction).

Recommend penetration testing and monitoring practices.

8. API Design

Provide a representative REST (or GraphQL) API endpoint list for registration, login/auth, status update requests, and admin approvals, with sample request/response payloads for key endpoints.

9. Deployment & Operations

Recommend deployment approach (cloud vs. on-prem), CI/CD, environment separation, scalability, and uptime considerations.

Include a suggested phased rollout/milestone plan.

10. Deliverables format

Use clear headings, tables for schema definitions and permission matrices, numbered workflows, and code-block examples where helpful (SQL DDL for key tables, sample API JSON).

Be exhaustive and implementation-oriented — assume the reader is a development team ready to build. Flag any assumptions you make.
