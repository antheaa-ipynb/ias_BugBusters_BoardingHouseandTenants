# ias_BugBusters_BoardingHouseandTenants
# ==================================================================================
# Secure Boarding House & Tenants Access Control System (CS 319 IAS Final Project)
# Bug Busters
# Members : Catangui, Lai Pauline
#           Hernandez, Antoinitte
#           Pacer, Thea Ann
# ===================================================================================



# 1. Overview & One-Sentence Test
"Our system allows for authorized activities by Owners, Caretakers, Accountants, Tenants, and Auditors on tenant profiles, payments and maintenance requests but not unauthorized balance viewing (IDOR), payment approval by oneself, log tampering and all significant activity is traceable back to the person who did it."

- Track: Track B2 (Dedicated Secure Access Control Application in Python + Flet + SQLite)
- Scenario: #9 — Boarding House and Tenants (with Read-Only Auditor role)
- SDG Alignment: SDG 16 (Peace, Justice, and Strong Institutions)

# 2. Folder Structure
```text
ias_BugBusters_BoardingHouseandTenants/
├── README.md
├── requirements.txt
├── .env.example
├── app/
│   ├── __init__.py
│   ├── main.py
│   ├── auth.py
│   ├── rbac.py
│   ├── audit.py
│   ├── crypto.py
│   ├── db.py
│   └── services.py
├── data/
│   ├── schema.sql
│   └── seed_demo.py
├── tests/
│   └── test_authz_matrix.py
├── security/
│   ├── bandit_report.txt
│   └── pip_audit.txt
└── docs/
    ├── rbac_gate_check.md
    ├── security_design.md
    ├── threat_model_and_risks.md
    ├── policy_and_compliance.md
    ├── bia_and_recovery.md
    ├── test_and_pentest_report.md
    ├── dev_log.md
    └── contribution_and_ai_statement.md
```

# 3. Setup & Execution
```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
copy .env.example .env
# Generate IAS_FERNET_KEY and paste into .env
python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
pytest -v
python -m app.main
```

# 4. Roles Summary
- Owner (`owner_admin`): Full CRUD across tenants, payments, maintenance, user administration (`users:manage`), and DRP backups (`system:backup`).
- Caretaker (`care_staff`):Views tenant room assignments with masked phone contacts; manages maintenance tickets; blocked from financial records.
- Accountant (`acct_staff`): Records and approves rent payments subject to Separation of Duties (`recorded_by != approved_by`).
- Auditor (`sys_auditor`): Read-only access to operational records and tamper-evident HMAC audit logs (`audit:read`).
- Tenant (`tenant_claire`, `tenant_marco`): Views own profile/balance (`tenants:read_own`, `payments:read_own`) and submits own maintenance tickets.

# 5. Limitations & Sources
- Single-node desktop deployment using local SQLite; multi-branch concurrency would require PostgreSQL and TLS transport.
- Built using Python 3.14, Flet, `bcrypt`, `PyJWT`, and `cryptography.fernet`.
