ISSUE
[#1031](https://github.com/cypht-org/cypht/issues/1031)

**Environment**

* _PC Windows_

**IMAP/SMTP**

**Verified**

1. Identity
    * Create Identity
    * Edit Identity
    * Add aliases
    * Delete aliases
    * Delete Identity

2. Folders
    * Create folder
    * Rename folder
    * Delete folder

3. Emails
    * Send email (if identity exists)
    * Save draft
    * Receive emails
    * Mark as read
    * Forward email
    * Attachment handling
    * Create folder
    * Add to block list

4. Quota
    * Add quota
    * Edit quota
    * Quota in action

5. Block List
    * Block list page return "500 Internal Server Error". in logs


### **Concern**
    * Access to Block List page
    * Forward email 
    * Attachment handling
    
### Work fine
    * Create Identity
    * Edit Identity
    * Add aliases
    * Delete aliases
    * Delete Identity
    * Create folder
    * Rename folder
    * Delete folder
    * Send email (if identity exists)
    * Save draft
    * Receive emails
    * Mark as read
    * Forward email
    * Attachment handling
    * Create folder
    * Add to block list
    * Quota


**JMAP/SMTP**

**Verified**

1. Identity
    * Create Identity
    * Edit Identity
    * Add aliases
    * Delete aliases
    * Delete Identity

2. Folders
    * Create folder
    * Rename folder
    * Delete folder

3. Emails
    * Send email (if identity exists)
    * Save draft
    * Receive emails
    * Mark as read
    * Forward email
    * Attachment handling
    * Create folder
    * Add to block list

4. Quota
    * Add quota
    * Edit quota
    * Quota in action

5. Block List
    * Block list page return "500 Internal Server Error". in logs


### Concern
    * Access to Block List page
    * Forward email 
    * Attachment handling
    
### Work fine
    * Create Identity
    * Edit Identity
    * Add aliases
    * Delete aliases
    * Delete Identity
    * Create folder
    * Rename folder
    * Delete folder
    * Send email (if identity exists)
    * Save draft
    * Receive emails
    * Mark as read
    * Forward email
    * Attachment handling
    * Create folder
    * Add to block list
    * Quota



# Notes
Thank you to [https://github.com/linagora/tmail-flutter/pull/2315](https://github.com/linagora/tmail-flutter/pull/2315) for inspiration for the test plan.
