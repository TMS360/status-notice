# Chassiq status notice — backup file

The Chassiq web app shows an outage banner at the top of every signed-in page.
Normally platform staff post it in the **Dev Console → Incident notices**.

**When Chassiq itself is down** (API or Dev Console not reachable), the web app
reads this repository instead, from GitHub Pages:

| Environment | File | Served at |
|---|---|---|
| Development | `development.json` | https://tms360.github.io/status-notice/development.json |
| Staging | `staging.json` | https://tms360.github.io/status-notice/staging.json |
| Production | `production.json` | https://tms360.github.io/status-notice/production.json |

The app reads a file **only when its own API cannot be reached**. When the API
works, this file is ignored, so an old notice left here does no harm.

## How to post a notice when Chassiq is down

1. Open the file for the environment (for real users: `production.json`).
2. Click the pencil (Edit) in GitHub.
3. Put one notice in the `notices` list, like the example below.
4. Click **Commit changes**. Users see it within about 10 minutes (GitHub Pages caches files for up to 10 minutes).
5. To post an update, add a new item at the **top** of `updates` and change
   `state` and `updatedAt` to match it.
6. When it is over, set `state` to `resolved` — or empty the list: `"notices": []`.

Keep `env` as it is: the app ignores a file whose `env` is not its own.

### Example

```json
{
  "env": "production",
  "notices": [
    {
      "id": "2026-10-22-pdf",
      "title": "Pay statement downloads failing",
      "impact": "major",
      "affectedAreas": ["Pay statements", "BOL/POD files"],
      "state": "identified",
      "updatedAt": "2026-10-22T06:12:00Z",
      "createdAt": "2026-10-22T04:39:00Z",
      "updates": [
        {
          "state": "identified",
          "message": "Our hosting provider reset storage keys. Files may show 403. We are restoring access. No data is lost.",
          "nextUpdateAt": "2026-10-22T06:45:00Z",
          "createdAt": "2026-10-22T06:12:00Z"
        }
      ]
    }
  ]
}
```

| Field | Values |
|---|---|
| `impact` | `minor` (yellow, can be closed) · `major` (orange, can be closed) · `critical` (red, cannot be closed) |
| `state` | `investigating` · `identified` · `monitoring` · `resolved` (green) |
| times | UTC, ISO format: `2026-10-22T06:12:00Z` |
| `id` | any unique text; change it for a new incident |

Write access: platform staff only. The git history is the record of who posted what.
