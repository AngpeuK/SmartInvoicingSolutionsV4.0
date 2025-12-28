# **3.1 Testing Approach and Goals**

My understanding of the testing mission is to ensure that the Smart Invoicing Solutions prototype functions according to business requirements, supports the expected invoice workflow, and provides a reliable experience for end users who work with financial documents. The goal is not only to identify defects, but also to evaluate risks, usability, validation behavior, and workflow logic in order to improve product quality.

My approach combines **functional testing + exploratory testing**.
First, I verify core functionality step-by-step, then explore the system freely to understand behavior, workflow logic, and risk areas. Later, I convert findings into repeatable checklists, negative tests, and structured documentation. Primary focus is given to authentication, invoice list behavior, editing, confirmation rules, bulk operations, and feedback form. After core flow validation, I expand to edge cases, negative input, workflow restrictions and error handling.

As a QA Specialist, my priorities are:

* verify correctness of business logic and workflow
* ensure invoice state integrity and prevent invalid transitions
* check system behavior under both valid and invalid inputs
* detect critical risks early, especially financial, security and audit-related ones

Collaboration with the development team is built on **fast feedback and transparency**.
I would communicate issues clearly through reproducible bug reports, discuss potential risks early with developers/PO, clarify requirements when behavior is uncertain, and share testing results iteratively. The goal is not only to find bugs, but to contribute to building a reliable product through shared understanding and constructive communication.

---

# **3.2 Example Test Plan**

## **Scope & Objectives**

Scope covers functional testing of the front-end prototype of Smart Invoicing Solutions.

Main objectives:

* verify invoice management functionality works as intended
* validate authentication and invoice list behavior
* test invoice editing and read-only restrictions
* evaluate bulk actions and workflow transitions
* check feedback form validation and successful submission
* identify defects, risks, inconsistencies and usability issues

Focus areas: **functionality, workflow logic, UI behavior, validation, negative testing**

---

### **Key Functionalities to be Tested**

| Area               | Features to Test                                         |
| ------------------ | -------------------------------------------------------- |
| Authentication     | valid/invalid login, empty fields                        |
| Invoice List Page  | table display, columns, selection, bulk activation       |
| Invoice Details    | view invoice, editing, save behavior, read-only states   |
| Status Transitions | Confirm → Sent for payment → Forwarded/Settled → Deleted |
| Bulk Actions       | confirm, send, forward, settle, delete, export           |
| Validation         | invalid input, workflow restriction checks               |
| Feedback Form      | rating/message validation, success confirmation          |

---

### **Out of Scope**

Due to prototype limitations and missing backend:

* automatic email→invoice extraction
* 30-minute background job execution
* persistent data storage beyond browser session
* integration with external payment systems
* performance, load, and security penetration tests

These areas may require further testing in later development phases.

---

# **3.3 Risk Assessment & Bug Reporting**

Testing revealed risks in workflow correctness, authentication, logging and validation.

---

### **1. Workflow & Business Logic Risks**

**Risk:** invoices can move to payment stage from invalid states

* New, Sent for payment, Settled, Forwarded invoices still allow "Send for payment"
* breaks lifecycle logic, bypasses approval process

**Impact:** High — risk of unapproved/duplicate payments
**Priority:** High
**Related Bugs:** #3, #4, #5, #6
**Summary:** "Send for payment" active for non-eligible statuses.

---

**Risk:** "Sent for payment" invoices remain editable

* critical post-processing changes allowed

**Impact:** High — data integrity & financial accuracy risk
**Priority:** High
**Related Bug:** #1
**Summary:** Sent invoices must be read-only but remain editable.

---

### **2. Security & Authentication Risks**

**Risk:** login succeeds without password input

**Impact:** High — unauthorized access possible
**Priority:** High
**Related Bug:** #2
**Summary:** Missing password validation allows bypassing authentication.

---

### **3. Audit & Traceability Risks (Logs)**

**Risk:** actions on Deleted invoices generate success logs

* system shows "Updated to X" even when no state change happens

**Impact:** Medium–High — logs become unreliable for audit
**Priority:** Medium
**Related Bugs:** #9, #10, #11, #12, #13
**Summary:** Misleading status messages break audit transparency.

---

### **4. Validation & Feedback Risks**

**Risk:** feedback submits without rating despite requirement

**Impact:** Medium–High — requirement violation, low-quality feedback
**Priority:** High
**Related Bug:** #14
**Summary:** Rating field validation missing.

---

### **Why these issues matter**

If unfixed:

* invoices may be processed incorrectly or twice
* financial records become unreliable
* unauthorized access could expose sensitive data
* logs lose trustworthiness for audits & investigations
* feedback quality decreases

Fixes directly improve security, workflow safety and reliability.

---

# **3.4 Functionality & Usability Improvement Suggestions**

1. Clarify input format rules (Amount, Currency, Country, Due date)
2. Add sorting & filtering for invoice list
3. Define unified UI formatting & alignment standards
4. Improve logs — show correct feedback for invalid actions
5. Enforce logical workflow transition order
6. Restrict editing for Forwarded & Settled invoices
7. Add validation rules for Name/Email inputs in feedback form
8. Add Logout option for session security
9. Add permanent Delete/Archive for unnecessary invoices

---

# **3.5 AI Assistance in Testing**

AI was used as a supporting tool during this assignment to structure documentation, format checklists, prepare bug report templates, and organize the final report. All testing activities, verification steps, and defect discoveries were performed manually by me based on actual system behavior. AI did **not** detect bugs — it only helped accelerate writing tasks, reduce formatting time, and improve clarity of documentation.

Using AI enabled me to focus more on exploratory testing, analysis, and evaluation of workflow logic rather than spending time on repetitive structuring tasks.

---