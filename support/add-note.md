# Add Note to Support Ticket

Add a note to an open support ticket of your account. Everybody involved in the ticket is notified by email and, when they have a Sweeppea account, inside the app.

## Endpoint

`POST /tickets/addNote`

## Description

Use this endpoint to answer our support team, add new information or follow up on a ticket without opening the app. The note is added to the ticket's conversation exactly like a note written in **Help & Support**, and it is signed with your account's name.

Only **open** tickets that belong to the account of the API key take notes. A closed ticket answers `409`: open a new ticket if you need more help.

### Who is notified

- **The ticket's creator** (your account), by email, as a copy of what was added.
- **Every person added to the ticket** (notified users and collaborators), by email and, when they have a Sweeppea account, with an in-app notification.
- **The Sweeppea support team**, so your note is never missed.

Each person is notified once, even when they appear in more than one list, and in the language of their own account. The response tells you how many emails and in-app notifications were sent (`Data.Notified`).

### Formatting

Send plain text or Markdown: `**bold**`, `*italic*`, bullet and numbered lists, and `https://` links. HTML is reduced to that same safe subset; scripts, styles, images and any other markup are removed. The stored note is returned in `Data.Note`.

If Sweeppea Support had resolved the ticket with a scheduled automatic closing (`AutoClose` in Open Tickets), adding a note means the issue is not solved yet: the automatic closing is cancelled, the ticket stays open for our team, and the response carries `AutoCloseCancelled: true`.

## Authentication

This endpoint requires Bearer token authentication via the `Authorization` header.

## Request Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `CaseId` | String | Yes | The case number of the ticket (e.g. `HYXTNJV` or `2650478`). `CaseNumber` is accepted too. A leading `#` is ignored. |
| `Note` | String | Yes | The note, 1 to 10,000 characters. Plain text or Markdown. |

**Limits:** a ticket holds at most 500 notes. Calls count toward your plan's monthly API allowance and per-minute rate limit like any other endpoint.

## Code Examples

### cURL

```bash
curl -X POST "https://api-v3.sweeppea.com/tickets/addNote" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "CaseId": "2650478",
    "Note": "We tried again this morning and the entry form still fails on **Safari**.\n\n- iPhone 15, iOS 18\n- Error shown: \"Something went wrong\""
  }'
```

### JavaScript

```javascript
const response = await fetch('https://api-v3.sweeppea.com/tickets/addNote', {
  method: 'POST',
  headers: {
    'Authorization': 'Bearer YOUR_API_KEY',
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    CaseId: '2650478',
    Note: 'We tried again this morning and the entry form still fails on **Safari**.\n\n- iPhone 15, iOS 18\n- Error shown: "Something went wrong"'
  })
});

const data = await response.json();
console.log(data);
```

### Python

```python
import requests

url = "https://api-v3.sweeppea.com/tickets/addNote"
headers = {
    "Authorization": "Bearer YOUR_API_KEY",
    "Content-Type": "application/json"
}
payload = {
    "CaseId": "2650478",
    "Note": "We tried again this morning and the entry form still fails on **Safari**.\n\n- iPhone 15, iOS 18\n- Error shown: \"Something went wrong\""
}

response = requests.post(url, headers=headers, json=payload)
print(response.json())
```

## Response

**201 Created**

```json
{
  "Response": true,
  "Message": "Note added successfully",
  "Data": {
    "CaseNumber": "2650478",
    "NoteId": "6763f0c2a1b4e5d6f7a8b9c0",
    "CreationDate": "2026-12-19T15:42:10.512Z",
    "CreatedBy": "Jane Smith",
    "Note": "<p>We tried again this morning and the entry form still fails on <strong>Safari</strong>.</p><ul style=\"margin:0 0 16px 0;\"><li>iPhone 15, iOS 18</li><li>Error shown: &quot;Something went wrong&quot;</li></ul>",
    "NotesCount": 4,
    "AutoCloseCancelled": false,
    "Notified": {
      "Emails": 3,
      "InApp": 1
    }
  },
  "Telemetry": {
    "DataConsumed": 0,
    "APICalls": 142,
    "MaxAPICalls": 100000
  }
}
```

| Field | Type | Description |
|-------|------|-------------|
| `Data.NoteId` | String | Id of the new note. |
| `Data.CreationDate` | String | When the note was added (ISO 8601, UTC). |
| `Data.CreatedBy` | String | The name the note is signed with (your account's name). |
| `Data.Note` | String | The note as stored: safe HTML built from your text. |
| `Data.NotesCount` | Number | Notes on the ticket after this one (maximum 500). |
| `Data.AutoCloseCancelled` | Boolean | `true` when this note cancelled a scheduled automatic closing. |
| `Data.Notified` | Object | `Emails` and `InApp`: how many notifications were sent. |

**400 Bad Request**

```json
{
  "Response": false,
  "Message": "Missing required parameter: Note",
  "Help": {
    "ExpectedBody": {
      "CaseId": "string (required) — case number of the ticket (e.g. \"HYXTNJV\"); \"CaseNumber\" is accepted too. The ticket must be open and belong to your account",
      "Note": "string (required) — the note, 1 to 10,000 characters. Plain text or Markdown (**bold**, *italic*, lists, https links); HTML is reduced to a safe subset"
    }
  },
  "Code": 400
}
```

Other 400 messages: `Missing required parameter: CaseId`, `Invalid CaseId. It is the case number of the ticket, letters and digits only (e.g. "HYXTNJV").`, `Note must be a string.`, `Note is too long (12,480 characters). The maximum is 10,000.`, `The request body must be a JSON object.`

**401 Unauthorized**

```json
{
  "Response": false,
  "Message": "Missing or invalid Bearer token. Send your API token in the Authorization header as: Authorization: Bearer YOUR_API_TOKEN",
  "Code": 401
}
```

**403 Forbidden**

```json
{
  "Response": false,
  "Message": "Invalid API token. It does not match any account.",
  "Code": 403
}
```

**404 Not Found**

```json
{
  "Response": false,
  "Message": "Ticket not found. Check the case number; only tickets of your own account can take notes.",
  "Code": 404
}
```

**409 Conflict**

```json
{
  "Response": false,
  "Message": "This ticket is closed and cannot take new notes. Open a new ticket if you need more help.",
  "Code": 409
}
```

```json
{
  "Response": false,
  "Message": "This ticket already has the maximum of 500 notes. Open a new ticket to continue.",
  "MaxNotes": 500,
  "Code": 409
}
```

**429 Too Many Requests** — see [Rate Limits, Concurrency & Retries](../concurrency.md). A note is never added twice by a refused call, but a call that timed out on your side may have been added: check the ticket with [Single Ticket](single.md) before sending it again.

**500 Internal Server Error**

```json
{
  "Response": false,
  "Message": "Internal server error. Please try again; if it persists, contact support with the time of this request.",
  "Code": 500
}
```
