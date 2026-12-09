# ScamShield AI

**PromptWars x Syntax Squad** — Vibe Coding Hackathon Submission

## What it does
ScamShield AI analyzes suspicious messages, emails, or call descriptions and returns:
- Risk level (Low / Medium / High / Critical)
- Clear red flags
- Simple explanation
- Recommended actions
- AI/deepfake likelihood assessment

## How I built it
- Single-file HTML + Tailwind + Vanilla JS (zero build step)
- Client-side analysis logic for instant demo
- Structured prompt design for real Gemini / Google AI Studio integration
- Deployed as a static site

## Key Prompts Used

### System Prompt (for Gemini / Google AI Studio)
```text
You are a careful, non-alarmist scam and deepfake analyst for everyday users. 
Analyze the user’s message or description of a call/message.

Rules:
- Never invent facts or over-claim.
- Base judgment only on common real scam patterns: urgency, payment/OTP requests, impersonation of banks/government/relatives, suspicious links, too-good-to-be-true offers.
- If the user describes a voice or video, assess AI-generated likelihood based only on the description.
- Output ONLY valid JSON in this exact format:

{
  "risk_level": "Low" | "Medium" | "High" | "Critical",
  "confidence": "low" | "medium" | "high",
  "red_flags": ["string", "string"],
  "explanation": "short clear paragraph in simple language",
  "recommended_actions": ["string", "string"],
  "ai_generated_likelihood": "unlikely" | "possible" | "likely" | "not applicable"
}
```

### User Prompt Template
```text
Analyze this message or description:

[USER MESSAGE HERE]
```

### Prompt Iteration Notes
1. First version returned free text → forced JSON schema for reliability.
2. Added “never invent facts” rule to reduce false positives.
3. Added deepfake likelihood field for voice/video descriptions.
4. Simplified language for non-technical users.

## How to run
1. Open `index.html` in any browser.
2. Or serve locally: `python -m http.server 8000`
3. Deploy the folder to Vercel / Netlify / Cloudflare Pages for a live link.

## Live Demo
[Add your deployed link here]

## Built With
- HTML5, Tailwind CSS, Vanilla JavaScript
- Prompt engineering with Google Gemini / AI Studio (production version)

## Disclaimer
This is an AI assistant for awareness. Always verify suspicious messages with official sources.
