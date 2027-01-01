# LOS-LMS_Flow
[LOS & LMS Real-Time Workflow (Oracle FLEXCUBE).pdf](https://github.com/user-attachments/files/36958777/LOS.LMS.Real-Time.Workflow.Oracle.FLEXCUBE.pdf)

# **Complete Banking QA Interview Preparation: Lemon Spoon Method 🍋**

Hari, we will approach this as a senior Banking QA engineer training a junior tester.

Your goal is not just to memorize banking definitions. Your goal is to understand:

1. What each banking concept means.
2. How it works in a real banking application.
3. What a QA engineer needs to validate.
4. How to identify test scenarios from a BRD.
5. How to convert scenarios into detailed test cases.
6. How to explain everything confidently in an interview.

I'll use simple language, practical examples from **LOS, LMS, Oracle FLEXCUBE, CASA, payments and core banking**.

I'll follow the topics in your uploaded interview preparation notes.&#x20;

Pasted text(1).txt



## **Part 1: First understand how a bank works**

Before testing a banking application, understand the basic architecture.

[Core Banking: Progressive Migration in Practice; What is the stablecoin sandwich?; Embedded finance is easy to understand, harder to execute well in practice;](https://images.openai.com/static-rsc-4/Ht8WQsl5e-V1OqOAgsYXOxZIIZvr0IWjlCQDacu1cFLe31hRIQTVzzka-HNn1VVKdkct_KzYjibOHQOANeVS7Dh9Ki5dKbWZN0qfTNbBXo7oFSyRT08AKb2IPS2SRLj6zGEjoMtX_yvWOdurbsXqmx9ySLzyG0djFzymkckw8co?purpose=inline)

[fintechwrapup.com](https://www.fintechwrapup.com/p/core-banking-progressive-migration?utm_source=chatgpt.com)

Imagine a customer wants a personal loan of ₹5 lakh.

Several applications work together:

| Application    | Responsibility                                      |
| -------------- | --------------------------------------------------- |
| LOS            | Captures and processes loan applications            |
| LMS            | Manages loan repayment and servicing                |
| FLEXCUBE       | Core banking, accounts, transactions and accounting |
| CASA           | Customer savings/current accounts                   |
| Credit Bureau  | Provides credit history and score                   |
| KYC system     | Verifies customer identity                          |
| Payment system | Transfers money to the customer                     |

**Real-time example:**

Customer applies for a ₹5 lakh personal loan.

1. LOS captures the application.
2. KYC verifies the customer's identity.
3. Credit bureau checks the CIBIL score.
4. Underwriting checks income, FOIR and eligibility.
5. Bank sanctions the loan.
6. FLEXCUBE/LMS processes loan account creation and disbursement.
7. Customer receives the money.
8. LMS calculates EMI and tracks repayments.

**QA responsibility:** Verify that information is transferred correctly between all these systems and that every business rule works as expected.

# **Part 2: Agile and fundamental testing concepts**

## **1. Retrospective meeting**

**Lemon spoon explanation:**

Imagine five people are preparing lemon rice.

After preparing it, they discuss:

- What went well?
- What went wrong?
- What can we improve next time?

This is a retrospective meeting.

**In banking QA:**

Suppose your team completed a two-week sprint.

During the sprint:

- Developers delivered the build late.
- QA received unclear requirements.
- The test environment was unavailable.
- Several defects were reopened.

During the retrospective, you discuss these problems and suggest improvements.

**Interview answer:**

A retrospective is an Agile meeting conducted at the end of a sprint to discuss what went well, what went wrong and what improvements can be implemented in the next sprint.

As a QA engineer, I discuss issues such as delayed builds, unclear requirements, environment problems and defect leakage.

## **2. SDLC and STLC**

[𝐒𝐃𝐋𝐂 𝐯𝐬 𝐒𝐓𝐋𝐂: 𝐊𝐞𝐲 𝐃𝐢𝐟𝐟𝐞𝐫𝐞𝐧𝐜𝐞𝐬 𝐢𝐧 𝐒𝐨𝐟𝐭𝐰𝐚𝐫𝐞 𝐓𝐞𝐬𝐭𝐢𝐧𝐠 | Kushal Parikh](https://images.openai.com/static-rsc-4/qERNPUgfNeSwHMHPHYUWHOy-HKG2R9X28cHF3FCmuYRt6GbWhezJ4Ifu3wwnd4_JiTLADOYdZ1Om8yucWGZGRASda-aQYuJhV-2j3EWVLK-oNxONQve7YLZVY5z0A1iaIV0py1neKgu5jcYr6grAQOnOjlpayLRKEtVlKPeJieU?purpose=inline)

[linkedin.com](https://www.linkedin.com/posts/kushalparikh11_softwaretesting-qa-manualtesting-activity-7351505983220740098-wkmF?utm_source=chatgpt.com)

**SDLC = Software Development Life Cycle**

It explains how software is developed.

1. Requirement gathering.
2. Requirement analysis.
3. Design.
4. Development.
5. Testing.
6. Deployment.
7. Maintenance.

**STLC = Software Testing Life Cycle**

It explains how testing is performed.

1. Requirement analysis.
2. Test planning.
3. Test scenario identification.
4. Test case preparation.
5. Test environment setup.
6. Test execution.
7. Defect reporting.
8. Test closure.

**Banking example:**

A bank wants to introduce a new personal loan product.

- Business team prepares requirements.
- Developers implement the loan application.
- QA prepares test scenarios and cases.
- QA tests loan eligibility, CIBIL, FOIR and EMI.
- Defects are fixed and retested.
- Application is released.

## **3. Boundary Value Analysis (BVA)**

BVA means testing values at the boundaries of an input field.

Suppose a bank allows personal loans between ₹1 lakh and ₹15 lakh.

**Loan amount validation**

₹99,999

Invalid

₹1,00,000

Valid

₹1,00,001

Valid

₹14,99,999

Valid

₹15,00,000

Valid

₹15,00,001

Invalid

**How to identify BVA scenarios from BRD:**

Look for words such as:

- Minimum
- Maximum
- Between
- Greater than
- Less than
- At least
- Up to

Whenever you find a numerical limit, think about BVA.

Other banking examples:

- Customer age: 21–60.
- Loan tenure: 12–60 months.
- CIBIL score: minimum 650.
- Mobile number: exactly 10 digits.

## **4. Equivalence Partitioning**

Instead of testing every possible value, divide the input into groups.

Example: Loan amount ₹1 lakh to ₹15 lakh.

| Partition     | Example  | Expected |
| ------------- | -------- | -------- |
| Below minimum | ₹50,000  | Invalid  |
| Valid range   | ₹5 lakh  | Valid    |
| Above maximum | ₹20 lakh | Invalid  |

**Difference:**

- BVA tests boundary values.
- Equivalence Partitioning tests representative values from groups.

# **Part 3: Loan Origination System (LOS)**

## **5. What is LOS?**

LOS stands for Loan Origination System.

It is an application used by banks to process a customer's loan application from initial enquiry until disbursement.

Imagine a customer walking into a bank asking for a personal loan of ₹5 lakh.

The bank needs to verify the customer, income, credit score and repayment capability before approving the loan.

LOS manages this entire process.

## **6. Complete loan lifecycle**

[Build a Dynamic Loan Management System: Lending & Loan Origination Software Solutions](https://images.openai.com/static-rsc-4/iye-N-VOMKI5KzpqT_4scSRFSynQmJfw25uHfgbi5SqeTpPsNyIAYSuXmPXJRvtwhx9tIfVQfTuzmh4lwv4kuijeynTL4hFSUEl5Lqz1xfc1pBhnXNG-tQicLL9_it6wKaRe-VQKqZ9eTkh1uBFpFCZ0P16UALkSuH4dD4Hho3k?purpose=inline)

[iserveu.in](https://iserveu.in/blog/lending/2024/11/28/loan-management-platform-for-nbfcs-and-banks/?utm_source=chatgpt.com)

1. **Lead Generation**

   Customer enquiry is captured.

   Example: Customer requests a personal loan of ₹5 lakh.

   QA validates name, mobile number, product and mandatory fields.
2. **QDE (Quick Data Entry)**

   Basic customer details are captured.

   Example: Name, PAN, mobile number, requested loan amount and tenure.
3. **KYC and Dedupe**

   Customer identity is verified and duplicate applications/customers are checked.

   Example: Verify PAN and Aadhaar details using the configured verification service.
4. **DDE (Detailed Data Entry)**

   Detailed customer information is captured.

   Example: Salary, employer, address, existing EMI, income and employment details.
5. **Credit Bureau**

   Credit history and credit score are fetched.

   Example: CIBIL score of 780.
6. **Underwriting / BRE**

   Bank checks whether the customer is eligible.

   Example: FOIR, income, age, credit score and bank policy.
7. **Technical and Legal Verification**

   Mainly applicable to secured loans.

   Example: Verify property valuation and legal documents for a home loan.
8. **Sanction**

   Loan approval and terms are generated.

   Example: ₹5 lakh approved for 36 months at the applicable interest rate.
9. **Documentation**

   Loan agreement, e-sign and repayment mandate are completed.
10. **Disbursement**

    Approved loan funds are released to the customer or beneficiary.
11. **LMS**

    Loan account is serviced. EMI, interest, overdue and repayment are tracked.
12. **Loan Closure**

    Customer completes repayment or foreclosure and receives NOC.

## **7. At which stage do we validate KYC and CIBIL?**

**KYC:** Usually after initial customer information is captured, around QDE or the beginning of DDE, depending on the bank's workflow.

**Credit bureau:** Usually after sufficient customer information is captured in QDE/DDE and before underwriting or sanction.

The exact sequence depends on the bank's BRD.

**QA test examples:**

KYC:

- Valid PAN should be verified successfully.
- Invalid PAN should display the appropriate validation message.
- Duplicate PAN should trigger the configured dedupe rule.
- KYC service timeout should be handled properly.

Credit bureau:

- Valid CIBIL response should be stored.
- Low score should trigger the configured eligibility rule.
- Bureau API failure should show the correct status.
- Repeated bureau requests should be handled according to the business rule.

## **8. NTB and ETB**

- NTB = New to Bank.
- ETB = Existing to Bank.

Example:

Customer A has never opened an account with the bank. NTB.

Customer B already has a savings account. ETB.

**QA validation:** Verify that the system identifies existing customers correctly using the configured customer identification and deduplication rules.

## **9. FOIR**

FOIR = Fixed Obligation to Income Ratio.

It helps banks understand how much of a customer's income is already committed to EMI payments.

Formula:

\\[ FOIR = \frac{\text{Existing EMI + Proposed EMI}}{\text{Monthly Income}}\times100 \\]

Example:

- Monthly income = ₹1,00,000.
- Existing EMI = ₹20,000.
- Proposed EMI = ₹25,000.

\\[ FOIR = \frac{20,000+25,000}{1,00,000}\times100 =45\\% \\]

If the bank's configured maximum FOIR is 50%, the customer passes this particular rule.

**QA scenarios:**

- FOIR below the threshold.
- FOIR exactly at the threshold.
- FOIR above the threshold.
- Zero income.
- Missing existing EMI information.
- Incorrect calculation when multiple obligations exist.

Remember: The acceptable FOIR is product and bank-policy dependent.

## **10. Credit score**

A credit score helps the bank assess a customer's credit repayment history.

Example:

| CIBIL score | Illustrative bank rule                |
| ----------- | ------------------------------------- |
| 600         | Reject                                |
| 650         | Manual review                         |
| 700         | Manual review                         |
| 750         | Eligible for further automated checks |
| 800         | Eligible for further automated checks |

These are illustrative rules, not universal CIBIL approval criteria.

**QA responsibility:** Validate the score received from the bureau, the configured policy rule, the decision and the reason code.

## **11. Retail loans and corporate loans**

**Retail loans:** Loans given to individual customers.

Examples:

- Personal loan.
- Home loan.
- Vehicle loan.
- Gold loan.
- Education loan.

**Corporate loans:** Loans given to companies or businesses.

Examples:

- Working capital loan.
- Term loan.
- Cash credit.
- Overdraft.
- Syndicated loan.

**Difference:**

Retail lending generally focuses on personal income, credit history and repayment capacity.

Corporate lending involves financial statements, cash flows, business risk, collateral and multiple approval levels.

# **Part 4: Oracle FLEXCUBE and Core Banking**

## **12. What is Oracle FLEXCUBE?**

[2. Retail Loan Creation](https://images.openai.com/static-rsc-4/yZjbBqK_UpdaVHtCVIpoy2Rsh_d2iL7SQhJUDt-KTECJlMRc78EV8cY1si2-tkF-nGjP2FuM50LgKale5VFxBPEbz_Kee018L14CiRsg_b1FXrPqdhmPtYxUroQ896exNsxxbw29CGbs6ZAqIlT86Z6RxkP5IwiRmgAKKf30jFk?purpose=inline)

[docs.oracle.com](https://docs.oracle.com/cd/E64763_01/html/Retail_Loan_Creation/Retail_Loan_Creation01_Intro.htm?utm_source=chatgpt.com)

Oracle FLEXCUBE is a Core Banking System (CBS).

Think of FLEXCUBE as the bank's central brain. It maintains customer accounts, deposits, loans, transactions, interest calculations and accounting entries.

**Real-time example:**

A customer has:

- Savings account: ₹50,000.
- Personal loan: ₹5 lakh.
- Fixed deposit: ₹1 lakh.

FLEXCUBE can manage these banking products and their transactions.

**What should a QA engineer test?**

1. Customer creation and CIF generation.
2. Savings/current account opening.
3. Loan account creation.
4. Interest calculation.
5. EMI repayment.
6. Debit and credit entries.
7. GL posting.
8. EOD and BOD processing.
9. Account status changes.

## **13. What is CIF?**

CIF = Customer Information File.

It is a unique customer identification record in the core banking system.

Example:

Hari opens:

- Savings account.
- Current account.
- Personal loan account.

The bank can maintain one customer CIF linked to multiple accounts, subject to its customer-master design.

**QA scenarios:**

- New customer should receive a unique CIF.
- Existing customer should be identified correctly.
- Duplicate customer creation should follow dedupe rules.
- Multiple accounts should be linked to the correct CIF.

## **14. What is CASA?**

CASA = Current Account and Savings Account.

[- YouTube](https://images.openai.com/static-rsc-4/nXdhUqYQvczcclNXkouIw2MTMQvJqRYLb0hYAR7jKvZ67eeL1H4m6Or0Bll5mjGg9jP4LWsYUrBfCSdFlOmTMe78n0KxQ-l9xNBY-1PJ-7QRXK5dyqZ3H_ytKP60St9dBdxsk8Q6uR1K9T9Bq-KTEZ8Wu0jQDWkD3Iieqx5rKvQ?purpose=inline)

**Savings Account**

- Mainly for individuals.
- Earns interest.
- Supports deposits and withdrawals.

[Classic - Current Account | Personal | CIB Egypt](https://images.openai.com/static-rsc-4/cvOxOHNL0D3XSIKJSv30Qds43ySm9prRZg3dd_mh5oATbBU106eM1z7wunQvlYrkXHbko2IQhJAZx_erqMwZUx57E02_k7Uzoo_7YzZYyGSTDpOv0g1r-q487iUFwiRmGCwFPUStf3Qf6xtyhUCnD_91GPWqWrYT98mGIxnThuE?purpose=inline)

**Current Account**

- Mainly for businesses.
- Usually no interest.
- Supports frequent transactions.
- May have overdraft facilities.

**Real-time QA example:**

Customer transfers ₹10,000 from a savings account.

Validate:

- Available balance before transaction.
- Transaction amount.
- Debit entry.
- Beneficiary credit.
- Transaction reference number.
- Updated account balance.
- Transaction history.

## **15. Interest calculation**

There are two common interest calculation methods.

**A. Flat interest**

Interest is calculated on the original principal throughout the loan tenure.

Example:

- Principal = ₹1,00,000.
- Annual interest rate = 10%.
- Tenure = 2 years.

\\[ Interest = \frac{P \times R \times T}{100} \\]

\\[ = \frac{100000 \times 10 \times 2}{100} =₹20,000 \\]

Total repayment = ₹1,20,000.

**B. Reducing balance interest**

Interest is calculated on the outstanding principal.

Example:

Customer takes a ₹1 lakh loan.

After paying the first EMI, the outstanding principal decreases.

The next month's interest is calculated on the reduced outstanding balance.

Therefore, the interest component generally decreases over time for a fixed-rate, regularly repaid loan.

**QA scenarios:**

- Verify the applicable interest rate.
- Verify flat versus reducing balance calculation.
- Verify interest after part-prepayment.
- Verify interest after rate revision.
- Verify rounding rules.
- Verify interest for leap years and different day-count conventions.

## **16. EMI and its components**

EMI = Equated Monthly Instalment.

It is the fixed scheduled monthly payment for a loan under a standard fixed-rate repayment structure.

EMI generally contains:

1. Principal component.
2. Interest component.

Formula:

\\[ EMI = \frac{P \times r \times (1+r)^n}{(1+r)^n-1} \\]

Where:

- P = Loan principal.
- r = Monthly interest rate.
- n = Number of monthly instalments.

Example:

Customer takes a ₹5 lakh personal loan for 36 months at 12% annual interest.

Monthly rate = 12 / 12 / 100 = 0.01.

The EMI is approximately ₹16,607.

**QA validation:**

- Correct principal.
- Correct interest rate.
- Correct tenure.
- Correct EMI.
- Correct first EMI date.
- Correct last EMI date.
- Correct principal and interest breakup.

## **17. Amortization schedule**

An amortization schedule shows how the loan is repaid month by month.

Example:

Illustrative ₹1 lakh loan, 12% annual reducing interest, 12 months. Rounded figures.

| Month | EMI    | Interest | Principal |
| ----- | ------ | -------- | --------- |
| 1     | ₹8,885 | ₹1,000   | ₹7,885    |
| 2     | ₹8,885 | ₹921     | ₹7,964    |
| 3     | ₹8,885 | ₹841     | ₹8,044    |
| 4     | ₹8,885 | ₹761     | ₹8,124    |

Notice:

- Interest decreases.
- Principal repayment increases.
- Outstanding balance decreases.

**QA scenarios:**

- Schedule should contain the correct number of instalments.
- Opening balance should be correct.
- Principal + interest should equal EMI, subject to applicable adjustments.
- Closing balance should be correct.
- Final outstanding should be zero, subject to rounding adjustments.

## **18. Interest accrual**

Accrual means calculating interest earned or payable over a period, even if the payment has not yet been received.

**Example:**

A customer has an outstanding loan principal of ₹1 lakh at 12% annual interest.

Assuming Actual/365:

\\[ Daily\ Interest = \frac{100000 \times 12}{100 \times 365} \\]

\\[ = ₹32.88 \\]

For 10 days, approximately ₹328.77 interest accrues.

**Important difference:**

- Interest accrual: Calculates the interest amount.
- Interest collection: Actually collects the interest from the customer.
- Interest posting: Records the relevant accounting entry.

**QA scenarios:**

- Verify daily interest accrual.
- Verify leap-year calculations.
- Verify accrual after part-prepayment.
- Verify accrual after interest rate changes.
- Verify EOD accrual posting.

## **19. Overdue and DPD**

Suppose a customer's EMI due date is 5 December.

The customer does not pay the EMI.

The instalment becomes overdue according to the bank's applicable rules.

DPD = Days Past Due.

It indicates how many days a payment has remained overdue.

Example:

- Due date: 5 December.
- Assessment date: 15 December.
- DPD: 10 days, under the usual calendar-day counting convention.

Illustrative delinquency classification from your notes:

| Classification | DPD          |
| -------------- | ------------ |
| SMA-0          | 1–30         |
| SMA-1          | 31–60        |
| SMA-2          | 61–90        |
| NPA            | More than 90 |

Actual regulatory classification and applicable rules must be checked against the relevant RBI requirements and product policy.

**QA scenarios:**

- EMI paid before due date.
- EMI paid on due date.
- EMI unpaid after due date.
- DPD calculation.
- Late fee calculation.
- Part-payment against overdue.
- DPD reset after full overdue clearance.

## **20. General Ledger (GL)**

GL means General Ledger.

It is the bank's accounting record where financial transactions are recorded.

Think of it as the bank's master accounting book.

Every financial transaction should follow double-entry accounting.

**Example: Loan disbursement of ₹1 lakh**

| Account       | Debit     | Credit    |
| ------------- | --------- | --------- |
| Loan asset GL | ₹1,00,000 |           |
| Customer CASA |           | ₹1,00,000 |
| Total         | ₹1,00,000 | ₹1,00,000 |

Debit and credit totals balance.

**QA responsibility:**

After loan disbursement, validate:

- Correct loan asset GL.
- Correct customer/settlement account.
- Correct debit and credit amounts.
- Correct transaction date.
- Correct currency.
- No duplicate GL posting.

Note: Actual accounting entries depend on the bank's accounting design and transaction type.

## **21. Debit and credit**

Think of debit and credit as two sides of an accounting transaction.

For a customer's savings account:

- Debit means money goes out.
- Credit means money comes in.

Example:

Customer transfers ₹5,000 to another person.

Customer A:

\- Debit ₹5,000.

Customer B:

\- Credit ₹5,000.

**QA scenarios:**

- Debit should happen only once.
- Beneficiary should receive the correct amount.
- Both sides should balance.
- Failed transaction should follow reversal rules.
- Balance should not become negative unless permitted.

## **22. EOD and BOD**

[Oracle FLEXCUBE EOD/BOD Process Challenges | Sandeep Gundlapalli posted on the topic | LinkedIn](https://images.openai.com/static-rsc-4/pHrdcBRl1WU6M6kjc9o6wzRjlTeTdZHw-HO_25kf4Iz2lj4L4Kx6kqrtCSJ5bUx4cMeiheB7eoELbsYbx7jZ5y2rsqIzt8J6C-ON1atZtUHwxPT1l6J_BwK-c028X8e2llawFsLS_XEpYoZoqkeSuyltyPcvBecIf2pBwWJuIjU?purpose=inline)

[linkedin.com](https://www.linkedin.com/posts/gundlapalli-sandeep_oracleflexcube-corebanking-bankingtechnology-activity-7413529094178557952-l9Su?utm_source=chatgpt.com)

**EOD = End of Day**

At the end of the banking business day, scheduled processes run.

Examples:  

- Interest accrual.
- Overdue calculation.
- DPD update.
- Scheduled repayments.
- GL posting.
- Reports and reconciliation.

**BOD = Beginning of Day**

The next business date is opened and the system prepares for new banking transactions.

**Real-time QA example:**

Customer's EMI is overdue.

During EOD:

1. System checks repayment status.
2. Identifies unpaid EMI.
3. Updates overdue amount and DPD.
4. Calculates applicable charges.
5. Posts accounting entries according to configured rules.

During BOD:

1. New business date is opened.
2. Updated balances and statuses are available.
3. Banking transactions can proceed.

**QA scenarios:**

- EOD should complete successfully.
- Failed batches should be reported.
- Duplicate batch execution should not create duplicate financial entries.
- BOD should not open before required EOD completion.
- Holiday calendar should be considered.
- Business date should update correctly.

## **23. Core Banking vs Internet Banking**

| Core banking                 | Internet banking                |
| ---------------------------- | ------------------------------- |
| Backend banking system       | Customer-facing channel         |
| Maintains account records    | Displays account information    |
| Processes accounting entries | Initiates customer transactions |
| FLEXCUBE is an example       | Bank's web banking portal       |

Example:

Customer logs into internet banking and transfers ₹10,000.

Internet banking sends the request to the backend through APIs or middleware.

Core banking processes the transaction and updates the account.

**QA validates both sides:** Correct request, response, account balance and transaction history.

# **Part 5: Banking Payments and SWIFT**

## **24. What is SWIFT?**

[Building a processing system for International Payments](https://images.openai.com/static-rsc-4/L8iP26qSJMK-SV9ngGk9wtV0HBvTtOAtG9JHI7WbSyAn4ZFXxlJ0zWK1MseV-eObLSD9poPVzzSgFMS1XZ6_4rfIAHSL8FFFsf82THlXcHCwHvjafX0dkEQibmJ8YyVwd47KZzoOXjBSQBSg5FO6_AyhN2gyM4Wg6_Lf_vvLJVw?purpose=inline)

[monzo.com](https://monzo.com/blog/building-a-processing-system-for-international-payments?utm_source=chatgpt.com)

SWIFT stands for Society for Worldwide Interbank Financial Telecommunication.

It is a secure messaging network used by financial institutions to exchange standardized financial messages.

**Important interview point:** SWIFT carries financial messages. It does not itself move the money.

Example:

An Indian customer wants to send USD 1,000 to a person in the USA.

1. Indian bank receives the transfer request.
2. Bank generates the required payment message.
3. SWIFT transmits the message.
4. Correspondent banks and settlement arrangements process the payment.
5. Beneficiary bank credits the recipient.

## **25. MT103 and MT203**

These are SWIFT MT message types.

**MT103**

Used for a single customer credit transfer.

Example: An Indian customer sends money to an individual in the USA.

**MT203**

Used for multiple general financial institution transfers.

It is not the standard single customer payment message.

**QA validation:**

- Correct sender and receiver.
- Correct currency.
- Correct amount.
- Correct beneficiary.
- Correct reference.
- Correct message format.
- Correct message status.
- Rejection and repair handling.

## **26. Nostro and Vostro accounts**

This is easier if you look at it from two banks' perspectives.

Imagine:

Indian Bank A maintains a USD account with US Bank B.

From Indian Bank A's perspective:

**Nostro:** Our account with you.

From US Bank B's perspective:

**Vostro:** Your account with us.

[Ripple’s On-Demand Liquidity (ODL) Vs. SWIFT’s Nostro/Vostro — Who Wins?](https://images.openai.com/static-rsc-4/2VJJp0s63lMiOwh2EC6nUIknFDG0kW5MXEsd2pyFB_crnmRtZvY6fHUQlb1wtk_TwzwfxosFLdwtaNrxp2ZHOUcl6vVKBCQ4wv_94AkNW4XRTR7Iy1D6tJNWGQBmk0kvegKHFhTJCCZFTQSrG7K7_FxfYxxXUyALEUY6NpoeTdE?purpose=inline)

[ccn.com](https://www.ccn.com/education/crypto/ripple-odl-vs-swift-nostro-vostro-liquidity-vs-instant-settlement-speed/?utm_source=chatgpt.com)

**QA scenarios:**

- Verify correct correspondent bank.
- Verify currency.
- Verify available balance.
- Verify debit and credit entries.
- Verify reconciliation.
- Verify insufficient balance handling.

## **27. Payment messages**

Payment messages communicate payment instructions and status between banking systems.

Examples:

| Message  | Purpose                                         |
| -------- | ----------------------------------------------- |
| MT103    | Customer credit transfer                        |
| MT202    | Financial institution transfer                  |
| MT203    | Multiple financial institution transfers        |
| pacs.008 | ISO 20022 customer credit transfer              |
| pacs.009 | ISO 20022 financial institution credit transfer |
| pacs.002 | Payment status report                           |

**QA example:**

A customer initiates an international payment.

Validate:

- Message generation.
- Mandatory fields.
- Amount and currency.
- Sender and beneficiary information.
- Message acknowledgement.
- Accepted/rejected status.
- Correct transaction posting.

# **Part 6: Islamic Banking, Trading and Dormant Accounts**

## **28. Islamic banking**

Islamic banking follows Sharia-compliant financial principles.

A key difference is that conventional interest (Riba) is prohibited.

Instead, Islamic banking uses structures such as:

[Islamic Banking Philosophy, Structure & Regulations: What is Murabaha?](https://images.openai.com/static-rsc-4/JNTb8b3fPfW6pUFZRpOTfeZt1nYU1klDFYf_usIS-cp2IfHFeu0LsV4DfUeylZQYTflsLaxQ88EIKdZP-T1sWHO4H9thE94XulgO7wB6CqDvOGj7_i9DPECZBOvlTAm8JbpjARU6YtTYIeLWIUOw6GQ0_GTDv87Pq9dia9R3BdA?purpose=inline)

**Murabaha**

Bank purchases an asset and sells it to the customer at an agreed cost-plus-profit price.

[Ijarah: How Islamic Leasing Works | Abdur Rahim posted on the topic | LinkedIn](https://images.openai.com/static-rsc-4/KZ5RuksZwfO4coTesUa2x8upScS--daFsRY1BF9T6T85MZ3zYKpigKyae7MDHxnJ_pLXl97GYtJJOmqweBT97CPjYAZMAMFel8I_Dof9JZllwggWPMgRlaDENxt22_QOd_S3V_rzuK5wdexZitwRqXjRrh7sHV4dcCu6LrApTvE?purpose=inline)

**Ijarah**

Leasing arrangement where the bank leases an asset to the customer.

[Mudaraba is a partnership in profit whereby one party provides capital and the other party provides skill and labour](https://images.openai.com/static-rsc-4/nJc-WdBl7aFtDlrKysL9NWYjEV51HWaSletMV4wo0MpqgA-tW3Eq_Ad2IewjQquS-rPeePHu80kN-g5ifCJbbD_8KKV5-KUaUMwpFUuUA9QOTolGAIYcoudpVz-kUmASgffUmOenjfkcVp-TQn5VXlS97VPS1PnIWLYkhpQxSExEe3xnUo_CEulJRsgynUMC?purpose=inline)

**Mudarabah**

One party provides capital and another manages the business, with profits shared according to an agreed ratio.

**QA scenarios:**

- Correct profit calculation.
- Correct asset purchase and sale records.
- Correct contract details.
- Correct payment schedule.
- Correct profit-sharing ratio.
- No prohibited interest-based calculation in the relevant product.

## **29. Trading QA**

Trading applications allow customers to buy and sell financial instruments.

Example:

A customer wants to purchase 10 shares of a company.

Trading lifecycle:

[Understanding India's Trade LifeCycle: What Happens After You Click Buy | Srinath Sharma posted on the topic | LinkedIn](https://images.openai.com/static-rsc-4/-DBdZ6MkL7h3CRTe50Ocd4YTBcbUrWe_xYB1m5Qgsd4v71qEf3zJ2lx0fkGDT9vpoPdYl2e_AC_jAoG6so46azCLPnbkhdOsoYpkN0og3lMTpZE_MOalMkw7FU-6SmO_kczhVFXf5bPhAsCpiBj-w-kDodaeelstQMTwb1Pp8No?purpose=inline)

[linkedin.com](https://www.linkedin.com/posts/srisharma18_indianmarkets-tradelifecycle-capitalmarkets-activity-7414581717111492608-jC_b?utm_source=chatgpt.com)

1. Order placement.
2. Risk and margin validation.
3. Order routing.
4. Order execution.
5. Clearing.
6. Settlement.
7. Ledger update.

**Important order statuses:**

- New.
- Partially filled.
- Filled.
- Cancelled.
- Rejected.

**QA scenarios:**

- Place a valid buy order.
- Place an invalid quantity.
- Check insufficient funds.
- Verify order execution.
- Verify partial execution.
- Cancel an eligible order.
- Verify final holdings and funds.

## **30. Dormant account**

A dormant account is an account classified as inactive according to the applicable regulatory and bank-defined criteria.

Example:

A savings account has had no qualifying customer-induced transactions for a prolonged period.

The bank may classify it as inoperative.

**QA scenarios:**

- Correct inactivity-period calculation.
- Correct account status.
- Restriction on transactions according to applicable rules.
- Reactivation workflow.
- KYC and verification requirements.
- Customer notification.
- Correct handling of interest credits and other permitted transactions.

Important: Don't assume every dormant account must block every transaction. The exact permitted and restricted operations depend on the applicable rules and account type.

# **Part 7: Real-time banking troubleshooting questions**

## **31. Customer interest is calculated incorrectly. How do you investigate?**

Imagine:

Customer's expected interest is ₹1,000, but the system calculates ₹1,500.

As a QA engineer, I would investigate step by step.

**Step 1: Reproduce the issue**

Collect:

- Loan account number.
- Principal amount.
- Interest rate.
- Disbursement date.
- Transaction history.

**Step 2: Verify the calculation inputs**

Check:

- Applied interest rate.
- Outstanding principal.
- Flat or reducing balance method.
- Actual/365 or Actual/360 convention.
- Relevant value dates.

**Step 3: Check transactions**

Check whether:

- Part-prepayment happened.
- Interest rate changed.
- Backdated transaction exists.
- Moratorium was applied.
- Penal interest was added.

**Step 4: Backend validation**

Check database records, EOD logs, interest tables and GL entries.

**Step 5: Calculate expected interest manually**

Compare the manual result with the system result.

**Step 6: Raise a defect**

Include expected result, actual result, test data, steps and supporting evidence.

## **32. A test scenario failed. What will you do?**

Use this simple sequence:

1. Check the test environment and build version.
2. Verify the test data and user permissions.
3. Execute the scenario again.
4. Check API request and response, application logs and database records.
5. Refer to the BRD and confirm expected behaviour.
6. If actual behaviour violates the requirement, raise a Jira defect.
7. After the fix, retest and execute impacted regression cases.

**Banking example:**

Expected: Customer with an eligible CIBIL score should move to the next underwriting stage.

Actual: Application is rejected.

Investigate the bureau response, score mapping, BRE rule, application logs and decision reason.

Don't immediately blame development. First establish whether the failure is caused by a defect, environment, data or requirement misunderstanding.

# **Part 8: Most important skill: How to identify test scenarios from a BRD**

This is where a good QA engineer becomes a strong QA engineer.

You can memorize 100 banking concepts, but in a real project, the interviewer wants to know whether you can read a requirement and independently identify what needs to be tested.

Let's learn this using a real-world banking BRD example.

## **33. What is a BRD?**

BRD = Business Requirement Document.

It explains what the business wants the application to do.

Imagine a bank wants to introduce a new personal loan product.

The business team prepares a BRD containing the following requirements.

### **Sample BRD: Personal loan eligibility**

**Business Requirement Document**

Sample BRD

Module: Personal Loan | Feature: Loan Application and Eligibility

**BR-001: Customer age**

Customer age must be between 21 and 60 years.

**BR-002: Loan amount**

Minimum loan amount is ₹1 lakh and maximum loan amount is ₹15 lakh.

**BR-003: Mobile number**

Customer must enter a valid 10-digit mobile number.

**BR-004: PAN**

PAN is mandatory and must follow the prescribed PAN format.

**BR-005: CIBIL score**

Customer must have a minimum CIBIL score of 650 to proceed with the configured eligibility assessment.

**BR-006: FOIR**

Customer FOIR must not exceed 50%.

**BR-007: Loan tenure**

Minimum tenure is 12 months and maximum tenure is 60 months.

**BR-008: EMI calculation**

System must calculate EMI based on the approved principal, interest rate and tenure.

**BR-009: Application status**

Eligible applications should move to underwriting. Applications failing mandatory eligibility rules should follow the configured rejection or review workflow.

Now let's see how to convert each requirement into scenarios.

## **34. The 7-step BRD analysis method**

## **BRD → Test cases**

1. **Read the requirement**

   Understand exactly what the business wants.
2. **Identify the input fields**

   Find fields like name, age, mobile, PAN, loan amount and tenure.
3. **Identify business rules**

   Find eligibility conditions, calculations, restrictions and workflows.
4. **Identify validations**

   Mandatory, optional, length, format, range and dependency validations.
5. **Identify positive and negative scenarios**

   Check both valid and invalid behaviour.
6. **Identify integration and backend scenarios**

   Consider APIs, databases, external systems, accounting and status updates.
7. **Prepare test cases**

   Write preconditions, test data, steps and expected results.

## **35. Requirement-by-requirement scenario identification**

Let's take each BRD requirement and identify the scenarios.

### **Requirement 1: Customer age must be between 21 and 60.**

First identify the boundary values.

| Test data | Expected result |
| --------- | --------------- |
| 20        | Reject          |
| 21        | Accept          |
| 22        | Accept          |
| 59        | Accept          |
| 60        | Accept          |
| 61        | Reject          |

Now think beyond BVA:

Additional scenarios:

1. Age field should not accept alphabets.
2. Age field should not accept special characters.
3. Blank age should display a mandatory message.
4. Decimal age should follow the specified format.
5. System should calculate age correctly using date of birth.

Notice how one BRD requirement gives you multiple scenarios.

### **Requirement 2: Loan amount must be between ₹1 lakh and ₹15 lakh.**

Scenarios:

1. Enter minimum loan amount.
2. Enter maximum loan amount.
3. Enter an amount below minimum.
4. Enter an amount above maximum.
5. Enter zero.
6. Enter a negative amount.
7. Enter alphabets.
8. Leave the field blank.
9. Enter decimal values.
10. Enter values with more decimal places than allowed.

### **Requirement 3: Mobile number must be 10 digits.**

Scenarios:

1. Enter valid 10-digit number.
2. Enter 9 digits.
3. Enter 11 digits.
4. Enter alphabets.
5. Enter special characters.
6. Enter blank value.
7. Enter spaces.
8. Enter an already registered number and check the configured duplicate-customer rule.

### **Requirement 4: PAN is mandatory.**

Scenarios:

1. Enter valid PAN format.
2. Enter invalid PAN format.
3. Enter lowercase characters.
4. Enter fewer characters.
5. Enter more characters.
6. Leave PAN blank.
7. Enter duplicate PAN.
8. Verify the PAN verification API response.

### **Requirement 5: Minimum CIBIL score is 650.**

Scenarios:

1. Score 649.
2. Score 650.
3. Score 651.
4. Score 0.
5. Null score.
6. Bureau API timeout.
7. Invalid bureau response.
8. Verify that the decision is based on the correct bureau response.

### **Requirement 6: FOIR must not exceed 50%.**

| FOIR   | Expected |
| ------ | -------- |
| 49.99% | Pass     |
| 50.00% | Pass     |
| 50.01% | Fail     |

Additional scenarios:

- Existing EMI is zero.
- Multiple existing EMIs.
- Monthly income is zero.
- Missing income.
- Incorrect EMI data from the system.
- Verify calculation after changing proposed EMI.

### **Requirement 7: Tenure must be between 12 and 60 months.**

Use BVA:

11, 12, 13, 59, 60 and 61 months.

Also validate blank, zero, negative, alphabetic and decimal inputs according to the BRD.

### **Requirement 8: EMI calculation**

Identify the calculation inputs:

- Principal.
- Interest rate.
- Tenure.

Test scenarios:

1. Correct EMI for valid inputs.
2. Minimum loan amount EMI.
3. Maximum loan amount EMI.
4. Minimum tenure EMI.
5. Maximum tenure EMI.
6. Interest rate change.
7. Part-prepayment and recalculation, if supported.
8. Correct rounding.
9. Correct amortization schedule.

### **Requirement 9: Application status**

Scenarios:

1. Eligible application moves to underwriting.
2. Ineligible application follows the rejection workflow.
3. Manual-review application moves to the correct queue, if supported.
4. Rejected application cannot proceed to disbursement.
5. Status should be updated correctly in LOS.
6. Status should be transferred correctly to downstream systems.

## **36. How to identify scenarios beyond field validation**

This is an important senior QA technique.

Whenever you read a BRD, examine these eight dimensions.

| Dimension   | Questions to ask                                |
| ----------- | ----------------------------------------------- |
| Functional  | Does the feature work?                          |
| Positive    | Does valid data work?                           |
| Negative    | Does invalid data get handled?                  |
| Boundary    | What happens at minimum/maximum?                |
| Integration | Does the API or connected system work?          |
| Database    | Is the correct information stored?              |
| Security    | Can unauthorized users access it?               |
| Workflow    | Does the application move to the correct stage? |

For banking applications, also consider:

- Financial calculations.
- Debit/credit accounting.
- Audit trails.
- Maker-checker authorization.
- Reversals.
- Duplicate transactions.
- EOD/BOD.
- Concurrency.
- Error handling.

## **37. Difference between test scenario and test case**

Suppose the BRD says the customer must enter a valid PAN.

**Test scenario:**

Verify PAN field validation.

**Test cases:**

| Test case ID | Test case              | Expected result            |
| ------------ | ---------------------- | -------------------------- |
| TC001        | Enter valid PAN        | Accepted                   |
| TC002        | Enter invalid PAN      | Validation message         |
| TC003        | Leave PAN blank        | Mandatory message          |
| TC004        | Enter fewer characters | Validation message         |
| TC005        | Enter duplicate PAN    | Configured dedupe response |

Remember:

- Test scenario = What needs to be tested?
- Test case = How exactly will you test it?

## **38. How to write a detailed test case**

A proper test case should contain:

1. Test case ID.
2. Module.
3. Test scenario.
4. Preconditions.
5. Test data.
6. Test steps.
7. Expected result.
8. Actual result.
9. Status.
10. Comments.

Example:

| Field        | Details                              |
| ------------ | ------------------------------------ |
| Test Case ID | TC_LOS_001                           |
| Module       | Personal Loan                        |
| Scenario     | Verify minimum loan amount           |
| Precondition | Customer is logged in                |
| Test data    | ₹1,00,000                            |
| Step 1       | Navigate to loan application         |
| Step 2       | Enter customer details               |
| Step 3       | Enter ₹1,00,000                      |
| Step 4       | Click Continue                       |
| Expected     | System should accept the loan amount |
| Actual       | To be updated during execution       |
| Status       | Not Executed                         |

## **39. How to identify missing requirements and clarify with BA**

Suppose the BRD says:

"System should calculate the customer's EMI."

But it doesn't mention:

- Whether the interest is flat or reducing.
- Whether processing fees are included.
- What rounding method should be used.
- How leap years are handled.
- What happens after part-prepayment.

As a QA engineer, don't make assumptions.

Raise clarification questions with the BA or business team.

Example:

"Could you please confirm whether the EMI should be calculated using the reducing balance method and whether rounding should be applied to two decimal places?"

This is called requirement clarification.

**Senior QA tip:** Don't just test what is written. Identify what is missing, ambiguous, conflicting or dependent on another requirement.

# **Part 9: How to explain your BRD approach in an interview**

This is a very important question for your Banking QA interviews.

**Interviewer:** How do you identify test scenarios from a BRD?

**Your answer:**

"I start by reviewing the BRD thoroughly to understand the business requirements and the complete application workflow.

First, I identify the modules, input fields and business rules mentioned in the document.

Then I identify positive and negative scenarios, mandatory field validations, field length and format validations, boundary value analysis and equivalence partitioning.

For banking applications, I also identify business-specific scenarios such as CIBIL validation, FOIR calculation, loan eligibility, interest calculation, EMI, repayment and application status transitions.

After that, I identify integration scenarios involving APIs, credit bureau, KYC and core banking systems.

I also review the requirements for ambiguities and dependencies and clarify them with the BA whenever necessary.

Finally, I prepare detailed test cases with preconditions, test data, execution steps and expected results, and maintain requirement traceability using an RTM."

## **40. What is RTM?**

RTM = Requirement Traceability Matrix.

It ensures that every requirement has corresponding test scenarios and test cases.

Example:

| Requirement        | Scenario          | Test case | Status |
| ------------------ | ----------------- | --------- | ------ |
| BR-001 Age         | Age validation    | TC001     | Pass   |
| BR-002 Loan amount | Amount validation | TC002     | Pass   |
| BR-003 Mobile      | Mobile validation | TC003     | Fail   |
| BR-004 PAN         | PAN validation    | TC004     | Pass   |
| BR-005 CIBIL       | Score validation  | TC005     | Pass   |

Why is it important?

Because it helps QA ensure that no business requirement is missed during testing.

# **Part 10: Your practical revision checklist**

These are the topics from your uploaded notes that you should be able to explain without memorizing lengthy definitions.&#x20;

Pasted text(1).txt



**Learning progress**

# **0/37**

Tick a concept after you can explain it and give a banking example.

**1. Agile and testing fundamentals**

Retrospective meeting

SDLC and STLC

BVA and equivalence partitioning

Test scenario vs test case

Severity vs priority

RTM

**2. LOS and lending**

Complete loan lifecycle

QDE and DDE

KYC and credit bureau

CIBIL and FOIR

Retail and corporate loans

Underwriting and deviations

Sanction and disbursement

**3. Core banking and FLEXCUBE**

FLEXCUBE and CIF

CASA

Interest calculation and accrual

EMI and amortization

Overdue and DPD

GL and debit/credit

EOD and BOD

**4. Payments and international banking**

Core banking vs internet banking

SWIFT

MT103 and MT203

Nostro and Vostro

Payment messages

Payment reconciliation

**5. Additional banking concepts**

Islamic banking

Trading lifecycle

Dormant accounts

Defect investigation

Failed scenario troubleshooting

**6. Requirement analysis**

BRD analysis

Positive and negative scenarios

Boundary and field validations

Integration and database testing

Requirement clarification

Test case preparation

Reset progress

# **Part 11: Let's practise like a real senior QA interview**

My recommendation is to stop reading after understanding each concept and start answering practical questions.

I'll act as a senior Banking QA interviewer with 20+ years of experience.

We will follow this method:

1. I'll give you one real-time banking scenario.
2. You explain how you would test it.
3. I'll evaluate your answer.
4. I'll identify missing scenarios.
5. I'll give you an improved interview answer.
6. We'll move to the next question.

Mock interview · Question 1

**You are testing a Personal Loan module in a bank's LOS application.**

The BRD contains the following requirement:

"A customer must have a minimum monthly income of ₹25,000 to be eligible for a personal loan."

**Question:**

How will you identify test scenarios and test cases from this requirement?

Consider positive, negative, boundary and other relevant banking validations.

Submit my answer

**One important thing:** Don't try to memorize every answer word by word. Understand the business flow, think like a customer, and then think like a tester. That's how you become a strong Banking QA engineer. 🍋
