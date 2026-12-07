<!-- SOURCE
     Captured:   2026-12-08
     From:       Madz, in chat with Claude Code ("I sent them now to Camille. Please take note what we discussed now so we can consider and go back to them when we are quotating or estimating the expertize migration.")
     Channel:    chat note
     Fidelity:   the WhatsApp message is verbatim as Madz pasted it, with the one revision Madz accepted ("because of the following findings"); the notes below it are paraphrased by the AI from the 2026-12-08 chat
     Redactions: none needed
     Ingested:   2026-12-08 - see brain/wiki/LOG.md -->

## Message sent to Camille on WhatsApp, 2026-12-08

Hi, Camille. Thanks for the sample report 🙏 I'll use it as my reference.

Yeah, the 7-9 hrs was for Zag's migration. From a quick look at their public site, https://www.expertiz.ca/ with the site title "Expertiz Gestion de patrimoine - Conseillers pour les entrepreneurs" (if this is the correct reference 😅), it may not apply here because of the following findings:
- It's on an old WordPress version (5.1) with outdated plugins (WPBakery, Slider Revolution), so they'll likely need updating for SiteGround
- Its DNS is managed at WHC (Web Hosting Canada), not Domaine Internet, so we'll need access to that account for the domain switch, or they can make the change themselves if they'd rather not share access
- We may need license keys for WPBakery and Slider Revolution to update them

It'll most likely take longer than Zag's. I'll send a proper estimate or quotation once I've had a look inside their hosting 😊

## Notes from the chat, for the expertiz.ca estimate and migration checklist

- Madz chose not to ask for access or extra details in this message; they wait until the logins come, then estimate. The WordPress admin login is expected with the migration access anyway.
- Questions held for the estimate, to ask Camille then:
  1. Scope: move as-is with only the updates needed to run on SiteGround, or a full update and cleanup (a 2027 redesign is planned, so minimal may be best).
  2. Email: do they use @expertiz.ca mailboxes, and how many; are they hosted at Domaine Internet (the biggest possible extra).
  3. Deadline: when the Domaine Internet plan renews or expires.
  4. SiteGround account: Deca's or the client's own, and who pays for hosting.
- Access to get: Domaine Internet DirectAdmin logins (Camille is getting them), WordPress admin, WHC account (or the client makes the DNS change), WPBakery and Slider Revolution license keys if they have them.
- To check once logged in: PHP version; site and database size; whether SSH is available; other domains or subdomains on the account; email accounts; DNS records to recreate; cron jobs and redirects; contact form recipients and the Mailchimp connection; SPF and DMARC (SPF is via EasyDMARC) so site emails from SiteGround are not marked as spam.
- Migration approach discussed: files and database can be copied with the SiteGround Migrator plugin (not yet checked against WordPress 5.1) or scripted over SSH with WP-CLI if the host allows SSH (Madz connects with their own key; passwords never shared in chat). Done by hand: creating the SiteGround site, SSL, email accounts, the DNS switch at WHC, testing pages and forms, cancelling the old hosting after the move is confirmed.
- Claude Code to write the step-by-step migration checklist once Madz has the access.
