# AI SKILL — MULTI-TENANT SAAS AND DUAL-CHANNEL SALES AUTOMATION UPGRADE

Continue the existing AI Skill project.

The objective is to transform the current local foreign trade customer-development workbench into a reliable multi-customer SaaS product.

The application must support multiple independent foreign trade users, each with their own product projects, prospects, Gmail connection, WhatsApp Business connection, communication history, and customer-development workflow.

Do not rebuild existing working functionality.

Preserve the current jewelry workflow, universal product intelligence, deep prospect research, product-gap detection, localized outreach, and customer database.

## P0 — FIX CURRENT API ERRORS FIRST

The current interface displays:

- Prospect detail request: 401.
- Gmail integration previously reported: 403 / Blocked.
- WhatsApp Business: Blocked.

Inspect the actual HTTP responses, server logs, OAuth configuration, token state, and API permissions.

Identify the exact cause of each error.

Do not hide errors or replace them with fake success states.

For every API request, distinguish:

- Authentication failure.
- Authorization failure.
- Expired token.
- Invalid OAuth configuration.
- Missing permission.
- Resource not found.
- Provider-side failure.
- Network failure.

Repair the underlying problem and verify it with real test requests.

## P1 — MULTI-TENANT CUSTOMER ARCHITECTURE

The product will be used by different paying customers.

Preserve the website + extraction-code access model.

No customer email registration, password creation, or WeChat login.

Each extraction code should create or restore one isolated customer workspace.

Every workspace must have separate:

- Products.
- SKUs.
- Catalogues.
- Prospects.
- Research records.
- Gmail connections.
- WhatsApp connections.
- Email drafts.
- Sent messages.
- Conversations.
- Follow-up tasks.
- CRM history.
- Usage limits.

All backend queries and operations must enforce workspace ownership.

Customer A must never access Customer B's data, OAuth tokens, contacts, messages, or files.

Use server-side authorization, not frontend filtering.

## P2 — GMAIL OAUTH INTEGRATION

Implement a real production Gmail connection.

The customer should click:

**Connect Gmail**

Then:

1. Redirect to Google's OAuth consent screen.
2. Authorize the required Gmail permissions.
3. Return to the registered backend callback.
4. Exchange the authorization code securely.
5. Store encrypted access and refresh tokens server-side.
6. Display the connected Gmail address.
7. Verify the connection with a real API request.

Support:

- Send email.
- Create drafts.
- Attach the correct product catalogue.
- Retrieve authorized incoming replies.
- Match replies to prospects.
- Track sending status.
- Generate follow-up drafts.
- Disconnect Gmail.
- Revoke credentials and remove stored tokens when disconnected.

Use the minimum necessary OAuth scopes.

Configure production OAuth credentials and redirect URIs.

If the Google application is in testing mode, identify the testing-user restrictions. Do not confuse them with application code errors.

If the application needs broader Gmail permissions, document Google's OAuth verification requirements.

Never expose client secrets or refresh tokens to the frontend.

## P3 — WHATSAPP BUSINESS CLOUD API

Implement the official Meta WhatsApp Business Platform.

The customer should click:

**Connect WhatsApp Business**

Support:

- Meta Business authorization.
- WhatsApp Business Account identification.
- Phone Number ID.
- Secure access-token configuration.
- Webhook verification.
- Incoming message processing.
- Outgoing eligible messages.
- Message status callbacks.
- Prospect/conversation matching.
- Conversation history.
- Disconnect and credential revocation.

Use official Cloud API endpoints.

Do not use WhatsApp Web automation, personal-account session scraping, or unofficial QR-login libraries.

Respect:

- Opt-in and messaging permission requirements.
- Approved template requirements.
- Customer-service windows.
- Opt-outs.
- Rate limits.
- Meta Business messaging policies.

Do not send an outbound message when the prospect is not eligible to receive it.

## P4 — UNIFIED COMMUNICATION CENTER

Add a simple communication section to each prospect.

Tabs:

**Company Research**

**Gmail**

**WhatsApp**

**Activity History**

The unified history should show:

- Date and time.
- Communication channel.
- Actual message content.
- Sending result.
- Incoming customer reply.
- AI interpretation.
- Next recommended action.

Do not create duplicate prospect records when a company is contacted through both channels.

Do not send the same outreach through Gmail and WhatsApp automatically without a deliberate campaign rule.

## P5 — CUSTOMER-SPECIFIC AI SALES AGENT

For each prospect:

1. Research the official website.
2. Understand the company's product portfolio.
3. Identify a supported product gap or complementary opportunity.
4. Determine why the user's product could be relevant.
5. Select an appropriate communication strategy.
6. Generate an individualized email.
7. Generate a separate WhatsApp message.
8. Provide a Chinese explanation and English reference translation.
9. Require approval by default.
10. Record the result.

When a reply arrives:

- Interpret the actual customer intent.
- Identify questions and objections.
- Recommend the next response.
- Generate a relevant reply draft.
- Update the CRM.
- Stop inappropriate follow-ups.

Do not use generic fixed templates for every prospect.

## P6 — CUSTOMER SETTINGS PAGE

Create a clean page named:

**我的渠道连接**

Show two separate connection cards.

### Gmail

- Connected / Not connected.
- Connected email address.
- Authorization status.
- Sending permission.
- Reply-reading permission.
- Last successful API check.
- Disconnect button.

### WhatsApp Business

- Connected / Not connected.
- Business name.
- Connected business number.
- Account status.
- Webhook status.
- Message template status.
- Last successful API check.
- Disconnect button.

Never display full secrets or access tokens.

Show clear Chinese error messages and recovery instructions.

## P7 — CLOUD EXECUTION

Move all production OAuth callbacks, token refreshes, WhatsApp webhooks, background jobs, and message processing to a persistent cloud backend.

The local MacBook must not be required to remain powered on.

Use a persistent database and secure secret management.

Implement:

- Job queues.
- Retry policies.
- Idempotency.
- Audit logs.
- Token refresh.
- Webhook signature verification.
- Monitoring.
- Error reporting.

Do not report a provider as connected merely because its credentials were entered.

Require a successful real API verification.

## P8 — REQUIRED ACCEPTANCE TESTS

Test at least two independent customer workspaces.

Customer A:
- Connect Gmail A.
- Connect WhatsApp A.
- Research prospects.
- Generate and send an approved test message.
- Receive a test reply.

Customer B:
- Connect Gmail B.
- Connect WhatsApp B.
- Research a different product.
- Generate its own messages.

Verify:

- A cannot access B's Gmail.
- A cannot access B's WhatsApp.
- A cannot read B's prospects.
- B cannot access A's conversations.
- Disconnecting A does not affect B.
- Token refresh works.
- Webhooks map to the correct workspace.
- Failed sending does not create a false sent status.
- Duplicate webhook events do not create duplicate replies.

Use authorized test recipients and test accounts.

## P9 — FINAL ACCEPTANCE REPORT

Report separately:

1. Multi-tenant isolation: PASS / FAIL.
2. Gmail OAuth: PASS / FAIL / BLOCKED.
3. Gmail sending: PASS / FAIL.
4. Gmail reply monitoring: PASS / FAIL.
5. WhatsApp authorization: PASS / FAIL / BLOCKED.
6. WhatsApp sending: PASS / FAIL.
7. WhatsApp incoming webhook: PASS / FAIL.
8. Unified CRM: PASS / FAIL.
9. Cloud background execution: PASS / FAIL.
10. Actual production deployment: PASS / FAIL.

For every BLOCKED item, state the exact external configuration required.

Do not claim integrations are complete based on mock data or UI changes.

The finished system must allow an ordinary customer to redeem their extraction code, connect their own communication channels, discover prospects, review personalized messages, send approved outreach, and manage customer replies independently.