# FraudLens

**A multilingual digital-safety and cyber-fraud awareness platform for everyday users in India.**

FraudLens helps people pause before clicking, replying, opening an attachment, or making a payment. It combines lightweight scam-pattern checks with practical guidance on common digital frauds, Indian cybercrime reporting channels, helplines, and simplified legal-awareness material.

> **Important:** FraudLens is an awareness and decision-support tool, not a certified antivirus, bank verification service, law-enforcement system, or legal adviser. A **Safe** result does not guarantee that a message, file, QR code, or website is harmless. When in doubt, verify through the organisation's official app, website, or phone number.

---

## Contents

- [What the project provides](#what-the-project-provides)
- [How the checks work](#how-the-checks-work)
- [Other sections of the platform](#other-sections-of-the-platform)
- [Technology stack](#technology-stack)
- [Project structure](#project-structure)
- [Run locally](#run-locally)
- [API reference](#api-reference)
- [Deployment](#deployment)
- [Privacy and security notes](#privacy-and-security-notes)
- [Current limitations](#current-limitations)
- [Development commands](#development-commands)

## What the project provides

### 1. SMS and message checker

Users can paste suspicious SMS, WhatsApp, or other message text. The server-side rule engine looks for patterns commonly associated with:

- OTP requests and credential harvesting
- Urgent account, KYC, or identity-verification demands
- Bank, UPI, refund, reward, investment, and prize claims
- Courier or parcel-delivery scams
- Police, legal-notice, or arrest threats
- Suspicious URLs and phone numbers, including pressure to call back

The result includes a risk verdict, score, severity, confidence estimate, matched rules, reasons, and suggested next steps. URLs found in the message are also surfaced in the result.

### 2. Link and website checker

Users can submit a URL for server-side inspection. The current implementation can examine:

- DNS hostname resolution
- TLS certificate information, including a self-signed-certificate signal
- HTTP response headers and selected security headers
- Page HTML for suspicious login forms, hidden iframes, JavaScript redirects, executable/archive download links, external scripts, and mixed-content references
- URL structure signals such as raw IP hosts, unusually long subdomain chains, selected unusual top-level domains, URL shorteners, sensitive path terms, and possible brand impersonation
- Domain registration information when available through RDAP
- Matches against the open-source threat feeds listed below
- A limited redirect chain and the final URL observed by the scanner

The scanner uses best-effort network inspection. A site may block automated requests, change content, or behave differently for different visitors. Failure to inspect a site is not proof that it is safe.

### 3. PDF checker

The PDF endpoint inspects uploaded PDF bytes for indicators such as:

- Embedded URL strings
- PDF structural markers associated with JavaScript, open actions, launch actions, additional actions, embedded files, or object streams
- Encryption markers
- A missing PDF header
- Suspicious or double file extensions

The current UI accepts one file up to **10 MB**. This is a lightweight static inspection, not full PDF rendering, sandbox execution, or antivirus scanning.

### 4. Email checker

Users can provide the sender address, subject, and email body. The rules look for urgency, bank/payment references, KYC and account-verification requests, OTP language, legal threats, courier scams, investment offers, embedded URLs, and selected suspicious sender patterns.

The tool returns the same style of risk summary and recommendations as the message checker. It does not authenticate email headers or perform full SPF, DKIM, or DMARC validation.

### 5. Call-forwarding self-check guide

This is an educational, user-operated checklist. FraudLens does **not** query the phone network or read call-forwarding settings itself. It guides the user through carrier dialler codes, explains how to interpret the response, and provides a code to request cancellation of forwarding. Carrier behaviour can vary, so users should confirm unexpected results with their mobile operator.

### 6. QR payload analysis (API capability)

A QR payload analysis endpoint is present. It can inspect decoded text for URL, UPI/payment, Wi-Fi, email, and SMS indicators. The current Link & QR page contains a **visual upload placeholder** rather than a completed QR-image upload flow, so QR image upload should not be considered a working user-facing feature yet.

### 7. Generic file inspection (API capability)

A separate file endpoint checks basic file metadata and signals such as executable-looking extensions, double extensions, MIME type, size, and SHA-256 hash. It is a lightweight metadata/extension check, not malware detection. The main user-facing upload flow currently uses the PDF checker.

## How the checks work

FraudLens currently uses **deterministic heuristics and weighted rules**. It does not contain a trained machine-learning model or an LLM-based classifier.

At a high level:

1. The browser submits text, a URL, or a file to a Next.js route handler.
2. The route validates the required input and calls the corresponding function in `lib/threat-scanners.ts`.
3. The scanner extracts relevant indicators and applies weighted rules.
4. Where relevant, it attempts to load public threat feeds or inspect the submitted website.
5. The engine combines the matched rule weights into a score capped at 100.
6. The API returns a structured result containing a verdict, severity, confidence estimate, matched rules, reasons, recommendations, and analysis metadata.
7. The interface presents the result through the shared `components/CheckResult.tsx` component.

### Verdict and score interpretation

| Result | Current rule-engine meaning |
|---|---|
| **Safe** | Score below 20 and no matched rules |
| **Suspicious** | Score of 20 or more, or at least one matched rule |
| **High risk** | Score of 70 or more, or at least four matched rules |
| **Unable to analyze** | The URL inspection could not complete |

Severity is calculated separately from the score: Safe (below 15), Low (15–34), Medium (35–64), High (65–84), and Critical (85–100).

The confidence value is a heuristic estimate derived from matched rules and evidence counts. It is **not** a statistically calibrated probability that the verdict is correct.

### Open-source threat intelligence

The scanner attempts to load these public text feeds:

- [Phishing.Database – active domains](https://github.com/Phishing-Database/Phishing.Database)
- [Phishing.Database – active links](https://github.com/Phishing-Database/Phishing.Database)
- [URLhaus](https://urlhaus.abuse.ch/)
- [OpenPhish public feed](https://github.com/openphish/public_feed)

It also uses [RDAP](https://rdap.org/) for public domain registration-event information when available. Feed loading is best-effort: network errors or unavailable feeds are skipped, and results can vary as feeds change. The implementation does **not** currently call Google Safe Browsing or VirusTotal, despite wording in some of the interface copy.

## Other sections of the platform

- **Scam education:** walkthrough pages backed by local content in `app/content/scams.ts`, explaining how common scams operate.
- **Acts and laws:** simplified awareness material in `app/content/laws.ts`, including references to Indian cyber and data-protection laws. This is not legal advice and should be checked against current official sources.
- **Grievance guidance:** routes users toward relevant reporting channels, including the National Cyber Crime Reporting Portal and RBI complaint mechanism.
- **Complaint draft generator:** creates a plain-text complaint template from the user's incident description, amount, date, and suspect details. It does not file or submit the complaint.
- **Helplines:** displays locally maintained helpline and portal information from `app/content/helplines.ts`.
- **Languages:** English (`en`), Hindi (`hi`), and Telugu (`te`) using `next-intl`. English is the default locale; some content may fall back to English where translations are incomplete.

For an ongoing financial cyber-fraud incident in India, the platform directs users to call **1930** promptly and use the official [National Cyber Crime Reporting Portal](https://cybercrime.gov.in/). Always confirm current contact details and procedures from official sources.

## Technology stack

| Area | Technologies |
|---|---|
| Application framework | Next.js 16 (App Router) |
| UI | React 19, TypeScript |
| Styling | Tailwind CSS 4 |
| Internationalisation | next-intl |
| Motion and icons | Framer Motion, Lucide React |
| File upload UI | react-dropzone |
| QR decoding dependency | jsQR (QR-image workflow is not yet connected in the current page) |
| PDF-related dependency | pdfjs-dist |
| Scanner runtime | Node.js APIs, DNS, HTTPS, Fetch, crypto |
| Package manager | npm (lockfile included) |

## Project structure

~~~text
.
├── app/
│   ├── [locale]/                 # Locale-aware pages
│   │   ├── check/                # Scanner pages and call-forwarding guide
│   │   ├── scams/                # Scam education pages
│   │   ├── laws/                 # Legal-awareness content
│   │   ├── grievance/            # Complaint guidance and draft UI
│   │   ├── helpline/             # Helpline directory
│   │   └── about/                # About and privacy information
│   ├── api/
│   │   ├── check/                # Message, email, URL, PDF, QR and file APIs
│   │   └── grievance/draft/      # Complaint-text generation API
│   ├── content/                  # Scam, law and helpline data
│   ├── i18n/                     # Locale and request configuration
│   └── globals.css
├── components/
│   ├── CheckResult.tsx           # Shared scan-result presentation
│   ├── Header.tsx
│   ├── Footer.tsx
│   └── RadarAnimation.tsx
├── lib/
│   └── threat-scanners.ts        # Rule-based analysis functions
├── messages/                     # en.json, hi.json, te.json
├── public/
├── next.config.ts
├── proxy.ts                      # next-intl locale routing
├── package.json
└── tsconfig.json
~~~

## Run locally

### Prerequisites

- Node.js compatible with the installed Next.js 16 release (use a current supported Node.js LTS version).
- npm.

### 1. Clone the repository

~~~bash
git clone https://github.com/varshitharuttala3/FRAUD-LENS.git
cd FRAUD-LENS
~~~

### 2. Install dependencies

~~~bash
npm install
~~~

### 3. Start the development server

~~~bash
npm run dev
~~~

Open [http://localhost:3000](http://localhost:3000). The default locale is English; locale-aware routes are handled by the next-intl proxy.

### 4. Create a production build locally

~~~bash
npm run build
npm run start
~~~

The production server starts after a successful build (Next.js default port: 3000).

### Environment variables

No application environment-variable file or required secret key is present in the current repository. The scanner retrieves its public threat feeds and RDAP information directly at runtime. If external services, API keys, analytics, or storage are added later, configure their secrets through the deployment provider's environment-variable settings and never commit them to Git.

## API reference

All endpoints are implemented as Next.js route handlers:

| Method | Endpoint | Input | Purpose |
|---|---|---|---|
| POST | `/api/check/sms` | JSON: `{ "message": "..." }` | Analyze SMS/message text |
| POST | `/api/check/email` | JSON: `{ "sender": "...", "subject": "...", "body": "..." }` | Analyze email content |
| POST | `/api/check/link` | JSON: `{ "url": "https://..." }` | Inspect a URL |
| POST | `/api/check/website` | JSON: `{ "url": "https://..." }` | Website inspection response, including redirect details |
| POST | `/api/check/pdf` | Multipart form data: `file` | Inspect PDF/file bytes using PDF-oriented rules |
| POST | `/api/check/file` | Multipart form data: `file` | Basic generic file metadata and extension checks |
| POST | `/api/check/qr` | JSON: `{ "payload": "..." }` | Analyze an already-decoded QR payload |
| POST | `/api/grievance/draft` | JSON: `{ "what": "...", "amount": "...", "date": "...", "phone": "..." }` | Generate a complaint-text template |

Successful scan responses include fields such as `verdict`, `score`, `riskScore`, `confidence`, `severity`, `matchedRules`, `reasons`, `recommendations`, `analysisTime`, and `sources`, with additional fields depending on the endpoint. Invalid or missing inputs return a 400 response; unexpected handler errors return a 500 response.

## Deployment

### Deployment status in this repository

The repository contains a standard Next.js application and the scripts needed to build and start it. The checked-in source does **not** include a Vercel project configuration, deployment workflow, or a verified production URL. Therefore, this README documents how to deploy the app; it does not claim that a production deployment is already live.

### Deploy with Vercel

Vercel is a suitable deployment option for this Next.js App Router project:

1. Push the repository to GitHub.
2. Sign in to [Vercel](https://vercel.com/) and choose **Add New → Project**.
3. Import `varshitharuttala3/FRAUD-LENS`.
4. Keep the project root as the repository root.
5. Use the Next.js framework preset. The build command is `npm run build`; the production start command is managed by Vercel.
6. No required application secrets are defined by the current codebase, so no environment variables are required for the current baseline.
7. Deploy and test the generated Vercel URL. Re-test all scanner routes after deployment because outbound DNS, HTTPS requests, public-feed access, and function execution limits depend on the hosting environment.

For a self-managed Node.js host, install dependencies, run `npm run build`, and run `npm run start` in a supported Node.js environment. The host must allow the application to make outbound requests to the public threat-feed, RDAP, DNS, and inspected website endpoints.

## Privacy and security notes

- The current scanner routes process submitted content in server-side request handlers; the application code does not write scan submissions to a database or persistent file store.
- This does not guarantee that infrastructure, hosting, reverse-proxy, or error logs never capture request metadata. Review the hosting provider's logging and retention settings before handling sensitive information.
- Do not submit passwords, OTPs, full payment credentials, or unnecessary personal information.
- URL inspection makes outbound requests to the submitted host. Deployments should use appropriate network/SSRF protections and request timeouts before exposing this endpoint to untrusted public traffic.
- Public threat feeds may be unavailable, stale, or incomplete. A feed match is useful evidence, not a complete verdict.
- The application is not a substitute for a bank's fraud team, official cybercrime reporting, law enforcement, antivirus software, or qualified legal advice.

## Current limitations

The following are important distinctions between implemented functionality and planned or partially wired UI:

- The detection engine is rule-based; there is no trained ML model, LLM, or model-serving endpoint in the repository.
- The QR payload API exists, but the QR image upload control on the Link & QR page is currently a placeholder and is not wired to the decoder/API.
- The interface contains copy referring to Google Safe Browsing and VirusTotal, but the current scanner code uses the open-source feeds and inspection methods described above; those commercial APIs are not integrated.
- Email analysis is content/rule based; it does not verify SPF, DKIM, or DMARC authentication.
- PDF and generic-file checks are static heuristics, not full antivirus or sandbox analysis.
- Call-forwarding checks are instructions for the user, not a live carrier integration.
- Complaint drafts are generated locally by a template endpoint; the app does not submit reports to government or bank portals.
- Laws, helplines, and scam examples are local content and require regular review to remain accurate.
- No automated test suite or GitHub Actions CI workflow is present in the checked-in project tree.

## Development commands

~~~bash
npm run dev       # Start the local development server
npm run build     # Create a production build
npm run start     # Run the production server after building
npm run lint      # Run ESLint
~~~

---

**Project:** FraudLens  
**Repository:** [varshitharuttala3/FRAUD-LENS](https://github.com/varshitharuttala3/FRAUD-LENS)  
**Purpose:** Digital-fraud awareness, lightweight threat checks, and guidance for safer online decisions.
