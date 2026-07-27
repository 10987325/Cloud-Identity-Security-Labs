# Sign-in and Audit Logs

## Overview

Microsoft Entra ID provides built-in logging capabilities that help administrators monitor authentication activity, user actions, and administrative changes.

These logs are essential for security monitoring, troubleshooting, compliance, and incident investigations.

---

## Sign-in Logs

Sign-in Logs record every authentication attempt made by users.

Information available includes:

- User account
- Date and time
- Application accessed
- Device information
- IP address
- Location
- Authentication method
- Sign-in status (Success or Failure)

Security teams use these logs to detect suspicious login activity and investigate authentication issues.

---

## Audit Logs

Audit Logs record administrative changes made within Microsoft Entra ID.

Examples include:

- User creation
- User deletion
- Password reset
- Group membership changes
- Role assignments
- Application changes

These logs help organizations maintain accountability and support compliance requirements.

---

## Why These Logs Matter

Sign-in and Audit Logs help organizations:

- Detect suspicious activity
- Investigate security incidents
- Monitor administrator actions
- Verify authentication events
- Support regulatory compliance
- Troubleshoot identity-related issues

---

## Hands-on Lab

During this lab, I explored Microsoft Entra ID Sign-in Logs and reviewed authentication activity for my tenant.

I examined:

- Successful sign-ins
- Authentication details
- Activity information
- User account information
- Event timestamps

This exercise improved my understanding of identity monitoring and cloud security visibility.

---

## Screenshot

### Microsoft Entra ID Sign-in Logs

<img width="1366" height="569" alt="Sign-In-Logs" src="https://github.com/user-attachments/assets/14b6ebc4-293c-402c-b5e3-158c9d5251c3" />

---

## Real-World Example

A user account signs in from Pakistan every day.

One evening, Microsoft Entra ID records a successful sign-in attempt from another country.

By reviewing the Sign-in Logs, the security team can investigate the activity, verify whether it is legitimate, and take appropriate action if the account appears compromised.

---

## Enterprise Relevance

Sign-in and Audit Logs are critical for Security Operations Center (SOC) analysts and Identity and Access Management (IAM) teams.

These logs provide visibility into authentication events and administrative activity, enabling organizations to detect threats, investigate incidents, and maintain secure identity environments.

---

## Key Learning

During this lab I learned:

- The purpose of Sign-in Logs.
- The purpose of Audit Logs.
- How Microsoft Entra ID records authentication activity.
- Why monitoring identity events is important for security.

---

## Skills Demonstrated

- Microsoft Entra ID
- Identity Monitoring
- Security Monitoring
- Authentication Analysis
- Audit Logging
- IAM Fundamentals
