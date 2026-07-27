# OAuth 2.0, OpenID Connect (OIDC) and Microsoft Graph

## Overview

Modern cloud applications rely on secure authentication protocols and APIs to verify users and access resources.

During this lab, I explored OAuth 2.0, OpenID Connect (OIDC), and Microsoft Graph within Microsoft Entra ID.

---

## OAuth 2.0

OAuth 2.0 is an authorization framework.

Its purpose is to allow an application to access resources on behalf of a user without exposing the user's password.

Instead of sharing credentials, OAuth uses access tokens.

---

## OpenID Connect (OIDC)

OpenID Connect is an identity layer built on top of OAuth 2.0.

While OAuth focuses on authorization, OIDC adds authentication.

OIDC allows applications to verify a user's identity securely using ID tokens.

---

## Microsoft Graph

Microsoft Graph is Microsoft's unified API for accessing Microsoft cloud services.

Developers use Microsoft Graph to interact with:

- Users
- Groups
- Calendars
- Mail
- Teams
- OneDrive
- SharePoint

Applications request Microsoft Graph permissions through Microsoft Entra ID.

---

## OAuth vs OIDC

| OAuth 2.0 | OpenID Connect |
|------------|----------------|
| Authorization | Authentication + Authorization |
| Uses Access Tokens | Uses ID Tokens and Access Tokens |
| Grants resource access | Verifies user identity |

---

## Real-World Example

A company develops an employee portal.

The application uses Microsoft Entra ID for sign-in.

- OIDC verifies the user's identity.
- OAuth 2.0 authorizes access.
- Microsoft Graph retrieves the employee's profile information.

The user signs in once without sharing their password directly with the application.

---

## Enterprise Relevance

These technologies enable secure authentication, authorization, and API integration across Microsoft cloud services.

They are fundamental concepts for Identity and Access Management professionals.

---

## Key Learning

During this lab I learned:

- The difference between OAuth 2.0 and OpenID Connect.
- The purpose of Microsoft Graph.
- How cloud applications authenticate users securely.
- Why token-based authentication improves security.

---

## Skills Demonstrated

- OAuth 2.0
- OpenID Connect
- Microsoft Graph
- Microsoft Entra ID
- Cloud Identity
- IAM Fundamentals
