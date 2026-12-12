![Yashry](./wordmark.png)

# Yashry for Claude

**Turn your website into a shortlist of B2B buyers and a reason to email each one.**

Connect Yashry, then ask Claude to use your website and business knowledge to identify your best buyer, compare competitors and explain why that buyer might switch. Start with five companies. See which decision-makers match, which work emails are verified and where a timely first email could open a conversation.

> **Try this first**  
> “Start Yashry with my website. Who should we sell to first, what do they use today and where do we have an edge? Show me the evidence and propose a five-company search. Keep outreach off.”

## For SDRs and sales teams

Turn a territory into a prospect list. For example, look for UK distributors opening a second warehouse. Ask who runs operations, what changed and how the change relates to your offer. Review an email for the strongest match, then catch up on replies and meetings in the next briefing.

## For B2B growth, marketing and sales agencies

Start with one client’s authorized workspace. Turn their positioning, proof points and exclusions into a prospecting brief. Give your client a shortlist to approve, a sample email in their voice and a report that separates verified contacts, replies and meetings. Use a separate conversation and check the connected workspace before switching clients.

## Connect Yashry

1. Install the plugin, open **Connectors → Yashry** and select **Connect**.
2. Sign in to Yashry, verify your email and choose the workspace you own.
3. Choose **start** in Claude’s slash menu. If your workspace has research or a matching search, ask Claude to use it first.

[Get started with Yashry](https://yashry.ai/claude) · [See pricing](https://yashry.ai/pricing)

## Six sales skills

| Skill | Try it in Claude |
| --- | --- |
| `/yashry:start` | Read our site and recommend the first buyer segment to test. |
| `/yashry:edge` | Compare us with the buyer’s current workaround. Which claim can we prove? |
| `/yashry:leads` | Find five UK distributors expanding their warehouses. Show the source and email status for each buyer. |
| `/yashry:outreach` | Draft one short email about the expansion. Leave it here for review. |
| `/yashry:brief` | Which buyers replied this week? Who needs an answer today? |
| `/yashry:agency` | Prepare a client approval brief with the target, exclusions, shortlist and sample email. |

### Claude Code installation

With access to this repository, run these commands in Claude Code.

```text
/plugin marketplace add omaraliabolnasr-hub/yashry-claude
/plugin install yashry@yashry-plugins
```

Use `/mcp` to authenticate Yashry. If the connection expires, reconnect and confirm the business before resuming a search.

## Business contact data and opt-outs

- **Sources.** Yashry finds companies and professional roles on public company websites and other public professional pages. Business contact data providers match a person’s name and employer to a work email address, and verification services check that address. Customers can also supply contacts for their own workspace.
- **Lawful basis.** For prospect records held in a customer’s workspace, the customer acts as data controller and Yashry processes the records on its instructions. The customer must establish a lawful basis for retaining and using those records. For relevant B2B prospecting this can be documented legitimate interests where permitted, or consent where required. The sender is responsible for complying with applicable email marketing rules.
- **Removal from Yashry.** If Yashry lists your business contact details, email [support@yashry.ai](mailto:support@yashry.ai) to request removal, correction or to object to processing. Include the work email address or professional listing you want us to review.
- **Unsubscribe from outreach.** Recipients can use the unsubscribe link, use their email app’s unsubscribe control where available, or reply asking to unsubscribe. Yashry records opt-outs on its suppression list and blocks future outreach and follow-ups from that sending business to the opted-out address. The unsubscribe page requires no account.

## Data and approvals

Claude sends tool inputs to the Yashry MCP server at `https://yashry.ai/api/mcp`. Depending on the request, those inputs can include your website, business details, prospect filters, record IDs, contact information or email copy. Yashry returns relevant workspace data to Claude, which can include business research, leads, messages, replies, meeting details and credit balances. The plugin contains no local executable or stored credentials. Sign in through Yashry and keep passwords and tokens out of chat.

Research, lead generation, contact enrichment and email actions can use Yashry credits. Check the estimate and review requested changes in Yashry before approving. A draft written only in chat stays there. Sending requires a connected mailbox. If you want research only, check existing automatic sending settings before starting a new search.

[Support](https://yashry.ai/contact) · [Privacy](https://yashry.ai/privacy) · [Terms](https://yashry.ai/terms)
