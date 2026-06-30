# Push Notification Management Dashboard Requirements

## 1. Objective

Build an internal admin dashboard for creating, scheduling, triggering, sending, reviewing, and maintaining app push notifications.

The dashboard must support:

- New notification setup
- Scheduled notification management
- Saved template management
- Sent notification history
- Notification category, content type, and saved filter rule settings
- Default field definitions for filtering
- Event trigger definitions for trigger-based push notifications

All notification content supports three languages: Traditional Chinese (TC), English (EN), and Simplified Chinese (SC).

## 2. Requirement Tracking Format

IT must use the `IT Status / Remark` column to update implementation progress, blockers, and final delivery notes.

Suggested status values:

- Not started
- In progress
- Done
- Not applicable
- Need clarification

## 3. Terminology and Global Rules

| Term / Rule | Definition | IT Status / Remark |
| --- | --- | --- |
| Target | The recipient source selected for a notification. Values are All Users, Filtered, Upload, Trigger. Use "Target" instead of "Audience type" throughout the system. |  |
| Filtering Rules | Admin-defined conditions used to calculate a recipient list from user/app/tenancy/payment data. Filtering rules are not event triggers. |  |
| Event Trigger | A system event that causes a push notification to send after the event occurs. Event triggers are not filtering rules. |  |
| TC default display | Cards and list rows must show TC title/content by default. |  |
| Detail language display | Detail view must show TC, EN, SC in this order. Use side-by-side columns on desktop and stacked sections on mobile/smaller screens. |  |
| Audit snapshot | When a notification is published, system must store a snapshot of the exact content, target setup, rules/trigger, schedule, and audience result used at that time. Later changes in Setting must not rewrite historical records. |  |

## 4. Navigation

| Item | Detail | Spec | IT Status / Remark |
| --- | --- | --- | --- |
| Sidebar menu | Main navigation | Show menu items: Dashboard, New Notification, Scheduled Notification, Templates, Notification History, Setting. |  |
| Default landing page | First page after opening module | Open New Notification by default unless an existing admin Dashboard page is separately provided. |  |
| Language display rule | Applies to cards/lists across pages | Apply the global TC default and TC/EN/SC detail display rules. |  |

## 5. New Notification

The New Notification page is the main workflow for creating a push notification.

### 5.1 Notification Content

| Item | Detail | Spec | IT Status / Remark |
| --- | --- | --- | --- |
| Notification Category | Dropdown | Admin selects one category. Values are managed in Setting > Notification Categories and seeded from Default Fields. |  |
| Content Type | Dropdown | Admin selects one content type. Values are managed in Setting > Content Types and seeded from Default Fields. |  |
| Title TC | Text input | Required. Traditional Chinese push title. |  |
| Title EN | Text input | Required. English push title. |  |
| Title SC | Text input | Required. Simplified Chinese push title. |  |
| Body TC | Text area | Required. Traditional Chinese push body. Supports variable such as user name if enabled. |  |
| Body EN | Text area | Required. English push body. Supports variable such as user name if enabled. |  |
| Body SC | Text area | Required. Simplified Chinese push body. Supports variable such as user name if enabled. |  |
| User Name / Salutation | Checkbox | If checked, admin can insert user name variable `{{user_name}}` into title/body. System replaces it with recipient display name at send time. If display name is unavailable, system uses a blank value. |  |
| Deep Link URL | Text input | Required when Action Button is Open/View. Optional when Action Button is blank or Close. If entered, push opens the specified in-app page. Must validate deep-link format. |  |
| Image TC | Upload / URL field | Optional. Image used for TC notification. Validate file type and size. |  |
| Image EN | Upload / URL field | Optional. Image used for EN notification. Validate file type and size. |  |
| Image SC | Upload / URL field | Optional. Image used for SC notification. Validate file type and size. |  |
| Action Button TC | Dropdown | Optional. Values: 打開, 查看, 關閉. |  |
| Action Button EN | Dropdown | Optional. Values: Open, View, Close. |  |
| Action Button SC | Dropdown | Optional. Values: 打开, 查看, 关闭. |  |
| Priority | Select bullet / radio button | Values: Normal, High. High priority must ignore Quiet Hours. |  |
| Platform | Select bullet / radio button | Values: All, iOS only, Android only. |  |
| Preview | Read-only preview area | Show push preview. TC must be the default preview language. Admin can switch preview to EN or SC. |  |

### 5.2 Target Audience

Admin must choose exactly one target mode from a dropdown list.

| Item | Detail | Spec | IT Status / Remark |
| --- | --- | --- | --- |
| Target Audience | Dropdown | Values: All Users, Filtering, Upload List, Event Trigger. |  |
| All Users | Dropdown option | Target all eligible users under the selected platform. |  |
| Filtering | Dropdown option | Show Filtering Mode section. Admin builds recipient list using filter rules. |  |
| Upload List | Dropdown option | Show Upload List section. Admin uploads recipient list. |  |
| Event Trigger | Dropdown option | Show Event Trigger Mode section. Push is sent when event happens. Push Schedule must not apply. |  |
| Conditional display | Page behavior | Only show fields relevant to the selected target mode. Hide unrelated sections to avoid invalid combinations. |  |

### 5.3 Filtering Mode

Filtering Mode is used to build a recipient list based on app/user/tenancy/payment data. Filtering rule conditions are different from event trigger conditions.

| Item | Detail | Spec | IT Status / Remark |
| --- | --- | --- | --- |
| Saved Rules | Dropdown | Admin can choose an existing saved rule set. Saved rule sets are managed in Setting > Saved Filter Rules. |  |
| Apply saved rule | System behavior | When a saved rule is selected, the rule builder is populated with that rule set's details. Admin can still edit before publishing. |  |
| Rule builder initial state | Rule table | Show 1 empty rule row by default. |  |
| Rule row | Table row | Each row must include: Field, Condition, Value, Delete Row action. |  |
| Add Rule button | Button | Adds one new empty rule row each time it is clicked. |  |
| Delete Rule Row | Button | Deletes the selected rule row, but at least one rule row must remain. |  |
| Filter Now | Button | Runs the filter using current rules and selected platform. |  |
| Filtering status | Status label | Show Running while system is calculating. Show Complete when result is ready. Show Failed with error reason if system cannot run the filter. |  |
| Result count | Read-only number | After filtering completes, show number of matched users. |  |
| Empty result handling | Validation | If 0 users are found, system must block publish and ask admin to adjust rules. |  |
| Show Audience List | Button | Available only after filtering completes. Opens audience list in a separate page/tab or modal. For large lists, use pagination. |  |
| Download Audience List | Button | Available only after filtering completes. Downloads matched audience list as CSV or Excel. |  |
| Save as Rules Set | Button | Opens popup for entering rule set name. Saves current rule rows as reusable saved filter rule. |  |
| Rule set name | Popup text input | Required when saving rules. Must be unique. If name already exists, system must ask admin to choose another name or explicitly overwrite. |  |
| Data linkage | System requirement | IT must map each filter field to backend data source, data type, allowed conditions, and query logic. |  |
| Audit | System requirement | The exact rules used and resolved audience count must be stored with the notification record. |  |

#### 5.3.1 Filtering Rule Presentation

| UI Column | What Admin Sees | What IT/System Must Do | IT Status / Remark |
| --- | --- | --- | --- |
| Field | Dropdown of available filter fields | Field list comes from Default Field Definitions > Filtering Rules. |  |
| Condition | Dropdown dependent on selected field | Conditions must match field data type and business logic. |  |
| Value | Input/dropdown/date picker dependent on field | Validate value format before running filter. |  |
| Action | Delete row button | Remove rule row from current rule set. |  |

#### 5.3.2 Suggested Filtering Rule Definitions

| Item | What Appears to Admin User | What It Means to System / IT | IT Status / Remark |
| --- | --- | --- | --- |
| Registration Date | Date picker + condition: on, before, after | Compare user registration date to selected date. `on` = equal date, `before` = smaller than date, `after` = larger than date. |  |
| Tenancy Upload Date | Date picker + condition: on, before, after, is empty, is not empty | Compare tenancy document upload date. Empty means no upload record exists. |  |
| Tenancy Approval Date | Date picker + condition: on, before, after | Compare tenancy approval date. |  |
| Tenancy Amount | Number input + condition: equal to, greater than, less than, at least, at most | Compare tenancy amount as numeric value. |  |
| Last Payment Date | Date picker + condition: on, before, after | Compare most recent successful payment date. |  |
| Last Payment Amount | Number input + condition: equal to, greater than, less than, at least, at most | Compare most recent payment amount. If split-card payment exists, combine related payments into one payment amount. |  |
| Tenancy Type | Dropdown or text input + condition: is, is not, contains | Compare tenancy type. Dropdown preferred if tenancy types are predefined. |  |
| App Version | Version input + condition: equal to, greater than, less than | Compare installed app version using semantic version order where possible, e.g. 2.10.0 is greater than 2.9.9. |  |
| Payment Type | Dropdown/text + condition: is, is not | Compare user's payment type, e.g. credit card, FPS, bank transfer if available. |  |
| Promotion Type | Dropdown/text + condition: is, is not | Compare promotion type linked to user or tenancy. |  |
| Invitation Code | Text input + condition: is, is not, contains, is empty, is not empty | Compare invitation code value. |  |
| Discount Code | Text input + condition: is, is not, contains, is empty, is not empty | Compare discount code value. |  |
| Number of Payment | Number input + condition: equal to, greater than, less than, at least, at most | Count completed successful payments by user account by default. If tenancy-level count is needed later, add a separate filter field. |  |
| eKYC | Dropdown: passed, rejected, absent | Compare eKYC status. Absent means no eKYC record exists. |  |
| Rent Coupon | Dropdown: coupon exists, coupon absent | Check whether user/tenancy has rent coupon. |  |
| Tenancy Status | Dropdown: tenancy exists, tenancy absent, approved, not complete, rejected, expired | Compare current tenancy status. |  |
| User Idle Days | Number input + condition: at least, greater than | Compare number of days since last app activity. Suggested additional rule. |  |
| Push Permission Status | Dropdown: enabled, disabled | Filter users by whether app push permission is enabled. Suggested additional rule. |  |
| Language Preference | Dropdown: TC, EN, SC | Filter by user's preferred app language, if stored. Suggested additional rule. |  |

### 5.4 Upload List Mode

| Item | Detail | Spec | IT Status / Remark |
| --- | --- | --- | --- |
| Upload recipient list | File upload | Admin uploads custom recipient list. Accepted formats: CSV and Excel. Required identifier: user ID. Optional additional supported identifiers may include customer ID or device ID if existing data supports matching. |  |
| Validate uploaded list | System behavior | Validate file format, required column, duplicate rows, invalid IDs, and users not eligible for selected platform. |  |
| Upload status | Status label | Show Uploading, Uploaded, Failed. Failed status must show reason. |  |
| Result summary | Read-only summary | Show total rows, valid recipients, duplicated rows, rejected rows. |  |
| Show rejected list | Button/link | Allow admin to view or download rejected rows with rejection reason. |  |
| Store uploaded list | System behavior | Store original uploaded list and validated recipient list with notification record for audit. |  |

### 5.5 Event Trigger Mode

Event Trigger Mode is used for push notifications sent after a system event happens. Event triggering conditions are not filtering rule conditions.

If Event Trigger mode is selected, Push Schedule must not apply. Hide or disable Send Now, Specific Date/Time, and Recurring schedule fields.

| Item | Detail | Spec | IT Status / Remark |
| --- | --- | --- | --- |
| Event Trigger | Dropdown | Admin selects one event trigger. Values are managed by system configuration. |  |
| Event Delay | Number input | Optional delay in minutes after event occurs. If empty, send immediately after event qualifies. |  |
| TTL / Expiry | Dropdown | Values: 1 Hour, 6 Hours, 24 Hours, 3 Days. Notification must not be delivered after TTL expires. |  |
| Schedule rule | System behavior | Push Schedule does not apply when Event Trigger is selected. |  |
| Trigger audit | System behavior | Store selected event trigger, delay, TTL, and trigger condition with notification record. |  |

#### 5.5.1 Event Trigger Definitions

| Event Trigger | Details / Logic | IT Status / Remark |
| --- | --- | --- |
| User completes registration | Trigger when user registration is completed. |  |
| User idle for 25 Days | Trigger when user has no qualifying app activity for 25 days. Qualifying activity means app open, login, or authenticated in-app API activity. |  |
| Rent due soon | Trigger when rent is due in 4 business days. Business day calculation should exclude Saturday and Sunday; public holiday handling is listed as an open decision. |  |
| Rent due today | Trigger when rent due date equals current date. |  |
| Tenancy Status - Approved | Trigger when system status becomes 已核實租約. |  |
| Tenancy Status - Not Complete | Trigger when system status becomes 未完成租約. |  |
| Tenancy Status - Rejected | Trigger when tenancy is rejected. |  |
| Tenancy Expiry Approaching | System detects which tenancy ID is expiring within 30 calendar days. |  |
| Tenancy Expired | System detects expired tenancy ID. |  |
| Tenancy not uploaded after registration | Trigger when user registered but did not upload tenancy within 7 calendar days. |  |
| Payment successful | Trigger after successful rent payment. |  |
| Payment failed | Trigger after failed payment. |  |
| Others / future events | System should support future trigger additions by configuration if the trigger can be mapped to an existing backend event. |  |

### 5.6 Push Schedule

Push Schedule applies only when Target Audience is All Users, Filtering, or Upload List.

| Item | Detail | Spec | IT Status / Remark |
| --- | --- | --- | --- |
| Schedule mode | Select bullet / radio button | Values: Send Now, Specific Date/Time, Recurring. Admin must select one. |  |
| Send Now | Schedule option | Send immediately after admin publishes and system validation passes. |  |
| Specific Date/Time | Date and time input | Admin selects date in `YYYY-MM-DD` and time in `HH:MM`. Date/time must not be in the past. |  |
| Recurring | Schedule option | Admin selects frequency and valid date range. |  |
| Recurring frequency | Dropdown | Values: Daily, Weekly, Bi-weekly, Monthly. |  |
| Valid Date From | Date input | Required for recurring schedule. |  |
| Valid Date To | Date input | Required for recurring schedule. Must be same as or after From date. |  |
| Quiet Hours linkage | System behavior | Normal priority respects Quiet Hours. High priority ignores Quiet Hours. |  |

### 5.7 Actions and Popups

| Action | Trigger | Popup / Result | IT Status / Remark |
| --- | --- | --- | --- |
| Send Test Push | Admin clicks Send Test Push | Popup opens. Admin enters target user ID. Popup shows status: Sending, Sent, or Failed. Popup has Confirm/Close button. Test push must not create official sent history record. |  |
| Save as Template | Admin clicks Save as Template | Popup opens. Admin enters Template Name. Popup has text input and Save button. Save current content, target setup, rules, and schedule defaults as template. |  |
| Publish Now | Admin clicks Publish Now | System validates all required fields. Popup shows status: Publishing, Published, or Failed. Popup has Confirm/Close button. |  |
| Validation failure | Any action requiring validation | Popup or inline error must clearly show missing/invalid fields. |  |

## 6. Scheduled Notification

The Scheduled Notification page lists pending scheduled notifications. Cards must show TC content by default.

| Item | Detail | Spec | IT Status / Remark |
| --- | --- | --- | --- |
| Search | Search input | Search by title, category, content type, target, publish date, or creator if available. |  |
| Filter | Filter button / filter panel | Filter by target, category, platform, priority, and publish date range. |  |
| Card title | TC title by default | Each card shows TC title. |  |
| Publish Date and Time | Date/time display | Show scheduled publish date/time. For recurring notification, show next publish time and recurrence summary. |  |
| Target | Display field | Values: All Users, Filtered, Upload, Trigger. Replaces "Audience type". |  |
| Category | Display field | Selected when notification is set up. Category values are managed in Setting. |  |
| Expand / collapse | Click action | Opens details panel below card. |  |
| Edit | Button | Opens editable details. Admin can save changes if notification has not been sent. |  |
| Disable | Button | Disables scheduled notification. Disabled notification must not be sent. |  |
| Delete | Button | Soft deletes scheduled notification from active management. Deleted record is hidden from active list but retained for audit. |  |
| Expanded language content | Detail view | Show Title and Body in TC, EN, SC side by side where possible. Order must be TC, EN, SC. |  |
| Expanded target details | Detail view | Show full target setup: All Users, filter rules, upload list summary, or event trigger condition. |  |
| Expanded schedule details | Detail view | Show schedule mode, date/time, recurring frequency, valid date range, priority, platform, and Quiet Hours effect. |  |

## 7. Templates

The Templates page lists saved notification templates. Cards must show TC content by default.

| Item | Detail | Spec | IT Status / Remark |
| --- | --- | --- | --- |
| Search | Search input | Search by template name, title, category, content type, target, or creator if available. |  |
| Filter | Filter button / filter panel | Filter by target, category, content type, platform, and priority. |  |
| Template name | Display field | Show saved template name. |  |
| Card title | TC title by default | Show TC title/content summary by default. |  |
| Create Date | Date/time display | Show template creation date/time. |  |
| Target | Display field | Values: All Users, Filtered, Upload, Trigger. Replaces "Audience type". |  |
| Category | Display field | Selected category stored in template. Category values are managed in Setting. |  |
| Expand / collapse | Click action | Opens details panel below card. |  |
| Edit | Button | Allows admin to edit template details. |  |
| Delete | Button | Deletes template if it is not used by an active scheduled or trigger notification. Historical sent notifications keep their own audit snapshot even if source template is later deleted. |  |
| Create New Notification | Button | Opens New Notification page pre-filled with template settings. Admin can edit before publishing. |  |
| Expanded language content | Detail view | Show Title and Body in TC, EN, SC side by side where possible. Order must be TC, EN, SC. |  |
| Expanded target details | Detail view | Show full target setup saved in template. |  |

## 8. Notification History

The Notification History page lists sent notifications. Cards must show TC content by default.

| Item | Detail | Spec | IT Status / Remark |
| --- | --- | --- | --- |
| Search | Search input | Search by title, category, content type, target, publish date, or creator if available. |  |
| Filter | Filter button / filter panel | Filter by target, category, platform, priority, publish date range, and status. |  |
| Card title | TC title by default | Show TC title/content summary by default. |  |
| Publish Date and Time | Date/time display | Show actual publish/send date and time. |  |
| Target | Display field | Values: All Users, Filtered, Upload, Trigger. Replaces "Audience type". |  |
| Category | Display field | Selected category used by sent notification. Category values are managed in Setting. |  |
| Sent Count | Metric | Number of push notifications sent. |  |
| Delivered Count | Metric | Number delivered, if available from push provider. |  |
| Opened Count | Metric | Number opened, if app tracking supports it. |  |
| Failed Count | Metric | Number failed. |  |
| Expand / collapse | Click action | Opens read-only details panel below card. |  |
| Create New Notification | Button | Opens New Notification page pre-filled from this history record. New notification must be editable before publishing. |  |
| Expanded language content | Detail view | Show Title and Body in TC, EN, SC side by side where possible. Order must be TC, EN, SC. |  |
| Expanded target details | Detail view | Show target type and rules/trigger/upload summary. Do not display full audience list directly because it can be very long. |  |
| Download Audience List | Button | Keep download button. Download the audience list used for the sent notification. |  |
| Rules / trigger details | Show/hide section | Allow admin to show or hide rules or event trigger condition. |  |
| Audience list display | Not shown inline | Do not show full audience list inline. Use download only. |  |

## 9. Setting

### 9.1 Quiet Hours

| Item | Detail | Spec | IT Status / Remark |
| --- | --- | --- | --- |
| Quiet Hours From | Time input | Admin sets quiet-hour start time. |  |
| Quiet Hours To | Time input | Admin sets quiet-hour end time. |  |
| Normal priority behavior | System behavior | Normal push must not send during Quiet Hours. If a normal push is scheduled inside Quiet Hours, system holds it and sends after Quiet Hours ends. |  |
| High priority behavior | System behavior | High priority ignores Quiet Hours. |  |

### 9.2 Notification Categories

Notification Category is for admin users to identify notification type.

| Item | Detail | Spec | IT Status / Remark |
| --- | --- | --- | --- |
| Category list | Management list | Show all categories. Default categories: Reminder, Promotion, Transaction, Update, Onboarding, Other. |  |
| Default category protection | System rule | Default categories cannot be deleted. |  |
| Add New Category | Button | Opens popup. Admin enters category name and clicks Create. |  |
| Category name | Popup text input | Required. Must not duplicate existing category name. |  |
| Delete category | Button | New/custom category can be deleted only if it is not currently used by scheduled or active notification/template. |  |
| Used category rule | System validation | If category is used by scheduled or active notification/template, deletion must be blocked with clear message. |  |
| Category linkage | System behavior | Category dropdown in New Notification uses this setting list. |  |

### 9.3 Content Types

Content Type is for admin users to identify the content subject/type.

| Item | Detail | Spec | IT Status / Remark |
| --- | --- | --- | --- |
| Content type list | Management list | Show all content types. Default types: Rent Payment, Document Upload, Tenancy Renewal, Maintenance, Other. |  |
| Default type protection | System rule | Default content types cannot be deleted. |  |
| Add New Type | Button | Opens popup. Admin enters content type name and clicks Create. |  |
| Content type name | Popup text input | Required. Must not duplicate existing content type name. |  |
| Delete content type | Button | New/custom content type can be deleted only if it is not currently used by scheduled or active notification/template. |  |
| Used type rule | System validation | If content type is used by scheduled or active notification/template, deletion must be blocked with clear message. |  |
| Content type linkage | System behavior | Content Type dropdown in New Notification uses this setting list. |  |

### 9.4 Saved Filter Rules

Saved Filter Rules are reusable filtering rule sets. They are not event triggers.

| Item | Detail | Spec | IT Status / Remark |
| --- | --- | --- | --- |
| Saved rule list | Management list | Show rule set name, rule summary, created/updated date, created/updated by if available. |  |
| Show details | Expand / details view | Show full rule set using the same rule table presentation as New Notification > Filtering Mode. |  |
| Add New Rule | Button | Opens popup to create a new rule set. |  |
| Rule set name | Popup text input | Required. Replaces Saved Rules dropdown in this setting popup. |  |
| Rule builder in popup | Rule table | Same presentation as 5.3 Filtering Mode: Field, Condition, Value, Delete Row action, Add Rule button. |  |
| Save rule set | Button | Saves rule set after validation. |  |
| Edit rule set | Button | Opens same popup with existing rules populated. |  |
| Delete rule set | Button | Deletes saved rule set if not currently used by active/scheduled notification. |  |
| Used rule validation | System validation | If saved rule set is used by active/scheduled notification, deletion must be blocked. Historical sent notifications keep their own audit snapshot. |  |
| Linkage to New Notification | System behavior | Saved Rules dropdown in New Notification > Filtering Mode uses this saved rule list. |  |

## 10. Default Field Definitions

Default Field Definitions are for filtering rules only. They are not event trigger definitions.

IT must map each field to a backend data source, data type, allowed conditions, validation rule, and query logic.

| Item | What Appears to Admin User | What It Means to System / IT | IT Status / Remark |
| --- | --- | --- | --- |
| Registration Date | Date field with on/before/after | User registration date in system. |  |
| Tenancy Upload Date | Date field with on/before/after/is empty/is not empty | Date tenancy document was uploaded. |  |
| Tenancy Approval Date | Date field with on/before/after | Date tenancy was approved. |  |
| Tenancy Amount | Number field with equal/greater/less/at least/at most | Numeric tenancy amount. |  |
| Last Payment Date | Date field with on/before/after | Most recent successful rent payment date. |  |
| Last Payment Amount | Number field with equal/greater/less/at least/at most | Most recent successful payment amount; combine split-card payment where applicable. |  |
| Tenancy Type | Dropdown or text field | Tenancy type value stored in system. |  |
| App Version | Version input | Installed app version; IT must support version comparison. |  |
| Payment Type | Dropdown or text field | Payment method/type stored in payment records. |  |
| Promotion Type | Dropdown or text field | Promotion type attached to user, tenancy, or campaign. |  |
| Invitation Code | Text input | Invitation code stored for user/account. |  |
| Discount Code | Text input | Discount code stored for user/account/payment. |  |
| Number of Payment | Number input | Count completed successful payments by user account. |  |
| eKYC | Dropdown: passed/rejected/absent | eKYC status. Absent means no eKYC record. |  |
| Rent Coupon | Dropdown: coupon exists/coupon absent | Whether rent coupon exists for user/tenancy. |  |
| Tenancy Status | Dropdown | Tenancy status: exists, absent, approved, not complete, rejected, expired. |  |
| User Idle Days | Number input | Days since last qualifying app activity. Suggested additional field. |  |
| Push Permission Status | Dropdown: enabled/disabled | Whether user has enabled push notification permission. Suggested additional field. |  |
| User Language Preference | Dropdown: TC/EN/SC | User's preferred language, if stored. Suggested additional field. |  |
| Device OS | Dropdown: iOS/Android | Device operating system. Useful when platform selection needs more detailed filtering. Suggested additional field. |  |

## 11. Event Trigger Definitions

Event triggers are system events that can send push notifications. They are separate from filtering rules.

| Event Trigger | Admin Display | System / IT Logic | IT Status / Remark |
| --- | --- | --- | --- |
| User completes registration | User completes registration | Send when registration completion event is recorded. |  |
| User idle for 25 Days | User idle for 25 Days | Send when user has no qualifying activity for 25 days. |  |
| Rent due soon | Rent due soon | Send when rent is due in 4 business days. |  |
| Rent due today | Rent due today | Send when rent due date is today. |  |
| Tenancy Status - Approved | Tenancy Status - Approved | Send when tenancy status becomes 已核實租約. |  |
| Tenancy Status - Not Complete | Tenancy Status - Not Complete | Send when tenancy status becomes 未完成租約. |  |
| Tenancy Status - Rejected | Tenancy Status - Rejected | Send when tenancy status becomes rejected. |  |
| Tenancy Expiry Approaching | Tenancy Expiry Approaching | Send when tenancy is within 30 calendar days of expiry. |  |
| Tenancy Expired | Tenancy Expired | Send when tenancy is expired. |  |
| Tenancy not uploaded after registration | Tenancy not uploaded after registration | Send when user registered but tenancy upload is missing after defined number of days. |  |
| Payment successful | Payment successful | Send after successful payment event. |  |
| Payment failed | Payment failed | Send after failed payment event. |  |
| Future events | Others | System should allow additional event trigger definitions later if they can be mapped to existing backend events. |  |

## 12. Data and Audit Requirements

| Item | Detail | Spec | IT Status / Remark |
| --- | --- | --- | --- |
| Notification content | Stored data | Store TC, EN, SC title and body, images, action buttons, category, content type, deep link, priority, and platform. |  |
| Target setup | Stored data | Store selected target mode and related details: all users, filter rules, uploaded list, or event trigger. |  |
| Audience result | Stored data | Store resolved audience count. For filtered/uploaded notifications, store or reference the exact audience list used. |  |
| Schedule setup | Stored data | Store schedule mode, date/time, recurring frequency, valid date range, and Quiet Hours handling. |  |
| Template source | Stored data | If created from template, store source template ID/name. |  |
| History source | Stored data | If created from history, store source notification ID. |  |
| User audit | Stored data | Store created by, created time, updated by, updated time, published by, published time. |  |
| Send metrics | Stored data | Store sent, delivered, opened, and failed counts where available. |  |
| Rule audit | Stored data | Store exact filter rules or event trigger condition used at publish time, not only the current setting value. |  |

## 13. Access and Validation

| Item | Detail | Spec | IT Status / Remark |
| --- | --- | --- | --- |
| Access control | Admin permission | Only authorized admin users can access this dashboard. |  |
| Required content | Validation | Block publish if required title/body/category/content type/target is missing. |  |
| Language validation | Validation | Block publish if required TC, EN, or SC title/body is missing, unless business later allows optional languages. |  |
| Audience validation | Validation | Block publish if target mode is missing or selected target setup is incomplete. |  |
| Filter validation | Validation | Rule rows must have field, condition, and valid value. |  |
| Upload validation | Validation | Uploaded list must pass format and recipient validation. |  |
| Schedule validation | Validation | Date/time must not be in the past. Recurring valid date range must be valid. |  |
| Event trigger validation | Validation | Event Trigger mode must have trigger selected. Push Schedule must not be submitted with Event Trigger mode. |  |
| Category/type deletion validation | Validation | Cannot delete category/type currently used by scheduled or active notification/template. |  |

## 14. Acceptance Criteria

| Requirement | Acceptance Criteria | IT Status / Remark |
| --- | --- | --- |
| New Notification | Admin can create notification with TC, EN, SC content, category, content type, action button, priority, platform, target, and schedule/trigger. |  |
| Target modes | Admin can publish using All Users, Filtering, Upload List, and Event Trigger modes. |  |
| Filtering | Admin can build rules, add/delete rule rows, run filter, view result count, show/download audience list, and save rules. |  |
| Saved rules | Admin can add/edit/delete saved filter rules in Setting, and select saved rules in New Notification. |  |
| Event trigger | Event-triggered notification supports trigger, delay, TTL, and no push schedule. |  |
| Scheduled Notification | Admin can search, filter, expand, edit, disable, and delete scheduled notifications. |  |
| Templates | Admin can search, filter, expand, edit, delete, and create new notification from template. |  |
| Notification History | Admin can search, filter, expand, review metrics, download audience list, and create new notification from history. |  |
| Language details | Cards show TC by default. Details show TC, EN, SC in order and side by side where possible. |  |
| Settings | Admin can manage Quiet Hours, categories, content types, and saved filter rules with deletion protections. |  |
| Audit | Notification records retain exact content, rules, audience, schedule/trigger, creator/updater, and metrics. |  |

## 15. Open Decisions for IT / Business

These items must be confirmed before development or during technical design. They do not block understanding of the core requirement.

| Item | Decision Needed | Proposed Default | IT Status / Remark |
| --- | --- | --- | --- |
| Push provider | Confirm push provider and available delivery/open metrics. | Use existing app push provider. |  |
| Deep link format | Confirm exact allowed deep-link format and validation rule. | `app://module/action` style deep link. |  |
| Public holiday handling | Confirm whether Hong Kong public holidays are excluded from "business day" calculation. | Exclude Saturday/Sunday first; add public holidays if calendar data is available. |  |
| Active notification definition | Confirm which records block category/type/rule deletion. | Scheduled, recurring, and active trigger-enabled notifications block deletion. Historical sent records do not block because audit snapshot is stored. |  |
| Uploaded list identifiers | Confirm whether identifiers other than user ID are supported. | User ID is required identifier. |  |
| Opened Count | Confirm whether app has event tracking for notification open. | Show only if tracking exists; otherwise hide or show N/A. |  |
