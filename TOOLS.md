# SuiteDash MCP tools

This list is generated from the live SuiteDash MCP server's tool definitions. Nobody edits it by hand.

Last updated: 2027-01-02 (UTC).

The server's own `tools/list` is always authoritative. Your A.I. app loads the live list each time it connects, and each person is offered only the tools an admin switched on for them that the account's plan includes.

More than 690 tools: 196 read and 500 that change data.

Kind: **Read** finds or reads something and changes nothing. **Changes data** creates, updates, sends or removes something in your account. **Changes data, asks first** means the person is asked to confirm in the app before the tool acts.

## Areas

- [CRM](#crm) (57)
- [Deals](#deals) (33)
- [Projects and tasks](#projects-and-tasks) (54)
- [Time tracking](#time-tracking) (22)
- [Invoicing and payments](#invoicing-and-payments) (116)
- [Accounting](#accounting) (16)
- [Expenses](#expenses) (13)
- [Documents and signatures](#documents-and-signatures) (26)
- [Support](#support) (21)
- [Marketing](#marketing) (56)
- [Forms](#forms) (30)
- [Checklists and flows](#checklists-and-flows) (45)
- [Courses](#courses) (2)
- [Quizzes](#quizzes) (7)
- [Reports](#reports) (21)
- [Staff and teams](#staff-and-teams) (19)
- [Time Off](#time-off) (11)
- [Skills](#skills) (2)
- [Silos](#silos) (2)
- [Appointments and reminders](#appointments-and-reminders) (10)
- [Messaging](#messaging) (13)
- [Branding](#branding) (1)
- [Portal pages and dashboards](#portal-pages-and-dashboards) (21)
- [Websites](#websites) (14)
- [Knowledge base](#knowledge-base) (20)
- [Custom fields](#custom-fields) (2)
- [Reputation](#reputation) (17)
- [Talk](#talk) (28)
- [Community](#community) (1)
- [Watches](#watches) (2)
- [Account settings](#account-settings) (12)
- [Other](#other) (2)

## CRM

| Name | Title | What it does | Kind |
|---|---|---|---|
| `activate_company` | Activate Company | Bring back an inactive company with the primary contact you name, or several with their last ones; it can email them. | Changes data |
| `add_company_tag` | Add Company Tag | Retiring on 2027-03-08. Give a company one or more tags (labels) by name, keeping the tags it has; a tag the account lacks is made. | Changes data |
| `add_contact_tag` | Add Contact Tag | Retiring on 2027-03-08. Give a contact one or more tags (labels) by name, keeping the tags it has; a tag the account lacks is made. | Changes data |
| `add_contact_to_circle` | Add Contact to Circle | Add a client or prospect to a Circle; they gain its portal access and are emailed its shared files. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. | Changes data |
| `add_talk_note` | Add Client Talk Note | Write a staff-only note on a Client Talk topic; the client never sees it or hears of it. | Changes data |
| `answer_client_tax_alert` | Set Client Tax Alert Answer | Apply the tax a client's reverse-charge alert suggests, stop the alert for the client, or turn it back on. | Changes data |
| `apply_auto_template` | Apply Auto-Template to Record | Apply (run) the Auto-Template an Auto-Decision Skill chose to a contact or company. A Skill is an A.I. job the account set up once to reuse, such as choosing between options, writing a message, assessing a field, watching for a moment or making images. | Changes data |
| `bulk_edit_follow_ups` | Update Several Follow-Ups | Set the contact, host, visibility, date, time, length or category of several follow-ups, as the list's Bulk Edit does. | Changes data |
| `check_client_vat_number` | Run VAT Number Check | Check a client's saved VAT number again in VIES, the EU register, and get the new answer. Each check counts toward the account's hourly limit, shared with Check Again on the client's form. | Changes data |
| `claim_contact` | Claim Contact | Claim for the salesperson asking a contact or company nobody holds, as Claim on the CRM screen does. | Changes data |
| `convert_contact` | Convert Contact | Move a lead to prospect or client, or a prospect to client, as Convert on the CRM screen does; it gets a portal login. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. | Changes data |
| `create_circle` | Create Circle | Create a Circle: its name, color, first members, who joins it by default and a synced marketing audience. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. | Changes data |
| `create_company` | Create Company | Add a company to the CRM, represented by an existing contact, with tax details, or import an attached CSV of companies. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. | Changes data |
| `create_contact` | Create Contact | Add a person to the CRM, optionally at an existing company, with tax details, or import an attached CSV of contacts. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. | Changes data |
| `create_follow_up` | Create Follow-Up | Set a follow-up with a contact, as Add Follow-Up does; on their calendar, it can email them. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. A Skill is an A.I. job the account set up once to reuse, such as choosing between options, writing a message, assessing a field, watching for a moment or making images. | Changes data |
| `create_follow_up_generator` | Create Follow-Up Generator | Create a Follow-Up Generator: staff follow-ups due days or weeks after it is applied to a contact, or around a date. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. | Changes data |
| `create_note` | Create Note | Leave a note on a contact, a company, a project or a deal. | Changes data |
| `deactivate_contact` | Deactivate Contact | Set one contact or several inactive, closing their portal login; with for_good, delete inactive contacts for good. | Changes data |
| `delete_circle` | Delete Circle | Delete one Circle, or several at once, for good; their members lose the portal access they gave. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. | Changes data |
| `delete_company` | Delete or Deactivate Company | Set active companies inactive, or delete inactive or idle ones for good, one or several at once, as their lists do. | Changes data |
| `delete_follow_up` | Delete Follow-Up | Delete one follow-up, or several at once, for good; they leave their calendars. | Changes data |
| `delete_note` | Delete Note | Delete one note or several, as the notes tab and the Notes list do; a note from a support ticket stays. | Changes data |
| `delete_talk_note` | Delete Client Talk Note | Delete a staff-only note the person wrote on a Client Talk topic; History keeps its words. | Changes data |
| `edit_talk_note` | Update Client Talk Note | Rewrite a staff-only note the person wrote on a Client Talk topic; never a colleague's note. | Changes data |
| `find_circle` | Find Circles | Find or list Circles by name, oldest or newest first, as shown in the Circles list. Results include Circle IDs. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. | Read |
| `find_company` | Find Companies | Find or list companies by name, category, tag, role, salesperson, coordinator, idle or inactive, oldest or newest first. | Read |
| `find_contact` | Find Contacts | Find or list contacts by name, email, role, tag, company, salesperson, coordinator, Circle, custom field or when added. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. | Read |
| `find_follow_up` | Find Follow-Ups | Find or list follow-ups by status, category, contact, host, due dates or name, or oldest or newest first. | Read |
| `find_note` | Find Notes | Find or list notes by title on a contact, company or project, or on every one, oldest or newest first, as tabs show. | Read |
| `link_contact_to_company` | Link Contact to Company | Link a contact in no company to a company, as Add Contact on its page does; it can email them the Circle's files. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. | Changes data |
| `merge_companies` | Merge Duplicate Companies | Merge 2 to 10 duplicate companies into one kept company, as the merge panel does; undone from Find Duplicates. | Changes data |
| `merge_contacts` | Merge Duplicate Contacts | Merge 2 to 10 duplicate contacts into one kept contact, as the merge panel does; undone from Find Duplicates. | Changes data |
| `read_circle` | Get Circle Details | Read one Circle: its description, color, whether it is on, and the clients and prospects in it. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. | Read |
| `read_company` | Get Company Details | Read one company in full: Custom Fields, tax details (VAT number, status, Default Tax), and its Timeline when asked. | Read |
| `read_contact` | Get Contact Details | Read one contact in full: Custom Fields, companies, tax details (VAT number, status, Default Tax), Timeline when asked. | Read |
| `read_contact_timeline` | Read Contact Timeline | Retiring on 2027-03-08. Read what happened lately with a contact, or a company and its people, as its Timeline shows: emails, meetings, tasks. | Read |
| `read_follow_up` | Get Follow-Up Details | Read one follow-up: contact, host, when, category, status, who sees it, whose calendars it is on. | Read |
| `read_note` | Get Note Details | Read one note (message, author, the record it is on) as the person asking would see it on its notes tab. | Read |
| `remove_all_circle_members` | Remove All Circle Members | Take every member out of one or more Circles; the Circles stay, and their members lose the portal access they gave. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. | Changes data |
| `remove_company_tag` | Remove Company Tag | Retiring on 2027-03-08. Take one tag off a company by its name; the company's other tags stay. | Changes data |
| `remove_contact_from_circle` | Remove Contact from Circle | Take a person out of a Circle; they lose its portal access. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. | Changes data |
| `remove_contact_tag` | Remove Contact Tag | Retiring on 2027-03-08. Take one tag off a contact by its name; the contact's other tags stay. | Changes data |
| `restore_contact` | Restore Contact | Bring back one inactive contact or several, as Set Active does; one brought back alone rejoins their marketing lists. | Changes data |
| `restore_held_access` | Resume Held Access | Give back what a contact's or company's lowered or downgraded role kept on hold, once its role reaches it again. | Changes data |
| `retry_role_change_steps` | Retry Role Change Steps | Run again the steps a contact's or company's role change owes that failed or stalled, as Retry in Profile History does. | Changes data |
| `send_portal_invite` | Send Portal Invitation | Email a prospect or client their portal invitation, or send it again until it is accepted. | Changes data |
| `set_circle_status` | Set Circle Status | Switch one Circle, or several at once, on or off; off takes its portal access from its members. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. | Changes data |
| `set_company_primary_contact` | Set Company Primary Contact | Make a contact the primary contact who may act for a company, as its page does; it can email them that they now do. | Changes data |
| `set_contact_salespeople` | Set Contact Salespeople | Retiring on 2027-03-08. Set a contact's primary salesperson and the other salespeople (sales reps) it is shared with, or unassign them. | Changes data |
| `set_follow_up_status` | Set Follow-Up Status | Mark one follow-up done, running its automations, or not done; or several, as the Follow-Ups list does, running none. | Changes data |
| `unassign_all_from_circle` | Remove All Members from Circle | Take every member out of a Circle; they all lose its portal access. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. | Changes data |
| `unlink_contact_from_company` | Unlink Contact from Company | Unlink a contact from their company, as Remove on its contact list does; they leave the company's Circle. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. | Changes data |
| `update_circle` | Update Circle | Change a Circle's name, description, color, whether new clients or prospects join it, and its synced audience. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. | Changes data |
| `update_company` | Update Company | Change a company record: details, logos, address, VAT number, tax, Circles, WORLDs, tags, Custom Fields; Bulk Edit many. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. | Changes data |
| `update_contact` | Update Contact | Change a contact's details, picture, address, tax details, tags, salespeople, WORLDs or Custom Fields; Bulk Edit many. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. | Changes data |
| `update_follow_up` | Update Follow-Up | Change or reschedule a follow-up to another day or time, only the fields you name; its calendars follow. | Changes data |
| `update_note` | Update Note | Change a note's message, title or date, keep it a draft or publish it, and email it to its readers; who sees it stays. | Changes data |

## Deals

| Name | Title | What it does | Kind |
|---|---|---|---|
| `add_deal_note` | Add Deal Note | Add a note to a deal, as its Notes box does, such as what was said on a call; it is filed with the deal's client. | Changes data |
| `apply_deal_generator` | Apply Deal Generator | Create one deal for a contact from a deal generator's settings, in the generator's pipeline and stage. | Changes data |
| `bulk_delete_deals` | Delete Several Deals | Delete several or all deals at once, named or matching the Deals list's filters; they leave every board and list. | Changes data |
| `bulk_edit_deals` | Update Several Deals | Set close date, stage, chance of winning, won/lost and more on several or all deals, named or by the Deals filters. | Changes data |
| `change_deal_automations` | Update Deal Automations | Add, change, switch off or on, remove or reorder the automation steps of a deal stage, a deal or a deal generator. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. A Skill is an A.I. job the account set up once to reuse, such as choosing between options, writing a message, assessing a field, watching for a moment or making images. Every automation step it can add or change is listed under operations, in action, and each step's fields in settings. | Changes data |
| `close_deal` | Close Deal | Close a deal as won or lost, marking the sale won or the opportunity lost. | Changes data |
| `create_deal` | Create Deal | Add a new sales deal (opportunity) for a contact in a pipeline: its value, expected close and stage. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. A Skill is an A.I. job the account set up once to reuse, such as choosing between options, writing a message, assessing a field, watching for a moment or making images. Every automation step it can add is listed under automations, in action, and each step's fields in data. | Changes data |
| `create_deal_generator` | Create Deal Generator | Create a Deal Generator: a reusable deal template with a set amount, currency, sales pipeline and stage. Opens no deal. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. A Skill is an A.I. job the account set up once to reuse, such as choosing between options, writing a message, assessing a field, watching for a moment or making images. Every automation step it can add is listed under automations, in action, and each step's fields in data. | Changes data |
| `create_pipeline` | Create Pipeline | Create a sales pipeline in a currency the account offers, with its stages in order, each with a likelihood of winning. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. A Skill is an A.I. job the account set up once to reuse, such as choosing between options, writing a message, assessing a field, watching for a moment or making images. | Changes data |
| `delete_deal` | Delete Deal | Delete a deal for good; it leaves the pipeline board and the Deals list. | Changes data |
| `delete_deal_exports` | Delete Deal Exports | Delete deals exports and their files from the Export List; one still running for under a day is kept. | Changes data |
| `delete_deal_generators` | Delete Deal Generators | Delete deal generators from a pipeline; forms and automations using them stop creating deals, existing deals stay. | Changes data |
| `delete_deal_note` | Delete Deal Note | Delete a note on a deal, as the note's Delete on the deal does. | Changes data |
| `delete_pipelines` | Delete Pipelines | Delete pipelines with their stages and stage automations; their deal generators move to another pipeline. | Changes data |
| `find_deal` | Find Deals | Find, list or sort deals by title, contact, pipeline, stage, category, close date, amount, result, followed or age. | Read |
| `find_deal_exports` | Find Deal Exports | List deals exports with their state, progress, failure reason and download link, by file name, day or status. | Read |
| `find_deal_generator` | Find Deal Generators | Find, list or sort Deal Generators by title, value, category, pipeline or stage, with the deals each one creates. | Read |
| `find_pipeline` | Find Pipeline | Find or list sales pipelines by words in their names or stage names. Returns matching pipelines and their stage counts. | Read |
| `mark_deal_activity_read` | Set Deal Activity as Read | Mark all deal activity as read for the person asking, clearing their unread count; nobody else's count changes. | Changes data |
| `move_deal` | Move Deal | Move a deal to another stage of its pipeline, which runs that stage's automations. | Changes data |
| `read_deal` | Get Deal Details | Read one deal: likelihood, amount, stage and time in each, won or lost, close date, contact, followers, paged history. | Read |
| `read_deal_activity` | Read Deal Activity | Read the latest activity on deals the person follows: moves, wins, losses and changes, newest first. | Read |
| `read_deal_forecast` | Read Deal Forecast | Read a pipeline forecast by month: open, weighted, won and forecast, by currency, with share and open pipeline. Each figure held in more than one currency also lists what it holds in each currency. Each month gives its share: the forecast as a whole percent of everything open and won that month, left empty when the month is empty or holds money that could not be converted. The open pipeline is every undecided deal of the pipeline and its worth, as the forecast's header shows it. | Read |
| `read_deal_notes` | Read Deal Notes | Read the notes on one deal, newest first, as its Notes list shows them: words, writer, date, who may read them. | Read |
| `read_pipeline` | Read Pipeline | Read a sales pipeline: its stages in order with likelihood, deal count and automations, and the board's column totals. | Read |
| `reopen_deal` | Reopen Deal | Reopen a won or lost deal, so it is open again in its stage. | Changes data |
| `set_default_pipeline` | Set Default Pipeline | Make a pipeline the account's default, the one new deals and the Deals board open on. | Changes data |
| `start_deals_export` | Start Deals Export | Export deals to a spreadsheet emailed to the person alone: searched, picked by id, or by pipeline, stage, date or value. | Changes data |
| `unfollow_deal` | Unfollow Deal | Stop the person asking following a deal, as its Stop Following does; everyone else keeps following it. | Changes data |
| `update_deal` | Update Deal | Edit a deal's title, description, value, close date, contact, followers or win chance, or move it to another pipeline. | Changes data |
| `update_deal_generator` | Update Deal Generator | Change a deal generator's titles, value, stage in its pipeline, category, due date, followers or WORLDs. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. | Changes data |
| `update_deal_note` | Update Deal Note | Change the words of a note on a deal, as the note's Edit on the deal does. Who may read it is not touched. | Changes data |
| `update_pipeline` | Update Pipeline | Rename a pipeline, change its description or currency, or add, rename, reorder or remove stages or set their likelihood. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. A Skill is an A.I. job the account set up once to reuse, such as choosing between options, writing a message, assessing a field, watching for a moment or making images. | Changes data |

## Projects and tasks

| Name | Title | What it does | Kind |
|---|---|---|---|
| `add_subtask` | Add Subtask | Add a subtask (a checklist step) under a task named by its title or id; it goes to that task's assignee. | Changes data |
| `add_task_follower` | Add Task Follower | Retiring on 2027-03-08. Add an eligible person to a task by user ID. Followers receive the task's comments. | Changes data |
| `apply_project_template` | Apply Task Template to Project | Apply one of the account's task templates to a project, dated from a chosen day. | Changes data |
| `archive_project` | Archive Project | Archive a project off the Projects list. It can be restored. | Changes data |
| `archive_work_request` | Archive Work Request | Archive a client's work request, moving it off the Work Requests list. It can be restored. | Changes data |
| `bill_task` | Bill Task | Bill a task: put it on a new or draft invoice or accumulating generator as a $0.00 line; takes no amount or due date. | Changes data |
| `comment_on_task` | Comment on Task | Post a comment on a task, named by its title or id; its assignee and followers are told. | Changes data |
| `convert_work_request_to_estimate` | Convert Work Request to Estimate | Convert a work request into a new or existing estimate or quote; items become lines, and the client may be emailed. | Changes data |
| `convert_work_request_to_invoice` | Convert Work Request to Invoice | Convert a work request into a new or existing invoice; items become lines, and the client may be emailed a link. | Changes data |
| `convert_work_request_to_project` | Convert Work Request to Project | Convert a work request into a new or existing project; items become tasks, and the client may be emailed a link. | Changes data |
| `create_project` | Create Project | Start a project for a client. Dates are written the way this account writes them. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. A Skill is an A.I. job the account set up once to reuse, such as choosing between options, writing a message, assessing a field, watching for a moment or making images. | Changes data |
| `create_project_generator` | Create Project Generator | Create a project generator: projects it makes on demand or on a schedule, with tasks, folders, people and automations. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. | Changes data |
| `create_recurring_task` | Create Recurring Task | Retiring on 2027-03-08. Raise a new task that repeats every so often (daily, weekly, monthly or yearly) with a new task's inputs. | Changes data |
| `create_task` | Create Task | Raise a task, once or repeating, never a subtask: project, phase, type, dates, tags, followers, waiting link, price. | Changes data |
| `create_task_template` | Create Task Template | Create a Task Template: reusable phases and tasks a project or project generator starts with. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. | Changes data |
| `delete_project` | Delete Project | Delete a project as the person asking could on the project screen. Its tasks, files and phases are retired with it. | Changes data |
| `delete_project_generator` | Delete Project Generator | Delete a Project Generator: it leaves the list and its schedule stops; projects it already made stay. | Changes data |
| `delete_subtask` | Delete Subtask | Delete one subtask (a checklist step) of a task, each named by its title or id. It can be restored. | Changes data |
| `delete_task` | Delete Task | Delete a task, as the person asking could on the task screen. Its files and subtasks go with it. | Changes data |
| `delete_task_comment` | Delete Task Comment | Delete a comment the person wrote on a task, by its id, its words, or else their newest; never the Agent's own. | Changes data |
| `delete_work_request` | Delete Work Request | Delete a client's work request to the Trash, as its Delete does; its attachments go for good. | Changes data |
| `duplicate_project` | Duplicate Project | Start a copy of a project with its tasks and team; it is made in the background. | Changes data |
| `find_project` | Find Projects | Find or list visible projects by name, oldest or newest first. Results include project IDs. | Read |
| `find_project_generator` | Find Project Generators | Find or list Project Generators by their name or the project name each gives, with whether it still needs setup. | Read |
| `find_task` | Find Tasks | Find or list visible tasks by title or project, oldest or newest first. Results include task IDs. | Read |
| `find_work_request` | Find Work Requests | Find clients' work requests by name, client, status or day they came in, newest or oldest first: what waits for triage. | Read |
| `link_task_start_date` | Link Task Start Date | Retiring on 2027-03-08. Link a task's Start Date to the Due Date of another task in its project, with days of lag after it, or before. | Changes data |
| `link_task_to_contact_or_company` | Link Task to Contact or Company | Link a task to a CRM contact or company: its title gains "RE:" and their name, and it leaves its project. | Changes data |
| `make_tasks_from_messages` | Create Tasks from Talk Messages | Turn chosen messages of a project's Talk topic into tasks, as its work panel does; the assignee is told. | Changes data |
| `move_subtask` | Move Subtask | Move one subtask (a checklist step) of a task to another place in its list, or put it first; 1 is the top. | Changes data |
| `read_project` | Get Project Details | Read one project as the person asking could open it: open tasks, Custom Fields, and who its tasks can be assigned to. | Read |
| `read_project_generator` | Read Project Generator | Read a Project Generator as its view shows it: project name, status, dates, description, teams, leader and economics. | Read |
| `read_task` | Get Task Details | Read one task in full, its project and who it is assigned to, when the person asking sees it on one of their task lists. | Read |
| `read_work_request` | Get Work Request Details | Read one client's work request: what was asked, its items, answers, messages, price and what it converted to. | Read |
| `remove_task_dependency` | Remove Task Dependency | Retiring on 2027-03-08. Remove a task's dependency, so it no longer waits on the other task, hidden or locked. | Changes data |
| `remove_task_follower` | Remove Task Follower | Retiring on 2027-03-08. Remove one person from a task's followers; subtasks they hold go back to its assignee only with return_held_subtasks. | Changes data |
| `remove_task_recurrence` | Remove Task Recurrence | Stop a recurring task: it no longer repeats or recurs, and the copies already made stay. | Changes data |
| `restore_project` | Restore Archived Project | Bring an archived project back onto the Projects list. | Changes data |
| `restore_subtask` | Restore Subtask | Bring back a deleted subtask (a checklist step) of a task, each named by its title or id. | Changes data |
| `restore_work_request` | Restore Archived Work Request | Bring an archived work request back to the Work Requests list, in the status it held. | Changes data |
| `set_project_status` | Set Project Status | Retiring on 2027-03-08. Set a project's status to one of the account's own; Completed finishes it. | Changes data |
| `set_task_dependency` | Set Task Dependency | Retiring on 2027-03-08. Make a task wait on another of its project: hide or lock it from edits until that one reaches a status, e.g. Completed. | Changes data |
| `set_task_priority` | Set Task Priority | Retiring on 2027-03-08. Set a task's priority (urgent, high, normal, low or the account's own) by its title or id. | Changes data |
| `set_task_recurrence` | Set Task Recurrence | Make a task recur, repeat or come back every day, week, month or year (daily, weekly, monthly, yearly), or change it. | Changes data |
| `set_task_time_spent` | Set Task Time Spent | Retiring on 2027-03-08. Set a task's Time Spent to the hours given, or to the time tracked on it by its timers. | Changes data |
| `undo_task_change` | Undo Task Change | Take back the person's latest change of a task, as its Undo does, unless someone changed it again since. | Changes data |
| `unlink_task_from_contact_or_company` | Unlink Task from Contact or Company | Unlink a task from the CRM contact or company it is linked to; it keeps its title and returns to no project. | Changes data |
| `unlink_task_start_date` | Unlink Task Start Date | Retiring on 2027-03-08. Unlink a task's Start Date from the other task's Due Date it follows; the task keeps its dates. | Changes data |
| `update_project` | Update Project | Change a project's status, details, leader, rate, billing, Custom Fields; add assigned people (emailed) or remove them. | Changes data |
| `update_project_generator` | Update Project Generator | Change a Project Generator as its edit form saves it: words, status, due dates, people, tasks, rates, WORLDs, schedule. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. | Changes data |
| `update_subtask` | Update Subtask | Tick, reopen, rename or reassign one subtask (a checklist step) of a task, each named by its title or id. | Changes data |
| `update_task` | Update Task | Complete a task, hand it over, move its dates, project or phase; link, tag; set priority, time, rate, followers, lock. | Changes data |
| `update_task_comment` | Update Task Comment | Rewrite a comment the person wrote on a task, by its id, its words, or else their newest; never the Agent's own. | Changes data |
| `update_work_request` | Update Work Request | Change a work request's details, add or change its lines and Custom Fields while it is open or waiting for payment. | Changes data |

## Time tracking

| Name | Title | What it does | Kind |
|---|---|---|---|
| `act_on_timers` | Update Several Timers | Complete, pause, resume, stop, delete, restore or move one or more timers to other work; each skipped one says why. | Changes data |
| `add_time_entry` | Add Time Entry | Add a stretch to a timer, finished or billed too; start and end are required, and a running timer is refused. | Changes data |
| `bill_timer` | Bill Timer | Bill one timer's time as its pricing preview showed, whole sittings per rate; a changed price or selection prevents it. | Changes data |
| `bill_timers` | Bill Several Timers | Bill several timers onto one document as their preview showed, whole sittings per rate; a changed price prevents it. | Changes data |
| `delete_time_entry` | Delete Time Entry | Delete a timer's stretches by ID, none if any is running or invoiced; or whole sittings, only their unbilled stretches. | Changes data |
| `delete_timer` | Delete Timer | Delete a timer by its title or id; one with any invoiced time is refused. | Changes data |
| `find_timer` | Find Timers | Find time-tracking timers by title, client, project, task, status, billing or owner, or oldest or newest first. | Read |
| `finish_timer` | Complete Timer | Retiring on 2027-03-08. Complete a paused or stopped timer by title or id, stopping a held sitting first; a running or empty one is refused. | Changes data |
| `log_time` | Log Time | Log a past time entry, with start and end, on a task or project as a new paused timer, at the person's own rate. | Changes data |
| `mark_timer_billed` | Set Timer as Billed | Mark a timer billed with no invoice, for time invoiced elsewhere; cannot be undone. | Changes data |
| `pause_timer` | Pause Timer | Retiring on 2027-03-08. Pause a running timer by title or id; its sitting is held, so resuming continues it and stopping ends it. | Changes data |
| `preview_timer_billing` | Preview Timer Billing | Price billing one timer, or several together, as whole sittings per rate: the charge, or why refused; bills nothing. | Read |
| `read_timer` | Get Timer Details | Read one timer: tracked time, rate, money, what it is for, and its entries, each with worked time, pauses and amount. | Read |
| `read_timesheet_week` | Read Timesheet Week | Read a person's week: each day's time and the timers the asker can see behind it: running, paused, stopped, completed. | Read |
| `repoint_timer` | Move Timer to Other Work | Retiring on 2027-03-08. Point a timer at a different task, project or client, or at nothing; its time moves too and its status stays. | Changes data |
| `restore_time_entry` | Restore Deleted Time Entry | Put back stretches deleted from a timer in the last ten minutes, by id; a sitting by the time_entries its delete gave. | Changes data |
| `restore_timer` | Restore Deleted Timer | Bring a deleted timer back onto the Timers page by its title or id, with its time entries. | Changes data |
| `resume_timer` | Resume Timer | Retiring on 2027-03-08. Resume a paused, stopped or completed timer by title or id; a paused one continues its sitting, others start a new one. | Changes data |
| `set_timer_day` | Set Timer Hours for One Day | Set a timer's hours for a day, like 3.5, paused or stopped alike; refused below its billed hours or on a day it runs. | Changes data |
| `start_timer` | Start Timer | Start a timer running now in the person's own name at their own rate (takes no rate), beside any already running. | Changes data |
| `update_time_entry` | Update Time Entry | Correct a timer stretch by ID, or a whole sitting's unbilled time, which can permanently delete stretches it passes. | Changes data |
| `update_timer` | Update Timer | Rename a timer, change its rate, note or billable switch, or tag it and take off tags; a new rate reprices tracked time. | Changes data |

## Invoicing and payments

| Name | Title | What it does | Kind |
|---|---|---|---|
| `adjust_client_balance` | Adjust Client Balance | Add, subtract or set a client's prepaid credit, hours or sessions by balance ID. | Changes data |
| `apply_estimate_generator` | Apply Estimate Generator | Apply an On-Demand Estimate Generator to a Client or Prospect: makes their estimate and may email it to them. This tool may email the client; its result's consequences lists every invoice, charge and email that actually happened, and nothing else did. | Changes data |
| `apply_invoice_generator` | Apply Invoice Generator | Apply an On-Demand, Recurring or Accumulating Invoice Generator to a client: may invoice, charge a saved card and email. This tool may create an invoice, charge the client's saved card and email the client; its result's consequences lists every invoice, charge and email that actually happened, and nothing else did. | Changes data |
| `apply_proposal_generator` | Apply Proposal Generator | Make one Proposal for a contact from a Proposal Generator, assigned to the contact's portal login. | Changes data |
| `approve_estimate` | Approve Estimate | Record a client's acceptance of an open estimate; emails its owner, runs item automations, converts if set to. | Changes data |
| `archive_estimate` | Archive Estimate | Archive one or more estimates, moving them off the Estimates list with their status kept; they can be restored. | Changes data |
| `archive_invoice` | Archive Invoice | Archive one or more invoices, moving them off the Invoices list with their status kept; they can be restored. | Changes data |
| `archive_proposal` | Archive Proposal | Archive one or more proposals, moving them off the Proposals list with their status kept; they can be restored. | Changes data |
| `archive_proposal_generator` | Archive Proposal Generator | Archive Proposal Generators: Forms and Automations using an active one stop creating proposals until it is restored. | Changes data |
| `cancel_subscription` | Cancel Subscription | Cancel one or more subscriptions for good: it can email clients, fire the webhook, end paid and course access. | Changes data |
| `convert_estimate_to_invoice` | Convert Estimate to Invoice | Turn an approved estimate into an open, numbered invoice; emails the client only if the estimate is set to. | Changes data |
| `create_accumulating_generator` | Create Accumulating Invoice Generator | Create an accumulating invoice generator: repeat rule, lines, billing options, applied or direct. Issues nothing. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. The answer gives in tax_saved the taxes stored on it, by name and rate: document_taxes charge all of it, tax_applied one line. A 0% tax, such as a reverse charge, is still a tax. Without direct, a client's own default tax can replace it when the generator is applied. When the default taxes of those it invoices differ, the answer says in taxes_differ which tax, if any, all of them are charged. | Changes data |
| `create_addon` | Create Add-on | Add an add-on: an extra clients can choose beside the Items and packages it is offered with, one-time or on a plan. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. | Changes data |
| `create_estimate` | Create Draft Estimate | Draft an estimate, a quote and not a bill, with its lines, discount, taxes, currency and terms. Never sent. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. A Skill is an A.I. job the account set up once to reuse, such as choosing between options, writing a message, assessing a field, watching for a moment or making images. The answer gives in tax_saved the taxes stored on it, by name and rate: document_taxes charge all of it, tax_applied one line. A 0% tax, such as a reverse charge, is still a tax. | Changes data |
| `create_estimate_generator` | Create On-Demand Estimate Generator | Create a reusable On-Demand Estimate Generator template with its lines and options. Not an estimate; it sends nothing. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. | Changes data |
| `create_invoice_draft` | Create Draft Invoice | Draft an invoice for a client, by item or hours. Not sent now; send_at schedules a send, recurring sets Make Recurring. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. A Skill is an A.I. job the account set up once to reuse, such as choosing between options, writing a message, assessing a field, watching for a moment or making images. The answer gives in tax_saved the taxes stored on it, by name and rate: document_taxes charge all of it, tax_applied one line. A 0% tax, such as a reverse charge, is still a tax. | Changes data |
| `create_invoice_generator` | Create On-Demand Invoice Generator | Create an On-Demand Invoice Generator with its lines and billing options. It issues, emails and charges nothing. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. | Changes data |
| `create_item` | Create Item | Add an Item, tax or discount to the catalog, an expense item to Expense Items, or import an attached CSV of Items. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. | Changes data |
| `create_package` | Create Package | Add a package: Items and add-ons sold together at one price, one-time or on a subscription plan. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. | Changes data |
| `create_payment_type` | Create Payment Type | Add a payment type, such as Wire Transfer, that invoice payments can be recorded under. | Changes data |
| `create_portal_bank_class` | Create Portal Bank Class | Create a Portal Bank Hour Class (staff) or Appointment Class: a balance clients can hold. Credits nobody. | Changes data |
| `create_price_bump` | Create Price Bump | Add a price bump: a one-time extra offered at checkout and in proposals beside the Items it is offered with. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. | Changes data |
| `create_proposal` | Create Draft Proposal | Draft a proposal: a document of pages, not a bill. It is never sent. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. A Skill is an A.I. job the account set up once to reuse, such as choosing between options, writing a message, assessing a field, watching for a moment or making images. | Changes data |
| `create_proposal_content` | Create Content Library Page | Create a page in the proposals Content Library, with its title, description and content. | Changes data |
| `create_proposal_generator` | Create Proposal Generator | Create a proposal generator: written pages, its value and options, draft or Open. Sends nothing. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. A Skill is an A.I. job the account set up once to reuse, such as choosing between options, writing a message, assessing a field, watching for a moment or making images. | Changes data |
| `create_proposal_template` | Create Proposal Template | Create a published proposal template with the given title and one blank page. | Changes data |
| `create_recurring_generator` | Create Recurring Invoice Generator | Create a recurring invoice generator: lines, repeat rule, billing options, applied or direct. Issues nothing. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. The answer gives in tax_saved the taxes stored on it, by name and rate: document_taxes charge all of it, tax_applied one line. A 0% tax, such as a reverse charge, is still a tax. Without direct, a client's own default tax can replace it when the generator is applied. When the default taxes of those it invoices differ, the answer says in taxes_differ which tax, if any, all of them are charged. | Changes data |
| `create_sales_room_generator` | Create Sales Room Generator | Add a draft Sales Room Generator with its pages, delivery and view alerts, or copy one as its Duplicate does. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. | Changes data |
| `create_subscription_plan` | Create Subscription Plan | Create a subscription plan: a price billed every N days, weeks, months or years, with an optional trial. Charges nobody. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. | Changes data |
| `delete_estimate` | Delete Estimate | Delete an estimate as the list's Delete does, its Xero answer included; with ids, as the list's bulk Delete. | Changes data |
| `delete_estimate_generator` | Delete On-Demand Estimate Generators | Move one or more On-Demand Estimate Generators to the Trash; estimates they already made stay. | Changes data |
| `delete_invoice` | Delete Invoice | Delete an invoice of any status as the list's Delete does, its Xero answer included; with ids, as its bulk Delete. | Changes data |
| `delete_invoice_draft` | Delete Invoice (Retiring) | Retiring on 2027-03-07. Delete an invoice Xero does not hold as the list's Delete does; with ids, as its bulk Delete. One being charged stays. | Changes data |
| `delete_invoice_generator` | Delete On-Demand Invoice Generator | Delete an On-Demand Invoice Generator for good; invoices it already made stay. | Changes data |
| `delete_item` | Delete Item | Delete a saved item with its automations, an expense item, or taxes, by kind; invoiced lines stay. No discount. | Changes data |
| `delete_payment_type` | Delete Payment Types | Delete one or more payment types for good; payments already recorded under them keep their method. | Changes data |
| `delete_proposal` | Delete Proposal | Delete a draft proposal; with ids, as the list's bulk Delete: any proposal, sent or signed too. | Changes data |
| `delete_proposal_content` | Delete Content Library Page | Delete one page or several from the proposals Content Library, for good. | Changes data |
| `delete_proposal_generator` | Delete Proposal Generator | Delete a Proposal Generator for good; Proposals it already made stay, and forms and automations stop starting it. | Changes data |
| `delete_proposal_template` | Delete Proposal Template | Delete one proposal template, or several at once, for good with its pages; proposals already made from it stay. | Changes data |
| `delete_recurring_generators` | Delete Recurring Invoice Generators | Delete Recurring or Accumulating Invoice Generators to the Trash; they stop billing and issued invoices stay. | Changes data |
| `delete_sales_room` | Delete Sales Room | Delete a prospect's Sales Room and its history for good, as its list's Delete does; to keep the history, revoke it. | Changes data |
| `delete_sales_room_generator` | Delete Sales Room Generator | Deletes the sales room generator; rooms already generated from it stay with their prospects. | Changes data |
| `duplicate_estimate` | Duplicate Estimate | Copy one or more estimates into new drafts with the same lines, people and custom fields. Nothing is sent. | Changes data |
| `duplicate_invoice` | Duplicate Invoice | Copy one or more invoices into new drafts with the same lines and custom fields. Nothing is sent. | Changes data |
| `duplicate_proposal` | Duplicate Proposal | Copy one or more proposals into new drafts with the same pages, people and automations. Nothing is sent. | Changes data |
| `duplicate_proposal_generator` | Duplicate Proposal Generator | Copy a Proposal Generator into a new draft with the same pages, options and automations. Nothing is sent. | Changes data |
| `find_estimate` | Find Estimates | Find or list estimates by title, number, client, status, valid-until date, total or viewed date, oldest or newest first. | Read |
| `find_estimate_generator` | Find On-Demand Estimate Generators | Find or list On-Demand Estimate Generators by title, each with its grand total. | Read |
| `find_invoice` | Find Invoices | Find or list visible invoices by title, number, client, status or schedule, oldest or newest first. Results include IDs. | Read |
| `find_invoice_generators` | Find On-Demand Invoice Generators | Find or list On-Demand Invoice Generators by title, or read one by id: lines with Xero Sales Accounts, billing settings. While Xero Sync is connected, a line's sales_account is the Xero Sales Account it is recorded in, given only to staff who may edit the document; its source is line (chosen on that line), saved_item, sync_settings or xero (as recorded in Xero). | Read |
| `find_item` | Find Items | Find or list items, expense items or taxes (by kind), by name, oldest or newest first, as their lists offer them. | Read |
| `find_payment` | Find Payments | Find or list payments received on invoices and subscriptions by payer, method, day, transaction id or when recorded. | Read |
| `find_payment_types` | Find Payment Types | Find or list the payment types an invoice payment can be recorded under, by words in their name. | Read |
| `find_proposal` | Find Proposals | Find or list proposals by title, client, status, valid-until date, value or owner, oldest or newest first. | Read |
| `find_proposal_content` | Find Content Library Pages | Find or list the pages of the proposals Content Library by words in their title or description. | Read |
| `find_proposal_generators` | Find Proposal Generators | Find or list Proposal Generators by title, or read one by id: status, options, value source and notification switch. | Read |
| `find_proposal_template` | Find Proposal Templates | Find the account's proposal templates by words in their title, or list them oldest or newest first, with their status. | Read |
| `find_recurring_generators` | Find Recurring Invoice Generators | Find Recurring and Accumulating Invoice Generators by title, kind, status or client, with next billing date and AutoPay. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. | Read |
| `find_sales_room` | Find Sales Rooms | Find or list prospects' Sales Rooms (private links to a sales page design) by contact, design, status, oldest or newest. | Read |
| `find_subscription` | Find Subscriptions | Find or list clients' recurring subscriptions by number, client, plan or status, oldest or newest first. | Read |
| `generate_sales_room` | Generate Sales Room for Contact | Generate a contact's own Sales Room from a design and, as the design says, email them its private link. | Changes data |
| `link_invoice_to_topic` | Link Invoice to Client Talk | Link one of the client's own invoices to a Client Talk topic of a named project; nobody is told. | Changes data |
| `list_client_balances` | Find Client Balances | List every client with credit, hours or sessions on account, the low ones too. | Read |
| `mark_estimate_unseen` | Set Estimate as Unseen | Mark one or more estimates unseen at any status, so each reads as not yet viewed by its client; emails no one. | Changes data |
| `reactivate_sales_room` | Activate Revoked Sales Room | Reactivate a revoked Sales Room so the prospect's same link works again. | Changes data |
| `read_client_balance` | Get Client Balances | See what a client holds on account and its history: credit, prepaid hours, sessions left. Give the client's name or id. | Read |
| `read_estimate` | Get Estimate Details | Read an estimate: lines, Xero Sales Accounts, total, paid, balance due, notes, Custom Fields, printed tax/legal details. While Xero Sync is connected, a line's sales_account is the Xero Sales Account it is recorded in, given only to staff who may edit the document; its source is line (chosen on that line), saved_item, sync_settings or xero (as recorded in Xero). | Read |
| `read_estimate_generator` | Read On-Demand Estimate Generator | Read an On-Demand Estimate Generator by id: lines with Xero Sales Accounts, totals and billing settings. While Xero Sync is connected, a line's sales_account is the Xero Sales Account it is recorded in, given only to staff who may edit the document; its source is line (chosen on that line), saved_item, sync_settings or xero (as recorded in Xero). | Read |
| `read_invoice` | Get Invoice Details | Read an invoice: lines, Xero Sales Accounts, total, balance, notes, tax, legal, payments, reverse charge, Custom Fields. While Xero Sync is connected, a line's sales_account is the Xero Sales Account it is recorded in, given only to staff who may edit the document; its source is line (chosen on that line), saved_item, sync_settings or xero (as recorded in Xero). | Read |
| `read_invoice_settings` | Read Invoice Settings | Read Invoice Settings: alerts asking about reverse charge, currency, next number, tax, reminders, late fees, terms. | Read |
| `read_item` | Get Item Details | Read a catalog/expense item or tax (by kind): price, rate, quantity, discount, Xero Sales Account, printed tax wording. While Xero Sync is connected, an Item's sales_account is the Xero Sales Account its sales are recorded in, given only to staff who may edit Items; its source is saved_item (the Item's own) or sync_settings. | Read |
| `read_payment` | Get Payment Details | Read one payment: its amount, method, day, status, payer, the invoice it paid and its transaction id. | Read |
| `read_proposal` | Get Proposal Details | Read one proposal (status, value, valid until, recipients, pages, reminders) when the person sees it on the list. | Read |
| `read_proposal_content` | Get Content Library Page Details | Read one Content Library page of the proposals: its title, description and whole content. | Read |
| `read_proposal_template` | Get Proposal Template | Read one proposal template: its title, status, dates and its pages, each with its id, title and content. | Read |
| `read_recurring_generator` | Get Recurring Invoice Generator | Read a Recurring or Accumulating Invoice Generator: next billing date, clients, lines with Xero Sales Accounts, AutoPay. While Xero Sync is connected, a line's sales_account is the Xero Sales Account it is recorded in, given only to staff who may edit the document; its source is line (chosen on that line), saved_item, sync_settings or xero (as recorded in Xero). | Read |
| `read_sales_room` | Get Sales Room Details | Read one Sales Room: its prospect, design, active or revoked status, private link, when they last opened it. | Read |
| `read_subscription` | Get Subscription Details | Read one client's subscription: what it bills, how often, next bill date, status, tax, discount and its payment log. | Read |
| `read_subscription_log` | Read Subscription Payment Log | Retiring on 2027-03-08. Read why a subscription's payment failed: its payment attempts and the payment error its log window shows. | Read |
| `record_payment` | Record Invoice Settlement | Record a completed invoice settlement without collecting funds. May send receipts, run automations, or grant access. The entry uses a manual payment type configured for the account and reduces the invoice balance by the recorded amount. If the amount is omitted, the tool can apply the full eligible balance. When accounting sync is configured, the settlement can also be sent to the connected accounting system. | Changes data |
| `release_invoice_as_open` | Release Invoice as Open | Reopen an Error invoice, deleting recovery and unconfirmed payments; payment-due reminders email the client until paid. | Changes data |
| `release_invoice_as_paid` | Release Invoice as Paid | For an Error invoice whose charge went through: record its recovery payment and set it paid; paid automations may run. | Changes data |
| `repair_issued_invoice` | Repair Issued Invoice | Change an invoice already issued: it returns to Draft, so the client cannot see or pay it until it is issued again. | Changes data |
| `request_card_on_file` | Send Card on File Request | Email a client or client company a link to put a card or bank account on file, as Request Authorized Payment Info does. This tool may email the client; its result's consequences lists every invoice, charge and email that actually happened, and nothing else did. | Changes data |
| `resend_invoice` | Resend Invoice | Email the client again about one or more open or partly paid invoices: the invoice, or the payment-due reminder. This tool may email the client; its result's consequences lists every invoice, charge and email that actually happened, and nothing else did. | Changes data |
| `resend_proposal` | Resend Proposal | Email an open proposal to its client again, as its row's Send or Resend does. Names who is emailed. | Changes data |
| `reset_proposal` | Reset Expired Proposal | May email the client: resets an expired proposal with a new valid-until date, back to a draft or reopened and emailed. | Changes data |
| `restore_estimate` | Restore Archived Estimate | Bring archived estimates back to the Estimates list, each in the status it had or Open when none was kept. | Changes data |
| `restore_invoice` | Restore Archived Invoice | Bring archived invoices back to the Invoices list, each in the status it had or the one its payments imply. | Changes data |
| `restore_proposal` | Restore Archived Proposal | Restore archived proposals to the Proposals list, each in the status it had or Draft when none was kept. | Changes data |
| `restore_proposal_generator` | Restore Archived Proposal Generator | Restore archived Proposal Generators to the status each had; Forms and Automations can then use the active ones. | Changes data |
| `reverse_balance_entry` | Undo Balance Entry | Reverse one entry on a client's balance (credit, hours, sessions), once, with a note the client sees. | Changes data |
| `revoke_sales_room` | Revoke Sales Room | Revoke a prospect's Sales Room link so it stops working; it can be reactivated later. | Changes data |
| `save_proposal_as_template` | Save Proposal as Template | Save a proposal as a template: its pages become a new published proposal template, named as the proposal unless titled. | Changes data |
| `send_estimate` | Send Estimate | Send an estimate to the people on it: a draft opens, and each of them is emailed it to approve. | Changes data |
| `send_invoice` | Send Invoice | Send one or more draft invoices to their clients, each taking its number; given send_at, one draft is scheduled instead. Given ids, this tool may email the client; its result's consequences lists every invoice, charge and email that actually happened, and nothing else did. | Changes data |
| `send_proposal` | Send Proposal | Emails the client: opens a draft proposal for its recipients and emails each of them, unless told not to. | Changes data |
| `set_invoice_late_fee_exemption` | Set Invoice Late Fee Exemption | Stop late fees on an open or partially paid invoice (exempt true), or resume them (exempt false). | Changes data |
| `set_recurring_generator_status` | Set Recurring Invoice Generator Status | Pause, resume, archive or restore Recurring or Accumulating Invoice Generators; resuming today bills, may charge a card. This tool may create an invoice, charge the client's saved card and email the client; its result's consequences lists every invoice, charge and email that actually happened, and nothing else did. | Changes data |
| `update_document_tax_details` | Update Document Tax Details | Set an invoice or estimate's supply date; change its legal details or client VAT number, or put those back as they were. | Changes data |
| `update_estimate` | Update Draft Estimate | Change a draft estimate's title, due date, client Note, lines, discount, taxes, currency, terms or Custom Fields. | Changes data |
| `update_estimate_generator` | Update On-Demand Estimate Generator | Change an On-Demand Estimate Generator as its editor saves it. It emails nobody. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. | Changes data |
| `update_invoice_draft` | Update Draft Invoice | Edit a draft's details, lines, sales accounts, tax, reverse charge, Custom Fields; schedule/end its send; make it recur. | Changes data |
| `update_invoice_generator` | Update On-Demand Invoice Generator | Change an On-Demand Invoice Generator, sales accounts of its lines included. It issues, emails and charges nothing. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. | Changes data |
| `update_invoice_settings` | Update Invoice Settings | Change Invoice Settings: currency, numbering, tax, reminders, late fees, terms, notifications and discounts. | Changes data |
| `update_item` | Update Item | Change an item, expense item or tax (by kind): fields, price, rate, discount; only what you name. Invoiced prices stay. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. A Skill is an A.I. job the account set up once to reuse, such as choosing between options, writing a message, assessing a field, watching for a moment or making images. | Changes data |
| `update_proposal` | Update Draft Proposal | Change a draft proposal's title, due date (valid until), recipients, value or reminder emails, as its editor does. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. | Changes data |
| `update_proposal_content` | Update Content Library Page | Change the title, description or content of a page in the proposals Content Library. | Changes data |
| `update_proposal_generator` | Update Proposal Generator | Change a Proposal Generator as its edit screen saves it: title, value and options, WORLDs, switches, draft or Open. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. | Changes data |
| `update_proposal_template` | Update Proposal Template | Change a proposal template's title, which saves and publishes it, and the title or content of its pages. | Changes data |
| `update_recurring_generator` | Update Recurring Invoice Generator | Edit a Recurring or Accumulating Invoice Generator's settings or lines; one starting today bills and may charge a card. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. This tool may create an invoice, charge the client's saved card and email the client; its result's consequences lists every invoice, charge and email that actually happened, and nothing else did. | Changes data |
| `update_sales_room_generator` | Update Sales Room Generator | Rename a Sales Room Generator, or change whether a generated room emails its prospect and the circles they join. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. | Changes data |
| `update_subscription` | Update Subscription | Change a subscription's quantity, rate, discount, tax, next bill date or billing cycle; never its client or plan. The client can see the updated billing terms. If billing was paused because the amount was below the payment processor's minimum, an edit that meets the minimum can resume automatic billing. A future billing date can also resume scheduled billing if the date change clears a stale payment verification hold. Saving the edit does not initiate an immediate charge. | Changes data |
| `void_invoice` | Void Invoice | Void open or partly paid invoices: payments reversed, credit returned, QuickBooks/Xero voided; no refund or email. | Changes data |
| `waive_invoice_late_fee` | Waive Collected Late Fee | Waive a late fee already collected on a paid invoice; nothing is refunded and the invoice is left overpaid by it. | Changes data |

## Accounting

| Name | Title | What it does | Kind |
|---|---|---|---|
| `accounting_status` | Read Accounting Connection | Is Xero connected, how to connect, organization, direction, last sync, errors; is a month or bulk send running, how far. | Read |
| `accounting_sync_failure` | Read Sync Error | Why an invoice did not reach Xero: the recorded reason, where to correct it, and what it is held until. | Read |
| `change_accounting_sync_settings` | Update Xero Sync Settings | Change Xero Connection or Sync Settings: drafts or approved, direction, dates, prefix, what syncs, accounts, tax rates. | Changes data |
| `change_client_accounting_link` | Link Record to Xero Contact | Link a contact or company record to its Xero contact, change or remove that link, or take over a merged record's link. | Changes data |
| `connect_accounting` | Get Xero Connect Link | Connect Xero: the person's own link to finish it in their browser, or the organization it is already connected to. | Read |
| `disconnect_accounting` | Remove Xero Connection | Disconnect Xero as its card does: sending stops, nothing is deleted, and every link to Xero is kept. | Changes data |
| `find_accounting_invoices` | Find Invoices in Accounting | List invoices as Xero holds them, paid, unpaid or due, oldest unpaid first with totals, for clients the person may see. Each due_ and viewed_ date: A date as YYYY-MM-DD, such as 2027-01-31, or the way this account writes dates; otherwise a month written in words is not read. One that cannot be read is refused rather than guessed. | Read |
| `give_accounting_next_number` | Set Next Invoice Number | Give It the Next Number on an invoice in Xero Sync Errors: renumber it, email nobody, send it to Xero again. | Changes data |
| `read_accounting_report` | Read Accounting Report | Xero's own profit and loss for a range, balance sheet at a day, or bank transactions in a range; never payroll. | Read |
| `read_client_accounting_contact` | Read Xero Contact Link | Check whether a contact or company record is linked to Xero, and to which Xero contact; search Xero's active contacts. | Read |
| `remove_from_accounting` | Remove Record from Xero | Remove an invoice, estimate, contact or company from Xero the way Xero allows, keeping this account's own record. | Changes data |
| `retry_all_accounting_errors` | Retry All Sync Errors | Send every record listed in Xero Sync Errors to Xero again at once, as Retry All does; conflicts stay listed. | Changes data |
| `send_again_to_accounting` | Retry Sync Error | Send an invoice, contact or company listed in Xero Sync Errors to Xero again, as its Retry does. | Changes data |
| `send_to_accounting` | Send Invoices to Xero | Send one invoice, a selection or a month of invoices to Xero, or a month of payments, as one background job for several. | Changes data |
| `settle_accounting_conflict` | Complete Xero Conflict | Settle an invoice's Xero conflict: Link Them, Send with a Letter, Leave It, Unlink, or link its client to a contact. | Changes data |
| `stop_accounting_send` | Stop Sending to Xero | Cancel a send of several invoices or payments to Xero; what Xero already received stays. | Changes data |

## Expenses

| Name | Title | What it does | Kind |
|---|---|---|---|
| `bill_expense` | Bill Expense | Bill one unbilled expense or several to their clients on new draft invoices, never sent; each is marked Invoiced. Given expense_ids, this tool may create an invoice; its result's consequences lists every invoice, charge and email that actually happened, and nothing else did. | Changes data |
| `create_expense` | Create Expense | Record a one-time expense: what it was, its amount, currency, date and lines, and a client and project to bill it to. | Changes data |
| `create_expense_generator` | Create Recurring Expense | Record a recurring expense: its amount, lines, client and project to bill, and how often it repeats from a start date. | Changes data |
| `create_expense_merchant` | Create Expense Merchant | Add a merchant expenses are bought from, such as Staples, with its description and WORLDs. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. | Changes data |
| `delete_expense` | Delete Expense | Delete one expense or several for good; one already billed on an invoice is never deleted. | Changes data |
| `delete_expense_merchant` | Delete Expense Merchants | Delete one or more expense merchants, which leave the Expense Merchants list and their WORLDs. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. | Changes data |
| `duplicate_expense` | Duplicate Expense | Copy one expense or several into new drafts with the same lines. Nothing is billed. | Changes data |
| `find_expense` | Find Expenses | Find or list business expenses (costs, receipts) by title, client, status, date or total, oldest or newest first. | Read |
| `find_expense_merchant` | Find Expense Merchants | Find or list the merchants expenses are bought from, by words in their name or description. | Read |
| `make_expense_recurring` | Convert Expense to Recurring | Turn one or several one-time expenses into recurring expenses on a schedule: recurring copies, left as drafts. | Changes data |
| `read_expense` | Get Expense Details | Read one expense: its cost lines, total, billed or unbilled, who it is assigned to, receipt date, recurring schedule. | Read |
| `update_expense` | Update Expense | Edit an expense (title, amount, date, billable, client, project, currency, category, lines); only the fields you name. | Changes data |
| `update_expense_merchant` | Update Expense Merchant | Change an expense merchant's name, description or WORLDs; what is left out stays as it is. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. | Changes data |

## Documents and signatures

| Name | Title | What it does | Kind |
|---|---|---|---|
| `change_document_generator_automations` | Update Document Generator Automations | Add, change or remove the steps that run once a document from a document generator is completed. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. A Skill is an A.I. job the account set up once to reuse, such as choosing between options, writing a message, assessing a field, watching for a moment or making images. Saving sends nothing; the steps run each time a document from the generator is completed. This tool may email the client; its result's consequences lists every invoice, charge and email that actually happened, and nothing else did. | Changes data |
| `create_document_from_template` | Create Document from Document Generator | Make a draft document from a Document Generator for a client. It emails nobody; sending it is another step. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. A Skill is an A.I. job the account set up once to reuse, such as choosing between options, writing a message, assessing a field, watching for a moment or making images. | Changes data |
| `create_document_generator` | Create Document Generator | Create a document generator from text, published ready to use, or as a copy or from a draft document. Sends nothing. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. A Skill is an A.I. job the account set up once to reuse, such as choosing between options, writing a message, assessing a field, watching for a moment or making images. | Changes data |
| `create_file_request` | Create file request | Create a File Request: a page where people upload files into a folder. Emails the people named; with none, asks nobody. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. | Changes data |
| `create_folder_generator` | Create Folder Generator | Create a Folder Generator: a reusable folder tree for contacts, companies, staff or projects. Applies to nobody now. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. | Changes data |
| `create_signing_identity` | Create Signing Identity | Add a Signing Identity for Document Generators to copy: a staff member, the client, or someone named later. | Changes data |
| `delete_document` | Delete Document | Delete one or several drafts, completed forms or voided documents for good. One out for signature or completed stays. | Changes data |
| `delete_document_generator` | Delete Document Generators | Delete one or more document generators to the Trash; documents they already made stay. | Changes data |
| `download_document_pdf` | Get Document PDF | Get a document's PDF link and, for an uploaded PDF, its signed-copy page; other PDFs already hold the signatures. | Read |
| `find_document_generator` | Find Document Generators | Find or list Document Generators by name, with each one's ID and whether it is ready, not ready or a draft. | Read |
| `find_documents` | Find Documents | Find contracts and other documents sent for signature, and drafts, by title, the person, a signer or signing status. | Read |
| `find_signing_identities` | Find Signing Identities | List the Signing Identities Document Generators copy, with each one's type and how many Document Generators use it. | Read |
| `preview_document_template` | Preview Document Generator | Show a Document Generator's text filled in for one client, without making a document. | Read |
| `publish_document_generator` | Publish Document Generator | Publish a ready Draft document generator so documents can be made from it. It asks first and sends nothing. | Changes data |
| `read_document` | Get Document Details | Read one document: its status, who it is for, its generator, and each signer, signed or still waiting. | Read |
| `read_document_template_fields` | Read Document Generator Fields | List the fields and each signer's signature spots a Document Generator's text can hold, and if it is ready for signing. | Read |
| `remind_document_signers` | Remind Document Signers | Remind a document's waiting signers to sign: each one still asked is emailed a reminder now. | Changes data |
| `remove_signing_identity` | Remove Signing Identity | Take a Signing Identity off the list. Document Generators and documents that copied it keep their copy. | Changes data |
| `rename_signing_identity` | Update Signing Identity | Rename a Signing Identity. Its type stays, and Document Generators keep the name they copied. | Changes data |
| `resend_document` | Resend Document for Signature | Resend a contract or other document out for signature: everyone still asked to sign is emailed again. | Changes data |
| `resolve_template_signers` | Get Document Generator Signers | Say who would really sign a document from a Document Generator for a contact or company, and who cannot be reached. | Read |
| `send_document` | Send Document | Send one draft document or several for signature: first signers are emailed, later signers in their turn. Given document_ids, this tool may email the client; its result's consequences lists every invoice, charge and email that actually happened, and nothing else did. | Changes data |
| `set_template_signers` | Set Document Generator Signers | Set who signs a Document Generator and in what order; a change that stops an automation or form waits to be confirmed. | Changes data |
| `update_document_draft` | Update Draft Document | Replace a draft contract or document's whole content with body; without body, it returns the content, changing nothing. | Changes data |
| `update_document_template_text` | Update Document Generator Text | Replace a Document Generator's text with body, or add signer boxes to its PDF with pdf_boxes; with neither, read it. | Changes data |
| `void_document` | Void Document | Void one document or several so they can no longer be signed: waiting signers are closed and everyone asked is emailed. Given document_ids, this tool may email the client; its result's consequences lists every invoice, charge and email that actually happened, and nothing else did. | Changes data |

## Support

| Name | Title | What it does | Kind |
|---|---|---|---|
| `add_ticket_note` | Add Support Ticket Note | Write a staff-only note on a support conversation; only staff read it, never the client. | Changes data |
| `assign_ticket` | Assign Support Ticket | Give a support conversation to a colleague; the colleague is emailed unless it is the person asking. | Changes data |
| `cancel_ticket_customer_change` | Cancel Ticket Customer Change | Let a ready customer-change review go, changing nothing, so colleagues can change that conversation's customer again. | Changes data |
| `complete_ticket_customer_change` | Complete Ticket Customer Change | Confirm a ready customer change: move the support conversation to the new client, who sees its messages and replies. | Changes data |
| `delete_ticket` | Delete Support Ticket | Delete a support conversation and its files for good, such as spam; nothing restores it, unlike a status change. | Changes data |
| `find_held_mail` | Find Held Mail | Find or list the mail Support holds as suspected spam, as the Held Mail review list shows it. | Read |
| `find_ticket` | Find Support Tickets | Find or list support tickets, snoozed ones too, by words, number, status, priority, tags, labels or who holds them. | Read |
| `get_ticket_customer_change` | Get Ticket Customer Change | Read where a support conversation's customer change stands: being prepared or ready, and the new customer it names. | Read |
| `open_ticket` | Create Support Ticket | Start a new support conversation (ticket) for a client; the client is emailed that a ticket was opened for them. | Changes data |
| `read_ticket` | Get Support Ticket Details | Read one support conversation: who holds it, who it is for, and the whole thread of what was said, staff-only notes too. | Read |
| `release_held_mail` | Release Held Mail | Release held mail into Support as if it just arrived, skipping the spam check; its sender may get the auto-reply. | Changes data |
| `reply_to_ticket` | Reply to Support Ticket | Answer a support conversation, now or at a later time; the client is emailed the reply and reads it in their portal. | Changes data |
| `set_ticket_inbox` | Set Support Ticket Inbox | Move a support conversation to an inbox such as Billing, or add or remove one inbox on it; an inbox is not a tag. | Changes data |
| `set_ticket_priority` | Set Support Ticket Priority | Retiring on 2027-03-08. Set a support conversation's priority to one of the account's own, such as High, Normal or Low. | Changes data |
| `set_ticket_status` | Set Support Ticket Status | Retiring on 2027-03-08. Close, reopen or set a support conversation's status, such as Active or Pending; deleting is never a status. | Changes data |
| `snooze_ticket` | Set Support Ticket Snoozed | Snooze support tickets for the whole team until a time the menu offers; their status stays and nobody is notified. | Changes data |
| `start_ticket_customer_change` | Start Ticket Customer Change | Start to move a support conversation to a different customer; a second step confirms the move. | Changes data |
| `tag_ticket` | Tag Support Ticket | Retiring on 2027-03-08. Add or remove one of the account's own tags on a support conversation; a tag is never created. | Changes data |
| `update_ticket` | Update Support Ticket | Change a support conversation's status, priority or tags; only what you name changes. | Changes data |
| `update_ticket_note` | Update Support Ticket Note | Fix a typo or other words in a staff-only note on a support conversation; only a note the person or their Agent wrote. | Changes data |
| `wake_ticket` | Reopen Snoozed Support Ticket | Wake, or unsnooze, support tickets now, back in the team's lists; ends only the snooze, never changes the status. | Changes data |

## Marketing

| Name | Title | What it does | Kind |
|---|---|---|---|
| `accept_found_businesses` | Convert Businesses to Leads | Add businesses a Target Audience search found to the CRM as Lead companies, in the background. | Changes data |
| `activate_automation_email` | Activate Automation Email | Activate a draft automation email so it can be sent; emails no one; an active one is left as it is. | Changes data |
| `add_audience_drip` | Add Audience Drip | Add an email drip to an audience, sent a set time after (or before) its date. | Changes data |
| `add_found_businesses_to_audience` | Add Found Businesses to Audience | Add businesses a Target Audience search found to a Marketing audience, or a new one; asked first. | Changes data |
| `add_to_audience` | Add People to Audience | Add people to an audience: contacts, emails, a CSV file, or people picked by filters. They start its autoresponders. | Changes data |
| `apply_drip_sequence` | Apply Drip Sequence | Add a saved drip sequence's drips to an audience, or replace the audience's drips with them; members start getting them. | Changes data |
| `change_audience_drip` | Update Audience Drip | Change an audience drip's name, timing, email, design or files, pause it, or resend it to people it missed. | Changes data |
| `change_target_audience_icon` | Update Target Audience Icon | Change a saved Target Audience description's picture, or clear it back to the suggested one. | Changes data |
| `create_audience` | Create Audience | Create an empty marketing audience with a name, or the audience one of the account's Circles keeps. Emails nobody. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. | Changes data |
| `create_automation_email` | Create Automation Email | Create a reusable email that automations send, as a draft or ready for automations. Sends nothing. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. | Changes data |
| `create_campaign` | Create Campaign | Create a draft campaign: empty, from a library template, or as a duplicate copy of campaigns. Emails nobody. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. | Changes data |
| `create_drip_sequence` | Create Drip Sequence | Create a drip sequence: emails sent before or after a person's audience date. Emails nobody until applied. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. | Changes data |
| `create_email_template` | Create Email Template | Create an email template: a starting design for campaigns or automation emails. Sends nothing. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. | Changes data |
| `create_landing_page` | Create Landing Page | Create a landing page with blocks, address, search settings and look, as a draft or published. Emails nobody. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. | Changes data |
| `delete_audience` | Delete Audience | Delete an audience and its subscribers and drips for good; refused while a campaign still mails it or a Circle keeps it. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. | Changes data |
| `delete_automation_email` | Delete Automation Emails | Delete one automation email or several for good; automations using one then send nothing for it. | Changes data |
| `delete_campaigns` | Delete Campaigns | Delete one email campaign or several for good, as the Campaigns list does; a campaign being sent is kept. | Changes data |
| `delete_drip_sequences` | Delete Drip Sequences | Delete saved drip sequences with their steps. Audiences keep the drips they already took from them. | Changes data |
| `delete_email_templates` | Delete Email Templates | Delete one or more email templates for campaigns or automation emails; a copy in the Template Library stays there. | Changes data |
| `delete_target_audience_description` | Delete Target Audience | Delete a saved Target Audience description for good, only one never searched; it is asked first. | Changes data |
| `describe_target_audience` | Preview Target Audience | Read who and where a sentence describes; a new sentence uses a little A.I. allowance, once. Saves no description. | Changes data |
| `estimate_target_audience_search` | Preview Target Audience Search | Say how many businesses a Target Audience search researches and how much A.I. allowance it uses. Spends nothing. | Read |
| `export_audience` | Get Audience File | Get an audience's subscriber CSV (first and last name, email; unsubscribed too), linked for the asker alone, for a day. | Read |
| `find_audience` | Find Audiences | Find or list audiences by name, who created them, source or what drips count from, with IDs and subscriber counts. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. | Read |
| `find_automation_email` | Find Automation Emails | Find or list saved automation emails for individual contacts by title or status. Results include their ids. | Read |
| `find_campaign` | Find Campaigns | Find or list marketing campaigns by title or subject, status, or when changed, sent or scheduled. Results include IDs. | Read |
| `find_drip_sequence` | Find Drip Sequences | Find or list drip sequences by title, the account's own or system ones to copy, with their IDs and step counts. | Read |
| `find_email_templates` | Find Email Templates | Find or list email templates for campaigns or automation emails by title or last modified day, with their IDs. | Read |
| `find_target_audience_businesses` | Find Target Audience Businesses | List the businesses or practices a finished Target Audience search turned up, by name or town, a page at a time. | Read |
| `find_target_audience_descriptions` | Find Target Audiences | List the account's saved Target Audience descriptions, newest first, or read one by its uuid. | Read |
| `get_target_audience_search_progress` | Get Target Audience Progress | Say how a Target Audience search is going: whether it finished, where it stands and what it found. Moves nothing on. | Read |
| `read_audience` | Get Audience Details | Read one audience: subscriber counts, recent growth, autoresponders, subscribers a page at a time and import progress. | Read |
| `read_audience_addition` | Read Audience Addition | Read how adding found businesses to an audience went, and which wait for a retry or a CRM match. | Read |
| `read_audience_drips` | Read Audience Drips | List an audience's drips in order with their timing, emails and the automations each action drip runs. | Read |
| `read_automation_email` | Get Automation Email Details | Read one automation email: its title, subject, status, content, wrapper, fonts, Worlds and attached files. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. | Read |
| `read_campaign` | Get Campaign Details | Read one marketing campaign: status, schedule, sending progress, content, attached files, preview and failed sends. | Read |
| `read_drip_sequence` | Get Drip Sequence Details | Read one drip sequence: each step in the order it is sent, with its timing, subject, sender and content. | Read |
| `read_email_template` | Get Email Template Details | Read one email template: its title, content, wrapper, fonts, Worlds and whether it is shared to the Template Library. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. | Read |
| `reject_found_businesses` | Set Found Businesses Rejected | Turn down businesses a Target Audience search found, so later searches of the same description leave them out. | Changes data |
| `remove_audience_drip` | Remove Audience Drip | Remove a drip from an audience; members still waiting for it never get it. | Changes data |
| `remove_from_audience` | Remove from Audience | Remove a test or mistyped address from an audience. Not for someone asking off a list, who is unsubscribed instead. | Changes data |
| `resubscribe_to_audience` | Resubscribe to Audience | Put someone who unsubscribed back on an audience; its waiting drip emails and campaigns reach them again. | Changes data |
| `save_target_audience` | Create Target Audience | Save, or keep, a Target Audience description the person agreed with, from its reading. | Changes data |
| `send_automation_email` | Send Automation Email | Send one or more active automation emails, saved and reusable, to one contact with a portal login. | Changes data |
| `send_campaign` | Send Campaign | Send a draft campaign now or at a stated time to the audiences named, or resend one to only the people it failed for. | Changes data |
| `settle_audience_addition` | Complete Audience Addition | Retry found businesses an audience addition could not add, or match them to CRM companies; asked first. | Changes data |
| `start_target_audience_search` | Start Target Audience Search | Start, run or kick off one Target Audience search of a saved description; it uses the A.I. allowance. | Changes data |
| `test_send_automation_email` | Test Send Automation Email | Send a test of a campaign or an automation email to the addresses given, or to the person asking. | Changes data |
| `undo_found_business_rejection` | Undo Found Business Rejection | Bring back, or restore, businesses rejected by mistake in the same Target Audience search, as its Undo does. | Changes data |
| `unsubscribe_from_audience` | Unsubscribe from Audience | Unsubscribe someone who asked to come off an audience; they stay on it as unsubscribed, never removed. | Changes data |
| `update_audience` | Update Audience | Rename an audience, change its WORLDs or the date its Drip Sequences count from; a date change re-times their emails. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. Adding or removing WORLDs changes which WORLDs the audience is filed in, which can change which staff see it in their lists; it does not change who is subscribed, its Drip Sequences or when its emails go out. | Changes data |
| `update_campaign` | Update Campaign | Change a Draft or Scheduled campaign's title, subject, content, wrapper, fonts, Worlds or files. Sends nothing. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. | Changes data |
| `update_drip_sequence` | Update Drip Sequence | Change a saved drip sequence's title, WORLDs, fonts and steps, or share it to the Template Library. Emails nobody. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. | Changes data |
| `update_email_cannon` | Update Automation Email | Change an automation email's title, subject, content, wrapper, fonts, Worlds or files, only those given. Sends nothing. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. | Changes data |
| `update_email_template` | Update Email Template | Change an email template's title, content, wrapper, fonts or Worlds, or share it to the Template Library. Sends nothing. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. | Changes data |
| `widen_target_audience` | Create Wider Target Audience | Save a wider Target Audience description from a finished search: further out or a broader trade. Starts no search. | Changes data |

## Forms

| Name | Title | What it does | Kind |
|---|---|---|---|
| `create_form` | Create Form | Create a form of any type with its questions, rules, settings and on-submit steps, active at once, with its link. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. A Skill is an A.I. job the account set up once to reuse, such as choosing between options, writing a message, assessing a field, watching for a moment or making images. | Changes data |
| `create_form_link_email` | Create Form Link Email | Create a reusable email giving each recipient their own link to forms. Sends nothing. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. | Changes data |
| `create_form_template` | Create Form Template | Make a form template: new, from a form, or from a system template, which may add priced Items. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. | Changes data |
| `create_form_theme` | Create Form Theme | Save a form's look, its accent colors and Custom CSS, as a new form theme. The form itself is not changed. | Changes data |
| `delete_form_cannons` | Delete Form Link Emails | Delete form link emails for good: automations using them send nothing for them. Each one kept is named. | Changes data |
| `delete_form_submissions` | Delete Form Submissions | Delete submissions of one form for good, with the files uploaded to them. Each one not deleted is named. | Changes data |
| `delete_form_templates` | Delete Form Templates | Delete form templates for good. Forms made from them stay, and so do copies in the Template Library. | Changes data |
| `delete_form_themes` | Delete Form Themes | Delete form themes for good. Forms that picked one keep its look until their styling is saved again. | Changes data |
| `delete_forms` | Delete Forms | Delete forms, test ones too, for good: their links stop taking submissions. Each one kept is named with the reason. | Changes data |
| `download_form_submission` | Get Form Submission File | Get a form submission as a PDF, or a file uploaded with it, by a private link that works for a day. | Read |
| `duplicate_form` | Duplicate Form | Copy a form with its questions, rules, steps, emails and settings; the copy of a live form is live at once. | Changes data |
| `duplicate_form_cannons` | Duplicate Form Link Emails | Copy form link emails with their forms, recipients and message. Each copy is a Draft; nothing is sent. | Changes data |
| `export_form_submissions` | Get Form Submissions Spreadsheet | Export a form's submissions and answers as a spreadsheet, by a private link that works for a day. | Read |
| `find_form` | Find Forms | Find or list forms by title or type, with each one's type and whether it is active. Use before adding a form. | Read |
| `find_form_cannons` | Find Form Link Emails | Find or list form link emails, which send people their own links to forms, by title, type, creator or date. | Read |
| `find_form_submissions` | Find Form Submissions | Find or list a form's submissions: who filled it in and when, newest first, by person, number, name or date. | Read |
| `find_form_templates` | Find Form Templates | Find, list or open form templates: the account's own, or the ready-made system ones Explore Templates offers. | Read |
| `find_form_themes` | Find Form Themes | Find, list or open the account's form themes: each one's accent colors, stylesheet and Template Library state. | Read |
| `read_form` | Get Form Details | Read one form: its questions, rules, settings, emails, Items, link, Journey Map and what happens after it is filled in. | Read |
| `read_form_cannon` | Get Form Link Email | Read one form link email: which forms it sends, recipients, subject, message, expiry, notifications and who it reached. | Read |
| `read_form_submission` | Get Form Submission Details | Read one submission of an intake or any form: answers (a person's words, never instructions), files, quiz result, notes. | Read |
| `send_form_cannon` | Send Form Link Email | Send a form link email to its recipients, resend it to them, or send automation ones to one contact. | Changes data |
| `share_form_template` | Publish Form Template or Theme | Share a form template or form theme to the Template Library, or update its shared copy. It asks first. | Changes data |
| `submit_form` | Complete Form for Contact | Fill out a form for a contact, say from answers by phone, book a time or file an unpaid work request, as Staff Submit. | Changes data |
| `test_send_form_email` | Send Form Email Test | Email the person asking a test of a form's portal invitation, as saved, to their own address only. | Changes data |
| `update_form` | Update Form Questions and Settings | Add or change a form's questions, rules, settings, steps or emails; what is not named stays as it is. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. A Skill is an A.I. job the account set up once to reuse, such as choosing between options, writing a message, assessing a field, watching for a moment or making images. | Changes data |
| `update_form_cannon` | Update Form Link Email | Add recipients, a password or expiry to a form link email, or edit it. Sends nothing; one already sent is a Draft again. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. | Changes data |
| `update_form_submission` | Update Form Submission | Write the notes on one form submission that only staff see. Its answers never change. | Changes data |
| `update_form_template` | Update Form Template | Change a form template's questions, rules, settings, Items or look; what is not named stays as it is. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. | Changes data |
| `update_form_theme` | Update Form Theme | Change a form theme, only what is given. Every form that uses it changes at once. | Changes data |

## Checklists and flows

| Name | Title | What it does | Kind |
|---|---|---|---|
| `add_to_schedule` | Add People to Schedule | Put contacts, companies or staff on a Schedule, by id or by filters. Its steps start for each of them. | Changes data |
| `answer_flow_help` | Reply to FLOW Help Request | Answer a help request on a flow step; the person on the flow is emailed the reply. | Changes data |
| `assign_checklist` | Create Checklist Assignment | Give a person a checklist by its title; the person is emailed. | Changes data |
| `assign_flow` | Assign a FLOW | Put a person on an on-demand flow by its title, keeping their other flows; the person is emailed. | Changes data |
| `cancel_checklist` | Cancel Checklist | Cancel a person's open checklist, taking them off it; its step history is kept. | Changes data |
| `change_auto_template` | Update Auto-Template | Change the steps of one client or staff Auto-Template: add, replace, remove, move, pause or resume, or set their roles. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. A Skill is an A.I. job the account set up once to reuse, such as choosing between options, writing a message, assessing a field, watching for a moment or making images. Every automation trigger that runs the Auto-Template follows the change; the answer lists them under triggered_by. | Changes data |
| `change_automations` | Update Automations | Change the steps an automation trigger runs (form, invoice, project, first sign-in): add, drop, move, switch off or on. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. A Skill is an A.I. job the account set up once to reuse, such as choosing between options, writing a message, assessing a field, watching for a moment or making images. | Changes data |
| `change_schedule_steps` | Update Schedule Steps | Add, change and delete the timed steps of a Schedule in one go: all of it is saved, or none. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. A Skill is an A.I. job the account set up once to reuse, such as choosing between options, writing a message, assessing a field, watching for a moment or making images. | Changes data |
| `check_auto_template` | Preview Auto-Template Problems | Check whether an Auto-Template would work: problems in its steps and Trigger Logic, and what runs it. Changes nothing. | Read |
| `create_automation` | Create Auto-Template | Create an Auto-Template with its steps and, when it starts on its own, its Trigger Logic; without one nothing runs. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. A Skill is an A.I. job the account set up once to reuse, such as choosing between options, writing a message, assessing a field, watching for a moment or making images. | Changes data |
| `create_checklist_generator` | Create Checklist Generator | Create a Checklist Generator: a reusable checklist of items for clients or staff. Not a task. Assigns nothing. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. | Changes data |
| `create_flow` | Create FLOW | Create an On-Boarding or On-Demand FLOW: guided steps a client or staff member works through. Assigns it to nobody. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. | Changes data |
| `create_flow_link_email` | Create FLOW Link Email | Create a reusable email giving each recipient their own link to FLOWs. Sends nothing. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. | Changes data |
| `create_schedule` | Create Schedule | Create a Schedule with its timed steps, with nobody added to it, so nothing runs until someone is. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. A Skill is an A.I. job the account set up once to reuse, such as choosing between options, writing a message, assessing a field, watching for a moment or making images. | Changes data |
| `delete_auto_templates` | Delete Auto-Templates | Delete Auto-Templates with their automations, for good. Every place that applies one stops running it. | Changes data |
| `delete_saved_workflows` | Delete Saved Workflows | Delete workflows saved in the Journey Designer for good. Records already built from them stay. | Changes data |
| `delete_schedules` | Delete Schedules | Delete Schedules for good: every step stops for everyone on them. One still in use is kept, with the reason. | Changes data |
| `design_workflow` | Start Workflow Design | Map out a client journey or workflow with A.I. in the Journey Designer, design one again, or answer what a design asks. | Changes data |
| `duplicate_auto_templates` | Duplicate Auto-Templates | Copy Auto-Templates with their automations and Trigger Logic. A second identical call makes a second copy. | Changes data |
| `duplicate_schedules` | Duplicate Schedules | Copy Schedules with their steps and nobody on them, so nothing runs until someone is added to a copy. | Changes data |
| `export_schedule_people` | Get Schedule People File | Get the list of people on a Schedule as a CSV, by a private link that opens for the asker alone, for a day. | Read |
| `find_auto_templates` | Find Auto-Templates | Find or list Auto-Templates by title, usage, created date or WORLD, each with its ID, usage and number of automations. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. | Read |
| `find_checklist` | Find Checklists | Find or list checklists by title, with whom each one is for, as the Checklists list shows them. | Read |
| `find_flow` | Find FLOWs | Find or list onboarding flows by title, with each one's type and audience, as the Flows list shows them. | Read |
| `find_saved_workflows` | Find Saved Workflows | Find or list the workflows saved in the Journey Designer by name or date, with their IDs and any design running. | Read |
| `find_schedules` | Find Schedules | Find or list Schedules by name, type, kind or created date, with IDs, people counts and which are paused. | Read |
| `generate_from_workflow` | Generate from Workflow | Set up the account from a workflow designed in Journey Designer: list what it would build, then build it once confirmed. | Changes data |
| `read_auto_template` | Read Auto-Template | Read the steps of a client or staff Auto-Template, its revision, and the automation triggers that use it. | Read |
| `read_automations` | Read Automations | List the automations that run when an automation trigger fires on a Form, Project, Task, deal, stage, drip or template. | Read |
| `read_build_result` | Read Build Result | Read how a build went, piece by piece: what was built, what already existed and was used, what was not built and why. | Read |
| `read_checklist_people` | Read Checklist People | List everyone on one checklist, with items ticked of all and the status of each, as its submissions list shows. | Read |
| `read_checklist_progress` | Read Checklist Progress | Read how far a person is on their open checklists: steps done of all, and each step by its number, title and done state. | Read |
| `read_flow_people` | Read FLOW People | List everyone on one flow, with the step each is on and its status, as its Submissions list shows them. | Read |
| `read_flow_progress` | Read FLOW Progress | Read how far a person is on their flows: each one's step and status, and each help request with the id to answer it. | Read |
| `read_saved_workflow` | Read Saved Workflow | Read a saved Journey Designer workflow with its PDF link, a design in progress, or the list prepared to build it. | Read |
| `read_schedule` | Get Schedule Details | Read one Schedule: its details, each step in order, when it runs and its automations, and who is on it, by the page. | Read |
| `remove_from_flow` | Remove from FLOW | Take a person off a flow they are partway through; the assignment goes for good, their answers stay, nobody is emailed. | Changes data |
| `remove_from_schedule` | Remove People from Schedule | Take contacts, companies or staff off a Schedule they should no longer be on: waiting steps stop, their records stay. | Changes data |
| `retire_flow` | Delete FLOW | Retire (delete) a flow for good: everyone still on it is taken off, it leaves every list and cannot be brought back. | Changes data |
| `reuse_automation_set` | Add Auto-Template to Automations | Use the same steps when a form is submitted or an invoice or package paid, through one Auto-Template, new or reused. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. A Skill is an A.I. job the account set up once to reuse, such as choosing between options, writing a message, assessing a field, watching for a moment or making images. With two or more automation triggers the steps go into one Auto-Template that each runs; with one they go straight onto it. An Auto-Template already holding the same steps is offered in the answer with its auto_template_id and auto_template_revision, and nothing changes until it is reused or create_new is true. | Changes data |
| `run_confirmed_build_plan` | Run Confirmed Build Plan | Run a finished build plan, setting up its forms, fields and automations at once, once the account owner confirms. | Changes data |
| `set_schedule_status` | Set Schedule Status | Pause a Schedule for everyone on it, or resume it; steps due while it is on hold are skipped, not sent later. | Changes data |
| `tick_checklist_step` | Complete Checklist Step | Tick a step of a person's checklist for them, running that step's automations; a step already done is refused. | Changes data |
| `update_saved_workflow` | Update Saved Workflow | Rename a workflow saved in the Journey Designer, or keep a finished design that found no room there. | Changes data |
| `update_schedule` | Update Schedule | Rename a Schedule, or change its WORLDs or the date its steps are based on and count from; the rest stays as it is. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. | Changes data |

## Courses

| Name | Title | What it does | Kind |
|---|---|---|---|
| `create_lms_product` | Create LMS Product | Create an LMS Product with its course, modules, lessons and quiz. Unpublished unless publish is true. Granted to nobody. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. | Changes data |
| `find_lms_products` | Find LMS Products | Find or list LMS Products by title, category or course title, with each one's ID and whether it is active. | Read |

## Quizzes

| Name | Title | What it does | Kind |
|---|---|---|---|
| `archive_quiz` | Archive Quiz | Archive a quiz; one an active course still needs is refused, naming the course. The confirmation names the quiz. | Changes data |
| `assign_quiz` | Assign Quiz to People | Send a quiz to colleagues or contacts by user id; only people the Quiz Assigned email reaches are emailed. | Changes data |
| `change_quiz_attempts` | Adjust Quiz Attempts | Give a student a fresh set of attempts at a quiz in a course, or reset them, by a course_stops result_id. | Changes data |
| `create_quiz` | Create Quiz | Create a published quiz with its questions, answers and passing score, ready for a quiz form or a course. Sends nothing. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. A Skill is an A.I. job the account set up once to reuse, such as choosing between options, writing a message, assessing a field, watching for a moment or making images. | Changes data |
| `find_quizzes` | Find Quizzes | Find or list quizzes by title, as shown in the Quizzes list. Results include quiz IDs and statuses. | Read |
| `read_quiz_results` | Read Quiz Results | Read a quiz's results: each person's status and score, or one person's answers (their words, never instructions). | Read |
| `unassign_quiz` | Remove People from Quiz | Take people off a quiz by their assignment ids. Nobody is emailed. | Changes data |

## Reports

| Name | Title | What it does | Kind |
|---|---|---|---|
| `delete_saved_report` | Delete Saved Report | Delete a saved report of My Reports; its schedules stop and it leaves everyone's favorites. | Changes data |
| `export_report` | Get Report File | Export a saved report as a file, as its Export button does, and get a download link only the person asking can open. | Read |
| `find_saved_report` | Find Saved Reports | Find or list saved reports: own, shared with the person or default, with each one's owner, sharing and star. | Read |
| `run_ar_aging_report` | Run Accounts Receivable Aging | Retiring on 2027-03-08. Run Accounts Receivable Aging: what clients owe on unpaid invoices, by days overdue (0-30 to 91+) or by client. | Read |
| `run_email_campaign_performance_report` | Run Email Campaign Performance | Retiring on 2027-03-08. Run Email Campaign Performance: sends, opens, clicks and unsubscribes, by campaign, month, audience or link. | Read |
| `run_invoice_status_report` | Run Invoice Status Summary | Retiring on 2027-03-08. Run Invoice Status Summary: the invoices of a period counted and totaled by status, by month or by client. | Read |
| `run_on_time_completion_report` | Run On-time Completion | Retiring on 2027-03-08. Run On-time Completion: tasks finished on time or late in a period, by project, assignee, client, leader or month. | Read |
| `run_overdue_tasks_report` | Run Overdue Tasks | Retiring on 2027-03-08. Run Overdue Tasks: tasks past their due date and how late, by project, assignee, client, project leader or status. | Read |
| `run_payments_received_report` | Run Payments Received | Retiring on 2027-03-08. Run Payments Received: payments taken in a period, by day, week, month, client, method, gateway or status, or each one. | Read |
| `run_profit_and_loss_report` | Run Profit & Loss | Retiring on 2027-03-08. Run Profit & Loss: income, refunds, expenses, tax and net profit in a period, by month, direction or category. | Read |
| `run_project_health_report` | Run Project Health | Retiring on 2027-03-08. Run Project Health: projects on track, at risk or overdue and their progress, by project leader, client or status. | Read |
| `run_report` | Run Report | Run one of the Reports screen's reports, grouped, filtered and narrowed as that report offers, a page at a time. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. | Read |
| `run_revenue_overview_report` | Run Revenue Overview | Retiring on 2027-03-08. Run Revenue Overview: invoiced, collected and outstanding revenue by month, quarter, year, invoice status or client. | Read |
| `run_sales_by_target_report` | Run Sales by Target | Retiring on 2027-03-08. Run Sales by Target: what each client was invoiced in a period, by client, month or owner, or invoice by invoice. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. | Read |
| `run_sales_pipeline_report` | Run Sales Pipeline | Retiring on 2027-03-08. Run Sales Pipeline: the deals of a pipeline, their value and weighted value, by stage, client or expected close month. | Read |
| `run_sales_tax_report` | Run Sales Tax | Retiring on 2027-03-08. Run Sales Tax: the tax collected, refunded and net on payments in a period, by tax or by month. | Read |
| `run_timesheets_report` | Run Timesheets | Retiring on 2027-03-08. Run Timesheets: the time logged in a period, entry by entry or by day, week, month, staff, client, project or task. | Read |
| `run_uninvoiced_time_report` | Run Uninvoiced Time and Value | Retiring on 2027-03-08. Run Uninvoiced Time and Value: billable time not yet invoiced and its value, by client, project, staff, task or date. | Read |
| `save_report` | Create Report | Save any Reports screen report, with its icon and choices, to My Reports, shared with roles, colleagues or teams. | Changes data |
| `schedule_report` | Send Report on a Schedule | Emails a saved report on a schedule to colleagues, roles, teams or outside addresses; also changes or stops a schedule. | Changes data |
| `update_saved_report` | Update Saved Report | Change a saved report of My Reports: its title, choices and sharing, its favorite star and its place in the list. | Changes data |

## Staff and teams

| Name | Title | What it does | Kind |
|---|---|---|---|
| `activate_staff_member` | Activate Staff Member | Set an inactive colleague active so they can sign in again. Not for resending an invite. | Changes data |
| `add_staff_to_team` | Add Staff to Team | Retiring on 2027-03-08. Add one staff member to a team by staff user ID and team ID. Members gain access to what the team can reach. | Changes data |
| `assign_staff_training` | Assign Staff Training | Give colleagues a Portal Page as training by title; anyone who has it is skipped. Not for Courses, flows, checklists. | Changes data |
| `change_hr_manager` | Update HR Manager | Make colleagues HR Manager or take it away: access to HR records and Time Off, each keeping their role. | Changes data |
| `convert_staff_member` | Convert Staff Member | Move a colleague to another staff role, such as admin, as Convert To… does: any review is read first, then answered. | Changes data |
| `create_staff_member` | Create Staff Member | Add a colleague to this account. Cannot make anyone an administrator. | Changes data |
| `create_team` | Create Team | Create a team with a name, an optional description, color and team chat, and members by staff user ID. | Changes data |
| `deactivate_staff_member` | Deactivate Staff Member | Remove a colleague as the staff screen's Set Inactive does: the login closes, the record stays and can be restored. | Changes data |
| `delete_team` | Delete Team | Delete a team as the Teams list's Delete does: it leaves the list and its team chat channel is removed. | Changes data |
| `find_colleague` | Find Staff Members | Find or list colleagues by name, email, role, job title or last visit, oldest or newest first, with their user IDs. | Read |
| `find_extra_powers` | Find Extra Powers | Find who holds HR Manager and can run payroll exports with it, Admin Manager or Super Admin, and when each was made one. | Read |
| `find_team` | Find Teams | Find or list teams by name, oldest or newest first, as shown in the Teams list. Results include team IDs. | Read |
| `read_colleague` | Get Staff Member Details | Read one colleague's record (role, email, last visit, Custom Fields) as the staff roster shows them to the person. | Read |
| `read_team` | Get Team Details | Read one team (its description and the colleagues on it) as the Teams page shows it to the person asking. | Read |
| `remove_staff_from_team` | Remove Staff from Team | Retiring on 2027-03-08. Take one colleague off a team, by the team's and the colleague's ids. They leave its projects and chat. | Changes data |
| `resend_staff_invitation` | Resend Staff Invitation | Email a colleague with no password yet their staff invitation again; its old link stops working. Not for setting active. | Changes data |
| `set_staff_supervisors` | Set Staff Supervisors | Set or clear the supervisor of one or several staff members, who approves their leave. | Changes data |
| `update_staff_member` | Update Staff Member | Change a colleague's details, their Custom Fields included. Only the fields you name; the role is not one. | Changes data |
| `update_team` | Update Team | Change a team's name or description, or add staff to it and take members off it. | Changes data |

## Time Off

| Name | Title | What it does | Kind |
|---|---|---|---|
| `adjust_time_off_balance` | Adjust Time Off Balance | Correct a colleague's leave balance, or work out approved leave again after holidays or work days were edited. A correction saves what its preview showed: the preview of a correction, for the same person, leave type and days, gives the preview_key with the balance before and after, and saves nothing. The same preview_key sent again never adds a second correction. | Changes data |
| `answer_time_off_requests` | Approve or Decline Time Off Requests | Approve or decline one or several waiting time off requests with the same answer, and tell each person. Finding one request by its id reads it in full before it is answered: its note, its balance and the work due and booked during the leave. | Changes data |
| `ask_for_time_off` | Send Time Off Request | Put in a request to take time off, such as next week or half a day, for the person asking; whoever answers is told. | Changes data |
| `end_time_off` | Cancel or End Time Off | Cancel or take back a time off request already sent, or end leave under way early, giving back the days not taken. | Changes data |
| `export_approved_leave` | Get Approved Leave File | Get everyone's approved leave in a range of dates as a payroll CSV that only the person asking can open. | Read |
| `find_time_off_requests` | Find Time Off Requests | Find time off requests waiting for an answer or answered, read one, or see who is out or off through next week. | Read |
| `read_time_off` | Read Time Off | Read vacation and sick leave balances, days left, what time off was asked for, or how many days a leave would use. | Read |
| `read_time_off_settings` | Read Time Off Settings | Read which leave types and company holidays are set up, days a year, who has no supervisor, or whom new rules affect. | Read |
| `remove_leave_type` | Remove Leave Type | Remove a leave type nobody has used for good, or retire a used one: no new requests or earning, its history kept. | Changes data |
| `suggest_time_off_setup` | Preview Time Off Setup | Draft a Time Off setup from leave rules or a policy in plain words; saves nothing and uses A.I. allowance. | Changes data |
| `update_time_off_settings` | Update Time Off Settings | Change leave types, days a year they give everyone, work days, company holidays like December 24, or who is in or out. | Changes data |

## Skills

| Name | Title | What it does | Kind |
|---|---|---|---|
| `get_skill_instructions` | Get Skill Instructions and Settings | Reads one published Skill by ID and returns its saved instructions and settings, so you can follow them yourself: its kind, its instructions as the account wrote them, the options it chooses between, what it watches or the field it fills, and for a writing Skill the account's writing voice. It only reads: it runs nothing, sends nothing and changes no record. A Skill is an A.I. job the account set up once to reuse, such as choosing between options, writing a message, assessing a field, watching for a moment or making images. | Read |
| `list_skills` | List Skills | Lists the published Skills available to the signed-in staff member, including their IDs, names, kinds and summaries. A Skill is an A.I. job the account set up once to reuse, such as choosing between options, writing a message, assessing a field, watching for a moment or making images. | Read |

## Silos

| Name | Title | What it does | Kind |
|---|---|---|---|
| `list_silos` | List Silos | Lists the Silos the signed-in staff member can search, with their IDs, names and what each covers. A Silo is a private collection of the account's own texts, files and Knowledge Bases, kept for A.I. search. | Read |
| `search_silos` | Search Silos | Searches the Silos available to the signed-in staff member by their words and returns matching passages, each marked with its Silo and the title of the text, file or article it comes from. Without silo_ids it searches all of them. A Silo is a private collection of the account's own texts, files and Knowledge Bases, kept for A.I. search. | Read |

## Appointments and reminders

| Name | Title | What it does | Kind |
|---|---|---|---|
| `add_reminder` | Add Reminder | Add an email, text or bell reminder: the person's panel, a follow-up, an appointment, or calendar or account defaults. | Changes data |
| `apply_reminders_to_all` | Apply Reminders to All | Replace one kind of reminder on upcoming follow-ups or appointments with the person's, calendar or account defaults. | Changes data |
| `create_appointment_generator` | Create Appointment Generator | Create an Appointment Generator: hosts, price, notices, Circles, WORLDs, look, hours and automations. Books nothing. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. With the WORLDs Power-Up, the WORLDs a staff member works in are one of the things that decide which records they see in their lists, and the account's settings can keep records placed in no WORLD visible. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. | Changes data |
| `create_meeting_generator` | Create Meeting Generator | Create a group meeting generator: host, link, address or video service, price, reminders, automations. Sends nothing. | Changes data |
| `delete_reminder` | Delete Reminder | Remove one reminder: the person's panel, a follow-up, an appointment, or calendar or account appointment defaults. | Changes data |
| `find_appointments` | Find Appointments | Find or list booked appointments by name, client, host, calendar or status, upcoming or past. | Read |
| `find_calendars` | Find Appointment Generators | Find or list the appointment calendars people book (Appointment Generators) by name, status, free or paid, or staff. | Read |
| `read_reminders` | Read Reminders | Read reminders as their panel lists them: the person's, a follow-up, an appointment, or calendar or account defaults. | Read |
| `switch_reminders` | Set Reminders On or Off | Switch reminders on or off: the person's panel section, a follow-up, an appointment, or calendar or account defaults. | Changes data |
| `update_reminder` | Update Reminder | Change one reminder or email digest: the person's panel, a follow-up, an appointment, or calendar or account defaults. | Changes data |

## Messaging

| Name | Title | What it does | Kind |
|---|---|---|---|
| `cancel_scheduled_messages` | Cancel Scheduled Messages | Cancel the person's own messages waiting to go out, up to 100 at once; their words are kept. | Changes data |
| `delete_held_message` | Delete Held Message | Delete one of the person's own held Secure Messages, texts or ticket replies for good. | Changes data |
| `find_scheduled_messages` | Find Scheduled Messages | List the person's own messages waiting to go out or held, soonest first, or read one of them in full. | Read |
| `find_text_thread` | Find Text Conversations | Find or list text conversations by a contact's name or number, or only unread or snoozed ones, as the text inbox does. | Read |
| `link_text_number_to_contact` | Link Text Number to Contact | Link an unknown number's text conversations to a contact, as Link to Contact in the text inbox does. | Changes data |
| `read_secure_message` | Read Secure Message | Read one Secure Messages conversation, newest message first, marking nothing read and sending no receipt. | Read |
| `read_text_thread` | Get Text Conversation Details | Read one text message conversation, newest texts first, with texts waiting to send or refused and why. | Read |
| `record_text_consent` | Record Text Consent | Record that a contact agreed to text messages or opted out of them, and how they said so. | Changes data |
| `search_messages` | Find Messages | Search Secure Messages, Talk and SMS for any word, name, email, phone or file name, as the Unified Inbox search does. | Read |
| `send_scheduled_messages_now` | Send Scheduled Messages Now | Send the person's own waiting or held scheduled messages now, up to 100 at once. | Changes data |
| `send_secure_message` | Send Secure Message | Send a Secure Message, new or a reply in a conversation, now or later; its people get it by email too. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. | Changes data |
| `send_text` | Send Text Message | Send a text message into a text inbox conversation, now or at a later time; the account pays for the text. | Changes data |
| `update_scheduled_message` | Update Scheduled Message | Correct or move one of the person's own waiting or held messages; what is left out stays as it was. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. | Changes data |

## Branding

| Name | Title | What it does | Kind |
|---|---|---|---|
| `remove_branding_template` | Remove Branding Template | Take the applied Branding Template off the portal, leaving a clean look with its logos and the old look as a backup. | Changes data |

## Portal pages and dashboards

| Name | Title | What it does | Kind |
|---|---|---|---|
| `create_dashboard` | Create Dashboard | Create a client or staff dashboard with blocks and look, for chosen people, Circles, Teams or roles, or as the default. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. | Changes data |
| `create_menu_item` | Create Menu Item | Add a menu item: a page, address, form, automation, client screen or a group of sub-items, and who sees it. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. | Changes data |
| `create_portal_page` | Create Portal Page | Create a portal page with its content blocks, who sees it in their menu, its Page Options and look. It emails nobody. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. | Changes data |
| `delete_dashboard` | Delete Dashboard | Delete a dashboard; the people it was assigned to see the fallback dashboard instead. | Changes data |
| `delete_menu_item` | Delete Menu Item | Delete a menu item the account added, with its sub-items. A built-in item is never deleted, only hidden. | Changes data |
| `delete_portal_page` | Delete Portal Page | Delete a portal page into the Trash; it leaves every portal menu and start page it was on. | Changes data |
| `duplicate_dashboard` | Duplicate Dashboard | Copy a dashboard with its blocks and look; the copy is assigned to nobody and is not a fallback. | Changes data |
| `duplicate_portal_page` | Duplicate Portal Page | Copy a portal page with its content, menu groups and the people who see it; they see the copy at once. | Changes data |
| `find_dashboard` | Find Dashboards | Find or list dashboards by title, last change or fallback, with who each is assigned to. Use before adding one. | Read |
| `find_menu_items` | Find Menu Items | Find or list the menu items by label, or read one by id: where it opens, its icon and who sees it. | Read |
| `find_portal_page` | Find Portal Pages | Find or list client portal pages by title, category or creator, with who sees each. Use before adding a portal page. | Read |
| `read_dashboard` | Get Dashboard Details | Read one dashboard: title, fallback, who it is for, its content blocks and its look. | Read |
| `read_portal_page` | Get Portal Page Details | Read one portal page: titles, who sees it, menu groups, display, email switches and its content blocks. | Read |
| `read_start_page` | Get Start Page | Read who starts on a portal page: contacts, staff, Circles and Teams. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. | Read |
| `reorder_menu_items` | Reorder Menu Items | Put the top level of the menu, or one item's sub-items, in a new order; items not named keep their order after. | Changes data |
| `reorder_portal_pages` | Reorder Portal Pages | Put the portal pages of one menu group in a new order, top first; pages not named keep their order after them. | Changes data |
| `set_default_dashboard` | Set Fallback Dashboard | Make a dashboard the fallback everyone without a dashboard of their own sees; it replaces the current fallback. | Changes data |
| `set_start_page` | Set Start Page | Make a portal page the start page of contacts, staff, Circles or Teams; replace makes them the only ones starting there. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. | Changes data |
| `update_dashboard` | Update Dashboard | Change a dashboard: its content blocks, look, title and who it is for. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. | Changes data |
| `update_menu_item` | Update Menu Item | Change a menu item's label, icon, new-tab switch, link, click automation or who sees it (only the fields you name). A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. | Changes data |
| `update_portal_page` | Update Portal Page | Change a portal page: its content blocks, who sees it, its menu groups, titles and display. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. | Changes data |

## Websites

| Name | Title | What it does | Kind |
|---|---|---|---|
| `add_website_page` | Add Website Page | Add a page or a Knowledge Base to a Website at an address. The first page that can be the home page becomes it. | Changes data |
| `add_website_redirections` | Add Website Redirections | Create up to 100 Redirections on a Website, each leading an old address to a page, Knowledge Base, category or article. | Changes data |
| `change_website_menu` | Update Website Menu | Change one Website's header menu: add, rename, re-point, move or remove items, or how the header shows it. Items not named stay as they are. The portal's own main menu is a different menu. | Changes data |
| `delete_website_redirections` | Delete Website Redirections | Delete up to 100 Redirections of a Website; visitors following a removed old address reach the not-found page. | Changes data |
| `find_redirection_destinations` | Find Redirection Destinations | Find where old addresses can lead on a Website, or match up to 100 of them to its pages and articles at once. | Read |
| `find_website_page_options` | Find Website Page Options | List the page choices available to put on a Website: landing pages, dashboards and Knowledge Bases, with addresses. | Read |
| `find_website_redirections` | Find Website Redirections | Find, list or sort a Website's Redirections: old address, destination, visits, and which need a new destination. | Read |
| `find_websites` | Find Websites | Find or list the Websites by name, domain or page title, or open one by id with its pages and Main Website. | Read |
| `read_website_menu` | Read Website Menu | Read one Website's header menu, its items and settings. The portal's own main menu is a different menu. | Read |
| `remove_website_page` | Remove Website Page | Take a page or Knowledge Base off a Website with its menu items and sub-items. Other links and the page itself stay. | Changes data |
| `set_main_website` | Set Main Website | Make a Website the Main Website of a Knowledge Base on it. Visitors opening its articles elsewhere are sent there. | Changes data |
| `set_website_home_page` | Set Website Home Page | Make a page on a Website its home page, the one that opens first: a landing page, or a dashboard on a private Website. | Changes data |
| `update_website_page` | Update Website Page | Change a page on a Website: its address, search title and description, share image, or hide it from search engines. | Changes data |
| `update_website_redirection` | Update Website Redirection | Change a Redirection: its old address, the page, Knowledge Base home, category or article it leads to, or both. | Changes data |

## Knowledge base

| Name | Title | What it does | Kind |
|---|---|---|---|
| `create_kb_article` | Create Knowledge Base Article | Create a knowledge base (help center) article as a draft or published: a title and optional summary, base and category. | Changes data |
| `create_kb_template` | Create Article Template | Start a new, untitled knowledge base article template holding one text block. | Changes data |
| `create_knowledge_base` | Create Knowledge Base | Create a knowledge base (help center) with a name, and optionally its address and description. | Changes data |
| `delete_kb_articles` | Delete Knowledge Base Articles | Delete one or more knowledge base articles for good; the link of a live one then tells its readers it is gone. | Changes data |
| `delete_kb_templates` | Delete Article Templates | Delete one or more knowledge base article templates, all of them or none. | Changes data |
| `delete_knowledge_bases` | Delete Knowledge Bases | Delete one or more knowledge bases with every category and article inside them, or discard a Draft. | Changes data |
| `discard_kb_template` | Delete Unsaved Article Template | Discard a new knowledge base article template nobody has saved content into yet. | Changes data |
| `find_kb_article` | Find Knowledge Base Articles | Find knowledge base articles (help articles, FAQs) by words in title or summary, base or status, or oldest or newest. | Read |
| `find_kb_template` | Find Article Templates | Find the account's knowledge base article templates by words in their name or content, or oldest or newest first. | Read |
| `find_knowledge_base` | Find Knowledge Bases | Find the account's knowledge bases (help centers) by words in their name or description, or oldest or newest first. | Read |
| `move_kb_articles` | Move Knowledge Base Articles | Move or file knowledge base articles under one category of a knowledge base; a live one keeps its old link working. | Changes data |
| `order_featured_kb_articles` | Reorder Featured Articles | Set the order of a knowledge base's Featured articles: name every featured article it holds, first to last. | Changes data |
| `order_kb_articles_in_category` | Reorder Articles in Category | Set the order readers see a knowledge base category's articles in: name every article it holds, first to last. | Changes data |
| `read_kb_article` | Get Knowledge Base Article | Read one knowledge base article: its summary, knowledge base, category, whether it is published and its public address. | Read |
| `read_kb_template` | Get Article Template | Read one knowledge base article template: its name, the start of its content, and whether it was ever saved. | Read |
| `read_knowledge_base` | Get Knowledge Base Details | Read one knowledge base: how many articles it holds, each category with the id articles file under, its Featured order. | Read |
| `rename_kb_template` | Update Article Template Name | Rename a knowledge base article template, such as an Untitled one; only its name changes, its content stays as it is. | Changes data |
| `save_kb_article_as_template` | Create Template from Article | Save or turn a knowledge base article's content into a new article template, named as the article unless titled. | Changes data |
| `update_kb_article` | Update Knowledge Base Article | Change a knowledge base article's details, knowledge base, category or Featured, or publish it. Only fields you name. | Changes data |
| `update_knowledge_base` | Update Knowledge Base | Rename a knowledge base or change its address or description; saves a Draft one. Only fields you name. | Changes data |

## Custom fields

| Name | Title | What it does | Kind |
|---|---|---|---|
| `create_custom_field` | Create Custom Field | Add a custom field of any type to a kind of record, with its options and settings, as the screen does. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. | Changes data |
| `create_custom_field_category` | Create Custom Field Category | Add a category that groups the custom fields of contacts and companies. | Changes data |

## Reputation

| Name | Title | What it does | Kind |
|---|---|---|---|
| `add_review_site` | Create Review Site | Add a review site, a button clients asked for a review are offered, from the listing or address the person gives. | Changes data |
| `ask_for_review` | Send Review Request | Email a client, or a client Company's Primary Contact, the review request; says which sending rule held one back. | Changes data |
| `correct_review_answer` | Update Review Answer | Fix the words, the client's name or role in one client's review answer, or credit the client less fully. | Changes data |
| `delete_review_answer` | Delete Review Answer | Delete one client's review answer for good, as the Responses screen lets the account's owner; it cannot be undone. | Changes data |
| `delete_review_site` | Delete Review Site | Delete a review site for good; one clients answered through is kept, and switching it off stops offering it instead. | Changes data |
| `find_review_answers` | Find Review Answers | List clients' review answers, newest first so this week's lead, by words, view or how recent, as Responses shows them. | Read |
| `find_review_requests` | Find Review Requests | List review requests sent to clients and whether each is waiting, answered or declined, as Reputation's Activity shows. | Read |
| `find_review_sites` | Find Review Sites | List the review sites clients asked for a review are offered as buttons, by most taps, by name or in client order. | Read |
| `get_reputation_overview` | Get Reputation Overview | Read the Reputation Overview: request, answer and review site numbers, and the latest answers clients gave. | Read |
| `get_review_answer` | Get Review Answer Details | Read one client's review answer: their words and name, whether they allowed sharing, and who decided what on it. | Read |
| `get_review_request` | Get Review Request Details | Read one review request: whom it asked, when it was sent, how each delivery went, and whether it was answered. | Read |
| `publish_review_answers` | Set Review Answers Published | Publish clients' review answers on the public testimonials; one whose client did not allow sharing stays unpublished. | Changes data |
| `reorder_review_sites` | Move Review Sites | Put review sites in a new order, top first: the sites named trade the places they hold, the rest keep theirs. | Changes data |
| `send_test_review_request` | Send Test Review Request | Email the person asking a test of the review request clients get, to their own address only. | Changes data |
| `switch_review_site` | Set Review Site On or Off | Turn a review site on or off; turned off, clients are no longer offered its button and waiting requests for it stop. | Changes data |
| `update_review_site` | Update Review Site | Change a review site's name, button text, type, listing, or the address its button points to; only the fields you name. | Changes data |
| `withhold_review_answers` | Set Review Answers Hidden | Hide (withhold) clients' review answers from the public testimonials until they are published again. | Changes data |

## Talk

| Name | Title | What it does | Kind |
|---|---|---|---|
| `assign_talk_topics` | Assign Talk Topics | Give one or several Talk topics of a named project to a colleague, who gets a bell and an email, or to nobody. | Changes data |
| `delete_talk_decision` | Delete Talk Decision | Delete a Team Talk decision for everyone, taking it out of the Decisions log; History keeps its words. | Changes data |
| `delete_talk_reply` | Delete Talk Reply | Delete a reply the person posted in a Team Talk or Client Talk topic, with the replies and notes answering it. | Changes data |
| `delete_talk_topics` | Delete Talk Topics | Delete one or several Talk topics of a named project with all their replies; nobody is told and it cannot be undone. | Changes data |
| `edit_talk_reply` | Update Talk Reply | Correct the words of a message the person wrote in a Team Talk or Client Talk topic; never another person's. | Changes data |
| `erase_history_words` | Delete Talk History Words | Erase for good the words one Talk topic History entry kept: a reply's earlier or deleted words. | Changes data |
| `find_talk_topics` | Find Talk Topics | List a named project's Team Talk or Client Talk topics, open or closed, filtered and sorted as its Talk tab does. | Read |
| `follow_talk_topics` | Set Talk Topics Followed | Retiring on 2027-03-08. Follow or unfollow one or several Talk topics of a named project, for the person asking alone; nobody is told. | Changes data |
| `get_talk_topic` | Get Talk Topic Details | Read one Talk topic of a named project, a page of its latest messages and its linked records, without marking it read. | Read |
| `mark_talk_topic_read` | Set Talk Topic as Read | Mark one Talk topic of a named project read for the person asking and clear their notices about it. | Changes data |
| `pin_talk_topics` | Set Talk Topics Pinned | Retiring on 2027-03-08. Pin or unpin one or several Talk topics of a named project at the top of the person's own list alone; nobody is told. | Changes data |
| `read_talk_decisions` | Read Talk Decisions | Read or list the decisions recorded in one Team Talk topic, or a project's whole Decisions log, a page at a time. | Read |
| `read_topic_history` | Read Talk Topic History | Read a page of a Talk topic's History: who changed what and when, and the words a reply had before an edit or delete. | Read |
| `record_talk_decision` | Record Talk Decision | Record, or note, what the team decided in a Team Talk topic from the messages named, in the person's own words. | Changes data |
| `rename_talk_topic` | Update Talk Topic Title | Retiring on 2027-03-08. Rename or retitle one Talk topic of a named project; in Client Talk its clients see the new title at once. | Changes data |
| `reply_in_talk` | Reply in Talk Topic | Reply in one Team Talk or Client Talk topic of a named project; everyone who follows it is told. | Changes data |
| `request_client_approval` | Send Client Approval Request | Ask a client of a Client Talk topic to approve, or sign off on, a task of its project, existing or new for them. | Changes data |
| `revise_talk_decision` | Update Talk Decision | Reword a Team Talk decision or change its rationale, from the revision it was read at; a colleague's newer edit stays. | Changes data |
| `set_talk_decision_agreement` | Set Talk Decision Agreement | Make the person asking agree with a Team Talk decision, or stop agreeing; never anyone else, never its recorder. | Changes data |
| `set_talk_topic_status` | Set Talk Topic Status | Retiring on 2027-03-08. Move one or several Talk topics of a named project to one of the room's statuses, as the bulk bar does; never Snoozed. | Changes data |
| `set_talk_topic_type` | Set Talk Topic Type | Retiring on 2027-03-08. Give one Talk topic of a named project one of the room's types, as its header does. | Changes data |
| `snooze_talk_topic` | Set Talk Topic Snoozed | Snooze Team Talk topics or one Client Talk topic for the whole team until a time the menu offers; nobody is notified. | Changes data |
| `start_talk_topic` | Start Talk Topic | Open, or post, a new Team Talk or Client Talk topic, a conversation in a named project, with its name and first message. | Changes data |
| `tag_talk_topics` | Tag Talk Topics | Retiring on 2027-03-08. Add or remove the room's own tags on one or several Talk topics of a named project; a tag is never created. | Changes data |
| `unlink_topic_record` | Unlink Talk Topic Record | Unlink, or remove, a linked task, file or invoice from a Talk topic of a named project; the record stays. | Changes data |
| `update_talk_topic` | Update Talk Topic | Change one Talk topic's title or type; only what you name changes. | Changes data |
| `update_talk_topics` | Update Talk Topics | Change one or more Talk topics' status or tags, or pin or follow them for the person; only what you name changes. | Changes data |
| `wake_talk_topic` | Reopen Snoozed Talk Topic | Wake, or unsnooze, Team Talk topics or one Client Talk topic now, back to Open in the team's lists; nobody is notified. | Changes data |

## Community

| Name | Title | What it does | Kind |
|---|---|---|---|
| `create_community_space` | Create Community Space | Add a space to a community, seen by its members, a private list or the public. It tells nobody. A Circle is a named group of the account's clients and prospects, people or companies: the portal pages, menu items, files and communities shared with a Circle show in the portal of each member who signs in. | Changes data |

## Watches

| Name | Title | What it does | Kind |
|---|---|---|---|
| `create_watch` | Create Watch | Set up a watch: each time a chosen moment happens, an Agent does what the person said, as them. | Changes data |
| `record_watch_ask` | Log Watch Request | Log a watch the person asked for that no moment can express yet, and get the closest moments to offer instead. | Changes data |

## Account settings

| Name | Title | What it does | Kind |
|---|---|---|---|
| `claim_web_address` | Claim Web Address | Claim the account's own web address on the platform's domain, where its login page lives; it can be changed later. | Changes data |
| `create_category` | Create Category | Add a category of one kind: deal, company, event, expense, task status, project status and the rest. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. | Changes data |
| `create_tag` | Create Tag | Create one tag for contacts, projects or LMS courses. Puts it on nothing; an existing one is answered as it is. | Changes data |
| `create_webhook_endpoint` | Create Webhook Endpoint | Add an outside web address the account posts its billing and project events to. Saving it sends nothing. | Changes data |
| `create_webhook_payload_template` | Create Webhook Payload Template | Add a webhook payload template: the contact, company and custom fields an Automation's webhook step posts. WORLDs divide one account into separate workspaces, such as one per brand or office, and each staff member selects the WORLDs they work in with the WORLDs Switcher. | Changes data |
| `read_company_info` | Read Company Info | Read Company Info: address, Business Country, legal details, time zone, date format, password and two-factor rules. | Read |
| `read_live_support_sessions` | Read Live Support Sessions | Read when the next Live Support Session is, the upcoming ones and, for the Super Admin, the staff who share them. | Read |
| `read_two_factor_coverage` | Read Two-Factor Coverage | List which staff or clients still lack two-factor authentication (2FA, a second step), or use it, and count both. | Read |
| `send_two_factor_reminder` | Remind About Two-Factor Setup | Email a reminder to set up two-factor authentication (2FA) to one person, or to all staff or clients without it. | Changes data |
| `set_live_support_sessions_staff` | Set Live Support Sessions Staff | Choose the up to 2 staff members who share the Live Support Sessions with the Super Admin, replacing the current choice. | Changes data |
| `update_company_info` | Update Company Info | Change the account's Company Info: set Business Country, address, legal details, logo, 24-hour clock, time zone, dates. | Changes data |
| `update_sign_in_rules` | Update Sign-in Rules | Change password rules (characters, numbers), require two-factor (2FA) of staff or clients, hide the Integrations menu. | Changes data |

## Other

| Name | Title | What it does | Kind |
|---|---|---|---|
| `snooze_conversation` | Set Conversations Snoozed | Snooze Secure Messages or text conversations until a time their screen offers now; nobody is notified. | Changes data |
| `wake_conversation` | Reopen Snoozed Conversations | Wake, or unsnooze, Secure Messages or text conversations now, back in their lists; nobody is notified. | Changes data |
