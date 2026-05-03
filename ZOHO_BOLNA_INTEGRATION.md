# Zoho CRM API integration with Bolna app

This guide shows the minimum setup to connect a Bolna app workflow to Zoho CRM via API.

## 1) Create Zoho OAuth client

1. Open **Zoho API Console**: `https://api-console.zoho.com/`.
2. Create a **Server-based application**.
3. Add your redirect URL used by Bolna.
4. Save:
   - `client_id`
   - `client_secret`
   - `redirect_uri`

## 2) Generate Zoho OAuth tokens

Use this authorize URL (example for US data center):

```text
https://accounts.zoho.com/oauth/v2/auth?scope=ZohoCRM.modules.ALL,ZohoCRM.settings.ALL&client_id=YOUR_CLIENT_ID&response_type=code&access_type=offline&redirect_uri=YOUR_REDIRECT_URI
```

After consent, exchange `code` for tokens:

```bash
curl --request POST \
  --url 'https://accounts.zoho.com/oauth/v2/token' \
  --data-urlencode 'grant_type=authorization_code' \
  --data-urlencode 'client_id=YOUR_CLIENT_ID' \
  --data-urlencode 'client_secret=YOUR_CLIENT_SECRET' \
  --data-urlencode 'redirect_uri=YOUR_REDIRECT_URI' \
  --data-urlencode 'code=AUTHORIZATION_CODE'
```

Store securely:
- `access_token`
- `refresh_token`
- token expiration time

## 3) Refresh token flow (required)

```bash
curl --request POST \
  --url 'https://accounts.zoho.com/oauth/v2/token' \
  --data-urlencode 'grant_type=refresh_token' \
  --data-urlencode 'client_id=YOUR_CLIENT_ID' \
  --data-urlencode 'client_secret=YOUR_CLIENT_SECRET' \
  --data-urlencode 'refresh_token=YOUR_REFRESH_TOKEN'
```

## 4) Core Zoho CRM API calls from Bolna

Base URL (US example):
`https://www.zohoapis.com/crm/v2`

### Create a lead

```bash
curl --request POST \
  --url 'https://www.zohoapis.com/crm/v2/Leads' \
  --header 'Authorization: Zoho-oauthtoken YOUR_ACCESS_TOKEN' \
  --header 'Content-Type: application/json' \
  --data '{
    "data": [
      {
        "Last_Name": "Doe",
        "Company": "Acme Inc",
        "Email": "jane.doe@example.com",
        "Phone": "+1-555-0100"
      }
    ]
  }'
```

### Search contact by email

```bash
curl --request GET \
  --url 'https://www.zohoapis.com/crm/v2/Contacts/search?email=jane.doe@example.com' \
  --header 'Authorization: Zoho-oauthtoken YOUR_ACCESS_TOKEN'
```

### Update contact

```bash
curl --request PUT \
  --url 'https://www.zohoapis.com/crm/v2/Contacts' \
  --header 'Authorization: Zoho-oauthtoken YOUR_ACCESS_TOKEN' \
  --header 'Content-Type: application/json' \
  --data '{
    "data": [
      {
        "id": "CONTACT_RECORD_ID",
        "Phone": "+1-555-0101"
      }
    ]
  }'
```

## 5) Bolna app wiring pattern

In Bolna, configure an HTTP/API action node:

- Method: `POST` / `GET` / `PUT`
- URL: Zoho endpoint
- Headers:
  - `Authorization: Zoho-oauthtoken {{zoho_access_token}}`
  - `Content-Type: application/json`
- Body: map Bolna variables to Zoho field API names.

Recommended flow:
1. On event in Bolna, validate payload.
2. Lookup existing CRM record (email/phone).
3. Create or update record.
4. Handle 401 by refreshing token and retrying once.
5. Log Zoho response IDs for traceability.

## 6) Common issues

- `INVALID_OAUTHTOKEN`: access token expired; refresh it.
- `INVALID_MODULE`: wrong module API name (e.g., `Leads`, `Contacts`).
- `MANDATORY_NOT_FOUND`: required field missing.
- 403 errors: missing OAuth scope.

## 7) Region endpoints

Use the correct accounts and API domains for your Zoho data center:
- US: `accounts.zoho.com` + `zohoapis.com`
- EU: `accounts.zoho.eu` + `zohoapis.eu`
- IN: `accounts.zoho.in` + `zohoapis.in`

---

If you want, I can also provide a ready-to-paste Bolna webhook handler (Node.js or Python) that does token refresh + upsert into Zoho CRM.
