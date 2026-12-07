
# Account-Based Renewal & Upsell Opportunity Automation

## 1. Project Overview

This project automates the identification of business opportunities for existing Salesforce customers.

It analyzes customer Accounts, their Contacts, and existing Opportunities to calculate Business Potential Scores and automatically generate new Renewal or Upsell Opportunities for eligible Contacts.

The solution is built using Salesforce OmniStudio components to reduce manual work, improve data accuracy, and simplify the sales process.

---

## 2. Business Problem

Companies often have multiple existing customers, Contacts, and open Opportunities.

Manually analyzing every customer to identify renewal and upsell opportunities is time-consuming and difficult.

The business needs an automated solution that can:

- Identify eligible customer Accounts.
- Analyze their Contacts and existing Opportunities.
- Calculate the business potential of each Contact.
- Categorize Contacts based on their potential.
- Generate new Opportunities automatically.
- Prevent duplicate Opportunity creation.
- Update Account revenue and business information.

---

## 3. Project Objectives

The main objectives of this project are:

- Automate customer analysis.
- Calculate Business Potential Scores.
- Categorize Contacts into Premium, Qualified, and Standard.
- Generate new Renewal and Upsell Opportunities.
- Prevent duplicate records.
- Update Account Annual Revenue.
- Maintain relationships between Salesforce records.
- Process multiple Accounts, Contacts, and Opportunities efficiently.

---

## 4. Salesforce Objects Used

| Object | Purpose |
|---|---|
| Account | Stores customer information and Annual Revenue. |
| Contact | Stores customer contact and business information. |
| Opportunity | Stores existing and newly generated business opportunities. |
| Customer Summary (Custom Object) | Stores Contact-level business analysis, scores, categories, and processing results. |


## 5. Technologies Used

- Salesforce CRM
- Salesforce OmniStudio
- OmniStudio Data Mapper
- OmniStudio Decision Matrix
- OmniStudio Integration Procedure
- Salesforce Standard Objects
- Salesforce Custom Objects
- Salesforce Relationship Management

---

## 6. Business Logic & Processing Flow

The automation follows these major steps:

### Step 1: Account Eligibility

Retrieve Accounts that satisfy the following conditions:

- Type = Customer
- AnnualRevenue > 50,000

Only eligible Accounts are processed.

### Step 2: Contact Eligibility

Retrieve all Contacts belonging to eligible Accounts.

Consider only Contacts where:

- Email is populated.
- Title is populated.

### Step 3: Existing Opportunity Retrieval

Retrieve existing Opportunities related to each eligible Contact.

Consider only Opportunities satisfying these conditions:

- IsClosed = False
- Amount > 0
- CloseDate falls within the current financial year.

### Step 4: Business Potential Calculation

Calculate the Business Potential Score independently for each Contact.

The score is based on four business conditions.

### Step 5: Contact Categorization

Categorize each Contact based on the calculated Business Potential Score.

### Step 6: New Opportunity Generation

Generate new Opportunities for Premium and Qualified Contacts.

Calculate Opportunity Amount, Stage, Close Date, and Name using business rules.

### Step 7: Duplicate Opportunity Validation

Before creating a new Opportunity, check whether a matching Opportunity already exists for the same Account and Contact combination within the current financial year.

If a duplicate exists, do not create another Opportunity.

Update Processing Status to Duplicate.

### Step 8: Account Annual Revenue Update

Calculate the total eligible Open Opportunity Amount across all eligible Contacts of an Account.

Calculate 5% of the total amount and add it to the existing Account Annual Revenue.

Update the actual Account record.

### Step 9: Account Description Update

Update the Account Description with the following information:

- Total Eligible Contacts
- Total Open Opportunities
- Total New Opportunities
- Total Projected Business Amount

Only Accounts with eligible Contacts are updated.

### Step 10: Final Data Storage

Store the processing results by:

- Inserting Customer Summary records.
- Inserting eligible new Opportunity records.
- Updating eligible Account records.
- Maintaining all required relationships.
- Updating Processing Status.

---

## 7. Business Potential Score Calculation

Each Contact receives a score based on its existing Open Opportunities.

| Business Condition | Points |
|---|---:|
| Total Open Opportunity Amount > ₹20,00,000 | 30 |
| Total Open Opportunity Count >= 3 | 20 |
| Maximum Opportunity Amount > ₹10,00,000 | 20 |
| Minimum CloseDate is within the next 30 days | 30 |
| **Maximum Score** | **100** |

The final score is stored in:

`Business_Potential_Score__c`

---

## 8. Contact Categorization

Contacts are categorized according to their Business Potential Score.

| Score Range | Category |
|---|---|
| 70–100 | Premium |
| 40–69 | Qualified |
| Below 40 | Standard |

The category is stored in:

`Business_Potential_Category__c`

Only Premium and Qualified Contacts are eligible for new Opportunity creation.

---

## 9. New Opportunity Generation Rules

### Opportunity Amount

The new Opportunity Amount is calculated using the Total Open Opportunity Amount of the Contact.

| Contact Category | Calculation |
|---|---|
| Premium | 25% of Total Open Opportunity Amount |
| Qualified | 15% of Total Open Opportunity Amount |
| Standard | No Opportunity Creation |

### Opportunity Stage

| Condition | StageName |
|---|---|
| Any existing Open Opportunity has a CloseDate within the next 30 days | Negotiation/Review |
| Otherwise | Qualification |

### Opportunity Close Date

| Contact Category | Close Date |
|---|---|
| Premium | Current Date + 45 Days |
| Qualified | Current Date + 60 Days |

### Opportunity Name

The Opportunity Name follows this format:

`Account Name + Contact Name + Upsell/Renewal + Current Year`

---

## 10. Duplicate & Validation Handling

The automation includes validation rules to prevent unnecessary Opportunity creation.

### Duplicate Opportunity

Before creating a new Opportunity:

- Check the Account and Contact combination.
- Check whether an Opportunity already exists in the current financial year.
- If a matching record exists, skip new Opportunity creation.
- Update Customer Summary Processing Status to Duplicate.

### Zero Opportunity Amount

If the Contact's Total Open Opportunity Amount is zero:

- Do not create a new Opportunity.
- Update Customer Summary Processing Status to Skipped.


## 11. Account Annual Revenue Update

For every eligible Account:

1. Calculate the Total Open Opportunity Amount of all eligible Contacts.
2. Calculate 5% of the total amount.
3. Add the calculated value to the existing Annual Revenue.
4. Update the Account record.

**Formula:**

`Updated Annual Revenue = Existing Annual Revenue + (Total Open Opportunity Amount × 5%)`

---

## 12. Account Description Update

The Account Description is updated with a summary of the business analysis.

It includes:

- Total Eligible Contacts
- Total Open Opportunities
- Total New Opportunities
- Total Projected Business Amount

This provides a quick overview of the Account's business potential.

---

## 13. Relationship Management

The project maintains the following Salesforce relationships:

| Relationship | Description |
|---|---|
| Customer Summary → Account | Account Lookup |
| Customer Summary → Contact | Contact Lookup |
| Customer Summary → Existing Opportunity | Existing Opportunity Lookup, where applicable |
| New Opportunity → Account | Standard Opportunity AccountId relationship |
| New Opportunity → Contact | Opportunity Contact Role relationship |

These relationships help maintain data consistency and traceability.

---

## 14. Multiple Record Processing

The solution supports multiple record processing.

- One Account can have multiple Contacts.
- One Contact can have multiple existing Opportunities.
- Multiple Customer Summary records can be generated.
- Multiple new Opportunities can be created.
- All calculations are performed independently for each Contact.
- Account-level calculations combine the results of eligible Contacts.

This ensures that business calculations are accurate at both Contact and Account levels.

---

## 15. Final Output

After successful processing, the automation produces the following results:

| Output | Result |
|---|---|
| Customer Summary | Stores Contact-level analysis and processing details. |
| New Opportunities | Creates Opportunities for eligible Premium and Qualified Contacts. |
| Updated Accounts | Updates Annual Revenue and Description. |
| Relationships | Maintains Account, Contact, and Opportunity relationships. |
| Processing Status | Tracks Created, Duplicate, and Skipped records. |

---

## 16. Key Features

- Automated Account and Contact filtering.
- Existing Opportunity analysis.
- Contact-level Business Potential Score calculation.
- Decision-based Contact categorization.
- Automatic Renewal and Upsell Opportunity generation.
- Duplicate Opportunity prevention.
- Zero Amount validation.
- Automatic Account Annual Revenue calculation.
- Account Description update.
- Multiple record processing.
- Salesforce relationship management.

---

## 17. Project Architecture & Screenshots

The following images can be added to showcase the project implementation.

### 17.1 Overall Architecture

<img width="1376" height="768" alt="Gemini_Generated_Image_priu0rpriu0rpriu" src="https://github.com/user-attachments/assets/8f60d070-e8d0-450d-b345-3e74cac6a490" />




### 17.3 Extract Data Mapper Output JSON 

<img width="1054" height="558" alt="image" src="https://github.com/user-attachments/assets/60a412d8-dda5-4a7b-a9ac-e5168650fb1a" />


### 17.4 Transform Data Mapper Output JSON

<img width="1184" height="519" alt="image" src="https://github.com/user-attachments/assets/db606d14-2638-41d6-86f4-422b3c2cc154" />

### 17.5 Omni Script Confrigation
<img width="1341" height="640" alt="image" src="https://github.com/user-attachments/assets/f46b28cf-2c5e-4c89-9c11-8d0061dc17c0" />

### 17.6 Final Customer Summary Creation Output

<img width="1108" height="624" alt="image" src="https://github.com/user-attachments/assets/749d7d97-0ad9-4907-8ff8-7c7c3ccd18d9" />


---

## 18. Project Documentation

Detailed implementation and configuration steps are documented separately.

- `CONFIGURATION.md` – Step-by-step OmniStudio configuration, Data Mapper setup, Decision Matrix configuration and testing.

---

## 19. Learning Outcomes

Through this project, I gained practical experience in:

- Working with Salesforce Standard and Custom Objects.
- Understanding Salesforce object relationships.
- Building data processing logic using OmniStudio.
- Using Data Mapper for data extraction and transformation.
- Using Decision Matrix for business rule evaluation.
- Designing automated business processes.
- Handling multiple records and conditional processing.
- Maintaining Salesforce data relationships.
- Implementing business logic through OmniStudio.

---

## 20. Author

**Developer:** Anuj Singh

**Platform:** Salesforce OmniStudio

**Focus:** Data Automation, Business Logic, and Opportunity Management
