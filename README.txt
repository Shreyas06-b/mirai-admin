MIRAI SUPER ADMIN — UI PREVIEW

This is a separate, static dashboard design prototype.

Included sections:
- Overview and metric placeholders
- Student directory empty state
- Analytics empty state
- Data exports page
- Settings and connection status

IMPORTANT SECURITY NOTES
- This is NOT a secure admin application yet.
- No Firebase authentication or Firestore data access is implemented.
- Do not add service-account credentials, private keys, passwords, or student data to this public-facing HTML.
- Do not enable admin access by checking an email address in browser JavaScript.
- Before launch, implement trusted admin authorization (for example, Firebase Admin SDK custom claims from a trusted backend) and matching Firestore security rules.
- CSV export remains disabled until secure access is implemented.

Open index.html locally to preview the interface. The Google Fonts import requires an internet connection; system fonts are used as fallback.
