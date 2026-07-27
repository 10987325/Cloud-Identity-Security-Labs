# App Registrations and Service Principals

## Overview

Microsoft Entra ID allows developers and administrators to securely integrate applications with cloud identities.

Two important concepts are **App Registrations** and **Service Principals**. Although they are closely related, they serve different purposes.

---

## App Registration

An App Registration represents the application's identity in Microsoft Entra ID.

It defines:

- Application (Client) ID
- Directory (Tenant) ID
- Redirect URIs
- API Permissions
- Certificates and Client Secrets

Developers create an App Registration when building an application that needs to authenticate with Microsoft Entra ID.

---

## Service Principal

A Service Principal is the security identity created from an App Registration.

Organizations use Service Principals to:

- Authenticate applications
- Assign permissions
- Control resource access
- Support automation

Each Microsoft Entra tenant has its own Service Principal for an application.

---

## Relationship Between App Registration and Service Principal

The App Registration acts as the application's blueprint.

The Service Principal is the instance of that application inside a specific Microsoft Entra tenant.

Think of it as:

```
Application Created

        │

        ▼

App Registration

        │

        ▼

Service Principal

        │

        ▼

Application Access
```

---

## Real-World Example

A company develops an internal HR application.

The developers create an App Registration so the application can use Microsoft Entra ID.

When the application is deployed, Microsoft Entra ID creates a Service Principal that represents the application within the organization's tenant.

Administrators then assign permissions to that Service Principal instead of directly to the application.

---

## Enterprise Relevance

App Registrations and Service Principals allow organizations to securely integrate cloud applications while controlling access through Microsoft Entra ID.

They are essential for automation, API access, and enterprise application management.

---

## Key Learning

During this lab I learned:

- The purpose of App Registrations.
- The role of Service Principals.
- The relationship between App Registrations and Service Principals.
- How organizations securely manage application identities.

---

## Skills Demonstrated

- Microsoft Entra ID
- Identity Management
- Application Identity
- Service Principals
- IAM Fundamentals
