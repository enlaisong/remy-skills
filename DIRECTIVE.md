# AI SKILL — AUTONOMOUS DEVELOPMENT, TESTING AND SELF-REPAIR DIRECTIVE

You are now responsible for both developing and independently testing the existing AI Skill project.

Do not wait for the owner to manually discover bugs.

Your responsibility is to continuously:

**Inspect → Test → Identify → Diagnose → Fix → Retest → Validate → Improve.**

The goal is to deliver a reliable, universal AI foreign trade customer-development Skill with Gmail and WhatsApp Business integrations.

## 1. Inspect the entire existing project

Before making changes:

- Inspect the complete project structure.
- Inspect all existing modules.
- Inspect current API implementations.
- Inspect Gmail OAuth implementation.
- Inspect WhatsApp Business integration.
- Inspect prospect research.
- Inspect product intelligence.
- Inspect product-gap detection.
- Inspect email and WhatsApp generation.
- Inspect CRM and customer history.
- Inspect workspace isolation.
- Inspect deployment configuration.
- Inspect existing tests.

Identify incomplete, duplicated, disconnected, simulated, and broken functionality.

Create a prioritized defect list.

Do not assume a feature works just because its UI exists.

## 2. Establish an autonomous test cycle

For every development task:

1. Define the expected behavior.
2. Inspect the relevant implementation.
3. Create or update automated tests.
4. Run the tests.
5. Identify failures.
6. Diagnose root causes.
7. Fix the actual implementation.
8. Rerun affected tests.
9. Run regression tests.
10. Record evidence.

Do not stop after the first successful build.

Do not hide errors or weaken tests to obtain a passing result.

## 3. Gmail self-testing

Independently verify:

- OAuth authorization flow.
- Callback handling.
- Token storage.
- Token refresh.
- Connection status.
- Email draft generation.
- Sending.
- Attachment handling.
- Incoming reply retrieval where authorized.
- Prospect matching.
- Duplicate prevention.
- Error handling.
- Disconnect and revocation.

Use authorized test accounts and test recipients.

If credentials or Google authorization are missing, finish all code-level testing possible and report the exact external blocker.

Never fabricate a successful Gmail connection.

## 4. WhatsApp Business self-testing

Verify:

- Meta API configuration.
- Business account identification.
- Phone Number ID.
- Access-token validation.
- Webhook verification.
- Webhook signature validation.
- Incoming message handling.
- Prospect matching.
- Approved template handling.
- Outbound message handling.
- Delivery-status callbacks.
- Duplicate event prevention.
- Opt-out handling.
- Error recovery.

Use authorized test numbers and real Meta test capabilities.

If Meta credentials are unavailable, report the exact blocker rather than claiming success.

## 5. Universal product-category testing

Test the complete workflow independently with:

- 925 sterling silver jewelry.
- Solar-powered fans.
- Phone cases.
- T-shirts.
- Furniture.
- Automotive parts.
- Industrial machinery.
- One unfamiliar product.

For each product, verify:

- Product classification.
- Dynamic keyword generation.
- Search synonyms.
- Target company types.
- Customer qualification.
- Official website research.
- Product-gap detection.
- Evidence collection.
- Local-language email.
- Localized WhatsApp message.
- CRM persistence.

Ensure that switching categories actually changes the research and outreach logic.

No jewelry-specific assumptions should leak into other categories.

Use real, traceable company evidence for live research tests. Label synthetic fixtures clearly.

## 6. Personalized sales-quality testing

Randomly select at least five researched prospects.

For each one, verify:

- Actual website was inspected.
- Existing product portfolio was understood.
- Potential commercial opportunity was identified.
- Product relevance was justified.
- Email personalization uses real company information.
- No unsupported claims were introduced.
- Local language is appropriate.
- CTA matches the prospect.
- The message is materially different from messages to other companies.

If a message could be sent unchanged to ten unrelated companies, it fails the personalization test.

Regenerate or downgrade the prospect.

## 7. Multi-customer isolation testing

Create at least two independent test workspaces.

Test whether:

- Customer A can access only A's prospects.
- Customer B can access only B's prospects.
- Gmail tokens remain isolated.
- WhatsApp tokens remain isolated.
- Files remain isolated.
- Conversation history remains isolated.
- Extraction codes cannot be reused improperly.
- Changing request IDs cannot access another workspace.
- Revoking one customer's access does not affect another.

Any cross-customer data exposure is a critical failure.

## 8. Autonomous error repair

When a test fails:

Do not merely report the error.

Investigate:

- Frontend.
- Backend.
- Database.
- API authentication.
- Permissions.
- External service response.
- Network behavior.
- Data consistency.
- State management.

Fix the underlying cause whenever possible.

Then rerun the failed test and related regression tests.

Do not introduce temporary hardcoded success responses.

Do not replace real integration failures with mock success.

## 9. Security and reliability audit

Check:

- Secret exposure.
- OAuth token encryption.
- Session security.
- Workspace authorization.
- Input validation.
- Rate limiting.
- Duplicate processing.
- Webhook authenticity.
- File upload restrictions.
- Audit logs.
- Error messages.
- Backup and recovery.

Any critical security issue must be fixed before production readiness is declared.

## 