# Eval set: user stories

Unlabeled stories for testing the requirements reviewer. The expected verdicts live in `answer-key.md` — never give that file to the reviewer.

### E-01 Client holdings view
**As a** relationship manager, **I want** to see a client's product holdings for the last 12 months on one screen, **so that** I can prepare for a review meeting in under 15 minutes.
- **Given** I am the assigned RM for the client **When** I open the client page **Then** holdings for the last 12 months are shown grouped by product, with balances as of the prior business day's close
- **Given** the client holds nothing in a product category **When** the page loads **Then** that category shows "No holdings"
- **Given** I am not assigned to the client **When** I open the client page **Then** I see "You don't have access to this client" and the attempt is written to the access log

### E-02 Dashboard speed
**As a** user, **I want** the dashboard to load fast, **so that** I have a good experience.
- The dashboard is fast and intuitive.

### E-03 Damage photo upload
**As a** claims adjuster, **I want** to upload photos of vehicle damage from my phone, **so that** I can close inspections on site instead of returning to the office.

### E-04 Invoice matching
**As an** accounts payable clerk, **I want** invoices matched to purchase orders automatically, **so that** I spend less time on manual reconciliation.
- **Given** an invoice whose PO number, amount and vendor match an open PO **When** the invoice is ingested **Then** it is marked "Matched" and moved to the approval queue

### E-05 Weekly sales report
**As a** store manager, **I want** to view weekly sales by department, export the report to Excel, and schedule it to be emailed to my regional director every Monday, **so that** I can spot underperforming departments early and keep my director informed.
- **Given** a completed sales week **When** I open the report **Then** sales by department are shown with week-over-week change in %
- **Given** a department had no sales **When** the report loads **Then** it shows $0 and is flagged
- **Given** I click Export **Then** an .xlsx file downloads within 5 seconds
- **Given** I set a schedule **When** Monday 7:00 local time arrives **Then** the report is emailed to the address I entered

### E-06 AI reply drafts
**As a** support agent, **I want** an AI assistant to draft replies to customer tickets, **so that** I can resolve tickets faster.
- **Given** an open ticket **When** I click "Draft reply" **Then** a draft appears in the reply box within 5 seconds
- **Given** the ticket has no customer message text **When** I view it **Then** "Draft reply" is disabled

### E-07 Trial balance mapping
**As a** due diligence analyst, **I want** the system to map a target company's trial balance accounts to our standard chart of accounts with a confidence level, **so that** I can review mappings in minutes instead of hours.
- **Given** an uploaded trial balance **When** mapping runs **Then** each account shows the proposed standard account, a confidence level (High / Medium / Low) and the source account name and number
- **Given** a mapping has Low confidence **When** results are shown **Then** it is marked "Needs review" and excluded from totals until an analyst confirms it
- **Given** a file that is not .xlsx or .csv **When** I upload it **Then** I see an error listing the supported formats
- **AI behavior:** The model may only propose accounts that exist in the standard chart; it must not create accounts or change balances. Low confidence handling as above. Each mapping shows its source line. Eval: ≥95% agreement with analyst-confirmed mappings on a 500-account test set.

### E-08 Understaffing alert
**As a** nurse scheduler, **I want** to be alerted when a shift drops below minimum staffing, **so that** I can fill the gap before the shift starts.
- **Given** a shift's confirmed staff count drops below the unit minimum **When** the change is saved **Then** a shortage flag is set in the scheduling database
- **Given** the shortage flag is still set 2 hours before shift start **When** that time arrives **Then** the on-call scheduler receives an SMS naming the unit and shift

### E-09 Attribution dashboard
**As a** marketing analyst, **I want** a campaign attribution dashboard, **so that** I have a campaign attribution dashboard.
- **Given** campaigns with tracked conversions **When** I open the dashboard **Then** conversions are attributed by last-touch channel for the selected date range
- **Given** a date range with no conversions **When** I select it **Then** the dashboard shows "No conversions in this period"

### E-10 Missing loan documents
**As a** loan officer, **I want** the application checklist to show which documents are still missing for each applicant, **so that** I can request them in one message instead of several calls.
- **Given** an application with outstanding documents **When** I open the checklist **Then** missing documents are listed by name with a "Request all" button
- **Given** all documents are received **When** I open the checklist **Then** status shows "Complete" and "Request all" is hidden
- **Given** a document was uploaded but can't be read **When** the checklist loads **Then** it shows "Unreadable – re-request" next to that document

### E-11 Patient flow system
**As a** hospital administrator, **I want** a complete patient flow management system covering admissions, bed assignment, transfers, discharge planning and reporting, **so that** we reduce average ED boarding time by 20%.
- **Given** a patient admitted from the ED **When** a bed becomes available **Then** the system assigns the bed and notifies the unit within 1 minute
- **Given** no beds are available **When** an admission is requested **Then** the patient is added to the bed queue and the house supervisor is notified

### E-12 Equipment history
**As a** field technician, **I want** the work order screen to show the customer's equipment history, **so that** I can diagnose repeat faults before arriving.
- **Given** I open a work order **When** the screen loads **Then** the equipment history is displayed in a user-friendly format
- **Given** there is no history **When** the screen loads **Then** an appropriate message is shown

### E-13 Supplier delivery performance
**As a** procurement manager, **I want** to see each supplier's on-time delivery rate for the last 6 months in a dropdown-filterable table, **so that** I can shortlist suppliers for quarterly business reviews.
- **Given** a supplier with at least one delivery in the last 6 months **When** the table loads **Then** the on-time rate is shown as on-time deliveries ÷ total deliveries, as a percentage to one decimal
- **Given** a supplier with no deliveries in the period **When** the table loads **Then** it shows "No deliveries in period" and is excluded from sorting
- **Given** I filter by category **When** I select one **Then** only suppliers in that category are shown, within 2 seconds
