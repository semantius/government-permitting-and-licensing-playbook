---
name: government-permitting-and-licensing-playbook
description: >-
  Build a free Government Permitting and Licensing module on Semantius. Use
  for requests to build a Government Permitting and Licensing, permit
  application, building permit, business license or code enforcement system,
  in any wording. Typical entities: Permit, Permit Application, Contact,
  Parcel, Permit Type, Fee, Payment, Fee Schedule Item, Inspection, Inspection
  Type, Plan Review, Department, Permit Contact, Certificate of Occupancy,
  Occupancy Group, Code Case, Violation, Code Case Type, Code Section,
  Contractor, Contractor License, Planning Application, Planning Application
  Type, Zoning District, Business License, Business License Application,
  Business, Business License Type, Required Inspection, Review Requirement.
  Agent-first system of record: entities, relationships, roles, permissions,
  rules and business logic, from a data model driven by metadata.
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

- Permit applications and issuance. Entities: Permit, Permit Application,
  Contact, Parcel, Permit Type. Enums: Work Class.
- Fees and payments. Entities: Fee, Payment, Fee Schedule Item, Permit
  Application, Permit Type. Enums: Payment Method.
- Inspections. Entities: Inspection, Inspection Type, Permit. Enums:
  Inspection Result.
- Plan review. Entities: Plan Review, Department, Permit Application. Enums:
  Review Discipline.
- Several people per permit. Entities: Permit Contact, Contact, Permit
  Application. Enums: Contact Role.

**Common:**

- Certificates of occupancy. Entities: Certificate of Occupancy, Inspection,
  Occupancy Group, Permit.
- Code enforcement cases. Entities: Code Case, Violation, Code Case Type,
  Code Section, Contact, Inspection, Parcel.
- Contractor registration. Entities: Contractor, Contractor License,
  Contact. Enums: Contractor Trade.
- Planning and zoning applications. Entities: Planning Application, Contact,
  Parcel, Planning Application Type, Zoning District.
- Business licensing. Entities: Business License, Business License
  Application, Business, Business License Type, Contact, Parcel.
- Required inspections by permit type. Entities: Required Inspection,
  Inspection, Inspection Type, Permit Type.
- Standard reviews by permit type. Entities: Review Requirement, Department,
  Permit Type, Plan Review. Enums: Review Discipline.
- Zoning checks. Entities: Zoning District, Parcel, Permit Application.

**Also available:**

- Addresses and units per parcel. Entities: Address, Parcel, Permit
  Application.
- Violation notices. Entities: Code Case, Contact, Violation, Violation
  Notice.
- Complaints. Entities: Complaint, Code Case, Contact, Parcel. Enums:
  Complaint Type.
- Payments across several fees. Entities: Fee, Payment, Payment Allocation.
- Fee invoices. Entities: Invoice, Contact, Fee, Payment.
- License renewals. Entities: License Renewal, Business, Business License,
  Business License Type.
- Plan corrections and resubmittals. Entities: Plan Submittal, Review
  Comment, Permit Application, Plan Review.
- Required documents checklist. Entities: Document Requirement, Submitted
  Document, Permit Application, Permit Type. Enums: Document Type.

**On request:**

These features are not part of the setup or the questionnaire. Step 3 tells
the user that they exist. Show the whole list when the user wants to see it.
When the user asks for one, in the initial request or later, build it with
these entities as the starting point. Reuse the ones the module already has.

- Fees based on construction value. Entities: Construction Valuation Rate,
  Fee, Fee Schedule Item, Occupancy Group, Permit Application.
- Business activity codes. Entities: Business, Business Activity.
- Conditions of approval. Entities: Condition of Approval, Permit,
  Planning Application.
- Fixture-based fees. Entities: Fee, Fixture Type, Permit Application,
  Permit Fixture.
- Holds. Entities: Contact, Hold, Parcel.
- Inspection checklists. Entities: Checklist Item, Checklist Result,
  Inspection, Inspection Checklist, Inspection Type.
- License reviews by department. Entities: Business, Business License
  Application, Department, License Review.
- Permit revisions. Entities: Permit, Permit Revision.
- Reusable workflow templates. Entities: Department, Permit Type, Review
  Requirement, Workflow Template.
- Citations and fines. Entities: Citation, Code Case, Code Section,
  Contact, Violation.
- Insurance certificates. Entities: Business, Contractor, Insurance
  Certificate.
- Public hearings. Entities: Hearing Body, Hearing Item, Planning
  Application, Public Hearing.
- Permit extensions. Entities: Permit, Permit Extension.
- Bonds and deposits. Entities: Bond, Permit.
- Development projects. Entities: Development Project, Permit, Permit
  Application, Planning Application.
- Fee refunds. Entities: Fee, Payment, Refund.
- Inspection corrections. Entities: Inspection, Inspection Correction.
- Rental property registration. Entities: Contact, Parcel, Rental
  Registration.
- Several properties per application. Entities: Application Property,
  Parcel, Permit Application.
- Special event permits. Entities: Contact, Permit Application, Special
  Event.
- Standard conditions library. Entities: Condition of Approval, Standard
  Condition.
- Standard corrections library. Entities: Plan Review, Review Comment,
  Standard Correction.
- Stop work orders. Entities: Parcel, Permit, Stop Work Order.
- Floodplain development records. Entities: Elevation Certificate, Flood
  Zone, Parcel, Permit.
- Recurring inspections. Entities: Business, Inspection, Inspection
  Schedule, Inspection Type, Parcel.
- Inspection areas. Entities: Inspection, Inspection Area.
- Outside agency referrals. Entities: Agency Referral, Outside Agency,
  Permit Application.
- Pre-application meetings. Entities: Contact, Parcel, Pre-Application
  Meeting.
- Valuation by building part. Entities: Construction Valuation,
  Construction Valuation Rate, Occupancy Group, Permit Application.
- Abatement and property liens. Entities: Abatement, Code Case, Parcel,
  Property Lien.
- Construction stormwater control. Entities: Erosion Control Plan,
  Inspection, Permit.
- Floodplain reviews. Entities: Flood Zone, Floodplain Review, Parcel,
  Permit.
- Model home plans. Entities: Model Home Plan, Permit Application.
- Outside review and inspection firms. Entities: Inspection, Plan Review,
  Third-Party Firm.
- Public notices. Entities: Contact, Notice Recipient, Planning
  Application, Public Hearing, Public Notice.
- Occupational licensing. Entities: Contact, Occupational License,
  Occupational License Application, Occupational License Type.
- Prepaid accounts. Entities: Contact, Fee, Prepaid Account, Prepaid
  Account Entry.
- Appeals. Entities: Appeal, Contact.
- License suspensions and revocations. Entities: Business License, License
  Action.
- Pet licensing. Entities: Contact, Pet, Pet License.
- Public comments. Entities: Contact, Planning Application, Public
  Comment.
- Staff time charged to applicants. Entities: Employee, Fee, Permit
  Application, Time Entry.
- Continuing education. Entities: Contact, Continuing Education Record,
  Occupational License.
- License exams. Entities: Contact, Exam Result, Occupational License
  Application, Occupational License Type.

**Related domains:**

These are separate systems next to this one, not part of this module, each
with the entities it shares with this playbook. A shared entity may already
exist on the instance, also under another name: look for it first and link
to it.

- Finance and accounting (Contact, Department, Employee)
- GIS and land records (Address, Parcel, Zoning District)
- Property assessment and tax (Address, Parcel, Zoning District)
- Municipal court (Contact)
- Citizen service requests (Address, Contact, Department, Parcel)
- Public meeting management (Hearing Body)
- Business tax collection (Parcel)
- Public works asset management (Employee, Parcel)
- Public records requests (Hearing Body)
- Environmental Health

Similar products: Accela Civic Platform, Cloudpermit, OpenGov Permitting &
Licensing, Tyler Enterprise Permitting & Licensing, SmartGov, Citizenserve,
CentralSquare Community Development, GovPilot, iWorQ.

**Notes (modeling facts the build applies):**

- Fee belongs to the application, license or renewal it is charged for, not
  only to a permit application.
- Permit Application and Planning Application record the date the applicant
  was told the application is incomplete and the reason for a denial
  (wireless facility siting rules).
- Business License Application records the eligibility status of an
  applicant who is an individual (public benefits law).
- Permit records the flood zone and the lowest floor elevation of a building
  in a flood hazard area (flood insurance program rules).
- Permit Application records the workers' compensation proof or exemption
  (state building permit law, such as California's).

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
   Fees based on construction value, Business activity codes, Conditions of
   approval, Fixture-based fees, Holds and 39 more. Just ask if you want to
   see the full list." This is information, not a question.

   If the user chooses the common setup, or gives no preference, include the
   core features and the common features (Certificates of occupancy, Code
   enforcement cases, Contractor registration, Planning and zoning
   applications, Business licensing, Required inspections by permit type,
   Standard reviews by permit type, Zoning checks), and apply any feature
   choices already named in the request. Also available features (Addresses
   and units per parcel, Violation notices, Complaints, Payments across
   several fees, Fee invoices, License renewals, Plan corrections and
   resubmittals, Required documents checklist) are included only when the
   request or questionnaire chooses them.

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
