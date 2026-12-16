---
type: project
status: active
owner: Madz
due: 2027-01-31
updated: 2026-12-16
sources:
  - ../../sources/2026/12/2026-12-16-whatsapp-camille-madz-haskour-ok-expertiz-it.md
  - ../../sources/2026/12/2026-12-16-note-madz-haskour-forms-reply-sent.md
  - ../../sources/2026/12/2026-12-16-whatsapp-camille-madz-onboarding-haskour-forms.md
  - ../../sources/2026/12/2026-12-16-lookup-haskour-forms-upload-sin.md
  - ../../sources/2026/12/2026-12-11-whatsapp-camille-madz-priorities-expertiz.md
  - ../../sources/2026/12/2026-12-04-whatsapp-camille-madz-haskour-micheline.md
  - ../../sources/2026/11/2026-11-27-note-madz-haskour-quotes-detail.md
  - ../../sources/2026/11/2026-11-27-note-madz-haskour-quotes-sent.md
  - ../../sources/2026/11/2026-11-25-haskour-cpa-project-overview.md
  - ../../sources/2026/11/2026-11-25-whatsapp-camille-madz-haskour-deadlines.md
---

# Haskour CPA website

New client [Haskour CPA](../external/haskour-cpa.md), brought in by [Camille Malloch](../people/camille-malloch.md) on 2026-11-25. Studio-side builder: [Madz](../people/madz.md). Madz set up the repo `repos/haskour-cpa` ([haskour-cpa](../systems/haskour-cpa.md)) and sent Camille the quotes by email on 2026-11-27: website USD 1,540, automation USD 940, extras login USD 300 and Azure USD 280. See [quotes sent](../decisions/2026-11-27-haskour-cpa-quotes-sent.md). _(Updated 2026-11-27: this page said not quoted yet, then that the amounts were not recorded.)_ [detail note](../../sources/2026/11/2026-11-27-note-madz-haskour-quotes-detail.md) [sent note](../../sources/2026/11/2026-11-27-note-madz-haskour-quotes-sent.md) [overview](../../sources/2026/11/2026-11-25-haskour-cpa-project-overview.md) [WhatsApp](../../sources/2026/11/2026-11-25-whatsapp-camille-madz-haskour-deadlines.md)

- **Confirmed (2026-12-03):** Camille told Madz on WhatsApp that "Haskour is confirmed for the pipeline" and thanked them for the quick prices. Which quote amounts and extras the client accepted was not said. [WhatsApp](../../sources/2026/12/2026-12-04-whatsapp-camille-madz-haskour-micheline.md)
- **Goal:** brand refresh, premium website and a Microsoft-based client intake form, all live before tax season opens on 2027-03-01.
- **Timeline:** kickoff 2026-12-07; Camille finishes designs by end of Dec 2026; hard deadline 2027-02-15, built, tested and live. Madz builds at their own pace.
- **Deadline revised (2026-12-10):** Camille now gives "his deadline is 31 Jan" (2027-01-31, year inferred). She expects the design ready by end of Dec 2026, leaving Madz all of January to build. Ranked third, after Micheline and expertiz.ca. _(Supersedes the 2027-02-15 hard deadline from 2026-11-25.)_ [WhatsApp](../../sources/2026/12/2026-12-11-whatsapp-camille-madz-priorities-expertiz.md)
- **Website:** premium but simple, layout modelled on mnp.ca. The client portal stays on the firm's external tax software; the site links out to it.
- **Intake and automation:** one Microsoft Form following the Canadian personal tax questionnaire, with document upload, behind an email gate. Completed forms and tax slips should file themselves into SharePoint. Priced separately from the website.
- **Brand refresh:** new CPA name, due in about 2 weeks from 2026-11-25 (to confirm with the client), and a slight logo refresh. Camille's side.
- **Marketing:** Green Horizon 10-video package, a monthly newsletter article with 5 social posts, and a January office photo shoot; campaign on Instagram and LinkedIn in the last 2 weeks of Feb 2027. Camille's side.
- **Two quotes wanted from Madz,** website and automation, by Monday morning 2026-11-30. Madz replied on 2026-11-25 aiming for "EOD tomorrow"; sent by 2026-11-27 ([sent note](../../sources/2026/11/2026-11-27-note-madz-haskour-quotes-sent.md)).
- **Camille's questions for Madz:** can Microsoft Forms take file uploads natively, or does it need custom code; would the site be hosted on Microsoft Azure with WordPress and Elementor Pro. Answered in the build approach sent 2026-11-27: Forms cannot take uploads from people outside the firm, so clients get an emailed upload link to SharePoint, set up with Power Automate; SiteGround instead of Azure, with Azure as an extra. [detail note](../../sources/2026/11/2026-11-27-note-madz-haskour-quotes-detail.md)
- **Client's form notes (2026-12-15):** Haskour asked for security on client uploads of tax documents, and whether Microsoft Forms allows a SIN field. Camille asked for a quick answer. [WhatsApp](../../sources/2026/12/2026-12-16-whatsapp-camille-madz-onboarding-haskour-forms.md)
- **Checked 2026-12-16:** a per-client upload link created by the flow, as the 2026-11-27 build approach described, has no documented Microsoft API. The feasible base is one upload-only SharePoint file request link per tax season, emailed by the flow: uploaders type their name and cannot see the folder; needs "Anyone" links allowed on that site; staff sort the files. A private per-client folder opened by an email code needs guest setup and testing - treat as the USD 300 login extra. Forms can block forms that look like they collect sensitive data, so the SIN stays out of the form. _(Corrects the 2026-11-27 answer that slips go "straight into that client's own folder".)_ [lookup](../../sources/2026/12/2026-12-16-lookup-haskour-forms-upload-sin.md)
- **Reply sent (2026-12-16):** Madz emailed Camille the upload and SIN answers above, in plain English, for her to pass on; asked again for the questionnaire and a Microsoft 365 test login, and whether the tax portal takes uploads. [sent note](../../sources/2026/12/2026-12-16-note-madz-haskour-forms-reply-sent.md)
- **Camille approved (2026-12-16, 11:17 AM):** "I've just read over and that looks good!" [WhatsApp](../../sources/2026/12/2026-12-16-whatsapp-camille-madz-haskour-ok-expertiz-it.md)
- **Waiting on Camille:** 8 items asked in the build approach - see [open choices](../decisions/2026-11-27-haskour-cpa-open-choices.md).

Back to [Projects](README.md).
