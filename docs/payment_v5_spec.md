# 🇧🇷 Open Finance Brasil: Payment Initiation API v5.0.0-rc.1

## 1. Executive Summary
Version 5.0.0-rc.1 is a pivotal release for the Brazilian Open Finance ecosystem, primarily driven by the **"Marco A"** regulatory roadmap. Its core mission is to enable **Pix por Aproximação** (Contactless Pix) and significantly reduce user friction through the **Jornada Sem Redirecionamento (JSR)**.

---

## 2. Key Innovations & "New Ways to Pay"

### 2.1 Jornada Sem Redirecionamento (JSR 2.2.0)
The most significant UX improvement. It allows users to authorize payments directly within the PISP (Initiator) environment without being redirected to their bank's app for every transaction.
*   **Mechanism:** Relies on **Device Binding (Vínculo de Dispositivo)**. Once a device is bound and trusted, subsequent authorizations use signed tokens (JWS) in the background.
*   **Use Case:** Contactless Pix via digital wallets and high-frequency low-value payments.

### 2.2 Pix Saque & Pix Troco
Integration of cash-out and change-back functionalities into the Open Finance flow.
*   **New Modalities:** `WITHDRAW` (Saque) and `CHANGE` (Troco).
*   **Security:** The ITP must now process a `payloadJWS` provided by the merchant’s PSP to ensure the transaction's integrity.

### 2.3 Pix Automático (Recurrent v2.0.0)
Refined support for "set and forget" payments.
*   **Cycle Management:** New fields like `effectiveStartDateTime` and `fixedAmount` to manage subscription-like behaviors.
*   **Consent Lifecycle:** Extended validity for consents that govern multiple future payments.

---

## 3. The v5 Payment Lifecycle

The process remains split into two distinct phases but with tighter validation rules.

### Phase A: Consent (`/consents`)
1.  **Request:** ITP initiates a `POST /consents`. 
    *   *v5 Change:* Inclusion of `payloadJWS` for Saque/Troco and detailed recurrence objects.
2.  **Authorization:** 
    *   **Standard:** User is redirected to the ASPSP (Bank).
    *   **JSR:** Authorization happens via a background "handshake" using the bound device's certificate.
3.  **States:** `AWAITING_AUTHORISATION` ➔ `AUTHORISED` (or `PARTIALLY_ACCEPTED`).

### Phase B: Payment (`/pix/payments`)
1.  **Trigger:** ITP executes `POST /pix/payments` using the authorized `consentId`.
2.  **DICT Validation (Critical Business Rule):** Mandatory real-time or asynchronous validation of the Pix Key against the Central Bank's DICT directory.
    *   If the key is invalid or fraud is suspected, the status must move to `RJCT` (Rejected) immediately.
3.  **Final Status:** `ACSC` (Accepted Settlement Completed).

---

## 4. Technical & Security Standards

### 4.1 FAPI-BR Compliance
All payloads must be signed using **JWS (JSON Web Signature)**. Version 5 enforces stricter adherence to the Financial-grade API profile to ensure non-repudiation, especially for the new JSR tokens.

### 4.2 Idempotency Rules
*   **Header:** `x-idempotency-key` is mandatory.
*   **TTL:** Keys are valid for **24 hours**.
*   **Integrity:** If the same key is sent with different data (e.g., changed amount), the server **must** return `422 Unprocessable Entity`.

---

## 5. Summary of Main Field Changes

| Field/Object | Action | Context |
| :--- | :--- | :--- |
| `payloadJWS` | **New** | Required for Pix Saque and Pix Troco. |
| `effectiveStartDateTime` | **New** | Defines the start of a recurrent payment series. |
| `WITHDRAW` / `CHANGE` | **New Enum** | Added to `data.payment.type`. |
| `ibgeTownCode` | **Updated** | Refined validation for proximity-based payments. |

---

## 6. Business Constraints (DICT Rule)
*   **Synchronous:** For immediate payments, the ASPSP must validate the Pix key *before* returning success to the PISP.
*   **Asynchronous:** For scheduled payments, validation occurs at the time of settlement. If the key was deleted or changed in the interim, the payment is rejected with a specific error code.

---

## 7. Official Documentation & Future Updates
For detailed technical guides, sequence diagrams, and future updates regarding the Payment API v5, please consult the official Open Finance Brasil portal:
*   [SV API - Pagamentos (Official Documentation)](https://openfinancebrasil.atlassian.net/wiki/spaces/OF/pages/17375943/SV+API+-+Pagamentos)
