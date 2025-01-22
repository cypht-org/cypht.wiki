# **EWS in Cypht Webmail - Test Plan Summary**

## **Features Tested**  

### **Email & Folder Management**  
| Feature                               | Status   | Testing Environment             | Notes                                         |
|---------------------------------------|----------|---------------------------------|-----------------------------------------------|
|  Sending, Receiving                 | ✅ Works perfectly                              | Browser: Brave <br> OS: Debian, Ubuntu |                                               |
|  Folder management                  | ✅ Includes create, delete, rename, remove, update | Browser: Brave <br> OS: Debian, Ubuntu |                                               |
|  Receiving with attachments         | ✅ Attachments are downloadable                 | Browser: Brave <br> OS: Debian, Ubuntu |                                               |
|  Sending with attachments           | ❌ Not totally functional                              | Browser: Brave <br> OS: Debian, Ubuntu |                                               |
|  Forwarding                         | ✅ Standard forwarding works                   | Browser: Brave <br> OS: Debian, Ubuntu |                                               |
|  Forwarding with attachments        | ❌ Not totally functional                              | Browser: Brave <br> OS: Debian, Ubuntu |                                               |
|  Forwarding as attachment           | ❌ Not totally functional                              | Browser: Brave <br> OS: Debian, Ubuntu |                                               |
|  Deleting                           | ✅ Successful                                  | Browser: Brave <br> OS: Debian, Ubuntu |                                               |
|  Move                               | ✅ Works as expected                           | Browser: Brave <br> OS: Debian, Ubuntu |                                               |
|  Read/Unread                        | ✅ Functional                                  | Browser: Brave <br> OS: Debian, Ubuntu |                                               |
|  Flag/Unflag                        | ✅ Works without issues                        | Browser: Brave <br> OS: Debian, Ubuntu |                                               |
|  Search                             | ✅ Efficient                                   | Browser: Brave <br> OS: Debian, Ubuntu |                                               |
|  Auto-save as draft (compose page)  | ✅ Functional                                  | Browser: Brave <br> OS: Debian, Ubuntu |                                               |
|  Archive                            | ❌ Not functional                         | Browser: Brave <br> OS: Debian, Ubuntu |                                               |
|  Snooze                             | ✅ Works fine                         | Browser: Brave <br> OS: Debian, Ubuntu |                                               |
|  Copy                               | ❌ Not functional                         | Browser: Brave <br> OS: Debian, Ubuntu |                                               |

---

### **Profile Management**  
| Feature                    | Status | Testing Environment             | Notes                                         |
|----------------------------|--------|---------------------------------|-----------------------------------------------|
|  Create a profile        | ✅ Works perfectly        | Browser: Brave <br> OS: Debian, Ubuntu |                                               |
|  Update a profile        | ✅ Functional            | Browser: Brave <br> OS: Debian, Ubuntu |                                               |
|  Delete a profile        | ✅ Fully operational     | Browser: Brave <br> OS: Debian, Ubuntu |                                               |

---

## **Summary of Issues**  
- **Attachments:** Sending emails with attachments and forwarding with attachments/forwarding as an attachment are not totally functional.  
- **Additional Features:** Archive and copy functionalities are not functional.
