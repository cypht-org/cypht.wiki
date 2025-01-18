# **EWS in Cypht Webmail - Test Plan Summary**

## **Testing Environment**  
- 🌐 **Browser:** Brave  
- 🖥️ **Operating Systems:**  
  - Debian  
  - Ubuntu  

---

## **Features Tested**  

### **Email & Folder Management**  
| Feature                               | Status   | Notes                                         |
|---------------------------------------|----------|-----------------------------------------------|
| ✅ Sending, Receiving                 | ✔️ Works perfectly                              |
| ✅ Folder management                  | ✔️ Includes create, delete, rename, remove, update |
| ✅ Receiving with attachments         | ✔️ Attachments are downloadable                 |
| ❌ Sending with attachments           | ❌ Not totally functional                              |
| ✅ Forwarding                         | ✔️ Standard forwarding works                   |
| ❌ Forwarding with attachments        | ❌ Not totally functional                              |
| ❌ Forwarding as attachment           | ❌ Not totally functional                              |
| ✅ Deleting                           | ✔️ Successful                                  |
| ✅ Move                               | ✔️ Works as expected                           |
| ✅ Read/Unread                        | ✔️ Functional                                  |
| ✅ Flag/Unflag                        | ✔️ Works without issues                        |
| ✅ Search                             | ✔️ Efficient                                   |
| ✅ Auto-save as draft (compose page)  | ✔️ Functional                                  |
| ❌ Archive                            | ❌ Not functional                         |
| ✅ Snooze                             | ✔️ Works fine                         |
| ❌ Copy                               | ❌ Not functional                         |

---

### **Profile Management**  
| Feature                    | Status | Notes                 |
|----------------------------|--------|-----------------------|
| ✅ Create a profile        | ✔️ Works perfectly        |
| ✅ Update a profile        | ✔️ Functional            |
| ✅ Delete a profile        | ✔️ Fully operational     |

---

## **Summary of Issues**  
- **Attachments:** Sending emails with attachments and forwarding with attachments/forwarding as an attachment are not totally functional.  
- **Additional Features:** Archive and copy functionalities are not functional.  
