# Privacy Policy — M Ledger

**Last updated: 27 August 2026**

M Ledger ("the app") is a personal finance tool designed to help you track mobile money and bank transactions across Kenya, Tanzania, and Uganda. We take your privacy seriously and follow a "privacy-by-design" approach where your data stays on your device by default.

## 1. Data Collection and Usage

### SMS Data
The app requests permission to read and receive SMS messages to detect transaction notifications from supported providers (M-Pesa, Airtel Money, MTN MoMo, Mixx, HaloPesa). 
- **Parsing:** We only extract relevant transaction details (amount, date, reference, merchant/sender name).
- **Scope:** The app does not read personal messages or SMS from unrelated senders.

### Manual Entries
Any cash or bank transactions you enter manually are stored locally in the app's private database.

### Google Account Information
If you opt-in to the Google Drive backup feature, the app accesses your Google email address solely for authentication purposes.

## 2. Data Storage and Portability

- **Local Storage:** All transaction data lives in a private, encrypted database on your device.
- **No Servers:** We do not operate any backend servers. Your transaction history is never transmitted to us.
- **Exports:** You can export your data to PDF or CSV at any time via the app's export feature.

## 3. Third-Party Services (Opt-in Only)

- **Google Drive Backup:** If enabled, a backup file is stored in a hidden `appDataFolder` on your personal Google Drive. No other apps or users (including the developer) can access this folder.
- **Sharing:** When you share a statement, the file is handled by the Android system share sheet. We have no control over the data once it is passed to your chosen destination (e.g., Email, WhatsApp).

## 4. What We Do NOT Do

- **No Tracking:** We do not use third-party analytics (like Firebase Analytics or Mixpanel).
- **No Ads:** The app contains no advertising or ad-tracking SDKs.
- **No Selling Data:** We never sell, rent, or share your data.

## 5. Permissions

- `READ_SMS` / `RECEIVE_SMS`: To automatically import transactions.
- `INTERNET`: To sync backups with Google Drive.
- `POST_NOTIFICATIONS`: To notify you of background sync results.

## 6. Your Rights

You have full control over your data:
- **Deletion:** Uninstalling the app deletes all local data. You can delete your backup file directly from your Google Drive.
- **Revocation:** You can disable SMS parsing for specific providers in the app settings.

## 7. Contact

For any questions regarding this policy, please contact:
givencitystudios@gmail.com