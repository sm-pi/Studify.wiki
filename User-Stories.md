# Studify – User Stories (Formal Documentation)

Below are the structured user stories for the Studify application, written in a consistent table-based format.

---

# 1. Registration User Stories

| User Story | Acceptance Criteria | Failure | Success | Priority |
|-----------|---------------------|---------|---------|----------|
| As a user, I want to register using my university email so I can join Studify. | Valid BUBT/university email must be used. Email verified successfully. | Registration fails if personal Gmail/Yahoo is used. | Account created; user redirected to login. | High |
| As a user, I want to verify my email so I can confirm my identity. | Verification link/code sent to university email. | Verification link not received or expired. | Email successfully verified. | High |
| As a user, I want to create a unique username and nickname so I can be identified easily. | Username must be unique. Nickname stored. | Username already exists. | Username saved correctly. | Medium |
| As a user, I want to set a strong password so my account stays secure. | Password strength must meet policy. | Weak password rejected. | Strong password accepted. | High |
| As a user, I want to select my department and role so I receive only relevant content. | Department dropdown available. Role stored. | Missing or incorrect selection. | Department saved correctly. | High |

---

# 2. Login & Password Reset User Stories

| User Story | Acceptance Criteria | Failure | Success | Priority |
|-----------|---------------------|---------|---------|----------|
| As a user, I want to login using my email and password so I can access my account. | Correct credentials allow login. | Wrong email or password. | User enters dashboard. | High |
| As a user, I want an error message for wrong credentials. | Message shown for invalid login. | Incorrect message or no message. | Valid error displayed. | High |
| As a user, I want to reset my password so I can regain access. | Reset link/code sent to valid email. | Email not registered. | New password set successfully. | High |

---

# 3. Friend System User Stories

| User Story | Acceptance Criteria | Failure | Success | Priority |
|-----------|---------------------|---------|---------|----------|
| As a user, I want to send a friend request so I can connect with another user. | Request sent to valid profile. | Invalid user ID. | Friend request delivered. | Medium |
| As a user, I want to accept friend requests so I can add friends. | Accept button works. | Network error. | Both users become friends. | Medium |
| As a user, I want to decline friend requests. | Request removed. | System glitch. | Request declined. | Medium |
| As a user, I want to cancel a sent request. | Request removed instantly. | Backend delay. | Request cancelled. | Medium |

---

# 4. Resource Sharing User Stories

| User Story | Acceptance Criteria | Failure | Success | Priority |
|-----------|---------------------|---------|---------|----------|
| As a faculty member, I want to upload course resources so students can access materials. | Valid file formats accepted (PDF, PPT, DOCX, images). | Unsupported file or large file. | Resource uploaded successfully. | High |
| As a student, I want to view shared resources so I can study. | File details displayed. | File not found. | Resource shown correctly. | High |
| As a student, I want to download resources. | File downloads normally. | Network issues. | File downloaded. | High |

---

# 5. Announcements User Stories

| User Story | Acceptance Criteria | Failure | Success | Priority |
|-----------|---------------------|---------|---------|----------|
| As a faculty/admin, I want to post announcements so students stay informed. | Announcement posted and saved. | Validation failure. | Announcement displayed. | High |
| As a user, I want to view announcements so I can stay updated. | Content loads fully. | Page fails to load. | Full details shown. | High |
| As a user, I want to receive announcement notifications. | Notification delivered to all relevant users. | Notification service fails. | Notification appears. | High |

---

# 6. Notifications User Stories

| User Story | Acceptance Criteria | Failure | Success | Priority |
|-----------|---------------------|---------|---------|----------|
| As a user, I want a notification when someone sends a friend request. | Notification appears instantly. | Delay or missing notification. | Visible notification. | Medium |
| As a user, I want notification count to decrease after reading. | Count decreases correctly. | Count not updated. | Count synced correctly. | Medium |

---

# 7. Feed & Posting User Stories

| User Story | Acceptance Criteria | Failure | Success | Priority |
|-----------|---------------------|---------|---------|----------|
| As a user, I want to share posts so I can express updates. | Post successfully uploaded. | File/connection error. | Post visible in feed. | High |
| As a user, I want to view feed content. | Posts load from database. | Feed empty or failed load. | Feed displayed correctly. | High |
| As a user, I want to refresh the feed. | New posts appear on pull-to-refresh. | Refresh not working. | Feed updated. | High |

---

# 8. Profile User Stories

| User Story | Acceptance Criteria | Failure | Success | Priority |
|-----------|---------------------|---------|---------|----------|
| As a user, I want to view my profile so I can check my information. | Profile loads correctly. | Profile fails to load. | Accurate details shown. | High |
| As a user, I want to edit my profile info. | Changes saved to database. | Save fails. | Info updated successfully. | Medium |
| As a user, I want to change my profile picture. | Image uploaded via Cloudinary. | Wrong format/size. | Picture updated. | Medium |
| As a user, I want to view other users’ profiles. | Public profile displayed. | Restricted access. | Profile shown. | Medium |

---

# 9. Messaging User Stories

| User Story | Acceptance Criteria | Failure | Success | Priority |
|-----------|---------------------|---------|---------|----------|
| As a user, I want to send messages so I can communicate. | Message delivered in real-time. | Delivery failure. | Message appears in chat. | High |
| As a user, I want to receive messages instantly. | Incoming messages load correctly. | Delay in receiving. | Message notification shown. | High |
| As a user, I want to delete messages. | Message removed from chat. | Delete fails. | Message removed. | Medium |

---

# 10. Groups User Stories

| User Story | Acceptance Criteria | Failure | Success | Priority |
|-----------|---------------------|---------|---------|----------|
| As a user, I want to join a group so I can participate. | Valid join request sent. | Group does not exist. | Joined successfully. | High |
| As a non-member, I should not be able to post in the group. | Error message shown. | Access bypass possible. | Correct restriction applied. | High |
| As a user, I want to create a new group. | Group created successfully. | Invalid details. | Group added to list. | Medium |

---

# 11. Department-Based Access User Stories

| User Story | Acceptance Criteria | Failure | Success | Priority |
|-----------|---------------------|---------|---------|----------|
| As a user, I want to see only content from my department. | Department filter works server-side. | Cross-department content visible. | Filter applied correctly. | High |
| As faculty, I want to post only to my department. | Faculty posts restricted to department. | Wrong department posting. | Correct visibility applied. | High |

---

# 12. Admin User Stories

| User Story | Acceptance Criteria | Failure | Success | Priority |
|-----------|---------------------|---------|---------|----------|
| As an admin, I want to manage users. | Admin can suspend/approve accounts. | Invalid permissions. | User updated. | High |
| As an admin, I want to moderate content. | Admin can delete inappropriate posts. | Moderation fails. | Content removed. | High |
| As an admin, I want system logs for secure tracking. | Logs recorded properly. | Missing log entries. | Logs available. | Medium |

---
