# 1. SRS Introduction

## 1.1 Purpose
Studify is a dedicated social media platform created exclusively for university students and faculty members, enabling smooth and direct communication without relying on multiple unrelated platforms.

### **Purposes of Studify**
- A platform made only for students and faculty members  
- Smooth communication without using external platforms  
- Academic-oriented features such as course materials, university notices, and course updates  
- Course-specific groups ensuring organized and updated academic resources  

---

## 1.2 Intended Audience
The intended audience includes all individuals directly or indirectly involved in Studify, such as end-users, stakeholders, developers, administrators, and the project management team.

### **Intended Audience Breakdown**
- **Users (Students & Faculty Members):** Use the system for communication and academic purposes  
- **Stakeholders (University Administration):** Validate if Studify aligns with university goals  
- **Developers:** Design and implement the required system features  
- **Testers:** Run tests, identify bugs, and ensure requirement compliance  
- **Project Manager:** Track development progress and ensure timely delivery  

---

## 1.3 Intended Use

### **Students**
- Join course-specific groups  
- Share materials, documents, and academic content  
- Communicate with peers and faculty  

### **Faculty Members**
- Post announcements, assignments, and schedules  
- Share resources and lecture notes  
- Engage with students academically  

### **University Administrators**
- Post official notices  
- Publish institution-wide announcements  

---

## 1.4 Product Scope

### **Primary Objectives**
- Enhance student–faculty communication  
- Support course-specific collaboration  
- Facilitate academic resource sharing  
- Ensure data privacy and exclusivity  
- Promote digital transformation in education  

### **In-Scope Features**
- Authentication using university email domains  
- Course-wise group creation and participation  
- Secure messaging and file sharing  
- Noticeboard for faculty and admins  

### **Out-of-Scope**
- Public social networking features  
- Interaction between different universities  
- Replacing existing university LMS  

---

## 1.5 Risk Definitions

### **Technical Risks**
- Security vulnerabilities (data leak, unauthorized access)  
- Performance issues (slow response, crashes)  
- Compatibility issues (Android/iOS differences)  

### **Operational Risks**
- Server downtime due to heavy traffic  
- Backup failures  
- User misuse (non-academic activities)  

### **Project Management Risks**
- Scope creep  
- Limited resources  
- Schedule delays  

### **Organizational Risks**
- Poor user adaptation  
- University policy restrictions  

### **Business Risks**
- Low adoption by students/faculty  
- Limited funding  
- Competition with alternative platforms  

### **External Risks**
- Privacy regulation violations  
- Internet outages, cyberattacks  

### **Requirement Risks**
- Unclear or frequently changing requirements  

---

# 2. Overall Description

## 2.1 User Classes and Characteristics

### **Students**
- Share notes, ask questions, and post academic content  
- Require a simple and social-media-like interface  

### **Faculty**
- Upload academic files (notes, PDFs, images)  
- Track engagement and communicate with students  
- Need reliable resource-management tools  

### **Administrators (Optional)**
- Verify users and monitor system content  
- Ensure stability and apply rules  

---

## 2.2 User Needs
- Registration requires a valid university email  
- Unique username and nickname for identity  
- Share academic content with visibility controls  
- Connect with others and form study groups  
- Track engagement (views, reactions, comments)  
- Edit or delete posts  
- Receive real-time notifications  

---

## 2.3 Operating Environment
- Android mobile application (Android 8.0 or higher)  
- Responsive interface for smartphones and tablets  
- Uses cloud NoSQL database (Firebase/MongoDB)  
- Cloud storage for PDFs, images, presentations  
- Requires stable internet for messaging and updates  
- Optimized for battery and data usage  

---

## 2.4 Constraints
- Registration restricted to university email  
- Supported upload types: PDF, DOCX, PPTX, JPG, PNG  
- File size limit (e.g., 50 MB)  
- Password encryption and role-based access required  
- Server capacity limits concurrent sessions  
- Must comply with university policies  

---

## 2.5 Assumptions
- Users are familiar with internet and social apps  
- All users have valid university emails  
- Internet connection available for real-time features  
- System maintained and updated regularly  
- Users follow university rules  

---

# 3. Requirements

## 3.1 Functional Requirements

### **1) User Registration**
**User Story:**  
Register with name, university email, password, role, year, and department.

**Confirmation:**  
- Validates email, password, and required fields  
- Only university domains accepted  
- Creates user record with department  
- Verification email sent if required  
- Rejects duplicate emails  

---

### **2) Login (Authentication)**
**User Story:**  
Log in using university email and password.

**Confirmation:**  
- Successful login redirects to dashboard  
- Invalid credentials show safe error message  
- Locked accounts blocked  
- Session/token created and invalidated on logout  

---

### **3) Forgot Password — Request**
**Confirmation:**  
- Enter email to request reset  
- Secure reset link/code sent  
- Code expires after set time  
- Rate-limited requests  
- Generic response for unregistered emails  

---

### **4) Forgot Password — Reset**
**Confirmation:**  
- Reset allowed only with valid, unexpired token  
- New password must meet policy  
- Old password becomes invalid  
- Token becomes single-use and is removed  

---

### **5) Profile Management**
**Confirmation:**  
- User can edit profile details  
- Department/role changes need admin approval  
- Image upload validated and stored  

---

### **6) Department-Scoped Content Visibility**
**Confirmation:**  
- Feed/resources filtered by department  
- Direct access to another department blocked  
- University-wide items bypass filter  

---

### **7) Faculty Posting (Department-Scoped)**
**Confirmation:**  
- Faculty posts tagged to own department  
- Cross-department posting blocked unless admin-approved  

---

### **8) Upload & Manage Academic Resources**
**Confirmation:**  
- Allowed file types only  
- Metadata stored  
- Edit metadata and manage versions  

---

### **9) View & Download Resources**
**Confirmation:**  
- Students see only department resources  
- Downloads counted  
- Block downloading other departments’ content  

---

### **10) Department Discussion Boards**
**Confirmation:**  
- Create/read/reply within department  
- Edit/delete own posts within time window  
- Faculty/admin moderation  

---

### **11) Department Chat (Optional)**
**Confirmation:**  
- Real-time department chat  
- Reporting and moderation enabled  
- Rate limits applied  

---

### **12) Notices & Announcements**
**Confirmation:**  
- Department notices visible and highlighted  
- Scheduling allowed  
- University-wide notices visible to all  

---

### **13) Notifications (In-App & Email)**
**Confirmation:**  
- Notification badge for unread items  
- Email opt-in available  
- Preferences saved per user  

---

### **14) Search & Filter**
**Confirmation:**  
- Department-scoped search results  
- Filter by type, date, author  

---

### **15) Assignment Submission & Tracking**
**Confirmation:**  
- File upload with deadline check  
- Timestamp and identity stored  
- Faculty grading supported  

---

### **16) Role-Based Administration**
**Confirmation:**  
- Admin dashboard for user management  
- Approve/disable/change roles  
- Server-side validation of admin actions  

---

### **17) Content Moderation**
**Confirmation:**  
- Reporting system  
- Moderators can remove/restore content  
- Logs maintained  

---

### **18) Audit & Activity Logs**
**Confirmation:**  
- Logs include actor, target, timestamp, action  
- Searchable for demo period  

---

### **19) Admin Cross-Department Permissions**
**Confirmation:**  
- Admin can whitelist content or users  
- Reversible with auditing  

---

### **20) API Support**
**Confirmation:**  
- RESTful endpoints with RBAC  
- Token-based authentication  
- Clear error codes  
- Basic documentation included  

---

## 3.2 Non-Functional Requirements

### **Performance**
- Supports 1,000+ concurrent users  
- Page load < 3 seconds  
- Real-time messaging within 5 seconds  

### **Safety**
- Daily backups  
- Disaster recovery within 12 hours  
- Confirmation prompt for critical actions  

### **Security**
- Encrypted passwords  
- HTTPS required  
- Role-Based Access Control (RBAC)  

### **Quality (Usability & Reliability)**
- Simple and mobile-friendly UI  
- 99% yearly uptime  
- Tested on Chrome, Edge, Firefox  
- Clear and helpful error messages  

