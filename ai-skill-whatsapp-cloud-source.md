# AI SKILL — AUTONOMOUS WHATSAPP BUSINESS CLOUD API INTEGRATION

## Mission

Complete the real WhatsApp Business integration in the existing AI Skill workbench.

The current interface already contains a WhatsApp Business connection module, but its status is BLOCKED.

Do not create another WhatsApp integration.

Inspect the existing implementation, identify every missing configuration and connection step, and complete the integration using the official Meta WhatsApp Business Platform / Cloud API.

The goal is to make WhatsApp a fully operational communication channel for the AI foreign trade sales agent.

## 1. Inspect the existing implementation first

Inspect:

- WhatsApp provider implementation.
- Configuration and environment variables.
- Meta API client.
- Access-token handling.
- Webhook routes.
- Webhook verification.
- Webhook signature validation.
- Message sending.
- Message status callbacks.
- Incoming message processing.
- Prospect matching.
- CRM conversation storage.
- Frontend connection interface.
- Existing tests.

Identify exactly why the current interface displays BLOCKED.

Do not assume the integration is connected simply because configuration fields exist.

Create a checklist of missing requirements and fix everything that can be completed without owner credentials.

## 2. Use the official Meta WhatsApp Cloud API

Use the official Meta Graph API and WhatsApp Business Platform.

Do NOT use:

- WhatsApp Web browser automation.
- Unofficial WhatsApp libraries.
- QR-session automation.
- Personal WhatsApp account scraping.
- Browser-based message sending.

Use the official API through the backend.

## 3. Build the complete connection flow

The owner should be able to connect WhatsApp Business through a clear setup workflow.

Required configuration:

- Meta App ID.
- Meta App Secret.
- WhatsApp Business Account ID.
- Phone Number ID.
- Access Token.
- Webhook Verify Token.
- Webhook URL.

Use environment variables or encrypted server-side configuration.

Never expose credentials in frontend JavaScript, logs, or Git.

If Embedded Signup is supported by the current Meta application configuration, implement it as the preferred customer connection experience.

Otherwise provide a secure manual configuration flow.

## 4. Automate all possible Meta setup work

Automatically:

- Validate the configured Meta credentials.
- Check the access token.
- Verify the WhatsApp Business Account.
- Verify the Phone Number ID.
- Check phone-number registration status.
- Check messaging permissions.
- Register or validate the webhook subscription where supported.
- Test the Graph API connection.
- Display actionable configuration errors.

Do not ask the owner to manually inspect source code or edit multiple files.

When an external Meta action is required, show the exact Meta dashboard page and the exact field that must be completed.

## 5. Webhook implementation

Implement a publicly accessible HTTPS webhook.

Support:

- Meta webhook verification challenge.
- GET verification request.
- POST message notifications.
- Signature verification using the Meta App Secret.
- Incoming text messages.
- Incoming supported media/document messages where applicable.
- Message status callbacks.
- Duplicate-event prevention.
- Correct customer/workspace identification.

Return the required HTTP response promptly.

Process longer tasks asynchronously.

Do not trust webhook payloads without validation.

## 6. Outbound WhatsApp messages

Implement:

- Text messages where permitted.
- Approved template messages.
- Document messages.
- Product catalogue delivery where supported.
- Localized business outreach.
- Personalized customer replies.

Every outbound message must:

- Be associated with a prospect.
- Be associated with a customer workspace.
- Have a recorded message ID.
- Have a sending timestamp.
- Have a delivery status where provided.
- Have an audit record.

Respect Meta's template requirements, customer-service window, opt-in requirements, messaging limits, and opt-outs.

Do not send unsolicited bulk messages to scraped contacts.

Default to human approval before sending.

## 7. Integrate with the AI sales agent

Use the existing universal product intelligence and deep prospect research engines.

For each prospect:

1. Research the company website.
2. Understand its product portfolio.
3. Identify a relevant commercial opportunity.
4. Generate an individualized WhatsApp message.
5. Select the appropriate local language.
6. Show the Chinese translation.
7. Let the user approve the message.
8. Send through the official Cloud API when eligible.
9. Monitor the reply.
10. Update the CRM.

WhatsApp messages must be concise and conversational.

Do not copy a full cold email into WhatsApp.

Do not claim a prospect lacks a product unless there is evidence.

## 8. Incoming message intelligence

When a customer replies:

- Match the sender to the correct prospect.
- Store the original message.
- Identify the language.
- Translate it for the user when necessary.
- Classify the customer's intent.
- Identify questions and objections.
- Generate an appropriate response draft.
- Recommend the next commercial action.
- Update the customer pipeline.

Possible classifications:

- Interested.
- Requests catalogue.
- Requests price.
- Requests MOQ.
- Requests samples.
- Needs technical information.
- Already has supplier.
- Not interested.
- Follow up later.
- Opted out.

Stop marketing follow-ups after opt-out or a clear negative response.

## 9. Multi-customer isolation

AI Skill is a multi-customer product.

Each paying customer must connect their own WhatsApp Business account.

Ensure:

- Separate credentials.
- Separate phone numbers.
- Separate conversations.
- Separate prospects.
- Separate webhooks or verified workspace routing.
- Separate message history.

Customer A must never send through Customer B's WhatsApp account.

The platform owner's personal WhatsApp account must never be silently used for customer campaigns.

## 10. Connection dashboard

Replace the current generic BLOCKED display with accurate connection diagnostics.

Show:

- Meta application configuration.
- Business Account verification.
- Phone Number ID status.
- Token validity.
- Messaging permission.
- Webhook verification.
- Webhook subscription.
- Last successful API check.
- Last incoming message.
- Last successful outbound test.

Use clear statuses:

CONNECTED
PARTIALLY CONFIGURED
ACTION REQUIRED
BLOCKED
ERROR

Each status must reflect an actual check.

## 11. Real acceptance tests

Use Meta's authorized test number and recipient setup where available.

Test:

1. Credential validation.
2. Business account lookup.
3. Phone Number ID lookup.
4. Webhook verification.
5. Incoming webhook event.
6. Signature verification.
7. Duplicate event handling.
8. Approved template message.
9. Authorized outbound message.
10. Incoming customer reply.
11. Prospect matching.
12. CRM update.
13. Opt-out suppression.
14. Customer workspace isolation.

Do not claim a real message was sent unless Meta returns a successful message response.

Do not claim a reply was received unless the webhook actually receives it.

## 12. Owner authorization checkpoint

Complete all implementation and automated tests possible first.

If credentials or Meta dashboard actions are missing, create a clear setup screen listing only the remaining owner actions.

Ask the owner for:

- Meta App ID.
- Meta App Secret through a secure configuration flow.
- WhatsApp Business Account ID.
- Phone Number ID.
- Access Token through secure configuration.
- Required business-phone verification.

Never ask the owner to paste secrets into ordinary chat messages.

Do not make purchases or irreversible Meta account changes without approval.

## 13. Final acceptance report

Return:

- Implementation status.
- Real API connection status.
- Credential validation result.
- Business account status.
- Phone number status.
- Webhook status.
- Outbound message test.
- Incoming reply test.
- CRM integration result.
- Multi-customer isolation result.
- Remaining owner actions.

Clearly separate:

PASS
PARTIAL
BLOCKED
NOT TESTED

## Final requirement

Do not stop after creating a WhatsApp connection button.

The integration is complete only when an authorized WhatsApp Business account can send a real permitted test message, receive a real reply through the webhook, associate the conversation with the correct prospect, and update the AI Skill CRM.

Implement, test, repair, and retest until all technically achievable tasks pass.