# SmartBudget — Privacy Policy

_Last updated: December 15, 2026_

This Privacy Policy describes how SmartBudget ("we", "us", or "our") collects,
uses and shares information when you use our mobile application ("App").

---

## 1. Data We Collect

When you use SmartBudget we may collect:

- **Account information**: email address and display name provided at sign-up.
- **Financial data**: accounts, categories, and transactions you create inside
  the App. All financial data is stored per family and is never shared across
  families.
- **Device identifiers**: anonymous installation IDs used for crash reporting
  (see Third Parties below).
- **Usage and crash data**: stack traces and diagnostic events sent to Sentry
  when the App encounters an unexpected error.

We do **not** collect:

- Real bank account numbers, card numbers, or any credentials for external
  financial institutions.
- Location data.
- Contact lists or photos.

---

## 2. How We Use Your Data

We use the data we collect to:

- Provide and maintain the App's core functionality (accounts, transactions,
  family sharing).
- Authenticate you and protect your family's data from unauthorised access.
- Diagnose crashes and improve App stability via anonymised error reports.
- Respond to support requests you initiate.

We do **not** sell, rent, or trade your personal or financial data to any third
party for marketing purposes.

---

## 3. Third Parties

SmartBudget relies on the following third-party services. Each operates under
its own privacy policy and data-processing terms:

| Service | Purpose | Privacy policy |
|---------|---------|----------------|
| **Supabase** | Stores user accounts, authentication, and encrypted financial data | https://supabase.com/privacy |
| **Sentry** | Crash reporting and error diagnostics (anonymised stack traces) | https://sentry.io/privacy/ |
| **Expo (EAS)** | App build, distribution and over-the-air updates | https://expo.dev/privacy |
| **Yahoo Finance** | Stock prices for investment portfolios. Only ticker symbols are sent, no personal data | https://legal.yahoo.com/us/en/yahoo/privacy/index.html |
| **CoinGecko** | Crypto prices for investment portfolios. Only coin identifiers are sent, no personal data | https://www.coingecko.com/en/privacy |
| **Frankfurter (ECB rates)** | Currency exchange rates. Only currency codes and dates are sent, no personal data | https://www.frankfurter.app |

No other third-party analytics, advertising, or tracking SDKs are included in
the App.

---

## 4. Data Storage and Security

- All data is stored on Supabase infrastructure (AWS, EU region available).
- Data is transmitted over HTTPS/TLS.
- Row-Level Security (RLS) policies enforce that each family's data is
  accessible only to that family's authenticated members.
- Financial data is encrypted on your device (AES-256-GCM) with a per-family
  key before it is uploaded, and signed (HMAC-SHA256). The key is stored in
  each member's device keychain; our servers only store encrypted payloads.
- Passwords are managed by Supabase Authentication and are never stored in
  plain text by us.
- A local SQLite database on the device provides offline access; it contains
  only the authenticated user's family data.

Despite these measures, no system is 100% secure. We encourage you to use a
strong, unique password and to sign out of shared devices.

---

## 5. Data Retention

- Your account and financial data are retained for as long as your account is
  active.
- You can ask us to delete your account and all associated data at any time by
  emailing **manuelbsan@gmail.com** from the address linked to your account.
- Crash reports in Sentry are retained according to Sentry's free-tier
  retention policy (90 days by default).
- When you delete your account, we will remove or anonymise your personal data
  within 30 days, subject to any legal retention requirements.

---

## 6. Your Rights (GDPR)

Depending on your jurisdiction you may have the right to:

- **Access**: request a copy of the personal data we hold about you.
- **Rectification**: ask us to correct inaccurate data.
- **Erasure**: ask us to delete your personal data ("right to be forgotten").
- **Portability**: receive your data in a machine-readable format (the App
  includes a CSV/ZIP export feature for this purpose).
- **Objection**: object to certain types of processing.

To exercise any of these rights, contact us at:
**manuelbsan@gmail.com**

---

## 7. Children's Privacy

SmartBudget is not directed at children under 13 (or under 16 in the EU). We
do not knowingly collect personal data from children. If you believe a child
has provided us with personal data, please contact us so we can delete it.

---

## 8. Changes to This Policy

We may update this Privacy Policy from time to time. When we do, we will
revise the "Last updated" date at the top and, where appropriate, notify you
via the App. Continued use of the App after changes are posted constitutes
acceptance of the updated policy.

---

## 9. Contact

If you have questions about this Privacy Policy, please contact us at:

**manuelbsan@gmail.com**
