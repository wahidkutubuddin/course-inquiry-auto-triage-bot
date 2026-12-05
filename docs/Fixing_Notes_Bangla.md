# Module 9 — Fixing Notes and Cost

## ১. পরিবর্তনের তালিকা

1. **Claude `temperature` বাদ:** মডেল এই parameter নিতে অস্বীকার করেছিল (HTTP 400: `temperature is deprecated for this model`)। তাই request থেকে সরানো হয়েছে।
2. **`max_tokens` 600 → 1200:** প্রতি Claude call-এ বাড়ানো হয়েছে। তবু একটি লম্বা complaint (test row 16) এখনো কেটে যেতে পারে। এটি সম্পূর্ণ সমাধান নয়।
3. **Output JSON validation:** ছয়টি key, allowed value, Bangla script ও ৮০ শব্দের সীমা যাচাই হয়। প্রথম উত্তর ব্যর্থ হলে একবার retry। retry-ও ব্যর্থ হলে `ai_fallback` লেখা হয় এবং HTTP 202 `manual_review` ফেরত যায় (test 37, pinned data)।
4. **Duplicate check (Claude-এর আগে):** normalized phone + course + message থেকে cyrb53 hash, ২৪ ঘণ্টার window। Duplicate হলে শুধু একটি log row যোগ হয়, এবং HTTP 200 `{"status":"duplicate"}` ফেরত যায়। এই branch-এ Claude, Gmail বা Slack চলে না (test 41, copy workflow)।
5. **PII masking:** Claude call ও log-এর আগে phone ও email `[PHONE]` ও `[EMAIL]` দিয়ে বদলানো হয় (test 04)।
6. **Invalid input:** খালি message বা অসম্পূর্ণ field-এ HTTP 400 ফেরত যায় (test 38, copy workflow)।
7. **Error workflow:** `Module 9 - Workflow Error Alert` তৈরি ও publish করা হয়েছে। Main workflow-র error workflow setting-এ এটি নির্বাচিত (export-এ ID `zXiUqJd1CjolsXr4`)।
8. **Staff alert for sheet lookup failure:** শুধু copy workflow `Module 9 - Timeout and Error Handling Test`-এ যোগ হয়েছে। Main workflow-তে এখনো নেই।

## ২. পরীক্ষার সারাংশ

- **Clean Bangla live run:** production execution 42। Route `support_escalation`, Slack alert ও Runs row যাচাই করা হয়েছে।
- **Wrong API key:** execution 30-এ Claude auth error ও Slack alert যাচাই করা হয়েছে। Terminal-এ client HTTP 500 দেখা গেছে, কিন্তু সেটি কোনো n8n execution-এর সঙ্গে মেলানো যায়নি।
- **Webhook wrong token:** HTTP 403 screenshot আছে (`01_webhook_wrong_token_403.png`)।

## ৩. খোলা সমস্যা

- **Claude request timeout (60 s):** Anthropic node v1-এ এই option নেই। Pending; workflow-level কোনো বিকল্প বসানো হয়নি।
- **429 retry ও timeout:** Anthropic node-এ mock করা যায় না। তাই এগুলো পরীক্ষা করা হয়নি।
- **Duplicate check atomic নয়:** একই মুহূর্তে আসা দুটি submit দুটোই পাস হতে পারে।
- **Gateway credit:** HTTP Request node-এর সঙ্গে n8n Gateway credit সমর্থন যাচাই হয়নি।
- **Gmail:** execution 40-এ unpinned path থেকে একটি Gmail draft তৈরি হয়েছিল। এটি ভুল ছিল; কেউ এটি পাঠাতে বলেননি।
- **Demo video:** duration ও timestamp লেখক এখনো নিজে দেখে যাচাই করেননি।
- **Duplicate screenshot:** `15_duplicate_submission_test.png`-এ দুটি request-এর phone number OCR-এ আলাদা দেখাচ্ছে। মূল image দিয়ে মিলিয়ে দেখতে হবে।

## ৪. খরচের উদাহরণ (Cost)

Rate: low tier input $0.10 / output $0.50 per 1,000,000 token (input ≤ 100,000 হলে)।

- **Execution 36:** input 2,101 × $0.10 / 1e6 = $0.0002101; output 2,334 × $0.50 / 1e6 = $0.0011670। মোট **$0.0013771**।
- **Execution 42 (live, clean Bangla):** input 1,074 × $0.10 / 1e6 + output 1,130 × $0.50 / 1e6 = **$0.0006724**।

Invalid input ও duplicate-এর খরচ শূন্য। Usage না পাওয়া গেলে cell ফাঁকা রাখা হয়।
