# Copy Standards Reference

## Scoring Scale
- **9-10** — Critical: copy creates confusion, blocks conversion, or damages trust
- **7-8** — High: copy significantly weakens the experience or message
- **5-6** — Medium: copy is functional but misses an opportunity
- **3-4** — Low: minor wording issue with small impact
- **1-2** — Trivial: stylistic preference with negligible UX impact

## UX Writing Principles
- **Clarity**: If a user has to re-read it, rewrite it
- **Conciseness**: Cut every word that doesn't earn its place
- **Usefulness**: Every string must help the user do something or understand something
- **Consistency**: Same thing = same word, always. Never use synonyms for UI elements
- **Human tone**: Write like a knowledgeable friend, not a legal document or a hype machine

## Headlines and Hero Copy
- Lead with the user's outcome, not the product's feature ("Ship faster" not "Advanced CI/CD pipeline")
- Maximum 8 words for hero headline
- Subheadline answers "how" or "for whom" in one sentence
- Avoid: "Welcome to", "Introducing", "The best", "Revolutionary"
- Test against: Does this tell me what I can do here, and why I should care?

## CTA Writing
- Start with a verb: "Start", "Get", "Create", "Try", "See"
- Be specific: "Start free trial" beats "Get started"; "Download report" beats "Download"
- Match the CTA to the page context: landing page CTA ≠ pricing page CTA ≠ confirmation page CTA
- Avoid: "Submit", "Click here", "Learn more" (without context), "Go"
- Max 4 words per button label

## Microcopy

### Error Messages
- Say what went wrong in plain language
- Say what to do next
- Never blame the user ("You entered an invalid email" → "This email doesn't look right")
- Format: [What happened]. [What to do]. Example: "Password must be 8+ characters. Try again."

### Empty States
- Explain why it's empty
- Tell the user what to do next
- Include a CTA if applicable
- Avoid: "No data", "Nothing here", "N/A"
- Format: "[Context]. [Action]." Example: "No reports yet. Create your first report to get started."

### Tooltips
- Maximum 1 sentence
- Only appear on hover/focus of an icon or truncated text
- Should answer "what does this do?" not repeat the label

### Placeholders
- Never use placeholder as the only label
- Placeholder = example value, not instructions ("e.g. john@company.com" not "Enter your email")
- Disappears on focus — so it cannot contain required info

### Loading States
- Acknowledge the wait: "Loading your dashboard…"
- For >3 seconds: add context ("This usually takes about 10 seconds")
- Never: "Please wait…" alone

## Navigation Labels
- Use nouns for destinations ("Reports", "Settings", "Team")
- Use verbs for actions ("Invite member", "Export data")
- Max 2 words per label
- Avoid abbreviations unless industry-standard (e.g., "FAQ" is fine)
- Test: Can a new user predict what they'll find before clicking?

## Body Copy
- Sentences: max 20 words
- Paragraphs: max 3 sentences
- Reading level: aim for Grade 8 (use Hemingway Editor standard)
- Active voice always ("We sent you an email" not "An email was sent")
- Bullet lists: use for 3+ parallel items; never for 1-2 items

## Voice and Tone Guidelines
- **Voice** (constant): Direct, human, clear, confident — never condescending or jargon-heavy
- **Tone** (varies by context):
  - Onboarding: warm and encouraging
  - Errors: calm and helpful, never alarming
  - Success states: brief celebration, then move on
  - Destructive actions: serious and clear, no humor
  - Empty states: helpful and motivating
