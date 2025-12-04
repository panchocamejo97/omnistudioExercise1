# Exercise 01 – Quick Deal Builder (OmniStudio)

## 1. Scenario

You are working for a company with a small Inside Sales team. Agents receive inbound calls from **new and existing customers** and need a simple guided flow to:

1. Search for an existing **Account** or create a new one.
2. Capture or update a **primary Contact**.
3. Create a **new Opportunity** linked to that Account.
4. See a summary of the Account and its open Opportunities on the Account record page via a **FlexCard**, with a button to start the guided flow.

You will implement this flow using **Salesforce standard objects** and **OmniStudio** tools – without calling any external APIs.

---

## 2. Learning Objectives

By completing this exercise, you should be comfortable with:

- Using **DataRaptor Extract** as a data source for a **TypeAhead** / lookup in an OmniScript.
- Using **DataRaptor Load** to insert/update Salesforce records (Account, Contact, Opportunity).
- Orchestrating multiple DataRaptors inside an **Integration Procedure** for a single submit operation.
- Designing a multi-step **OmniScript** as a guided flow.
- Building a **FlexCard** on the Account record page with a custom action that launches an OmniScript.

---

## 3. Data Model

Use **standard objects** and fields:

### Account
- `Name`
- `Phone`
- `BillingStreet`
- `BillingCity`
- `BillingState`
- `BillingPostalCode`
- `Industry`

### Contact
- `FirstName`
- `LastName`
- `Email`
- `Phone`
- `AccountId`

### Opportunity
- `Name`
- `StageName`
- `Amount`
- `CloseDate`
- `AccountId`

You can add more fields if you want, but they are not required.

---

## 4. Requirements & User Stories

### US-01: Account Search and Selection

**As** an Inside Sales Agent  
**I want** to search for an existing Account by name  
**So that** I can quickly find the customer and avoid duplicates.

**Requirements:**

1. In the **OmniScript**, include a **TypeAhead** (or Lookup-style) field to search Accounts by Name.
2. The TypeAhead must call a **DataRaptor Extract** (DataMapper Extract), **not** an Integration Procedure.
3. The search should return a list of matching Accounts, showing at least:
   - Name
   - Phone
   - Billing City
4. When the user selects an Account, the OmniScript should:
   - Store the selected Account Id.
   - Prefill Account details (e.g. Name, Phone, Billing Address, Industry) in the form.

5. The user must also have an option to **create a new Account** instead of selecting an existing one.

---

### US-02: Create or Update Primary Contact

**As** an Inside Sales Agent  
**I want** to capture the primary Contact for the Account  
**So that** we know who we spoke with.

**Requirements:**

1. In a separate **OmniScript step**, capture Contact information:
   - First Name
   - Last Name
   - Email
   - Phone
2. On submit, a **DataRaptor Load** should create a new Contact:
   - `AccountId` must be the selected/created Account.
3. (Optional stretch) If an existing Contact Id is passed into the OmniScript, updating that Contact is allowed rather than always creating a new one.

---

### US-03: Create a New Opportunity

**As** an Inside Sales Agent  
**I want** to create a new Opportunity for the Account  
**So that** I can track the potential deal.

**Requirements:**

1. In another **OmniScript step**, capture Opportunity information:
   - Name
   - StageName (use a picklist)
   - Amount
   - CloseDate
2. On final submit, a **DataRaptor Load** creates the Opportunity with:
   - `AccountId` = selected/created Account
3. After submission, the OmniScript must display a confirmation summary including at least:
   - Opportunity Name
   - Stage
   - Amount
   - CloseDate

---

### US-04: Account Summary FlexCard

**As** an Inside Sales Agent  
**I want** a summary of the Account and its open Opportunities on the Account record page  
**So that** I can quickly see current deals and open a new guided flow.

**Requirements:**

1. Create a **FlexCard** that will be placed on the **Account** Lightning record page.
2. The FlexCard must display at least:
   - Account Name
   - Phone
   - Industry
   - Number of **open Opportunities** (Stage not Closed Won / Closed Lost)
   - Total Amount of open Opportunities (a simple sum of `Amount`)
3. The FlexCard must include a button, e.g. **"New Quick Deal"**, that:
   - Launches the **OmniScript** created in this exercise.
   - Passes the current **AccountId** into the OmniScript as context, so Account fields can be prefilled.

---

## 5. OmniStudio Components You Must Build

### 5.1 DataRaptors (DataMapper Extract & Load)

You are free to choose exact names, but here is a recommended set:

#### Extract (for TypeAhead & Prefill)

1. **DR_Account_Search_Extract**
   - Type: Extract
   - Input: partial Account Name (e.g. `SearchKey`)
   - Filter: Accounts whose `Name` contains the input
   - Output: Id, Name, Phone, BillingCity, Industry

2. **DR_Account_Prefill_Extract**
   - Type: Extract
   - Input: `AccountId`
   - Output: Account fields needed to prefill the OmniScript.

#### Load (for Submit)

3. **DR_Account_Upsert_Load**
   - Type: Load
   - Operation: Create or Upsert
   - Object: Account

4. **DR_Contact_Upsert_Load**
   - Type: Load
   - Operation: Create (or Upsert)
   - Object: Contact

5. **DR_Opportunity_Create_Load**
   - Type: Load
   - Operation: Create
   - Object: Opportunity

---

### 5.2 Integration Procedure (Submit Only)

Create an **Integration Procedure** that orchestrates the final submission of the OmniScript.

#### Recommended Name

`IP_QuickDeal_Submit`

#### Expected Behavior

1. Receive the OmniScript data structure with nested nodes for:
   - Account
   - Contact
   - Opportunity

2. Execution steps:
   - Call `DR_Account_Upsert_Load` and capture `AccountId`.
   - Map that `AccountId` into the Contact node and call `DR_Contact_Upsert_Load`.
   - Map the same `AccountId` into the Opportunity node and call `DR_Opportunity_Create_Load`.

3. Return a response that includes:
   - `AccountId`
   - `ContactId`
   - `OpportunityId`
   - (Optional) A small summary object for display in the OmniScript confirmation step.

---

### 5.3 OmniScript

Create an **OmniScript** to guide the sales agent through the flow.

#### Recommended Name

`OS_Quick_Deal_Builder`

#### Suggested Step Structure

1. **Step 1 – Account Search / Create**
   - TypeAhead bound to `DR_Account_Search_Extract`.
   - When an Account is selected, prefill Account fields.
   - Provide an option to “Create New Account” instead of selecting an existing one.
   - Capture/update:
     - Name
     - Phone
     - Billing address
     - Industry

2. **Step 2 – Contact Information**
   - Capture:
     - First Name
     - Last Name
     - Email
     - Phone

3. **Step 3 – Opportunity Information**
   - Capture:
     - Opportunity Name
     - StageName (picklist)
     - Amount
     - CloseDate

4. **Step 4 – Review & Submit**
   - Display a summary of all captured data.
   - Submit via the **Integration Procedure** (`IP_QuickDeal_Submit`).
   - Show a confirmation message with key Opportunity details.

---

### 5.4 FlexCard

Create a **FlexCard** for the Account record page.

#### Recommended Name

`FC_Account_Quick_Deal_Summary`

#### Requirements

1. Data source:
   - A DataRaptor Extract (or Integration Procedure) that:
     - Fetches the Account by `AccountId`.
     - Fetches open Opportunities for the Account.
2. Template content:
   - Account Name, Phone, Industry.
   - Number of open Opportunities.
   - Total Amount of open Opportunities (calculated or precomputed).
3. Action:
   - Button: **"New Quick Deal"**
   - Action Type: Launch OmniScript.
   - Pass `AccountId` into `OS_Quick_Deal_Builder`.

---

## 6. Acceptance Checklist

Use this checklist to verify your solution:

- [ ] Can search Accounts by name using a TypeAhead powered by a DataRaptor Extract.  
- [ ] Can create a new Account if none is selected.  
- [ ] Contact is created and linked to the correct Account.  
- [ ] Opportunity is created and linked to the correct Account.  
- [ ] Final confirmation step shows the key Opportunity details.  
- [ ] FlexCard is visible on the Account record page.  
- [ ] FlexCard shows the correct count and total amount of open Opportunities.  
- [ ] Clicking **"New Quick Deal"** on the FlexCard launches the OmniScript with AccountId context.

---

## 7. Suggested Order of Work

1. Build the **DataRaptor Extracts**.
2. Build the **DataRaptor Loads**.
3. Build the **Integration Procedure** for submit.
4. Build and configure the **OmniScript**.
5. Build and configure the **FlexCard** and add it to the Account Lightning Record Page.
6. Test end-to-end from:
   - A standalone OmniScript.
   - The FlexCard on an existing Account.

Good luck, and focus on **clean mappings, clear node structures, and reusability** where possible.
