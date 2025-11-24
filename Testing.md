# Test Cases

| **Test Case-ID** | **Test Case Name** | **Scenario-ID** | **Scenario** | **Test Case Condition** | **Expected Outcome** | **Actual Outcome** | **Result** |
|------------------|--------------------|------------------|--------------|--------------------------|------------------------|----------------------|------------|
| **TC1** | Register | SC1 | Make sure register successful | Valid University Gmail must exist | Register Successful | | |
| | | SC2 | Register unsuccessful for non university mail | Use of personal mail | Register Failed | | |
| **TC2** | Login | SC1 | Make sure login successful | "Already have valid account, Pass matches with email." | Login Successful | | |
| | | SC2 | Make sure login failed | "Don’t have account, Pass doesn’t match with email." | Login Failed | | |
| **TC3** | Add Friend | SC1 | Send friend request | "User sends request to another valid user" | Friend request sent successfully | | |
| | | SC2 | Accept friend request | Receiver accepts the friend request | Both users become friends | | |
| | | SC3 | Decline friend request | Receiver declines the friend request | Request removed | | |
| | | SC4 | Cancel sent request | Sender cancels pending request | Request removed successfully | | |
| **TC4** | Resource Sharing | SC1 | Upload resource | User uploads a valid file | File uploaded | | |
| | | SC2 | View shared resource | User clicks a shared file post | File details displayed | | |
| | | SC3 | Download shared resource | Another user downloads a shared file | File downloaded | | |
| **TC5** | Announcements | SC1 | Create announcement | "Admin/faculty posts a valid announcement" | Announcement posted | | |
| | | SC2 | View announcement | User opens an announcement post | Full details displayed correctly | | |
| | | SC3 | Announcement notification | New announcement is posted | All relevant users receive notification | | |
| **TC6** | Forget password | SC1 | User can request password reset | User must have valid email | Reset link sent to email | | |
| | | SC2 | Invalid email should show error | Email not in system | Show email not found | | |
| **TC7** | Notification | SC1 | Friend request notification appears | Friend request sent | Notification appears | | |
| | | SC2 | Notification count decreases after reading | Notification exists | Count decreases | | |
| **TC8** | Feed | SC1 | Share a post | "User shares a post to profile/community" | Post shared successfully | | |
| | | SC2 | View feed | User opens the feed section | Post displayed | | |
| | | SC3 | Refresh feed | User pulls to refresh feed | "New posts appear, feed updated" | | |
| **TC9** | Profile | SC1 | View profile | User opens their own profile | Profile information displayed correctly | | |
| | | SC2 | Edit profile info | User updates info | Changes saved | | |
| | | SC3 | Change profile picture | User uploads a new profile picture | Picture updated | | |
| | | SC4 | View other user’s profile | User opens someone else’s profile | Public profile displayed | | |
| **TC10** | Message | SC1 | Send text message | User sends a text to another user | Message delivered | | |
| | | SC2 | Receive text message | User receives a text message | Message appears in chat | | |
| | | SC3 | Delete message | User deletes a sent message | Message removed | | |
| **TC11** | Groups | SC1 | Join group request works | Group exists | Join request sent | | |
| | | SC2 | Non-member cannot post | Not a member | Show “You must join group” | | |
| | | SC3 | Create group | User logged in | Group created successfully | | |
