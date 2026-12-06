---
title: OIDC with Zitadel
description: Wire up SSO to Zitadel
---

# OIDC with Zitadel

[Zitadel](https://zitadel.com/) is an enterprise-grade open-source IAM platform supporting OAuth2, OIDC, SAML, and passwordless. Before starting, read the [OIDC Setup overview](index.md), as it covers the RomM-side settings common to every provider.

## 1. Prerequisites

Zitadel installed and running via their [self-hosted deployment docs](https://zitadel.com/docs/self-hosting/deploy/overview). Change the default organization password before you go further.

## 2. Create a project

Create a new project (e.g. `RomM`). This holds the client and its auth settings. On the **General** tab, **Check authorization on Authentication** is recommended. If turned off, anyone who can register in Zitadel can sign into RomM (as a regular User). Turn this on if Zitadel registration is open.

### 2.5 (Optional) Grant users to the project

If you enabled **Check authorization on Authentication**:

1. **Authorization** tab → **New**.
2. Select user(s) → **Continue**.
3. "No role has been created yet" is fine, just **Save**.
4. The user appears in the authorization list with no roles.

## 3. Create the application

On the project's **General** tab, under **Applications**, click **New**. Tick **I'm a pro. Skip this wizard** for the fast path.

- **Name**: `RomM`
- **Application Type**: `Web`
- **Grant Types**: `Authorization Code`
- **Response Types**: `Code`
- **Authentication Method**: `Basic`
- **Redirect URIs**: `https://demo.romm.app/api/oauth/openid`
- **Post Logout URIs**: `https://demo.romm.app/`

Click **Create**. Zitadel shows the client secret only once, so copy it now.

## 4. Enable claims in the ID Token

RomM fetches claims the ID token leaves out from Zitadel's UserInfo endpoint, and putting them in the ID token avoids that extra request. It also rules out "Email is missing from token" when the UserInfo response doesn't carry the email. On the application's **Token Settings** tab, tick **User Info inside ID Token** and **Save**.

## 5. Configure

```yaml
environment:
    - OIDC_ENABLED=true
    - OIDC_PROVIDER=zitadel
    - OIDC_CLIENT_ID=<from Zitadel>
    - OIDC_CLIENT_SECRET=<from Zitadel>
    - OIDC_REDIRECT_URI=https://demo.romm.app/api/oauth/openid
    - OIDC_SERVER_APPLICATION_URL=https://zitadel.example.com
    - ROMM_BASE_URL=https://demo.romm.app
```

Zitadel's OIDC discovery URL is at `<OIDC_SERVER_APPLICATION_URL>/.well-known/openid-configuration`, which is handy for debugging.

For role mapping from Zitadel, see [OIDC Setup → Role mapping](index.md#role-mapping).

## 6. Set email + Zitadel

The account you created during setup has a password, so an OIDC login won't link to it by email. Give it an email other than the one your Zitadel user has, or none, so your first OIDC login creates a new account, then promote that account to Admin from the setup account (see [An account with this email already exists](../../troubleshooting/authentication.md#an-account-with-this-email-already-exists)).

## 7. Test

Restart, navigate to `/login` and click the **Login with OIDC** button. RomM redirects you to Zitadel, and after you authenticate it sends you back signed in.

If it doesn't work, head to [Authentication Troubleshooting](../../troubleshooting/authentication.md).
