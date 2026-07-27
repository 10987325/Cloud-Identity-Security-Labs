# Multi-Factor Authentication (MFA)

## Overview

Multi-Factor Authentication (MFA) is an additional security layer that requires users to verify their identity using more than one authentication factor.

Even if a password is compromised, MFA significantly reduces the risk of unauthorized access.

---

## Authentication Factors

Authentication factors generally fall into three categories:

### Something You Know

Examples:

- Password
- PIN

---

### Something You Have

Examples:

- Microsoft Authenticator App
- Mobile Phone
- Security Key

---

### Something You Are

Examples:

- Fingerprint
- Facial Recognition
- Iris Scan

---

## Why Organizations Use MFA

Organizations implement MFA to:

- Protect user accounts
- Prevent password-based attacks
- Reduce account compromise
- Meet security and compliance requirements
- Strengthen identity security

---

## Security Defaults

During this lab, I explored Microsoft Entra ID Security Defaults.

Security Defaults provide baseline identity protection by enforcing secure settings such as:

- Requiring MFA for administrators
- Blocking legacy authentication
- Encouraging modern authentication methods

These settings help organizations improve security without requiring complex configurations.

---

## Real-World Example

A user signs in to Microsoft 365 from a new device.

1. The user enters their username and password.
2. Microsoft Entra ID requests an MFA verification through Microsoft Authenticator.
3. After successful verification, access is granted.

Even if an attacker knows the password, they cannot sign in without the second authentication factor.

---

## Key Learning

During this lab I learned:

- How Multi-Factor Authentication strengthens account security.
- The different authentication factors used in identity management.
- The purpose of Security Defaults.
- Why MFA is a critical component of enterprise security.

---

## Skills Demonstrated

- Microsoft Entra ID
- Multi-Factor Authentication
- Identity Protection
- Cloud Security
- IAM Fundamentals
