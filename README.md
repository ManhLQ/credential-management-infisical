# **Infisical OSS: Strategic Implementation Requirements**

## **1. Brutal Summary**

Build a custom intake tool to bypass the Infisical UI for credential submission.
- **PoC:** A local form to validate that binary files (certs/profiles) can be stored as Base64 and restored to a bit-perfect local file.
- **Production:** A hardened "blind" intake backend (Azure Function) with OIDC authentication, fine-grained RBAC, and automated expiration alerts.
---
## **2. Phase 0: The Local PoC (Validation)**
**Objective:** Prove that binary restoration is 100% reliable.
- **Intake Form Fields:**
    - **Connection:** Infisical URL, Project ID, Client ID/Secret.
    - **Context:** Secret Name, Environment (Dev/Staging/Prod), Path.
    - **Payload:** Binary file picker OR text area.
    - **Metadata:** `expires_at` (ISO format), `contact_role`, `tier`.
- **Storage Logic:**
    1. Read binary $\rightarrow$ **Base64 encode**.
    2. Generate **SHA-256 checksum** of the original binary.
    3. Push to `/api/v4/secrets/{name}` with metadata (filename, checksum, `is_binary: true`).
- **Restoration Logic (The "Must-Have"):**
    - A script to fetch the secret, decode Base64, verify the checksum against the metadata, and write the file to disk using the original filename.
---
## **3. Phase 1: Production Intake Backend**

**Objective:** Remove sensitive credentials from the user's view.
- **Architecture:** Replace the local form with a **lightweight service** (e.g., **Azure Function**).
- **Secret Cloaking:**
    - The user _never_ sees the Infisical Client Secret.
    - The Azure Function holds the Machine Identity in its own environment (or Azure Key Vault).
    - The intake UI is a "write-only" portal; once submitted, the user cannot see the value again.
- **Validation:** Implement file-size limits (e.g., 10MB) and extension whitelisting.

---
## **4. Phase 2: Centralized Hub & Fine-Grained Authz**

**Objective:** Scale to hundreds of developers with strict security.
- **Identity & Access:**
    - **Authentication:** Integrate with **OIDC / Azure AD** (for the intake tool and developer CLI access).
    - **Authorization (Fine-grained RBAC):** * Permissions defined at the **Project** and **Path** level.
        - Role-based access: `Mobile-Dev` can see `/ios/*` but not `/backend/*`.
- **The Developer Workflow:**
    - Developers use the **Infisical CLI** (`infisical run`) for local work.
    - **No local `.env` files:** Credentials live in-memory and are fetched just-in-time via Machine Identities.
---
## **5. Phase 3: Lifecycle & Governance**

**Objective:** Prevent "Silent Expiration" and ensure auditability.
- **Expiration Notifier:**
    - A scheduled job (Azure Function or Cron) that scans Infisical metadata daily.
    - **Trigger:** If `expires_at` is within <14 days, send alerts to the `contact_role` via Teams/Slack/Email.
- **Audit Logging:**
    - Every fetch/write must be logged to a central SIEM.
    - Infisical’s built-in versioning must be used for instant rollbacks of corrupted or incorrect certs.

---
## **6. Technical Constraints & Success Criteria**

|**Category**|**Requirement**|
|---|---|
|**Integrity**|Binary restoration **must** include a SHA-256 hash check.|
|**Security**|OIDC is mandatory for production; no shared "admin" keys.|
|**Authz**|RBAC must be enforceable at the **folder/path level**.|
|**Storage**|Base64 is the standard for binary transport via JSON API.|
|**Availability**|The system must support High Availability (HA) for 500+ concurrent dev requests.|

