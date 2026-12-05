# ☁️ Cloud Services Management System (CloudMS)

CloudMS is a simple model of a platform where a customer can register, browse cloud services, request a service, manage a subscription, pay invoices and open support tickets. This repository holds the system analysis and design work — the UML and data flow diagrams — plus a short slide deck that explains each diagram in plain English.

## ✅ Project Status

| Part | Status |
| --- | --- |
| System Analysis & Design | ✅ Done |
| Dashboard | 🚧 Coming soon |
| SQL | 🚧 Coming soon |
| Python | 🚧 Coming soon |
| Excel | 🚧 Coming soon |

## 🗺️ Diagrams at a glance

> 🖼️ **About these images:** All nine pictures below are rendered from the nine diagram pages in `Nimbus_Core_SAD_Project.pdf`, which is generated from `diagrams/CloudMS_UML_DFD_Diagrams.drawio`. No redrawing, simplifying or AI-generated graphics were used.

### 1. Use Case Diagram

<img src="images/01-use-case.png" alt="Use Case Diagram showing CloudMS actors and use cases" width="100%">

This is the "who can do what" map for CloudMS.  
The stick figures are actors: Customer (split into Individual and Enterprise Customer), Cloud Administrator, Billing Officer, Support Engineer, Manager and the external Payment Gateway.  
Blue ovals are the main jobs, such as Request Cloud Service; yellow ovals are supporting steps such as Log In and Escalate Ticket, and dashed arrows mark `include` and `extend` links.  

### 2. Activity Diagram 1 — Service Request & Provisioning

<img src="images/02-activity-service-request.png" alt="Activity diagram for service request and provisioning" width="100%">

This diagram follows one service request from start to finish across three swimlanes: Customer, System and Cloud Administrator.  
The customer logs in, browses the catalog and submits a request; the system validates the data and saves it; the administrator reviews the request and checks the quota.  
If approved, the system provisions the resources, creates the subscription and starts the billing cycle; if invalid or rejected, the flow goes back for a correction or ends with a rejection notice.  

### 3. Activity Diagram 2 — Billing & Payment

<img src="images/03-activity-billing-payment.png" alt="Activity diagram for billing and payment" width="100%">

This diagram shows how usage becomes an invoice and how the customer pays it, using four swimlanes: Customer, Payment Gateway, System and Billing Officer.  
The system collects usage records, calculates charges, generates the invoice and sends it to the customer.  
The customer selects a payment method and submits payment; the gateway processes it, the system records the payment and issues a receipt, and the billing officer verifies the record.  
If payment fails the customer retries with another method; if the invoice is still unpaid by the due date it is flagged overdue, a reminder is sent and the service may be suspended.  

### 4. Activity Diagram 3 — Support Ticket Handling

<img src="images/04-activity-support-ticket.png" alt="Activity diagram for support ticket handling" width="100%">

This diagram shows what happens after a customer reports a problem, with Customer, System and Support Engineer swimlanes.  
The customer submits a ticket and the system creates it and auto-assigns it by category.  
The engineer reviews the details and resolves the issue at Tier 1 or escalates it to Tier 2, and the system then updates the ticket and notifies the customer.  
The customer reviews the solution and the ticket is closed, or reopened if the issue is not solved.  

### 5. Activity Diagram 4 — Registration & Verification

<img src="images/05-activity-registration.png" alt="Activity diagram for customer registration and verification" width="100%">

This diagram shows how a new customer account is created and verified, using Customer and System swimlanes.  
The customer fills in and submits the registration form, and the system validates the data and checks that the email is unique.  
The system then creates a pending account and sends a verification email; when the customer clicks the link within 24 hours, the account is activated and the customer can log in.  
Invalid data is corrected by the customer, and a pending account that is not verified in time is deleted.  

### 6. Class Diagram

<img src="images/06-class-diagram.png" alt="Class Diagram showing CloudMS classes, inheritance and relationships" width="100%">

Each box is a class: the name is on top, attributes are in the middle and methods are at the bottom.  
Customer, SupportEngineer, Administrator, BillingOfficer and Manager inherit from the abstract User class, while CardPayment and BankTransfer inherit from the abstract Payment class and add actions such as `authorize()` and `confirmTransfer()`.  
Labelled lines show links and multiplicities, such as a Customer submitting many ServiceRequests or an Invoice being settled by Payments.  
Filled diamonds mark composition (UsageRecord in Subscription, InvoiceLine in Invoice, TicketComment in SupportTicket and ServicePlan in CloudService), while the hollow diamond is aggregation: ServiceCatalog lists CloudService, whose services and plans can outlive that catalog.  

### 7. DFD Context Diagram (Level -1)

<img src="images/07-dfd-context.png" alt="DFD Context Diagram showing CloudMS as one process" width="100%">

This is the big picture: the whole CloudMS system is drawn as one process numbered 0, with no data stores.  
The outside entities are Customer, Cloud Administrator, Support Engineer, Billing Officer, Payment Gateway and Manager.  
Arrows show data crossing the system boundary, such as the Customer sending a Service Request and receiving a Service Confirmation, or the Payment Gateway returning a Payment Confirmation.  
This Context Diagram (Level -1) is the top level, and the Level 0 DFD below is balanced with it.  

### 8. DFD Level 0

<img src="images/08-dfd-level-0.png" alt="DFD Level 0 showing seven processes and five data stores" width="100%">

This opens process 0 into seven main processes numbered 1.0 to 7.0 and is balanced with the Level -1 Context Diagram.  
The data stores are D1 Customer Accounts, D2 Service Requests, D3 Active Subscriptions, D4 Invoices & Payments and D5 Support Tickets.  
Every arrow carries data from a process to a store or another process, and the outside entities match the Context Diagram.  
For example, 1.0 Register Customer writes Account Info to D1, 2.0 Submit Service Request writes to D2, and 4.0 Generate Invoice reads Usage Data from D3.  

### 9. DFD Level 1 — Process 5.0 Process Payment

<img src="images/09-dfd-level-1.png" alt="DFD Level 1 decomposition of Process Payment" width="100%">

This zooms into one Level 0 process, 5.0 Process Payment, and splits it into 5.1 Validate Payment Details, 5.2 Send Payment Request, 5.3 Confirm Payment and 5.4 Record Payment & Issue Receipt.  
The outside entities are Customer, Billing Officer and Payment Gateway, and D4 Invoices & Payments is drawn twice only to keep arrows from crossing.  
Details are validated, the gateway receives a request and returns a confirmation, and the billing officer supplies payment verification.  
Step 5.4 saves a Payment Record to D4 and sends the customer a Payment Receipt, and these inputs and outputs are balanced with process 5.0 in Level 0.  

## 📁 Folder Structure

```text
CloudMS-System-Analysis/
├── README.md
├── Nimbus_Core_SAD_Project.pdf
├── diagrams/
│   └── CloudMS_UML_DFD_Diagrams.drawio
├── images/
│   ├── 01-use-case.png
│   ├── 02-activity-service-request.png
│   ├── 03-activity-billing-payment.png
│   ├── 04-activity-support-ticket.png
│   ├── 05-activity-registration.png
│   ├── 06-class-diagram.png
│   ├── 07-dfd-context.png
│   ├── 08-dfd-level-0.png
│   └── 09-dfd-level-1.png
├── slides/
│   └── CloudMS_UML_DFD_Slides.pptx
├── dashboard/               (coming soon)
│   └── README.md
├── sql/                     (coming soon)
│   └── README.md
├── python/                  (coming soon)
│   └── README.md
├── excel/                   (coming soon)
│   └── README.md
└── .gitignore
```

## Author 👩‍💻

**Menna** — [github.com/Menna-Rady](https://github.com/Menna-Rady)

## Want more details? 📎

The full project documentation is here: [Nimbus_Core_SAD_Project.pdf](Nimbus_Core_SAD_Project.pdf).

The full beginner-friendly slide deck is here: [CloudMS_UML_DFD_Slides.pptx](slides/CloudMS_UML_DFD_Slides.pptx).

> **Google Slides link:** `PASTE_YOUR_GOOGLE_SLIDES_LINK_HERE` — fill this in later.
