---
layout: default
title: Accounts and access
nav_order: 2
description: "How accounts, users and access permissions work in Offen Fair Web Analytics."
permalink: /using-offen/accounts-and-access/
parent: For users
---

<!--
Copyright 2026 - Offen Authors <hioffen@posteo.de>
SPDX-License-Identifier: Apache-2.0
-->

# Accounts and access

{: .no_toc }

## Table of contents
{: .no_toc }

1. TOC
{:toc}

---

## Accounts and users

An **account** is the container for the usage data of one website or application. Each account has its own Account ID, its own encryption keypair, its own consent banner appearance and its own set of users that are allowed to access it.

A **user** is a person who can log in to the Auditorium. A user is identified by an email address and a password. The same user can have access to more than one account, and each account can be accessed by more than one user.

Creating an account does not automatically give other users access to it. Data is scoped to an account, so a user who only has access to one account cannot see the data, settings or users of any other account on the same instance.

## Sharing an account with another user

Account access is managed from within the Auditorium:

1. Open the account you want to share in the Auditorium.
2. Open the account settings and choose **Share Account**.
3. Enter the email address of the person you want to give access to.
4. Choose whether the new user should be able to create further accounts and manage other users by checking **Grant Admin privileges**.
5. Confirm the invitation.

If the email address does not belong to an existing user yet, Offen creates a new user for it and sends an invitation email. If email delivery is not configured on your instance, the invitation cannot be sent until SMTP is set up.

Once the invitation has been accepted, the new user can log in and access the shared account. They will only see the account they were invited to unless another account is shared with them as well.

## Admin privileges

A user with **Admin privileges** can:

- create additional accounts on the instance
- manage users and invitations for accounts they have access to
- grant access to other users

A user without Admin privileges can still view and manage the account they were invited to, but cannot create new accounts or invite users to accounts they do not have access to. Admin privileges are granted per invitation and can be changed from the account's user management view.

## Isolating access between accounts

To give different people access to different accounts:

- Create one account per website or customer.
- Invite each person only to the account they should be able to see.
- Leave **Grant Admin privileges** unchecked for users who should not be able to create accounts or invite others.

Because access is granted per account, a user invited to one account cannot access the data of any other account on the same instance unless someone who has access to that account explicitly shares it with them.

## Further reading

- [Setting up email](/running-offen/tutorials/configuring-deploying-offen-docker/#setting-up-email) for invitations and password resets
- [Metrics explained](/using-offen/metrics-explained/)
