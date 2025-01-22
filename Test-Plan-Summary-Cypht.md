# **IMAP/SMTP in cypht Webmail** 

## **Features Tested**

### **Identity**
| Feature                    | Status   | Testing Environment             | Notes                                         |
|----------------------------|----------|---------------------------------|-----------------------------------------------|
|  Create Identity           | ✅ Works perfectly        | PC: Windows                       |                                               |
|  Edit Identity             | ✅ Functional            | PC: Windows                       |                                               |
|  Add aliases               | ✅ Functional            | PC: Windows                       |                                               |
|  Delete aliases            | ✅ Functional            | PC: Windows                       |                                               |
|  Delete Identity           | ✅ Fully operational     | PC: Windows                       |                                               |

### **Folders**
| Feature                    | Status   | Testing Environment             | Notes                                         |
|----------------------------|----------|---------------------------------|-----------------------------------------------|
|  Create folder             | ✅ Works perfectly        | PC: Windows                       |                                               |
|  Rename folder             | ✅ Functional            | PC: Windows                       |                                               |
|  Delete folder             | ✅ Fully operational     | PC: Windows                       |                                               |

### **Emails**
| Feature                    | Status   | Testing Environment             | Notes                                         |
|----------------------------|----------|---------------------------------|-----------------------------------------------|
|  Send email (if identity exists)  | ✅ Works perfectly        | PC: Windows                       |                                               |
|  Save draft                | ✅ Functional            | PC: Windows                       |                                               |
|  Receive emails            | ✅ Functional            | PC: Windows                       |                                               |
|  Mark as read              | ✅ Works as expected     | PC: Windows                       |                                               |
|  Forward email             | ❌ Not totally functional | PC: Windows                       | Concern: Forward email handling               |
|  Attachment handling       | ❌ Not totally functional | PC: Windows                       | Concern: Attachment handling                  |
|  Create folder             | ✅ Works as expected     | PC: Windows                       |                                               |
|  Add to block list         | ✅ Functional            | PC: Windows                       |                                               |

### **Quota**
| Feature                    | Status   | Testing Environment             | Notes                                         |
|----------------------------|----------|---------------------------------|-----------------------------------------------|
|  Add quota                 | ✅ Functional            | PC: Windows                       |                                               |
|  Edit quota                | ✅ Functional            | PC: Windows                       |                                               |
|  Quota in action           | ✅ Works as expected     | PC: Windows                       |                                               |

### **Block List**
| Feature                    | Status   | Testing Environment             | Notes                                         |
|----------------------------|----------|---------------------------------|-----------------------------------------------|
|  Access to Block List page | ❌ Issue: 500 Internal Server Error | PC: Windows                       | Concern: Block list page error               |


# **JMAP/SMTP in cypht Webmail**  

## **Features Tested**

### **Identity**
| Feature                    | Status   | Testing Environment             | Notes                                         |
|----------------------------|----------|---------------------------------|-----------------------------------------------|
|  Create Identity           | ✅ Works perfectly        | PC: Windows                       |                                               |
|  Edit Identity             | ✅ Functional            | PC: Windows                       |                                               |
|  Add aliases               | ✅ Functional            | PC: Windows                       |                                               |
|  Delete aliases            | ✅ Functional            | PC: Windows                       |                                               |
|  Delete Identity           | ✅ Fully operational     | PC: Windows                       |                                               |

### **Folders**
| Feature                    | Status   | Testing Environment             | Notes                                         |
|----------------------------|----------|---------------------------------|-----------------------------------------------|
|  Create folder             | ✅ Works perfectly        | PC: Windows                       |                                               |
|  Rename folder             | ✅ Functional            | PC: Windows                       |                                               |
|  Delete folder             | ✅ Fully operational     | PC: Windows                       |                                               |

### **Emails**
| Feature                    | Status   | Testing Environment             | Notes                                         |
|----------------------------|----------|---------------------------------|-----------------------------------------------|
|  Send email (if identity exists)  | ✅ Works perfectly        | PC: Windows                       |                                               |
|  Save draft                | ✅ Functional            | PC: Windows                       |                                               |
|  Receive emails            | ✅ Functional            | PC: Windows                       |                                               |
|  Mark as read              | ✅ Works as expected     | PC: Windows                       |                                               |
|  Forward email             | ❌ Not totally functional | PC: Windows                       | Concern: Forward email handling               |
|  Attachment handling       | ❌ Not totally functional | PC: Windows                       | Concern: Attachment handling                  |
|  Create folder             | ✅ Works as expected     | PC: Windows                       |                                               |
|  Add to block list         | ✅ Functional            | PC: Windows                       |                                               |

### **Quota**
| Feature                    | Status   | Testing Environment             | Notes                                         |
|----------------------------|----------|---------------------------------|-----------------------------------------------|
|  Add quota                 | ✅ Functional            | PC: Windows                       |                                               |
|  Edit quota                | ✅ Functional            | PC: Windows                       |                                               |
|  Quota in action           | ✅ Works as expected     | PC: Windows                       |                                               |

### **Block List**
| Feature                    | Status   | Testing Environment             | Notes                                         |
|----------------------------|----------|---------------------------------|-----------------------------------------------|
|  Access to Block List page | ❌ Issue: 500 Internal Server Error | PC: Windows                       | Concern: Block list page error               |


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


---

## **Notes**
Thank you to [TMail Flutter Pull Request #2315](https://github.com/linagora/tmail-flutter/pull/2315) for inspiration for the test plan.