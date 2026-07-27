# Authentication and Authorization

## Overview

Authentication and Authorization are two fundamental concepts in Identity and Access Management (IAM).

Although they work together, they serve different purposes in securing access to organizational resources.

---

## Authentication

Authentication answers the question:

> **Who are you?**

It verifies the identity of a user before access is granted.

Common authentication methods include:

- Username and Password
- Microsoft Authenticator
- Temporary Access Pass (TAP)
- FIDO2 Security Keys
- Windows Hello for Business

Successful authentication confirms that the user is who they claim to be.

---

## Authorization

Authorization answers the question:

> **What are you allowed to access?**

After a user has been authenticated, Microsoft Entra ID determines which applications, resources, or data the user is permitted to use.

Examples include:

- Access to Microsoft Teams
- Access to SharePoint
- Access to Exchange Online
- Access to Azure Portal

Authorization is based on assigned roles, permissions, and group memberships.

---

## Authentication vs Authorization

| Authentication | Authorization |
|---------------|---------------|
| Verifies identity | Determines permissions |
| Happens first | Happens after authentication |
| Answers "Who are you?" | Answers "What can you access?" |
| Confirms identity | Grants or denies access |

---

## Real-World Example

An employee signs in to Microsoft 365.

1. Microsoft Entra ID verifies the employee's username, password, and Multi-Factor Authentication.
2. After successful authentication, Microsoft Entra ID checks the employee's assigned roles and permissions.
3. The employee is granted access only to the applications they are authorized to use.

---

## Why This Matters

Separating authentication from authorization improves security by ensuring that users receive access only to the resources required for their role.

This supports the Principle of Least Privilege (PoLP) and reduces the risk of unauthorized access.

---

## Key Learning

During this lab I learned:

- The difference between authentication and authorization.
- Why authentication always occurs before authorization.
- How Microsoft Entra ID verifies identities.
- How permissions are granted after successful authentication.

---

## Skills Demonstrated

- Identity and Access Management
- Authentication
- Authorization
- Microsoft Entra ID
- Security Fundamentals
