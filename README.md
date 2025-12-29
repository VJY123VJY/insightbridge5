# InsightBridge – Secure Ingest API

InsightBridge is a secure telemetry ingestion service built using **FastAPI** with **JWT-based authentication**, **nonce replay protection**, and **decision enforcement logic**.

---

## 🚀 Features

- JWT Authentication (HS256)
- Token Time Validation (`iat`, `nbf`, `exp`)
- Clock skew handling
- Nonce replay attack prevention
- Secure `/ingest` endpoint
- Structured accept/reject decision system

---

## 🏗️ System Architecture

Client → JWT Token → API Gateway → Validation Layer → Decision Engine → Response

---

## 🔐 JWT Token Validation

The system validates tokens using the following checks:

- Signature verification using secret key
- Token expiration (`exp`)
- Not-before validation (`nbf`)
- Issued-at verification (`iat`)
- Clock skew tolerance

If any check fails, the request is rejected.

---

## 📡 API Endpoint

### POST `/ingest`

#### Headers
