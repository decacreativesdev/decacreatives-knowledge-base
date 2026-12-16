<!-- SOURCE
     Captured:   2026-12-16
     From:       Claude Code web searches run 2026-12-16 for Madz, to check the Haskour CPA upload and SIN answers before replying to Camille
     Channel:    document
     Fidelity:   summary of search results; pages read through search summaries, not page by page; no hashes. Microsoft Support and Learn pages are official; Microsoft Q&A and blogs are community answers
     Redactions: none needed
     Ingested:   2026-12-16 - see brain/wiki/LOG.md -->

- Microsoft Forms "Upload file" works only on forms limited to people in the organization; no admin setting enables it for "Anyone can respond". https://learn.microsoft.com/en-us/answers/questions/5608206/file-upload-option-is-greyed-out-when-anyone-can-r
- SharePoint/OneDrive file requests: upload-only; uploaders cannot see the folder or other uploads; non-signed-in uploaders enter first and last name; the requester is emailed on each upload; needs "Anyone" links allowed at tenant and site level. https://learn.microsoft.com/sharepoint/enable-file-requests https://support.microsoft.com/office/create-a-file-request-f54aa7f8-2589-4421-b351-d415fc3b83af
- No documented Graph or Power Automate way to create a file request link; Microsoft's suggested route is to create it in the UI. Undocumented SharePoint REST workaround exists (linkKind 6). https://learn.microsoft.com/en-us/answers/questions/5948827/create-request-files-for-sharepoint-folder-program
- Power Automate "Grant access to an item or a folder" does not support external users (Microsoft Learn). External sharing to named people via Graph /invite is reported to work but needs the guest in Entra ID first and has reported 403s. https://learn.microsoft.com/en-us/sharepoint/dev/business-apps/power-automate/guidance/manage-list-item-file-permissions https://learn.microsoft.com/en-us/answers/questions/898579/invite-external-user-to-a-sharepoint-using-graph-a
- Microsoft Forms proactive phishing prevention can block a form that appears to collect personal or sensitive information; only a global or security admin can unblock; Microsoft advises not asking for passwords or other highly sensitive data. Exact triggers are not published. https://support.microsoft.com/en-us/Forms/microsoft-forms-and-proactive-phishing-prevention https://learn.microsoft.com/en-us/answers/questions/5644728/this-form-cant-be-distributed-as-it-is-asking-for
- Forms data storage is by tenant geography; a Canada location was not confirmed. https://support.microsoft.com/en-us/forms/data-storage-for-microsoft-forms
