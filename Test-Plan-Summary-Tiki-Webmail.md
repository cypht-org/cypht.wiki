# **Extends [Test Plan Summary Cypht Webmail](https://github.com/cypht-org/cypht/wiki/Test-Plan-Summary-Cypht-Webmail)**
## **Tested on**  
**Date:** 2026-04-18

# **IMAP/SMTP** 
## **Features Tested**

### **[Email folders Tracker Field](https://doc.tiki.org/Email-folders-Tracker-Field)**
| Feature                    | Status   | Testing Environment             | Notes                                         |
|----------------------------|----------|---------------------------------|-----------------------------------------------|
|  Move emails to trackers          | ✅ Works perfectly        | VM: Debian 12.13                       |                                               |
|  Create item          | ✅ Works but not totally        | VM: Debian 12.13                       |  On preview before item creation we get Warning: Filter not found: getValue in /yourPATH/lib/core/TikiFilter.php on line 209                                             |

### **[PDF print](https://doc.tiki.org/PDF)**
| Feature                    | Status   | Testing Environment             | Notes                                         |
|----------------------------|----------|---------------------------------|-----------------------------------------------|
|  Print Email to PDF          | ❌ Not totally functional         | VM: Debian 12.13                       | After the document is downloaded, trying to open it.... Oups, seems empty and we get `Error Failed to load PDF document`.                                               | 

### **[Contacts](https://doc.tiki.org/Contacts)**
| Feature                    | Status   | Testing Environment             | Notes                                         |
|----------------------------|----------|---------------------------------|-----------------------------------------------|
| Contacts (Address Book)          | ❌ Not totally functional         | VM: Debian 12.13                       | Can save contacts but they are not accessible on Compose page.

### **[Calendar Invitations by email](https://doc.tiki.org/Calendar-Invitations-by-email)**
| Feature                    | Status   | Testing Environment             | Notes                                         |
|----------------------------|----------|---------------------------------|-----------------------------------------------|
| Invite participants          | ✅ Works perfectly         | VM: Debian 12.13                       |Successfully sends messages to invited e-mail adresses.                                               |
| Respond to an invitation          | ❌ Not totally functional         | VM: Debian 12.13                       |In Tiki Webmail Unable to read invitation sent then, no way to respond.                                               |

---

## **References**
* [Tiki Webmail](https://doc.tiki.org/Webmail)
* [SabreDAV](https://doc.tiki.org/SabreDAV)
* [CalDAV](https://doc.tiki.org/CalDAV)
* [CardDAV](https://doc.tiki.org/CardDAV)