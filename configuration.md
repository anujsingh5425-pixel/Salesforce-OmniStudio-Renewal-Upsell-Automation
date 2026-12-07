
# OmniScript & Data Mapper Configuration

## 1. Data Mapper Extract

### 1.1 Account Extract
Created Data Mapper Extract for the Account object.

**Filter Conditions:**
- Type = Customer
- AnnualRevenue > 50000

**Screenshot:**

<img width="820" height="444" alt="image" src="https://github.com/user-attachments/assets/e296d612-3e7e-4785-9a3b-2af1bf5bd6bf" />

### 1.2 Contact Extract
Retrieved Contacts related to eligible Accounts.

**Filter Conditions:**
- Email Is Not Null
- Title Is Not Null

**Screenshot:**

<img width="786" height="495" alt="image" src="https://github.com/user-attachments/assets/1412baa0-f67f-4161-b6d8-60afa75136d0" />


### 1.3 Opportunity Extract
Retrieved existing Opportunities related to eligible Contacts.

**Filter Conditions:**
- Account = Contact.AccountId

**Screenshot:**

<img width="754" height="361" alt="image" src="https://github.com/user-attachments/assets/9658fee7-95f6-402e-bd25-8c883a8e147d" />


### 1.4 Extract Field Mapping
Mapped required Account, Contact and Opportunity fields.

**Screenshot:**

<img width="833" height="422" alt="image" src="https://github.com/user-attachments/assets/6056bbb5-8c0c-430f-8b56-ce5e087c249e" />


### 1.5 Extract Output
Verified the extracted Account, Contact and Opportunity records.

**Screenshot:**

<img width="957" height="539" alt="image" src="https://github.com/user-attachments/assets/e6dbaacb-19c2-41d0-b63a-7350a3d54980" />


---

## 2. Data Mapper Transform

Created Data Mapper Transform to calculate Business Potential Score and prepare New Opportunity details.

**Screenshot:**

<img width="644" height="482" alt="image" src="https://github.com/user-attachments/assets/747eb92f-37be-4360-b069-199566702b1e" />


### 2.1 Formula Configuration

Configured formulas for:
- Total Open Opportunity Amount
- <img width="550" height="287" alt="image" src="https://github.com/user-attachments/assets/74cca4d9-119d-4b7c-bdd9-d150a1df8b5d" />

- Total Open Opportunity Count
- <img width="522" height="288" alt="image" src="https://github.com/user-attachments/assets/82758a33-faff-4b4a-9ba5-fe30a9309eb6" />

- Maximum Opportunity Amount
- <img width="525" height="287" alt="image" src="https://github.com/user-attachments/assets/e7758928-efd0-4912-8fc8-65ad12d5b47d" />

- Minimum CloseDate
- <img width="527" height="290" alt="image" src="https://github.com/user-attachments/assets/896d3714-36d4-47a5-9f4f-b4228109ee27" />

- Business Potential Score

**Business Potential Score:**

| Condition | Points |
|---|---:|
| Total Amount > 20 Lakh | 30 |
| Opportunity Count >= 3 | 20 |
| Maximum Amount > 10 Lakh | 20 |
| CloseDate within 30 days | 30 |

**Screenshot:**

<img width="533" height="291" alt="image" src="https://github.com/user-attachments/assets/0cef29ef-ffbe-49a4-a965-6d4102db3671" />


### 2.2 Contact Categorization

| Score | Category |
|---|---|
| 70–100 | Premium |
| 40–69 | Qualified |
| Below 40 | Standard |

**Screenshot:**

<img width="528" height="288" alt="image" src="https://github.com/user-attachments/assets/31baf233-7ce7-45d6-bdba-163f6b806cd0" />


### 2.3 New Opportunity Calculation

- Premium Amount = 25% of Total Open Opportunity Amount.
- Qualified Amount = 15% of Total Open Opportunity Amount.
- Premium CloseDate = Current Date + 45 Days.
- Qualified CloseDate = Current Date + 60 Days.
- StageName = Negotiation/Review or Qualification.
- Opportunity Name = Account Name + Contact Name + Upsell/Renewal + Current Year.

**Screenshot:**

<img width="517" height="285" alt="image" src="https://github.com/user-attachments/assets/5142abfa-b8ba-489b-8e0a-3099595934f0" />
### 2.4 New Opportunity Stage 
<img width="533" height="293" alt="image" src="https://github.com/user-attachments/assets/9de0240f-68dc-4993-92e1-f27ac9721a00" />

### 2.5 New Opportunity CloseDate
<img width="557" height="296" alt="image" src="https://github.com/user-attachments/assets/51ffce8e-fd2d-415d-be98-69c5702f3b44" />

### 2.6 New opportunity Name
<img width="551" height="294" alt="image" src="https://github.com/user-attachments/assets/1109b8b5-7311-4892-982e-114f005ab90b" />


### 2.5 Transform Output

Verified calculated Business Potential Score, Contact Category and New Opportunity details.

**Screenshot:**

<img width="993" height="573" alt="image" src="https://github.com/user-attachments/assets/906c35d2-e981-4f83-bdbd-3ae60a9ebeeb" />


---

## 3. Decision Matrix

Created Decision Matrix to evaluate Contact eligibility and processing conditions.

**Configured Conditions:**
- Premium Contact
- Qualified Contact
- Standard Contact
- Zero Opportunity Amount
- Duplicate Opportunity

**Screenshot:**

<img width="1021" height="578" alt="image" src="https://github.com/user-attachments/assets/f702d98c-b3fa-4f9b-93e6-f59b83fd4462" />


---

## 4. Data Mapper Load

Created Data Mapper Load to perform final Insert and Update operations.

**Configured Operations:**
- Insert Customer Summary records.
- Insert eligible New Opportunity records.
- Update Account AnnualRevenue.
- Update Account Description.
- Maintain Account and Contact relationships.
- Maintain Opportunity Contact Role.
- Update Customer Summary Processing Status.

**Screenshot:**

<img width="637" height="488" alt="image" src="https://github.com/user-attachments/assets/cbcf523a-d41c-403b-890f-08e5d21bdd6b" />


### 4.1 Load Output

Verified final Customer Summary records, New Opportunities and updated Account records.

**Screenshot:**
<img width="1142" height="459" alt="image" src="https://github.com/user-attachments/assets/0f0e54ad-954c-4fe7-8d0d-16b97db926bb" />


---

## 5. Final Result

Successfully configured the OmniScript and Data Mapper automation using:

1. Data Mapper Extract
2. Data Mapper Transform
3. Decision Matrix
4. Data Mapper Load

The automation calculates Business Potential Scores, categorizes Contacts, generates eligible Renewal/Upsell Opportunities and updates Account records.
```
