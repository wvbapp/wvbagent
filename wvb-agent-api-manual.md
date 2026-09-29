# WVB Agent API Manual

The Web Visiting Breaker (WVB) Agent is the intelligence and management backend for the WVB web filtering system. It provides essential services including AI-powered website classification, centralized policy management, and connectivity for WiseWeb browser extension clients. By running locally, it ensures that your browsing history and management data remain on your device, prioritizing privacy. This manual provides technical documentation for the WVB Agent's OAuth-supported API endpoints. These endpoints allow administrators to manage plugin configurations, retrieve logs, and integrate with the WVB system securely.

## API Summary

| Endpoint | Method | Description |
| :--- | :--- | :--- |
| `/wvb/console/oauth/token` | POST | Generate OAuth token |
| `/wvb/console/plugins` | GET | List active plugin instances |
| `/wvb/console/plugins/{id}/config`| GET | Get plugin configuration |
| `/wvb/console/plugins/{id}/candidate` | POST | Save candidate configuration |
| `/wvb/console/plugins/{id}/log` | GET | Get plugin logs |
| `/wvb/console/notifications/list` | GET | List email notifications |
| `/wvb/console/notifications/send_now` | POST | Send notification immediately |
| `/wvb/console/categories` | GET | List defined categories |
| `/wvb/console/gen_pdf` | POST | Generate PDF report |
| `/wvb/console/urls/query` | POST | Bulk URL classification lookup |
| `/wvb/console/urls/update` | POST | Bulk URL classification update |

## Base URL
`https://<agent-host>:8443`

## Authentication
Most endpoints require authentication. You can authenticate using:
1. **Session Cookie**: `session_token` (used by the browser console).
2. **OAuth Token**: Pass `Authorization: Bearer your-oauth-token` in the request header. Obtain this token via `/wvb/console/oauth/token`.

---

## OAuth Management APIs

### 1. Generate OAuth Token
Exchanges OAuth ID and Secret for an access token.

- **Endpoint**: `POST /wvb/console/oauth/token`
- **Request (JSON)**:
  ```json
  {
    "oauth_id": "your-oauth-id",
    "oauth_secret": "your-oauth-secret"
  }
  ```
- **Response (JSON)**:
  ```json
  {
    "token": "your-oauth-token",
    "expires_in": 3600
  }
  ```

---

## Protected APIs (OAuth Supported)

The following endpoints support `Authorization: Bearer your-oauth-token`:

### 1. List Active Plugin Instances
Returns a list of unique extension IDs that have synced with the server.

- **Endpoint**: `GET /wvb/console/plugins`
- **Auth**: `Authorization: Bearer your-oauth-token`
- **Request (JSON)**: `N/A`
- **Response (JSON)**:
  ```json
  {
    "plugins": ["plugin-uuid-1", "plugin-uuid-2"]
  }
  ```

### 2. Get Plugin Configuration
Retrieves the current synced configuration object for a specific plugin instance.

- **Endpoint**: `GET /wvb/console/plugins/{id}/config`
- **Auth**: `Authorization: Bearer your-oauth-token`
- **Request (JSON)**: `N/A`
- **Note**: Refer to the [Plugin Configuration JSON Template](#plugin-configuration-json-template) section for detailed structure and parameter descriptions.
- **Response (JSON)**:
  ```json
  {
    "enable": true,
    "log_history": true,
    "instance_id": "plugin-uuid-1",
    "allow_cats": [1, 2],
    "block_cats": [3, 4]
  }
  ```

### 3. Save Candidate Configuration
Deploys a new configuration object to the server.

- **Endpoint**: `POST /wvb/console/plugins/{id}/candidate`
- **Auth**: `Authorization: Bearer your-oauth-token`
- **Note**: Refer to the [Plugin Configuration JSON Template](#plugin-configuration-json-template) section for detailed structure and parameter descriptions.
- **Request (JSON)**:
  ```json
  {
    "enable": true,
    "instance_id": "plugin-uuid-1",
    "allow_cats": [1, 5]
  }
  ```
- **Response (JSON)**:
  ```json
  {
    "status": "success",
    "message": "Configuration updated successfully."
  }
  ```

### 4. Get Plugin Logs
Retrieves logs for a specific plugin instance.

- **Endpoint**: `GET /wvb/console/plugins/{id}/log`
- **Auth**: `Authorization: Bearer your-oauth-token`
- **Request (JSON)**: `N/A`
- **Response (JSON)**:
  ```json
  {
    "metadata": {
      "ID": "plugin-uuid-1",
      "alias": "your extension alias",
      "config_hash": "sha256-hash"
    },
    "logs": {
      "2026:09:26": [
        {
          "starttime": "2026-09-26T10:00:00Z",
          "website_url": "https://example.com",
          "status": "allowed"
        }
      ]
    }
  }
  ```

### 5. List Email Notifications
List all configured email notifications.

- **Endpoint**: `GET /wvb/console/notifications/list`
- **Auth**: `Authorization: Bearer your-oauth-token`
- **Request (JSON)**: `N/A`
- **Response (JSON)**:
  ```json
  [
    {
      "email": "user@example.com",
      "timestamp": "2026-09-26T09:00:00Z",
      "plugins": ["plugin-uuid-1"],
      "hours": 24
    }
  ]
  ```

### 6. Send Notification Immediately
Triggers a notification send request immediately.

- **Endpoint**: `POST /wvb/console/notifications/send_now`
- **Auth**: `Authorization: Bearer your-oauth-token`
- **Request (JSON)**:
  ```json
  {
    "email": "user@example.com"
  }
  ```
- **Response (JSON)**:
  ```json
  {
    "status": "success"
  }
  ```

### 7. List Defined Categories
Returns a list of defined web categories with their age recommendations and risk scores.

- **Endpoint**: `GET /wvb/console/categories`
- **Auth**: `Authorization: Bearer your-oauth-token`
- **Request (JSON)**: `N/A`
- **Response (JSON)**:
  ```json
  [
    {"id": 38, "cat_name": "Education", "desc": "Educational institutions and learning platforms.", "age_group": 0, "risk_score": 1},
    {"id": 88, "cat_name": "Social Networking", "desc": "Social media platforms.", "age_group": 13, "risk_score": 5}
  ]
  ```

### 8. Generate PDF Report
Generates a PDF report based on plugin logs for a specified date range.

- **Endpoint**: `POST /wvb/console/gen_pdf`
- **Auth**: `Authorization: Bearer your-oauth-token`
- **Request (JSON)**:
  ```json
  {
    "plugin_id": "plugin-uuid-1",
    "range": "1week"
  }
  ```
  **Range Options**: `1day`, `1week`, `2weeks`, `4weeks`
- **Response (Binary)**: `application/pdf`

### 9. Bulk URL Classification Lookup
Accepts a list of up to 50 URLs and returns classification data.

- **Endpoint**: `POST /wvb/console/urls/query`
- **Auth**: `Authorization: Bearer your-oauth-token`
- **Request (JSON)**:
  ```json
  {
    "urls": ["https://example.com", "https://google.com"]
  }
  ```
- **Response (JSON)**:
  ```json
  [
    {
      "https://example.com": {
        "cat1": 1,
        "age_group": 13,
        "signature": "base64-signature"
      }
    }
  ]
  ```

### 10. Bulk URL Classification Update
Bulk updates URL classification data. Accepts a dictionary of up to 10 URLs.

- **Endpoint**: `POST /wvb/console/urls/update`
- **Auth**: `Authorization: Bearer your-oauth-token`
- **Request (JSON)**:
  ```json
  {
    "example.com": {"cat1": 1, "cat2": 0, "cat3": 0, "age_group": 13},
    "example2.com": {"cat1": 2, "cat2": 0, "cat3": 0, "age_group": 18}
  }
  ```
- **Response (JSON)**:
  ```json
  {
    "status": "success"
  }
  ```

---

## Plugin Configuration JSON Template

This JSON structure defines the configuration for a WVB Agent plugin instance.

```json
{
  "alias": " you preferred name ",
  "enable": true,
  "log_history": true,
  "default_action": "allow-follow",
  "timezone": "computer",
  "parental_control": "disabled",
  "safe_search": "disabled",
  "autopilot_enable": false,
  "autopilot_server": "http://127.0.0.1:8051",
  "autopilot_log_forwarding": "disabled",
  "instance_id": "d67de0e5-78a4-795f-ad8c-9e16aba08b77",
  "allow_cats": [70, 8],
  "block_cats": [1, 20],
  "enable_sched": true,
  "enable_allow": true,
  "enable_deny": true,
  "allow_sched": [
    {
      "startDay": "Mon",
      "endDay": "Fri",
      "startTime": "7:00",
      "endTime": "8:00",
      "interval": 30,
      "mode": "Focus",
      "urls": ["example.com"],
      "categories": [45, 46]
    },
    {
        "startDay": "Sat",
        "endDay": "Sun",
        "startTime": "00:00",
        "endTime": "23:59",
        "interval": 45,
        "mode": "Browse",
        "urls": [],
        "categories": [73]
    }
  ],
  "allow_urls": ["127.0.0.1:8443"],
  "deny_urls": ["example2.com"]
}
```

### Configuration Parameters

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `alias` | string | A nickname for this extension instance (e.g., "Home Laptop"). |
| `enable` | boolean | Global toggle. If `false`, filtering is bypassed and all sites are allowed. |
| `log_history` | boolean | If enabled, browsing activity (URL and time) is recorded. |
| `default_action` | string | Handles unknown URLs: `Allow`, `Block`, or `Allow-Follow` (permits unknown sites while automatically requesting classification). |
| `timezone` | string | Reference time for Schedule rules (e.g., "computer" or "America/New_York"). |
| `parental_control` | string | Age profile: `disabled`, `Under 13` (only age group 0), or `Under 18` (age group 0 and 13). Automatically enforces SafeSearch, disables video previews, and restricts YouTube modes. |
| `safe_search` | string | Enforces safe search on search engines: `enabled` or `disabled`. |
| `autopilot_enable` | boolean | Enables communication with the Approval Server for heartbeat and log forwarding. Requires a valid license. |
| `autopilot_server` | string | URL of the remote Agent/Approval Server. |
| `autopilot_log_forwarding`| string | Privacy level for logs: `disabled` (none), `enabled` (full URLs), or `sanitized` (domain only). |
| `instance_id` | string | Unique immutable extension ID (UUID). |
| `allow_cats` | array | List of Category IDs to always allow. |
| `block_cats` | array | List of Category IDs to always block. |
| `enable_sched` | boolean | Global toggle for scheduled rules. |
| `allow_sched` | array | List of scheduled rules. **Browse Mode** (Default): Allows sites in the window. <b>Focus Mode</b>: Restrictive; during the window, <b>only</b> allowed sites are accessible; everything else is blocked. Temporary rules (sub-rules) allow for interval-based blocking/disabling for added granularity. |
| `allow_urls` | array | Static "Always Allow" list (bypasses Parental Control). |
| `deny_urls` | array | Static "Always Block" list. |


## WVB Agent Workflow Examples

Using the provided APIs, an AI Agent can assist users in monitoring web activity and updating plugin configurations. Below are common workflow examples.

### Example 1: Initial Setup
**User Input:**
"I'm using WVB Agent for web access management. I will provide the OAuth ID and Secret. The API document is at `~/Documents/wvb-agent-api-manual.md` and the access URL is: `https://your-wvbagent-domain:8447/`"

**Agent Response:**
"Glad to help. Please provide the OAuth ID and Secret."

**Agent Internal Steps:**
1.  Verify the domain URL and API documentation. If missing, prompt the user.
2.  Call `POST /wvb/console/oauth/token` to authenticate.
3.  Securely store the returned token for subsequent API calls.

---

### Example 2: List Plugins
**User Input:**
"Please list my plugins."

**Agent Response:**
"Working on it..."

**Agent Internal Steps:**
1.  Call `GET /wvb/console/plugins` using the stored OAuth token.
2.  Display the list of plugins to the user.

---

### Example 3: Allow/Block a Website
**User Input:**
"Can you help me allow/block 'example.com'?"

**Agent Response:**
"Sure. Which plugin should I apply this change to?"

**Agent Internal Steps:**
1.  Call `GET /wvb/console/plugins` to retrieve and display the list of available plugins (by UUID or alias).
2.  Wait for user selection (e.g., "My-test-plugin").
3.  Call `GET /wvb/console/plugins/{id}/config` to fetch the current configuration.
4.  Update the URL list:
    *   If allowing, add 'example.com' to `allow_urls`. Ensure `enable_allow` is set to `true` in the configuration.
    *   If blocking, add 'example.com' to `deny_urls`. Ensure `enable_deny` is set to `true` in the configuration.
5.  Call `POST /wvb/console/plugins/{id}/candidate` to apply the changes.
6.  Confirm the update to the user.

---

### Example 4: Generate a PDF Report
**User Input:**
"Can you send me a PDF report for plugin 'My-test-plugin'?"

**Agent Response:**
"Sure. Let me verify that plugin."

**Agent Internal Steps:**
1.  Call `GET /wvb/console/plugins` to verify the plugin exists.
2.  Prompt user to confirm the plugin if necessary.
3.  Prompt user for the time range (options: `1day`, `1week`, `2weeks`, `4weeks`).
4.  Call `POST /wvb/console/gen_pdf` with the `plugin_id` and selected `range`.
5.  Provide the generated PDF to the user.

