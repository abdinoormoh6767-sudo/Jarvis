JARVIS Personal Assistant — safe starter project
This is a starter backend for a personal assistant that can run scheduled tasks on a cloud host.
Included
Scheduled Google Places business discovery (Google Places API, not Google Maps page scraping).
SQLite lead storage and duplicate prevention.
Website-generation prompt creation for leads.
Email notification when new leads are found (SMTP).
Content draft endpoint for captions/scripts using simple templates.
FastAPI dashboard/API endpoints.
Activity log.
Not included / important limits
It does not have unrestricted control of an Android phone.
It cannot shut down a normal Android phone or bypass Android security protections.
It does not log in to bank accounts, read banking credentials, access OTPs, or make payments/transfers.
Email sending is disabled by default. Keep it as drafts until you deliberately configure a trusted email provider and add confirmation.
It does not automatically publish websites or contact businesses. A business owner must approve a website before it is published.
Google Places may omit a website field even when a business has a website. Verify leads manually.
Use an adult/guardian's help for cloud accounts, paid APIs, phone numbers, and any service that requires an adult account.
1. Install
Use Python 3.11 or newer.
python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS/Linux:
source .venv/bin/activate

pip install -r requirements.txt
2. Configure
Copy .env.example to .env and fill in the values you have permission to use.
Required for Google Places discovery:
GOOGLE_MAPS_API_KEY
SEARCH_TEXT (for example: restaurants in Nairobi, Kenya)
Optional:
SMTP settings for email notifications. Use an email provider's app password or OAuth-based integration where possible. Never put your normal email password in this project.
SCAN_INTERVAL_MINUTES controls scheduled scans. Frequent scans can create API charges and hit quotas.
3. Run locally
uvicorn app.main:app --reload
Open http://127.0.0.1:8000/docs to view the API.
The scheduler starts with the server. For real background operation, deploy the app to a cloud host that supports persistent web services or scheduled workers. It will not keep running if your phone is switched off when hosted only on your phone.
4. Useful endpoints
GET /health — health check
GET /leads — saved leads
POST /scan — run one business scan
POST /content/draft — create a basic content draft
GET /activity — recent activity log
GET /website-prompt/{place_id} — get a website brief for a lead
5. Background operation
For a first test, run locally. For 24/7 operation:
Create a private GitHub repository.
Add these project files.
Deploy the service to a cloud host that supports Python web services or workers.
Add environment variables in the host's secret/environment settings (not in GitHub).
Monitor logs and API usage.
A cloud host is what keeps scheduled scans running independently of your phone. Hosting and Google Places usage may cost money.
6. Phone companion (safe design)
The Android companion should use normal Android-supported intents and user-approved permissions:
open an app or website after a user action;
show JARVIS notifications;
launch Android's official Find My Device / device security flow;
provide shortcuts to lock/security settings where Android permits.
Do not use Accessibility permissions to secretly control other apps, scrape private screens, or interact with banking apps. Do not store banking passwords, PINs, or one-time codes.
7. Before publishing a business website
Treat a missing websiteUri as a lead to verify, not proof. Check the business's official channels and contact the owner. Do not publish a site using a business's name, logo, photos, menu, or claims without permission.
8. Security checklist
Keep .env private.
Never commit API keys, SMTP secrets, phone numbers, or passwords.
Use a private repository until secrets are removed.
Add authentication before exposing the API publicly.
Use HTTPS in production.
Restrict API access to your own account.
Back up the SQLite database.
Review logs and delete data you no longer need.
