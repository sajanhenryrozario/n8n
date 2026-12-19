n8n
Collection of real-world n8n workflows for HR automation, customer
support, analytics, business intelligence, and security assessment.
AI-Powered Business Automation & Security Workflow Templates (n8n)
A collection of four n8n workflow projects exploring how AI, workflow
automation, PostgreSQL, APIs, security checks, and business intelligence
can support real-world business operations.

These projects are shared as workflow exports for learning,
customization, and self-hosted experimentation. They are not turnkey
SaaS applications: credentials, database setup, service URLs, and
environment-specific settings must be configured before execution.
Projects
1. AI-Powered HR Recruitment & Interview Management
Workflow file: HR Recruitment & Interview Management Platform.json

An HR automation workflow that supports resume screening, candidate
ranking, interview coordination, and recruitment reporting.

Included workflow capabilities - Accepts a job description and
multiple PDF resumes through an n8n form. - Extracts resume text and
sends it to an LLM for structured candidate analysis. - Computes a
weighted ATS score using skill match, experience match, project
relevance, education match, and keyword density. - Stores candidate,
resume, and scoring data in PostgreSQL. - Ranks candidates and
shortlists the requested Top-N candidates. - Sends shortlist
notifications by email. - Provides webhook operations for interview
scheduling, recruitment-stage updates, and dashboard data. - Runs a
scheduled daily HR KPI snapshot for reporting. - Includes workflow error
logging.

Scoring note: The exported workflow calculates the ATS score using
these weights: skills 40%, experience 25%, project relevance 15%,
education 10%, and keyword density 10%. Treat the score as decision
support---not as an automated hiring decision. Human review is
essential.
2. AI-Powered Data Analytics & Business Intelligence
Workflow file: crm_data_analysts.json

An Excel-driven analytics workflow designed to process sales or customer
datasets and publish business intelligence outputs.

Included workflow capabilities - Accepts Excel files (.xlsx /
.xls) through an n8n upload form. - Supports sales and customer
dataset formats and detects the dataset type. - Processes and validates
data before analytics calculations. - Generates sales KPIs, monthly
trends, product and regional performance, and forecasts. - Calculates
customer metrics such as segmentation, customer lifetime value (CLV),
churn risk, repeat purchasing, and predicted next purchases. - Uses an
LLM to produce executive summaries, insights, risks, opportunities, and
recommendations, with rule-based fallback logic in the workflow. -
Stores analytics results in PostgreSQL. - Creates Metabase
questions/cards and dashboards through the Metabase API.

Dashboard note: Metabase must be installed and configured
separately. The workflow contains dashboard/card creation logic; it does
not include a separate Metabase server or a pre-hosted dashboard.
3. AI Customer Support Agent Platform
Workflow file: AI Customer Support Agent Platform.json

A customer support automation workflow for ticket intake, AI triage,
response drafting, assignment, escalation, and operational reporting.

Included workflow capabilities - Accepts customer support requests
through an n8n form. - Validates ticket details and generates a ticket
reference. - Looks up customer history in PostgreSQL. - Uses an LLM to
classify ticket category, priority, sentiment, and satisfaction risk,
and draft a response. - Assigns tickets to a department based on
category. - Stores ticket, assignment, status, and response records in
PostgreSQL. - Sends customer email notifications and escalation
alerts. - Exposes a support-agent webhook API for ticket operations and
lifecycle updates. - Runs scheduled SLA checks, overdue-ticket
escalation, and analytics snapshots. - Includes workflow error logging.
4. SecureScan AI --- OWASP Top 10:2025 Security Assessment Platform
Workflow file:
SecureScan AI - OWASP Security Assessment Platform.json

An n8n-based security assessment and reporting workflow designed to
automate authorized, passive web security checks and generate
developer-friendly remediation guidance.

Included workflow capabilities - Accepts a target URL and validates
it with an SSRF guard before assessment. - Performs passive checks on
HTTP security headers, cookies, and TLS-related information. - Checks
common security headers, including HSTS, CSP, X-Frame-Options,
X-Content-Type-Options, Referrer-Policy, and Permissions-Policy. - Maps
applicable findings to the OWASP Top 10:2025 categories (A01--A10). -
Uses Groq AI to generate an executive summary and remediation
recommendations. - Stores scan records and findings in PostgreSQL. -
Sends email alerts when Critical or High findings are identified. -
Provides a unified API for remediation-status tracking, scanner-finding
ingestion, and security-event logging, plus the additional API action
implemented in the workflow. - Is designed to ingest normalized findings
from tools such as Semgrep, Trivy, Gitleaks, Checkov, and OWASP ZAP. -
Runs a scheduled daily KPI rollup for Metabase dashboards. - Includes a
dedicated error handler that sends an email notification when workflow
execution fails.

Security-check note: Passive checks provide configuration signals;
they do not prove that an application is exploitable or secure. Not
every OWASP category can be reliably assessed through passive HTTP
checks. Categories without sufficient evidence should be marked as not
assessed or require additional authorized testing.

Scoring note: The demo dashboard uses illustrative severity weights
of High 14, Medium 8, and Low 4. Any displayed score, including 48/100,
is demo data unless calculated from actual scan results using the
documented scoring formula. Severity weights are prioritization aids,
not a formal risk rating.

Scanner integration note: Scanner names describe intended ingestion
compatibility. Treat each integration as operational only after it has
been configured and tested end to end.
Technology Stack
- Workflow automation: n8n
- AI / LLM integration: Groq API (model names are configured in
  the individual workflows)
- Database: PostgreSQL
- Business intelligence: Metabase
- Workflow code: JavaScript and SQL
- Integration: REST APIs, webhooks, email / SMTP
- Security assessment: Passive HTTP header, cookie, and TLS checks
- External security tools: Semgrep, Trivy, Gitleaks, Checkov, and
  OWASP ZAP (finding ingestion, subject to configuration and testing)
- Local environment: Docker / Docker Desktop
Repository Structure
Place the exported workflow JSON files in the repository root, or
organize them like this:
ai-business-automation-templates/
├── README.md
├── workflows/
│   ├── HR Recruitment & Interview Management Platform.json
│   ├── crm_data_analysts.json
│   ├── AI Customer Support Agent Platform.json
│   └── SecureScan AI - OWASP Security Assessment Platform.json
├── docs/
│   └── (optional setup notes, screenshots, and database scripts)
└── screenshots/
    └── (optional workflow and dashboard screenshots)
If you use the workflows/ folder, update the filenames or paths in
this README to match your repository.
Requirements
Before running a workflow, prepare the services it depends on:
1. n8n --- self-hosted or cloud instance with compatible node
   versions.
2. PostgreSQL --- a database and the tables expected by the
   selected workflow.
3. Groq API --- an API key and a currently supported model
   configured in the workflow.
4. SMTP account --- required for email notifications.
5. Metabase --- required for the analytics dashboards and
   dashboard/card API operations in the HR, Data Analytics, and
   SecureScan AI projects.
6. External security tools (optional) --- configure the relevant
   scanner and ingestion format if you intend to send findings into
   SecureScan AI.
The exported JSON files contain workflow logic and node configuration.
They do not package PostgreSQL data, database servers, Metabase,
SMTP accounts, API keys, scanner installations, or credential secrets.
Check the SQL queries in each workflow and prepare the required database
schema before execution. Add your own schema/setup SQL files to the
repository if you want to make database provisioning easier for other
users.
Importing a Workflow into n8n
1. Download or clone this repository.
2. Open your n8n instance.
3. Create a new workflow or use the workflow menu to select Import
   from File.
4. Choose one of the .json files.
5. Open the imported workflow and review its nodes.
6. Create your own PostgreSQL, Groq, SMTP, and Metabase credentials as
   required.
7. Update any database names, table names, URLs, email addresses, model
   names, and other environment-specific values.
8. Test each branch with sample data before enabling production
   triggers.
Running locally with Docker Desktop
If n8n is running in Docker, remember that localhost inside a
container refers to that container---not necessarily your Mac or another
container. For services running in separate Docker containers, configure
the correct Docker network/service hostname and port. For services
running directly on your host machine, use a host address reachable from
the container (for example, host.docker.internal where supported).

You do not need ngrok just to import or edit workflow templates locally.
Publicly reachable URLs may still be needed for integrations that must
call your local instance from an external service.
Important Configuration and Safety Notes
- Credentials: n8n exports do not transfer usable credential
  secrets. Recreate credentials in your own n8n instance; never commit
  API keys, passwords, tokens, or private webhook URLs.
- Model availability: Model IDs can change or become unavailable.
  Confirm the model is supported by your Groq account and update the
  relevant HTTP Request node before running.
- Database schema: The workflows issue SQL against expected
  tables. Create and verify the required schema before testing;
  importing the JSON alone does not create a PostgreSQL database.
- Email: Replace placeholder sender/recipient addresses and
  configure SMTP before enabling email nodes.
- Metabase: Configure the Metabase base URL, database connection,
  and authentication/session settings. The Metabase service must be
  reachable from n8n.
- Webhook security: Add appropriate authentication and access
  controls before exposing webhook endpoints beyond a trusted local
  environment.
- Privacy: Use synthetic or anonymized resumes, customer records,
  and support tickets while testing. Do not upload personal or
  confidential data to an LLM without appropriate authorization and
  safeguards.
- Security assessment authorization: Run SecureScan AI only
  against systems you own or have explicit permission to assess. Keep
  the SSRF guard enabled and review URL validation, DNS resolution,
  redirects, and private/reserved IP handling before exposing the
  workflow to untrusted users.
- Security API protection: Protect SecureScan AI API endpoints
  with authentication, authorization, input validation, and rate
  limiting. Treat ingested scanner output and AI-generated
  recommendations as untrusted until reviewed.
- Human oversight: AI-generated resume evaluations, customer
  sentiment/risk scores, forecasts, security summaries, and
  recommendations can be inaccurate. Review outputs before making
  hiring, customer, business, or security decisions.
- Testing status: These are reusable workflow exports, not a claim
  of production readiness. Validate node compatibility, credentials,
  database queries, error paths, security controls, and end-to-end
  behavior in your own environment.
Suggested Test Data
Use small synthetic datasets and authorized test targets first:
- HR: a sample job description and a few fictional PDF resumes.
- Data Analytics: an Excel sales dataset with date, product,
  category, region, units, revenue, and profit; or a customer dataset
  with customer ID, purchase date, purchase amount, and related
  fields.
- Customer Support: fictional tickets covering billing, technical
  issues, account requests, complaints, and different
  priority/sentiment levels.
- SecureScan AI: a local intentionally configured test application
  or a domain you own and are authorized to assess. Use sample scanner
  findings for ingestion testing and clearly label demo dashboard
  data.
Contributing
Suggestions, bug reports, and improvements are welcome. If you adapt a
workflow, consider documenting:
- n8n version and node versions tested
- required database schema and setup steps
- credential and environment-variable requirements
- sample input format
- known limitations and test results
- for security workflows, the authorized test scope and which
  checks/integrations were actually verified



## Disclaimer

These templates are provided for educational and experimental purposes.
They are not certified HR, customer-support, forecasting, security, or
compliance systems. The security assessment workflow is not a substitute
for a professional penetration test or comprehensive security review.
Review the workflows, secure all integrations, obtain authorization for
security testing, and test thoroughly before using them with real data
or in business-critical environments.
Built while learning and experimenting with n8n, AI integrations,
PostgreSQL, APIs, security automation, and business intelligence.

---

**Built while learning and experimenting with n8n, AI integrations, PostgreSQL, APIs, security automation, and business      intelligence.**
