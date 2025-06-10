# Boxing-Timer API Specification

This document is a Backend API specifictaion for implement of Boxing-Timer APP

## 📖 CORE Guideline

* [[API data naming convention | API-Data-Naming-Convention]]
* [[User roles and Workflow | User-Roles-and-Workflow]]
* [[ API token verification | API-Token-Verification]] 
* [[ ERD | ERD ]]

## ⤵️ Development process

**Phase 1 (MVP)**

1. Quick start + Default timer
2. Create a simple cycle
3. Basic profile screen

**Phase 2**

1. Template system
2. Combination management 
3. Workout history

**Phase 3**

1. Premium feature
2. Statistics (Dashboard)
3. Social feature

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

### 🔁 Cycles - `/api/v1/cycles`

* `GET /` - [[내 사이클 리스트 | Cycles-List]]
* `POST /` - [[새 사이클 생성 | Cycles-Create]]
* `GET /{cycleId}` - [[사이클 상세 | Cycles-Detail]]
* `PATCH /{cycleId}` - [[사이클 수정 | Cycles-Edit]]
* `DELETE /{cycleId}` - [[사이클 삭제 | Cycles-Delete]]

---

### 🥊 Rounds - `/api/v1/cycles/{cycleId}/rounds`

* `GET /` - [[해당 사이클의 라운드 목록 | Rounds-List]]
* `POST /` - [[라운드 추가 | Rounds-Add]]
* `PATCH /{roundId}` - [[라운드 수정 | Rounds-Edit]]
* `DELETE /{roundId}` - [[라운드 삭제 | Rounds-Delete]]

---

### 🎯 Round Combinations - `/api/v1/cycles/{cycleId}/rounds/{roundId}/combinations`

* `GET /` - [[해당 라운드 내 컴비네이션 목록 | Round-Combinations-List]]
* `POST /` - [[컴비네이션 추가(start_time, duration 등 포함) | Round-Combinations-Add]]
* `PATCH /{roundCombinationId}` - [[해당 액션 수정 | Round-Combinations-Edit]]
* `DELETE /{roundCombinationId}` - [[해당 액션 삭제 | Round-Combinations-Delete]]

---

### 💡 Combinations - `/api/v1/combinations`

* `GET /` - [[내 컴비네이션 전체 보기 | Combinations-List]]
* `POST /` - [[새 컴비네이션 등록 | Combinations-Create]]
* `PATCH /{combinationId}` - [[컴비네이션 수정 | Combinations-Edit]]
* `DELETE /{combinationId}` - [[컴비네이션 삭제 | Combinations-Delete]]

---

### 🧪 Workouts - `/api/v1/workouts`
* `POST /start` – [[운동 세션 시작 | Workout-start]]
* `PATCH /{sessionId}/complete` – [[운동 완료 | Workout-finish]]
* `PATCH /{sessionId}/pause` – [[일시정지 | Workout-pause]] 
* `GET /history` – [[세션 히스토리 | Workout-history]]

---
