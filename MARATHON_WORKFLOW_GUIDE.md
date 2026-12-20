# Marathon registration workflow guide

This guide describes the n8n export in [`marathon registration workflow.json`](<marathon registration workflow.json>). It is based on the exported node settings and connections; the workflow has not been run end to end. Configure and test it in your own n8n instance before using it with registrants.

## What it is for

The workflow is designed to process new marathon registration rows from Google Sheets, skip previously seen email addresses, create a registration document from a Google Docs template, convert a document to PDF, and email the registrant a welcome message. A 10-second wait node returns processing to the loop.

The Gemini prompt is fixed and asks for one casual, friendly Beyond Campus welcome message. It does not include the registrant's name or other row values, so the generated message is generic rather than personalized.

## Observed flow

1. **Google Sheets Trigger** polls every minute for added rows in the configured `Form responses 1` tab.
2. **Remove Duplicates** checks the `Email` value against items seen in previous executions.
3. **Filter** passes rows where `Email` is nonempty and contains `@`. This is a basic check, not full email validation.
4. **Loop Over Items** sends qualifying items through the processing path one at a time.
5. **Message a model** requests a single welcome message from Google Gemini using a static prompt.
6. **Edit Fields** carries the generated text and registration fields forward: name, email, age, gender, phone, emergency contact, blood group, health issue, T-shirt size, race category and cost, and declaration.
7. **Copy file** copies the configured Google Drive registration template and names the copy `Pass_<Name>`.
8. **Update a document** is configured to replace template placeholders for name, age, race category and cost, T-shirt size, phone, blood group, emergency contact, and email.
9. **Download file** requests a PDF conversion using a `documentId` from the preceding node.
10. **Send a message** emails the address from the loop item with the subject `welcome to Beyond Campus` and the generated welcome text. An attachment entry exists, but its binary property is blank in this export.
11. **Wait** pauses for 10 seconds before returning to the loop.

Although Edit Fields carries gender, health issue, and the declaration, no downstream placeholder replacement for those values is visible in the export. Confirm whether those fields should be omitted from the registration document.

## Important configuration checks

The exported workflow is a starting point, not a verified ready-to-run automation:

- **Document target:** Copy file creates a participant-named copy, but Update a document has a fixed `documentURL` value identifying the configured template. Do not assume the copy is what gets updated. In n8n, configure and verify the update node to target the newly copied document for each item; otherwise the template itself could be changed.
- **Name replacement:** The name replacement reads `$json.name` after the Drive copy node. Verify that this value is the participant's name, not the copied file's title. If needed, reference the registrant's Name field explicitly.
- **PDF attachment:** Download file requests PDF conversion, but Send a message has an empty attachment binary-property entry. Configure it to match the actual binary property produced by the download node, and test that the recipient receives the intended PDF.
- **Deduplication:** The node is configured to remove email values seen in previous executions. Confirm its behavior and state retention in your n8n version, especially before resetting or replaying executions.
- **Email check:** A nonempty string containing `@` can still be an invalid or mistyped address. Validate registrations upstream if stronger validation is required.
- **Phone values:** Phone number and emergency contact are configured as numbers in Edit Fields. Verify they retain leading zeroes; store them as text if the source sheet or node conversion changes them.
- **Export status:** The JSON says `active: true`. Check the imported workflow's status in your n8n instance and leave it inactive until credentials, document targeting, and email attachment behavior have been verified.

## Prerequisites and access

You need an n8n instance with the node packages used by the export available:

- n8n Google Sheets Trigger, Google Drive, Google Docs, Gmail, Filter, Remove Duplicates, Set/Edit Fields, Split in Batches, and Wait nodes.
- The Google Gemini node from `@n8n/n8n-nodes-langchain`, plus an authorized Gemini API credential and access to the configured model.
- Google OAuth credentials with only the required access: read the registration sheet, copy and update the intended Drive/Docs template, download the generated document, and send mail from the chosen Gmail account.
- A registration sheet with the expected column names and a Google Docs template containing the placeholders listed above.

On import, select or create credentials in your own n8n credential store. The credential IDs and names embedded in the export are references from another n8n instance; they do not transfer the underlying credentials. Re-select the intended spreadsheet tab and template in your instance, and verify that the Google account used by each node can access them. Keep API keys and OAuth secrets in n8n credentials, never in the workflow JSON or repository.

The export contains account-specific Google resource identifiers/URLs and n8n credential references. This repository is public; publish the unchanged export only if those references are intended to be visible. The IDs are not OAuth secrets, but they may identify resources, and actual access depends on Google permissions. Review sharing settings and revoke or replace any resource references that should no longer be exposed.

## Import and safe setup

1. In n8n, import `marathon registration workflow.json` as a new workflow. Do not overwrite another workflow with the same name.
2. Assign your own Google Sheets, Drive, Docs, Gmail, and Gemini credentials to the corresponding nodes. Re-select the intended sheet, tab, and template document.
3. Resolve the document-target and name-value checks above. Confirm the Docs node edits the newly copied document, not the shared template.
4. Configure the Gmail attachment binary property to match the PDF output. Confirm the recipient expression uses the expected `Email` value.
5. Keep the workflow inactive. Use a test sheet row with a mailbox you control and a disposable copy of the template. Confirm there is one output email, the attached file is the expected PDF, placeholders are correct, and the source template remains unchanged.
6. Test blank, malformed, and duplicate email rows, and confirm the behavior of the loop and deduplication node. Review execution data and remove test data according to your retention requirements.
7. Activate only after the checks pass and you have confirmed the sheet, document, sender, and recipients are the intended production resources.

## Data handling and privacy

Registration rows may contain personal and sensitive information, including age, phone number, emergency contact, blood group, and health-issue information. Limit access to the source sheet, generated documents, n8n execution history, and email account to people who need it. Follow your organization's consent, retention, and deletion requirements; avoid sending sensitive fields in email unless necessary and explicitly authorized. Check what data is retained in n8n execution logs and in Google services.

The current welcome prompt is generic. The document placeholders include contact and health-adjacent data such as blood group and emergency contact. Decide whether those fields belong in a participant pass and whether recipients should receive that information by email before enabling the workflow.

## Use cases and limitations

**Potential use cases:** automate first-pass registration acknowledgments, produce a participant-specific document from a controlled template, and avoid reprocessing the same email address across executions.

**Limitations:** the export does not demonstrate a successful end-to-end run; Gemini output quality is not guaranteed; the email filter is not comprehensive validation; deduplication by email may treat different registrations from the same address as duplicates; several captured fields are not visibly inserted into the document; and document-copy, update, and attachment wiring require verification as described above. This workflow does not visibly perform payment verification, medical clearance, race eligibility checks, or consent validation.

## Troubleshooting

| Symptom | Check |
|---|---|
| No rows are processed | Confirm the Sheets credential can read the selected spreadsheet and tab, the trigger is active, and new rows use the expected `Email` column. |
| A row is skipped | Check whether its email was seen by Remove Duplicates in a previous execution or whether it failed the nonempty/contains-`@` filter. |
| The template changes or the pass is wrong | Inspect the Update a document target and its input item; it must target the copied document, not the fixed template. |
| The PDF is missing from email | Inspect Download file's binary output and set the Gmail attachment binary property to that exact property name. |
| The greeting is generic | That is expected: the Gemini prompt is static and does not include registrant fields. |
| A credential or permission error occurs | Reauthorize the appropriate credential and verify that its Google account has access to the selected sheet, document, Drive location, and Gmail sender. |
