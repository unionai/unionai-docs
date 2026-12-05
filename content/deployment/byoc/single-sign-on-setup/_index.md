---
title: Single sign on setup
description: Set up SSO against any SAML or OIDC identity provider through OAuth2.
icon: person-check
weight: 8
variants: -flyte +union
---

# Single sign on setup

Union.ai authentication uses OAuth2 and supports SAML and OIDC-compliant identity providers (IdP) to configure single sign on (SSO).

To enable SSO, create an app for your preferred identity provider and provide the associated secrets to the Union.ai team.
Union.ai is moving sign-in to a new provider, and the callback URI your app registers depends on which provider serves your organization, so confirm it with the Union.ai team before you create the app.
The team will then complete the process.

## Google OpenID Connect

To configure Google OpenID Connect, see [Google OpenID Connect](./google-oidc).

## Microsoft Entra ID (formerly Azure AD)

To configure Entra ID (Azure AD), see [Microsoft Entra ID (formerly Azure ID)](./microsoft-entra-id).

## Other identity providers

To configure other identity providers, see [Other identity providers](./other-identity-providers).

{{< subpage-cards >}}
