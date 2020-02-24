# This is a listing of all of TeamRU API.

## /profile

**Method:** GET, POST

**Data:** JSON

**Example JSON for POST:**
```
{
    "skills": "string separated by comma",
    "prizes": "OPTIONAL, string separated by comma",
}
```

When updating a profile, you should send the old values in addition to the new ones

**Returns:**

Situation | Value | HTTP Code | Type
--------- | ----- | --------- | ----
lcs Validate endpoint failed | ` Invalid request ` | 404 | ` text/plain `

**GET Returns:**

Situation | Value | HTTP Code | Type
--------- | ----- | --------- | ----
User doesn't have a teamBuilder profile  | ` User Not found ` | 401 | ` text/plain `
Profile returned  | ` {"_id": "email", "skills": ["java", "python", "flask"], "prizes": ["prize1", "prize2"], "hasateam": False} ` | 200 | ` text/plain `


**POST Returns:**

Situation | Value | HTTP Code | Type
--------- | ----- | --------- | ----
Skills not found | ` Required info not found ` | 400 | ` text/plain `
Profile updated successfully | ` Successful update ` | 200 | ` text/plain `
Profile created successfully  | ` Profile created ` | 201 | ` text/plain `
