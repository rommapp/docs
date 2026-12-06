---
title: OIDC with PocketID
description: Wire up SSO to PocketID
---

# OIDC with PocketID

[PocketID](https://github.com/stonith404/pocket-id) is a minimalist OIDC provider that only supports passkey authentication, with no passwords. Before starting, read the [OIDC Setup overview](index.md), as it covers the RomM-side settings common to every provider.

## 1. Prerequisites

PocketID installed, running, and your admin passkey already registered via their [PocketID setup guide](https://github.com/stonith404/pocket-id#setup).

## 2. Add the client

In PocketID admin:

1. **Application Configuration**: make sure **Emails Verified** is ticked, because RomM requires verified emails.
2. Go to **OIDC Client** → **Add OIDC Client**.
3. Fill in:
    - **Name**: `RomM`
    - **Callback URLs**: `https://demo.romm.app/api/oauth/openid`
4. **Save**. Stay on this page, because the client secret is displayed only once.
5. Copy both the Client ID and Client Secret now.

## 3. Configure RomM

```yaml
environment:
    - OIDC_ENABLED=true
    - OIDC_PROVIDER=pocket-id
    - OIDC_CLIENT_ID=<from PocketID>
    - OIDC_CLIENT_SECRET=<from PocketID>
    - OIDC_REDIRECT_URI=https://demo.romm.app/api/oauth/openid
    - OIDC_SERVER_APPLICATION_URL=https://id.example.com
    - ROMM_BASE_URL=https://demo.romm.app
```

`OIDC_SERVER_APPLICATION_URL` is the root URL of your PocketID instance.

## 4. Set your email

The account you created during setup has a password, so an OIDC login won't link to it by email. Give it an email other than the one PocketID has for you, or none, so your first OIDC login creates a new account, then promote that account to Admin from the setup account (see [An account with this email already exists](../../troubleshooting/authentication.md#an-account-with-this-email-already-exists)).

## 5. Test

Restart, navigate to `/login` and click the **Login with OIDC** button. RomM redirects you to PocketID, and after you authenticate it sends you back signed in.

![Login with OIDC](../../resources/pocketid/2-romm-login.png)

If it doesn't work, head to [Authentication Troubleshooting](../../troubleshooting/authentication.md).
