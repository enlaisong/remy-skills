# AI SCALE — INTEGRATE GMAIL AND WHATSAPP BUSINESS API

## Critical clarification

The required communication channels are:

1. Gmail
2. WhatsApp Business

NOT WeChat.

Do not build WeChat integration.

Integrate both communication providers into the existing universal AI Scale customer-development platform.

The goal is to allow a user to upload ANY export product, discover relevant overseas companies, generate localized outreach, and communicate with prospects through Gmail and WhatsApp.

Both channels must use the same product intelligence, prospect database, qualification engine, language engine, and CRM.

---

# 1. GMAIL INTEGRATION

Use the official Gmail API with Google OAuth 2.0.

Do not request or store Gmail passwords.

Implement:

- Connect Gmail account.
- OAuth authorization and callback.
- Secure token storage and refresh.
- Connection status.
- Send emails.
- Send personalized email drafts.
- Attach product catalogues and relevant documents.
- Read authorized incoming replies.
- Match replies to the correct prospect and conversation.
- Track sent, delivered where available, bounced, replied, and failed states.
- Generate follow-up drafts.
- Stop follow-ups after replies or opt-outs.

Required workflow:

Product uploaded
→ Prospect discovered
→ Company qualified
→ Business email identified
→ Local-language email generated
→ User reviews
→ Gmail sends
→ Reply monitoring
→ AI classifies response
→ Follow-up recommendation.

Use the Gmail API rather than browser automation.

Use minimum necessary OAuth scopes.

Default sending mode must require user approval.

Support configurable daily sending limits and sending intervals.

Never claim delivery merely because the Gmail API accepted a send request.

---

# 2. WHATSAPP BUSINESS INTEGRATION

Use the official Meta WhatsApp Business Platform / WhatsApp Cloud API.

Do NOT automate personal WhatsApp Web accounts.

Do NOT use QR-code session automation, browser scraping, unofficial WhatsApp libraries, or fragile browser extensions as the production integration.

Implement a dedicated WhatsApp provider adapter.

Required capabilities:

- Connect a WhatsApp Business account.
- Configure the WhatsApp Business Account ID.
- Configure the registered phone number ID.
- Configure the authorized access token securely.
- Configure and verify the webhook.
- Send supported WhatsApp messages.
- Receive incoming messages.
- Match incoming messages to the correct prospect.
- Store conversation history.
- Generate localized replies.
- Classify customer interest.
- Create follow-up tasks.
- Track message status where supported.

Use server-side API requests.

Never expose access tokens in frontend code.

### WhatsApp outreach workflow

Product uploaded
→ Prospect researched
→ Business contact verified
→ Public business WhatsApp number identified
→ Prospect qualification
→ Local-language message generated
→ User approval
→ WhatsApp message sent through Cloud API
→ Incoming reply received
→ AI analyzes response
→ Next action generated.

### WhatsApp policy requirements

Respect WhatsApp Business messaging policies.

- Only use appropriate, lawfully obtained business contact information.
- Respect recipient consent and opt-in requirements.
- Use approved message templates when required for business-initiated conversations.
- Respect the customer-service messaging window.
- Handle opt-outs immediately.
- Never send bulk unsolicited messages.
- Do not bypass Meta messaging restrictions.

If a prospect has no eligible messaging permission, keep the draft available but do not send it.

---

# 3. ONE UNIVERSAL CUSTOMER DATABASE

Gmail and WhatsApp must share the same prospect records.

Each prospect should have:

- Company name.
- Country.
- City.
- Product category.
- Website.
- Business email.
- Public WhatsApp business number, where available.
- Email source.
- WhatsApp number source.
- Qualification level.
- Communication language.
- Outreach permission/status.
- Gmail conversation reference.
- WhatsApp conversation reference.
- Last contact time.
- Next follow-up date.
- Customer interest status.

A company contacted through Gmail and WhatsApp must remain ONE company record, not two duplicate customers.

---

# 4. UNIFIED COMMUNICATION CENTER

Build a simple communication interface.

Each prospect should have two channel tabs:

**Gmail**

- Email drafts.
- Sent emails.
- Incoming replies.
- Follow-up drafts.

**WhatsApp**

- Message drafts.
- Sent messages.
- Incoming conversations.
- Follow-up suggestions.

Provide a unified timeline so the user can understand the complete communication history.

Example:

Company: ABC Electronics

- Nov 4 — Company discovered.
- Nov 4 — A-level relevance.
- Nov 4 — Email draft generated in English.
- Nov 4 — Email sent.
- Nov 5 — WhatsApp conversation received.
- Nov 5 — Customer asked for catalogue.
- Nov 5 — AI recommends sending catalogue and asking for quantity.

Do not send duplicate messages through both channels automatically.

---

# 5. PRODUCT-SPECIFIC LANGUAGE GENERATION

Both Gmail and WhatsApp must use the universal product intelligence engine.

The language must change according to:

- Product category.
- Prospect country.
- Company website language.
- Buyer type.
- Business purpose.
- Previous conversation.

Examples:

French company → French outreach.

German distributor → German outreach.

Brazilian importer → Portuguese outreach.

Nigerian wholesaler → English outreach.

Saudi Arabian company → Arabic or English according to its actual business language.

The AI must produce natural business communication, not literal translations.

Provide a Chinese reference translation for the owner.

---

# 6. CATALOGUE AND ATTACHMENT HANDLING

When generating an outreach message:

- Select the correct product catalogue.
- Select relevant product images.
- Select relevant specification documents.
- Avoid attaching irrelevant files.
- Confirm attachments before sending.

Gmail should support appropriate file attachments.

WhatsApp should use supported document/media message types and approved delivery mechanisms.

Respect provider file-size and format limitations.

---

# 7. AUTOMATION AND HUMAN CONTROL

Default mode:

**AI prepares → User reviews → User approves → System sends.**

After the owner explicitly enables automation, allow controlled sending for eligible prospects.

Provide:

- Daily sending limits.
- Campaign-level pause.
- Duplicate prevention.
- Bounce and failure handling.
- Opt-out suppression.
- Reply detection.
- Follow-up scheduling.
- Audit logs.

AI must not automatically continue contacting someone who has replied negatively or opted out.

---

# 8. MERCHANT / CUSTOMER CONFIGURATION

The owner should be able to configure both channels.

### Gmail

Button:

Connect Gmail

Show:

- Connected email address.
- Authorization status.
- Sending permission.
- Reply-reading permission.
- Connection health.

### WhatsApp

Button:

Connect WhatsApp Business

Show:

- Business account status.
- Phone number status.
- Webhook status.
- Message template status.
- API connection health.

Do not display raw access tokens.

Keep each customer's Gmail and WhatsApp connections isolated.

Never use the owner's personal Gmail or WhatsApp account to send messages on behalf of other paying customers.

---

# 9. REQUIRED SETUP DOCUMENTATION

Prepare a Chinese step-by-step setup guide.

For Gmail:

1. Create/configure a Google Cloud project.
2. Enable Gmail API.
3. Configure OAuth consent.
4. Create OAuth credentials.
5. Configure authorized redirect URI.
6. Connect the Gmail account.
7. Verify sending and reply-reading permissions.

For WhatsApp:

1. Create or use a Meta Business account.
2. Set up a WhatsApp Business Platform application.
3. Configure a business phone number.
4. Obtain the required account and phone number identifiers.
5. Configure secure access credentials.
6. Configure webhook URL and verification.
7. Configure approved message templates where needed.
8. Test an authorized conversation.

Provide exact environment-variable names and deployment configuration.

Example names:

GMAIL_CLIENT_ID

GMAIL_CLIENT_SECRET

GMAIL_REDIRECT_URI

WHATSAPP_ACCESS_TOKEN

WHATSAPP_BUSINESS_ACCOUNT_ID

WHATSAPP_PHONE_NUMBER_ID

WHATSAPP_WEBHOOK_VERIFY_TOKEN

WHATSAPP_APP_SECRET

Never put real credentials into source code or Git.

Do not invent credentials or pretend a provider is connected when it is not.

---

# 10. CUSTOMER DELIVERY THROUGH WHATSAPP

The owner should be able to use WhatsApp to deliver the purchased AI Scale access instructions when appropriate.

Prepare a message containing:

- AI Scale website URL.
- Individual extraction code.
- Short usage instructions.
- Actual purchased package terms.

Keep this separate from prospect outreach.

Do not confuse customer delivery with overseas business development.

The customer access model remains:

Website → Extraction Code → Personal Workspace.

Do not introduce customer email registration, password creation, or WeChat login.

The customer-facing URL must pass mainland-China access testing before paid delivery is enabled.

---

# 11. CROSS-CATEGORY INTEGRATION TESTS

Run the full workflow for:

- Jewelry.
- Solar-powered fans.
- Phone cases.
- T-shirts.
- Furniture.
- Automotive parts.
- Industrial machinery.
- One unfamiliar product.

For each category verify:

- Correct product understanding.
- Dynamic search keywords.
- Relevant target companies.
- Correct qualification.
- Business email discovery.
- Public WhatsApp business number discovery where available.
- Local-language Gmail draft.
- Local-language WhatsApp draft.
- Correct catalogue attachment.
- Unified CRM record.
- Sending and reply tracking.

Switching products must change the search logic and communication content.

---

# 12. ACCEPTANCE TESTS

### Gmail

- OAuth connection works.
- Correct account is connected.
- Draft generation works.
- Authorized email sending works.
- Incoming replies can be associated with the correct prospect where supported.
- Duplicate sending is prevented.
- Opt-outs suppress future contact.

### WhatsApp

- Business API connection works.
- Webhook receives messages.
- Correct prospect matching works.
- Local-language drafts are generated.
- Eligible approved messages can be sent.
- Message status is recorded.
- Incoming replies are associated with the correct company.
- Opt-outs are respected.

### Multi-customer isolation

Customer A must never access:

- Customer B's Gmail tokens.
- Customer B's WhatsApp account.
- Customer B's prospects.
- Customer B's messages.
- Customer B's catalogues.

### Final reporting

Report each integration separately:

Gmail: Connected / Partially configured / Blocked.

WhatsApp Business: Connected / Partially configured / Blocked.

Clearly distinguish implemented code, simulated testing, and real provider integration.

Do not claim automatic sending works until a real authorized test succeeds.

---

# FINAL OBJECTIVE

AI Scale must allow a user to upload any legitimate export product and use one unified system to:

1. Understand the product.
2. Find relevant overseas businesses.
3. Qualify companies.
4. Discover public business emails and WhatsApp contacts.
5. Generate localized outreach.
6. Send through Gmail.
7. Communicate through WhatsApp Business.
8. Manage replies and follow-ups.
9. Maintain a complete customer-development pipeline.

Implement both communication integrations as first-class parts of the universal AI Scale system.