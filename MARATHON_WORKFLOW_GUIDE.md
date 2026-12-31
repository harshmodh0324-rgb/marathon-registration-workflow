# Marathon registration workflow guide

This guide describes the n8n export in [`marathon registration workflow.json`](<marathon registration workflow.json>). It is based on the exported node settings and connections; the workflow has not been run end to end. Configure and test it in your own n8n instance before using it with registrants.

## What it is for

The workflow is designed to process new marathon registration rows from Google Sheets, skip email values seen in previous executions, create a registration document from a Google Docs template, convert a document to PDF, and email the registrant a welcome message. A 10-second wait node returns processing to the loop.

The current export does not contain a Gemini node. Gmail sends a fixed, hard-coded welcome message for the ECHELON / CADENCE MARATHON event, while the subject remains `welcome to Beyond Campus`. The message includes a specific event date and location; review these details and the subject before reuse. It is not personalized per registrant.

## Observed flow

1. **Google Sheets Trigger** polls every minute for added rows in the configured `Form responses 1` tab.
2. **Filter** passes rows where the `Email ` field (including a trailing space in the configured column name) is nonempty and contains `@`. This is a basic check, not full email validation.
3. **Remove Duplicates** checks the `Email ` value against items seen in previous executions.
4. **Loop Over Items** sends qualifying items through the processing path one at a time.
5. **Edit Fields** carries registration fields forward: name, email, age, gender, phone, emergency contact, blood group, health issue, T-shirt size, race category and cost, and declaration. It also references a `Message a model` node that is absent from this export, so its `content.parts[0].text` assignment may not resolve.
6. **Copy file** copies the configured Google Drive registration template and names the copy using the registrant's `Name` value.
7. **Update a document** uses the copied file's ID as its document URL and is configured to replace template placeholders for name, age, race category and cost, T-shirt size, phone, blood group, emergency contact, and email.
8. **Download file** requests a PDF conversion using a `documentId` from the preceding node.
9. **Send a message** emails the `Email ` value with subject `welcome to Beyond Campus` and the fixed ECHELON / CADENCE MARATHON message. An attachment entry exists, but its binary property is blank in this export.
10. **Wait** pauses for 10 seconds before returning to the loop.

Although Edit Fields carries gender, health issue, and the declaration, no downstream placeholder replacement for those values is visible in the export. Confirm whether those fields should be omitted from the registration document.

## Important configuration checks

The exported workflow is a starting point, not a verified ready-to-run automation:

- **Document target:** The current export sets Update a document's `documentURL` and `simple` values from `$json.id` after Copy file. Verify in a test execution that this is the copied document's ID and that the source template remains unchanged.
- **Name replacement:** Copy file names the copy from the registrant's `Name`, and the name placeholder is populated from the Edit Fields node's `Name` value. Verify both on a test registration.
- **PDF attachment:** Download file requests PDF conversion, but Send a message has an empty attachment binary-property entry. Configure it to match the actual binary property produced by the download node, and test that the recipient receives the intended PDF.
- **Email column names:** The trigger-based expressions use `Email ` with a trailing space, while Edit Fields reads `Email` without that trailing space. Check the actual sheet header and normalize the expressions or header consistently; otherwise the carried `Email` field may be empty even though filtering and Gmail use `Email `.
- **Registration fields:** Some expressions expect keys with whitespace such as `T-shirt size ` and `Emergency contact number and name `, while Edit Fields references `T-shirt size` and `Emergency contact`. Match these names to the actual spreadsheet headers and verify values in a test execution.
- **Message content:** There is no Gemini node in this export, but Edit Fields still references `Message a model`. The Gmail body is currently a fixed literal for a specific event, and its subject says Beyond Campus. Remove/fix the dangling reference if it causes an execution error, and align the subject/body/date/location with the intended event.
- **Deduplication:** The current node is configured to remove email values seen in previous executions. Confirm its behavior and state retention in your n8n version, especially before resetting or replaying executions.
- **Email check:** A nonempty string containing `@` can still be an invalid or mistyped address. Validate registrations upstream if stronger validation is required.
- **Phone values:** Phone number and emergency contact are configured as numbers in Edit Fields. Verify they retain leading zeroes; store them as text if the source sheet or node conversion changes them.
- **Export status:** The JSON says `active: true`. Check the imported workflow's status in your n8n instance and leave it inactive until credentials, document targeting, and email attachment behavior have been verified.

## Prerequisites and access

You need an n8n instance with the node packages used by the export available:

- n8n Google Sheets Trigger, Google Drive, Google Docs, Gmail, Filter, Remove Duplicates, Set/Edit Fields, Split in Batches, and Wait nodes.
- Google OAuth credentials with only the required access: read the registration sheet, copy and update the intended Drive/Docs template, download the generated document, and send mail from the chosen Gmail account.
- A registration sheet with the expected column names and a Google Docs template containing the placeholders listed above.

On import, select or create credentials in your own n8n credential store. The credential IDs and names embedded in the export are references from another n8n instance; they do not transfer the underlying credentials. Re-select the intended spreadsheet tab and template in your instance, and verify that the Google account used by each node can access them. Keep API keys and OAuth secrets in n8n credentials, never in the workflow JSON or repository.

The export contains account-specific Google resource identifiers/URLs and n8n credential references. This repository is public; publish the unchanged export only if those references are intended to be visible. The IDs are not OAuth secrets, but they may identify resources, and actual access depends on Google permissions. Review sharing settings and revoke or replace any resource references that should no longer be exposed.

## Import and safe setup

1. In n8n, import `marathon registration workflow.json` as a new workflow. Do not overwrite another workflow with the same name.
2. Assign your own Google Sheets, Drive, Docs, and Gmail credentials to the corresponding nodes. Re-select the intended sheet, tab, and template document.
3. Confirm the Docs node receives the copied file's ID and edits the newly copied document, not the shared template; verify the participant name in the copied filename and document.
4. Configure the Gmail attachment binary property to match the PDF output. Confirm the recipient expression uses the expected `Email` value.
5. Keep the workflow inactive. Use a test sheet row with a mailbox you control and a disposable copy of the template. Confirm there is one output email, the attached file is the expected PDF, placeholders are correct, and the source template remains unchanged.
6. Test blank, malformed, and duplicate email rows, and confirm the behavior of the loop and deduplication node. Review execution data and remove test data according to your retention requirements.
7. Activate only after the checks pass and you have confirmed the sheet, document, sender, and recipients are the intended production resources.

## Data handling and privacy

Registration rows may contain personal and sensitive information, including age, phone number, emergency contact, blood group, and health-issue information. Limit access to the source sheet, generated documents, n8n execution history, and email account to people who need it. Follow your organization's consent, retention, and deletion requirements; avoid sending sensitive fields in email unless necessary and explicitly authorized. Check what data is retained in n8n execution logs and in Google services.

The email body is hard-coded for ECHELON / CADENCE MARATHON, but the subject is still Beyond Campus; its date and location may become stale. The document placeholders include contact and health-adjacent data such as blood group and emergency contact. Decide whether those fields belong in a participant pass and whether recipients should receive that information by email before enabling the workflow.

## Use cases and limitations

**Potential use cases:** automate first-pass registration acknowledgments, produce a participant-specific document from a controlled template, and remove duplicate email entries within one incoming set of items.

**Limitations:** the export does not demonstrate a successful end-to-end run; the Gmail message is static and includes event-specific details; the email filter is not comprehensive validation; the Edit Fields node references a missing model node and several configured field keys have whitespace inconsistencies; and document-copy, update, and attachment wiring should be verified as described above. This workflow does not visibly perform payment verification, medical clearance, race eligibility checks, or consent validation.

## Troubleshooting

| Symptom | Check |
|---|---|
| No rows are processed | Confirm the Sheets credential can read the selected spreadsheet and tab, the trigger is active, and new rows use the expected `Email` column. |
| A row is skipped | Check whether its `Email ` value was seen in a previous execution or whether it failed the nonempty/contains-`@` filter. |
| The template changes or the pass is wrong | Inspect the ID output from Copy file and confirm Update a document receives that copied document ID, not the source template ID. |
| The PDF is missing from email | Inspect Download file's binary output and set the Gmail attachment binary property to that exact property name. |
| The greeting or subject is incorrect | The email body and subject are fixed values. Update them to match the current event before activating the workflow. |
| A credential or permission error occurs | Reauthorize the appropriate credential and verify that its Google account has access to the selected sheet, document, Drive location, and Gmail sender. |
