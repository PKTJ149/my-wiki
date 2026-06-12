# TUCBS — API Integration Request Letter Templates

**Project:** Thammasat University Credit Bank System (TUCBS)
**Budget:** ฿7,605,000 | **Duration:** 240 Days
**Document Version:** 1.0 | **Date:** June 2026

---

## When to Send Each Letter

| Letter | Send When | Urgency |
|--------|-----------|---------|
| **Letter 1 — Initial Request** | Day 1–7 of project (immediately after kickoff) | High — do not delay |
| **Letter 2 — Follow-up** | 14 days after Letter 1 with no substantive response | High |
| **Letter 3 — Extension Trigger** | Day 100 if API not yet delivered and integration is blocked | Critical — legal record |

> **Rule:** Send every letter via **email with read receipt + physical letter** (registered post or hand-delivered with receipt). Never send only verbally or via chat.

---

## Records to Keep

For every letter sent, retain:
- [ ] Copy of the letter (PDF)
- [ ] Email send confirmation + read receipt
- [ ] Physical delivery receipt (if applicable)
- [ ] Any written response received
- [ ] Date response was received (or date confirmed no response)
- [ ] Screenshot of email thread

File all evidence in a dedicated folder: `TUCBS/Correspondence/API-Requests/`

---

## Communication Log Table

Use this table to track all API-related correspondence. Update after every contact.

| # | Date Sent | Recipient | Organization | Subject | Method | Response Received | Response Date | Days Elapsed | Notes |
|---|-----------|-----------|--------------|---------|--------|-------------------|---------------|--------------|-------|
| 1 | | | Registrar Office | Initial API Request | Email + Letter | | | | |
| 2 | | | TUXSA | Initial API Request | Email + Letter | | | | |
| 3 | | | TU-NEXT Team | Initial API Request | Email + Letter | | | | |
| 4 | | | | Follow-up | Email | | | | |
| 5 | | | | Follow-up Meeting | Meeting | | | | |
| 6 | | | | Extension Trigger | Email + Letter | | | | |

---

## How to File Evidence for the Extension Clause

When activating TOR Section 7 (Extension Trigger Letter), prepare an **Evidence Package** containing:

1. **Cover sheet** — summary of timeline of requests and non-responses
2. **Copies of all Letters 1 and 2** (all systems) with send dates
3. **Email read receipts** or delivery confirmations
4. **Project schedule** showing which tasks are blocked and since when
5. **Schedule Impact Analysis** — calculate exact days of delay caused
6. **Formal statement** from Contractor PM confirming integration work cannot proceed

Submit this package **attached to Letter 3** and keep a complete copy in project records.

---
---

# LETTER 1 — INITIAL API REQUEST

*Send: Day 1–7 after project kickoff. Send three separate letters: one for each system (Registrar, TUXSA, TU-NEXT).*

---

## Letter 1A — To TU Registrar Office

```
[On Contractor Company Letterhead]

Date: [DD Month YYYY]
Letter Reference: [Company Code]-TUCBS-API-001

To:
The Director / Head of Information Technology
Thammasat University Registrar Office
Thammasat University
Bangkok, Thailand

Subject: Formal Request for API Documentation and System Access — TUCBS Project (TOR Reference: Section 3.7)

Dear Sir/Madam,

We are writing on behalf of [Contractor Company Name] in our capacity as the appointed contractor 
for the Thammasat University Credit Bank System (TUCBS) project, awarded under [contract/procurement 
reference number], with a project commencement date of [start date].

Per the Technical Requirements Specification (TOR) Section 3.7, the TUCBS system is required to 
integrate with the TU Registrar system to retrieve student academic records, enrollment data, and 
transcript information. This integration is on the critical path of our development schedule.

To proceed with integration design and development, we formally request the following from your 
office:

1. Complete API documentation for the TU Registrar system, including:
   - API endpoint specifications (REST/SOAP/other)
   - Authentication and authorization method (API Key / OAuth 2.0 / other)
   - Request and response data schemas with sample payloads
   - Rate limits and usage policies
   - Error code reference

2. Access credentials for a sandbox/test environment (separate from production)

3. Name and contact details of your designated Technical Liaison Officer for this integration

4. Confirmed timeline for API access provisioning

We kindly request a written response to this letter within **14 calendar days** from the date above. 
If your team requires a meeting to discuss the integration requirements, we are available at your 
convenience and can arrange a technical meeting within 5 business days of your response.

Please note that delayed API access may impact our project delivery schedule as defined in the 
signed TOR. We wish to resolve this proactively and appreciate your cooperation.

Yours sincerely,

_________________________________
[Contractor PM Full Name]
Project Manager, TUCBS Project
[Contractor Company Name]
Tel: [phone] | Email: [email]

CC:
- TU Project Manager / Project Sponsor
- [Contractor Technical Lead]

Attachments:
- TUCBS Project Overview (1 page)
- Integration Requirements Summary from TOR Section 3.7
```

---

## Letter 1B — To TUXSA

```
[On Contractor Company Letterhead]

Date: [DD Month YYYY]
Letter Reference: [Company Code]-TUCBS-API-002

To:
The Director / Head of Information Technology
TUXSA (Thammasat University Student Affairs)
Thammasat University
Bangkok, Thailand

Subject: Formal Request for API Documentation and System Access — TUCBS Project (TOR Reference: Section 3.7)

Dear Sir/Madam,

We are writing on behalf of [Contractor Company Name] in our capacity as the appointed contractor 
for the Thammasat University Credit Bank System (TUCBS) project, awarded under [contract/procurement 
reference number], with a project commencement date of [start date].

Per the Technical Requirements Specification (TOR) Section 3.7, the TUCBS system is required to 
integrate with the TUXSA system to retrieve student activity records, non-academic credit data, 
and student achievement information.

To proceed with integration design and development, we formally request the following from your 
office:

1. Complete API documentation for the TUXSA system, including:
   - API endpoint specifications
   - Authentication method and credential provisioning process
   - Data schemas for student activity and achievement records
   - Sample request and response payloads
   - Any data access restrictions or consent requirements (PDPA-related)

2. Access credentials for a sandbox/test environment

3. Name and contact details of your designated Technical Liaison Officer

4. Confirmed timeline for API access provisioning

We kindly request a written response within **14 calendar days** from the date above.

Yours sincerely,

_________________________________
[Contractor PM Full Name]
Project Manager, TUCBS Project
[Contractor Company Name]
Tel: [phone] | Email: [email]

CC:
- TU Project Manager / Project Sponsor
- [Contractor Technical Lead]
```

---

## Letter 1C — To TU-NEXT Team

```
[On Contractor Company Letterhead]

Date: [DD Month YYYY]
Letter Reference: [Company Code]-TUCBS-API-003

To:
The Director / Head of Information Technology
TU-NEXT System Team
Thammasat University
Bangkok, Thailand

Subject: Formal Request for Integration Format Specification and System Access — TUCBS Project (TOR Reference: Section 3.7)

Dear Sir/Madam,

We are writing on behalf of [Contractor Company Name] in our capacity as the appointed contractor 
for the Thammasat University Credit Bank System (TUCBS) project, awarded under [contract/procurement 
reference number], with a project commencement date of [start date].

Per the Technical Requirements Specification (TOR) Section 3.7, the TUCBS system is required to 
integrate with TU-NEXT to exchange credit bank records and course recognition data.

We note that the integration format for TU-NEXT (API-based vs. file-based exchange) has not yet 
been formally specified. We therefore request the following:

1. Formal decision and written confirmation of the integration method:
   - Option A: REST API integration (preferred)
   - Option B: File-based data exchange (CSV/XML/JSON)

2. If Option A (API): API documentation, authentication details, sandbox access, and Technical 
   Liaison Officer contact

3. If Option B (File-based): File format specification, schema/data dictionary, sample files, 
   and transfer mechanism (SFTP / shared drive / other)

4. Confirmed timeline for delivering the above

We require this decision in writing by **Day 30 of the project** to avoid design rework. We kindly 
request a written response within **14 calendar days** from the date above.

Yours sincerely,

_________________________________
[Contractor PM Full Name]
Project Manager, TUCBS Project
[Contractor Company Name]
Tel: [phone] | Email: [email]

CC:
- TU Project Manager / Project Sponsor
- [Contractor Technical Lead]
```

---
---

# LETTER 2 — FOLLOW-UP (14 DAYS WITH NO RESPONSE)

*Send: 14 days after Letter 1 if no substantive response received. Send a separate follow-up for each system that has not responded.*

---

```
[On Contractor Company Letterhead]

Date: [DD Month YYYY]
Letter Reference: [Company Code]-TUCBS-API-[001/002/003]-FU1

To:
[Same recipient as Letter 1A / 1B / 1C]

Subject: FOLLOW-UP — API Documentation Request — TUCBS Project (Reference: [original letter ref])

Dear Sir/Madam,

We write to follow up on our earlier letter dated [original letter date], Reference 
[Company Code]-TUCBS-API-[001/002/003], regarding our formal request for API documentation 
and system access for the TUCBS integration with [Registrar System / TUXSA / TU-NEXT].

As of today, [current date], we have not yet received a substantive response to our request. 
We understand that your team has many responsibilities and we appreciate your time.

However, we wish to draw your attention to the following schedule concern:

Our project schedule requires that integration design for the [system name] interface begin 
no later than Day [X] of the project. Without API documentation and sandbox access, our 
technical team is unable to proceed with this design work.

If this access is not provided within the next **7 calendar days**, we will be required to 
formally document this delay as a project risk and potential schedule impact in accordance 
with our project management procedures.

We respectfully request one of the following at your earliest convenience:

1. A written response to our original request, OR
2. A brief meeting (30 minutes) between your technical team and ours to resolve any 
   questions or concerns about the request

We remain committed to a smooth and successful integration and look forward to your response.

Yours sincerely,

_________________________________
[Contractor PM Full Name]
Project Manager, TUCBS Project
[Contractor Company Name]
Tel: [phone] | Email: [email]

CC:
- TU Project Manager / Project Sponsor (IMPORTANT — copy TU's own PM)
- [Contractor Technical Lead]

Attachments:
- Copy of original Letter 1 dated [date]
- Email evidence of original request
```

---
---

# LETTER 3 — EXTENSION TRIGGER (Day 100 — API Still Not Delivered)

*Send: If by Day 100 the API/integration documentation has not been delivered and integration work is blocked. This is a formal legal record. Copy TU Project Sponsor and keep original.*

> **Before sending this letter:** Prepare and attach the full Evidence Package described in the "How to File Evidence" section above.

---

```
[On Contractor Company Letterhead]

Date: [DD Month YYYY — Day 100 of project]
Letter Reference: [Company Code]-TUCBS-API-[001/002/003]-EXT
URGENT — PROJECT SCHEDULE IMPACT NOTIFICATION

To:
[System Owner — same as Letter 1]

CC (MANDATORY):
- TU Project Manager / Project Sponsor
- [University Procurement / Contract Management Office]
- [Contractor Company Director / Legal]

Subject: FORMAL NOTICE — Project Schedule Extension Request Due to API Access Delay —
         TUCBS Project — TOR Section 7 Extension Clause

Dear Sir/Madam,

We write to formally notify Thammasat University of a project schedule impact caused by the 
delayed provision of API access for the [Registrar System / TUXSA / TU-NEXT] integration, 
and to formally request a project schedule extension under TOR Section 7.

---

BACKGROUND AND TIMELINE OF REQUESTS

We have made the following documented requests for API access to your office:

| Date | Reference | Method | Response |
|------|-----------|--------|----------|
| [Date of Letter 1] | [Ref 1] | Formal Letter + Email | [Response or "No response"] |
| [Date of Letter 2] | [Ref 2] | Formal Follow-up Letter + Email | [Response or "No response"] |
| [Other contacts] | — | [Method] | [Response] |

As of today, [current date] (Day [X] of the project), we have not received the following, 
which is required to proceed with integration development:

- [ ] API documentation for [system name]
- [ ] Sandbox/test environment access credentials
- [ ] Technical Liaison Officer confirmed contact
- [Add any other specific items not yet received]

---

SCHEDULE IMPACT

The following development tasks are currently blocked pending receipt of the above:

| Task | Planned Start | Current Status | Days Blocked |
|------|--------------|----------------|--------------|
| Integration Architecture Design | Day [X] | BLOCKED | [N] days |
| API Connection Development | Day [X] | BLOCKED | [N] days |
| Integration Testing | Day [X] | CANNOT START | [N] days |
| End-to-End UAT | Day [X] | AT RISK | — |

Based on the above, the contractor has been unable to commence integration work for 
**[N] calendar days**, which directly impacts our ability to meet the project milestones 
as follows:

- Milestone M2 (System Development): At risk of delay by approximately [N] days
- Milestone M3 (UAT Completion): At risk of delay by approximately [N] days
- Project Completion (Day 240): At risk of delay by approximately [N] days

---

FORMAL REQUEST UNDER TOR SECTION 7

In accordance with TOR Section 7 (Force Majeure and Extension Clause), which provides for 
schedule extension where delays are caused by factors outside the contractor's control and 
originating from the university's own systems or departments, we hereby formally request:

1. A project schedule extension of **[N] calendar days** corresponding to the duration of 
   the documented API access delay

2. Written confirmation that no penalties will be applied for milestone delays directly 
   attributable to this API access delay

3. An emergency meeting within **5 business days** between TU's technical team, TU's 
   Project Manager, and our team to resolve the API access issue immediately

---

EVIDENCE ATTACHED

The following evidence is attached to this letter in support of this request:

1. Copies of all prior letters and emails (Letters 1 and 2 with delivery confirmations)
2. Project schedule showing blocked tasks
3. Schedule Impact Analysis document
4. Contractor PM formal statement confirming work is blocked

We remain fully committed to delivering the TUCBS system to the highest standard. We 
respectfully request urgent attention to this matter. Failure to resolve API access within 
the next **10 calendar days** will require us to escalate this matter further.

Yours sincerely,

_________________________________
[Contractor PM Full Name]
Project Manager, TUCBS Project
[Contractor Company Name]
Tel: [phone] | Email: [email]

_________________________________
[Contractor Company Director / Authorized Signatory]
[Title]
[Contractor Company Name]
```

---

## Checklist — Before Sending Letter 3

- [ ] Evidence Package is complete and attached
- [ ] Letter is co-signed by Contractor Director (not just PM)
- [ ] TU Project Sponsor is CC'd (not just system owner)
- [ ] University procurement/legal office is CC'd
- [ ] Letter is sent by both email (with read receipt) and registered post
- [ ] Schedule Impact Analysis document is prepared and attached
- [ ] Internal legal review completed
- [ ] Contractor company director has approved the letter content

---

*Document prepared for: TUCBS Project — Thammasat University*
*Template Version 1.0 | June 2026*
