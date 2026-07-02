# 📊 Stateless Financial Auditor & Delta Sync Pipeline

A high-performance, **100% free production-grade internal audit system** built with Next.js, Vercel Python Serverless Functions, and Supabase (PostgreSQL + Realtime). 

This project uses a **Zero-Permission Pull Architecture** to parse financial spreadsheets on-demand, run mathematical and text-cleansing validation layers in a secure server-side environment, and broadcast live risk updates to an analytical dashboard via WebSockets.

---

## 🎯 What It Does

* **Zero-Permission Sheet Pulling:** Allows users to simply toggle a Google Sheet to *"Anyone with the link can view"* and paste the link. It completely bypasses complex Google Cloud Service Accounts, OAuth consent screens, and restrictive Apps Script warning blocks.
* **On-Demand Delta Tracking:** Minimizes server load by tracking row-level mutations. It computes unique MD5 signatures of cell contents and only processes a row if it has changed (`hash_new != hash_stored`).
* **Cell-Level Data Cleansing:** Scrubs individual cell anomalies, strips excessive or trailing whitespaces, and normalizes formatting automatically without breaking or rejecting the entire row.
* **Deterministic Typo Correction:** Uses local text pattern matching (`difflib`) to cross-reference entries against a preset master reference dataset. It automatically fixes minor typos (e.g., `"Ubr"` $\rightarrow$ `"Uber"`) and logs a warning flag.
* **Context-Aware Anomaly Flagging:** Compares clean data inputs against business reference profiles to catch mathematical outliers (like sudden 200% cost increases) and labeling discrepancies (like filing *Home Depot* under *Software & SaaS*).
* **Zero-Cost Layman Summaries:** Stitches together clean, human-readable prose explaining exactly why an item was flagged using a lightning-fast Python template compiler.
* **F12 Browser Leak Isolation:** Runs all validation engines, token generation, and database master keys (`SUPABASE_SERVICE_ROLE_KEY`) strictly behind Vercel's server-side wall. A user hitting `F12` in their browser can only see the final parsed text results, never your system code or credentials.

---

## 🚫 What It Does NOT Do

* **No "AI Slop" or LLM Calls:** This project **does not** pass data to external OpenAI or Anthropic API endpoints. It guarantees $0 operation cost, introduces zero network latency, and completely eliminates the risk of AI text hallucinations or shifting tones.
* **No Constant Background Polling:** The system does not waste serverless execution time constantly scraping Google in the background. It only reads the spreadsheet data when an explicit app refresh happens or when a user clicks the sync button.
* **No Direct Client-to-Database Writing:** Public web clients cannot inject data into your database. Row Level Security (RLS) is strictly enforced on Supabase; only your server-side Python script can mutate the tables.
* **No Automated Sheet Overwriting:** To keep the pipeline secure and read-only, the backend does not attempt to push corrections back into the user's live Google Sheet. It flags errors and cleans them for dashboard display, leaving the master spreadsheet intact.
* **No Flexible Schema Guesswork:** It will not guess what your column headers mean. If a user deletes or renames a critical structural column (like `Amount` or `Vendor`), the system cleanly rejects the sync run before processing to prevent crashes.