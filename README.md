# Visitor Automation System – Power Apps & Power Automate

This project is an end-to-end **Visitor Management & Approval Automation System** built using the **Microsoft Power Platform**. It automates the complete visitor lifecycle — from visitor registration to host approval and final confirmation — using **Power Apps, Dataverse, Power Automate, and Microsoft Forms**.

---

## 📌 Key Features

- Visitor registration through **Microsoft Forms**
- Automatic **host validation** using Dataverse
- **Automated email notifications** to hosts and visitors using Gmail connector
- **Host approval workflow** through a separate Microsoft Form
- **Final visitor confirmation** by security/reception
- **Role-based visitor tracking** using a Model-Driven App
- **QR-based visitor form access** using a Canvas App
- **Visitor analytics** using charts inside the Model-Driven App

---

## 🧩 Architecture Overview

**Microsoft Forms → Power Automate → Dataverse → Model-Driven App → Gmail Notifications → Final Visitor Approval**

---

## 🗄️ Dataverse Tables

### 1. Host Table (`vstr_host`)
Stores the internal hosts.

Fields:
- Host Name  
- Work Email  

---

### 2. Visitor Table (`vstr_visitor`)
Stores all visitor requests and approval states.

Fields:
- Visitor Name  
- Visitor Email  
- Visit Date  
- Purpose  
- Host Name Entered  
- Host Email Entered  
- Host Decision (Pending / Accepted / Rejected)  
- Visitor Status (New / Sent to Host / Approved / Rejected)  
- Host Comments  

---

## 🔁 Power Automate Flows

### ✅ 1. Visitor Form → Check Host → Create Visitor
- Triggered when visitor submits Microsoft Form.
- Validates host email in Dataverse.
- Creates a visitor record with appropriate status.

---

### ✅ 2. Send to Host
- Triggered manually from the Model-Driven App.
- Sends approval email to host with Microsoft Form link.
- Updates visitor status to "Sent to Host".

---

### ✅ 3. Host Approval → Update Visitor + Notify Security
- Triggered when host submits approval Microsoft Form.
- Updates:
  - Host decision (Accepted / Rejected)
  - Host comments
  - Visitor status
- If rejected, visitor is automatically closed.

---

### ✅ 4. Final Approve to Visitor
- Triggered manually by security/reception.
- If host decision is Accepted:
  - Updates visitor as "Final Approved"
  - Sends final confirmation email to visitor with visit date.

---

## 📱 Apps Used

- ✅ **Model-Driven App**  
  Used by security/reception to manage visitors and hosts.

- ✅ **Canvas App (Visitor Form QR)**  
  Displays QR code for visitor Microsoft Form.

---

## 🛠️ Tech Stack

- Microsoft Power Apps (Canvas + Model-Driven)
- Microsoft Dataverse (Common Data Service)
- Power Automate (Cloud Flows)
- Microsoft Forms
- Gmail Connector
- Power Fx Expressions
- GitHub for version control

---

## 🎯 Use Case

This system replaces:
❌ Paper registers  
❌ Manual phone calls  
❌ Manual approval tracking  

With:
✅ Fully automated visitor registration  
✅ Email-based host approval  
✅ Centralized Dataverse tracking  
✅ Real-time visitor status monitoring  

---

## 🚀 Future Enhancements

- QR-based visitor gate pass
- SMS notifications
- Power BI dashboard for visitor analytics
- Security badge auto-generation
- Azure AD integration for host validation

---

## 📎 Author

**Tharun Kumar**  
Power Platform | Automation | Dataverse | Power Apps
