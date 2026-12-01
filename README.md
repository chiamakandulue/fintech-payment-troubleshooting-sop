# SOP: Investigating Failed Payments & API Synchronization Delays

**Document Owner:** Chiamaka Sarah Ndulue  
**Category:** Technical & Customer Support Operations  
**Target Audience:** Tier 1 & Tier 2 Customer Support Specialists  

---

## 1. Purpose
This Standard Operating Procedure (SOP) provides a structured workflow for diagnosing failed bank transfers, wallet funding delays, and API/webhook synchronization issues. Following this checklist ensures rapid resolution for users and reduces incomplete escalations to Engineering and Finance teams.

---

## 2. Information to Gather First
Before investigating in the admin dashboard or escalating, verify and collect the following details from the user or ticket:
* **User ID / Registered Email or Phone Number**
* **Transaction Reference ID** (Internal Reference & External Processor Reference, if available)
* **Transaction Type** (Inbound Deposit, Outbound Transfer, Card Payment, Bill Payment)
* **Amount & Currency**
* **Date & Exact Timestamp**
* **Screenshot of Error Message** (if applicable)

---

## 3. Diagnostic Workflow (Step-by-Step)

### Step 1: Check Internal Ledger vs. Payment Processor Status
1. Locate the transaction in the **Internal Admin Dashboard** using the Transaction Reference ID.
2. Compare the **Internal Status** against the **Payment Gateway/Processor Status**:
   * **Scenario A: Debited internally, `FAILED` at Processor**  
     * *Cause:* The payment gateway rejected the request before processing, or the recipient bank timed out.  
     * *Action:* Verify whether an automated reversal has triggered. If not reversed within the SLA window (e.g., 24 hours), tag for Finance/Operations reconciliation.
   * **Scenario B: `SUCCESS` at Processor, `PENDING` internally (Webhook/API Sync Delay)**  
     * *Cause:* The payment processor completed the transaction, but the webhook notification failed to update the user's wallet/ledger.  
     * *Action:* Trigger a manual status re-query/webhook retry if available on the admin dashboard. If the status remains stuck, escalate to Technical Support/Engineering with the processor's success receipt.
   * **Scenario C: `FAILED` internally, No Debit Recorded**  
     * *Cause:* User-side error (insufficient funds, incorrect account details, daily limit exceeded, or network drop before initiation).  
     * *Action:* Explain the exact decline reason clearly to the user and guide them on how to retry.

### Step 2: Check for Known Outages or Bank Downtime
* Review the internal `#incidents` or `#status-updates` channel to confirm whether a specific partner bank or payment rail is experiencing degraded performance.
* If a known incident is active, link the ticket to the master incident thread and provide the user with a realistic update timeframe.

---

## 4. Customer Communication Guidelines
* **Acknowledge & Validate:** Confirm receipt of the exact transaction details and reassure the user that their funds are traceable.
* **Set Concrete Timeframes:** Avoid vague phrases like *"as soon as possible."* Provide clear check-in windows (e.g., *"I am investigating this with our payment operations team and will update you within 30 minutes"*).
* **Translate Technical Jargon:** Never send raw API error codes (e.g., `504 Gateway Timeout` or `Webhook_Ack_Failed`) directly to a customer. Translate them into plain, reassuring language explaining what happened and what the next step is.

---

## 5. Engineering Escalation Template
If the issue requires Tier 3 / Engineering intervention (such as stuck webhooks, duplicate debits, or API 500 errors), escalate using this exact format:

```text
**Summary:** [Brief description, e.g., Inbound transfer succeeded on processor but wallet balance not updated]
**User ID:** [Insert ID]
**Transaction Reference:** [Internal Ref] / [Processor Ref]
**Timestamp (UTC):** [YYYY-MM-DD HH:MM]
**Expected Behavior:** Wallet should be credited upon processor webhook confirmation.
**Actual Behavior:** Processor shows `SUCCESS`, internal dashboard remains stuck in `PENDING`.
**Troubleshooting Done:** Verified processor receipt, attempted manual status re-query (returned timeout).
**Impact Level:** [Single User / Multiple Users Affected]
