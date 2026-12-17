# JAVAS Pay — Campus Coin & Payment Ledger

**Group Members:**
- FT272072 — ABDUR ROUF ITOO
- FT271020 — SRI SAYE MAGESH N
- FT271027 — A B VIGNESHVARAN
- FT272033 — K AJAY KRISHNAA
- FT271025 — JASMIN JARIWALA

**Tagline:** *Spend it once. Prove it forever.*

---

## 1. Implemented Features (`F1`–`F17` & `R1`–`R10`)
- **About Hero & Login (`F1`, `F2`):** First-screen About hero with group members, J-A-V-A-S backronym, 5-step lifecycle, and login with 7 accounts (SHA-256 password verification, `sessionStorage` session, and Quick switch).
- **Coin Lifecycle (`F3`–`F6`):**
  - **Mint (`MINT`):** Treasurer issues JVC against Rs deposits (`1 JVC = Rs 1`). Starting chain seeds Block 1 (`MINT 1,850.00 JVC` to `Diya`) and Block 2 (`MINT 150.00 JVC` to `Aarav`) cleanly without triggering student daily transfer limit `R8`.
  - **Transfer (`TRANSFER`):** Student sends JVC to another student (`0%` fee).
  - **Spend (`SPEND`):** Student pays Campus Mess or Campus Canteen with a `0.5%` fee routed to the Treasury (e.g., `150.00 JVC` → `149.25 JVC` Merchant + `0.75 JVC` Treasury).
  - **Redeem (`REDEEM`):** Merchant redeems JVC for rupees (coins are burned from total supply).
  - **Freeze / Unfreeze & KYC (`FREEZE`, `KYC_VERIFY`):** Treasurer can freeze/unfreeze wallets (`R7`) and verify Kabir's Pending KYC (`R6`).
- **Cryptography & Ledger Rules (`F7`–`F10`, `R1`–`R10`):**
  - ECDSA P-256 signatures over canonical payloads including sender `seq` (`R2`, `R4`) and SHA-256 Proof-of-Work (`00`).
  - Enforced inside `verifyBlockAuthAndSignature`, `evaluateBlockRules`, `validateChain`, and `proposeSignedBlock` inside [index.html](./index.html):
    - `R1`: Treasurer-only minting (`ROLE_PERMISSIONS`)
    - `R2`: ECDSA P-256 signature verification against Genesis registry
    - `R3`: Balance check (`replayLedger`)
    - `R4`: Per-wallet sequence number (`seq`) replay defense
    - `R5`: Access matrix role enforcement
    - `R6`: Verified KYC gate (`student_3` Kabir starts `Pending`)
    - `R7`: Frozen wallet send block
    - `R8`: Student daily spend limit (`1,000.00 JVC`)
    - `R9`: Total supply invariant (`Minted − Burned = Sum of Wallets`)
    - `R10`: No new blocks while chain is broken
- **Fee Disclosure, Granular Consent & GRO Channel (Governance Exercise):**
  - *Framing note:* A closed-loop campus wallet maps in production to prepaid payment instrument (PPI) principles rather than digital lending. We ran an automated checker, and it prompted us to add upfront consent, a clear fee disclosure, and a grievance page.
  - **Fee Disclosure & Granular Consents (`#kfsAckCheckbox`, `#consentCoreCheckbox`):** Upfront disclosure box (`0.50%` merchant fee, `Rs 0` hidden/penalty fees, direct payee settlement), downloadable `.txt` disclosure (`JAVAS-Pay-Fee-Disclosure.txt`), and two required unticked-by-default consent checkboxes (`Optional` analytics stays optional) enforced by `requireKfsAndConsent()` across `Pay`, `Transfer`, `Redeem & Burn`, and `Mint JVC`.
  - **Privacy & Grievance Redressal (`#complianceSection`):** Accessible from **Disclosure & GRO** in the topbar, listing named Nodal GRO contacts, zero contacts/call/media permissions, local browser data storage, **Revoke Optional Consent**, **Revoke All & Delete Local Data**, and interactive `GRV-XXXX` grievance ticket logging (`javas_pay_grievances_v1`).
- **Demos, Receipts, QR & Supply Check (`F11`–`F17`):**
  - **Try double spend (`150 x 2`):** Automatically prepares an exact `150.00 JVC` (`< 300 JVC`) balance first (topping up from `Treasurer` if `< 150` or parking excess with `Diya`/`Aarav` if `>= 300`), then submits two `150.00 JVC` payments back-to-back so Payment #1 succeeds (`0.00 JVC` left) and Payment #2 rejects under `R3`.
  - **Replay a payment:** Re-submits an already-signed payment block with its original `seq`; rejected under `R4`.
  - **Forge / Wrong role:** Rejected under `R2` and `R1`/`R5` and recorded in the off-chain **Rejected-Attempts Log**.
  - **Merchant Payment QR (`F15`):** Merchants generate `javaspay:` QR codes via local `./qrcode.js`; Students can load/scan them to pre-fill the Pay form.
  - **Tamper & Re-mine:** Every non-genesis block displays an inline `.tamper-row` (`tamperInput-<idx>`, **Change amount**, **Re-mine**), plus a **Jump to Tamper Block #1** shortcut in Demo Tools. Editing a past amount breaks hash, signature, and supply bar; Re-mine re-hashes without re-signing so edited data remains invalid.

---

## 2. Vendored QR Library
- **Library:** `qrcode-generator` v1.4.4 (MIT License, Copyright (c) 2009 Kazuhiko Arase)
- **File:** `./qrcode.js` (loaded offline; no external CDN scripts)

---

## 3. Demo Credentials

| Account ID | Name & Role | Password | Starting State |
|---|---|---|---|
| `student_1` | Aarav (Student) | `aarav123` | `150.00 JVC` · KYC Verified |
| `student_2` | Diya (Student) | `diya123` | `1,850.00 JVC` · KYC Verified |
| `student_3` | Kabir (Student) | `kabir123` | `0.00 JVC` · **KYC Pending** |
| `mess` | Campus Mess (Merchant) | `mess123` | `0.00 JVC` · KYC Verified |
| `canteen` | Campus Canteen (Merchant) | `canteen123` | `0.00 JVC` · KYC Verified |
| `treasurer` | Treasurer (Issuer) | `treasury123` | `0.00 JVC` fee reserve |
| `auditor` | Auditor (Read-only) | `auditor123` | Read-only (no keypair) |

---

## 4. Presentation Script (10 Minutes)
1. **0:00–2:00:** Problem (lost coupons, double spending) and J-A-V-A-S coin idea on the About hero.
2. **2:00–4:00:** Log in as **Treasurer** (`treasury123`), tick both **Required 1 (Fee Disclosure)** and **Required 2 (Execution Consent)** checkboxes *(rehearse these two ticks for live forms!)*, mint coins to a student, verify Kabir's KYC if desired, and show the **Supply Bar** (`Minted − Burned = Wallets OK`).
3. **4:00–6:00:** Quick switch to **Aarav** (`aarav123`), tick both Required disclosure/consent boxes, pay **Campus Mess** `150.00 JVC` (or load Mess QR), show `149.25 JVC` + `0.75 JVC` fee split and paper-bill receipt.
4. **6:00–8:00:** Run **Try double spend (`150 x 2`)** (auto-prepares an exact `150.00 JVC` balance first if needed so Payment #1 succeeds and Payment #2 rejects under `R3`), **Replay a payment** (`R4`), and **Forge a payment** (`R2`), pointing to the **Rejected-Attempts Log**.
5. **8:00–10:00:** Click **Jump to Tamper Block #1**, edit an old block amount and click **Change amount** (chain breaks, Supply Bar turns red), click **Re-mine** (hashes fix, signature remains invalid), open **Disclosure & GRO**, click **Reset demo**, and discuss roadmap & limitations.

---

## 5. Known Limitations
- Single-browser simulation (`localStorage` + `sessionStorage`) with no backend server or P2P validator consensus.
- Simulated JVC money and mock KYC; private ECDSA P-256 keys and demo password hashes reside locally in the browser.
- Lightweight `00` Proof-of-Work difficulty for instant mobile demos.
