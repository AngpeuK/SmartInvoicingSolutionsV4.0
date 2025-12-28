# Bug Reports

---

## **Bug Report #1 — "Sent for payment" invoice can still be edited and saved**

**Title:** Invoice with status "Sent for payment" is editable (must be read-only)
**Severity:** High — breaks business logic, financial risk
**Priority:** High — core workflow integrity
**Environment:** Smart Invoicing Solutions v4 (local browser)
**Preconditions:** User logged in as qa.user
**Expected Result ID:** D7 — Editing must be blocked for "Sent for payment" invoices

**Steps to reproduce:**

1. Open application
2. Locate invoice with status *Sent for payment*
3. Click **View**
4. Click **Edit**
5. Modify a field (example: Amount)
6. Click **Save**

**Expected Result:** Invoice must be read-only. Saving should not be possible.
**Actual Result:** Editing is allowed and changes are saved.
**Impact:** Risk of modifying processed invoices → incorrect payments and audit issues.

---

## **Bug Report #2 — Login succeeds without a password**

**Title:** Login allowed with correct username without password
**Severity:** High (Security) — authentication bypass
**Priority:** High
**Environment:** Smart Invoicing Solutions v4 — browser
**Requirement Reference:** Empty passwords must be rejected
**Preconditions:** On login page

**Steps to reproduce:**

1. Open login
2. Enter username `qa.user`
3. Leave password empty
4. Click **Sign in**

**Expected Result:** Login should fail with validation message.
**Actual Result:** Login succeeds without password.
**Impact:** Unauthorized access risk → major security flaw.

---

## **Bug Report #3 — "Send for payment" available for New invoices**

**Title:** Button active for New invoices
**Severity:** Medium–High
**Priority:** High
**Environment:** Smart Invoicing Solutions v4
**Requirement:** Must confirm invoice before sending for payment
**Preconditions:** Logged in

**Steps:**

1. Select invoice with **New** status
2. Click *Send for payment*

**Expected Result:** Action disabled for New invoices
**Actual Result:** Action available and executed
**Impact:** Unverified invoice can reach payment workflow.

---

## **Bug Report #4 — "Send for payment" available for Sent for payment invoices**

**Severity:** Medium — duplicate submission risk
**Priority:** High
**Requirement:** Payment should occur only once

**Steps:**

1. Open invoice with status *Sent for payment*
2. Click *Send for payment*

**Expected:** Action disabled
**Actual:** Button active, allows re-sending
**Impact:** Duplicated payment requests possible.

---

## **Bug Report #5 — "Send for payment" available for Settled invoices**

**Severity:** Medium
**Priority:** Medium-High
**Requirement:** Settled = final state

**Steps:**

1. Select *Settled* invoice
2. Click *Send for payment*

**Expected:** Button disabled
**Actual:** Action available
**Impact:** Completed invoices may re-enter workflow.

---

## **Bug Report #6 — "Send for payment" available for Forwarded invoices**

**Severity:** Medium
**Priority:** Medium-High
**Requirement:** Forwarded = already submitted

**Steps:**

1. Open invoice with **Forwarded** status
2. Click *Send for payment*

**Expected:** Action blocked
**Actual:** Button active
**Impact:** Duplicate payment submission possible.

---

## **Bug Report #9 — Deleting already deleted invoice shows success message**

**Severity:** Medium
**Priority:** Medium
**Requirement:** Deleted invoices should not perform actions
**Preconditions:** Invoice already Deleted

**Steps:**

1. Delete invoice
2. Delete again
3. Check logs

**Expected:** Message like *"Already deleted"*
**Actual:** Log says **Marked as deleted** again
**Impact:** Misleading UI and unreliable audit trail.

---

## **Bug Report #10 — Log shows "Confirmed" for Deleted invoice**

**Severity:** Medium-High
**Priority:** Medium
**Requirement:** Deleted invoices must not change state

**Steps:**

1. Delete invoice
2. Run **Confirm** action

**Expected:** Action blocked
**Actual:** Log shows "Updated to Confirmed"
**Impact:** Audit confusion, false status history.

---

## **Bug Report #11 — Log shows "Sent for payment" for Deleted invoice**

**Severity:** Medium
**Priority:** Medium
**Requirement:** Deleted cannot transition

**Steps:**

1. Delete invoice
2. Run *Send for payment*

**Expected:** Warning
**Actual:** Log shows *Sent for payment*
**Impact:** Suggests payment workflow triggered erroneously.

---

## **Bug Report #12 — Log shows "Forwarded" for Deleted invoice**

**Severity:** Medium
**Priority:** Medium
**Requirement:** Deleted = final state

**Steps:**

1. Delete invoice
2. Click *Forward to bank*

**Expected:** Action ignored
**Actual:** Log shows "Forwarded"
**Impact:** Misleading event history.

---

## **Bug Report #13 — Log shows "Settled" for Deleted invoice**

**Severity:** Medium
**Priority:** Medium
**Requirement:** Deleted invoices must not change state

**Steps:**

1. Delete invoice
2. Click *Mark as Settled*

**Expected:** Action blocked
**Actual Result:** Log shows "Settled"
**Impact:** Inaccurate logs damage audit reliability.

---

## **Bug Report #14 — Feedback submission without rating**

**Title:** Rating missing but form submits successfully
**Severity:** Medium–High
**Priority:** High
**Requirement Reference:** Rating must always be selected
**Environment:** Smart Invoicing Solutions v4

**Steps:**

1. Open feedback
2. Enter Name + Email + Message (10+ symbols)
3. Leave **Rating empty**
4. Click Submit

**Expected:** Submission blocked + validation warning
**Actual:** Form submitted successfully
**Impact:** Feedback invalid → data quality reduced.

---