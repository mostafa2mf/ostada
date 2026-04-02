# Innova Nexus Website Strategy Notes

## 1) Section-by-section structure (homepage)

1. **Hero**
   - Single H1 with direct value proposition and target audience clarity.
   - Subheadline includes core SEO terms early: sustainability consulting, ESG consulting, research commercialization, grant funding consulting.
   - Dual CTA for high-intent ("Book a Free Consultation") and exploratory users ("Explore Services").

2. **Trust Section**
   - Quantified credibility metrics.
   - Partner logo row (placeholder-ready for replacement).
   - One-line authority statement emphasizing delivery over theory.

3. **Services (4 cards)**
   - Each card follows CRO sequence:
     - Problem
     - Solution
     - Outcome
   - Keeps scan depth low and decision clarity high.

4. **Audience Segmentation**
   - Three audience cards: Universities, Startups/SMEs, Corporates.
   - Helps visitors self-identify quickly and reduces bounce.

5. **Process**
   - Four-step model:
     1) Discovery
     2) Strategy
     3) Execution
     4) Measurable Results
   - Outcome-oriented language per step.

6. **Case Studies**
   - Structured proof blocks:
     - Client type
     - Problem
     - Solution
     - Numeric result
   - Supports trust-building and conversion.

7. **Differentiation**
   - Three pillars:
     - Academic + industry expertise
     - Data-driven approach
     - Execution-first delivery

8. **Insights / Blog Feed**
   - SEO-aligned topics with internal-link-ready slugs.
   - Helps topical authority and TOFU traffic.

9. **Final CTA**
   - Strong action headline and direct consultation CTA.

10. **Contact**
    - Low-friction form fields:
      - Name
      - Email
      - Phone
      - Project Description
    - Trust reassurance + response time promise.

## 2) SEO meta tags used

- **Meta title (<=60 chars):**
  - `Innova Nexus | Sustainability & ESG Consulting`
- **Meta description (<=155 chars):**
  - `Innova Nexus helps universities, startups, and corporates secure funding, commercialize research, and deliver ESG-aligned innovation outcomes.`
- Canonical URL included.
- Open Graph and Twitter meta tags included.
- Robot directives included.

## 3) Structured data implemented

- `Organization` schema
- `Service` schema
- `Article` schema example for a priority blog post

## 4) Internal linking opportunities

- Header navigation links to all major sections.
- Insights cards link to future blog URLs.
- Repeated CTA links to contact section every 2–3 sections.

## 5) UX/CRO notes

- Value proposition visible in first viewport.
- CTA density tuned for conversion without clutter.
- High contrast black/gold palette for premium brand positioning.
- Short text blocks and list formatting for scanability.
- Sticky mobile CTA for improved tap-through on small screens.
- Scroll reveal interactions kept subtle for performance and clarity.

## 6) Mobile optimization notes

- Responsive typography with clamp sizing.
- One-column stacked cards on narrow screens.
- Large tap targets for buttons.
- Sticky bottom CTA on mobile only.
- Reduced-motion fallback for accessibility.

## 7) Initial A/B test backlog

1. **Hero headline**
   - A: Current outcome-driven line
   - B: Funding-first value proposition
2. **Primary CTA copy**
   - A: Book a Free Consultation
   - B: Book Your Free Strategy Call
3. **Button style**
   - A: Solid gold primary
   - B: Gold outline primary
4. **Hero copy length**
   - A: Current medium copy
   - B: Shorter 1-line subheadline
5. **Trust section order**
   - A: Metrics first
   - B: Logo strip first

## 8) Recommended next implementation steps

- Replace placeholder metrics and logos with verified social proof.
- Connect contact form to CRM (HubSpot/Webflow Forms/Zapier).
- Create each insights URL as an indexable article page.
- Add image optimization pipeline (WebP/AVIF + lazy loading where applicable).
- Track conversions via GA4 + event for form submission.
