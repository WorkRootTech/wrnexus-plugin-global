---
name: wrnexus-workspace
description: Use when selecting a WRNexus organization or workspace.
---

Call list_workspaces. Resolve duplicate names by organization and ask if ambiguous. Pass the chosen workspace_id to select_workspace. Keep context_id only in this conversation. Validate it with get_workspace_context whenever the target is unclear. Reselect after expiry. Use release_workspace_context to forget a selection.

Check get_workspace_permissions before organization-wide reads. If permission is missing, explain which access the user must grant. Never request private sign-in information in chat.

Compare get_mcp_capabilities with the tools actually discovered by the client. Visibility is unknown to the server. Exclude widget-only actions. Refresh all tools/list pages after changing grants, then restart the client if stale.
