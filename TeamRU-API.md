# This is a listing of all of TeamRU API.

## /profile

**Method:** GET, POST

**Data:** JSON

**Example JSON for POST:**
> {"skills": "skills should be given as a string separated by comma", "prizes": "prizes are optional but if given, should be a string separated by comma"}

**Returns:**

Situation | Value | HTTP Code | Type
--------- | ----- | --------- | ----
User successfully added to team | ` Sucesss ` | 200 | ` text/plain `
User has no data | ` Required info not found ` | 400 | ` text/plain `
User has no email | ` Required info not found ` | 400 | ` text/plain `
Team is complete | ` A team can't have more than 4 members ` | 401 | ` text/plain `
Team is full | ` Team is complete ` | 401 | ` text/plain `
User is already on a team | ` This person is already in a team ` | 402 | `text/plain`
Email or token are wrong | ` Invalid Request ` | 403 | `text/plain`
User does not have HackRU profile | ` This person doesn't have a hackru profile ` | 405 | `text/plain`