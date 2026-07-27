# SAP-MM-Learning-Notes
Personal notes on SAP S/4HANA MM — Procure-to-Pay cycle, master data, T-codes &amp; MM-FI integration
Notes compiled during my SAP S/4HANA Materials Management training (PUMO Technovation, Dec 2025 – Apr 2026). Covers the Procure-to-Pay cycle, master data, and key transaction codes.

---

## 1. Procure-to-Pay (P2P) Cycle Overview

The P2P cycle is the core process flow in SAP MM, covering the journey from identifying a need to paying the vendor.

1. **Purchase Requisition (PR)** — Internal request to procure material/service
2. **Purchase Order (PO)** — Formal order sent to vendor based on PR
3. **Goods Receipt (GR)** — Material physically received and posted in system
4. **Invoice Verification (IV)** — Vendor invoice checked against PO and GR (3-way match)
5. **Payment** — Processed via Finance (FI) after invoice verification

---

## 2. Master Data

### Material Master (MM01 / MM02 / MM03)
- Central repository of all data needed to manage a material
- Organized into **views**: Basic Data, Purchasing, MRP, Accounting, Storage, etc.
- Material Type (e.g., ROH – Raw Material, HALB – Semi-finished, FERT – Finished) determines which views are relevant
- Maintained at different organizational levels: Client, Plant, Storage Location

### Vendor Master (XK01 / XK02 / XK03)
- Contains all information about a vendor: general data, company code data, purchasing organization data
- Vendor Account Group determines the field structure and number range
- Payment terms, reconciliation account, and purchasing data are key fields for MM-FI integration

---

## 3. Key Transaction Codes

| T-Code | Description |
|---|---|
| **ME51N** | Create Purchase Requisition |
| **ME52N** | Change Purchase Requisition |
| **ME21N** | Create Purchase Order |
| **ME22N** | Change Purchase Order |
| **ME23N** | Display Purchase Order |
| **MIGO** | Goods Movement (Goods Receipt / Issue) |
| **MIRO** | Enter Incoming Invoice (Invoice Verification) |
| **MM01** | Create Material Master |
| **MM02** | Change Material Master |
| **MM03** | Display Material Master |
| **XK01** | Create Vendor Master (Centrally) |
| **XK02** | Change Vendor Master |

---

## 4. Inventory Management

- Managed via **Movement Types** (e.g., 101 – GR for PO, 201 – Goods Issue to Cost Center, 301 – Transfer Posting)
- Stock types tracked: Unrestricted, Blocked, Quality Inspection
- MIGO is the central transaction for all goods movements

---

## 5. MM-FI Integration

- Every goods receipt and invoice posting triggers an accounting entry in Finance
- Key integration point: **Valuation Class** (in Material Master → Accounting view) determines which G/L accounts are hit
- Automatic Account Determination (OBYC) maps transaction keys (e.g., BSX, WRX, GBB) to G/L accounts
- Ensures inventory movements are reflected accurately in the company's books

---

## 6. Basic SPRO Configuration Concepts

- SPRO (SAP Project Reference Object) is the central transaction for customizing
- Common MM config areas:
  - Defining Plant, Storage Location, Purchasing Organization
  - Assigning Purchasing Organization to Company Code / Plant
  - Maintaining Number Ranges for PR/PO documents
  - Setting up Automatic Account Determination

---

*These notes are based on hands-on training exercises and are continuously updated as I learn more.*

