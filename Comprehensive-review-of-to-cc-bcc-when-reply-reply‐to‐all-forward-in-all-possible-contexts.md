# Comprehensive review of to/cc/bcc when reply/reply-to-all/forward in all possible contexts

## Issue
[https://github.com/cypht-org/cypht/issues/1422](https://github.com/cypht-org/cypht/issues/1422)

## Tested on 
Date: 2025-04-08

## Summary
| #  | Scenario | Original Email Fields | Action | Resulting To/CC/BCC Fields | State |
|----|----------|------------------------|--------|-----------------------------|--------|
| 1  | Basic reply | To: alfred@example.com(me)<br>From: alice@example.com | Reply | To: alice@example.com | ✅ Working |
| 2  | Reply when other in To | To: lucas@example.com, alfred@example.com(me)<br>From: alice@example.com | Reply | To: alice@example.com | ✅ Working |
| 3  | Reply with CC | To: lucas@example.com, alfred@example.com(me)<br>CC: bob@example.com<br>From: alice@example.com | Reply | To: alice@example.com | ✅ Working |
| 4  | Reply with Bcc | To: lucas@example.com, alfred@example.com(me)<br>CC: bob@example.com<br>Bcc: patrick@example.com<br>From: alice@example.com | Reply | To: alice@example.com | ✅ Working |
| 5  | Reply with me in CC | To: lucas@example.com, bob@example.com<br>CC: alfred@example.com(me)<br>From: alice@example.com | Reply | To: alice@example.com | ✅ Working |
| 6  | Reply with me in CC with others | To: lucas@example.com, bob@example.com<br>CC: alfred@example.com(me)<br>patrick@example.com<br>From: alice@example.com | Reply | To: alice@example.com | ✅ Working |
| 7  | Reply with me in Bcc | To: lucas@example.com, bob@example.com<br>CC: patrick@example.com<br>Bcc: alfred@example.com(me)<br>From: alice@example.com | Reply | To: alice@example.com | ✅ Working |
| 8  | Reply with me in Bcc with others | To: lucas@example.com, bob@example.com<br>CC: patrick@example.com<br>Bcc: alfred@example.com(me)<br>christian@example.com<br>From: alice@example.com | Reply | To: alice@example.com | ✅ Working |
| 9 | Email from self | To: lucas@example.com<br>From: lucas@example.com | Reply | To: lucas@example.com | ✅ Working |
| 10  | Reply with me in To and in Cc (This is allowed by most e-mail client. Is it a bug ?) | To: lucas@example.com, bob@example.com<br>CC: alfred@example.com(me)<br>CC: alfred@example.com(me)<br>From: alice@example.com | Reply | To: alice@example.com | ✅ Working |
| 11  | Basic reply All with single recipient | To: alfred@example.com(me)<br>From: alice@example.com | Reply All | To: alice@example.com | ❌ Reply All should be disabled in this case |
| 12  | Reply All when other in To | To: lucas@example.com, alfred@example.com(me)<br>From: alice@example.com | Reply All | To: alice@example.com<br>Cc: lucas@example.com | ✅ Working |
| 13  | Reply All with CC | To: lucas@example.com, alfred@example.com(me)<br>CC: bob@example.com<br>From: alice@example.com | Reply All | To: alice@example.com <br>Cc:bob@example.com, lucas@example.com | ✅ Working |
| 14  | Reply All with Bcc | To: lucas@example.com, alfred@example.com(me)<br>CC: bob@example.com<br>Bcc: patrick@example.com<br>From: alice@example.com | Reply All | To: alice@example.com <br>Cc:bob@example.com, lucas@example.com | ✅ Working |
| 15  | Reply All with me in CC | To: lucas@example.com, bob@example.com<br>CC: alfred@example.com(me)<br>From: alice@example.com | Reply All | To: alice@example.com <br>Cc:bob@example.com, lucas@example.com | ✅ Working |
| 16  | Reply All with me in CC with others | To: lucas@example.com, bob@example.com<br>CC: alfred@example.com(me)<br>patrick@example.com<br>From: alice@example.com | Reply All | To: alice@example.com <br>Cc: patrick@example.com, lucas@example.com, bob@example.com | ✅ Working |
| 17  | Reply All with me in Bcc | To: lucas@example.com, bob@example.com<br>CC: patrick@example.com<br>Bcc: alfred@example.com(me)<br>From: alice@example.com | Reply All | To: alice@example.com <br>Cc: patrick@example.com, lucas@example.com, bob@example.com | ✅ Working |
| 18  | Reply All with me in Bcc with others | To: lucas@example.com, bob@example.com<br>CC: patrick@example.com<br>Bcc: alfred@example.com(me)<br>christian@example.com<br>From: alice@example.com | Reply All | To: alice@example.com <br>Cc: patrick@example.com, lucas@example.com, bob@example.com | ✅ Working |
| 19 | Reply All Email from self | To: lucas@example.com<br>From: lucas@example.com | Reply All | - | ✅ Reply All disabled |
| 20  | Reply All with me in To and in Cc (This is allowed by most e-mail client. Is it a bug ?) | To: lucas@example.com, bob@example.com, alfred@example.com(me)<br>CC: alfred@example.com(me)<br>From: alice@example.com | Reply All | To: alice@example.com <br>Cc: lucas@example.com, bob@example.com | ✅ Working |
| 21  | Reply All with one other duplicated in To and in Cc (This is allowed by most e-mail client. Is it a bug ?) | To: lucas@example.com, bob@example.com, alfred@example.com(me)<br>CC: bob@example.com<br>From: alice@example.com | Reply All | To: alice@example.com <br>Cc: bob@example.com lucas@example.com, bob@example.com | ❌ The duplicated address should not be filled twice (Gmail and RoundCube do so) |
| 22  | Basic Forward | To: alfred@example.com(me)<br>From: alice@example.com | Forward | To: - | ✅ Working |
| 23  | Forward when other in To | To: lucas@example.com, alfred@example.com(me)<br>From: alice@example.com | Forward | To: - | ✅ Working |
| 24  | Forward with CC | To: lucas@example.com, alfred@example.com(me)<br>CC: bob@example.com<br>From: alice@example.com | Forward | To: - | ✅ Working |
| 25  | Forward with Bcc | To: lucas@example.com, alfred@example.com(me)<br>CC: bob@example.com<br>Bcc: patrick@example.com<br>From: alice@example.com | Forward | To: - | ✅ Working |
| 26  | Forward with me in CC | To: lucas@example.com, bob@example.com<br>CC: alfred@example.com(me)<br>From: alice@example.com | Forward | To: - | ✅ Working |
| 27  | Forward with me in CC with others | To: lucas@example.com, bob@example.com<br>CC: alfred@example.com(me)<br>patrick@example.com<br>From: alice@example.com | Forward | To: - | ✅ Working |
| 28  | Forward with me in Bcc | To: lucas@example.com, bob@example.com<br>CC: patrick@example.com<br>Bcc: alfred@example.com(me)<br>From: alice@example.com | Forward | To: - | ✅ Working |
| 29  | Forward with me in Bcc with others | To: lucas@example.com, bob@example.com<br>CC: patrick@example.com<br>Bcc: alfred@example.com(me)<br>christian@example.com<br>From: alice@example.com | Forward | To: - | ✅ Working |
| 30 | Email from self | To: lucas@example.com<br>From: lucas@example.com | Forward | To: - | ✅ Working |
| 31  | Forward with me in To and in Cc (This is allowed by most e-mail client. Is it a bug ?) | To: lucas@example.com, bob@example.com<br>CC: alfred@example.com(me)<br>CC: alfred@example.com(me)<br>From: alice@example.com | Forward | To: - | ✅ Working |
