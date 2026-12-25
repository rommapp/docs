---
title: OIDC with Keycloak
description: Wire up SSO to Keycloak
---

# OIDC with Keycloak

[Keycloak](https://www.keycloak.org/) is the heavyweight open-source IAM standard. Before starting, read the [OIDC Setup overview](index.md), as it covers the RomM-side settings common to every provider.

## 1. Prerequisites

Keycloak installed and running via their [getting started guide](https://www.keycloak.org/getting-started).

Log into the **Admin Console** and either create a new realm for the app or reuse an existing one.

## 2. Add a client

In the Admin Console, select your realm → **Clients** → **Create client**.

1. **Client type**: `OpenID Connect`.
2. **Client ID**: `romm` (or something unique).
3. Click **Next**.
4. On the capability page:
    - Enable **Client authentication**
    - Leave only **Standard flow** enabled
    - Click **Next**
5. Set URLs:
    - **Root URL**: `https://demo.romm.app`
    - **Valid Redirect URIs**: `https://demo.romm.app/api/oauth/openid`
    - **Web origins**: `https://demo.romm.app`
6. Save, then head to the **Credentials** tab and copy the **Client Secret**.

## 3. Configure

```yaml
environment:
    - OIDC_ENABLED=true
    - OIDC_PROVIDER=keycloak
    - OIDC_CLIENT_ID=romm
    - OIDC_CLIENT_SECRET=<from Keycloak Credentials tab>
    - OIDC_REDIRECT_URI=https://demo.romm.app/api/oauth/openid
    - OIDC_SERVER_APPLICATION_URL=https://keycloak.example.com/realms/<realm-name>
    - ROMM_BASE_URL=https://demo.romm.app
```

`OIDC_SERVER_APPLICATION_URL` must include the realm (`.../realms/<realm-name>`), not just the Keycloak root.

## 4. Set email + verify in Keycloak

The account you created during setup has a password, so an OIDC login won't link to it by email. Give it an email other than the one Keycloak has for you, or none, so your first OIDC login creates a new account, then promote that account to Admin from the setup account (see [An account with this email already exists](../../troubleshooting/authentication.md#an-account-with-this-email-already-exists)).

On the Keycloak side, go to **Admin Console → Users** and mark each user's email as **verified**. Users with unverified emails will be rejected on login.

## 5. Test

Restart, navigate to `/login` and click the **Login with OIDC** button. RomM redirects you to Keycloak, and after you authenticate it sends you back signed in.

If a password-less local user already exists with a matching email, they're signed into that account, and a matching password account is refused. Otherwise a new account is created as a regular User in the default permission group.

If it doesn't work, head to [Authentication Troubleshooting](../../troubleshooting/authentication.md).

## 6. (Optional) Disable local password logins

Force users through Keycloak:

```yaml
environment:
    - DISABLE_USERPASS_LOGIN=true
```

<!-- prettier-ignore -->
!!! warning
    Before flipping this, confirm at least one Admin account can sign in via OIDC, otherwise a broken OIDC flow locks you out.

## 7. (Optional) Role mapping

By default, new OIDC users come in as regular Users. To let Keycloak promote someone to **Admin** based on a role/group:

```yaml
environment:
    - OIDC_CLAIM_ROLES=groups # must be a top-level claim
    - OIDC_ROLE_ADMIN=romm-admin
```

Configure Keycloak's client to include the role/group claim in the ID token (usually via a **Group Membership** or **Realm Role** client scope mapper). Values in the claim are compared against `OIDC_ROLE_ADMIN` on every login, so demoting in Keycloak takes effect on the user's next sign-in (see [OIDC Setup → Role mapping](index.md#role-mapping) for the generic version). Keycloak's default `realm_access.roles` is nested and can't be read, so give a Realm Role mapper a top-level **Token Claim Name** such as `groups`.

Keycloak leaves the claim out for a user who isn't in any group, and RomM refuses that login. Set `OIDC_ROLE_VIEWER=*` to let those users in.
