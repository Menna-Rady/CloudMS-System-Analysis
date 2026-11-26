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

> 🖼️ **Image note:** The original folder did not contain any PNG exports, so the pictures below are clearly labelled placeholders. Export each page from `diagrams/CloudMS_UML_DFD_Diagrams.drawio` into `images/` using the file name shown in the image's alt text, then replace the placeholder URL with `images/<file name>`.

### 1. Use Case Diagram

![Use Case diagram placeholder — add images/use-case.png](https://placehold.co/1200x640/eaf2ff/35507a?text=Use%20Case%20Diagram%0Aplaceholder)

This is the "who can do what" map for CloudMS.  
The stick figures are actors: Customer (split into Individual and Enterprise Customer), Cloud Administrator, Billing Officer, Support Engineer, Manager and the external Payment Gateway.  
The ovals inside the big box are things the system can do, like Request Cloud Service or Pay Invoice.  
Read a line from an actor to an oval to see who uses it: a customer requests a service, while the admin reviews and provisions it.  
Dashed `include` arrows are steps that always happen, such as Log In; `extend` arrows are optional, such as Escalate Ticket.  

### 2. Activity Diagram — Service Request

![Activity: Service Request placeholder — add images/activity-service-request.png](https://placehold.co/1200x640/fff7e6/8a5a00?text=Activity%3A%20Service%20Request%0Aplaceholder)

This diagram follows one service request from start to finish.  
The three swimlanes are Customer, System and Cloud Administrator, so each action sits with whoever does it.  
Read it top to bottom: the arrows show the order, and the yellow diamonds are yes/no checks like "Data valid?" and "Approved?".  
Example: a customer asks for a service, the admin checks the quota and approves it, then the system provisions it, creates a subscription and starts the billing cycle.  
If the answer is "invalid" or "rejected", the flow goes back for a correction or ends with a rejection notice.  

### 3. Activity Diagram — Billing & Payment

![Activity: Billing and Payment placeholder — add images/activity-billing-payment.png](https://placehold.co/1200x640/e6f7f1/1f6b52?text=Billing%20%26%20Payment%0Aplaceholder)

This diagram shows how usage becomes an invoice and how the customer pays it.  
The four swimlanes are Customer, Payment Gateway, System and Billing Officer.  
Start where the system collects usage, calculates charges and sends an invoice; then follow the two yellow decisions "Paid by due date?" and "Payment successful?".  
Example: the customer pays by card, the gateway confirms it, the system records the payment and sends a receipt, and the billing officer verifies the record.  
The "no" paths show a retry with another method, a payment reminder and service suspension if the invoice stays unpaid.  

### 4. Activity Diagram — Support Ticket

![Activity: Support Ticket placeholder — add images/activity-support-ticket.png](https://placehold.co/1200x640/fdeaf1/7a1f5c?text=Support%20Ticket%0Aplaceholder)

This diagram shows what happens after a customer reports a problem.  
The lanes are Customer, System and Support Engineer; the system creates the ticket and auto-assigns it by category.  
Read down the arrows: the engineer reviews the ticket, and the diamond "Can resolve at Tier 1?" decides whether to solve it or escalate to Tier 2.  
Example: a customer opens a ticket, a Tier 1 engineer solves it and adds a response, the customer reviews the solution, and then the ticket is closed.  
If the issue comes back, "Issue solved?" sends it to Reopen Ticket; if Tier 1 cannot fix it, the ticket goes to Tier 2.  

### 5. Activity Diagram — Registration

![Activity: Registration placeholder — add images/activity-registration.png](https://placehold.co/1200x640/f2e9ff/5c2d82?text=Registration%0Aplaceholder)

This diagram shows how a new customer account becomes active.  
There are two lanes, Customer and System, so you can see what the person does and what the system checks.  
Read top to bottom: fill the form, submit it, then the system validates the data and checks that the email is unique.  
Example: the system creates a pending account and sends a verification email; the customer clicks the link within 24 hours and the account is activated.  
If the details are wrong, the customer corrects them; if the link is not used in time, the pending account is deleted.  

### 6. Class Diagram

![Class Diagram placeholder — add images/class-diagram.png](https://placehold.co/1200x640/e8ecff/3730a3?text=Class%20Diagram%0Aplaceholder)

Each box is a class: the name is on top, the middle lists its data (attributes) and the bottom lists its actions (methods).  
The hollow triangle arrows show inheritance: Customer, SupportEngineer, Administrator, BillingOfficer and Manager all inherit from the italic abstract class User, so they share login and profile actions.  
In the same way, CardPayment and BankTransfer inherit from the italic abstract class Payment and add their own actions, like `authorize()` and `confirmTransfer()`.  
The labelled lines show everyday links and counts, such as a Customer submitting many ServiceRequests, or an Invoice being settled by Payments.  
Filled diamonds mean composition: the diagram treats UsageRecord as part of Subscription, InvoiceLine as part of Invoice, TicketComment as part of SupportTicket and ServicePlan as part of CloudService — the parts are owned by the whole.  
The hollow diamond means aggregation: ServiceCatalog lists ServicePlan, but a plan can still exist without that catalog.  

### 7. DFD — Context Diagram

![DFD Context placeholder — add images/dfd-context.png](https://placehold.co/1200x640/eef2f5/334155?text=DFD%20Context%0Aplaceholder)

This is the big picture: the whole CloudMS system is drawn as one green process numbered 0.  
The boxes around it are outside people or systems: Customer, Cloud Administrator, Support Engineer, Billing Officer, Payment Gateway and Manager.  
Arrows are data moving in or out, every label is a noun, and the arrow direction shows who sends it.  
Example: the Customer sends a Service Request into the system and gets back a Service Confirmation; the Payment Gateway sends a Payment Confirmation.  
There are no data stores at this level on purpose — it only shows what crosses the system boundary.  

### 8. DFD — Level 0

![DFD Level 0 placeholder — add images/dfd-level-0.png](https://placehold.co/1200x640/eef2f5/334155?text=DFD%20Level%200%0Aplaceholder)

This opens process 0 into seven main processes, numbered 1.0 to 7.0.  
The open-ended boxes D1–D5 are data stores: Customer Accounts, Service Requests, Active Subscriptions, Invoices & Payments and Support Tickets.  
Read each arrow as "this data goes from here to there"; every flow must touch a process, never go straight from one store to another.  
Example: Register Customer writes Account Info to D1, Submit Service Request writes to D2, and Generate Invoice reads Usage Data from D3.  
The outside entities are the same as in the Context Diagram, which is what "balanced" means here.  

### 9. DFD — Level 1 (Process 5.0)

![DFD Level 1 placeholder — add images/dfd-level-1.png](https://placehold.co/1200x640/eef2f5/334155?text=DFD%20Level%201%0Aplaceholder)

This zooms into just one Level 0 process: 5.0 Process Payment.  
It splits into four smaller steps: 5.1 Validate Payment Details, 5.2 Send Payment Request, 5.3 Confirm Payment and 5.4 Record Payment & Issue Receipt.  
The same outside entities appear — Customer, Billing Officer and Payment Gateway — along with data store D4 (Invoices & Payments), drawn twice only to keep arrows from crossing.  
Follow the arrows: details are validated, the gateway gets a request and returns a confirmation, and the billing officer supplies payment verification.  
Example: after confirmation, step 5.4 saves a Payment Record to D4 and sends the customer a Payment Receipt.  
The boundary check says the inputs and outputs match process 5.0 in Level 0.  

## 📁 Folder Structure

```text
CloudMS-System-Analysis/
├── README.md
├── diagrams/
│   └── CloudMS_UML_DFD_Diagrams.drawio
├── images/                  (PNG exports; placeholders used until added)
│   └── .gitkeep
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

The full beginner-friendly slide deck is here: [CloudMS_UML_DFD_Slides.pptx](slides/CloudMS_UML_DFD_Slides.pptx).

> **Google Slides link:** `PASTE_YOUR_GOOGLE_SLIDES_LINK_HERE` — fill this in later.
