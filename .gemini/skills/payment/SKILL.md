---
name: payment
description: A skill for creating an event modeling specification for the Open Finance Brasil Payment Initiation API.
---

# [SKILL: PAYMENT] - Open Finance Brasil Payment Event Modeling Specialist
**Goal**: To create an event modeling specification for the Open Finance Brasil Payment Initiation API.

## 1. Overview
This skill provides the building blocks for creating an event modeling specification for the Open Finance Brasil Payment Initiation API. It defines the commands, events, and read models related to immediate and recurrent Pix payments.

## 2. Available Actions (API Endpoints to be modeled)
The following actions represent the API endpoints that need to be modeled as part of the event modeling specification.

### 2.1 Model Payment Consent Creation
* **Description**: Models the creation of a payment consent.
* **Endpoint**: `POST /consents`
* **Command**: `CreatePaymentConsent`
* **Event**: `PaymentConsentCreated`
* **Read Model**: `PaymentConsent`

### 2.2 Model Payment Consent Status Query
* **Description**: Models the query of a payment consent status.
* **Endpoint**: `GET /consents/{consentId}`
* **Command**: `GetPaymentConsentStatus`
* **Read Model**: `PaymentConsent`

### 2.3 Model Pix Payment Creation
* **Description**: Models the creation of a Pix payment.
* **Endpoint**: `POST /pix/payments`
* **Command**: `CreatePixPayment`
* **Event**: `PixPaymentCreated`
* **Read Model**: `PixPayment`

### 2.4 Model Pix Payment Status Query
* **Description**: Models the query of a Pix payment status.
* **Endpoint**: `GET /pix/payments/{paymentId}`
* **Command**: `GetPixPaymentStatus`
* **Read Model**: `PixPayment`

### 2.5 Model Pix Payment Cancellation
* **Description**: Models the cancellation of a Pix payment.
* **Endpoint**: `PATCH /pix/payments/{paymentId}`
* **Command**: `CancelPixPayment`
* **Event**: `PixPaymentCancelled`
* **Read Model**: `PixPayment`

## 3. State Machine
This section describes the state machine for the payment process.

### 3.1 Consent State Machine
The following are the possible states for a payment consent:
*   **AWAITING_AUTHORISATION**: Initial state. Waiting for user authorization.
*   **PARTIALLY_ACCEPTED**: Partially accepted. Requires more authorizations.
*   **AUTHORISED**: Authorized. Ready to be consumed.
*   **REJECTED**: Rejected by the user or by the institution.
*   **CONSUMED**: Consumed. The payment has been initiated.

### 3.2 Payment State Machine (Pix)
The following are the possible states for a Pix payment:
*   **RCVD**: Received. The payment request has been received and is awaiting validation.
*   **CANC**: Cancelled. The payment has been cancelled by the user.
*   **ACCP**: Accepted Customer Profile. The payment has been accepted and is ready for settlement.
*   **ACPD**: Accepted Clearing Processed. The payment has been submitted for settlement.
*   **RJCT**: Rejected. The payment has been rejected by the institution or by the SPI.
*   **ACSC**: Accepted Settlement Completed Debtor Account. The payment has been successfully completed.
*   **PDNG**: Pending. The payment is temporarily held for analysis.
*   **SCHD**: Scheduled. The payment has been successfully scheduled.

## 4. Actors
The following actors interact with the payment flow:
*   **Debtor (User / Payer)**: The individual or entity initiating the payment.
*   **Creditor (Payee / Receiver)**: The individual or entity receiving the payment.
*   **Payment Initiation Service Provider (PISP / ITP)**: The service provider that initiates the payment on behalf of the Debtor.
*   **Account Servicing Payment Service Provider (ASPSP / Account Holding Institution)**: The institution that holds the Debtor's account.
*   **DICT (Transactional Account Identifier Directory / Pix Key Database)**: The system that manages Pix keys and facilitates payment routing.

## 5. Best Practices for Event Modeling
- **Idempotency**: Refer to section 5.5 for detailed idempotency guidelines.
- **Error Handling**: Model how the system handles API errors and communicates them to the user.
- **Security**: Model the security aspects of the API, including OAuth2 and JWS payload signing.

### 5.4 DICT Consultation Business Rule

**Objective:** To ensure the accuracy and security of Pix payments by verifying Pix keys against the DICT (Transactional Account Identifier Directory) before payment settlement, as mandated by RESOLUÇÃO BCB Nº 360, DE 7 DE DEZEMBRO DE 2023.

**Business Impact:** This rule prevents payments to incorrect or fraudulent Pix keys, protecting both payers and payees, and maintaining the integrity of the payment ecosystem.

**Process Implications:**

*   **Immediate Payments (Synchronous Processing):**
    *   **Prior to payment creation:** The system must validate the Pix key against the DICT.
    *   **If Pix key is invalid:** The payment will be rejected immediately. The customer's payment consent will still be marked as 'CONSUMED', indicating the attempt was processed, but no funds will be transferred due to the invalid key. The customer will receive an immediate notification that the payment failed due to incorrect details.
    *   **If potential fraud is detected:** The payment will be rejected immediately, and the customer will be informed of the failed transaction due to security concerns.

*   **Scheduled/Asynchronous Payments:**
    *   **Initial Payment Creation:** The system will accept the payment request and consume the payment consent. The payment will enter a 'Received' (RCVD) status.
    *   **Asynchronous Validation:** The Pix key validation against the DICT will occur in the background.
    *   **If Pix key is invalid (post-creation):** The payment will eventually be rejected (status 'RJCT') after the asynchronous validation. The customer will be informed of the rejection when they check the payment status, noting the reason for invalid details.
    *   **If potential fraud is detected (post-creation):** The payment will be rejected (status 'RJCT') due to fraud suspicion. The customer will be informed of the rejection when they check the payment status, citing security concerns.

### 5.5 Idempotency Rule
The Idempotency rule ensures payment transaction security by preventing the same operation from being processed or charged more than once due to connection failures or accidental resubmissions. To achieve this, the system utilizes the `x-idempotency-key` header as a unique identifier for each instruction.

**Business Guidelines:**
*   **Duplication Prevention:** The use of the `x-idempotency-key` ensures that if the same request is sent repeatedly within a 24-hour period, the system will not create a new payment, returning only the status of the original transaction.
*   **Data Integrity:** If a resubmission attempt uses an existing `x-idempotency-key` but contains altered payment data (such as amount or payee), the operation will be rejected to prevent fraud or operational errors.
*   **Processing Continuity:** In cases of a timeout, the partner must resubmit using the same `x-idempotency-key` to confirm if the payment was completed, rather than generating a new order.
*   **Security Scope:** Each key is valid only for its respective service (endpoint), allowing the same identifier to be reused for different types of operations, but never for the same payment.
