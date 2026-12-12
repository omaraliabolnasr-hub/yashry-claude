# Yashry for Claude

**Turn a website into a B2B sales pipeline.** Yashry learns your offer, identifies who’s most likely to buy, finds the decision-makers and runs personalized outreach from your mailbox. Manage the whole workflow in Claude, from the first buyer persona to the next reply.

| Global coverage | Companies | Email enrichment |
| --- | --- | --- |
| **1B+ professional profiles** | **61M+ companies** | **25+ data sources** in the work-email enrichment waterfall |

The first two figures describe the global coverage of the databases Yashry searches. The waterfall checks successive sources as needed and reports each contact’s work-email verification status.

## What you can do in Claude

- **Build buyer personas from a website.** Get a business brief, best-fit segments, competitor alternatives and the strongest reason a buyer would switch. Save corrections so future searches and emails reflect what you know.
- **Find buyers with a reason to talk.** Filter by role, company type and market. Use available buying signals such as expansion or hiring to prioritize accounts. See the fit, evidence and work-email status for each contact.
- **Run personalized email outreach.** Draft and revise an email, review before sending, or approve a schedule for discovery, sending and follow-ups. Check leads found, emails sent, replies and meetings from Claude.
- **Run outbound for multiple clients.** Give clients separate agents, inboxes, leads and business memory. Manage branded sign-in, team access and per-client spending limits in [Yashry for Agencies](https://yashry.ai/agencies). Compare replies, opportunities and credit use from the agency report with the client performance skill.

> **Try this after connecting**
>
> “Read our website. Show me our best buyer segment, two credible alternatives and why this buyer might switch. Propose five companies to search for and show me the review link. Keep outreach off.”

## Get started

1. Open **Connectors → Yashry** and select **Connect**.
2. Sign in to Yashry, verify your email and choose your workspace. Agency owners and admins can connect a client workspace.
3. Run `/yashry:onboard-from-website` in Claude. Yashry uses existing research and searches when they match.

[Start free with Yashry](https://yashry.ai/claude) · [Yashry for Agencies](https://yashry.ai/agencies) · [Pricing](https://yashry.ai/pricing)

## Seven skills for B2B sales and agencies

| Skill | Try it in Claude |
| --- | --- |
| `/yashry:onboard-from-website` | Read our site and recommend the first buyer segment to test. |
| `/yashry:compare-competitors` | Compare us with the buyer’s two best alternatives. Which difference can we prove? |
| `/yashry:find-b2b-leads` | Find five UK distributors opening warehouses. Show the evidence and each buyer’s work-email status. |
| `/yashry:run-email-outreach` | Write a first email about the expansion. Show me the draft for review. |
| `/yashry:review-sales-pipeline` | Who replied this week, which meetings are booked, and what should I handle first? |
| `/yashry:onboard-agency-client` | Prepare a client approval brief with the target, exclusions, shortlist and sample email. |
| `/yashry:compare-client-performance` | Compare these aggregate agency report rows. Where should we focus this week? |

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

## Client access and reporting

One connection covers one workspace. To switch clients, connect the intended workspace and verify its website in a fresh chat. Use the Yashry dashboard for client creation, team access, branding, credit caps and agency billing. The client performance skill works from the aggregate figures you choose to paste from your [agency report](https://yashry.ai/dashboard/agency/report). Omit contact details and private correspondence.

## Data and approvals

Claude sends tool inputs to the Yashry MCP server at `https://yashry.ai/api/mcp`. Depending on the request, those inputs can include your website, business details, prospect filters, record IDs, contact information or email copy. Yashry returns relevant workspace data to Claude, which can include business research, leads, messages, replies, meeting details and credit balances. If you request public web research, Claude can also read public company and competitor pages using its own web tools. Keep private client details out of web searches. The plugin contains no local executable or stored credentials. Sign in through Yashry and keep passwords and tokens out of chat.

Research, lead generation, contact enrichment and email actions can use Yashry credits. Check the estimate and review requested changes in Yashry before approving. A draft written only in chat stays there. Sending requires a connected mailbox. If you want research only, check existing automatic sending settings before starting a new search.

[Support](https://yashry.ai/contact) · [Privacy](https://yashry.ai/privacy) · [Terms](https://yashry.ai/terms)
