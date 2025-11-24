# 1. SRS Introduction

## 1.1 Purpose
Studify is a dedicated social media platform designed exclusively for university students and faculty members, enabling smooth and direct communication without the need to scatter across multiple platforms.

**Purposes of this application:**
- A platform made only for students and faculty members.
- Smooth communication without relying on multiple social media platforms.
- Academic-oriented platform including course materials, notices, and updates.
- Course-specific groups ensuring resources remain organized for each student and faculty member.

---

## 1.2 Intended Audience
Intended audience includes individuals directly or indirectly involved in Studify such as users, stakeholders, and development team members.

**Intended Audience of Studify:**
- **Users (Students & Faculty Members):** Use the system directly for academic communication.
- **Stakeholders (University Administration):** Validate alignment with university goals.
- **Developers:** Design and implement required system features.
- **Testers:** Ensure the system meets functional and non-functional requirements.
- **Project Manager:** Track progress and ensure timely delivery.

---

## 1.3 Intended Use

### Students:
- Join course-specific groups  
- Share study materials, documents, and academic resources  
- Communicate with peers and faculty  

### Faculty Members:
- Post announcements, schedules, and assignments  
- Share lecture notes, resources, and academic updates  
- Communicate with students  

### University Administrators:
- Post official notices and institution-wide updates  

---

## 1.4 Product Scope

### Primary Objectives:
- Enhance student–faculty communication  
- Support course-specific collaboration  
- Facilitate academic resource sharing  
- Ensure data privacy and exclusivity  
- Encourage digital transformation in education  

### Scope Includes:
- University-email-restricted authentication  
- Course-wise group creation  
- Secure messaging and file sharing  
- Noticeboard for announcements  

### Exclusions:
- Public social networking features  
- Cross-university interactions  
- Replacement of university LMS  

---

## 1.5 Risk Definitions

### Technical Risks:
- Security vulnerabilities (data leaks, unauthorized access)  
- Performance issues (slow response, crashes)  
- Compatibility issues (cross-platform support)  

### Operational Risks:
- Server downtime  
- Backup failures  
- User misuse  

### Project Management Risks:
- Scope creep  
- Limited resources  
- Schedule delays  

### Organizational Risks:
- Lack of adoption support  
- University policy restrictions  

### Business Risks:
- Low adoption rate  
- Financial limitations  
- Competition from similar platforms  

### External Risks:
- Regulatory non-compliance  
- Internet disruptions or cyberattacks  

### Requirement Risks:
- Unclear requirements  
- Frequent requirement changes  

---

# 2. Overall Description

## 2.1 User Classes and Characteristics

### Students:
- Share notes, ask questions, and interact with faculty  
- Expect user-friendly interface similar to social media platforms  

### Faculty:
- Upload academic content (PDF, PPT, DOCX, images)  
- Track engagement and communicate with students  

### Administrators:
- Manage users and monitor content  
- Maintain platform security and stability  

---

## 2.2 User Needs
- Register using a valid university email  
- Unique username and nickname  
- Post notes, PDFs, images, and assignments  
- Control post visibility (batch, department, university)  
- Connect with others for collaboration  
- Track post engagement  
- Edit or delete posts  
- Receive real-time notifications  

---

## 2.3 Operating Environment
- Android-based mobile application  
- Requires Android version 8.0+  
- Responsive on smartphones and tablets  
- Uses NoSQL cloud database (Firebase/MongoDB)  
- Cloud storage for uploaded content  
- Requires stable internet connection  
- Optimized for battery and data efficiency  

---

## 2.4 Constraints
- Registration limited to university emails  
- File uploads restricted to supported formats (PDF, DOCX, PPTX, JPG, PNG)  
- Max upload size: 50 MB  
- Password encryption and role-based access control (RBAC) required  
- Must comply with university privacy and content regulations  

---

## 2.5 Assumptions
- Users are familiar with basic social media usage  
- All users have valid university emails  
- Stable internet required for real-time functionality  
- System updated regularly  
- Users follow university rules and guidelines  

---

# 3. Requirements

## 3.1 Functional Requirements

### 1) User Registration
**User Story:**  
Register using name, university email, password, role, year, and department.

**Confirmation:**
- Email & password format validated  
- Only university email domains accepted  
- Department stored  
- Verification email sent (optional)  
- Duplicate emails rejected  
- Validation errors displayed  

---

### 2) Login (Authentication)
- Correct login redirects user to dashboard  
- Incorrect login shows generic error  
- Disabled accounts blocked  
- Session/token generated on login and removed on logout  

---

### 3) Forgot Password — Request
- User submits email for reset  
- Reset link or code sent  
- Code expires after 30 minutes  
- Rate-limited requests  
- No exposure of unregistered email  

---

### 4) Forgot Password — Reset
- Valid reset code allows new password creation  
- Old credentials invalidated  
- Expired code rejected  
- Reset actions logged  

---

### 5) Profile Management
- Users can update profile photo, phone, bio, and display name  
- Department/role changes require admin approval  
- Profile images validated  
- Confirmation after successful update  

---

### 6) Department-Scoped Content Visibility
- Users see posts, notices, and resources from their department only  
- Direct unauthorized access returns 403  
- University-wide items visible to all  

---

### 7) Faculty Department-Scoped Posting
- Faculty posts restricted to their department  
- Admin override for cross-department posts  
- Posts visible in department feed  

---

### 8) Upload & Manage Academic Resources
- Accepts PDF, PPT, DOCX, images  
- Metadata stored (title, course, uploader)  
- Upload progress shown  
- Faculty can edit metadata or update files  

---

### 9) View & Download Resources
- Students see department-tagged resources  
- Metadata displayed  
- Download counts recorded  
- Access restrictions enforced  

---

### 10) Department Discussion Boards
- Students create and reply to threaded posts  
- Edit/delete allowed within time window  
- Faculty/admin moderate discussions  
- Notifications for replies  

---

### 11) Department Chat (Optional)
- Real-time messaging for department members  
- Message history stored  
- Reporting and moderation supported  
- Rate limiting implemented  

---

### 12) Notices & Announcements
- Faculty post department-level notices  
- University-wide notices visible to all  
- Scheduled publishing optional  
- Edited notices labeled  

---

### 13) Notifications
- In-app notifications for new notices, replies, resources  
- Optional email notifications  
- User-controlled notification preferences  

---

### 14) Search & Filter
- Search within department-scoped content  
- Filter by type, date, and author  
- Helpful no-result states  

---

### 15) Assignment Submission (Optional)
- Students upload assignments  
- Deadline and file validation  
- Faculty download and grade  
- Students view submission status  

---

### 16) Role-Based Administration
- Admin manages users (approve, disable, change role)  
- All actions logged  
- Unauthorized actions blocked  

---

### 17) Content Moderation & Reporting
- Users report inappropriate content  
- Moderators hide/delete/restore content  
- Actions logged  

---

### 18) Audit & Activity Logs
- Logs include actor, action, timestamp, reason  
- Logs searchable by filters  

---

### 19) Cross-Department Access (Admin Only)
- Admin whitelists content or users  
- Fully reversible and auditable  

---

### 20) API Support
- REST APIs for auth, feed, posts, resources  
- Token-based authentication  
- Proper error codes and basic documentation  

---

## 3.2 Non Functional Requirements

### Performance
- Support 1,000+ concurrent users  
- Page load time < 3 seconds  
- Notifications within 5 seconds  

### Safety
- Daily backups  
- Recovery within 12 hours  
- Confirmation prompts for critical deletions  

### Security
- Encrypted passwords  
- University-ID-only registration  
- HTTPS enforced  
- RBAC (Admin, Faculty, Student)  

### Quality (Usability & Reliability)
- Simple, intuitive, mobile-friendly interface  
- 99% uptime  
- Tested on Chrome, Firefox, Edge  
- Clear error messages  

