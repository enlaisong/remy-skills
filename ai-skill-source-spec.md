# AI SCALE — UNIVERSAL AI FOREIGN TRADE CUSTOMER ACQUISITION ENGINE

## 1. Core Mission

Transform the existing jewelry customer-research and email-outreach workflow into a universal, product-independent AI outbound sales system.

The current jewelry workflow is only the first working example.

The system must support virtually all legitimate export product categories, not just jewelry.

Examples include:

- Jewelry and accessories
- Solar products
- Electronics and mobile accessories
- Furniture and home products
- Clothing and textiles
- Shoes and bags
- Automotive parts
- Machinery and industrial equipment
- Building materials
- Hardware and tools
- Packaging products
- Kitchenware
- Beauty and personal-care products
- Sports and outdoor products
- Agricultural products
- Other commercial product categories

Do not create a separate hardcoded workflow for every industry.

Build one universal engine that dynamically understands the product and generates the appropriate research and customer-acquisition strategy.

**The product category must determine the research logic, keywords, customer types, qualification rules, and outreach content.**

---

## 2. User Input — Start With the Product

Create a simple product-input interface.

Users can provide:

- Product name
- Product images
- Product description
- SKU and model numbers
- Specifications
- Selling price, if known
- MOQ
- Target customer type, if known
- Preferred countries, optional
- Preferred language, optional
- Target number of qualified prospects

Allow users to upload a catalogue or product PDF.

Do not require users to manually provide industry keywords.

The AI must identify them.

---

## 3. Universal Product Intelligence

Build a dynamic product-understanding engine.

After receiving a product, automatically determine:

1. Main product category.
2. Specific product subtype.
3. Commercial applications.
4. Relevant product specifications.
5. Industry terminology.
6. Alternative product names.
7. Synonyms and local-language search terms.
8. Potential B2B buyer types.
9. Relevant retail and distribution channels.
10. Important purchasing criteria.

Generate a structured product research profile.

For example:

Input: Solar-powered fan.

Potential search terms:
- Solar fan distributor
- Solar ventilation wholesaler
- Solar appliance importer
- Portable fan distributor

Input: 925 sterling silver tennis bracelet.

Potential search terms:
- Sterling silver jewelry wholesaler
- 925 silver jewelry distributor
- Jewelry importer
- Jewelry retailer

Input: Automotive brake pads.

Potential search terms:
- Brake parts distributor
- Automotive spare parts importer
- Brake pad wholesaler
- Auto parts retailer

These are examples only.

The system must dynamically generate relevant keywords for every new product.

Do not reuse jewelry keywords when the user switches to another category.

---

## 4. Global Customer Discovery Engine

Automatically research potential customers across relevant countries.

Use appropriate available sources:

- Google Maps and business listings
- Company websites
- Business directories
- Importer and distributor directories
- Trade associations
- Industry-specific directories
- Public business contact pages
- Other legitimate public business sources

For each product, identify relevant businesses such as:

- Importers
- Distributors
- Wholesalers
- Retail chains
- Specialized stores
- Manufacturers requiring components
- Project procurement companies
- Relevant B2B buyers

Select customer types according to the product.

Do not simply search for companies containing the product name.

Understand what kind of business is likely to purchase the product for resale, distribution, production, or commercial use.

---

## 5. Dynamic Customer Quality Evaluation

Before saving a prospect, evaluate its relevance.

Build category-specific qualification rules.

Consider:

- Does the company actually operate in the relevant industry?
- Does it sell or distribute the relevant product category?
- Is it a potential importer, wholesaler, distributor, or buyer?
- Does its website show relevant products?
- Is it an active business?
- Is there a publicly available business contact?
- Is the company relevant to the user's supply capability?

Assign:

- A-level: Strong product and business fit.
- B-level: Relevant potential customer, but needs further verification.
- C-level: Weak or uncertain fit.
- Rejected: Irrelevant, duplicate, inactive, or unsuitable.

Only A and B prospects should enter the normal outreach queue.

C-level prospects should remain separate for optional review.

Do not invent a company's purchasing intent, revenue, or import volume.

A relevant product listing does not prove the company is currently purchasing.

---

## 6. Email Discovery and Verification

For each qualified prospect:

Search its official website for public business contact information.

Collect where available:

- General business email
- Purchasing email
- Sales department email
- Import department email
- Contact form
- Official website
- Public business telephone
- Source URL

Prefer role-based business addresses such as:

- purchasing@
- procurement@
- sales@
- import@
- info@

Do not guess email addresses and present them as verified.

Classify email status:

- Verified through an available verification service.
- Published on official company website.
- Found in a reputable business directory.
- Unverified.
- Invalid.

Keep the source and verification date.

Do not claim that an email is deliverable merely because its syntax is valid.

---

## 7. Automatic Country and Language Detection

The system must determine the appropriate outreach language for each prospect.

Examples:

- France: French
- Germany: German
- Spain: Spanish
- Brazil: Portuguese
- Mexico: Spanish
- Saudi Arabia: Arabic
- UAE: Arabic or English according to the business
- Nigeria: English
- Malaysia: English or Malay according to the business
- Japan: Japanese

Do not rely solely on country.

If the company's website clearly uses another business language, prioritize the actual business language.

For each prospect, generate:

- Local-language email subject.
- Local-language opening.
- Product-specific value proposition.
- Relevant cooperation proposal.
- Appropriate call to action.
- English reference translation for the user.

Avoid literal machine translation.

The content must sound like a professional local B2B sales message.

---

## 8. AI Personalized Email Generation

Generate a different email for each qualified prospect.

Use:

- Company name.
- Actual business activity.
- Relevant products shown on its website.
- User's product and SKU information.
- Relevant cooperation opportunity.

The email should explain why the user's product may be relevant to that specific business.

Do not falsely claim:

- Previous cooperation.
- Personal relationships.
- Knowledge of confidential purchasing plans.
- Verified product certifications that have not been confirmed.

Keep emails concise, professional, and commercially focused.

Produce at least:

- Initial outreach email.
- Follow-up email.
- Second follow-up email.

Avoid identical mass-generated messages.

---

## 9. Gmail Integration and Automatic Sending

Connect the user's authorized Gmail account through the available secure integration.

The workflow should support:

1. Generate emails.
2. Preview emails.
3. Approve selected emails.
4. Send individually or in controlled batches.
5. Record actual sending results.
6. Track replies where supported.
7. Update prospect status.

Add sending controls:

- Daily sending limit.
- Sending interval.
- Duplicate prevention.
- Bounce handling.
- Suppression list.
- Unsubscribe handling.
- Campaign pause.
- Failed-send retry rules.

Default mode should be:

**Review and approve before sending.**

Allow the owner to enable automatic sending for a reviewed campaign after explicitly configuring the sending policy.

Respect applicable anti-spam and privacy laws in the sender's and recipient's jurisdictions.

Do not send to guessed, harvested, or legally restricted addresses.

---

## 10. Follow-up and Customer Management

Build a unified prospect pipeline:

Discovered
→ Qualified
→ Email found
→ Email verified
→ Draft ready
→ Approved
→ Sent
→ Replied
→ Interested
→ Negotiating
→ Quotation
→ Won / Lost

Automatically:

- Detect replies where supported.
- Associate replies with the correct prospect.
- Stop scheduled follow-ups when a prospect replies or opts out.
- Remind the user about interested customers.
- Record follow-up dates.
- Preserve conversation history.

Do not automatically send another follow-up after an opt-out or negative response.

---

## 11. Universal Category Rule System

Create reusable category configuration rather than hardcoded jewelry logic.

Each category profile should define:

- Product terminology.
- Search keywords.
- Buyer types.
- Qualification criteria.
- Important product questions.
- Common purchasing concerns.
- Relevant commercial requirements.
- Preferred outreach angles.
- Localized vocabulary.

Use the AI to generate a provisional category profile for unfamiliar products.

Validate that profile before using it for customer discovery.

Allow the owner to edit and save category rules.

The system should improve its reusable rules without silently changing previously approved campaigns.

---

## 12. Automatic Scaling

The system should support the following workflow:

**Upload product**
→ **AI understands product**
→ **Generates keywords**
→ **Researches global markets**
→ **Discovers businesses**
→ **Checks company relevance**
→ **Finds public business emails**
→ **Checks email status**
→ **Generates localized outreach**
→ **Sends approved emails**
→ **Monitors replies**
→ **Schedules follow-ups**
→ **Updates CRM**

Allow the owner to choose a target such as:

- 20 qualified prospects.
- 50 qualified prospects.
- 100 qualified prospects.

This is a research target, not a promise that every search will produce that many valid prospects.

Continue discovery until the target is reached, the configured budget or source limits are reached, or no more suitable prospects can be found.

Do not fill the target with low-quality companies.

---

## 13. Dashboard Design

Keep the interface simple.

The main dashboard should show:

- Current product.
- Detected category.
- Selected markets.
- Qualified prospects found.
- A-level prospects.
- B-level prospects.
- Emails found.
- Verified emails.
- Emails approved.
- Emails sent.
- Replies received.
- Interested prospects.
- Follow-up tasks.

Provide a searchable customer table with:

Company | Country | Category | Quality | Email | Source | Language | Status

Allow Excel/CSV export.

---

## 14. Mandatory Cross-Category Testing

The existing jewelry workflow must remain functional.

After implementation, run these independent tests:

1. 925 silver tennis bracelets.
2. Solar-powered fans.
3. Phone cases.
4. T-shirts.
5. Furniture.
6. Automotive spare parts.
7. Industrial machinery.
8. One unfamiliar product.

For every test, verify:

- Correct category detection.
- Appropriate keywords.
- Correct business types.
- Relevant country searches.
- Customer quality assessment.
- Public business email discovery.
- Correct outreach language.
- Product-specific email content.
- Duplicate removal.
- CRM recording.
- Sending approval and suppression behavior.

Switching from jewelry to furniture must completely change the relevant research logic.

No jewelry-specific assumptions should leak into unrelated products.

---

## 15. Final Acceptance Standard

A user should only need to:

1. Upload a product.
2. Confirm the detected product information.
3. Choose target countries or allow the system to research globally.
4. Choose a prospect target.
5. Review qualified prospects.
6. Approve the outreach campaign.

The system should do the remaining research and preparation automatically.

The system must be genuinely product-independent.

Do not merely change the interface labels while retaining jewelry-specific search keywords.

Do not generate fictional companies or email addresses to fill a target.

Do not claim emails were sent unless Gmail confirms successful sending.

Do not claim replies were monitored unless the integration actually supports it.

---

## Implementation Priority

P0: Extract and generalize the existing jewelry workflow.

P1: Implement dynamic product intelligence, keywords, buyer qualification, email discovery, and localization.

P2: Implement controlled Gmail sending, reply management, and follow-up automation.

P3: Validate all eight product scenarios and repair failures.

Preserve the existing working jewelry implementation throughout the migration.

## Final Deliverables

Provide:

- Working universal AI Scale application.
- Product/category intelligence engine.
- Dynamic keyword generation.
- Global prospect discovery.
- Prospect qualification.
- Email discovery and source tracking.
- Localized outreach generation.
- Gmail sending workflow.
- Customer pipeline.
- Excel/CSV export.
- Cross-category test report.
- Clear list of live integrations versus simulated functionality.

The finished product must demonstrate that it can research and develop customers for products beyond jewelry without requiring code changes for every new category.