# SuiteDash MCP tools

This list is generated from the live SuiteDash MCP server's tool definitions. Nobody edits it by hand.

Last updated: 2026-12-11 (UTC).

The server's own `tools/list` is always authoritative. Your A.I. app loads the live list each time it connects, and each person is offered only the tools an admin switched on for them that the account's plan includes.

More than 500 tools: 135 read and 372 that change data.

Kind: **Read** finds or reads something and changes nothing. **Changes data** creates, updates, sends or removes something in your account. **Changes data, asks first** means the person is asked to confirm in the app before the tool acts.

## Areas

- [CRM](#crm) (55)
- [Deals](#deals) (33)
- [Projects and tasks](#projects-and-tasks) (54)
- [Time tracking](#time-tracking) (22)
- [Invoicing and payments](#invoicing-and-payments) (73)
- [Expenses](#expenses) (9)
- [Documents and signatures](#documents-and-signatures) (22)
- [Support](#support) (19)
- [Marketing](#marketing) (41)
- [Forms](#forms) (3)
- [Checklists and flows](#checklists-and-flows) (20)
- [Courses](#courses) (1)
- [Quizzes](#quizzes) (7)
- [Reports](#reports) (16)
- [Staff and teams](#staff-and-teams) (16)
- [Skills](#skills) (2)
- [Silos](#silos) (2)
- [Appointments and reminders](#appointments-and-reminders) (10)
- [Messaging](#messaging) (5)
- [Branding](#branding) (1)
- [Portal pages and dashboards](#portal-pages-and-dashboards) (21)
- [Knowledge base](#knowledge-base) (20)
- [Custom fields](#custom-fields) (2)
- [Reputation](#reputation) (17)
- [Talk](#talk) (28)
- [Community](#community) (1)
- [Watches](#watches) (2)
- [Account settings](#account-settings) (5)

## CRM

| Name | Title | What it does | Kind |
|---|---|---|---|
| `activate_company` | Activate Company | Bring back an inactive company with the primary contact you name, or several with their last ones; it can email them. | Changes data, asks first |
| `add_company_tag` | Add Company Tag | Retiring on 2027-03-08; its replacement is named in _meta.replacedBy. Asks the person to confirm in the app before it acts. Give a company one or more tags (labels) by name, keeping the tags it has; a tag the account lacks is made. | Changes data |
| `add_contact_tag` | Add Contact Tag | Retiring on 2027-03-08; its replacement is named in _meta.replacedBy. Asks the person to confirm in the app before it acts. Give a contact one or more tags (labels) by name, keeping the tags it has; a tag the account lacks is made. | Changes data |
| `add_contact_to_circle` | Add Contact to Circle | Add a client or prospect to a circle; they gain its portal access and are emailed its shared files. | Changes data, asks first |
| `add_talk_note` | Add Client Talk Note | Write a staff-only note on a Client Talk topic; the client never sees it or hears of it. | Changes data, asks first |
| `apply_auto_template` | Apply Auto-Template to Record | Apply the Auto-Template an Auto-Decision Skill chose to a contact or company. | Changes data, asks first |
| `bulk_edit_follow_ups` | Update Several Follow-Ups | Set the contact, host, visibility, date, time, length or category of several follow-ups, as the list's Bulk Edit does. | Changes data, asks first |
| `claim_contact` | Claim Contact | Claim for the salesperson asking a contact or company nobody holds, as Claim on the CRM screen does. | Changes data, asks first |
| `convert_contact` | Convert Contact | Move a lead to prospect or client, or a prospect to client, as Convert on the CRM screen does; it gets a portal login. | Changes data, asks first |
| `create_circle` | Create Circle | Create a circle: its name, color, first members, who joins it by default and a synced marketing audience. | Changes data, asks first |
| `create_company` | Create Company | Add a company to the CRM, represented by an existing contact, or import an attached CSV file of companies. | Changes data, asks first |
| `create_contact` | Create Contact | Add a person to the CRM, at an existing company when the person names one, or import an attached CSV of contacts. | Changes data, asks first |
| `create_follow_up` | Create Follow-Up | Set a follow-up with a contact, as Add Follow-Up does; on their calendar, it can email them. | Changes data, asks first |
| `create_follow_up_generator` | Create Follow-Up Generator | Create a Follow-Up Generator: staff follow-ups due days or weeks after it is applied to a contact, or around a date. | Changes data, asks first |
| `create_note` | Create Note | Leave a note on a contact, a company, a project or a deal. | Changes data, asks first |
| `deactivate_contact` | Deactivate Contact | Set one contact or several inactive, closing their portal login; with for_good, delete inactive contacts for good. | Changes data, asks first |
| `delete_circle` | Delete Circle | Delete one circle, or several at once, for good; their members lose the portal access they gave. | Changes data, asks first |
| `delete_company` | Delete or Deactivate Company | Set active companies inactive, or delete inactive or idle ones for good, one or several at once, as their lists do. | Changes data, asks first |
| `delete_follow_up` | Delete Follow-Up | Delete one follow-up, or several at once, for good; they leave their calendars. | Changes data, asks first |
| `delete_note` | Delete Note | Delete one note or several, as the notes tab and the Notes list do; a note from a support ticket stays. | Changes data, asks first |
| `delete_talk_note` | Delete Client Talk Note | Delete a staff-only note the person wrote on a Client Talk topic; History keeps its words. | Changes data, asks first |
| `edit_talk_note` | Update Client Talk Note | Rewrite a staff-only note the person wrote on a Client Talk topic; never a colleague's note. | Changes data, asks first |
| `find_circle` | Find Circles | Find or list circles by name, oldest or newest first, as shown in the Circles list. Results include circle IDs. | Read |
| `find_company` | Find Companies | Find or list companies by name, category, tag, role, salesperson, coordinator, idle or inactive, oldest or newest first. | Read |
| `find_contact` | Find Contacts | Find or list contacts by name, email, role, tag, company, salesperson, coordinator, circle, custom field or when added. | Read |
| `find_follow_up` | Find Follow-Ups | Find or list follow-ups by status, category, contact, host, due dates or name, or oldest or newest first. | Read |
| `find_note` | Find Notes | Find or list notes by title on a contact, company or project, or on every one, oldest or newest first, as tabs show. | Read |
| `link_contact_to_company` | Link Contact to Company | Link a contact in no company to a company, as Add Contact on its page does; it can email them the circle's files. | Changes data, asks first |
| `merge_companies` | Merge Duplicate Companies | Merge 2 to 10 duplicate companies into one kept company, as the merge panel does; undone from Find Duplicates. | Changes data, asks first |
| `merge_contacts` | Merge Duplicate Contacts | Merge 2 to 10 duplicate contacts into one kept contact, as the merge panel does; undone from Find Duplicates. | Changes data, asks first |
| `read_circle` | Get Circle Details | Read one circle: its description, color, whether it is on, and the clients and prospects in it. | Read |
| `read_company` | Get Company Details | Read one company in full, custom fields included and its Timeline when asked, as the person asking could open it. | Read |
| `read_contact` | Get Contact Details | Read one contact in full (custom fields, companies, and its Timeline when asked) as the person asking could open it. | Read |
| `read_contact_timeline` | Read Contact Timeline | Retiring on 2027-03-08; its replacement is named in _meta.replacedBy. Read what happened lately with a contact, or a company and its people, as its Timeline shows: emails, meetings, tasks. | Read |
| `read_follow_up` | Get Follow-Up Details | Read one follow-up: contact, host, when, category, status, who sees it, whose calendars it is on. | Read |
| `read_note` | Get Note Details | Read one note (message, author, the record it is on) as the person asking would see it on its notes tab. | Read |
| `remove_all_circle_members` | Remove All Circle Members | Take every member out of one or more circles; the circles stay, and their members lose the portal access they gave. | Changes data, asks first |
| `remove_company_tag` | Remove Company Tag | Retiring on 2027-03-08; its replacement is named in _meta.replacedBy. Asks the person to confirm in the app before it acts. Take one tag off a company by its name; the company's other tags stay. | Changes data |
| `remove_contact_from_circle` | Remove Contact from Circle | Take a person out of a circle; they lose its portal access. | Changes data, asks first |
| `remove_contact_tag` | Remove Contact Tag | Retiring on 2027-03-08; its replacement is named in _meta.replacedBy. Asks the person to confirm in the app before it acts. Take one tag off a contact by its name; the contact's other tags stay. | Changes data |
| `restore_contact` | Restore Contact | Bring back one inactive contact or several, as Set Active does; one brought back alone rejoins their marketing lists. | Changes data, asks first |
| `restore_held_access` | Resume Held Access | Give back what a contact's or company's lowered or downgraded role kept on hold, once its role reaches it again. | Changes data, asks first |
| `retry_role_change_steps` | Retry Role Change Steps | Run again the steps a contact's or company's role change owes that failed or stalled, as Retry in Profile History does. | Changes data, asks first |
| `send_portal_invite` | Send Portal Invitation | Email a prospect or client their portal invitation, or send it again until it is accepted. | Changes data, asks first |
| `set_circle_status` | Set Circle Status | Switch one circle, or several at once, on or off; off takes its portal access from its members. | Changes data, asks first |
| `set_company_primary_contact` | Set Company Primary Contact | Make a contact the primary contact who may act for a company, as its page does; it can email them that they now do. | Changes data, asks first |
| `set_contact_salespeople` | Set Contact Salespeople | Retiring on 2027-03-08; its replacement is named in _meta.replacedBy. Asks the person to confirm in the app before it acts. Set a contact's primary salesperson and the other salespeople (sales reps) it is shared with, or unassign them. | Changes data |
| `set_follow_up_status` | Set Follow-Up Status | Mark one follow-up done, running its automations, or not done; or several, as the Follow-Ups list does, running none. | Changes data, asks first |
| `unassign_all_from_circle` | Remove All Members from Circle | Take every member out of a circle; they all lose its portal access. | Changes data, asks first |
| `unlink_contact_from_company` | Unlink Contact from Company | Unlink a contact from their company, as Remove on its contact list does; they leave the company's circle. | Changes data, asks first |
| `update_circle` | Update Circle | Change a circle's name, description, color, whether new clients or prospects join it, and its synced audience. | Changes data, asks first |
| `update_company` | Update Company | Change a company's details, logos, address, temporary email, circles, WORLDs, tags or Custom Fields; Bulk Edit several. | Changes data, asks first |
| `update_contact` | Update Contact | Change a contact's details, picture, address, tags, salespeople, coordinator, WORLDs or Custom Fields; Bulk Edit many. | Changes data, asks first |
| `update_follow_up` | Update Follow-Up | Change or reschedule a follow-up to another day or time, only the fields you name; its calendars follow. | Changes data, asks first |
| `update_note` | Update Note | Change a note's message, title or date, keep it a draft or publish it, and email it to its readers; who sees it stays. | Changes data, asks first |

## Deals

| Name | Title | What it does | Kind |
|---|---|---|---|
| `add_deal_note` | Add Deal Note | Add a note to a deal, as its Notes box does, such as what was said on a call; it is filed with the deal's client. | Changes data, asks first |
| `apply_deal_generator` | Apply Deal Generator | Create one deal for a contact from a deal generator's settings, in the generator's pipeline and stage. | Changes data, asks first |
| `bulk_delete_deals` | Delete Several Deals | Delete several or all deals at once, named or matching the Deals list's filters; they leave every board and list. | Changes data, asks first |
| `bulk_edit_deals` | Update Several Deals | Set close date, stage, chance of winning, won/lost and more on several or all deals, named or by the Deals filters. | Changes data, asks first |
| `change_deal_automations` | Update Deal Automations | Add, change, switch off or on, remove or reorder the automation steps of a deal stage, a deal or a deal generator. Every automation step it can add or change is listed under operations, in action, and each step's fields in settings. | Changes data, asks first |
| `close_deal` | Close Deal | Close a deal as won or lost, marking the sale won or the opportunity lost. | Changes data, asks first |
| `create_deal` | Create Deal | Add a new sales deal (opportunity) for a contact in a pipeline: its value, expected close and stage. Every automation step it can add is listed under automations, in action, and each step's fields in data. | Changes data, asks first |
| `create_deal_generator` | Create Deal Generator | Create a Deal Generator: a reusable deal template with a set amount, currency, pipeline and stage. Opens no deal. Every automation step it can add is listed under automations, in action, and each step's fields in data. | Changes data, asks first |
| `create_pipeline` | Create Pipeline | Create a sales pipeline in a currency the account offers, with its stages in order, each with a likelihood of winning. | Changes data, asks first |
| `delete_deal` | Delete Deal | Delete a deal for good; it leaves the pipeline board and the Deals list. | Changes data, asks first |
| `delete_deal_exports` | Delete Deal Exports | Delete deals exports and their files from the Export List; one still running for under a day is kept. | Changes data, asks first |
| `delete_deal_generators` | Delete Deal Generators | Delete deal generators from a pipeline; forms and automations using them stop creating deals, existing deals stay. | Changes data, asks first |
| `delete_deal_note` | Delete Deal Note | Delete a note on a deal, as the note's Delete on the deal does. | Changes data, asks first |
| `delete_pipelines` | Delete Pipelines | Delete pipelines with their stages and stage automations; their deal generators move to another pipeline. | Changes data, asks first |
| `find_deal` | Find Deals | Find, list or sort deals by title, contact, pipeline, stage, category, close date, amount, result, followed or age. | Read |
| `find_deal_exports` | Find Deal Exports | List deals exports with their state, progress, failure reason and download link, by file name, day or status. | Read |
| `find_deal_generator` | Find Deal Generators | Find, list or sort Deal Generators by title, value, category, pipeline or stage, with the deals each one creates. | Read |
| `find_pipeline` | Find Pipeline | Find or list sales pipelines by words in their name or stage names, with stage counts. Use before reading a pipeline. | Read |
| `mark_deal_activity_read` | Set Deal Activity as Read | Mark all deal activity as read for the person asking, clearing their unread count; nobody else's count changes. | Changes data, asks first |
| `move_deal` | Move Deal | Move a deal to another stage of its pipeline, which runs that stage's automations. | Changes data, asks first |
| `read_deal` | Get Deal Details | Read one deal: likelihood, amount, stage and time in each, won or lost, close date, contact, followers, paged history. | Read |
| `read_deal_activity` | Read Deal Activity | Read the latest activity on deals the person follows: moves, wins, losses and changes, newest first. | Read |
| `read_deal_forecast` | Read Deal Forecast | Read a pipeline forecast by month: open, weighted, won and forecast, by currency, with share and open pipeline. Each figure held in more than one currency also lists what it holds in each currency. Each month gives its share: the forecast as a whole percent of everything open and won that month, left empty when the month is empty or holds money that could not be converted. The open pipeline is every undecided deal of the pipeline and its worth, as the forecast's header shows it. | Read |
| `read_deal_notes` | Read Deal Notes | Read the notes on one deal, newest first, as its Notes list shows them: words, writer, date, who may read them. | Read |
| `read_pipeline` | Read Pipeline | Read a sales pipeline: its stages in order with likelihood, deal count and automations, and the board's column totals. | Read |
| `reopen_deal` | Reopen Deal | Reopen a won or lost deal, so it is open again in its stage. | Changes data, asks first |
| `set_default_pipeline` | Set Default Pipeline | Make a pipeline the account's default, the one new deals and the Deals board open on. | Changes data, asks first |
| `start_deals_export` | Start Deals Export | Export deals to a spreadsheet emailed to the person alone: searched, picked by id, or by pipeline, stage, date or value. | Changes data, asks first |
| `unfollow_deal` | Unfollow Deal | Stop the person asking following a deal, as its Stop Following does; everyone else keeps following it. | Changes data, asks first |
| `update_deal` | Update Deal | Edit a deal's title, description, value, close date, contact, followers or win chance, or move it to another pipeline. | Changes data, asks first |
| `update_deal_generator` | Update Deal Generator | Change a deal generator's titles, value, stage in its pipeline, category, due date, followers or Worlds. | Changes data, asks first |
| `update_deal_note` | Update Deal Note | Change the words of a note on a deal, as the note's Edit on the deal does. Who may read it is not touched. | Changes data, asks first |
| `update_pipeline` | Update Pipeline | Rename a pipeline, change its description or currency, or add, rename, reorder or remove stages or set their likelihood. | Changes data, asks first |

## Projects and tasks

| Name | Title | What it does | Kind |
|---|---|---|---|
| `add_subtask` | Add Subtask | Add a subtask (a checklist step) under a task named by its title or id; it goes to that task's assignee. | Changes data, asks first |
| `add_task_follower` | Add Task Follower | Retiring on 2027-03-08; its replacement is named in _meta.replacedBy. Asks the person to confirm in the app before it acts. Add an eligible person to a task by user ID. Followers receive the task's comments. | Changes data |
| `apply_project_template` | Apply Task Template to Project | Apply one of the account's task templates to a project, dated from a chosen day. | Changes data, asks first |
| `archive_project` | Archive Project | Archive a project off the Projects list. It can be restored. | Changes data, asks first |
| `archive_work_request` | Archive Work Request | Archive a client's work request, moving it off the Work Requests list. It can be restored. | Changes data, asks first |
| `bill_task` | Bill Task | Bill a task: put it on a new or draft invoice or accumulating generator as a $0.00 line; takes no amount or due date. | Changes data, asks first |
| `comment_on_task` | Comment on Task | Post a comment on a task, named by its title or id; its assignee and followers are told. | Changes data, asks first |
| `convert_task_to_re_task` | Convert Task to Contact RE: Task | Make a task an RE: Task, a task related to a CRM contact or company: it is retitled "RE: name:" and leaves its project. | Changes data, asks first |
| `convert_work_request_to_estimate` | Convert Work Request to Estimate | Convert a work request into a new or existing estimate or quote; items become lines, and the client may be emailed. | Changes data, asks first |
| `convert_work_request_to_invoice` | Convert Work Request to Invoice | Convert a work request into a new or existing invoice; items become lines, and the client may be emailed a link. | Changes data, asks first |
| `convert_work_request_to_project` | Convert Work Request to Project | Convert a work request into a new or existing project; items become tasks, and the client may be emailed a link. | Changes data, asks first |
| `create_project` | Create Project | Start a project for a client. Dates are written the way this account writes them. | Changes data, asks first |
| `create_project_generator` | Create Project Generator | Create a project generator: projects it makes on demand or on a schedule, with tasks, folders, people and automations. | Changes data, asks first |
| `create_recurring_task` | Create Recurring Task | Retiring on 2027-03-08; its replacement is named in _meta.replacedBy. Asks the person to confirm in the app before it acts. Raise a new task that repeats every so often (daily, weekly, monthly or yearly) with a new task's inputs. | Changes data |
| `create_task` | Create Task | Raise a task, once or repeating, never a subtask: project, phase, type, dates, tags, followers, waiting link, price. | Changes data, asks first |
| `create_task_template` | Create Task Template | Create a Task Template: reusable phases and tasks a project or project generator starts with. | Changes data, asks first |
| `delete_project` | Delete Project | Delete a project as the person asking could on the project screen. Its tasks, files and phases are retired with it. | Changes data, asks first |
| `delete_project_generator` | Delete Project Generator | Delete a Project Generator: it leaves the list and its schedule stops; projects it already made stay. | Changes data, asks first |
| `delete_subtask` | Delete Subtask | Delete one subtask (a checklist step) of a task, each named by its title or id. It can be restored. | Changes data, asks first |
| `delete_task` | Delete Task | Delete a task, as the person asking could on the task screen. Its files and subtasks go with it. | Changes data, asks first |
| `delete_task_comment` | Delete Task Comment | Delete a comment the person wrote on a task, by its id, its words, or else their newest; never the Agent's own. | Changes data, asks first |
| `delete_work_request` | Delete Work Request | Delete a client's work request to the Trash, as its Delete does; its attachments go for good. | Changes data, asks first |
| `duplicate_project` | Duplicate Project | Start a copy of a project with its tasks and team; it is made in the background. | Changes data, asks first |
| `find_project` | Find Projects | Find or list visible projects by name, oldest or newest first. Results include project IDs. | Read |
| `find_project_generator` | Find Project Generators | Find or list Project Generators by their name or the project name each gives, with whether it still needs setup. | Read |
| `find_task` | Find Tasks | Find or list visible tasks by title or project, oldest or newest first. Results include task IDs. | Read |
| `find_work_request` | Find Work Requests | Find clients' work requests by name, client, status or day they came in, newest or oldest first: what awaits triage. | Read |
| `link_task_start_date` | Link Task Start Date | Retiring on 2027-03-08; its replacement is named in _meta.replacedBy. Asks the person to confirm in the app before it acts. Link a task's Start Date to the Due Date of another task in its project, with days of lag after it, or before. | Changes data |
| `make_tasks_from_messages` | Create Tasks from Talk Messages | Turn chosen messages of a project's Talk topic into tasks, as its work panel does; the assignee is told. | Changes data, asks first |
| `move_subtask` | Move Subtask | Move one subtask (a checklist step) of a task to another place in its list, or put it first; 1 is the top. | Changes data, asks first |
| `read_project` | Get Project Details | Read one project as the person asking could open it: open tasks, Custom Fields, and who its tasks can be assigned to. | Read |
| `read_project_generator` | Read Project Generator | Read a Project Generator as its view shows it: project name, status, dates, description, teams, leader and economics. | Read |
| `read_task` | Get Task Details | Read one task in full, its project and who it is assigned to, when the person asking sees it on one of their task lists. | Read |
| `read_work_request` | Get Work Request Details | Read one client's work request: what was asked, its items, answers, messages, price and what it converted to. | Read |
| `remove_task_dependency` | Remove Task Dependency | Retiring on 2027-03-08; its replacement is named in _meta.replacedBy. Asks the person to confirm in the app before it acts. Remove a task's dependency, so it no longer waits on the other task, hidden or locked. | Changes data |
| `remove_task_follower` | Remove Task Follower | Retiring on 2027-03-08; its replacement is named in _meta.replacedBy. Asks the person to confirm in the app before it acts. Remove one person from a task's followers; subtasks they hold go back to its assignee only with return_held_subtasks. | Changes data |
| `remove_task_recurrence` | Remove Task Recurrence | Stop a recurring task: it no longer repeats or recurs, and the copies already made stay. | Changes data, asks first |
| `restore_project` | Restore Archived Project | Bring an archived project back onto the Projects list. | Changes data, asks first |
| `restore_subtask` | Restore Subtask | Bring back a deleted subtask (a checklist step) of a task, each named by its title or id. | Changes data, asks first |
| `restore_work_request` | Restore Archived Work Request | Bring an archived work request back to the Work Requests list, in the status it held. | Changes data, asks first |
| `set_project_status` | Set Project Status | Retiring on 2027-03-08; its replacement is named in _meta.replacedBy. Asks the person to confirm in the app before it acts. Set a project's status to one of the account's own; Completed finishes it. | Changes data |
| `set_task_dependency` | Set Task Dependency | Retiring on 2027-03-08; its replacement is named in _meta.replacedBy. Asks the person to confirm in the app before it acts. Make a task wait on another of its project: hide or lock it from edits until that one reaches a status, e.g. Completed. | Changes data |
| `set_task_priority` | Set Task Priority | Retiring on 2027-03-08; its replacement is named in _meta.replacedBy. Asks the person to confirm in the app before it acts. Set a task's priority (urgent, high, normal, low or the account's own) by its title or id. | Changes data |
| `set_task_recurrence` | Set Task Recurrence | Make a task recur, repeat or come back every day, week, month or year (daily, weekly, monthly, yearly), or change it. | Changes data, asks first |
| `set_task_time_spent` | Set Task Time Spent | Retiring on 2027-03-08; its replacement is named in _meta.replacedBy. Asks the person to confirm in the app before it acts. Set a task's Time Spent to the hours given, or to the time tracked on it by its timers. | Changes data |
| `undo_task_change` | Undo Task Change | Take back the person's latest change of a task, as its Undo does, unless someone changed it again since. | Changes data, asks first |
| `unlink_re_task` | Unlink RE: Task from Contact | Unlink an RE: Task, a task related to a CRM contact or company, from that contact or company; it keeps its title. | Changes data, asks first |
| `unlink_task_start_date` | Unlink Task Start Date | Retiring on 2027-03-08; its replacement is named in _meta.replacedBy. Asks the person to confirm in the app before it acts. Unlink a task's Start Date from the other task's Due Date it follows; the task keeps its dates. | Changes data |
| `update_project` | Update Project | Change a project's status, details, leader, rate, billing, Custom Fields; add assigned people (emailed) or remove them. | Changes data, asks first |
| `update_project_generator` | Update Project Generator | Change a Project Generator as its edit form saves it: words, status, due dates, people, tasks, rates, Worlds, schedule. | Changes data, asks first |
| `update_subtask` | Update Subtask | Tick, reopen, rename or reassign one subtask (a checklist step) of a task, each named by its title or id. | Changes data, asks first |
| `update_task` | Update Task | Complete a task, hand it over, move its dates, project or phase; link, tag; set priority, time, rate, followers, lock. | Changes data, asks first |
| `update_task_comment` | Update Task Comment | Rewrite a comment the person wrote on a task, by its id, its words, or else their newest; never the Agent's own. | Changes data, asks first |
| `update_work_request` | Update Work Request | Change a work request's details, add or change its lines and Custom Fields while it is open or waiting for payment. | Changes data, asks first |

## Time tracking

| Name | Title | What it does | Kind |
|---|---|---|---|
| `act_on_timers` | Update Several Timers | Complete, pause, resume, stop, delete, restore or move one or more timers to other work; each skipped one says why. | Changes data, asks first |
| `add_time_entry` | Add Time Entry | Add a stretch to a timer, finished or billed too; start and end are required, and a counting timer is refused. | Changes data, asks first |
| `bill_timer` | Bill Timer | Bill one timer's time as its pricing preview showed, whole sittings per rate; a changed price or selection prevents it. | Changes data, asks first |
| `bill_timers` | Bill Several Timers | Bill several timers onto one document as their preview showed, whole sittings per rate; a changed price prevents it. | Changes data, asks first |
| `delete_time_entry` | Delete Time Entry | Delete a timer's stretches by ID, none if any is running or invoiced; or whole sittings, only their unbilled stretches. | Changes data, asks first |
| `delete_timer` | Delete Timer | Delete a timer by its title or id; one with any invoiced time is refused. | Changes data, asks first |
| `find_timer` | Find Timers | Find time-tracking timers by title, client, project, task, status, billing or owner, or oldest or newest first. | Read |
| `finish_timer` | Complete Timer | Retiring on 2027-03-08; its replacement is named in _meta.replacedBy. Asks the person to confirm in the app before it acts. Complete a paused or stopped timer by title or id, stopping a held sitting first; a counting or empty one is refused. | Changes data |
| `log_time` | Log Time | Log a past time entry, with start and end, on a task or project as a new paused timer, at the person's own rate. | Changes data, asks first |
| `mark_timer_billed` | Set Timer as Billed | Mark a timer billed with no invoice, for time invoiced elsewhere; cannot be undone. | Changes data, asks first |
| `pause_timer` | Pause Timer | Retiring on 2027-03-08; its replacement is named in _meta.replacedBy. Asks the person to confirm in the app before it acts. Pause a counting timer by title or id; its sitting is held, so resuming continues it and stopping ends it. | Changes data |
| `preview_timer_billing` | Preview Timer Billing | Price billing one timer, or several together, as whole sittings per rate: the charge, or why refused; bills nothing. | Read |
| `read_timer` | Get Timer Details | Read one timer: tracked time, rate, money, what it is for, and its entries, each with worked time, pauses and amount. | Read |
| `read_timesheet_week` | Read Timesheet Week | Read a person's week: each day's time and the timers the asker can see behind it: counting, paused, stopped, completed. | Read |
| `repoint_timer` | Move Timer to Other Work | Retiring on 2027-03-08; its replacement is named in _meta.replacedBy. Asks the person to confirm in the app before it acts. Point a timer at a different task, project or client, or at nothing; its time moves too and its status stays. | Changes data |
| `restore_time_entry` | Restore Deleted Time Entry | Put back stretches deleted from a timer in the last ten minutes, by id; a sitting by the time_entries its delete gave. | Changes data, asks first |
| `restore_timer` | Restore Deleted Timer | Bring a deleted timer back onto the Timers page by its title or id, with its time entries. | Changes data, asks first |
| `resume_timer` | Resume Timer | Retiring on 2027-03-08; its replacement is named in _meta.replacedBy. Asks the person to confirm in the app before it acts. Resume a paused, stopped or completed timer by title or id; a paused one continues its sitting, others start a new one. | Changes data |
| `set_timer_day` | Set Timer Hours for One Day | Set a timer's hours for a day, like 3.5, paused or stopped alike; refused below its billed hours or on a day it runs. | Changes data, asks first |
| `start_timer` | Start Timer | Start a timer counting now in the person's own name at their own rate (takes no rate), beside any already counting. | Changes data, asks first |
| `update_time_entry` | Update Time Entry | Correct a timer stretch by ID, or a whole sitting's unbilled time, which can permanently delete stretches it passes. | Changes data, asks first |
| `update_timer` | Update Timer | Rename a timer, change its rate, note or billable switch, or tag it and take off tags; a new rate reprices tracked time. | Changes data, asks first |

## Invoicing and payments

| Name | Title | What it does | Kind |
|---|---|---|---|
| `adjust_client_balance` | Adjust Client Balance | Add, subtract or set a client's prepaid credit, hours or sessions by balance ID. | Changes data, asks first |
| `apply_proposal_generator` | Apply Proposal Generator | Make one Proposal for a contact from a Proposal Generator, assigned to the contact's portal login. | Changes data, asks first |
| `approve_estimate` | Approve Estimate | Record a client's acceptance of an open estimate; emails its owner, runs item automations, converts if set to. | Changes data, asks first |
| `archive_estimate` | Archive Estimate | Archive an estimate, moving it off the Estimates list with its status kept; it can be restored. | Changes data, asks first |
| `archive_invoice` | Archive Invoice | Archive an invoice, moving it off the Invoices list with its status kept; it can be restored. | Changes data, asks first |
| `cancel_subscription` | Cancel Subscription | Cancel a subscription for good: it can email the client, fire the webhook and end paid and course access. | Changes data, asks first |
| `convert_estimate_to_invoice` | Convert Estimate to Invoice | Turn an approved estimate into an open, numbered invoice; emails the client only if the estimate is set to. | Changes data, asks first |
| `create_accumulating_generator` | Create Accumulating Invoice Generator | Create an accumulating invoice generator: repeat rule, lines, billing options, applied or direct. Issues nothing. | Changes data, asks first |
| `create_addon` | Create Add-on | Add an add-on: an extra clients can choose beside the Items and packages it is offered with, one-time or on a plan. | Changes data, asks first |
| `create_estimate` | Create Draft Estimate | Draft an estimate: a quote, not a bill. It is never sent. | Changes data |
| `create_estimate_generator` | Create On-Demand Estimate Generator | Create a reusable On-Demand Estimate Generator template with its lines and options. Not an estimate; it sends nothing. | Changes data, asks first |
| `create_invoice_draft` | Create Draft Invoice | Draft an invoice for a client. It is never sent; a person decides that. | Changes data |
| `create_invoice_generator` | Create On-Demand Invoice Generator | Create an On-Demand Invoice Generator with its lines and billing options. It issues, emails and charges nothing. | Changes data, asks first |
| `create_item` | Create Item | Add an Item, a tax or a discount to the account's catalog, offered by every invoice and estimate picker. | Changes data, asks first |
| `create_package` | Create Package | Add a package: Items and add-ons sold together at one price, one-time or on a subscription plan. | Changes data, asks first |
| `create_price_bump` | Create Price Bump | Add a price bump: a one-time extra offered at checkout and in proposals beside the Items it is offered with. | Changes data, asks first |
| `create_proposal` | Create Draft Proposal | Draft a proposal: a document of pages, not a bill. It is never sent. | Changes data |
| `create_proposal_generator` | Create Proposal Generator | Create a proposal generator: written pages, its value and options, draft or Open. Sends nothing. | Changes data, asks first |
| `create_recurring_generator` | Create Recurring Invoice Generator | Create a recurring invoice generator: lines, repeat rule, billing options, applied or direct. Issues nothing. | Changes data, asks first |
| `create_sales_room_generator` | Create Sales Room Generator | Add a draft Sales Room Generator with its pages, its On Generation delivery and who is told when a room is viewed. | Changes data, asks first |
| `create_subscription_plan` | Create Subscription Plan | Create a subscription plan: a price billed every N days, weeks, months or years, with an optional trial. Charges nobody. | Changes data, asks first |
| `delete_estimate` | Delete Draft Estimate | Delete a draft estimate as the estimate list's Delete lets the person asking. One already sent or approved stays. | Changes data, asks first |
| `delete_invoice_draft` | Delete Draft Invoice | Delete a draft invoice as the invoice list's Delete lets the person asking. Anything already sent or paid stays. | Changes data, asks first |
| `delete_item` | Delete Item | Delete a saved item no longer sold, with its automations; lines already on invoices stay. Never a tax or a discount. | Changes data, asks first |
| `delete_proposal` | Delete Draft Proposal | Delete a draft proposal as the proposal list's Delete lets the person asking. One already sent or signed stays. | Changes data, asks first |
| `delete_proposal_generator` | Delete Proposal Generator | Delete a Proposal Generator for good; Proposals it already made stay, and forms and automations stop starting it. | Changes data, asks first |
| `duplicate_estimate` | Duplicate Estimate | Copy an estimate into a new draft with the same lines, people and custom fields. Nothing is sent. | Changes data |
| `duplicate_invoice` | Duplicate Invoice | Copy an invoice into a new draft with the same lines and custom fields. Nothing is sent. | Changes data |
| `duplicate_proposal` | Duplicate Proposal | Copy a proposal into a new draft with the same pages, people and automations. Nothing is sent. | Changes data |
| `duplicate_proposal_generator` | Duplicate Proposal Generator | Copy a Proposal Generator into a new draft with the same pages, options and automations. Nothing is sent. | Changes data |
| `find_estimate` | Find Estimates | Find or list estimates by title, number, client, status, valid-until date, total or viewed date, oldest or newest first. | Read |
| `find_invoice` | Find Invoices | Find or list visible invoices by title, number or client, oldest or newest first. Results include invoice IDs. | Read |
| `find_invoice_generators` | Find On-Demand Invoice Generators | Find or list On-Demand Invoice Generators by title, or read one by id with its lines and billing settings. | Read |
| `find_item` | Find Items | Find or list catalog items by name, oldest or newest first, as the invoice and estimate line picker offers them. | Read |
| `find_payment` | Find Payments | Find or list payments received on invoices and subscriptions by payer, method, day, transaction id or when recorded. | Read |
| `find_proposal` | Find Proposals | Find or list proposals by title, client, status, valid-until date, value or owner, oldest or newest first. | Read |
| `find_proposal_generators` | Find Proposal Generators | Find or list Proposal Generators by title, or read one by id: status, options, value source and notification switch. | Read |
| `find_sales_room` | Find Sales Rooms | Find or list prospects' Sales Rooms (private links to a sales page design) by contact, design, status, oldest or newest. | Read |
| `find_subscription` | Find Subscriptions | Find or list clients' recurring subscriptions by number, client, plan or status, oldest or newest first. | Read |
| `generate_sales_room` | Generate Sales Room for Contact | Generate a contact's own Sales Room from a design and, as the design says, email them its private link. | Changes data, asks first |
| `link_invoice_to_topic` | Link Invoice to Client Talk | Link one of the client's own invoices to a Client Talk topic of a named project; nobody is told. | Changes data, asks first |
| `list_client_balances` | Find Client Balances | List every client with credit, hours or sessions on account, the low ones too. | Read |
| `reactivate_sales_room` | Activate Revoked Sales Room | Reactivate a revoked Sales Room so the prospect's same link works again. | Changes data, asks first |
| `read_client_balance` | Get Client Balances | See what a client holds on account and its history: credit, prepaid hours, sessions left. Give the client's name or id. | Read |
| `read_estimate` | Get Estimate Details | Read one estimate: lines, totals, paid, balance due, notes and Custom Fields, when the person's estimate list shows it. | Read |
| `read_invoice` | Get Invoice Details | Read one invoice: lines, totals, paid, balance due, notes and Custom Fields, when the person's invoice list shows it. | Read |
| `read_item` | Get Item Details | Read one catalog item (rate, quantity, discount, tax, descriptions, pricing options) as the Items screen shows it. | Read |
| `read_payment` | Get Payment Details | Read one payment: its amount, method, day, status, payer, the invoice it paid and its transaction id. | Read |
| `read_proposal` | Get Proposal Details | Read one proposal (status, value, valid until, recipients, pages, reminders) when the person sees it on the list. | Read |
| `read_sales_room` | Get Sales Room Details | Read one Sales Room: its prospect, design, active or revoked status, private link, when they last opened it. | Read |
| `read_subscription` | Get Subscription Details | Read one client's subscription: what it bills, how often, next bill date, status, tax, discount and its payment log. | Read |
| `read_subscription_log` | Read Subscription Payment Log | Retiring on 2027-03-08; its replacement is named in _meta.replacedBy. Read why a subscription's payment failed: its payment attempts and the payment error its log window shows. | Read |
| `record_payment` | Record Invoice Settlement | Record a completed invoice settlement without collecting funds. May send receipts, run automations, or grant access. The entry uses a manual payment type configured for the account and reduces the invoice balance by the recorded amount. If the amount is omitted, the tool can apply the full eligible balance. When accounting sync is configured, the settlement can also be sent to the connected accounting system. | Changes data, asks first |
| `release_invoice_as_open` | Release Invoice as Open | Reopen an Error invoice, deleting recovery and unconfirmed payments; payment-due reminders email the client until paid. | Changes data, asks first |
| `release_invoice_as_paid` | Release Invoice as Paid | For an Error invoice whose charge went through: record its recovery payment and set it paid; paid automations may run. | Changes data, asks first |
| `resend_invoice` | Resend Invoice | Email an open or partly paid invoice to its client again, as a reminder to pay it. | Changes data, asks first |
| `resend_proposal` | Resend Proposal | Email an open proposal to its client again, as its row's Send or Resend does. Names who is emailed. | Changes data, asks first |
| `restore_estimate` | Restore Archived Estimate | Bring an archived estimate back to the Estimates list, in the status it had or Open when none was kept. | Changes data, asks first |
| `restore_invoice` | Restore Archived Invoice | Bring an archived invoice back to the Invoices list, in the status it had or the one its payments imply. | Changes data, asks first |
| `reverse_balance_entry` | Undo Balance Entry | Reverse one entry on a client's balance (credit, hours, sessions), once, with a note the client sees. | Changes data, asks first |
| `revoke_sales_room` | Revoke Sales Room | Revoke a prospect's Sales Room link so it stops working; it can be reactivated later. | Changes data, asks first |
| `send_estimate` | Send Estimate | Send an estimate to the people on it: a draft opens, and each of them is emailed it to approve. | Changes data, asks first |
| `send_invoice` | Send Invoice | Send a draft invoice to its client: it opens, takes its number and the client is emailed it to pay. | Changes data, asks first |
| `set_invoice_late_fee_exemption` | Set Invoice Late Fee Exemption | Stop late fees on an open or partially paid invoice (exempt true), or resume them (exempt false). | Changes data, asks first |
| `update_estimate` | Update Draft Estimate | Change a draft estimate's title, due date, amount, client Note or Custom Fields, as the person's estimate screen allows. | Changes data, asks first |
| `update_invoice_draft` | Update Draft Invoice | Change a draft invoice's title, due date, amount, client Note or Custom Fields, as the person's invoice screen allows. | Changes data, asks first |
| `update_invoice_generator` | Update On-Demand Invoice Generator | Change an On-Demand Invoice Generator as its edit form saves it. It issues, emails and charges nothing. | Changes data, asks first |
| `update_item` | Update Item | Change a saved item's fields, pricing options, discount or tax; only what you name. Invoiced lines keep their price. | Changes data, asks first |
| `update_proposal` | Update Draft Proposal | Change a draft proposal's title or due date, as the proposal editor lets the person asking. Its pages are not touched. | Changes data, asks first |
| `update_proposal_generator` | Update Proposal Generator | Change a Proposal Generator as its edit screen saves it: title, value and options, Worlds, switches, draft or Open. | Changes data, asks first |
| `update_subscription` | Update Subscription | Change a subscription's quantity, rate, discount, tax, next bill date or billing cycle; never its client or plan. The client can see the updated billing terms. If billing was paused because the amount was below the payment processor's minimum, an edit that meets the minimum can resume automatic billing. A future billing date can also resume scheduled billing if the date change clears a stale payment verification hold. Saving the edit does not initiate an immediate charge. | Changes data, asks first |
| `void_invoice` | Void Invoice | Void an open or partly paid invoice: payments reversed, credit returned, QuickBooks voided; nothing refunded or emailed. | Changes data, asks first |
| `waive_invoice_late_fee` | Waive Collected Late Fee | Waive a late fee already collected on a paid invoice; nothing is refunded and the invoice is left overpaid by it. | Changes data, asks first |

## Expenses

| Name | Title | What it does | Kind |
|---|---|---|---|
| `bill_expense` | Bill Expense | Bill an unbilled expense to its client on a new draft invoice, never sent; it marks the expense Invoiced. | Changes data, asks first |
| `create_expense` | Create Expense | Record a one-time expense: what it was, its amount, currency, date and lines, and a client and project to bill it to. | Changes data |
| `create_expense_generator` | Create Recurring Expense | Record a recurring expense: its amount, lines, client and project to bill, and how often it repeats from a start date. | Changes data, asks first |
| `delete_expense` | Delete Expense | Delete an expense for good; one already billed on an invoice is never deleted. | Changes data, asks first |
| `duplicate_expense` | Duplicate Expense | Copy an expense into a new draft with the same lines. Nothing is billed. | Changes data |
| `find_expense` | Find Expenses | Find or list business expenses (costs, receipts) by title, client, status, date or total, oldest or newest first. | Read |
| `make_expense_recurring` | Convert Expense to Recurring | Turn a one-time expense into a recurring expense on a schedule: a recurring copy, left as a draft. | Changes data, asks first |
| `read_expense` | Get Expense Details | Read one expense: its cost lines, total, billed or unbilled, who it is assigned to, receipt date, recurring schedule. | Read |
| `update_expense` | Update Expense | Edit an expense (title, amount, date, billable, client, project, currency, category, lines); only the fields you name. | Changes data, asks first |

## Documents and signatures

| Name | Title | What it does | Kind |
|---|---|---|---|
| `create_document_from_template` | Create Document from Template | Make a draft document from a template for a client. It emails nobody; sending it is another step. | Changes data, asks first |
| `create_document_generator` | Create Document Generator | Create a document generator with its text and default signers, a draft under Signing Identities. It sends nothing. | Changes data, asks first |
| `create_file_request` | Create file request | Create a File Request: a page where people upload files into a folder. Emails the people named; with none, asks nobody. | Changes data, asks first |
| `create_folder_generator` | Create Folder Generator | Create a Folder Generator: a reusable folder tree for contacts, companies, staff or projects. Applies to nobody now. | Changes data, asks first |
| `create_signing_identity` | Create Signing Identity | Add a Signing Identity for document generators to copy: a staff member, the client, or someone named later. | Changes data |
| `delete_document` | Delete Document | Delete a draft, completed form or voided document for good. One out for signature or completed stays. | Changes data, asks first |
| `download_document_pdf` | Get Document PDF | Get a document's PDF link and, for an uploaded PDF, its signed-copy page; other PDFs already hold the signatures. | Read |
| `find_documents` | Find Documents | Find contracts and other documents sent for signature, and drafts, by title, the person, a signer or signing status. | Read |
| `find_signing_identities` | Find Signing Identities | List the Signing Identities that document generators copy, with each one's type and how many generators use it. | Read |
| `preview_document_template` | Preview Document Template | Show a document template's text filled in for one client, without making a document. | Read |
| `read_document` | Get Document Details | Read one document: its status, who it is for, its generator, and each signer, signed or still waiting. | Read |
| `read_document_template_fields` | Read Document Template Fields | List the fields and each signer's signature spots a document template's text can hold, and if it is ready for signing. | Read |
| `remind_document_signers` | Remind Document Signers | Remind a document's waiting signers to sign: each one still asked is emailed a reminder now. | Changes data, asks first |
| `remove_signing_identity` | Remove Signing Identity | Take a Signing Identity off the list. Generators and documents that copied it keep their copy. | Changes data, asks first |
| `rename_signing_identity` | Update Signing Identity | Rename a Signing Identity. Its type stays, and generators keep the name they copied. | Changes data, asks first |
| `resend_document` | Resend Document for Signature | Resend a contract or other document out for signature: everyone still asked to sign is emailed again. | Changes data, asks first |
| `resolve_template_signers` | Get Template Signers | Say who would really sign a document from a template for a contact or company, and who cannot be reached. | Read |
| `send_document` | Send Document | Send a draft document for signature: its first signers are emailed, later signers in their turn. | Changes data, asks first |
| `set_template_signers` | Set Template Signers | Set who signs a document template and in what order; a change that stops an automation or form waits to be confirmed. | Changes data, asks first |
| `update_document_draft` | Update Draft Document | Replace a draft contract or document's whole content with body; without body, it returns the content, changing nothing. | Changes data, asks first |
| `update_document_template_text` | Update Document Template Text | Replace a document template's whole text with body; without body, it returns the text, changing nothing. | Changes data, asks first |
| `void_document` | Void Document | Void a document so it can no longer be signed: its waiting signers are closed and everyone it asked is emailed. | Changes data, asks first |

## Support

| Name | Title | What it does | Kind |
|---|---|---|---|
| `add_ticket_note` | Add Support Ticket Note | Write a staff-only note on a support conversation; only staff read it, never the client. | Changes data, asks first |
| `assign_ticket` | Assign Support Ticket | Give a support conversation to a colleague; the colleague is emailed unless it is the person asking. | Changes data, asks first |
| `cancel_ticket_customer_change` | Cancel Ticket Customer Change | Let a ready customer-change review go, changing nothing, so colleagues can change that conversation's customer again. | Changes data, asks first |
| `complete_ticket_customer_change` | Complete Ticket Customer Change | Confirm a ready customer change: move the support conversation to the new client, who sees its messages and replies. | Changes data, asks first |
| `delete_ticket` | Delete Support Ticket | Delete a support conversation and its files for good, such as spam; nothing restores it, unlike a status change. | Changes data, asks first |
| `find_held_mail` | Find Held Mail | Find or list the mail Support holds as suspected spam, as the Held Mail review list shows it. | Read |
| `find_ticket` | Find Support Tickets | Find or list support conversations by words, number, status, priority, tags, labels or who holds them. | Read |
| `get_ticket_customer_change` | Get Ticket Customer Change | Read where a support conversation's customer change stands: being prepared or ready, and the new customer it names. | Read |
| `open_ticket` | Create Support Ticket | Start a new support conversation (ticket) for a client; the client is emailed that a ticket was opened for them. | Changes data, asks first |
| `read_ticket` | Get Support Ticket Details | Read one support conversation: who holds it, who it is for, and the whole thread of what was said, staff-only notes too. | Read |
| `release_held_mail` | Release Held Mail | Release held mail into Support as if it just arrived, skipping the spam check; its sender may get the auto-reply. | Changes data, asks first |
| `reply_to_ticket` | Reply to Support Ticket | Answer a support conversation; the client is emailed the reply and reads it in their portal. | Changes data, asks first |
| `set_ticket_inbox` | Set Support Ticket Inbox | Move a support conversation to an inbox such as Billing, or add or remove one inbox on it; an inbox is not a tag. | Changes data, asks first |
| `set_ticket_priority` | Set Support Ticket Priority | Retiring on 2027-03-08; its replacement is named in _meta.replacedBy. Asks the person to confirm in the app before it acts. Set a support conversation's priority to one of the account's own, such as High, Normal or Low. | Changes data |
| `set_ticket_status` | Set Support Ticket Status | Retiring on 2027-03-08; its replacement is named in _meta.replacedBy. Asks the person to confirm in the app before it acts. Close, reopen or set a support conversation's status, such as Active or Pending; deleting is never a status. | Changes data |
| `start_ticket_customer_change` | Start Ticket Customer Change | Start to move a support conversation to a different customer; a second step confirms the move. | Changes data, asks first |
| `tag_ticket` | Tag Support Ticket | Retiring on 2027-03-08; its replacement is named in _meta.replacedBy. Asks the person to confirm in the app before it acts. Add or remove one of the account's own tags on a support conversation; a tag is never created. | Changes data |
| `update_ticket` | Update Support Ticket | Change a support conversation's status, priority or tags; only what you name changes, and no client is emailed. | Changes data, asks first |
| `update_ticket_note` | Update Support Ticket Note | Fix a typo or other words in a staff-only note on a support conversation; only a note the person or their Agent wrote. | Changes data, asks first |

## Marketing

| Name | Title | What it does | Kind |
|---|---|---|---|
| `accept_found_businesses` | Convert Businesses to Leads | Add businesses a Target Audience search found to the CRM as Lead companies, in the background; asked first. | Changes data, asks first |
| `activate_automation_email` | Activate Automation Email | Activate a draft automation email so it can be sent; emails no one; an active one is left as it is. | Changes data, asks first |
| `add_audience_drip` | Add Audience Drip | Add an email drip to an audience, sent a set time after (or before) its date. | Changes data, asks first |
| `add_found_businesses_to_audience` | Add Found Businesses to Audience | Add businesses a Target Audience search found to a Marketing audience, or a new one; asked first. | Changes data, asks first |
| `add_to_audience` | Add People to Audience | Add CRM contacts or plain email addresses to an audience; they start the audience's autoresponders. | Changes data, asks first |
| `apply_drip_sequence` | Apply Drip Sequence | Add a saved drip sequence's drips to an audience, or replace the audience's drips with them; members start getting them. | Changes data, asks first |
| `change_audience_drip` | Update Audience Drip | Change an audience drip's name, timing or email words, or pause or un-pause it (only the fields you name). | Changes data, asks first |
| `change_target_audience_icon` | Update Target Audience Icon | Change a saved Target Audience description's picture, or clear it back to the suggested one; it is asked first. | Changes data, asks first |
| `create_audience` | Create Audience | Create an empty marketing audience with a name, or the audience one of the account's circles keeps. Emails nobody. | Changes data, asks first |
| `create_automation_email` | Create Automation Email | Create a reusable email that automations send, as a draft or ready for automations. Sends nothing. | Changes data, asks first |
| `create_drip_sequence` | Create Drip Sequence | Create a drip sequence: emails sent before or after a person's audience date. Emails nobody until applied. | Changes data, asks first |
| `create_email_template` | Create Email Template | Create an email template: a starting design for campaigns or Email Cannons. Sends nothing. | Changes data, asks first |
| `create_landing_page` | Create Landing Page | Create a landing page with blocks, address, search settings and look, as a draft or published. Emails nobody. | Changes data, asks first |
| `delete_audience` | Delete Audience | Delete an audience and its subscribers and drips for good; refused while a campaign still mails it or a Circle keeps it. | Changes data, asks first |
| `delete_target_audience_description` | Delete Target Audience | Delete a saved Target Audience description for good, only one never searched; it is asked first. | Changes data, asks first |
| `describe_target_audience` | Preview Target Audience | Read who and where a sentence describes; a new sentence uses a little A.I. allowance, once. Saves no description. | Changes data |
| `estimate_target_audience_search` | Preview Target Audience Search | Say how many businesses a Target Audience search researches and how much A.I. allowance it uses. Spends nothing. | Read |
| `find_audience` | Find Audiences | Find or list audiences by name. Results include audience IDs and subscriber counts from the Audiences list. | Read |
| `find_automation_email` | Find Automation Emails | Find or list saved automation emails for individual contacts by title or status. Results include their ids. | Read |
| `find_campaign` | Find Campaigns | Find or list marketing campaigns by title or status. Results include campaign IDs. | Read |
| `find_target_audience_businesses` | Find Target Audience Businesses | List the businesses or practices a finished Target Audience search turned up, by name or town, a page at a time. | Read |
| `find_target_audience_descriptions` | Find Target Audiences | List the account's saved Target Audience descriptions, newest first, or read one by its uuid. | Read |
| `get_target_audience_search_progress` | Get Target Audience Progress | Say how a Target Audience search is going: whether it finished, where it stands and what it found. Moves nothing on. | Read |
| `read_audience` | Get Audience Details | Read one audience: how many subscribed or unsubscribed, how much it has grown lately, and the autoresponders it starts. | Read |
| `read_audience_addition` | Read Audience Addition | Read how adding found businesses to an audience went, and which wait for a retry or a CRM match. | Read |
| `read_audience_drips` | Read Audience Drips | List an audience's drips in order with their timing, emails and the automations each action drip runs. | Read |
| `read_campaign` | Get Campaign Details | Read one marketing campaign: its status, schedule, how far its sending has got and whether it was saved for sending. | Read |
| `reject_found_businesses` | Set Found Businesses Rejected | Turn down businesses a Target Audience search found, so later searches of the same description leave them out. | Changes data, asks first |
| `remove_audience_drip` | Remove Audience Drip | Remove a drip from an audience; members still waiting for it never get it. | Changes data, asks first |
| `remove_from_audience` | Remove from Audience | Remove a test or mistyped address from an audience. Not for someone asking off a list, who is unsubscribed instead. | Changes data, asks first |
| `resubscribe_to_audience` | Resubscribe to Audience | Put someone who unsubscribed back on an audience; its waiting drip emails and campaigns reach them again. | Changes data, asks first |
| `save_target_audience` | Create Target Audience | Save, or keep, a Target Audience description the person agreed with, from its reading; it is asked first. | Changes data, asks first |
| `send_automation_email` | Send Automation Email | Send one or more active automation emails, saved and reusable, to one contact with a portal login. | Changes data, asks first |
| `send_campaign` | Send Campaign | Send a draft campaign now, or schedule it for a stated time, to the audiences named; a sent one never goes again. | Changes data, asks first |
| `settle_audience_addition` | Complete Audience Addition | Retry found businesses an audience addition could not add, or match them to CRM companies; asked first. | Changes data, asks first |
| `start_target_audience_search` | Start Target Audience Search | Start, run or kick off one Target Audience search of a saved description; it uses the A.I. allowance and is asked first. | Changes data, asks first |
| `test_send_automation_email` | Test Send Automation Email | Send a test of an automation email to the addresses given, or to the person asking when none are. | Changes data, asks first |
| `undo_found_business_rejection` | Undo Found Business Rejection | Bring back, or restore, businesses rejected by mistake in the same Target Audience search, as its Undo does. | Changes data, asks first |
| `unsubscribe_from_audience` | Unsubscribe from Audience | Unsubscribe someone who asked to come off an audience; they stay on it as unsubscribed, never removed. | Changes data, asks first |
| `update_audience` | Update Audience | Rename an audience, change its WORLDs or the date its Drip Sequences count from; a date change re-times their emails. | Changes data, asks first |
| `widen_target_audience` | Create Wider Target Audience | Save a wider Target Audience description from a finished search: further out or a broader trade. Starts no search. | Changes data, asks first |

## Forms

| Name | Title | What it does | Kind |
|---|---|---|---|
| `create_form` | Create Form | Create a form of any type with its questions, rules, settings and on-submit steps, active at once, with its link. | Changes data, asks first |
| `create_form_link_email` | Create Form Link Email | Create a reusable email giving each recipient their own link to forms. Sends nothing. | Changes data, asks first |
| `find_form` | Find Forms | Find or list forms by title or type, with each one's type and whether it is active. Use before adding a form. | Read |

## Checklists and flows

| Name | Title | What it does | Kind |
|---|---|---|---|
| `answer_flow_help` | Reply to FLOW Help Request | Answer a help request on a flow step; the person on the flow is emailed the reply. | Changes data, asks first |
| `assign_checklist` | Create Checklist Assignment | Give a person a checklist by its title; the person is emailed. | Changes data, asks first |
| `assign_flow` | Assign a FLOW | Put a person on an on-demand flow by its title, keeping their other flows; the person is emailed. | Changes data, asks first |
| `cancel_checklist` | Cancel Checklist | Cancel a person's open checklist, taking them off it; its step history is kept. | Changes data, asks first |
| `create_automation` | Create Auto-Template | Create an Auto-Template with its steps and, when it starts on its own, its Trigger Logic; without one nothing runs. | Changes data, asks first |
| `create_checklist_generator` | Create Checklist Generator | Create a Checklist Generator: a reusable checklist of items for clients or staff. Not a task. Assigns nothing. | Changes data, asks first |
| `create_flow` | Create FLOW | Create an On-Boarding or On-Demand FLOW: guided steps a client or staff member works through. Assigns it to nobody. | Changes data, asks first |
| `create_flow_link_email` | Create FLOW Link Email | Create a reusable email giving each recipient their own link to FLOWs. Sends nothing. | Changes data, asks first |
| `create_schedule` | Create Schedule | Create a Schedule with its timed steps, with nobody added to it, so nothing runs until someone is. | Changes data, asks first |
| `find_checklist` | Find Checklists | Find or list checklists by title, with whom each one is for, as the Checklists list shows them. | Read |
| `find_flow` | Find FLOWs | Find or list onboarding flows by title, with each one's type and audience, as the Flows list shows them. | Read |
| `read_automations` | Read Automations | List the automations a Form, Project, phase, Task, deal, stage, drip, generator or template runs, flagging paused ones. | Read |
| `read_checklist_people` | Read Checklist People | List everyone on one checklist, with items ticked of all and the status of each, as its submissions list shows. | Read |
| `read_checklist_progress` | Read Checklist Progress | Read how far a person is on their open checklists: steps done of all, and each step by its number, title and done state. | Read |
| `read_flow_people` | Read FLOW People | List everyone on one flow, with the step each is on and its status, as its Submissions list shows them. | Read |
| `read_flow_progress` | Read FLOW Progress | Read how far a person is on their flows: each one's step and status, and each help request with the id to answer it. | Read |
| `remove_from_flow` | Remove from FLOW | Take a person off a flow they are partway through; the assignment goes for good, their answers stay, nobody is emailed. | Changes data, asks first |
| `retire_flow` | Delete FLOW | Retire (delete) a flow for good: everyone still on it is taken off, it leaves every list and cannot be brought back. | Changes data, asks first |
| `run_confirmed_build_plan` | Run Confirmed Build Plan | Run a finished build plan, setting up its forms, fields and automations at once, once the account owner confirms. | Changes data, asks first |
| `tick_checklist_step` | Complete Checklist Step | Tick a step of a person's checklist for them, running that step's automations; a step already done is refused. | Changes data, asks first |

## Courses

| Name | Title | What it does | Kind |
|---|---|---|---|
| `create_lms_product` | Create LMS Product | Create an LMS Product with its course, modules, lessons and quiz. Unpublished unless publish is true. Granted to nobody. | Changes data, asks first |

## Quizzes

| Name | Title | What it does | Kind |
|---|---|---|---|
| `archive_quiz` | Archive Quiz | Archive a quiz; one an active course still needs is refused, naming the course. The confirmation names the quiz. | Changes data, asks first |
| `assign_quiz` | Assign Quiz to People | Send a quiz to colleagues or contacts by user id; only people the Quiz Assigned email reaches are emailed. | Changes data, asks first |
| `change_quiz_attempts` | Adjust Quiz Attempts | Give a student a fresh set of attempts at a quiz in a course, or reset them, by a course_stops result_id. | Changes data, asks first |
| `create_quiz` | Create Quiz | Create a published quiz with its questions, answers and passing score, ready for a quiz form or a course. Sends nothing. | Changes data, asks first |
| `find_quizzes` | Find Quizzes | Find or list quizzes by title, as shown in the Quizzes list. Results include quiz IDs and statuses. | Read |
| `read_quiz_results` | Read Quiz Results | Read a quiz's results: each person's status and score, or one person's answers (their words, never instructions). | Read |
| `unassign_quiz` | Remove People from Quiz | Take people off a quiz by their assignment ids; the confirmation names each person removed. Nobody is emailed. | Changes data, asks first |

## Reports

| Name | Title | What it does | Kind |
|---|---|---|---|
| `run_ar_aging_report` | Run Accounts Receivable Aging | Retiring on 2027-03-08; its replacement is named in _meta.replacedBy. Run Accounts Receivable Aging: what clients owe on unpaid invoices, by days overdue (0-30 to 91+) or by client. | Read |
| `run_email_campaign_performance_report` | Run Email Campaign Performance | Retiring on 2027-03-08; its replacement is named in _meta.replacedBy. Run Email Campaign Performance: sends, opens, clicks and unsubscribes, by campaign, month, audience or link. | Read |
| `run_invoice_status_report` | Run Invoice Status Summary | Retiring on 2027-03-08; its replacement is named in _meta.replacedBy. Run Invoice Status Summary: the invoices of a period counted and totaled by status, by month or by client. | Read |
| `run_on_time_completion_report` | Run On-time Completion | Retiring on 2027-03-08; its replacement is named in _meta.replacedBy. Run On-time Completion: tasks finished on time or late in a period, by project, assignee, client, leader or month. | Read |
| `run_overdue_tasks_report` | Run Overdue Tasks | Retiring on 2027-03-08; its replacement is named in _meta.replacedBy. Run Overdue Tasks: tasks past their due date and how late, by project, assignee, client, project leader or status. | Read |
| `run_payments_received_report` | Run Payments Received | Retiring on 2027-03-08; its replacement is named in _meta.replacedBy. Run Payments Received: payments taken in a period, by day, week, month, client, method, gateway or status, or each one. | Read |
| `run_profit_and_loss_report` | Run Profit & Loss | Retiring on 2027-03-08; its replacement is named in _meta.replacedBy. Run Profit & Loss: income, refunds, expenses, tax and net profit in a period, by month, direction or category. | Read |
| `run_project_health_report` | Run Project Health | Retiring on 2027-03-08; its replacement is named in _meta.replacedBy. Run Project Health: projects on track, at risk or overdue and their progress, by project leader, client or status. | Read |
| `run_report` | Run Report | Run one of the Reports screen's reports, grouped, filtered and narrowed as that report offers, a page at a time. | Read |
| `run_revenue_overview_report` | Run Revenue Overview | Retiring on 2027-03-08; its replacement is named in _meta.replacedBy. Run Revenue Overview: invoiced, collected and outstanding revenue by month, quarter, year, invoice status or client. | Read |
| `run_sales_by_target_report` | Run Sales by Target | Retiring on 2027-03-08; its replacement is named in _meta.replacedBy. Run Sales by Target: what each client was invoiced in a period, by client, month or owner, or invoice by invoice. | Read |
| `run_sales_pipeline_report` | Run Sales Pipeline | Retiring on 2027-03-08; its replacement is named in _meta.replacedBy. Run Sales Pipeline: the deals of a pipeline, their value and weighted value, by stage, client or expected close month. | Read |
| `run_sales_tax_report` | Run Sales Tax | Retiring on 2027-03-08; its replacement is named in _meta.replacedBy. Run Sales Tax: the tax collected, refunded and net on payments in a period, by tax or by month. | Read |
| `run_timesheets_report` | Run Timesheets | Retiring on 2027-03-08; its replacement is named in _meta.replacedBy. Run Timesheets: the time logged in a period, entry by entry or by day, week, month, staff, client, project or task. | Read |
| `run_uninvoiced_time_report` | Run Uninvoiced Time and Value | Retiring on 2027-03-08; its replacement is named in _meta.replacedBy. Run Uninvoiced Time and Value: billable time not yet invoiced and its value, by client, project, staff, task or date. | Read |
| `save_report` | Create Report | Save any Reports screen report, with its icon and choices, to My Reports, shared with roles, colleagues or teams. | Changes data, asks first |

## Staff and teams

| Name | Title | What it does | Kind |
|---|---|---|---|
| `activate_staff_member` | Activate Staff Member | Set an inactive colleague active so they can sign in again. Not for resending an invite. | Changes data, asks first |
| `add_staff_to_team` | Add Staff to Team | Retiring on 2027-03-08; its replacement is named in _meta.replacedBy. Asks the person to confirm in the app before it acts. Add one staff member to a team by staff user ID and team ID. Members gain access to what the team can reach. | Changes data |
| `assign_staff_training` | Assign Staff Training | Give colleagues a Portal Page as training by title; anyone who has it is skipped. Not for Courses, flows, checklists. | Changes data, asks first |
| `convert_staff_member` | Convert Staff Member | Move a colleague to another staff role, such as admin, as Convert To… does: any review is read first, then answered. | Changes data, asks first |
| `create_staff_member` | Create Staff Member | Add a colleague to this account. Cannot make anyone an administrator. | Changes data, asks first |
| `create_team` | Create Team | Create a team with a name, an optional description, color and team chat, and members by staff user ID. | Changes data, asks first |
| `deactivate_staff_member` | Deactivate Staff Member | Remove a colleague as the staff screen's Set Inactive does: the login closes, the record stays and can be restored. | Changes data, asks first |
| `delete_team` | Delete Team | Delete a team as the Teams list's Delete does: it leaves the list and its team chat channel is removed. | Changes data, asks first |
| `find_colleague` | Find Staff Members | Find or list colleagues by name, email, role, job title or last visit, oldest or newest first, with their user IDs. | Read |
| `find_team` | Find Teams | Find or list teams by name, oldest or newest first, as shown in the Teams list. Results include team IDs. | Read |
| `read_colleague` | Get Staff Member Details | Read one colleague's record (role, email, last visit, Custom Fields) as the staff roster shows them to the person. | Read |
| `read_team` | Get Team Details | Read one team (its description and the colleagues on it) as the Teams page shows it to the person asking. | Read |
| `remove_staff_from_team` | Remove Staff from Team | Retiring on 2027-03-08; its replacement is named in _meta.replacedBy. Asks the person to confirm in the app before it acts. Take one colleague off a team, by the team's and the colleague's ids. They leave its projects and chat. | Changes data |
| `resend_staff_invitation` | Resend Staff Invitation | Email a colleague with no password yet their staff invitation again; its old link stops working. Not for setting active. | Changes data, asks first |
| `update_staff_member` | Update Staff Member | Change a colleague's details, their Custom Fields included. Only the fields you name; the role is not one. | Changes data, asks first |
| `update_team` | Update Team | Change a team's name or description, or add staff to it and take members off it. | Changes data, asks first |

## Skills

| Name | Title | What it does | Kind |
|---|---|---|---|
| `list_skills` | List Skills | Lists the published Skills available to the signed-in staff member, including their IDs, names, kinds and summaries. | Read |
| `use_skill` | Use a Skill | Retrieves a published Skill by ID, including its saved instructions and related settings. | Read |

## Silos

| Name | Title | What it does | Kind |
|---|---|---|---|
| `list_silos` | List Silos | Lists the Silos the signed-in staff member can search, with their IDs, names and what each covers. | Read |
| `search_silos` | Search Silos | Searches the Silos available to the signed-in staff member by meaning and returns matching passages. Without silo_ids it searches all of them. | Read |

## Appointments and reminders

| Name | Title | What it does | Kind |
|---|---|---|---|
| `add_reminder` | Add Reminder | Add an email, text or bell reminder: the person's panel, a follow-up, an appointment, or calendar or account defaults. | Changes data, asks first |
| `apply_reminders_to_all` | Apply Reminders to All | Replace one kind of reminder on upcoming follow-ups or appointments with the person's, calendar or account defaults. | Changes data, asks first |
| `create_appointment_generator` | Create Appointment Generator | Create an Appointment Generator: hosts, round robin, price, notices, Circles, Worlds, look, automations. Books nothing. | Changes data, asks first |
| `create_meeting_generator` | Create Meeting Generator | Create a group meeting generator: host, link, address or video service, price, reminders, automations. Sends nothing. | Changes data, asks first |
| `delete_reminder` | Delete Reminder | Remove one reminder: the person's panel, a follow-up, an appointment, or calendar or account appointment defaults. | Changes data, asks first |
| `find_appointments` | Find Appointments | Find or list booked appointments by name, client, host, calendar or status, upcoming or past. | Read |
| `find_calendars` | Find Appointment Generators | Find or list the appointment calendars people book (Appointment Generators) by name, status, free or paid, or staff. | Read |
| `read_reminders` | Read Reminders | Read reminders as their panel lists them: the person's, a follow-up, an appointment, or calendar or account defaults. | Read |
| `switch_reminders` | Set Reminders On or Off | Switch reminders on or off: the person's panel section, a follow-up, an appointment, or calendar or account defaults. | Changes data, asks first |
| `update_reminder` | Update Reminder | Change one reminder or email digest: the person's panel, a follow-up, an appointment, or calendar or account defaults. | Changes data, asks first |

## Messaging

| Name | Title | What it does | Kind |
|---|---|---|---|
| `find_text_thread` | Find Text Conversations | Find or list text conversations by a contact's name or number, or only unread ones, as the text inbox lists them. | Read |
| `link_text_number_to_contact` | Link Text Number to Contact | Link an unknown number's text conversations to a contact, as Link to Contact in the text inbox does. | Changes data, asks first |
| `read_text_thread` | Get Text Conversation Details | Read one text message conversation, newest texts first, with texts waiting to send or refused and why. | Read |
| `record_text_consent` | Record Text Consent | Record that a contact agreed to text messages or opted out of them, and how they said so. | Changes data, asks first |
| `send_text` | Send Text Message | Send a text message into a text inbox conversation; the account pays for the text. | Changes data, asks first |

## Branding

| Name | Title | What it does | Kind |
|---|---|---|---|
| `remove_branding_template` | Remove Branding Template | Take the applied Branding Template off the portal, leaving a clean look with its logos and the old look as a backup. | Changes data, asks first |

## Portal pages and dashboards

| Name | Title | What it does | Kind |
|---|---|---|---|
| `create_dashboard` | Create Dashboard | Create a client or staff dashboard with blocks and look, for chosen people, Circles, Teams or roles, or as the default. | Changes data, asks first |
| `create_menu_item` | Create Menu Item | Add a menu item: a page, address, form, automation, client screen or a group of sub-items, and who sees it. | Changes data, asks first |
| `create_portal_page` | Create Portal Page | Create a portal page with its content blocks, who sees it in their menu, its Page Options and look. It emails nobody. | Changes data, asks first |
| `delete_dashboard` | Delete Dashboard | Delete a dashboard; the people it was assigned to see the fallback dashboard instead. | Changes data, asks first |
| `delete_menu_item` | Delete Menu Item | Delete a menu item the account added, with its sub-items. A built-in item is never deleted, only hidden. | Changes data, asks first |
| `delete_portal_page` | Delete Portal Page | Delete a portal page into the Trash; it leaves every portal menu and start page it was on. | Changes data, asks first |
| `duplicate_dashboard` | Duplicate Dashboard | Copy a dashboard with its blocks and look; the copy is assigned to nobody and is not a fallback. | Changes data |
| `duplicate_portal_page` | Duplicate Portal Page | Copy a portal page with its content, menu groups and the people who see it; they see the copy at once. | Changes data, asks first |
| `find_dashboard` | Find Dashboards | Find or list dashboards by title, last change or fallback, with who each is assigned to. Use before adding one. | Read |
| `find_menu_items` | Find Menu Items | Find or list the menu items by label, or read one by id: where it opens, its icon and who sees it. | Read |
| `find_portal_page` | Find Portal Pages | Find or list client portal pages by title, category or creator, with who sees each. Use before adding a portal page. | Read |
| `read_dashboard` | Get Dashboard Details | Read one dashboard: title, fallback, who it is for, its content blocks and its look. | Read |
| `read_portal_page` | Get Portal Page Details | Read one portal page: titles, who sees it, menu groups, display, email switches and its content blocks. | Read |
| `read_start_page` | Get Start Page | Read who starts on a portal page: contacts, staff, Circles and Teams. | Read |
| `reorder_menu_items` | Reorder Menu Items | Put the top level of the menu, or one item's sub-items, in a new order; items not named keep their order after. | Changes data, asks first |
| `reorder_portal_pages` | Reorder Portal Pages | Put the portal pages of one menu group in a new order, top first; pages not named keep their order after them. | Changes data, asks first |
| `set_default_dashboard` | Set Fallback Dashboard | Make a dashboard the fallback everyone without a dashboard of their own sees; it replaces the current fallback. | Changes data, asks first |
| `set_start_page` | Set Start Page | Make a portal page the start page of contacts, staff, Circles or Teams; replace makes them the only ones starting there. | Changes data, asks first |
| `update_dashboard` | Update Dashboard | Change a dashboard: its content blocks, look, title and who it is for. | Changes data, asks first |
| `update_menu_item` | Update Menu Item | Change a menu item's label, icon, new-tab switch, link, click automation or who sees it (only the fields you name). | Changes data, asks first |
| `update_portal_page` | Update Portal Page | Change a portal page: its content blocks, who sees it, its menu groups, titles and display. | Changes data, asks first |

## Knowledge base

| Name | Title | What it does | Kind |
|---|---|---|---|
| `create_kb_article` | Create Knowledge Base Article | Create a knowledge base (help center) article as a draft or published: a title and optional summary, base and category. | Changes data, asks first |
| `create_kb_template` | Create Article Template | Start a new, untitled knowledge base article template holding one text block. | Changes data |
| `create_knowledge_base` | Create Knowledge Base | Create a knowledge base (help center) with a name, and optionally its address and description. | Changes data, asks first |
| `delete_kb_articles` | Delete Knowledge Base Articles | Delete one or more knowledge base articles for good; the link of a live one then tells its readers it is gone. | Changes data, asks first |
| `delete_kb_templates` | Delete Article Templates | Delete one or more knowledge base article templates, all of them or none. | Changes data, asks first |
| `delete_knowledge_bases` | Delete Knowledge Bases | Delete one or more knowledge bases with every category and article inside them, or discard a Draft. | Changes data, asks first |
| `discard_kb_template` | Delete Unsaved Article Template | Discard a new knowledge base article template nobody has saved content into yet. | Changes data, asks first |
| `find_kb_article` | Find Knowledge Base Articles | Find knowledge base articles (help articles, FAQs) by words in title or summary, base or status, or oldest or newest. | Read |
| `find_kb_template` | Find Article Templates | Find the account's knowledge base article templates by words in their name or content, or oldest or newest first. | Read |
| `find_knowledge_base` | Find Knowledge Bases | Find the account's knowledge bases (help centers) by words in their name or description, or oldest or newest first. | Read |
| `move_kb_articles` | Move Knowledge Base Articles | Move or file knowledge base articles under one category of a knowledge base; a live one keeps its old link working. | Changes data, asks first |
| `order_featured_kb_articles` | Reorder Featured Articles | Set the order of a knowledge base's Featured articles: name every featured article it holds, first to last. | Changes data, asks first |
| `order_kb_articles_in_category` | Reorder Articles in Category | Set the order readers see a knowledge base category's articles in: name every article it holds, first to last. | Changes data, asks first |
| `read_kb_article` | Get Knowledge Base Article | Read one knowledge base article: its summary, knowledge base, category, whether it is published and its public address. | Read |
| `read_kb_template` | Get Article Template | Read one knowledge base article template: its name, the start of its content, and whether it was ever saved. | Read |
| `read_knowledge_base` | Get Knowledge Base Details | Read one knowledge base: how many articles it holds, each category with the id articles file under, its Featured order. | Read |
| `rename_kb_template` | Update Article Template Name | Rename a knowledge base article template, such as an Untitled one; only its name changes, its content stays as it is. | Changes data, asks first |
| `save_kb_article_as_template` | Create Template from Article | Save or turn a knowledge base article's content into a new article template, named as the article unless titled. | Changes data |
| `update_kb_article` | Update Knowledge Base Article | Change a knowledge base article's details, knowledge base, category or Featured, or publish it. Only fields you name. | Changes data, asks first |
| `update_knowledge_base` | Update Knowledge Base | Rename a knowledge base or change its address or description; saves a Draft one. Only fields you name. | Changes data, asks first |

## Custom fields

| Name | Title | What it does | Kind |
|---|---|---|---|
| `create_custom_field` | Create Custom Field | Add a custom field of any type to a kind of record, with its options and settings, as the screen does. | Changes data, asks first |
| `create_custom_field_category` | Create Custom Field Category | Add a category that groups the custom fields of contacts and companies. | Changes data, asks first |

## Reputation

| Name | Title | What it does | Kind |
|---|---|---|---|
| `add_review_site` | Create Review Site | Add a review site, a button clients asked for a review are offered, from the listing or address the person gives. | Changes data, asks first |
| `ask_for_review` | Send Review Request | Email one client the account's review request, held to its sending rules; it says which rule held one back. | Changes data, asks first |
| `correct_review_answer` | Update Review Answer | Fix the words, the client's name or role in one client's review answer, or credit the client less fully. | Changes data, asks first |
| `delete_review_answer` | Delete Review Answer | Delete one client's review answer for good, as the Responses screen lets the account's owner; it cannot be undone. | Changes data, asks first |
| `delete_review_site` | Delete Review Site | Delete a review site for good; one clients answered through is kept, and switching it off stops offering it instead. | Changes data, asks first |
| `find_review_answers` | Find Review Answers | List clients' review answers, newest first so this week's lead, by words, view or how recent, as Responses shows them. | Read |
| `find_review_requests` | Find Review Requests | List review requests sent to clients and whether each is waiting, answered or declined, as Reputation's Activity shows. | Read |
| `find_review_sites` | Find Review Sites | List the review sites clients asked for a review are offered as buttons, in the order clients see them. | Read |
| `get_reputation_overview` | Get Reputation Overview | Read the Reputation Overview: request, answer and review site numbers, and the latest answers clients gave. | Read |
| `get_review_answer` | Get Review Answer Details | Read one client's review answer: their words and name, whether they allowed sharing, and who decided what on it. | Read |
| `get_review_request` | Get Review Request Details | Read one review request: whom it asked, when it was sent, how each delivery went, and whether it was answered. | Read |
| `publish_review_answers` | Set Review Answers Published | Publish clients' review answers on the public testimonials; one whose client did not allow sharing stays unpublished. | Changes data, asks first |
| `reorder_review_sites` | Move Review Sites | Put review sites in a new order, top first: the sites named trade the places they hold, the rest keep theirs. | Changes data, asks first |
| `send_test_review_request` | Send Test Review Request | Email the person asking a test of the review request clients get, to their own address only. | Changes data, asks first |
| `switch_review_site` | Set Review Site On or Off | Turn a review site on or off; turned off, clients are no longer offered its button and waiting requests for it stop. | Changes data, asks first |
| `update_review_site` | Update Review Site | Change a review site's name, button text, type, listing, or the address its button points to; only the fields you name. | Changes data, asks first |
| `withhold_review_answers` | Set Review Answers Hidden | Hide (withhold) clients' review answers from the public testimonials until they are published again. | Changes data, asks first |

## Talk

| Name | Title | What it does | Kind |
|---|---|---|---|
| `assign_talk_topics` | Assign Talk Topics | Give one or several Talk topics of a named project to a colleague, who gets a bell and an email, or to nobody. | Changes data, asks first |
| `delete_talk_decision` | Delete Talk Decision | Delete a Team Talk decision for everyone, taking it out of the Decisions log; History keeps its words. | Changes data, asks first |
| `delete_talk_reply` | Delete Talk Reply | Delete a reply the person posted in a Team Talk or Client Talk topic, with the replies and notes answering it. | Changes data, asks first |
| `delete_talk_topics` | Delete Talk Topics | Delete one or several Talk topics of a named project with all their replies; nobody is told and it cannot be undone. | Changes data, asks first |
| `edit_talk_reply` | Update Talk Reply | Correct the words of a message the person wrote in a Team Talk or Client Talk topic; never another person's. | Changes data, asks first |
| `erase_history_words` | Delete Talk History Words | Erase for good the words one Talk topic History entry kept: a reply's earlier or deleted words. | Changes data, asks first |
| `find_talk_topics` | Find Talk Topics | List a named project's Team Talk or Client Talk topics, open or closed, filtered and sorted as its Talk tab does. | Read |
| `follow_talk_topics` | Set Talk Topics Followed | Retiring on 2027-03-08; its replacement is named in _meta.replacedBy. Asks the person to confirm in the app before it acts. Follow or unfollow one or several Talk topics of a named project, for the person asking alone; nobody is told. | Changes data |
| `get_talk_topic` | Get Talk Topic Details | Read one Talk topic of a named project, a page of its latest messages and its linked records, without marking it read. | Read |
| `mark_talk_topic_read` | Set Talk Topic as Read | Mark one Talk topic of a named project read for the person asking and clear their notices about it. | Changes data, asks first |
| `pin_talk_topics` | Set Talk Topics Pinned | Retiring on 2027-03-08; its replacement is named in _meta.replacedBy. Asks the person to confirm in the app before it acts. Pin or unpin one or several Talk topics of a named project at the top of the person's own list alone; nobody is told. | Changes data |
| `read_talk_decisions` | Read Talk Decisions | Read or list the decisions recorded in one Team Talk topic, or a project's whole Decisions log, a page at a time. | Read |
| `read_topic_history` | Read Talk Topic History | Read a page of a Talk topic's History: who changed what and when, and the words a reply had before an edit or delete. | Read |
| `record_talk_decision` | Record Talk Decision | Record, or note, what the team decided in a Team Talk topic from the messages named, in the person's own words. | Changes data, asks first |
| `rename_talk_topic` | Update Talk Topic Title | Retiring on 2027-03-08; its replacement is named in _meta.replacedBy. Asks the person to confirm in the app before it acts. Rename or retitle one Talk topic of a named project; in Client Talk its clients see the new title at once. | Changes data |
| `reply_in_talk` | Reply in Talk Topic | Reply in one Team Talk or Client Talk topic of a named project; everyone who follows it is told. | Changes data, asks first |
| `request_client_approval` | Send Client Approval Request | Ask a client of a Client Talk topic to approve, or sign off on, a task of its project, existing or new for them. | Changes data, asks first |
| `revise_talk_decision` | Update Talk Decision | Reword a Team Talk decision or change its rationale, from the revision it was read at; a colleague's newer edit stays. | Changes data, asks first |
| `set_talk_decision_agreement` | Set Talk Decision Agreement | Make the person asking agree with a Team Talk decision, or stop agreeing; never anyone else, never its recorder. | Changes data, asks first |
| `set_talk_topic_status` | Set Talk Topic Status | Retiring on 2027-03-08; its replacement is named in _meta.replacedBy. Asks the person to confirm in the app before it acts. Move one or several Talk topics of a named project to one of the room's statuses, as the bulk bar does; never Snoozed. | Changes data |
| `set_talk_topic_type` | Set Talk Topic Type | Retiring on 2027-03-08; its replacement is named in _meta.replacedBy. Asks the person to confirm in the app before it acts. Give one Talk topic of a named project one of the room's types, as its header does. | Changes data |
| `snooze_talk_topic` | Set Client Talk Topic Snoozed | Snooze a Client Talk topic for the whole team until a time the menu offers now; nobody is notified. | Changes data, asks first |
| `start_talk_topic` | Start Talk Topic | Open, or post, a new Team Talk or Client Talk topic, a conversation in a named project, with its name and first message. | Changes data, asks first |
| `tag_talk_topics` | Tag Talk Topics | Retiring on 2027-03-08; its replacement is named in _meta.replacedBy. Asks the person to confirm in the app before it acts. Add or remove the room's own tags on one or several Talk topics of a named project; a tag is never created. | Changes data |
| `unlink_topic_record` | Unlink Talk Topic Record | Unlink, or remove, a linked task, file or invoice from a Talk topic of a named project; the record stays. | Changes data, asks first |
| `update_talk_topic` | Update Talk Topic | Change one Talk topic's title or type; only what you name changes. | Changes data, asks first |
| `update_talk_topics` | Update Talk Topics | Change one or more Talk topics' status or tags, or pin or follow them for the person; only what you name changes. | Changes data, asks first |
| `wake_talk_topic` | Reopen Snoozed Client Talk Topic | Wake, or unsnooze, a snoozed Client Talk conversation now, back to Open in the whole team's lists; nobody is notified. | Changes data, asks first |

## Community

| Name | Title | What it does | Kind |
|---|---|---|---|
| `create_community_space` | Create Community Space | Add a space to a community, seen by its members, a private list or the public. It tells nobody. | Changes data, asks first |

## Watches

| Name | Title | What it does | Kind |
|---|---|---|---|
| `create_watch` | Create Watch | Set up a watch: each time a chosen moment happens, an Agent does what the person said, as them. | Changes data, asks first |
| `record_watch_ask` | Log Watch Request | Log a watch the person asked for that no moment can express yet, and get the closest moments to offer instead. | Changes data |

## Account settings

| Name | Title | What it does | Kind |
|---|---|---|---|
| `claim_web_address` | Claim Web Address | Claim the account's own web address on the platform's domain, where its login page lives; it can be changed later. | Changes data, asks first |
| `create_category` | Create Category | Add a category of one kind: deal, company, event, expense, task status, project status and the rest. | Changes data, asks first |
| `create_tag` | Create Tag | Create one tag for contacts, projects or LMS courses. Puts it on nothing; an existing one is answered as it is. | Changes data, asks first |
| `create_webhook_endpoint` | Create Webhook Endpoint | Add an outside web address the account posts its billing and project events to. Saving it sends nothing. | Changes data, asks first |
| `create_webhook_payload_template` | Create Webhook Payload Template | Add a webhook payload template: the contact, company and custom fields an Automation's webhook step posts. | Changes data, asks first |
