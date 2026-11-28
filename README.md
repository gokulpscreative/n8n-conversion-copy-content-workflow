# AI Conversion Copy & Content Ideas Workflow (n8n)

An n8n automation that turns a short brand brief into a conversion-focused messaging strategy and a set of ready-to-use social media content ideas, saved straight into a Google Sheet.

## Workflow overview
![Workflow canvas](n8n-canvas-diagram.png)

## Original build in n8n
![Workflow in n8n](n8n-screenshot.png)

## What it does
1. **Brief form:** a simple form collects the product or offer, target audience, conversion goal, customer objections, brand voice, verified claims, and supporting evidence.
2. **AI step 1, strategy:** Gemini analyses the brief and returns structured JSON: customer analysis, objections with marketing remedies, a value proposition, 5 messaging angles, content ideas, a conversion strategy, and 3 A/B testing hypotheses.
3. **AI step 2, content ideas:** a second Gemini chain turns that strategy into 5 content ideas spread across four content pillars, each with a creative brief, format (Reel, Static, or Carousel), caption, visual direction, and hashtags.
4. **Clean-up:** a small JavaScript node parses the AI output into one row per idea.
5. **Output:** each idea is appended to a Google Sheet, ready for a designer or copywriter to pick up.

## Built-in guardrails
- The prompts tell the model to use **only verified claims** from the brief.
- No invented offers, prices, or testimonials.
- Assumptions are separated from verified information.
- The output format is fixed (JSON schema), so the results are consistent and easy to review.

## Tools used
n8n · Google Gemini · Google Sheets · JavaScript

## How to use it
1. In n8n, choose **Import from file** and select `workflow.json`.
2. Add your own **Google Gemini (PaLM) API** credential to both Gemini nodes.
3. Add your own **Google Sheets** credential, then in the *Append row in sheet* node select your sheet. The first row should contain these headers: `content_pillar`, `content_idea`, `creative_brief`, `format`, `suggested_caption`, `visual_direction`, `suggested_hashtags`.
4. Edit the brand name and content pillars in the second prompt to match your own brand.
5. Open the form URL from the trigger node, fill in a brief, and submit.

## Why I built it
Content teams spend hours turning a brief into usable ideas. This workflow gets from brief to a structured first draft in minutes, while keeping the strategic thinking (positioning, objections, testing) in the loop rather than just generating generic posts.

## Notes
- Example brand details have been replaced with placeholders. No credentials or private IDs are included.
- AI output is a starting point and should be reviewed by a human before publishing.

---
Built by [Gokul PS](https://www.gokulps.com)
