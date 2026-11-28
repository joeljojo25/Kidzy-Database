# Kidzy Insight bill notifications

Deploy this folder as a Netlify project from a repository so Netlify installs the Node dependencies and builds the function. Set these environment variables for Functions and redeploy.

| Variable | Value |
|---|---|
| INSIGHT_URL | Your deployed Kidzy Insight Apps Script /exec URL |
| VAPID_PUBLIC_KEY | Public key from `npx web-push generate-vapid-keys` |
| VAPID_PRIVATE_KEY | Private key from the same command |
| VAPID_SUBJECT | A contact address as `mailto:you@example.com` |
| PUSH_SETUP_KEY | A strong random key for enrolling your iPhone |
| PUSH_BILL_KEY | A separate strong random key for Counter to send notifications |

Generate each random key separately with `openssl rand -hex 32`. Keep the private key and both random keys out of the repository.

Replace Counter's Code.gs with the supplied Counter file and set these Apps Script properties before redeploying as a new version.

- `KIDZY_BILL_PUSH_URL` = `https://YOUR-SITE.netlify.app/.netlify/functions/bill-push`
- `KIDZY_BILL_PUSH_KEY` = the same value as `PUSH_BILL_KEY`

Authorize the external request scope if Apps Script prompts during deployment. If the project manually lists scopes in appsscript.json, keep its existing scopes and add `https://www.googleapis.com/auth/script.external_request`.

On iOS 16.4 or newer, open the new Netlify address in Safari, tap Share and Add to Home Screen. Open that new icon, expand Bill notifications, enter `PUSH_SETUP_KEY`, and tap Enable bill notifications. Allow notifications when prompted. The last iPhone enrolled receives the alerts. Keep your existing VAPID key pair on redeploys.

Close the Home Screen app and save one new test bill in Counter. Confirm the alert shows the amount and payment method. Tap to open Insight. If the embedded view is blocked by browser settings, use Open Kidzy Insight directly. If Counter logs a push failure, the bill still saves. Already-saved bills and edits do not send alerts.
