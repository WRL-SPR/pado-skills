---
name: privacy-check
description: Check code that handles personal data for collection, consent, storage, logging, transfer and deletion problems. Use for "privacy review", "is this PII handled safely", "개인정보 점검해 줘", or when code stores names, phone numbers, ID, account or card numbers.
---

# Privacy check

Write in the user's language. **This is not legal advice.** Say which law you checked against. If the service has users in Korea, read [references/korea.md](references/korea.md). There is no reference file for other jurisdictions, so say their legal requirements were not verified.

## 1. Find the data

Search code, schemas, log formats and API responses: government ID numbers, contact details, financial numbers, health and other sensitive fields, precise location.

## 2. Check

- **Collect**: only what the feature needs. Consent where required, sensitive data and marketing separately.
- **Store**: ID, financial and biometric data encrypted. Passwords with a slow one-way hash (bcrypt, scrypt, Argon2).
- **Expose**: no personal data in logs, error trackers or whole-model API responses. Mask in lists.
- **Send**: analytics, SMS and other third parties get only what they need. Note data leaving the country.
- **Access and delete**: permission checks and access logs on admin screens and exports. Account deletion really deletes; a status flag does not.

## 3. Report

Most urgent first. Each problem has the location, what data goes where, and the fix. Put what code cannot show (consent screens, disk encryption, privacy policy) in a separate "to confirm" list.
