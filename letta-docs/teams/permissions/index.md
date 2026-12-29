---
title: Configuring permissions | Letta Docs
description: Control who can access agents and conversations in your organization
applies_to:
  backends:
    - cloud
  interfaces:
    - web
    - desktop
    - cli
    - sdk
---

Organization roles apply to members and their Personal API keys. [Service keys](/platform/api-keys/index.md) have their own permissions and agent access.

## Organization roles

- **Admins** manage the organization and its members and can access all agents and conversations.
- **Editors** create and manage resources.
- **Analysts** can read and send messages.

Editors and Analysts can access their own agents and conversations and those shared with them. Invited members join as Editors by default. Admins can change roles on the [organization members page](https://chat.letta.com/preferences/organization/members).

## Agent access

Open **Share agent** in the agent’s settings. Under **General access**, choose a default role for organization members or select **No access**. Under **People with access**, assign roles to individual members. Members keep the permissions from both roles.

| Agent role                      | What teammates can do                                                                        |
| ------------------------------- | -------------------------------------------------------------------------------------------- |
| **Message only** (Analyst)      | Start their own conversations with the agent.                                                |
| **Message and update** (Editor) | Also edit the agent and read all its conversations, including existing ones.                 |
| **Admin**                       | Manage and delete the agent. Read and manage all its conversations and reply in any of them. |

## Conversation access

Use **Share conversation** to grant **Read only** access to everyone in your organization or to individual teammates. Sharing a conversation doesn’t change agent access or let recipients reply.

**Message and update** (Editor) lets teammates read other people’s conversations on the agent. This role alone doesn’t let them reply.

The conversation creator, the agent owner, and both agent and organization **Admins** can reply to messages, manage the conversation, and share it.

## Tool permissions

Each computer still applies its own [tool approval rules](/configuration/permissions/index.md). See [Secrets](/configuration/secrets/index.md) for credential access in shared sandboxes.
