# SAP S/4HANA Zero-Touch P2P & ERS Automation (End-to-End Case Study)

This repository documents an end-to-end **Zero-Touch Procure-to-Pay (P2P)** and **Evaluated Receipt Settlement (ERS)** automation workflow executed on **SAP S/4HANA (MM-FI Integration)**.

The objective was to eliminate manual intervention across the procurement lifecycle: from automatic **Reorder-Point MRP planning**, to chained **PR-to-PO background conversion**, controlled **Release Strategy validation**, **Goods Receipt (GR)**, and automated **ERS invoice settlement** with **FI document posting**.

---

## Business Process Architecture

- **1. Master Data Setup:** BP (Auto PO + ERS) + Material (`VB` / `HB`) + Fixed Vendor Source List (`ME01`)
- **2. Background Job (`Z_ZERO_TOUCH_P2P`):**
  - *Step 1:* `PPH_MRP_START` (`MD01N`) → Auto-creates Purchase Requisition (**PR `10002251`**)
  - *Step 2:* `RM06BB30` (`ME59N`) → Auto-converts PR to Purchase Order (**PO `4500000192`**)
- **3. Control Gate & Exception Handling:**
  - *MIGO Attempt:* Blocked (`"Purchasing document 4500000192 not yet released"`)
  - *ME29N Approval:* Released by Manager (`MA`)
- **4. Goods Receipt (`MIGO 101`):** Material Document **`5000000405`** (`150 PC` / `15,000.00 EUR`)
- **5. Background Job (`Z_AUTO_ERS_INVOICE`):**
  - `RMMR1MRS` (`MRRL`) → Auto-creates MM Invoice (**`5105600229`**) & FI Doc (**`5100000041`**)

---

## Key Master Data & Document Trace

| Object / Document | Value / ID | Description |
| :--- | :--- | :--- |
| **Plant / Purch. Org.** | `1010` | Hamburg / Purch. Org. 1010 |
| **Supplier (BP)** | `1000600` / `1000008` | ANADOLU CELIK VE METAL SAN. A.S. (Auto PO & ERS enabled) |
| **Material** | `640` | ST37 SOGUK CESME CELIK MIL (20mm) — MRP `VB`, ROP `100`, Max `150` |
| **Purchase Requisition (PR)** | `10002251` (Item `10`) | Generated automatically by MRP Live (`PPH_MRP_START`) |
| **Purchase Order (PO)** | `4500000192` | Auto-created via `RM06BB30` (`150 PC x 100.00 EUR`) |
| **Goods Receipt (GR)** | `5000000405` | Movement Type `101` (`MIGO`) — `15,000.00 EUR` |
| **ERS Invoice (MM)** | `5105600229` | Auto-settled via `RMMR1MRS` (`MRRL` background job) |
| **Accounting Doc (FI)** | `5100000041` | Automated FI posting linked to ERS settlement |

---

## Step-by-Step Execution & Evidence

### 1. Master Data & Automation Prerequisites
* **BP / Supplier Configuration:** Activated *Automatic Purchase Order* and *Eval. Receipt Settlement (ERS)* flags for Purchasing Organization `1010`.
* **Material Master (`MM03`):** Activated *Autom. PO* in Purchasing view; set MRP Type `VB` (Reorder Point `100`), Lot Sizing `HB`, and Maximum Stock Level `150`.
* **Source List (`ME01`):** Maintained fixed vendor `1000008` for automated MRP source determination.

![BP Auto PO and ERS](01_BP_Supplier_AutoPO_ERS.jpg)
![Material MRP1](03_MM03_Material_MRP1_ReorderPoint.jpg)
![Source List](04_ME01_Source_List_FixedVendor.jpg)

### 2. Multi-Step Zero-Touch Background Job (`SM36` / `SM37`)
Created variants `Z_MRP_640` (`PPH_MRP_START`) and `Z_VAR_640` (`RM06BB30`), chained into a single multi-step background job **`Z_ZERO_TOUCH_P2P`**:
* **Step 1:** `PPH_MRP_START` generated PR `10002251` (`150 PC`).
* **Step 2:** `RM06BB30` automatically converted PR `10002251` into PO `4500000192`.

![Job Summary](15_SM36_Job_Summary_Z_ZERO_TOUCH_P2P.jpg)
![Spool PO Created](17_SP01_Spool_Output_PO_4500000192_Created.jpg)

### 3. Release Strategy Control & Goods Receipt (`MIGO` / `ME29N`)
* **Governance Check:** Attempting `MIGO` before approval triggered `Purchasing document 4500000192 not yet released`.
* **Approval (`ME29N`):** Approved release code `MA` (Manager), updating status to `G - Released`.
* **Goods Receipt (`MIGO`):** Posted Movement Type `101`, generating Material Document **`5000000405`**.

![MIGO Blocked Error](18_MIGO_Error_PO_Not_Yet_Released.jpg)
![ME29N Release](19_ME29N_PO_Release_Strategy_Approved.jpg)
![MIGO GR Posted](20_MIGO_GR_Material_Doc_5000000405_Posted.jpg)

### 4. Automated ERS Invoice Settlement (`MRRL` / `RMMR1MRS`)
* Configured variant `Z_ERS_AUTO_640` and scheduled background job **`Z_AUTO_ERS_INVOICE`**.
* Executed a **Test Mode** verification (`Spool 55352`), followed by the **Live Run** (`Spool 55384`), automatically posting:
  * **MM Invoice Document:** `5105600229` (2026)
  * **FI Accounting Document:** `5100000041`

![ERS Live Spool](26_SP01_Spool_ERS_Live_Invoice_5105600229.jpg)
![PO History Final](27_ME23N_PO_History_GR_And_ERS_IR.jpg)
