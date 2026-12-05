# Module 9 — Course Inquiry Auto-Triage Bot (n8n + Claude): Submission

This folder is the submission package. It explains how to import and configure the n8n workflows. No credential values, tokens or API keys are stored in any file here.

**Status key:** "Verified" = checked in the export, the Google Sheet or a screenshot. "Pending" = not configured or not verified.

## 1. Files

| File | What it is |
|---|---|
| `workflows/Main_Workflow.json` | Main n8n workflow export, ready to import. No credential values or instance metadata. Credentials are set by name (section 2). |
| `workflows/Error_Workflow.json` | Error-handler workflow export, credential-free. |
| `docs/Final_Test_Table.csv` | Test table: test cases, expected and actual results, evidence file names, execution IDs. Also kept as a Google Sheet. |
| `docs/Fixing_Notes_and_Cost.pdf` | One-page change log, open issues and cost example. Source text: `docs/Fixing_Notes_Bangla.md`. |
| `images/Workflow_Overview.png` | Main workflow canvas. |
| `bonus/` | Optional Lovable front-end bonus: README with links and scope notes. Bonus video is on Google Drive, not in the repo. |
| `evidence/` | Screenshots referenced by the test table, including the three manual production runs (46, 47, 48). |
| Demo video | Google Drive (not stored in this repo): https://drive.google.com/file/d/1h1gydxzK6R9iflw1hPgakU0-ACRKEfZO/view . See section 10. |
| Full recordings | Google Drive folder with all test recordings: https://drive.google.com/drive/folders/1UfTKju9xzoWQNQEBdbdLnHQBtEARHiv- |

## 2. Credentials to set after import

Set each credential in the n8n credential manager. Values are never stored in this folder.

| Credential name in n8n | Type | Used by |
|---|---|---|
| Header Auth account | Header Auth, header `X-Course-Token` | Course Inquiry Webhook |
| Google Sheets account | Google Sheets OAuth2 | All Sheets nodes |
| Slack account | Slack OAuth2 | Slack Support Alert, Slack Hot Lead Alert, Slack Error Alert |
| Gmail account | Gmail OAuth2 | Create Gmail Draft |
| Anthropic API (not in the export) | Anthropic API key | Claude Course Inquiry Triage, Claude Retry Triage |

Both Claude nodes need a credential on the receiving instance (Anthropic key, or a supported Gateway connection).

## 3. Import steps

1. Import `workflows/Error_Workflow.json` first, then configure its Slack node.
2. Import `workflows/Main_Workflow.json`.
3. Set the credentials in section 2.
4. In the main workflow Settings, select the imported error workflow.
5. Share the Google Sheet (section 4) with the account used in the Sheets credential, with edit access.
6. Activate the workflow on the receiving instance when ready.

Workflow IDs differ between instances. Original development IDs: main `k738R1mIZckU6lIz`, error `zXiUqJd1CjolsXr4`.

## 4. Google Sheets

Spreadsheet: `Module 9 - Course Inquiry Log` (ID `1gFTgZ_X5L-Q2RraPF-1PRYIsbz3Szq0xIynMnO8nzLk`).

- **Runs:** `timestamp`, `execution_id`, `input_json`, `claude_output`, `route_taken`, `reason`, `input_tokens`, `output_tokens`, `estimated_cost_usd`, `intent`, `lead_score`, `language`, `needs_human`, `dedupe_key`, `remarks`.
- **Hot:** hot-lead rows.
- **Courses:** one row per course and batch. Current row: AI Automation, batch 15, regular fee 7800 BDT, advertised fee 4680 BDT (40% discount), `verified_on` 2026-12-04. `offer_end_date` and `installment_terms` are empty, so the bot tells students the team will confirm them.

## 5. Slack and Gmail

- `#support-escalation` (ID `C0CP4FUA406`): support escalation alerts and workflow error alerts.
- `#sales-hot-leads` (ID `C0CP16KA9CM`): hot-lead alerts.
- Gmail: a draft is created only on the medium route. Drafts are never sent automatically. Gmail sending was not tested.

## 6. Webhook endpoints

- Production: `https://module9.app.n8n.cloud/webhook/course-inquiry-triage`
- Test: `https://module9.app.n8n.cloud/webhook-test/course-inquiry-triage` (works only while the editor listens for test events)
- Method: POST, JSON body with `name`, `phone`, `email`, `course_interest`, `message`.
- Header: `X-Course-Token`, value stored in the Header Auth credential.

| HTTP | Body | Meaning |
|---|---|---|
| 200 | `{"accepted":true}` | Valid inquiry |
| 200 | `{"status":"duplicate"}` | Same inquiry within 24 hours |
| 202 | `{"status":"manual_review"}` | AI output failed validation twice |
| 400 | `{"error":"invalid_input","missing_fields":[...]}` | Invalid input |
| 403 | — | Wrong token (observed in test 01) |

## 7. Configuration (Triage Config node)

| Key | Value | Meaning |
|---|---|---|
| `hot_min` | 7 | Lead score at or above this is hot |
| `medium_min` | 4 | Lead score at or above this (below `hot_min`) is medium |
| `course_batch` | 15 | Batch used for the Courses lookup |
| `duplicate_window_hours` | 24 | Duplicate window |
| `rate_threshold_tokens` | 100000 | Input tokens above this use high-tier rates |
| `rate_input_low` / `rate_output_low` | 0.10 / 0.50 | USD per 1,000,000 tokens, low tier |
| `rate_input_high` / `rate_output_high` | 0.50 / 2.50 | USD per 1,000,000 tokens, high tier |

## 8. Model, retry and PII

- Model: `claude-haiku-5-5`. `temperature` is not sent (the model returned HTTP 400 when it was).
- `max_tokens`: 1200 per call (was 600). A long complaint can still be cut off.
- Retry: `Retry On Fail` is on for both Claude nodes, max tries 2, wait 5000 ms. On final error, the workflow stops and the error alert fires.
- Validation: six keys, allowed values, Bangla script, 80-word limit. One retry on failure, then `ai_fallback` with HTTP 202.
- PII: phone (including Bangla digits and +880 forms) and email are replaced with `[PHONE]` and `[EMAIL]` before any Claude call and before logging. Raw phone numbers are not stored in Runs.
- Duplicate key: cyrb53 hash of normalized phone, course and message. cyrb53 is not cryptographic; an HMAC with a server-side secret is a pending improvement.

## 9. Known limits and pending items

- **Claude request timeout (60 s): Pending.** The Anthropic node (v1) has no timeout option.
- **429 retry and timeout:** not testable with this node (no mock base URL). Not verified.
- **Invalid key:** Claude auth error reaches the Slack alert (verified, execution 30). The client receives HTTP 500 in that test. This is a design issue, not an assignment requirement.
- **Staff alert for sheet failures:** present only in the copy workflow `Module 9 - Timeout and Error Handling Test`, not in the main workflow.
- **Duplicate check** is not atomic.
- **Gateway credits** for the HTTP Request node: not verified.
- **Curl runs during the wrong-key test** hit the production path `/webhook/course-inquiry-invalid-key-test`. No matching n8n execution was found for them.
- **Execution 47 routing:** lead score 9 with `needs_human` true sets both the hot route and the support flag. Runs `route_taken` shows `support_escalation`, a Hot row was written, and alerts went to both `#sales-hot-leads` and `#support-escalation`. This is the current behaviour, not a separate fix.
- **Manual production runs (46, 47, 48):** run by hand on the production webhook. Gmail draft for 46 was created, not sent. No Gmail send was tested.
- **Intent labels:** the Runs sheet `intent` column stores Bangla display labels (for example `price` shows as কোর্সের মূলসংক্রান্ত প্রশ্ন), while `claude_output` keeps the English enum. Reviewers should check against `claude_output`.
- **Duplicate screenshot** (`15_duplicate_submission_test.png`): phone numbers differ between the two requests in OCR. Check against the original image.

## 10. Demo video

The demo video is not stored in this repo, by design. It is in the Google Drive assignment folder (link in section 1). This README does not list video timestamps; each test in `docs/Final_Test_Table.csv` has its execution ID and screenshot in `evidence/` instead.

## 12. Lovable bonus (optional)

See `bonus/README.md` for the Lovable front-end bonus, its Drive video link and scope notes. The core assignment does not depend on it.

## 11. How to run one test (macOS zsh)

This creates a real inquiry on production. Use the test URL for a dry run.

```zsh
(
  read -rs 'course_token?Webhook token: '
  echo
  curl -sS -w '\nHTTP %{http_code}\n' \
    'https://module9.app.n8n.cloud/webhook/course-inquiry-triage' \
    -H 'Content-Type: application/json' \
    -H "X-Course-Token: $course_token" \
    --data '{"name":"Demo Student","phone":"01000000061","email":"rima.demo@example.com","course_interest":"AI Automation","message":"What is the batch 15 course fee?"}'
)
```

A valid input returns HTTP 200 with `{"accepted":true}`. An identical repeat within 24 hours returns `{"status":"duplicate"}`.
