# Changelog

## Unreleased

This entry compares the features described in the [published GitHub README](https://github.com/chousel1/stig_surge#readme) with the updated standalone build. It is a feature comparison. The exact upstream commit was unavailable for verification.

### Before upgrading

- Back up existing CKLBs before opening them for in-place editing. Existing checklists can be opened directly. To begin tracking history, choose **Start fresh**, import the files, and select **Save changes**.
- Use **Save CKLB** for a checklist file. Use **Save changes** for database revisions, attachments, and plans. Export a `.stigdb` backup before clearing browser storage.
- Review the green **UNCLASSIFIED** default before distributing reports. Set the correct marking for the content and inspect the exported document.

### Added

#### Assessment management

- Added portable `.stigdb` profiles with optional browser storage, assessor attribution, and saved revisions. Profiles can be imported, reopened, or exported.
- Added a device map with device-type icons, system details, linked checklists, active findings, and compliance history. Devices can be added before a checklist arrives, marked removed, or restored.
- Added per-check evidence, including pasted screenshots, file attachments, and notes. Prior saved revisions retain earlier evidence.
- Added comparisons between saved revisions, with Group ID filtering and CSV exports for history and changes.

#### Team workflows

- Added shared-folder assessments using a common `Baseline.stigdb` and individual `.stigdelta` files for saved changes.
- Added refresh and manual merge workflows, duplicate revision detection, and review of conflicting field edits. Shared sessions prompt each reviewer for an assessor name.

#### Reporting and remediation

- Added summary and detailed compliance reports for individual devices or the full inventory, with current and historical views. Detailed HTML and print reports include checks and supported screenshots.
- Added HTML, Print / PDF, and CSV report outputs. Report filenames include the profile, report type, and timestamp. Historical filenames also identify the generation time.
- Added configurable top and bottom report banners with automatic text contrast. Report CSVs include a Classification column. POA&M and other exports are unaffected.
- Added POA&M drafts, multiple milestones per finding, individual and filtered CSV exports, a 28-column CDSE layout, and custom layouts. Additional milestones use continuation rows. Item and milestone IDs start blank.
- Added an editable AI prompt for preparing POA&M drafts. Assessors review the prompt and explicitly submit it through the optional assistant.

### Changed

- Separated **Editing** and **Management**. Help opens the relevant interactive tour, with sample Ubuntu checks, fictional devices, and isolated demonstration data.
- Expanded checklist saving with linked file writes, **Save as…**, optional autosave, backups, and detection of external changes. Restored checklists require a new destination before in-place saving.
- Added a default filter for minor wording differences in version comparisons. Its threshold is adjustable. Filtering does not change which results qualify for transfer.
- Added **Create updated copy** to carry the old target and matching unchanged results into a separate checklist. Results for other checks stay as supplied by the new release.

### Compatibility and limitations

- The application accepts one STIG per CKLB with unique Group IDs. XCCDF import is unavailable.
- Shared folders require locally accessible files and browser support for directory access. Manual change-file exchange is available.
- Browser print behavior varies. Check repeated banners and page breaks in print preview. Validate POA&M exports against the receiving system’s template before import.

See the [README](README.md) for setup, storage, and operating instructions.
