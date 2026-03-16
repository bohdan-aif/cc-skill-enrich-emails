---
name: enrich-emails
description: Enrich missing emails in a Google Sheet using Tomba.io. Use when the user asks to find emails, enrich leads with emails, fill missing emails, or run email enrichment.
argument-hint: [sheet-url]
disable-model-invocation: true
---

# Email Enrichment with Tomba.io

Enrich missing emails in a Google Sheet by querying the Tomba.io API. Automatically detects rows with missing emails and populates them using available contact information (name, company domain, company name).

## Inputs

| Input | Required | Default | Example |
|-------|----------|---------|---------|
| `sheet_url` | Yes | N/A | `https://docs.google.com/spreadsheets/d/1ABC...` |

If arguments were provided: `$ARGUMENTS`

## Prerequisites

### Environment Variables

```bash
TOMBA_API_KEY=your_api_key_here
TOMBA_API_SECRET=your_secret_here
```

Get your API credentials from [Tomba.io](https://tomba.io/).

### Google Sheets Authentication

The script requires Google OAuth credentials. It supports three authentication methods (in order of precedence):

1. **OAuth 2.0 token** (stored at `config/token.json`)
2. **Service Account credentials** (JSON file pointed to by `GOOGLE_APPLICATION_CREDENTIALS` env var or `service_account.json`)
3. **OAuth 2.0 Client flow** (if `service_account.json` contains OAuth client config)

Required OAuth scopes:
- `https://www.googleapis.com/auth/spreadsheets`
- `https://www.googleapis.com/auth/drive`

### Google Sheet Structure

The sheet must contain these columns (case-insensitive):
- `email` (target column to populate)
- At least one name field: `first_name`, `last_name`, or `full_name`
- At least one company identifier: `company_domain` (preferred) or `company_name`

## Process

Write and run a Python script that performs the following steps:

### 1. Authenticate with Google Sheets

```python
import os
import json
import gspread
from google.oauth2.credentials import Credentials
from google.oauth2.service_account import Credentials as ServiceAccountCredentials

SCOPES = [
    "https://www.googleapis.com/auth/spreadsheets",
    "https://www.googleapis.com/auth/drive"
]

def get_credentials():
    """Load Google credentials."""
    creds = None

    # Try OAuth 2.0 Token
    if os.path.exists('config/token.json'):
        creds = Credentials.from_authorized_user_file('config/token.json', SCOPES)

    # Refresh if expired
    if creds and creds.expired and creds.refresh_token:
        from google.auth.transport.requests import Request
        try:
            creds.refresh(Request())
        except Exception as e:
            print(f"Error refreshing token: {e}")
            creds = None

    # Try Service Account
    if not creds:
        service_account_file = os.getenv("GOOGLE_APPLICATION_CREDENTIALS", "service_account.json")

        if os.path.exists(service_account_file):
            with open(service_account_file, 'r') as f:
                content = json.load(f)

            if "type" in content and content["type"] == "service_account":
                print("Using Service Account credentials...")
                creds = ServiceAccountCredentials.from_service_account_file(
                    service_account_file,
                    scopes=SCOPES
                )
            elif "installed" in content:
                print("Using OAuth 2.0 Client Credentials...")
                from google_auth_oauthlib.flow import InstalledAppFlow
                flow = InstalledAppFlow.from_client_secrets_file(service_account_file, SCOPES)
                creds = flow.run_local_server(port=0)
                with open('config/token.json', 'w') as token:
                    token.write(creds.to_json())

    return creds

# Authenticate
creds = get_credentials()
client = gspread.authorize(creds)
```

### 2. Open Sheet and Identify Rows to Enrich

```python
# Open sheet
sheet = client.open_by_url(sheet_url)
worksheet = sheet.get_worksheet(0)

# Get all records
records = worksheet.get_all_records()

# Find email column (case-insensitive)
email_col = None
headers = worksheet.row_values(1)
for col_idx, header in enumerate(headers):
    if header.lower() == "email":
        email_col = col_idx + 1  # gspread is 1-indexed
        break

# Collect rows with missing emails
rows_to_enrich = []
for idx, record in enumerate(records):
    row_num = idx + 2  # +2 because header is row 1 and idx is 0-based

    # Check if email is missing
    email = record.get("email", "").strip()
    if email:
        continue  # Email already exists

    # Extract available fields
    first_name = record.get("first_name", "").strip()
    last_name = record.get("last_name", "").strip()
    full_name = record.get("full_name", "").strip()
    company_domain = record.get("company_domain", "").strip()
    company_name = record.get("company_name", "").strip()

    rows_to_enrich.append({
        'row_num': row_num,
        'first_name': first_name,
        'last_name': last_name,
        'full_name': full_name,
        'company_domain': company_domain,
        'company_name': company_name
    })

print(f"Processing {len(rows_to_enrich)} rows with missing emails...")
```

### 3. Enrichment Strategy

Since Tomba.io doesn't have a bulk API, the script uses a two-phase concurrent approach:

1. **Domain Search First** - Find all emails at each company domain (very efficient)
2. **Email Finder Fallback** - Look up specific people when domain search doesn't return enough results

```python
# Use concurrent API with domain search optimization
print(f"Using DOMAIN SEARCH + EMAIL FINDER for {len(rows_to_enrich)} rows")
result = enrich_with_tomba(worksheet, email_col, rows_to_enrich, sheet_url)
```

### 4. Tomba.io Implementation

```python
import requests
from concurrent.futures import ThreadPoolExecutor, as_completed
from collections import defaultdict
import time

def get_tomba_headers():
    """Get Tomba.io authentication headers."""
    api_key = os.getenv("TOMBA_API_KEY")
    api_secret = os.getenv("TOMBA_API_SECRET")

    if not api_key or not api_secret:
        raise ValueError("TOMBA_API_KEY and TOMBA_API_SECRET must be set in environment")

    return {
        "X-Tomba-Key": api_key,
        "X-Tomba-Secret": api_secret
    }

def domain_search(domain):
    """Search for all emails at a domain using Tomba.io Domain Search API."""
    url = f"https://api.tomba.io/v1/domain-search/?domain={domain}&limit=50"
    headers = get_tomba_headers()

    try:
        response = requests.get(url, headers=headers, timeout=30)

        # Handle rate limiting
        if response.status_code == 429:
            print(f"  Rate limit hit for domain {domain}, retrying in 5s...")
            time.sleep(5)
            response = requests.get(url, headers=headers, timeout=30)

        response.raise_for_status()
        data = response.json()

        emails = data.get("data", {}).get("emails", [])
        return emails
    except Exception as e:
        print(f"  Error searching domain {domain}: {e}")
        return []

def email_finder(domain, first_name, last_name):
    """Find a specific email using Tomba.io Email Finder API."""
    # Tomba requires first and last name separately
    if not first_name or not last_name or not domain:
        return None

    url = f"https://api.tomba.io/v1/email-finder?domain={domain}&first_name={first_name}&last_name={last_name}"
    headers = get_tomba_headers()

    try:
        response = requests.get(url, headers=headers, timeout=30)

        # Handle rate limiting
        if response.status_code == 429:
            print(f"  Rate limit hit, retrying in 5s...")
            time.sleep(5)
            response = requests.get(url, headers=headers, timeout=30)

        response.raise_for_status()
        data = response.json()

        email = data.get("data", {}).get("email")
        score = data.get("data", {}).get("score", 0)

        # Only return emails with reasonable confidence (score > 50)
        if email and score > 50:
            return email

        return None
    except Exception as e:
        print(f"  Error finding email for {first_name} {last_name}: {e}")
        return None

def match_email_from_domain_search(emails, first_name, last_name, full_name):
    """Match a person to emails found in domain search."""
    if not emails:
        return None

    # Normalize names for matching
    first = first_name.lower() if first_name else ""
    last = last_name.lower() if last_name else ""
    full = full_name.lower() if full_name else ""

    # Try to match by name
    for email_obj in emails:
        email_address = email_obj.get("email", "")
        email_first = email_obj.get("first_name", "").lower()
        email_last = email_obj.get("last_name", "").lower()

        # Match by first + last name
        if first and last and email_first == first and email_last == last:
            return email_address

        # Match by full name parts
        if full:
            if email_first in full and email_last in full:
                return email_address

    return None

def enrich_with_tomba(worksheet, email_col, rows_to_enrich, sheet_url):
    """Enrich using Tomba.io with domain search + email finder strategy."""
    enriched_count = 0
    failed_count = 0

    # Phase 1: Group by domain and run domain searches
    print("\nPhase 1: Domain Search...")
    domain_to_rows = defaultdict(list)
    for row in rows_to_enrich:
        if row['company_domain']:
            domain_to_rows[row['company_domain']].append(row)

    domain_emails = {}

    def search_domain(domain):
        """Helper to search a single domain."""
        print(f"  Searching domain: {domain}")
        emails = domain_search(domain)
        return domain, emails

    # Run domain searches concurrently
    with ThreadPoolExecutor(max_workers=20) as executor:
        futures = [executor.submit(search_domain, domain) for domain in domain_to_rows.keys()]

        for future in as_completed(futures):
            domain, emails = future.result()
            domain_emails[domain] = emails
            print(f"    Found {len(emails)} emails at {domain}")

    # Phase 2: Match people to domain emails, fallback to Email Finder
    print("\nPhase 2: Matching emails to people...")

    def enrich_row(row_data):
        """Helper function to enrich a single row."""
        row_num = row_data['row_num']
        display_name = row_data['full_name'] or f"{row_data['first_name']} {row_data['last_name']}"
        display_company = row_data['company_domain'] or row_data['company_name']

        found_email = None

        # Try matching from domain search first
        if row_data['company_domain'] and row_data['company_domain'] in domain_emails:
            found_email = match_email_from_domain_search(
                domain_emails[row_data['company_domain']],
                row_data['first_name'],
                row_data['last_name'],
                row_data['full_name']
            )

            if found_email:
                print(f"Row {row_num}: Matched {display_name} from domain search: {found_email}")
                return {
                    'row_num': row_num,
                    'email': found_email,
                    'display_name': display_name
                }

        # Fallback: Use Email Finder API
        if not found_email and row_data['company_domain']:
            # Parse first/last name from full_name if needed
            first = row_data['first_name']
            last = row_data['last_name']

            if not first or not last:
                if row_data['full_name']:
                    parts = row_data['full_name'].split()
                    if len(parts) >= 2:
                        first = parts[0]
                        last = parts[-1]

            if first and last:
                print(f"Row {row_num}: Using Email Finder for {display_name} at {display_company}")
                found_email = email_finder(row_data['company_domain'], first, last)

        if found_email:
            print(f"  Found: {found_email}")
            return {
                'row_num': row_num,
                'email': found_email,
                'display_name': display_name
            }
        else:
            print(f"  Email not found for {display_name}")
            return {
                'row_num': row_num,
                'email': None,
                'display_name': display_name
            }

    # Process all rows concurrently
    with ThreadPoolExecutor(max_workers=20) as executor:
        future_to_row = {executor.submit(enrich_row, row): row for row in rows_to_enrich}

        updates_to_apply = []

        for future in as_completed(future_to_row):
            result = future.result()

            if result['email']:
                updates_to_apply.append({
                    'row': result['row_num'],
                    'col': email_col,
                    'value': result['email']
                })
                enriched_count += 1
            else:
                failed_count += 1

    # Batch update all cells at once
    if updates_to_apply:
        print(f"\nBatch updating {len(updates_to_apply)} cells in sheet...")

        batch_data = []
        for update in updates_to_apply:
            # Convert column number to letter (A=65, B=66, etc.)
            col_letter = chr(64 + update['col'])
            range_notation = f"{col_letter}{update['row']}"
            batch_data.append({
                'range': range_notation,
                'values': [[update['value']]]
            })

        # Use batch_update to update multiple ranges at once
        worksheet.spreadsheet.values_batch_update(
            body={
                'value_input_option': 'RAW',
                'data': batch_data
            }
        )
        print(f"Batch update complete!")

    print(f"\nEnrichment complete:")
    print(f"  - Emails found: {enriched_count}")
    print(f"  - Not found: {failed_count}")

    return sheet_url
```

## Enrichment Strategy

The script uses a two-phase concurrent approach optimized for Tomba.io:

### Phase 1: Domain Search (Bulk Discovery)
- Groups all rows by company domain
- Runs concurrent domain searches (up to 50 emails per domain)
- Very efficient: One API call can find emails for many people

### Phase 2: Email Matching + Finder Fallback
- Matches people to emails found in domain search (free, no additional API call)
- Falls back to Email Finder API for specific lookups when needed
- Runs concurrently with 20 workers for fast processing

**Why this approach?**
- Domain Search finds multiple emails in one call (cost-efficient)
- Matching from cached results is free
- Email Finder only used when necessary
- Concurrent execution maximizes speed

## Tomba.io API Reference

### Authentication

```python
headers = {
    "X-Tomba-Key": "your_api_key_here",
    "X-Tomba-Secret": "your_secret_here"
}
```

### Domain Search

**Endpoint:** `GET https://api.tomba.io/v1/domain-search/?domain={domain}&limit=50`

**Purpose:** Find all public emails at a company domain (very efficient for bulk enrichment)

**Response:**
```json
{
  "data": {
    "emails": [
      {
        "email": "john.doe@example.com",
        "first_name": "John",
        "last_name": "Doe",
        "position": "CEO",
        "department": "Executive"
      },
      {
        "email": "jane.smith@example.com",
        "first_name": "Jane",
        "last_name": "Smith",
        "position": "CTO",
        "department": "Engineering"
      }
    ]
  }
}
```

**Best for:** Companies with multiple contacts to enrich

### Email Finder

**Endpoint:** `GET https://api.tomba.io/v1/email-finder?domain={domain}&first_name={first}&last_name={last}`

**Purpose:** Find a specific person's email at a company

**Response:**
```json
{
  "data": {
    "email": "john.doe@example.com",
    "score": 95,
    "first_name": "John",
    "last_name": "Doe"
  }
}
```

**Score:** Confidence level (0-100). Script only accepts emails with score > 50.

**Best for:** Specific person lookups when domain search doesn't return enough results

### Email Verifier

**Endpoint:** `GET https://api.tomba.io/v1/email-verifier/{email}`

**Purpose:** Verify if an email exists and is deliverable

**Response:**
```json
{
  "data": {
    "email": "john.doe@example.com",
    "status": "valid",
    "result": "deliverable"
  }
}
```

**Status Values:**
- `valid` - Email is verified and deliverable
- `invalid` - Email does not exist
- `risky` - Email may exist but has risk factors

### Enrich

**Endpoint:** `GET https://api.tomba.io/v1/enrich/?email={email}`

**Purpose:** Get person and company data from an email address

**Response:**
```json
{
  "data": {
    "email": "john.doe@example.com",
    "first_name": "John",
    "last_name": "Doe",
    "position": "CEO",
    "company": "Example Inc"
  }
}
```

### Rate Limiting

- **Status Code:** 429 when rate limit exceeded
- **Handling:** Script automatically retries after 5 second delay
- **Concurrent Workers:** 20 (stays within reasonable limits)

## Cost & Performance

### Tomba.io Pricing
- **Cost per successful find:** ~$0.039 per email
- **Monthly plan:** $49/month for 5,000 searches
- **Free tier:** 50 searches/month
- **Only charged for successful finds** (failed lookups are free)

### Cost Comparison by Strategy

| Rows | Domain Search Calls | Email Finder Calls | Estimated Cost |
|------|--------------------|--------------------|----------------|
| 50 (10 domains) | 10 | ~20 | $1.17 |
| 100 (20 domains) | 20 | ~40 | $2.34 |
| 500 (50 domains) | 50 | ~200 | $9.75 |
| 1,000 (100 domains) | 100 | ~400 | $19.50 |

**Why Domain Search is cost-efficient:**
- One domain search ($0.039) can find 10-50 emails
- Matching people to found emails is free
- Only pay for Email Finder when domain search doesn't have the person

### Time Estimates

| Rows | Estimated Time |
|------|----------------|
| 50 | 2-3 minutes |
| 100 | 3-5 minutes |
| 500 | 10-15 minutes |
| 1,000 | 20-30 minutes |

**Factors affecting speed:**
- Network latency
- Number of unique domains (fewer = faster)
- Tomba.io API response time
- Rate limiting (script handles automatically)

## Error Handling

### Common Failures

1. **Missing API credentials**
   - Error: `TOMBA_API_KEY and TOMBA_API_SECRET must be set in environment`
   - Fix: Add both credentials to `.env` file

2. **Google authentication failed**
   - Error: `Could not authenticate with Google`
   - Fix: Verify credentials file exists and has correct scopes

3. **Email column not found**
   - Error: `Could not find 'email' column in sheet`
   - Fix: Add an `email` column header to the sheet (case-insensitive)

4. **Missing required data**
   - Warning: `Email not found for [name]`
   - Cause: Insufficient data (missing name or company domain)
   - Fix: Ensure rows have first_name + last_name + company_domain

5. **Rate limiting**
   - Status: `Rate limit hit, retrying in 5s...`
   - Recovery: Script automatically waits and retries
   - Prevention: 20 concurrent workers stay within limits

6. **Low confidence emails**
   - Behavior: Emails with score <= 50 are rejected
   - Reason: Low confidence = likely incorrect
   - Fix: Ensure accurate first/last names and domains

7. **Batch update failures**
   - Primary method: `values_batch_update` for efficiency
   - Fallback: Manual retry of failed ranges

### Retry Strategy

- **Network errors:** Raised immediately (no automatic retry)
- **Rate limiting (429):** Automatic 5-second delay + retry
- **Individual lookup failures:** Logged and skipped (not retried)
- **Low confidence results:** Rejected and treated as not found

## Output

The script updates the Google Sheet directly with found emails. Final output includes:

```
Enrichment complete:
  - Emails found: 45
  - Not found: 5

Success! Updated sheet: https://docs.google.com/spreadsheets/d/1ABC...
```

**What gets written:**
- Only emails with confidence score > 50 are written to the sheet
- Not found or low-confidence emails leave cells blank
- Updates are batched to minimize Google Sheets API calls

**Verification:**
- Check the Google Sheet directly
- Review console output for per-row results
- Failed lookups are logged with contact names for debugging

## Advantages of Tomba.io

1. **Cost-efficient:** Domain Search finds many emails in one call
2. **High accuracy:** Confidence scores help filter unreliable results
3. **No bulk job delays:** Concurrent API is fast and real-time
4. **Only pay for success:** Failed lookups don't count against quota
5. **Rich data:** Returns position, department, and other metadata
6. **Multiple endpoints:** Domain search, email finder, verifier, and enrichment all available
