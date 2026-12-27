# STIG Surge

STIG Surge is a single HTML file for reviewing DISA Security Technical Implementation Guide (STIG) checklists, tracking findings by device, and producing compliance reports. Open it locally in a desktop browser. Core assessment work runs offline without an installer, web server, or database service.

> [!IMPORTANT]
> STIG Surge was generated with AI assistance. Obtain your organization’s approval before use. Have the code and data-handling workflow reviewed, test with non-sensitive checklists, and validate results before using them as Risk Management Framework (RMF) evidence.

[What's changed](CHANGELOG.md) · [Saving your work](#saving-your-work) · [Shared folders](#shared-folders) · [Reports](#compliance-reports)

## Quick start

1. Download [stig_surge.html](stig_surge.html) from GitHub using **Download raw file**. Open the downloaded file in a current desktop browser. Chrome or Edge is recommended for folder access and in-place saves.
2. Select **Take a quick tour** to explore the Editing and Management workflows with sample Ubuntu checks. The tour leaves your files and database untouched.
3. Choose **Start fresh** for a new assessment or **Import .stigdb** to resume a saved profile. Enter your assessor name when prompted.
4. Choose **Open CKLBs** and select one or more checklists. Each file must contain one STIG, at least one check, and unique Group IDs.
5. In **Editing → Editor**, select a check. Review its procedure, discussion, and fix. Update the status, finding details, and comments. Paste a screenshot or attach evidence if needed.
6. Choose **Save changes** to record the assessment, then **Save CKLB** if you also need an updated checklist file.

## Saving your work

**Save CKLB** and **Save changes** have different destinations. For example, if you add a screenshot and close a finding, saving only the CKLB preserves the finding result but leaves the screenshot out of that file.

| Action | What it saves |
| --- | --- |
| **Save CKLB** | The active checklist and its target information. Evidence, plans, and revision history stay in the assessment database. |
| **Save changes** | A revision containing pending workspace changes, credited to the assessor. In shared mode, a save with changes writes a separate change file. |
| **File options → Save CKLB + database changes** | Writes the active linked checklist or prompts for a destination, then saves pending database changes. Requires browser write support. |
| **Management → Database → Export .stigdb** | A portable backup of the saved profile, including devices, checklists, history, evidence, and plans. Save pending changes first. |

On supported browsers, opening a file through the file picker or **Open CKLB folder** can link it for in-place saves. A checklist restored from a database prompts for a destination on its first disk save. Later saves reuse that link during the session. **Save as…** changes the destination. Browsers without write access download copies.

Use **File options** to configure autosave for linked files or choose a backup folder. If a file changed outside STIG Surge, review both copies before replacing anything.

> [!WARNING]
> The app does not encrypt its files or browser storage. Browser copies are enabled by default. Export a backup before clearing site data, moving the HTML file, or switching computers. Under **Management → Database → Open or switch database**, turn off **Keep saved revisions in this browser** to download a database on each standalone save.

## Editing and comparison

| Workspace | What to do |
| --- | --- |
| **Editor** | Switch between checklist tabs, update target details, inspect check guidance, and attach evidence. |
| **Bulk edit** | Select compatible checklists of the same release. Filter by identifiers, text, status, severity, or missing results. Confirm the selected files and Group IDs before applying changes. Named filters are stored in the browser. |
| **Compliance diff** | Compare two checklists of the same release for changes in status, comments, and finding details. |
| **Version update** | Choose the old and new releases of the same STIG. Review revisions, highlighted text, and added or retired checks. Turn off **Hide minor wording changes** for a complete text review. |

**Create updated copy** starts with the new checklist, copies the old target, and transfers results only when the Group ID and compared rule fields match. Other results retain the values supplied in the new file. The wording filter only changes the display. Plans and evidence stay with the original records. Review the new copy before using it.

## Devices and history

In **Management → Device map**, select a device to inspect its system information, associated checklists, open findings, and compliance history. Add devices before assessments arrive, then import or link their checklists. Verify automatic hostname or FQDN matches. Removed devices retain their history and are excluded from active totals.

To trace one finding, open **Management → Database → Revision history**, select the checklist, filter by Group ID, and compare two revisions. Export history or comparison CSVs for review. Assessor names and timestamps are supplied locally, and saved files can be edited externally. Retain approved records separately.

## Shared folders

A team can exchange revisions through an approved local folder, including a locally synchronized SharePoint library. The sync client handles file transfer. STIG Surge does not connect directly to SharePoint.

1. Have one person save the starting profile and select **Create in empty folder** in the database's shared-folder settings. This creates `Baseline.stigdb` and a `Changes/` directory.
2. After synchronization, each reviewer opens the same parent folder using **Open shared folder** and supplies their own assessor name. Use the same application build across the team.
3. Select **Save changes** to write a uniquely named `.stigdelta` file. After synchronization, select **Refresh** to merge available revisions. Resolve competing edits to the same field and save the resolution.

Keep the baseline and change files together. If the folder appears empty when joining an existing team, cancel initialization and check that the files are available locally. For manual exchange, use **Export changes** and **Merge change files** with copies of the same profile. **Export last save** requires the recipient to have earlier revisions.

## Compliance reports

Open **Management → Compliance reports**. Choose a device or all devices, then select **Summary** or **Detailed**. Leave **As of** blank to include pending changes. A past date uses saved revisions only.

- **Summary** shows device and checklist counts, findings, and compliance scores.
- **Detailed** includes each check and its evidence. HTML and print output embed supported screenshots. CSV includes attachment metadata.
- **Compliance** is the number of *Not a finding* checks divided by all applicable checks. Open and unreviewed checks count in the denominator. Each linked checklist counts separately.

Set **Report classification** and **Banner color** before exporting. The default is green **UNCLASSIFIED**. Confirm the correct marking for the contents, including screenshots. The label is a display setting and does not classify or protect the data. Settings last for the current profile and session.

Use **Download HTML**, **Print / PDF**, or **Download CSV**. HTML and print layouts include matching top and bottom banners. Check page breaks, colors, and repeated markings in print preview. Report CSVs include a Classification column. These settings do not affect POA&M or other exports.

## Plans of Action and Milestones (POA&M)

Use **Management → POA&M** to generate drafts from open findings, or start a plan from a check in the editor. Review the vulnerability description, security checks, dates, risk fields, resources, and recommendations. Item and milestone IDs start blank.

Add milestones as needed. The first CSV row contains the plan and first milestone. Later rows contain only the additional milestone fields. Choose the 28-column CDSE layout or define a custom column order and labels. Preview the export and verify it against your approved eMASS template. Direct ingestion has not been validated.

## Optional AI assistant

AI is disabled by default. Enable it only after reviewing the disclosure warning and obtaining authorization for the endpoint and data. Configure an Ollama chat endpoint or a compatible chat-completions service and model. Browser network policy must allow the request.

**Send to AI** prepares check context. The POA&M workflow also prepares an editable prompt. Review the context, question, and all reference documents before selecting **Ask AI**, which sends them to the configured endpoint. Reference files are read as text. Evidence attachments are excluded unless you separately supply their contents. Verify responses before adopting any recommendations.

## License

[MIT License](LICENSE)
