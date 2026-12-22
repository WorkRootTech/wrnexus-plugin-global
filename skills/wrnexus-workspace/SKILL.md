---
name: wrnexus-workspace
description: Use when selecting a WRNexus organization or workspace.
---

Call list_workspaces. Resolve duplicate names by organization and ask if ambiguous. Pass the chosen workspace_id to select_workspace. Keep context_id only in this conversation. Validate it with get_workspace_context whenever the target is unclear. Reselect after expiry. Use release_workspace_context to forget a selection.

Check get_workspace_permissions before organization-wide reads. If permission is missing, explain which access the user must grant. Never request private sign-in information in chat.

Compare get_mcp_capabilities with the tools actually discovered by the client. Visibility is unknown to the server. Exclude widget-only actions. Refresh all tools/list pages after changing grants, then restart the client if stale.

## Verified testers

Use list_projects to confirm the project within the selected workspace. With tester read permission call list_verified_testers using context_id, project and optional search, channel, limit and offset strings. Keep each tester_id attached to its own masked destinations. Inspect get_verified_tester and preview_tester_delivery for the requested channel. A provider_checks_required result still requires sender, funding and template checks. Never promise delivery from verification alone. Read get_tester_usage for the shared quota and get_tester_delivery_history with tester delivery read permission for dispatch references. For changes use get_tester_management_link. Owners and admins enter verification codes only in Project. Never collect a code, full destination or key in chat. Verification has no effect on external app roles.
