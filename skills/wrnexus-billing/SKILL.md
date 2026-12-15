---
name: wrnexus-billing
description: Use when checking WRNexus wallet or service balances.
---

Call get_balance only with the intended context_id and billing read consent. Label the organization and currency. Preserve service units. Do not count the same organization wallet twice across workspaces.

Check get_workspace_permissions before organization-wide reads. If permission is missing, explain which access the user must grant. Never request private sign-in information in chat.
