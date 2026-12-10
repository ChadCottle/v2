  PR run (Lab 4.3)
     │  produces evidence files
     ▼
  bundle into one tar.gz  ─▶  hash it (SHA-256)
     │
     ▼
  cosign sign-blob (keyless, via GitHub OIDC)
     │   Fulcio issues a short-lived cert
     │   Rekor logs the signature + timestamp
     ▼
  upload bundle + .sha256 + .sig.bundle + receipt.json
     to s3://VAULT/runs/<run_id>/   (Object Lock applies retention)
     │
     ▼
  auditor runs verify-evidence.sh <run_id>:
     ├── recompute SHA-256 matches          → integrity
     ├── cosign verify-blob succeeds         → authenticity + timeliness
     └── retention not expired               → preservation
     → "CHAIN INTACT"
