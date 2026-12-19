---
name: wrnexus-webhooks
description: Inspect project webhook subscriptions.
---

Resolve the project ID with list_projects and pass it as project to list_webhook_events. Use event names from that project's response. Use list_webhooks to check subscription IDs, events and enabled status. Use list_webhook_deliveries for the 100 newest organization deliveries. Filter by project, channel, message_id, event_id or environment (tester, live, simulated). Use message_id to see routing decisions. Test delivery means a real message to a verified tester. Obtain explicit authorization before directing an owner to retry a failed delivery in Project. Never retry the original send. Pass the delivery ID as delivery_id to get_webhook_delivery to follow a specific attempt across retries. Report status, attempts, HTTP status and delivery time. A retrying result can change. Never resend a webhook to check its status. A successful HTTP response confirms receiver acceptance only.

Use create_webhook or update_webhook to request a destination and event set. An update preserves the enabled state. Use disable_webhook to pause or enable_webhook to resume the existing subscription without changing its destination. Direct deletion requests to the WRNexus website. Present each approval link and ask the user to check the project, endpoint and events in Account. If the subscription changed, refresh its state before proposing a new approval. Never ask for webhook secrets or private sign-in information in links.

Resolve the intended workspace using list_workspaces and select_workspace. Reuse its context_id only in the current conversation. Never request private sign-in information in chat.

If an approval response is lost, call recover_approval with the original request_id and a current context_id for the same workspace and connection. Show the review link only for a pending request. If the result is missing or uncertain, check WRNexus history and never resubmit automatically.

Only when the user explicitly asks to withdraw a pending request, call withdraw_approval with its approval_id and a current context_id for the same workspace and connection. Confirm the operation and workspace first. A cancelled result invalidates the review link. For automation steps or already approved or queued work, check the product directly. Never report delivery as stopped based on a withdrawal error.
