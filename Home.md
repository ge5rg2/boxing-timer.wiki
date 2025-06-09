# Boxing-Timer API Specification

This document is a Backend API specifictaion for implement of Boxing-Timer APP

## 📖 CORE Guideline

* [[API data naming convention | API-Data-Naming-Convention]]
* [[User roles and Workflow | User-Roles-and-Workflow]]
* [[ API token verification | API-Token-Verification]] 
* [[ ERD | ERD ]]

## 🚀 API Endpoint list

### 🔑 Auth - `/api/v1/auth`

* `POST /register` - [[Create a user | Auth-Register]]
* `POST /login` - [[Login | Auth-Login]]
* `POST /change-password` - [[ Change the password | Auth-Change-Password]]
* `POST /logout` - [[Logout | Auth-Logout]]
* `OAuth` - [[TBD | TBD]]

---

### 👤 Member - `/api/v1/members`

* `GET /me` - [[Get me | Member-Get-Me]]
* `PATCH /{memberId}` - [[Update the user information | Member-Update-User]]

---
