Test Type: Component UI

Feature: Leased Assets - Lessee Asset Upload with Data Sharing and Asset Matching Validation (FS-2461)

Purpose:\
Validate the Leased Assets page (Asset Settings → Leased Assets) and its Import and Import Results views in px-web-app: the three-state Data Sharing value (Yes, No, Mismatch), the default Mismatch + Yes filter and Mismatch-first order, telemetry withheld for No and Mismatch, empty and disabled states, search, sorting and paging, the DataSharing import template, and Import Results.

Source:\
The 38 Zephyr Test issues FS-3097 to FS-3134 in Jira, parented to Epic FS-2461. Their text is copied here unchanged from Jira as of 2026-12-10.

Component Location:\
microservice: px-web-app

Base URLs (optional):\
app_ui: {It must be updated by the test reviewer}

---

## FS-3097 - Page asks the tester to pick a lessee organization first

**Preconditions**

- The tester can open the web app
- The tester is logged in as a Lessor Organization Admin
- The tester's organization leases trailers to a lessee organization
- The lessee organization has trailers that report location and battery data
- The tester has opened Asset Settings and clicked the Leased Assets tab
- No lessee organization is selected yet

**Test Steps**

1. The tester looks at the Leased Assets page

**Expected Result**

- The message "No Lessee Organization Selected" is shown
- The text "Select a lessee organization to view its leased assets." is shown below it
- No table of assets is shown
- The Import button cannot be clicked
- Hovering over Export shows "Select a Lessee Organization to enable Export."

Automation Recommendation: Do not automate\
Status: Closed\
EMTE: 0.25\
Jira: [FS-3097](https://safefleet.atlassian.net/browse/FS-3097)

---

## FS-3098 - Lessee organization with no leased assets shows a message pointing to Import

**Preconditions**

- The tester can open the web app
- The tester is logged in as a Lessor Organization Admin
- The tester's organization leases trailers to a lessee organization
- The lessee organization has trailers that report location and battery data
- The tester has opened Asset Settings and clicked the Leased Assets tab
- A lessee organization that has no leased assets

**Test Steps**

1. The tester selects that organization in the Lessee Organization dropdown

**Expected Result**

- The message "No Leased Assets!" is shown
- The text 'Click "Import" to add leased assets.' is shown below it
- The Import button can be clicked
- Hovering over Export shows "There is nothing to export yet — Import leased assets first."

Automation Recommendation: Do not automate\
Status: Closed\
EMTE: 0.25\
Jira: [FS-3098](https://safefleet.atlassian.net/browse/FS-3098)

---

## FS-3099 - Page shows the five expected columns

**Preconditions**

- The tester can open the web app
- The tester is logged in as a Lessor Organization Admin
- The tester's organization leases trailers to a lessee organization
- The lessee organization has trailers that report location and battery data
- The tester has opened Asset Settings and clicked the Leased Assets tab
- The lessee organization has at least one leased asset

**Test Steps**

1. The tester selects the lessee organization in the dropdown

**Expected Result**

- The table shows the columns Asset Name, VIN, Data Sharing, Last Reported and GPS Battery
- Every row shows Yes, No or Mismatch in the Data Sharing column
- No row has an empty Data Sharing value

Automation Recommendation: Do not automate\
Status: Closed\
EMTE: 0.25\
Jira: [FS-3099](https://safefleet.atlassian.net/browse/FS-3099)

---

## FS-3100 - By default only Mismatch and Yes records are shown

**Preconditions**

- The tester can open the web app
- The tester is logged in as a Lessor Organization Admin
- The tester's organization leases trailers to a lessee organization
- The lessee organization has trailers that report location and battery data
- The tester has opened Asset Settings and clicked the Leased Assets tab
- The lessee organization has some assets with Data Sharing Yes, some with No and some with Mismatch

**Test Steps**

1. The tester selects the lessee organization in the dropdown

**Expected Result**

- The Data Sharing filter shows Mismatch and Yes ticked and No not ticked
- The table lists the Mismatch and Yes assets
- None of the No assets are listed
- The total count shown matches the number of Mismatch and Yes assets only

Automation Recommendation: Do not automate\
Status: Closed\
EMTE: 0.25\
Jira: [FS-3100](https://safefleet.atlassian.net/browse/FS-3100)

---

## FS-3101 - Mismatch records are always listed at the top

**Preconditions**

- The tester can open the web app
- The tester is logged in as a Lessor Organization Admin
- The tester's organization leases trailers to a lessee organization
- The lessee organization has trailers that report location and battery data
- The tester has opened Asset Settings and clicked the Leased Assets tab
- The lessee organization has both Mismatch and Yes assets
- The tester has not clicked any column header to sort

**Test Steps**

1. The tester selects the lessee organization in the dropdown

**Expected Result**

- All Mismatch rows appear at the top of the table
- All Yes rows appear below the last Mismatch row

Automation Recommendation: Do not automate\
Status: Closed\
EMTE: 0.25\
Jira: [FS-3101](https://safefleet.atlassian.net/browse/FS-3101)

---

## FS-3102 - Mismatch-first order continues on the next page

**Preconditions**

- The tester can open the web app
- The tester is logged in as a Lessor Organization Admin
- The tester's organization leases trailers to a lessee organization
- The lessee organization has trailers that report location and battery data
- The tester has opened Asset Settings and clicked the Leased Assets tab
- The lessee organization has more Mismatch assets than fit on one page, plus some Yes assets

**Test Steps**

1. The tester selects the lessee organization and goes to page 2

**Expected Result**

- Page 1 shows only Mismatch rows
- On page 2 the remaining Mismatch rows appear before any Yes row
- No Mismatch row appears on any page after a Yes row

Automation Recommendation: Do not automate\
Status: Closed\
EMTE: 0.25\
Jira: [FS-3102](https://safefleet.atlassian.net/browse/FS-3102)

---

## FS-3103 - Yes records show location and battery data

**Preconditions**

- The tester can open the web app
- The tester is logged in as a Lessor Organization Admin
- The tester's organization leases trailers to a lessee organization
- The lessee organization has trailers that report location and battery data
- The tester has opened Asset Settings and clicked the Leased Assets tab
- An asset with Data Sharing Yes that has recently reported

**Test Steps**

1. The tester finds that asset in the table

**Expected Result**

- Its Last Reported cell shows a date and time
- Its GPS Battery cell shows a value

Automation Recommendation: Do not automate\
Status: Closed\
EMTE: 0.25\
Jira: [FS-3103](https://safefleet.atlassian.net/browse/FS-3103)

---

## FS-3104 - No and Mismatch records hide location and battery data

**Preconditions**

- The tester can open the web app
- The tester is logged in as a Lessor Organization Admin
- The tester's organization leases trailers to a lessee organization
- The lessee organization has trailers that report location and battery data
- The tester has opened Asset Settings and clicked the Leased Assets tab
- One asset with Data Sharing No and one with Data Sharing Mismatch, both of which have recently reported
- The tester has ticked No in the Data Sharing filter so both are listed

**Test Steps**

1. The tester finds those two assets in the table

**Expected Result**

- Their Asset Name, VIN and Data Sharing cells are filled in
- Their Last Reported cells are empty
- Their GPS Battery cells are empty

Automation Recommendation: Do not automate\
Status: Closed\
EMTE: 0.25\
Jira: [FS-3104](https://safefleet.atlassian.net/browse/FS-3104)

---

## FS-3105 - Lessee renaming a trailer turns the record into Mismatch and renaming it back turns it into Yes

**Preconditions**

- The tester can open the web app
- The tester is logged in as a Lessor Organization Admin
- The tester's organization leases trailers to a lessee organization
- The lessee organization has trailers that report location and battery data
- The tester has opened Asset Settings and clicked the Leased Assets tab
- An asset "TRL-100" shows Data Sharing Yes with Last Reported and GPS Battery filled in

**Test Steps**

1. A lessee user renames the trailer from "TRL-100" to "TRL-100-NEW" in the lessee organization
2. The tester refreshes the Leased Assets page
3. The lessee user renames the trailer back to "TRL-100"
4. The tester refreshes the Leased Assets page without importing anything

**Expected Result**

After step 2:

- The record now shows Data Sharing Mismatch
- It has moved to the top of the table
- Its Last Reported and GPS Battery cells are empty

After step 4:

- The record shows Data Sharing Yes again with Last Reported and GPS Battery filled in

Automation Recommendation: Do not automate\
Status: Closed\
EMTE: 0.25\
Jira: [FS-3105](https://safefleet.atlassian.net/browse/FS-3105)

---

## FS-3106 - Lessee changing the VIN, moving or deleting a trailer turns the record into Mismatch

**Preconditions**

- The tester can open the web app
- The tester is logged in as a Lessor Organization Admin
- The tester's organization leases trailers to a lessee organization
- The lessee organization has trailers that report location and battery data
- The tester has opened Asset Settings and clicked the Leased Assets tab
- An asset shows Data Sharing Yes on the Leased Assets page

**Test Data (run the test once for each row)**

| lessee change |
|---|
| changes the trailer's VIN |
| moves the trailer to a different organization |
| deletes the trailer |

**Test Steps**

1. A lessee user <lessee change>
2. The tester refreshes the Leased Assets page

**Expected Result**

- A record with Data Sharing Mismatch appears at the top of the table
- Its Last Reported and GPS Battery cells are empty

Automation Recommendation: Do not automate\
Status: Closed\
EMTE: 0.25\
Jira: [FS-3106](https://safefleet.atlassian.net/browse/FS-3106)

---

## FS-3107 - Lessee making a trailer inactive does not cause Mismatch

**Preconditions**

- The tester can open the web app
- The tester is logged in as a Lessor Organization Admin
- The tester's organization leases trailers to a lessee organization
- The lessee organization has trailers that report location and battery data
- The tester has opened Asset Settings and clicked the Leased Assets tab
- An asset shows Data Sharing Yes on the Leased Assets page

**Test Steps**

1. A lessee user sets the trailer to inactive without changing its name, VIN or organization
2. The tester refreshes the Leased Assets page

**Expected Result**

- The record still shows Data Sharing Yes

Automation Recommendation: Do not automate\
Status: Closed\
EMTE: 0.25\
Jira: [FS-3107](https://safefleet.atlassian.net/browse/FS-3107)

---

## FS-3108 - Ticking and unticking No in the filter

**Preconditions**

- The tester can open the web app
- The tester is logged in as a Lessor Organization Admin
- The tester's organization leases trailers to a lessee organization
- The lessee organization has trailers that report location and battery data
- The tester has opened Asset Settings and clicked the Leased Assets tab
- The lessee organization has Yes, No and Mismatch assets

**Test Steps**

1. The tester ticks No in the Data Sharing filter
2. The tester unticks No in the Data Sharing filter

**Expected Result**

After step 1:

- The No assets are added to the table, below the Mismatch and Yes rows
- The total count goes up by the number of No assets

After step 2:

- The No assets disappear from the table again

Automation Recommendation: Do not automate\
Status: Closed\
EMTE: 0.25\
Jira: [FS-3108](https://safefleet.atlassian.net/browse/FS-3108)

---

## FS-3109 - Filtering to a single Data Sharing value

**Preconditions**

- The tester can open the web app
- The tester is logged in as a Lessor Organization Admin
- The tester's organization leases trailers to a lessee organization
- The lessee organization has trailers that report location and battery data
- The tester has opened Asset Settings and clicked the Leased Assets tab
- The lessee organization has Yes, No and Mismatch assets

**Test Data (run the test once for each row)**

| value |
|---|
| Yes |
| No |
| Mismatch |

**Test Steps**

1. The tester ticks only <value> in the Data Sharing filter

**Expected Result**

- Only assets with Data Sharing <value> are listed
- The total count matches the number of those assets

Automation Recommendation: Do not automate\
Status: Closed\
EMTE: 0.25\
Jira: [FS-3109](https://safefleet.atlassian.net/browse/FS-3109)

---

## FS-3110 - Sorting by a column and clearing the sort

**Preconditions**

- The tester can open the web app
- The tester is logged in as a Lessor Organization Admin
- The tester's organization leases trailers to a lessee organization
- The lessee organization has trailers that report location and battery data
- The tester has opened Asset Settings and clicked the Leased Assets tab
- The lessee organization has more assets than fit on one page

**Test Data (run the test once for each row)**

| column |
|---|
| Asset Name |
| VIN |
| Data Sharing |
| Last Reported |
| GPS Battery |

**Test Steps**

1. The tester clicks the <column> column header to sort ascending, and then again for descending
2. The tester clicks "Clear sort"

**Expected Result**

After step 1:

- Each time the rows are in the correct order, continuing correctly from page 1 onto page 2
- Mismatch rows are no longer forced to the top
- A "Clear sort" link is shown

After step 2:

- Mismatch rows are back at the top, followed by Yes rows
- The "Clear sort" link is no longer shown

Automation Recommendation: Do not automate\
Status: Closed\
EMTE: 0.25\
Jira: [FS-3110](https://safefleet.atlassian.net/browse/FS-3110)

---

## FS-3111 - Switching lessee organization resets to the default order

**Preconditions**

- The tester can open the web app
- The tester is logged in as a Lessor Organization Admin
- The tester's organization leases trailers to a lessee organization
- The lessee organization has trailers that report location and battery data
- The tester has opened Asset Settings and clicked the Leased Assets tab
- The tester has sorted the table by Asset Name

**Test Steps**

1. The tester selects a different lessee organization in the dropdown

**Expected Result**

- The new organization's assets are listed with Mismatch rows first and Yes rows after

Automation Recommendation: Do not automate\
Status: Closed\
EMTE: 0.25\
Jira: [FS-3111](https://safefleet.atlassian.net/browse/FS-3111)

---

## FS-3112 - Searching by asset name or VIN

**Preconditions**

- The tester can open the web app
- The tester is logged in as a Lessor Organization Admin
- The tester's organization leases trailers to a lessee organization
- The lessee organization has trailers that report location and battery data
- The tester has opened Asset Settings and clicked the Leased Assets tab
- The lessee organization has assets "TRL-100" and "TRL-200" with Data Sharing Yes

**Test Steps**

1. The tester types "TRL-100" in the search box and presses Enter
2. The tester clears the search and types the VIN of "TRL-200"
3. The tester searches for text that matches no asset

**Expected Result**

After step 1:

- Only "TRL-100" is listed

After step 2:

- Only "TRL-200" is listed

After step 3:

- No assets are listed and Export cannot be clicked

Automation Recommendation: Do not automate\
Status: Closed\
EMTE: 0.25\
Jira: [FS-3112](https://safefleet.atlassian.net/browse/FS-3112)

---

## FS-3113 - Changing the number of rows per page

**Preconditions**

- The tester can open the web app
- The tester is logged in as a Lessor Organization Admin
- The tester's organization leases trailers to a lessee organization
- The lessee organization has trailers that report location and battery data
- The tester has opened Asset Settings and clicked the Leased Assets tab
- The lessee organization has more assets than the largest page size option

**Test Steps**

1. The tester changes the rows-per-page setting to each available option

**Expected Result**

- Each page shows no more than the chosen number of rows
- The total count stays the same
- Mismatch rows are still listed before Yes rows

Automation Recommendation: Do not automate\
Status: Closed\
EMTE: 0.25\
Jira: [FS-3113](https://safefleet.atlassian.net/browse/FS-3113)

---

## FS-3114 - Exported file matches what is on screen

**Preconditions**

- The tester can open the web app
- The tester is logged in as a Lessor Organization Admin
- The tester's organization leases trailers to a lessee organization
- The lessee organization has trailers that report location and battery data
- The tester has opened Asset Settings and clicked the Leased Assets tab
- The lessee organization has Yes, No and Mismatch assets
- The Data Sharing filter is set to <filter>

**Test Data (run the test once for each row)**

| filter | format |
|---|---|
| Mismatch and Yes (default) | CSV |
| Mismatch and Yes (default) | Excel |
| Mismatch, Yes and No | CSV |

**Test Steps**

1. The tester clicks Export and chooses <format>

**Expected Result**

- The downloaded file has the columns VIN, Asset Name, Data Sharing, Last Reported and GPS Battery
- It contains the same assets shown on screen across all pages, and no others
- No and Mismatch assets have empty Last Reported and GPS Battery values in the file

Automation Recommendation: Do not automate\
Status: Closed\
EMTE: 0.25\
Jira: [FS-3114](https://safefleet.atlassian.net/browse/FS-3114)

---

## FS-3115 - Last Reported time is shown in the tester's own timezone

**Preconditions**

- The tester can open the web app
- The tester is logged in as a Lessor Organization Admin
- The tester's organization leases trailers to a lessee organization
- The lessee organization has trailers that report location and battery data
- The tester has opened Asset Settings and clicked the Leased Assets tab
- The tester's account timezone is set to something other than UTC, for example Eastern Time
- An asset with Data Sharing Yes has recently reported

**Test Steps**

1. The tester notes its Last Reported time on the Leased Assets page
2. Opens the same asset on the asset search page

**Expected Result**

- Both pages show the same date and time, in the format yyyy/MM/dd HH:mm:ss
- The exported file shows the same Last Reported time for that asset

Automation Recommendation: Do not automate\
Status: Closed\
EMTE: 0.25\
Jira: [FS-3115](https://safefleet.atlassian.net/browse/FS-3115)

---

## FS-3116 - Data Sharing cannot be changed from the table

**Preconditions**

- The tester can open the web app
- The tester is logged in as a Lessor Organization Admin
- The tester's organization leases trailers to a lessee organization
- The lessee organization has trailers that report location and battery data
- The tester has opened Asset Settings and clicked the Leased Assets tab
- The table lists Yes and Mismatch assets

**Test Steps**

1. The tester clicks on a Data Sharing cell

**Expected Result**

- Nothing opens and there is no way to change the value from the table
- The third value is spelled "Mismatch" as one word

Automation Recommendation: Do not automate\
Status: Closed\
EMTE: 0.25\
Jira: [FS-3116](https://safefleet.atlassian.net/browse/FS-3116)

---

## FS-3117 - Import screen shows what file is expected

**Preconditions**

- The tester can open the web app
- The tester is logged in as a Lessor Organization Admin
- The tester's organization leases trailers to a lessee organization
- The lessee organization has trailers that report location and battery data
- The tester has opened Asset Settings and clicked the Leased Assets tab
- A lessee organization is selected

**Test Steps**

1. The tester clicks Import

**Expected Result**

- The "Leased Asset Upload" screen opens showing the selected lessee organization's name
- It has a "Download Template" link
- It says "Accepted formats: .xlsx, .xls, .csv."
- It says "Columns required: AssetName, VIN, DataSharing."
- The Import button on this screen cannot be clicked until a file is chosen
- The Asset Settings header and the SKF Assets / Leased Assets tabs are not shown

Automation Recommendation: Do not automate\
Status: Closed\
EMTE: 0.25\
Jira: [FS-3117](https://safefleet.atlassian.net/browse/FS-3117)

---

## FS-3118 - Downloaded template has the new DataSharing column

**Preconditions**

- The tester can open the web app
- The tester is logged in as a Lessor Organization Admin
- The tester's organization leases trailers to a lessee organization
- The lessee organization has trailers that report location and battery data
- The tester has opened Asset Settings and clicked the Leased Assets tab
- The tester is on the Leased Asset Upload screen

**Test Steps**

1. The tester clicks "Download Template" and opens the file

**Expected Result**

- The first row has the columns AssetName, VIN, DataSharing in that order
- There is no IsDelete column

Automation Recommendation: Do not automate\
Status: Closed\
EMTE: 0.25\
Jira: [FS-3118](https://safefleet.atlassian.net/browse/FS-3118)

---

## FS-3119 - Choosing a file by browsing or by drag and drop

**Preconditions**

- The tester can open the web app
- The tester is logged in as a Lessor Organization Admin
- The tester's organization leases trailers to a lessee organization
- The lessee organization has trailers that report location and battery data
- The tester has opened Asset Settings and clicked the Leased Assets tab
- The tester is on the Leased Asset Upload screen

**Test Data (run the test once for each row)**

| method |
|---|
| clicking "Browse Files" and picking it |
| dragging it onto the drop area |

**Test Steps**

1. The tester adds a valid .csv file by <method>
2. The tester clicks the X to remove the file

**Expected Result**

After step 1:

- The file name and size are shown
- The Import button can now be clicked

After step 2:

- "Drag and drop file here" is shown again
- The Import button cannot be clicked

Automation Recommendation: Do not automate\
Status: Closed\
EMTE: 0.25\
Jira: [FS-3119](https://safefleet.atlassian.net/browse/FS-3119)

---

## FS-3120 - Wrong file type is refused

**Preconditions**

- The tester can open the web app
- The tester is logged in as a Lessor Organization Admin
- The tester's organization leases trailers to a lessee organization
- The lessee organization has trailers that report location and battery data
- The tester has opened Asset Settings and clicked the Leased Assets tab
- The tester is on the Leased Asset Upload screen

**Test Steps**

1. The tester chooses a .pdf file

**Expected Result**

- The message "Only .xlsx, .xls or .csv files are accepted." is shown
- The Import button cannot be clicked

Automation Recommendation: Do not automate\
Status: Closed\
EMTE: 0.25\
Jira: [FS-3120](https://safefleet.atlassian.net/browse/FS-3120)

---

## FS-3121 - Cancelling the import changes nothing

**Preconditions**

- The tester can open the web app
- The tester is logged in as a Lessor Organization Admin
- The tester's organization leases trailers to a lessee organization
- The lessee organization has trailers that report location and battery data
- The tester has opened Asset Settings and clicked the Leased Assets tab
- The tester is on the Leased Asset Upload screen with a valid file chosen

**Test Steps**

1. The tester clicks Cancel

**Expected Result**

- The Leased Assets list is shown again, unchanged
- The Asset Settings header and the SKF Assets / Leased Assets tabs are shown again

Automation Recommendation: Do not automate\
Status: Closed\
EMTE: 0.25\
Jira: [FS-3121](https://safefleet.atlassian.net/browse/FS-3121)

---

## FS-3122 - Old file with an IsDelete column is rejected

**Preconditions**

- The tester can open the web app
- The tester is logged in as a Lessor Organization Admin
- The tester's organization leases trailers to a lessee organization
- The lessee organization has trailers that report location and battery data
- The tester has opened Asset Settings and clicked the Leased Assets tab
- An asset shows Data Sharing Yes on the Leased Assets page
- The tester has a file with the columns AssetName, VIN, IsDelete that includes that asset

**Test Steps**

1. The tester imports that file
2. The tester goes back to the Leased Assets list

**Expected Result**

After step 1:

- An error message is shown telling the tester to use the new AssetName, VIN, DataSharing template
- No results summary or results table is shown

After step 2:

- The asset still shows Data Sharing Yes

Automation Recommendation: Do not automate\
Status: Closed\
EMTE: 0.25\
Jira: [FS-3122](https://safefleet.atlassian.net/browse/FS-3122)

---

## FS-3123 - Importing Yes and No rows shows them correctly on the list

**Preconditions**

- The tester can open the web app
- The tester is logged in as a Lessor Organization Admin
- The tester's organization leases trailers to a lessee organization
- The lessee organization has trailers that report location and battery data
- The tester has opened Asset Settings and clicked the Leased Assets tab
- The tester has a file on the new template with two rows for real lessee trailers: "TRL-300" with DataSharing Yes and "TRL-400" with DataSharing No

**Test Steps**

1. The tester imports the file and returns to the Leased Assets list
2. Ticks No in the Data Sharing filter

**Expected Result**

- "TRL-300" shows Data Sharing Yes
- "TRL-400" shows Data Sharing No

Automation Recommendation: Do not automate\
Status: Closed\
EMTE: 0.25\
Jira: [FS-3123](https://safefleet.atlassian.net/browse/FS-3123)

---

## FS-3124 - Import Results summary shows how many rows were added and not matched

**Preconditions**

- The tester can open the web app
- The tester is logged in as a Lessor Organization Admin
- The tester's organization leases trailers to a lessee organization
- The lessee organization has trailers that report location and battery data
- The tester has opened Asset Settings and clicked the Leased Assets tab
- The tester imports a file with 3 rows that match lessee trailers and 2 rows that match nothing

**Test Steps**

1. The Import Results screen opens

**Expected Result**

- The Overall line reads "3 Added and 2 Not Matched"
- The section heading reads "2 Not Matched"
- The Asset Settings header and the SKF Assets / Leased Assets tabs are not shown

Automation Recommendation: Do not automate\
Status: Closed\
EMTE: 0.25\
Jira: [FS-3124](https://safefleet.atlassian.net/browse/FS-3124)

---

## FS-3125 - Rows that did not match show what was uploaded and why they failed

**Preconditions**

- The tester can open the web app
- The tester is logged in as a Lessor Organization Admin
- The tester's organization leases trailers to a lessee organization
- The lessee organization has trailers that report location and battery data
- The tester has opened Asset Settings and clicked the Leased Assets tab
- The tester imports a file where row 2 is "UNKNOWN-1" with DataSharing Yes and row 3 is "UNKNOWN-2" with DataSharing No, and neither trailer exists in the lessee organization

**Test Steps**

1. The Import Results screen opens

**Expected Result**

- The Not Matched table shows the columns Row, Asset, VIN, Data Sharing and Failure Reason
- The row for "UNKNOWN-1" shows Row 2, its VIN, Data Sharing Yes, and "Not Matched" with the not-found reason
- The row for "UNKNOWN-2" shows Row 3, its VIN, Data Sharing No, and "Not Matched" with the not-found reason
- The word "Mismatch" does not appear anywhere on the screen

Automation Recommendation: Do not automate\
Status: Closed\
EMTE: 0.25\
Jira: [FS-3125](https://safefleet.atlassian.net/browse/FS-3125)

---

## FS-3126 - Rows that did not match are not added to the Leased Assets list

**Preconditions**

- The tester can open the web app
- The tester is logged in as a Lessor Organization Admin
- The tester's organization leases trailers to a lessee organization
- The lessee organization has trailers that report location and battery data
- The tester has opened Asset Settings and clicked the Leased Assets tab
- The tester has imported a file where "UNKNOWN-1" did not match

**Test Steps**

1. The tester returns to the Leased Assets list and ticks Yes, No and Mismatch in the filter

**Expected Result**

- "UNKNOWN-1" is not listed

Automation Recommendation: Do not automate\
Status: Closed\
EMTE: 0.25\
Jira: [FS-3126](https://safefleet.atlassian.net/browse/FS-3126)

---

## FS-3127 - Failed rows are listed before successful rows

**Preconditions**

- The tester can open the web app
- The tester is logged in as a Lessor Organization Admin
- The tester's organization leases trailers to a lessee organization
- The lessee organization has trailers that report location and battery data
- The tester has opened Asset Settings and clicked the Leased Assets tab
- The tester imports a file where the matching rows come first and a non-matching row is last

**Test Steps**

1. The Import Results screen opens

**Expected Result**

- The non-matching row is listed before any matching row

Automation Recommendation: Do not automate\
Status: Closed\
EMTE: 0.25\
Jira: [FS-3127](https://safefleet.atlassian.net/browse/FS-3127)

---

## FS-3128 - File where every row matches shows a friendly message, not an error

**Preconditions**

- The tester can open the web app
- The tester is logged in as a Lessor Organization Admin
- The tester's organization leases trailers to a lessee organization
- The lessee organization has trailers that report location and battery data
- The tester has opened Asset Settings and clicked the Leased Assets tab
- The tester imports a file where all 4 rows match lessee trailers

**Test Steps**

1. The Import Results screen opens

**Expected Result**

- The Overall line reads "4 Added and 0 Not Matched"
- The message "No unmatched rows" is shown
- The text "Every row in the imported file matched the lessee organization's assets." is shown
- No error message is shown
- Hovering over the Exception Report export shows "There is nothing to export yet."

Automation Recommendation: Do not automate\
Status: Closed\
EMTE: 0.25\
Jira: [FS-3128](https://safefleet.atlassian.net/browse/FS-3128)

---

## FS-3129 - Exception Report file matches the Not Matched table

**Preconditions**

- The tester can open the web app
- The tester is logged in as a Lessor Organization Admin
- The tester's organization leases trailers to a lessee organization
- The lessee organization has trailers that report location and battery data
- The tester has opened Asset Settings and clicked the Leased Assets tab
- The Import Results screen shows at least two Not Matched rows

**Test Data (run the test once for each row)**

| format |
|---|
| CSV |
| Excel |

**Test Steps**

1. The tester downloads the Exception Report as <format>

**Expected Result**

- The file has the columns Row, Asset, VIN, Data Sharing, Failure Reason in that order
- It has the same rows and values as the Not Matched table on screen

Automation Recommendation: Do not automate\
Status: Closed\
EMTE: 0.25\
Jira: [FS-3129](https://safefleet.atlassian.net/browse/FS-3129)

---

## FS-3130 - A No row for a lessee trailer that is not yet leased is added as No

**Preconditions**

- The tester can open the web app
- The tester is logged in as a Lessor Organization Admin
- The tester's organization leases trailers to a lessee organization
- The lessee organization has trailers that report location and battery data
- The tester has opened Asset Settings and clicked the Leased Assets tab
- The lessee organization has a trailer "TRL-500" that is not yet on the Leased Assets list

**Test Steps**

1. The tester imports a file with one row for "TRL-500", its VIN, and DataSharing No
2. The tester returns to the Leased Assets list
3. The tester ticks No in the Data Sharing filter

**Expected Result**

After step 1:

- The Import Results screen counts it as Added, not as Not Matched

After step 2:

- "TRL-500" is not listed with the default filter

After step 3:

- "TRL-500" is listed with Data Sharing No and empty Last Reported and GPS Battery

Automation Recommendation: Do not automate\
Status: Closed\
EMTE: 0.25\
Jira: [FS-3130](https://safefleet.atlassian.net/browse/FS-3130)

---

## FS-3131 - Re-importing the lessee's new name fixes a Mismatch without creating a duplicate

**Preconditions**

- The tester can open the web app
- The tester is logged in as a Lessor Organization Admin
- The tester's organization leases trailers to a lessee organization
- The lessee organization has trailers that report location and battery data
- The tester has opened Asset Settings and clicked the Leased Assets tab
- The lessee renamed trailer "TRL-100" to "TRL-100-NEW" and the record shows Mismatch

**Test Steps**

1. The tester imports a file with one row for "TRL-100-NEW", the same VIN, and DataSharing Yes
2. Returns to the Leased Assets list

**Expected Result**

- There is only one row for that trailer
- It shows Data Sharing Yes with Last Reported and GPS Battery filled in
- No Mismatch row remains for that trailer

Automation Recommendation: Do not automate\
Status: Closed\
EMTE: 0.25\
Jira: [FS-3131](https://safefleet.atlassian.net/browse/FS-3131)

---

## FS-3132 - Going back from Import Results returns to the list

**Preconditions**

- The tester can open the web app
- The tester is logged in as a Lessor Organization Admin
- The tester's organization leases trailers to a lessee organization
- The lessee organization has trailers that report location and battery data
- The tester has opened Asset Settings and clicked the Leased Assets tab
- The Import Results screen is open

**Test Steps**

1. The tester clicks Back

**Expected Result**

- The Leased Assets list is shown with the default Mismatch and Yes filter
- The Asset Settings header and the SKF Assets / Leased Assets tabs are shown again

Automation Recommendation: Do not automate\
Status: Closed\
EMTE: 0.25\
Jira: [FS-3132](https://safefleet.atlassian.net/browse/FS-3132)

---

## FS-3133 - Who can see the Leased Assets page

**Preconditions**

- The tester can open the web app
- The tester is logged in as a Lessor Organization Admin
- The tester's organization leases trailers to a lessee organization
- The lessee organization has trailers that report location and battery data
- The tester has opened Asset Settings and clicked the Leased Assets tab
- The tester logs in as <user>

**Test Data (run the test once for each row)**

| user | what the tester sees |
|---|---|
| a Super Admin | the Leased Assets tab, with the list, Export and Import |
| a Lessor Organization Admin | the Leased Assets tab, showing only lessee organizations their own organization leases to |
| a lessor organization user who is not an admin | no access to view or export the Leased Assets list |
| a user from the lessee organization | no Leased Assets tab and no Data Sharing values for the lessor's leased trailers |
| a Lessor Organization Admin from a different lessor company | the first lessor's lessee organization is not in the Lessee Organization dropdown |

**Test Steps**

1. The tester opens Asset Settings

**Expected Result**

- <what the tester sees>

Automation Recommendation: Do not automate\
Status: Closed\
EMTE: 0.25\
Jira: [FS-3133](https://safefleet.atlassian.net/browse/FS-3133)

---

## FS-3134 - No notification is sent when a record becomes Mismatch

**Preconditions**

- The tester can open the web app
- The tester is logged in as a Lessor Organization Admin
- The tester's organization leases trailers to a lessee organization
- The lessee organization has trailers that report location and battery data
- The tester has opened Asset Settings and clicked the Leased Assets tab
- An asset shows Data Sharing Yes
- The tester's and the lessee user's notifications and email inboxes are empty

**Test Steps**

1. A lessee user renames that trailer
2. The tester sees the record change to Mismatch on the Leased Assets page

**Expected Result**

- The tester receives no email, in-app notification or alert about it
- The lessee user receives no email, in-app notification or alert about it

Automation Recommendation: Do not automate\
Status: Closed\
EMTE: 0.25\
Jira: [FS-3134](https://safefleet.atlassian.net/browse/FS-3134)

---
