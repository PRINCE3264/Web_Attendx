# 📱 AttendX – Attendance Management System

AttendX is a role-based attendance management application developed using **Flutter and Firebase**. It provides a secure and efficient platform for managing employee attendance through photo-based clock-in verification and Team Lead (TL) approval.

The application follows a structured approval workflow with role-based access control, ensuring that employees, Team Leads, and Administrators can access only the features and attendance records relevant to their responsibilities.

## 🚀 Technology Stack

- 📱 **Frontend:** Flutter, Dart
- 🔐 **Authentication:** Firebase Authentication
- 🗄️ **Database:** Cloud Firestore
- ☁️ **File Storage:** Firebase Storage
- 🔔 **Push Notifications:** Firebase Cloud Messaging (FCM)

## 👥 User Roles & Responsibilities

### 👨‍💻 1. Employee

Employees can manage their personal attendance activities.

- 🔑 Secure login and authentication.
- 🕘 Clock In with attendance photo capture.
- 📸 Upload attendance photos to Firebase Storage.
- 📤 Submit clock-in requests for TL approval.
- 📊 View attendance approval and rejection status.
- 🕔 Clock Out after successful approval.
- 📅 View personal daily and historical attendance records.

**🔒 Access Control:** Employees can only view and manage their own attendance records.

### 🧑‍💼 2. Team Lead (TL)

Team Leads are responsible for monitoring and approving team attendance.

- 🔑 Secure login.
- 👥 View assigned team members.
- 📊 Monitor team attendance records.
- ⏳ Review pending clock-in requests.
- 📸 Verify employee attendance photos.
- ✅ Approve attendance requests.
- ❌ Reject attendance requests.
- 📅 View team attendance history.

**🔒 Access Control:** Team Leads can access attendance records only for employees assigned to their respective teams.

### 🛡️ 3. Administrator

Administrators have centralized control over the attendance management system.

- 👤 Manage employee and Team Lead accounts.
- 📋 View and manage all attendance records.
- ⏳ Monitor pending approval requests.
- ✅ Track approved and rejected attendance.
- 📅 View daily and monthly attendance summaries.
- 📈 Generate attendance reports.
- ⚙️ Manage users and role-based access.

**🔒 Access Control:** Administrators have system-wide access to employee, team, and attendance management.

## 🔄 Attendance Workflow

The application follows a structured attendance verification and approval process.

```text
          🔑 Employee Login
                 |
                 ↓
             🕘 Clock In
                 |
                 ↓
      📸 Capture Attendance Photo
                 |
                 ↓
       ☁️ Upload Photo to Firebase
                 |
                 ↓
       📤 Create Attendance Request
                 |
                 ↓
       🧑‍💼 Team Lead Verification
                 |
           ┌─────┴─────┐
           ↓           ↓
       ✅ Approved   ❌ Rejected
           |           |
           ↓           ↓
        🕔 Clock Out  🚫 Request Rejected
           |
           ↓
    🎉 Attendance Completed
```

## 🔐 Security & Access Management

- 🔑 Firebase Authentication for secure user login.
- 🛡️ Role-based access control for Employee, TL, and Admin.
- 👥 Team-level attendance access restrictions.
- 🔒 Employee-specific attendance visibility.
- ☁️ Firebase Storage for attendance photo management.
- 🔐 Firestore Security Rules for data access protection.

## 🎯 Key Features

- 👥 Role-Based Attendance Management.
- 📸 Photo-Based Clock-In Verification.
- ✅ Team Lead Approval Workflow.
- ⚡ Real-Time Attendance Status Tracking.
- 📅 Employee and Team Attendance History.
- 📊 Daily and Monthly Attendance Monitoring.
- 🔔 Firebase Cloud Messaging Integration.
- 🖥️ Centralized Administrative Dashboard.

## 📌 Project Objective

The primary objective of AttendX is to simplify employee attendance tracking, improve transparency, introduce photo-based verification, and establish a structured approval mechanism between employees, Team Leads, and administrators.

---

**🛠️ Developed With:** Flutter | Dart | Firebase

**📱 Project:** AttendX – Attendance Management System
