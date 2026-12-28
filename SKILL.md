---
name: government-permitting-and-licensing-playbook
description: >-
  Build a free Government Permitting and Licensing module on Semantius. Use
  for requests to build a Government Permitting and Licensing, permit
  application, building permit, business license or code enforcement system,
  in any wording. Typical entities: Applications, Permits, Addresses,
  Application Contacts, Contacts, Parcels, Permit Types, Fees, Payments, Fee
  Schedule Items, License Types, Inspections, Inspection Types, Licenses,
  Businesses, License Renewals, Plan Reviews, Plan Submittals, Departments,
  Review Comments, Certificates of Occupancy, Code Cases, Code Sections,
  Violations, Contractors, Document Requirements, Submitted Documents, Review
  Template Steps, Review Templates. Agent-first system of record: entities,
  relationships, roles, permissions, rules and business logic, from a data
  model driven by metadata.
---

# Government Permitting and Licensing Playbook

Build a Government Permitting and Licensing module on the
[Semantius](https://www.semantius.com) operational data platform.
Whether it already exists on the user's instance is unknown until the
module-exists check below. If it exists, extend it. If it does not
exist, build it new.

Features. The core features are always included. Common features are
included in the common setup. Also available features are included only when
the user chooses them in the questionnaire. Every entity and enum belongs to
every feature that needs it and is built once, when at least one of its
features is included, adjusted only by naming rules and by deduplication
against the user's instance.

**Core:**

- Permits. Entities: Applications, Permits, Addresses, Application Contacts,
  Contacts, Parcels, Permit Types. Enums: Contact Role, Denial Reason, Work
  Class.
- Fees and payments. Entities: Fees, Payments, Fee Schedule Items, License
  Types, Permit Types. Enums: Payment Method.
- Inspections. Entities: Inspections, Inspection Types, Permits. Enums:
  Inspection Result.
- Licenses. Entities: Licenses, Addresses, Application Contacts,
  Applications, Businesses, Contacts, License Types. Enums: Business
  Structure, Contact Role, Denial Reason.

**Common:**

- License renewals. Entities: License Renewals, License Types, Licenses.
- Plan review. Entities: Plan Reviews, Plan Submittals, Departments, Review
  Comments. Enums: Review Discipline.
- Certificates of occupancy. Entities: Certificates of Occupancy,
  Inspections, Permits. Enums: Construction Type.
- Code enforcement. Entities: Code Cases, Code Sections, Violations,
  Addresses, Contacts, Inspections, Parcels.
- Application reviews. Entities: Plan Reviews, Departments.
- Contractor registration. Entities: Contractors, Contacts. Enums:
  Contractor Trade.
- Required documents. Entities: Document Requirements, Submitted Documents,
  License Types, Permit Types. Enums: Document Type.
- Review templates. Entities: Review Template Steps, Departments, License
  Types, Permit Types, Plan Reviews, Review Templates. Enums: Review
  Discipline.

**Also available:**

- Planning cases. Entities: Planning Cases, Contacts, Parcels, Planning
  Application Types, Zoning Districts.
- Conditions of approval. Entities: Conditions of Approval, Permits.
- Required inspections. Entities: Required Inspections, Inspection Types,
  Inspections, Permit Types.
- Complaints. Entities: Complaints, Addresses, Code Cases, Contacts. Enums:
  Complaint Category.
- Inspection checklists. Entities: Checklist Items, Checklist Results,
  Inspection Checklists, Inspection Types, Inspections.
- Invoices. Entities: Invoices, Fees, Payments.
- Public hearings. Entities: Hearing Items, Hearings, Boards, Planning
  Cases.
- Holds. Entities: Holds, Parcels. Enums: Hold Reason.

**On request:**

These features are not part of the setup or the questionnaire. Step 3 tells
the user that they exist. Show the whole list when the user wants to see it.
When the user asks for one, in the initial request or later, build it with
these entities as the starting point. Reuse the ones the module already has.

- Contractor insurance and bonds. Entities: Contractors, Insurance
  Certificates.
- Permit revisions. Entities: Permit Revisions, Permits.
- Citations. Entities: Citations, Code Cases, Code Sections, Fees,
  Payments, Violations.
- Construction valuation. Entities: Fees, Occupancy Classifications,
  Valuation Items, Valuation Rates.
- Refunds. Entities: Fees, Payments, Refunds.
- Inspection corrections. Entities: Inspection Corrections, Inspections.
- Standard comments. Entities: Review Comments, Standard Comments.
- Custom application questions. Entities: Application Answers, Application
  Questions, Applications, License Types, Permit Types.
- Fee templates. Entities: Fee Schedule Items, Fee Template Items, Fee
  Templates, Fees, License Types, Permit Types.
- Permit extensions. Entities: Permit Extensions, Permits.
- Pre-application meetings. Entities: Contacts, Pre-application Meetings.
- Projects. Entities: Permits, Planning Cases, Projects.
- Public notices. Entities: Hearings, Notice Recipients, Parcels, Planning
  Cases, Public Notices.
- Violation notices. Entities: Code Cases, Violation Notices, Violations.
- Performance bonds. Entities: Performance Bonds, Permits.
- Recurring inspections. Entities: Inspection Schedules, Inspection Types,
  Inspections.
- Standard conditions. Entities: Conditions of Approval, Standard
  Conditions.
- Abatements. Entities: Abatements, Code Cases, Fees, Parcels, Violations.
- Rental registrations. Entities: Addresses, Contacts, Rental
  Registrations.
- Elevation certificates. Entities: Elevation Certificates, Parcels,
  Permits.
- Stop work orders. Entities: Permits, Stop Work Orders.
- Inspection areas. Entities: Inspection Areas, Inspections.
- Business activity codes. Entities: Business Activity Codes, Businesses.
- Payment allocation. Entities: Fees, Payment Allocations, Payments.
- Special events. Entities: Addresses, Contacts, Permits, Special Events.
- Subcontractors on permits. Entities: Contractors, Permit Contractors,
  Permits.
- Appeals. Entities: Appeals, Planning Cases.
- Disciplinary actions. Entities: Disciplinary Actions, Licenses.
- Background checks. Entities: Applications, Background Checks, Contacts.
- Animal licenses. Entities: Animals, Contacts, Licenses.
- Staff time billing. Entities: Fees, Time Entries.
- Street closures. Entities: Permits, Street Closures.
- Deposit accounts. Entities: Contacts, Deposit Accounts, Fees, Payments,
  Trust Account Transactions.
- Public comments. Entities: Planning Cases, Public Comments.
- Liens. Entities: Code Cases, Liens, Parcels.
- Vacant property registrations. Entities: Addresses, Contacts, Vacant
  Property Registrations.
- Buildings on a property. Entities: Buildings, Parcels.
- Gross receipts declarations. Entities: Businesses, Fee Schedule Items,
  Fees, Gross Receipts Declarations, Licenses.
- Insurance certificates. Entities: Businesses, Insurance Certificates,
  Licenses.
- Continuing education. Entities: Contacts, Continuing Education Credits,
  Licenses.
- License exams. Entities: Contacts, Exam Results, License Types.
- Billing rates. Entities: Billing Rates, Fees, Time Entries.
- Exam scheduling. Entities: Contacts, Exam Results, Exams, License Types.
- Inspectors. Entities: Inspectors.

**Related domains:**

These are separate systems next to this one, not part of this module, each
with the entities it shares with this playbook. A shared entity may already
exist on the instance, also under another name: look for it first and link
to it.

- Government Accounting (Departments, Parcels)
- GIS and land records (Addresses, Parcels)
- Property assessment (Addresses, Parcels)
- Municipal court
- Public records requests
- Public works asset management (Addresses, Departments, Parcels)
- Citizen service requests (Addresses, Departments)
- Environmental health

Similar products: Accela, OpenGov Permitting & Licensing, Tyler Enterprise
Permitting & Licensing, Cloudpermit, GovPilot, Granicus SmartGov, iWorQ,
Citizenserve.

**Notes (modeling facts the build applies):**

- Application records the dates it was found incomplete and complete
  (wireless siting rule and state permit deadline laws).
- Application records the written reasons for a denial (wireless siting
  law).
- Application records the Social Security number of a person applying for an
  occupational license (child support law).
- Application records whether a person applying for a professional or
  commercial license has an eligible immigration status (federal public
  benefits law).
- Application records the proof of workers' compensation coverage or the
  exemption (state workers' compensation laws).
- Permit records the flood zone and the lowest floor elevation of the
  building (flood insurance rules).
- Permit records the area of land disturbed (stormwater rule).
- License records the dates of the notice and the hearing before a
  suspension or revocation (due process).

**Implementation notes (not part of the build):**

What systems of this kind can do with these entities beyond keeping their
records, such as exchanging data with another system, the most used first.
The module works without it, with records entered by hand. A note belongs to
all the entities it names: when one of them is not built, because the user
left out its feature or the entity, the note is dropped too. Set none of it
up during the build, and do not ask about it. Step 5 writes it down for the
user.

- Online card and bank payments (Fees, Payments): Take fee payments online
  through a payment processor and record the result.
- Address and parcel sync from the map system (Addresses, Parcels): Bring
  in parcels, addresses and owners from the GIS or assessor system on a
  schedule.
- Applicant portal (Applications, Licenses, Permits, Submitted Documents):
  Let the public apply, upload plans, pay and follow the status on a website
  outside the staff system.
- Plan markup (Plan Submittals, Review Comments): Open plan files in a
  tool that measures, marks up and compares versions.
- Payments sent to accounting (Fee Schedule Items, Payments): Send daily
  payments and refunds by account code to the finance system.
- Automatic expiration (Licenses, Permits): Set permits and licenses to
  expired by schedule when their date passes.
- Map of permits and cases (Code Cases, Parcels, Permits): Show permits,
  cases and inspections on a map.
- Offline inspections (Inspections): Let inspectors record results on a
  mobile device without a connection and sync later.
- Yearly renewal run (Fees, License Renewals, Licenses): Create renewals
  and their fees for all licenses that expire and add late fees after the
  deadline, on a schedule.
- Inspection route planning (Inspections): Put the day's inspections in
  driving order on a map.
- Document archiving in Laserfiche (Permits, Submitted Documents): Send
  finished permit files to the government's document archive for retention.
- Contractor license check with the state (Contractors): Look up a
  contractor's license status at the state licensing board.
- Mailing list of nearby owners (Parcels): Pull the owners within a set
  distance of a parcel from the map for a public notice.
- Permit transfer to the property assessor (Permits): Send issued permits
  and certificates of occupancy to the property assessment system.
- Automatic plan check (Permits, Submitted Documents): Read the submitted
  plans and forms with AI and point out what is missing before staff review.
- Inspection requests by text message or phone (Inspections): Let
  contractors request inspections and hear results through an automated
  phone or text message service.
- Automatic late fees (Fees, License Renewals): Add a penalty by a
  scheduled run when a renewal or fee is overdue.
- Building code lookup (Code Sections, Review Comments): Look up the
  current code section text in the International Code Council's service.
- Solar permit check through SolarAPP+ (Permits): Send a residential solar
  application to SolarAPP+ and take back its automatic code check.

Requirements, checked first in step 1. Nothing is built before
they are met. Anything missing is offered together, not one
surprise at a time. The requirements are a Semantius instance,
the companion skill (named use-semantius, or semantius-cli in
environments where skills are uploaded), the Semantius CLI, and
Bun. npx skills is optional. In environments that support it,
npx skills can install a missing skill. Tell the user this list
up front.

## Procedure

1. **Install check.** Tell the user the requirements above, then
   "Checking requirements...". Bun runs the check script. If Bun
   itself is missing, offer to install it first (https://bun.sh).
   The script cannot report its own missing runtime. Then, from
   this skill's directory, run `bun scripts/check-install.ts`.
   The script checks install provenance, the Semantius CLI and
   Bun. It does not update skills. Follow its verdicts together,
   not one at a time. A "stop" verdict means a required piece is
   missing. Offer to install it. Install it if the user says
   yes, then rerun the check. Stop only if the user declines. A
   "warn" verdict means proceed, but tell the user what the
   warning says. One warning needs a separate check first: the
   script cannot see uploaded skills, so missing npx provenance
   does not prove the companion skill is missing. Check the
   available skills for use-semantius and for semantius-cli.
   Either name counts as present, including an uploaded skill.
   Treat the companion skill as missing only if neither name is
   available. If it is missing and this environment supports
   npx skills, offer to install it with
   `npx skills add semantius/semantius-cli`, then rerun the
   check. If skills are uploaded or managed by this environment
   and npx cannot install into it, npx will not fix this. Tell
   the user to add or upload the companion skill from
   https://github.com/semantius/semantius-cli through this
   environment's skill settings or upload. The skill name is
   use-semantius. It may appear as semantius-cli after upload.
   Then rerun this step. Stop only if neither companion skill
   is available and the user declines or cannot add it. Read
   the companion skill instructions before building. Check the
   Semantius CLI version against the companion skill docs. If
   the CLI is outdated, warn the user and continue. Do not stop
   for an outdated CLI. If there is no network, skip the
   version check.

2. **Module-exists check.** Tell the user "Checking the instance
   for an existing module…". Then, from this skill's directory, run
   `bun scripts/check-module.ts`. It reports whether module
   `government-permitting-and-licensing` ("Government Permitting and Licensing") already exists. It
   also lists other modules holding these entities as overlap
   evidence. An exact hit means extend that module and never
   rebuild it. For overlap, judge it yourself. Generic entities
   prove nothing. Domain entities suggest this domain under
   another name, so extend that module instead of building a
   twin. Inspect existing entities (users, departments, people)
   and reuse them through the companion skill's deduplication.

3. **Questionnaire or common setup.** The features above decide the
   scope: every entity is in at least one of them. Fields, lifecycle
   states, who takes each step and the instance comparison are
   left to the companion skill. Start with the features. The
   companion skill shows the full entity list after this step,
   before anything is created. If the user asks for details
   earlier, show them.

   First read the initial request against the features above. A feature the
   request already asks for or rules out is taken as answered and is not
   asked again.

   Then ask upfront: "We recommend a short questionnaire first, so the setup
   fits your company. Or we can implement the common setup now." In the same
   message, tell the user what else is possible: "On request we can also add
   Contractor insurance and bonds, Permit revisions, Citations, Construction
   valuation, Refunds and 39 more. Just ask if you want to see the full
   list." This is information, not a question.

   If the user chooses the common setup, or gives no preference, include the
   core features and the common features (License renewals, Plan review,
   Certificates of occupancy, Code enforcement, Application reviews,
   Contractor registration, Required documents, Review templates), and apply
   any feature choices already named in the request. Also available features
   (Planning cases, Conditions of approval, Required inspections,
   Complaints, Inspection checklists, Invoices, Public hearings, Holds) are
   included only when the request or questionnaire chooses them.

   If the user chooses the questionnaire, ask which features to include, in
   two messages. The core features are always included and are not listed.
   List the common features with the entities each holds, say "We recommend
   including all of these" and ask whether the user wants them all. The
   reply is "all", "none" or the features the user wants. After the answer,
   list the also available features the same way, without a recommendation,
   and ask "Do you want any of these too?" The reply is "none", "all" or the
   features the user wants. With one feature in a list, ask in the singular.
   An included feature brings all its entities and enums. A feature that is
   not included brings none of them. An entity that an included feature also
   has is still built.

   After the questionnaire or the common setup, do not ask a second scope
   question.

4. **Build** per the companion skill, as module
   "Government Permitting and Licensing" with slug `government-permitting-and-licensing`, exactly
   that name and slug, so the next run's check finds it. The
   entity list of the included features is the
   decided scope. Hand it over as decided. Confirm it with the
   user as yes, or add, drop or rename. Never ask all-entities
   versus core-entities. That re-decides scope the user already
   settled. Verify that module verification ends with
   "Nothing created or changed".

5. **Report the counts first.** Start the final response with the
   counts from verification: how many entities, fields, rules and
   relationships were created. If the verification output starts
   with a line containing those counts, copy that counts line
   exactly as the first line of the final response. These numbers
   are the headline result and must always be shown. Never omit
   them, paraphrase them, or partially restate them. Never skip
   the verification run that produces them.

   Before that response, write
   `government-permitting-and-licensing-automations-requirements.md` with
   the implementation notes whose entities are all in the module now, in the
   folder you work in, or hand it to the user as a file when there is none.
   Leave out every note with an entity that was not built. For each one:
   what has to happen, the entities it works with, how the work is done by
   hand until then, and what is to be decided (the tool, the connection, how
   often). Set nothing up and ask nothing. When no note is left, write no
   file.

   After the counts, tell the user in one sentence where the file is and
   that the module works without it.

   The user can have any of them set up later, in a separate session, or
   connect it with a tool such as Zapier. When you are asked to, pick the
   most direct way the other tool supports: a webhook if it can send its
   changes, otherwise a schedule for the agent, otherwise a file import.
