# Referral Management System (RMS) – Proposal for Alten India

## 1. Executive Summary

This document proposes a **simple, structured, and scalable Employee Referral Management System** for Alten India. The goal is to replace the current email-based and chat-based referral process with an **interactive platform** that improves tracking, transparency, and employee engagement.

The system will be developed **phase by phase**, starting small and gradually adding automation and engagement features.

---

## 2. Current Problem Statement

### Existing Challenges

* Referrals are shared via **emails and team chats** without a standard format
* Resumes get **lost or duplicated**
* No **central tracking** of referral status
* HR and employees spend time on **manual follow-ups**
* No visibility for employees on **referral progress or rewards**

### Impact

* Slower hiring cycle
* Poor referral experience for employees
* Reduced engagement in the referral program

---

## 3. Proposed Solution Overview

Build a **centralized Referral Management System** with:

* A **single referral submission form**
* A **backend database** to store resumes and details
* **Status tracking** from submission to hiring
* **Automated reward and certificate generation**

This platform will act as a **single source of truth** for all referrals.

---

## 4. High-Level System Flow

```mermaid
flowchart TD
    A[Employee Login] --> B[Submit Referral Form]
    B --> C[Upload Resume & Candidate Details]
    C --> D[Referral Stored in Database]
    D --> E[HR Review]
    E --> F[Shortlisted]
    E --> G[Rejected]
    F --> H[Interview Process]
    H --> I[Hired]
    I --> J[Reward & Certificate Generation]
```

---

## 5. Phase-wise Development Plan

### Phase 1: Basic Referral Submission (Foundation Phase)

**Objective:** Replace email-based referrals

**Features:**

* Simple web form for employees
* Mandatory fields:

  * Employee ID / Name
  * Candidate Name
  * Email & Phone Number
  * Job Role
  * Resume Upload (PDF/DOC)
* Data stored in a **central database**
* Auto-acknowledgement email to employee

**Benefits:**

* Standardized referral format
* No lost resumes
* Easy access for HR

---

### Phase 2: Referral Tracking System

**Objective:** Provide visibility and transparency

**Features:**

* Referral status tracking:

  * Submitted
  * Under Review
  * Shortlisted
  * Interview Scheduled
  * Selected
  * Rejected
* Employee dashboard to view referral status
* HR dashboard to update status

**Benefits:**

* Reduced follow-up emails
* Clear ownership and accountability
* Better employee experience

---

### Phase 3: Notifications & Automation

**Objective:** Reduce manual communication

**Features:**

* Automatic email notifications on status change
* Interview updates sent to HR & employee
* Reminder alerts for pending actions

**Benefits:**

* Faster decision-making
* Less HR manual work
* Real-time updates

---

### Phase 4: Rewards & Engagement

**Objective:** Increase participation in referrals

**Features:**

* Reward tracking for successful referrals
* Automatic referral bonus calculation
* **Digital certificate generation** for referrers
* Referral leaderboard (optional)

**Benefits:**

* Higher employee engagement
* Motivates quality referrals
* Recognition-driven culture

---

## 6. Additional Enhancement Ideas (Future Scope)

* Role-based access (Employee / HR / Admin)
* Integration with ATS or HRMS
* Duplicate resume detection
* Referral analytics dashboard:

  * Hiring success rate
  * Top referrers
  * Time-to-hire
* Mobile-friendly interface

---

## 7. Suggested Technology Stack (Simple & Cost-Effective)

* **Frontend:** HTML, CSS, Bootstrap / React (later)
* **Backend:** Python (Flask/FastAPI)
* **Database:** MySQL / PostgreSQL
* **File Storage:** Local server / Cloud (AWS S3)
* **Authentication:** Company email / Employee ID

---

## 8. Business Value for Alten India

* Faster hiring through referrals
* Improved referral quality
* Transparent and auditable process
* Reduced dependency on emails
* Scalable system for future growth

---

## 9. How to Take This Idea Forward

1. Present this concept to management for approval
2. Start with **Phase 1 as a pilot**
3. Collect HR and employee feedback
4. Gradually roll out advanced features
5. Measure success using referral metrics

---

## 10. Conclusion

This Referral Management System is a **low-cost, high-impact initiative** that improves hiring efficiency and employee engagement. By starting small and scaling gradually, Alten India can modernize its referral process without disruption.

**This initiative can be built internally and enhanced over time based on real usage.**