<!-- SOURCE
     Captured:   2026-12-13
     From:       Email from Camille Malloch to Madz (decacreativesdev), subject "Expertiz", sent Wed, Dec 9, 2026 at 6:19 PM; saved by Madz as docs-local/emails/Gmail - Expertiz 12132026.pdf and provided in chat 2026-12-13
     Channel:    email
     Fidelity:   verbatim transcription of the PDF print (sha256 eeb294ec1b48f81668440bb71a3c1054c89af2c30f9de0d0de97d3b1f40c4a62); the forwarded part has no header of its own - it reads as the host's account welcome text
     Redactions: FTP username removed; no passwords were in the email
     Ingested:   2026-12-13 - see brain/wiki/LOG.md -->

I'm confused about how their inbox is set up. I've asked them to clarify if they expect us to manage their emails. If the answer is yes, then of course increase the total monthly management fee to whatever you need it to be.

Let me know what you think!

Site and webmail
- Website: www.expertiz.ca
- Webmail: www.expertiz.ca/webmail
- Email sending limit: 500 per day
- Statistics: www.expertiz.ca/awstats (can take 24 hours to start working)

FTP
- Port: 21
- Server IP: 67.215.13.34
- Server: ftp.expertiz.ca (once the DNS is working)
- Directory: domains/expertiz.ca/public_html/
- Username: [redacted]
- Delete the temporary index.html file already on the hosting plan.

Email servers
- Incoming and outgoing: Box4.domaineinternet.ca
- When the web space is full, new emails can't be received.

DNS
- If the domain was bought elsewhere, the nameservers must be changed at the registrar to the ones below:
- DNS server 1: ns3.rapidenet.ca (IP 67.215.13.34)
- DNS server 2: ns4.rapidenet.ca (IP 67.215.13.35)
- New DNS can take a few hours to propagate.
