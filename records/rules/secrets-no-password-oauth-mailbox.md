---
id: rules/secrets-no-password-oauth-mailbox
kind: rule
title: "No password mailboxes for Gmail, Outlook or Yahoo"
summary: "Read for: import mailbox, Gmail password, Outlook or Yahoo inbox, login codes by email"
rule:
  groups: [secrets, accounts]
  when: { tools: [write_resources], codes: [invalid_resource_binding] }
  level: refuse
  source: "import/accounts.md:29-35"
---
## Do
- Tell the user Titan support has to connect a Gmail, Outlook/Hotmail/Live or Yahoo inbox for them.
- For other providers (Mail.ru, Yandex, GMX, WEB.DE, custom IMAP), ask for each inbox's password or app password so Titan can read the login codes.
## Don't
- Create a Gmail, Outlook/Hotmail/Live or Yahoo mailbox from a password or app password.
## Why
- Titan reads those inboxes only through OAuth; a password mailbox saves fine but every run needing its code is refused with invalid_resource_binding.
