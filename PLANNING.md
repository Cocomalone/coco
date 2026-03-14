# Coco - Customer Service Chatbot Planning

## Architecture Decision
Build as a **standalone embeddable widget** with a separate backend API.
This makes it platform-agnostic — works on WordPress, Shopify, or any website
with a single `<script>` tag.

- **WordPress deployment**: Embed via custom HTML block or plugin shortcode
- **Shopify migration**: Embed via theme snippet (theme.liquid) — near-zero porting effort

---

## Build Phases

### Phase 1: Backend API
- Set up Node.js/Express (or Python/FastAPI) backend
- Integrate AI/LLM for natural language understanding (e.g., Claude API)
- Build knowledge base system (FAQs, product info, policies)
- Conversation session management
- API endpoints: `/chat`, `/sessions`, `/feedback`

### Phase 2: Chat Widget (Frontend)
- Vanilla JS + CSS widget (no framework dependency)
- Floating chat bubble UI
- Message thread with typing indicators
- Mobile-responsive design
- Embeddable via single `<script>` tag

### Phase 3: WordPress Deployment
- Create embed snippet for WordPress
- Option A: Custom HTML block in pages
- Option B: Simple WP plugin with shortcode `[coco-chat]`
- Test across common WP themes

### Phase 4: Knowledge Base & Training
- Load business-specific data (FAQs, products, policies)
- Configure response tone and escalation rules
- Set up fallback to human support

### Phase 5: Shopify Migration
- Add script tag to Shopify theme (theme.liquid or app embed)
- Verify styling compatibility with Shopify themes
- No backend changes needed

---

## Information Needed From Owner

### 1. Business Context
- [ ] What does your business sell / what service do you provide?
- [ ] What is your website URL?
- [ ] What are the top 10-20 questions customers ask?

### 2. Chatbot Behavior
- [ ] What tone should the bot use? (formal, friendly, casual)
- [ ] Should it handle orders/returns, or just answer questions?
- [ ] Should it be able to hand off to a human agent? If so, via what channel? (email, live chat, phone)
- [ ] Business hours for live support (if applicable)?

### 3. Knowledge Base Content
- [ ] FAQ document or list of common Q&As
- [ ] Return/refund policy text
- [ ] Shipping policy text
- [ ] Product catalog or categories overview
- [ ] Any other support documents customers need

### 4. Technical Preferences
- [ ] Preferred backend language? (Node.js recommended for JS ecosystem)
- [ ] Do you have hosting preferences? (Vercel, Railway, AWS, etc.)
- [ ] Do you want conversation logs stored? (for analytics/improvement)
- [ ] Any branding requirements? (colors, logo, chat bubble position)

### 5. Integrations
- [ ] Email service for notifications? (SendGrid, Mailgun, etc.)
- [ ] CRM system to log conversations?
- [ ] Any existing customer support tools? (Zendesk, Freshdesk, etc.)

---

## Tech Stack (Proposed)

| Component       | Technology                    |
|-----------------|-------------------------------|
| Backend API     | Node.js + Express             |
| AI Engine       | Claude API (Anthropic)        |
| Database        | SQLite (dev) → PostgreSQL     |
| Chat Widget     | Vanilla JS + CSS (no deps)    |
| Hosting         | TBD based on preference       |
| WP Integration  | Script embed or shortcode     |
| Shopify Integ.  | Script tag in theme.liquid    |

---

## Estimated Complexity

| Task                          | Effort    |
|-------------------------------|-----------|
| Backend API setup             | Medium    |
| AI integration                | Medium    |
| Chat widget UI                | Medium    |
| Knowledge base loading        | Low-Med   |
| WordPress embed               | Low       |
| Shopify port                  | Very Low  |
| **Total from WP → Shopify port** | **~1-2 hours** |
