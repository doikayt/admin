# A Primer on Not-For-Profit Fundraising for GPL Open Source Projects

**Assumptions:** This primer assumes the founder is pursuing a strictly 
non-commercial, not-for-profit structure, incorporating or operating in **California**, 
and intends to release **all project code under the GPL**.  We developed this 
primary assuming that the majority of our overseas compensated contributors 
reside in African countries.


### Agenda / Executive Summary

1. [**Forming Your Own 501(c)(3)**](#1-forming-your-own-501c3-in-california) (California specifics, costs, legal vs. DIY).

2. [**Fiscal Sponsorship under a 501(c)(3)**](#2-fiscal-sponsorship-under-a-501c3) (Model A vs. Model C, IP, accounting, and audits).

3. [**Fiscal Hosting under a 501(c)(6)**](#3-fiscal-hosting-under-a-501c6) (Speed, corporate vs. foundation funding, IP retention).

4. [**The GPL & IP Dynamic**](#4-the-gpl-and-ip-dynamic) (Why GPL changes the risk profile and the need for CLAs).

5. [**Combining Models**](#5-combining-models) (How to mix a fiscal host with a fiscal sponsor).

6. [**Founder Compensation & Justification**](#6-founder-compensation--justification-all-models) (How to get paid across all models and audit trails).

7. [**Employing Low-Cost Overseas Contractors**](#7-employing-low-cost-overseas-contractors-africa-focus) (Local market rates, tax forms, and compliance).

8. [**Addendum: Open Collective & Leaving a Host**](#addendum-the-open-collective-model--off-boarding) (E2C model, operational benefits, and off-boarding).

---

### 1. Forming Your Own 501(c)(3) in California

This route provides absolute autonomy and full copyright ownership of your project. In California, it requires filing Articles of Incorporation with the Secretary of State ($30 fee), applying to the IRS for tax-exempt status (Form 1023 fee of $600, or $275 for the streamlined 1023-EZ), and registering with the state Attorney General. The timeline ranges from **three months to over a year**.

* **Legal Fees vs. LegalZoom:** A service like LegalZoom handles mechanical filings for as little as **$99 plus state fees**, but provides no governance strategy. A **nonprofit attorney** costs **$2,500 to $7,500** for a flat-fee package (or $385–$925/hour). Hire a lawyer if you have complex governance needs, need help drafting the IRS 1023 narrative, or want to navigate California’s strict charitable trust regulations. 

*[Back to Agenda](#agenda--executive-summary)*

---

### 2. Fiscal Sponsorship under a 501(c)(3)

You borrow an existing charity's tax-exempt infrastructure (typically costing 5–10% of donations), unlocking tax-deductible individual donations and foundation grants immediately.

* **Model A (Comprehensive):** Your project becomes an integrated program. You become an employee, the sponsor assumes liability, and **the sponsor holds the copyright to your specifically delineated project code**. You lose the right to relicense future versions. 

    * *Financial Control & Accounting:* The sponsor has ultimate legal control and discretion over all funds. All donations go directly into the sponsor's bank accounts. You do not have your own bank account; you submit expense requests for reimbursement or bill payment. 

    * *Founder Compensation (Salary):* You typically become a **W-2 employee** of the sponsor. Your living salary is handled through the sponsor’s **payroll system** (with standard tax withholding), not as a discretionary expense reimbursement. The sponsor’s board must approve your salary as "reasonable" to maintain their 501(c)(3) compliance.

    * *Audit Requirements:* The sponsor handles all bookkeeping, tax filings (Form 990), and independent audits. Your project's finances are rolled into the sponsor's annual audit, meaning your administrative burden is very low, but you have zero financial autonomy.

* **Model C (Pre-Approved Grant):** You remain a separate legal entity. The sponsor receives funds and re-grants them to you. **You retain copyright ownership** and full flexibility over future licensing decisions.

    * *Financial Control & Accounting:* You maintain your own bank accounts and handle your own bookkeeping. The funds are restricted—you can only spend the grant money on the specific project deliverables outlined in the pre-approved grant agreement. 

    * *Audit Requirements:* You are subject to the sponsor's grant reporting requirements (e.g., submitting receipts and progress reports). While you may not need a full independent audit depending on the grant size, you must maintain meticulous records to prove to the sponsor that funds were spent legally and according to the contract.

*[Back to Agenda](#agenda--executive-summary)*

---

### 3. Fiscal Hosting under a 501(c)(6)

Hosts like Open Source Collective (OSC) offer the fastest administrative path—bank account, invoicing, and bookkeeping—usually for a 10% fee, without IRS delays. While individual donations are not tax-deductible, **corporate donors can deduct contributions as an ordinary business expense (e.g., marketing or R&D)** regardless of the host's tax status. The critical disadvantage is exclusion from the **foundation grant market**: many grantmakers' charters legally require funding only 501(c)(3) entities. Notably, unlike Model A, fiscal hosts generally **do not take ownership of your IP**; you retain the rights to your code.

*[Back to Agenda](#agenda--executive-summary)*

---

### 4. The GPL and IP Dynamic

Because you are committed to the **GPL**, the most common fear about fiscal sponsorship—a sponsor "stealing" the code and making it proprietary—is legally neutralized. The GPL is irrevocable for released versions; no one can take the existing code private. However, **copyright ownership still dictates who controls the project's future**. Under Model A, the sponsor holds the copyright, meaning they control future licensing decisions (e.g., adopting future GPL versions). Under Model C, a fiscal host, or your own 501(c)(3), you retain this stewardship.

* **Contributor License Agreements (CLAs):** Even if you retain copyright, the moment you accept a pull request, *the contributor* owns the copyright to their contribution. To retain the absolute right to relicense or enforce the license later, you must require contributors to sign a CLA assigning their rights to you or your entity.

*[Back to Agenda](#agenda--executive-summary)*

---

### 5. Combining Models

You can generally combine a fiscal hosting relationship (e.g., for daily community donations) with a fiscal sponsorship agreement (e.g., for tax-deductible grants). 

* **Model C makes this easy:** Because you remain a separate legal entity, you can easily receive re-grants from a sponsor while using a host for other funds.

* **Model A makes this hard:** Because the sponsor owns your project and assumes liability, they usually demand that *all* funds flow through their infrastructure. 

* **Always check for "no outside money" clauses** in your sponsorship agreement. You cannot have two fiscal hosts simultaneously on the Open Collective platform, but a host like OSC allows you to hold funds outside their platform.

*[Back to Agenda](#agenda--executive-summary)*

---

### 6. Founder Compensation & Justification (All Models)

Regardless of the funding model, the IRS requires that compensation for founders and key personnel be **reasonable and necessary**. If you cannot justify your salary, the IRS can classify the excess as a taxable "excess benefit transaction," resulting in excise taxes and potential loss of tax-exempt status.

**Establishing a Justifiable Rate:** You must gather **comparability data**—evidence of what "like enterprises under like circumstances" pay for similar work. Your past W-2s can be included as evidence of your market history, even from for-profit companies, provided the technical duties are comparable. Supplement this with broader market data (salary surveys, Form 990s from similar nonprofits). Your board (or the sponsor's board) must approve the rate in advance, with the founder recusing themselves from the vote.

**How the Mechanism Works by Model:**

* **DIY 501(c)(3) & Model C:** You are paid by **your own legal entity**. The grant budget must include a personnel line item with a narrative justifying the rate. You run payroll or take owner draws through your own entity.

* **Model A:** You become a **W-2 employee** of the sponsor. The sponsor handles payroll and withholding, but their board must approve your salary.

* **Fiscal Host:** You typically submit an **invoice** to the host as an independent contractor or stipend recipient. You must still justify the rate if audited.

**Time Tracking & Audit Requirements:** Under all models, you must track hours contemporaneously (via timesheets) and map them to approved project milestones. If paid from restricted grant funds, you must prove paid hours were spent on allowable grant activities. Auditors will require timesheets, payroll records, progress reports, and the board's compensation approval to prove the expense was justified.

*[Back to Agenda](#agenda--executive-summary)*

---

### 7. Employing Low-Cost Overseas Contractors (Africa Focus)

Hiring engineers in lower-cost regions is an effective strategy for maximizing your budget, but it requires specific compliance.

**Rate Justification:** The IRS requires pay to be reasonable for "like services by like enterprises." For an engineer in Africa, you must benchmark against **local market rates** for comparable technical roles, not U.S. salaries. Document this with regional salary surveys, local industry reports, and a board-approved budget line item explaining the geographic market.

**Tax & Forms:** Payments to foreign contractors are generally **foreign-source income**, meaning a U.S. fiscal host or sponsor does not withhold U.S. taxes. However, if a contractor is paid **$600 USD or more per year**, the host must collect a **W-8BEN** (individual) or **W-8BEN-E** (company). This declares they are not a U.S. taxpayer; they pay taxes in their home country.

**Audit Trail:** To defend the rate, maintain: (1) the local market data used for benchmarking, (2) the board-approved budget line item showing the local rate, (3) the contractor's invoices describing the work, and (4) the signed W-8BEN forms.

**Model Nuances:** 

* **Model A:** The sponsor is the legal employer and may require an Employer of Record (EOR) service (like Deel) for foreign contractors, adding admin fees.

* **Model C:** Your entity contracts directly with the engineers; you must include rate justification and tax forms in your grant reporting.

* **Fiscal Host:** The host is the payer; you submit invoices through the platform, and they handle the W-8BEN collection and payment.

*[Back to Agenda](#agenda--executive-summary)*

---

### Addendum: The Open Collective Model & Off-Boarding

**The "Exit to Community" Case Study**

While your focus is on funding *your* project, Open Collective provides a macro-level case study. Originally venture-backed, the platform executed an **"Exit to Community" (E2C)** in 2024. Open Source Collective (OSC) led a buyout to transfer the platform to the **Open Finance Consortium (OFiCo)**, a 501(c)(6) governed by its users. To sustain itself without VC capital, they rely on **optional platform tips** during the donation flow, projected to cover over half of their annual maintenance costs. Using Open Collective provides a transparent public ledger for your project, building massive trust with donors. You can join their community via **discord.opencollective.com**.

**How Easy is it to Move Off a Fiscal Host?**

Leaving an Open Collective fiscal host is designed to be low-friction ("No lock-in!"), but requires administrative steps:

1. **Zero the Balance:** You must reduce your Collective's balance to zero. This is typically done by having your new host file an expense claim for the total balance, or manually withdrawing the funds to your own bank account.

2. **Remove the Host:** Once the balance is zero, go to Settings > Fiscal Host and click "Remove Host." You can then apply to a new host.

3. **Friction Points:** You cannot move to a host with a different currency if you have transaction history. While Stripe recurring donations can often be re-authorized, **PayPal subscriptions usually require donors to manually re-subscribe**. Finally, ensure your new host (e.g., OSC) accepts your governance structure (OSC, for example, requires your GitHub to be under a community organization, not a personal account).

*[Back to Agenda](#agenda--executive-summary)*
