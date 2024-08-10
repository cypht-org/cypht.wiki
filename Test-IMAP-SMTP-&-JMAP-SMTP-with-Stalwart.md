# Environment
* PC - Linux

# IMAP/SMTP

## Verified features

1. Identity
- [x] Create Identity
- [x] Edit Identity
- [x] Add aliases
- [x] Delete aliases
- [x] Delete Identity

2. Folders
- [x] Create folder
- [x] Rename folder
- [x] Delete folder

3. Emails
- [x] Send email (if identity exists)
- [x] Save draft
- [x] Receive emails
- [x] Mark as read
- [x] Forward email
- [x] Attachment handling
- [x] Create folder

4. Quota
- [x] Add quota
- [x] Edit quota
- [x] Quota in action

## Work fine
1. Identity
- [x] Create Identity
- [x] Edit Identity
- [x] Add aliases
- [x] Delete aliases
- [x] Delete Identity

2. Folders
- [x] Create folder
- [x] Rename folder
- [x] Delete folder

3. Emails
- [x] Save draft
- [x] Receive emails
- [x] Mark as read
- [x] Create folder

4. Quota
- [x] Add quota
- [x] Edit quota
- [x] Quota in action


## Concern
1. Emails
- Send email: 
Messages are not being sent
Error message for GMAIL:
Your message could not be delivered to the following recipients:

<'username'@gmail.com> (host 'gmail-smtp-in.l.google.com' rejected command 'BDAT 4580 LAST' with code 550 (5.7.26) 'Your email has been blocked because the sender is unauthenticated.Gmail requires all senders to authenticate with either SPF or DKIM. Authentication results: DKIM = did not pass SPF [server_address_masked] with ip: [@ipaddress_masked] = did not pass For instructions on setting up authentication, go to https://support.google.com/mail/answer/81126#authentication d9443c01a7336-1f44c971859si73564145ad.237 - gsmtp')

- Forward email (To test after fix issue on send email)
- Attachment handling (To test after fix issue on send email)

# JMAP/SMTP

## Verified features

1. Identity
- [x] Create Identity
- [x] Edit Identity
- [x] Add aliases
- [x] Delete aliases
- [x] Delete Identity

2. Folders
- [x] Create folder
- [x] Rename folder
- [x] Delete folder

3. Emails
- [x] Send email (if identity exists)
- [x] Save draft
- [x] Receive emails
- [x] Mark as read
- [x] Forward email
- [x] Attachment handling
- [x] Create folder

4. Quota
- [x] Add quota
- [x] Edit quota
- [x] Quota in action

## Work fine
1. Identity
- [x] Create Identity
- [x] Edit Identity
- [x] Add aliases
- [x] Delete aliases
- [x] Delete Identity

2. Folders
- [x] Create folder
- [x] Rename folder
- [x] Delete folder

3. Emails
- [x] Save draft
- [x] Receive emails
- [x] Mark as read
- [x] Create folder

4. Quota
- [x] Add quota
- [x] Edit quota
- [x] Quota in action


## Concern
1. Emails
- Send email: 
Error message:
Your message could not be delivered to the following recipients:
(Same error with IMAP/SMTP)
 
- Forward email (To test after fix issue on send email)
- Attachment handling (To test after fix issue on send email)

## Notes
Thank you to https://github.com/linagora/tmail-flutter/pull/2315 for inspiration for the test plan.
